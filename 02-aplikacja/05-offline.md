---
id: "2.5"
title: "Praca bez sieci: lokalna baza i synchronizacja"
difficulty: "advanced"
section: "02-aplikacja"
prerequisites:
  - "Błędy, ponawianie i idempotencja"
---

# 2.5 Praca bez sieci: lokalna baza i synchronizacja

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Błędy, ponawianie i idempotencja](04-bledy.md); z tutorialu backendu [Synchronizacja offline](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/06-apps/02-synchronizacja.md) i [Drift](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/03-sqlite/06-drift.md)
- **Cele nauki:**
  1. Trzymać kopię zadań w lokalnej bazie SQLite przez `drift`, na desktopie i w przeglądarce
  2. Oprzeć zmiany offline i synchronizację na `ProjectReplica` i `synchronize` z pakietu wspólnego
  3. Pokazywać stan prosto z bazy: zapytanie `watch()` w `StreamNotifier`, ekran odświeżany po każdym zapisie
  4. Chronić kopię przed równoczesnymi operacjami i przed cudzym użytkownikiem na tym samym urządzeniu
  5. Pokazać użytkownikowi, co czeka na wysłanie, i powiedzieć mu o rozwiązanych konfliktach

---

Do tej pory każda zmiana czekała na serwer. Bez sieci „Dodaj” kończyło się komunikatem „Nie udało się połączyć z serwerem”, a wpisane zadanie trzeba było zapamiętać i dodać później. Lista zadań też istniała tylko w pamięci: po ponownym uruchomieniu aplikacja bez serwera nie pokazałaby niczego.

Moduł 6.2 tutorialu backendu rozwiązał to dla klienta CLI: `ProjectReplica` trzyma kopię projektu z kolejką zmian, a `synchronize` wysyła kolejkę i pobiera zmiany innych. Ten moduł przenosi to do aplikacji. Kopia trafi do lokalnej bazy SQLite (`drift`), ekran będzie czytał ją z bazy, a synchronizacja pójdzie w tle. Na koniec zatrzymasz prawdziwy serwer, zmienisz zadania, uruchomisz go ponownie i zobaczysz, jak zmiany do niego docierają.

## 1. Plan: ekran czyta z bazy

W aplikacji z modułu 2.4 stan ekranu zadań pochodził z odpowiedzi serwera, a każda zmiana poprawiała go ręcznie (`_wstaw`, `scal`). Przy pracy bez sieci to się nie sprawdzi: zmiana musi być widoczna od razu, przetrwać zamknięcie aplikacji i trafić na serwer później. Dlatego **jedynym źródłem danych ekranu staje się lokalna baza**:

```mermaid
flowchart LR
    E["WidokZadan"] -->|"ref.watch"| Z["zadaniaProjektuProvider<br/>(StreamNotifier)"]
    Z -->|"obserwuj()<br/>(przez repozytorium)"| B[("baza drift<br/>Kopie, Zadania")]
    E -->|"dodaj, przelacz, usun"| Z
    Z -->|"zmiana lokalna"| R["RepozytoriumZadanLokalne"]
    R -->|"zapisz kopię"| B
    S["synchronizacjaProvider"] -->|"synchronizuj()"| R
    R <-->|"synchronize():<br/>kolejka, potem zmiany innych"| API["serwer"]
    B -.->|"nowy wynik zapytania"| Z
```

Zmiana lokalna i synchronizacja robią to samo: wczytują kopię, zmieniają ją i zapisują. Ekran nie musi wiedzieć, która z nich zapisała. `drift` po każdym zapisie wykonuje zapytanie ponownie i wysyła nowy wynik strumieniem, a `StreamNotifier` zamienia strumień w `AsyncValue`, tak jak `FutureProvider` zamieniał `Future`.

Trzy rzeczy z poprzednich modułów znikają, bo przejmuje je pakiet wspólny:

- **Stronicowanie.** Kopia ma cały projekt: `GET /projects/{id}/changes` bez `since` zwraca pełny stan, bez stron. Lista czyta z bazy, a nie z sieci, więc stron nie potrzebuje.
- **`KonfliktWersji`.** Zmiana nie idzie już prosto do `PATCH`, więc `409` nie trafia do ekranu. Konflikt rozwiązuje `synchronize`: pola zmienione lokalnie wygrywają, a o nadpisaniu cudzej zmiany tego samego pola mówi raport (moduł 6.2 backendu, sekcja 4).
- **Klucz idempotencji w formularzu.** `PendingCreate` ma własny klucz, zapisany w kolejce razem ze zmianą. Każda próba wysłania, także po ponownym uruchomieniu aplikacji, używa tego samego klucza.

[Moduł 2.1](01-warstwy.md) zapowiadał, że po przejściu na lokalną bazę ekrany zostaną bez zmian. Prawie tak jest: ekran nadal nie wie nic o HTTP ani o SQL, ale umowa repozytorium się zmienia (zmiany nie zwracają już wyniku z serwera), a ekran pokazuje coś nowego: co jeszcze nie dotarło na serwer.

## 2. Pakiety

Dodaj `drift` z generatorem, `drift_flutter` i `path_provider`:

```console
$ flutter pub add drift drift_flutter path_provider dev:drift_dev
Resolving dependencies in `/Users/kamil/Projects/robocze_riverpod/taskboard`...
Downloading packages...
+ charcode 1.4.0
+ drift 2.36.0
+ drift_dev 2.36.0
+ drift_flutter 0.3.1
+ jni_flutter 1.1.0
  material_color_utilities 0.13.0 (0.13.1 available)
+ path_provider 2.1.6
+ path_provider_android 2.3.1
+ path_provider_foundation 2.6.0
+ recase 4.1.0
+ sqlcipher_flutter_libs 0.7.0+eol
+ sqlite3_flutter_libs 0.6.0+eol
+ sqlparser 0.46.0
  test 1.32.0 (1.34.0 available)
  test_api 0.7.14 (0.7.16 available)
  test_core 0.6.20 (0.6.22 available)
+ yaml_edit 2.2.4
Changed 13 dependencies in `/Users/kamil/Projects/robocze_riverpod/taskboard`!
4 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
```

| Pakiet | Rola |
|---|---|
| `drift` | tabele i zapytania w Darcie, strumienie zapytań (`watch()`) |
| `drift_dev` | generator dla `build_runner`: klasy wierszy, tabel i bazy |
| `drift_flutter` | `driftDatabase()`: otwiera bazę w sposób właściwy dla platformy |
| `path_provider` | katalog danych aplikacji na desktopie |

Samego `sqlite3` na liście nie ma, bo workspace ma go już od serwera (moduł 3.1 backendu). To on dostarcza bibliotekę SQLite na desktopie, przez hook budowania (`hook/build.dart` w pakiecie `sqlite3` 3.x). Pakiety `sqlite3_flutter_libs` i `sqlcipher_flutter_libs` z dopiskiem `eol` są puste. `drift_flutter` zależy od nich tylko po to, żeby nikt nie dołączył ich starych wersji ze skryptami budowania (komentarz w jego `pubspec.yaml`).

Zmiany w `pubspec.yaml`:

```diff
   sdk: ^3.14.2
 
 dependencies:
+  drift: ^2.36.0
+  drift_flutter: ^0.3.1
   flutter:
     sdk: flutter
   flutter_riverpod: ^3.5.0
 …
   http: ^1.7.0
   intl: ^0.20.3
   material_ui: ^1.1.0
+  path_provider: ^2.1.6
   riverpod_annotation: ^4.0.8
   shared_preferences: ^2.5.6
   taskboard_shared: ^0.1.0
 …
   build_runner: ^2.17.1
   riverpod_generator: ^4.0.10
   shared_preferences_platform_interface: ^2.4.2
+  drift_dev: ^2.36.0
 
 flutter:
   uses-material-design: true
```

Moduł 3.6 backendu ostrzegał, że `drift` domyślnie zapisuje daty jako liczby i odczytuje je w czasie lokalnym. Zadanie ma `updatedAt` i `due` w UTC, więc w nowym pliku `build.yaml` obok `pubspec.yaml` włącz zapis dat jako tekstu ISO 8601. `drift` zapisuje wtedy datę UTC z `Z` na końcu i odczytuje ją z powrotem jako UTC (`SqlTypes._readDateTime` w `drift/lib/src/runtime/types/mapping.dart`):

```yaml
targets:
  $default:
    builders:
      drift_dev:
        options:
          # Daty jako tekst ISO 8601: zostają w UTC i z pełną dokładnością.
          store_date_time_values_as_text: true
```

> **Na webie:** przeglądarka nie ma SQLite, więc `drift` uruchamia go skompilowanego do WebAssembly, w osobnym wątku (web worker). Oba pliki trzeba dołożyć do katalogu `web/`, w wersji z tego samego wydania `drift` co w `pubspec.lock`:
>
> ```console
> $ curl -L -o web/sqlite3.wasm https://github.com/simolus3/drift/releases/download/drift-2.36.0/sqlite3.wasm
> $ curl -L -o web/drift_worker.js https://github.com/simolus3/drift/releases/download/drift-2.36.0/drift_worker.js
> ```
>
> Serwer musi wysyłać `sqlite3.wasm` z nagłówkiem `Content-Type: application/wasm`; `flutter run` robi to sam. `drift` wybiera sposób przechowywania bazy według tego, co umie przeglądarka. Najszybszy (OPFS) wymaga nagłówków `Cross-Origin-Opener-Policy` i `Cross-Origin-Embedder-Policy` ([dokumentacja drift](https://drift.simonbinder.eu/platforms/web/)); bez nich Chrome dostaje bazę w IndexedDB, wspólną dla wszystkich kart. Aplikacja wypisuje swój wybór do konsoli (sekcja 3). W Chrome bez tych nagłówków:
>
> ```
> Baza: WasmStorageImplementation.sharedIndexedDb, brakuje: {MissingBrowserFeature.dedicatedWorkersInSharedWorkers, MissingBrowserFeature.sharedArrayBuffers}
> ```

## 3. Baza: kopie i zadania

`ProjectReplica` ma trzy części: zadania, numer ostatniej znanej zmiany (`lastSeq`) i kolejkę zmian (`pending`). Baza dostaje dwie tabele:

- **`Kopie`**: jeden wiersz na projekt: `lastSeq`, licznik lokalnych id i kolejka. Kolejka to JSON, bo `PendingChange` to zapieczętowana hierarchia z gotowym `toJson`/`fromJson`, a kopia zawsze czyta i zapisuje kolejkę w całości. Osobna tabela kolejki nic by tu nie dała.
- **`Zadania`**: zadania kopii, kolumna na pole. Klucz główny to para `(projektId, id)`, bo lokalne id (`-1`, `-2`…) każda kopia numeruje od nowa.

Kopia ma też **właściciela**. Na jednym komputerze mogą pracować Ala i Olek. Bez właściciela Olek zobaczyłby kopię Ali z jej niewysłanymi zmianami, a synchronizacja wysłałaby je z jego tokenem. Repozytorium podaje więc e-mail zalogowanego użytkownika, a zapytanie widzi tylko jego kopie.

Tabela to klasa dziedzicząca po `Table`, kolumna to getter. `drift_dev` generuje z niej klasę wiersza; adnotacja `@DataClassName` nadaje jej nazwę, bo domyślna dla `Kopie` byłaby `KopieData`:

```dart nocheck
/// Zadania z kopii. Ujemne id: zadanie jeszcze nie dotarło na serwer.
@DataClassName('ZapisZadania')
class Zadania extends Table {
  IntColumn get projektId => integer()();
  IntColumn get id => integer()();
  TextColumn get tytul => text()();
  BoolColumn get zrobione => boolean()();
  DateTimeColumn get termin => dateTime().nullable()();
  IntColumn get wersja => integer()();
  DateTimeColumn get zmienione => dateTime()();

  @override
  Set<Column> get primaryKey => {projektId, id};
}
```

Klasa bazy ma trzy metody publiczne: `wczytaj`, `obserwuj` i `zapisz`. Obie metody odczytu korzystają z jednego zapytania: kopia złączona z jej zadaniami. Złączenie zewnętrzne (`leftOuterJoin`) zwraca wiersz kopii także wtedy, gdy nie ma ona zadań. Warunek na `uzytkownik` sprawia, że cudza kopia wygląda jak brak kopii:

```dart nocheck
  JoinedSelectStatement<HasResultSet, dynamic> _kopia(
    int projektId,
    String uzytkownik,
  ) =>
      select(kopie).join([
        leftOuterJoin(zadania, zadania.projektId.equalsExp(kopie.projektId)),
      ])..where(
        kopie.projektId.equals(projektId) & kopie.uzytkownik.equals(uzytkownik),
      );

  Future<ProjectReplica> wczytaj(int projektId, String uzytkownik) async =>
      _replika(projektId, await _kopia(projektId, uzytkownik).get());

  /// Kopia po każdej zmianie w tabelach, z której zapytanie czyta.
  Stream<ProjectReplica> obserwuj(int projektId, String uzytkownik) => _kopia(
    projektId,
    uzytkownik,
  ).watch().map((wiersze) => _replika(projektId, wiersze));
```

### Jak to działa

`get()` wykonuje zapytanie raz. `watch()` zwraca strumień: pierwszy wynik od razu, a potem nowy po każdym zapisie do tabel, z których zapytanie czyta (tutaj `kopie` i `zadania`). `drift` śledzi tabele, a nie wiersze, więc zapis innego projektu też wywoła ponowne zapytanie. Wynik będzie taki sam, a koszt przy kilkudziesięciu zadaniach jest pomijalny.

`zapisz` zapisuje całą kopię w transakcji: wiersz kopii (`insertOnConflictUpdate`, czyli wstaw albo zastąp), a zadania usuwa i wstawia od nowa. Strumienie dostają powiadomienie po zatwierdzeniu transakcji, więc ekran nigdy nie zobaczy kopii w połowie zapisu. Licznik lokalnych id jest w `ProjectReplica` prywatny; dostępny jest tylko przez `toJson()`, i stamtąd go bierzemy:

```dart nocheck
        final json = kopia.toJson();
        await into(kopie).insertOnConflictUpdate(
          KopieCompanion.insert(
            projektId: Value(kopia.projectId),
            uzytkownik: uzytkownik,
            ostatniaZmiana: Value(kopia.lastSeq),
            nastepneLokalneId: json['nextLocalId'] as int,
            kolejka: jsonEncode(json['pending']),
          ),
        );
```

`KopieCompanion.insert` to wygenerowana klasa „wiersza do zapisu”. Kolumny bez wartości domyślnej są w niej wymagane, a pozostałe opakowuje `Value`, żeby odróżnić „ustaw `null`” od „nie ustawiaj”. `_replika` robi drogę odwrotną: z wierszy zapytania składa `ProjectReplica` przez `fromJson`, jedyny konstruktor, który ustawia licznik lokalnych id.

### Gdzie leży plik

`driftDatabase` z `drift_flutter` otwiera bazę o podanej nazwie. Na desktopie domyślnie w katalogu z `getApplicationDocumentsDirectory()`, a to na Linuksie katalog dokumentów użytkownika (`~/Documents`, według `path_provider_linux`). Plik bazy aplikacji nie powinien leżeć między dokumentami, więc `databaseDirectory` wskazuje `getApplicationSupportDirectory()`: na Linuksie `~/.local/share/<id aplikacji>`, na macOS katalog `Application Support` w kontenerze aplikacji. W przeglądarce nazwa wskazuje bazę w magazynie przeglądarki. `onResult` wypisuje, który magazyn wybrał `drift` (sekcja 2).

Baza to infrastruktura jak połączenie HTTP: jedna na aplikację, `keepAlive`, zamykana razem z kontenerem. Utwórz `lib/dane/baza.dart`:

<details><summary>Pełny plik: <code>lib/dane/baza.dart</code> (163 linie)</summary>

```dart
// plik: lib/dane/baza.dart
import 'dart:convert';

import 'package:drift/drift.dart';
import 'package:drift_flutter/drift_flutter.dart';
import 'package:flutter/foundation.dart';
import 'package:path_provider/path_provider.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

part 'baza.g.dart';

/// Kopia projektu: czyja jest, numer ostatniej zmiany z serwera i kolejka
/// zmian zrobionych lokalnie.
@DataClassName('ZapisKopii')
class Kopie extends Table {
  IntColumn get projektId => integer()();

  /// E-mail właściciela. Inny użytkownik tego urządzenia nie zobaczy
  /// cudzej kopii ani nie wyśle cudzej kolejki.
  TextColumn get uzytkownik => text()();

  /// `lastSeq` z ProjectReplica; null: stanu projektu jeszcze nie pobrano.
  IntColumn get ostatniaZmiana => integer().nullable()();

  IntColumn get nastepneLokalneId => integer()();

  /// Kolejka PendingChange jako JSON, zawsze czytana i zapisywana w całości.
  TextColumn get kolejka => text()();

  @override
  Set<Column> get primaryKey => {projektId};
}

/// Zadania z kopii. Ujemne id: zadanie jeszcze nie dotarło na serwer.
@DataClassName('ZapisZadania')
class Zadania extends Table {
  IntColumn get projektId => integer()();
  IntColumn get id => integer()();
  TextColumn get tytul => text()();
  BoolColumn get zrobione => boolean()();
  DateTimeColumn get termin => dateTime().nullable()();
  IntColumn get wersja => integer()();
  DateTimeColumn get zmienione => dateTime()();

  @override
  Set<Column> get primaryKey => {projektId, id};
}

/// Lokalna baza aplikacji: kopie projektów do pracy bez sieci.
@DriftDatabase(tables: [Kopie, Zadania])
class BazaTablicy extends _$BazaTablicy {
  BazaTablicy(super.polaczenie);

  @override
  int get schemaVersion => 1;

  /// Kopia z zadaniami w jednym zapytaniu. Złączenie zewnętrzne: kopia
  /// bez zadań to wciąż jeden wiersz.
  JoinedSelectStatement<HasResultSet, dynamic> _kopia(
    int projektId,
    String uzytkownik,
  ) =>
      select(kopie).join([
        leftOuterJoin(zadania, zadania.projektId.equalsExp(kopie.projektId)),
      ])..where(
        kopie.projektId.equals(projektId) & kopie.uzytkownik.equals(uzytkownik),
      );

  Future<ProjectReplica> wczytaj(int projektId, String uzytkownik) async =>
      _replika(projektId, await _kopia(projektId, uzytkownik).get());

  /// Kopia po każdej zmianie w tabelach, z której zapytanie czyta.
  Stream<ProjectReplica> obserwuj(int projektId, String uzytkownik) => _kopia(
    projektId,
    uzytkownik,
  ).watch().map((wiersze) => _replika(projektId, wiersze));

  /// Zapisuje całą kopię w jednej transakcji: obserwatorzy zobaczą stan
  /// po zapisie, nigdy w połowie.
  Future<void> zapisz(ProjectReplica kopia, String uzytkownik) =>
      transaction(() async {
        // ProjectReplica nie udostępnia licznika lokalnych id ani kolejki
        // w postaci JSON inaczej niż przez toJson().
        final json = kopia.toJson();
        await into(kopie).insertOnConflictUpdate(
          KopieCompanion.insert(
            projektId: Value(kopia.projectId),
            uzytkownik: uzytkownik,
            ostatniaZmiana: Value(kopia.lastSeq),
            nastepneLokalneId: json['nextLocalId'] as int,
            kolejka: jsonEncode(json['pending']),
          ),
        );
        await (delete(
          zadania,
        )..where((z) => z.projektId.equals(kopia.projectId))).go();
        await batch(
          (b) => b.insertAll(zadania, [
            for (final z in kopia.tasks.values)
              ZadaniaCompanion.insert(
                projektId: kopia.projectId,
                id: z.id,
                tytul: z.title,
                zrobione: z.done,
                termin: Value(z.due),
                wersja: z.version,
                zmienione: z.updatedAt,
              ),
          ]),
        );
      });

  ProjectReplica _replika(int projektId, List<TypedResult> wiersze) {
    // Brak wiersza: kopii nie ma albo należy do innego użytkownika.
    if (wiersze.isEmpty) return ProjectReplica(projektId);
    final zapis = wiersze.first.readTable(kopie);
    return ProjectReplica.fromJson({
        'projectId': projektId,
        'lastSeq': zapis.ostatniaZmiana,
        'nextLocalId': zapis.nastepneLokalneId,
        'tasks': const <Object?>[],
        'pending': jsonDecode(zapis.kolejka),
      })
      ..tasks.addAll({
        for (final wiersz in wiersze)
          if (wiersz.readTableOrNull(zadania) case final z?)
            z.id: Task(
              id: z.id,
              projectId: projektId,
              title: z.tytul,
              done: z.zrobione,
              due: z.termin,
              version: z.wersja,
              updatedAt: z.zmienione,
            ),
      });
  }
}

/// Baza na dysku: na desktopie plik tablica.sqlite w katalogu danych
/// aplikacji, w przeglądarce SQLite skompilowany do WebAssembly.
@Riverpod(keepAlive: true)
BazaTablicy baza(Ref ref) {
  final baza = BazaTablicy(
    driftDatabase(
      name: 'tablica',
      // Domyślny katalog dokumentów to na Linuksie ~/Documents.
      native: const DriftNativeOptions(
        databaseDirectory: getApplicationSupportDirectory,
      ),
      web: DriftWebOptions(
        sqlite3Wasm: Uri.parse('sqlite3.wasm'),
        driftWorker: Uri.parse('drift_worker.js'),
        onResult: (wynik) => debugPrint(
          'Baza: ${wynik.chosenImplementation}, '
          'brakuje: ${wynik.missingFeatures}',
        ),
      ),
    ),
  );
  ref.onDispose(baza.close);
  return baza;
}
```

</details>

Wygeneruj kod:

```console
$ dart run build_runner build
…
  0s drift_dev on 172 inputs: 43 skipped, 87 output, 42 no-op
…
  Built with build_runner/aot in 20s; wrote 113 outputs.
```

`drift_dev` i `riverpod_generator` piszą do tego samego `baza.g.dart`. Oba są „dzielonymi” generatorami `source_gen`, których wyniki skleja jeden `combining_builder` (`drift_dev/build.yaml`), więc tabela i provider mogą być w jednym pliku.

## 4. Repozytorium na kopii lokalnej

### Nowa umowa

Interfejs repozytorium zadań zmienia się najbardziej. Zmiany nie zwracają zadania z serwera, bo serwer może być nieosiągalny. Ekran nie pobiera stron, tylko obserwuje kopię. Dochodzi `synchronizuj`. `KopiaZadan` mówi ekranowi wszystko, czego potrzebuje: zadania w kolejności, które z nich czekają na wysłanie, ile zmian czeka (także usunięć, których na liście już nie widać) i czy kopia ma już stan z serwera. Zmień `lib/domena/repozytoria.dart`:

```diff
-import 'package:taskboard_shared/taskboard_shared.dart' show newIdempotencyKey;
-
 import 'model.dart';
 
 /// Projekty zalogowanego użytkownika.
 …
   Future<List<Project>> pobierzProjekty();
 }
 
-/// Strona listy zadań. [nastepna] to kursor kolejnej strony; null oznacza
-/// koniec listy.
-typedef StronaZadan = ({List<Task> zadania, String? nastepna});
+/// Lokalna kopia zadań projektu, tak jak widzi ją ekran.
+typedef KopiaZadan = ({
+  /// Zadania z serwera po id, potem nowe, w kolejności dodania.
+  List<Task> zadania,
 
-/// Zadania w projektach.
+  /// Id zadań, których zmiana czeka na wysłanie.
+  Set<int> niewyslane,
+
+  /// Ile zmian czeka w kolejce (także usunięcia).
+  int oczekujace,
+
+  /// Czy kopia ma już stan z serwera.
+  bool pobrana,
+});
+
+/// Co zrobiła synchronizacja. [konflikty]: opisy dla logu, po polsku,
+/// z pakietu wspólnego.
+typedef WynikSynchronizacji = ({int wyslane, List<String> konflikty});
+
+/// Zadania w projektach. Zmiany trafiają najpierw do lokalnej kopii,
+/// a na serwer przy synchronizacji, więc działają też bez sieci.
 abstract interface class RepozytoriumZadan {
-  /// Pierwsza strona albo, z [kursor], strona po nim.
-  Future<StronaZadan> pobierzStrone(int projektId, {String? kursor});
+  /// Kopia projektu: od razu, a potem po każdej zmianie.
+  Stream<KopiaZadan> obserwuj(int projektId);
 
-  Future<Task> pobierzZadanie(int id);
+  /// Nowe zadanie w kopii. Rzuca [NiepoprawneDane], gdy tytuł jest pusty
+  /// albo za długi.
+  Future<void> dodaj(int projektId, String tytul);
 
-  /// Nowe zadanie. Ten sam [klucz] przy powtórzeniu (np. po błędzie sieci)
-  /// nie utworzy drugiego zadania. Rzuca [NiepoprawneDane].
-  Future<Task> dodaj(int projektId, String tytul, {String? klucz});
+  Future<void> ustawZrobione(int projektId, int id, {required bool zrobione});
 
-  /// Zmiana z wersją, którą widział użytkownik. Rzuca [KonfliktWersji],
-  /// gdy ktoś zmienił zadanie w międzyczasie.
-  Future<Task> ustawZrobione(Task zadanie, {required bool zrobione});
+  Future<void> usun(int projektId, int id);
 
-  /// Usuwa zadanie. Zadanie, którego już nie ma, to też sukces.
-  Future<void> usun(int id);
+  /// Wysyła kolejkę zmian i pobiera zmiany innych. Rzuca, gdy serwer
+  /// nie odpowiada; niewysłane zmiany zostają wtedy w kolejce.
+  Future<WynikSynchronizacji> synchronizuj(int projektId);
 }
 
-/// Klucz jednej operacji użytkownika: powtórzenia tej operacji
-/// wysyłają ten sam klucz.
-String nowyKluczOperacji() => newIdempotencyKey();
-
-/// Zadanie zmieniło się na serwerze, odkąd je pobrano.
-class KonfliktWersji implements Exception {
-  const KonfliktWersji(this.zadanieId);
-
-  final int zadanieId;
-
-  @override
-  String toString() => 'KonfliktWersji: zadanie $zadanieId zmieniło się';
-}
-
-/// Serwer odrzucił dane (422). [pola] to nazwy pól z błędami, np. `title`.
+/// Dane odrzucone przez walidację. [pola] to nazwy pól z błędami,
+/// np. `title`.
 class NiepoprawneDane implements Exception {
   const NiepoprawneDane(this.pola);
 
```

<details><summary>Pełny plik po zmianach: <code>lib/domena/repozytoria.dart</code> (55 linii)</summary>

```dart
// plik: lib/domena/repozytoria.dart
import 'model.dart';

/// Projekty zalogowanego użytkownika.
abstract interface class RepozytoriumProjektow {
  Future<List<Project>> pobierzProjekty();
}

/// Lokalna kopia zadań projektu, tak jak widzi ją ekran.
typedef KopiaZadan = ({
  /// Zadania z serwera po id, potem nowe, w kolejności dodania.
  List<Task> zadania,

  /// Id zadań, których zmiana czeka na wysłanie.
  Set<int> niewyslane,

  /// Ile zmian czeka w kolejce (także usunięcia).
  int oczekujace,

  /// Czy kopia ma już stan z serwera.
  bool pobrana,
});

/// Co zrobiła synchronizacja. [konflikty]: opisy dla logu, po polsku,
/// z pakietu wspólnego.
typedef WynikSynchronizacji = ({int wyslane, List<String> konflikty});

/// Zadania w projektach. Zmiany trafiają najpierw do lokalnej kopii,
/// a na serwer przy synchronizacji, więc działają też bez sieci.
abstract interface class RepozytoriumZadan {
  /// Kopia projektu: od razu, a potem po każdej zmianie.
  Stream<KopiaZadan> obserwuj(int projektId);

  /// Nowe zadanie w kopii. Rzuca [NiepoprawneDane], gdy tytuł jest pusty
  /// albo za długi.
  Future<void> dodaj(int projektId, String tytul);

  Future<void> ustawZrobione(int projektId, int id, {required bool zrobione});

  Future<void> usun(int projektId, int id);

  /// Wysyła kolejkę zmian i pobiera zmiany innych. Rzuca, gdy serwer
  /// nie odpowiada; niewysłane zmiany zostają wtedy w kolejce.
  Future<WynikSynchronizacji> synchronizuj(int projektId);
}

/// Dane odrzucone przez walidację. [pola] to nazwy pól z błędami,
/// np. `title`.
class NiepoprawneDane implements Exception {
  const NiepoprawneDane(this.pola);

  final Set<String> pola;

  @override
  String toString() => 'NiepoprawneDane: $pola';
}
```

</details>

`NiepoprawneDane` zostaje, choć zgłasza go teraz walidacja w aplikacji, a nie serwer (dalej w tej sekcji). `StronaZadan`, `KonfliktWersji` i `nowyKluczOperacji` znikają.

### Jedna operacja naraz

Każda operacja na kopii ma ten sam kształt: wczytaj z bazy, zmień, zapisz. Dwie takie operacje w tym samym czasie gubią zmiany. Synchronizacja wczytuje kopię i czeka na serwer; w tym czasie użytkownik dodaje zadanie i zapisuje kopię z nowym zadaniem; synchronizacja kończy się i zapisuje swoją kopię, wczytaną przed dodaniem. Nowe zadanie znika z bazy i z kolejki (ćwiczenie 1 sprawdza to testem).

Repozytorium układa więc operacje w kolejkę. `_ostatnia` to przyszłość ostatniej operacji, a każda nowa startuje dopiero po niej. Błąd jednej operacji wraca do tego, kto ją zlecił, ale nie blokuje następnych (`onError` w łańcuchu):

```dart nocheck
  Future<void> _ostatnia = Future.value();

  Future<T> _poKolei<T>(Future<T> Function() operacja) {
    final wynik = _ostatnia.then((_) => operacja());
    _ostatnia = wynik.then((_) {}, onError: (Object _) {});
    return wynik;
  }
```

Cena: zmiana lokalna czeka na koniec trwającej synchronizacji. Gdy serwer nie działa, połączenie zostaje odrzucone od razu i `TaskboardApi` kończy trzy próby w ułamku sekundy. Gdy sieć nie odpowiada wcale, `TaskboardApi` czeka do 15 sekund na każdą próbę, a dodanie zadania czekałoby razem z nim. Na tę sytuację pomógłby krótszy limit czasu synchronizacji; ten moduł go nie dodaje.

### Zmiany lokalne

Zmiana lokalna to wywołanie metody `ProjectReplica` w `_zmien`. Dodawanie ma jeden dodatkowy krok: walidację. Z serwerem w zasięgu za długi tytuł wracał od razu jako `422` (moduł 2.4). Bez sieci serwer zobaczy go dopiero przy synchronizacji, a `synchronize` nie łapie `422` przy tworzeniu zadania: wyjątek przerwie synchronizację, a zmiana zostanie na początku kolejki. Każda następna synchronizacja potknie się o nią tak samo i nic za nią nie dotrze na serwer (ćwiczenie 3). Repozytorium sprawdza więc tytuł przed dodaniem do kolejki, funkcją `validateNewTask` z pakietu wspólnego, czyli tymi samymi regułami, których używa serwer:

```dart nocheck
  @override
  Future<void> dodaj(int projektId, String tytul) async {
    final zadanie = NewTask(title: tytul.trim());
    // Bez sieci serwer sprawdzi tytuł dopiero przy synchronizacji, więc
    // sprawdzamy go od razu, tymi samymi regułami z pakietu wspólnego.
    final bledy = validateNewTask(zadanie);
    if (bledy.isNotEmpty) {
      throw NiepoprawneDane({for (final blad in bledy) blad.field});
    }
    await _zmien(projektId, (kopia) => kopia.add(zadanie));
  }
```

`ustawZrobione` i `usun` sprawdzają, czy zadanie jest w kopii, bo `ProjectReplica.update` i `delete` rzucają `ArgumentError` dla nieznanego id. Zadanie mogło zniknąć między narysowaniem wiersza a kliknięciem, np. gdy dwa szybkie kliknięcia usuwają je dwa razy.

### Synchronizacja

`synchronize` z pakietu wspólnego robi całą pracę: wysyła kolejkę po kolei, a potem pobiera zmiany innych od `lastSeq`. Reaguje przy tym tak, jak aplikacja z modułu 2.4: `404` przy usuwaniu to sukces, `PendingCreate` wysyła swój klucz idempotencji, a `409` rozwiązuje na poziomie pól (moduł 6.2 backendu). Repozytorium dokłada jedno: zapis kopii **także po błędzie**. Jeśli serwer przyjął dwie zmiany z trzech i zniknął, te dwie zostały już usunięte z kolejki w pamięci. Bez zapisu wróciłyby z bazy przy następnej synchronizacji i poszły drugi raz:

```dart nocheck
  @override
  Future<WynikSynchronizacji> synchronizuj(int projektId) => _poKolei(() async {
    final kopia = await _baza.wczytaj(projektId, uzytkownik);
    try {
      final raport = await synchronize(_api, kopia);
      return (wyslane: raport.pushed, konflikty: raport.conflicts);
    } finally {
      // Także po błędzie: zmiany wysłane przed nim zniknęły już
      // z kolejki i nie mogą do niej wrócić.
      await _baza.zapisz(kopia, uzytkownik);
    }
  });
```

`_widok` zamienia `ProjectReplica` w `KopiaZadan`. Zbiór `niewyslane` powstaje z kolejki: każda zmiana wskazuje swoje zadanie, a `switch` po zapieczętowanym `PendingChange` musi obsłużyć wszystkie trzy przypadki.

### Provider i właściciel

Provider repozytorium potrzebuje e-maila z sesji, ale tylko e-maila: odświeżenie tokenów czy chwilowe `AsyncLoading` sesji nie powinny tworzyć nowego repozytorium. Dlatego `select`. Gdy zaloguje się ktoś inny, provider tworzy nowe repozytorium z nowym właścicielem, a ekrany, które go obserwują, przeliczają się z nim:

```dart nocheck
  final email = ref.watch(
    sesjaProvider.select(
      (sesja) => switch (sesja.value) {
        Zalogowany(:final email) => email,
        _ => '', // bez sesji: pusty właściciel, nie pasuje do żadnej kopii
      },
    ),
  );
```

> **Pułapka:** w pliku z samym `riverpod_annotation` metody `select` nie ma:
>
> ```
> error • The method 'select' isn't defined for the type 'SesjaProvider'. Try correcting the name to the name of an existing method, or defining a method named 'select' • lib/dane/repozytorium_zadan.dart:109:19 • undefined_method
> ```
>
> `select` to rozszerzenie `ProviderListenableSelect`. Eksportuje je `flutter_riverpod` (i `riverpod`), ale nie `riverpod_annotation`. Widgety importują `flutter_riverpod`, więc tam problem się nie pojawia. Tutaj wystarczy import z `show ProviderListenableSelect`.

Utwórz `lib/dane/repozytorium_zadan.dart`:

<details><summary>Pełny plik: <code>lib/dane/repozytorium_zadan.dart</code> (123 linie)</summary>

```dart
// plik: lib/dane/repozytorium_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart'
    show ProviderListenableSelect;
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../domena/repozytoria.dart';
import '../sesja/sesja.dart';
import 'api.dart';
import 'baza.dart';

part 'repozytorium_zadan.g.dart';

/// Zadania w lokalnej kopii (ProjectReplica z pakietu wspólnego), zapisanej
/// w bazie. Z serwerem rozmawia tylko [synchronizuj].
class RepozytoriumZadanLokalne implements RepozytoriumZadan {
  RepozytoriumZadanLokalne(this._baza, this._api, {required this.uzytkownik});

  final BazaTablicy _baza;
  final TaskboardApi _api;

  /// Właściciel kopii w bazie: e-mail zalogowanego użytkownika.
  final String uzytkownik;

  /// Ostatnia operacja na kopii. Każda następna czeka, aż ta się skończy:
  /// dwie operacje „wczytaj, zmień, zapisz” naraz zgubiłyby jedną zmianę.
  Future<void> _ostatnia = Future.value();

  Future<T> _poKolei<T>(Future<T> Function() operacja) {
    final wynik = _ostatnia.then((_) => operacja());
    _ostatnia = wynik.then((_) {}, onError: (Object _) {});
    return wynik;
  }

  @override
  Stream<KopiaZadan> obserwuj(int projektId) =>
      _baza.obserwuj(projektId, uzytkownik).map(_widok);

  @override
  Future<void> dodaj(int projektId, String tytul) async {
    final zadanie = NewTask(title: tytul.trim());
    // Bez sieci serwer sprawdzi tytuł dopiero przy synchronizacji, więc
    // sprawdzamy go od razu, tymi samymi regułami z pakietu wspólnego.
    final bledy = validateNewTask(zadanie);
    if (bledy.isNotEmpty) {
      throw NiepoprawneDane({for (final blad in bledy) blad.field});
    }
    await _zmien(projektId, (kopia) => kopia.add(zadanie));
  }

  @override
  Future<void> ustawZrobione(int projektId, int id, {required bool zrobione}) =>
      _zmien(projektId, (kopia) {
        // Zadania mogło już nie być (np. usunięte w innej karcie).
        if (kopia.tasks.containsKey(id)) {
          kopia.update(id, TaskPatch(done: zrobione));
        }
      });

  @override
  Future<void> usun(int projektId, int id) => _zmien(projektId, (kopia) {
    if (kopia.tasks.containsKey(id)) kopia.delete(id);
  });

  Future<void> _zmien(int projektId, void Function(ProjectReplica) zmiana) =>
      _poKolei(() async {
        final kopia = await _baza.wczytaj(projektId, uzytkownik);
        zmiana(kopia);
        await _baza.zapisz(kopia, uzytkownik);
      });

  @override
  Future<WynikSynchronizacji> synchronizuj(int projektId) => _poKolei(() async {
    final kopia = await _baza.wczytaj(projektId, uzytkownik);
    try {
      final raport = await synchronize(_api, kopia);
      return (wyslane: raport.pushed, konflikty: raport.conflicts);
    } finally {
      // Także po błędzie: zmiany wysłane przed nim zniknęły już
      // z kolejki i nie mogą do niej wrócić.
      await _baza.zapisz(kopia, uzytkownik);
    }
  });

  static KopiaZadan _widok(ProjectReplica kopia) => (
    zadania: kopia.tasks.values.toList()..sort(_wKolejnosci),
    niewyslane: {
      for (final zmiana in kopia.pending)
        switch (zmiana) {
          PendingCreate(:final localId) => localId,
          PendingUpdate(:final taskId) ||
          PendingDelete(:final taskId) => taskId,
        },
    },
    oczekujace: kopia.pending.length,
    pobrana: kopia.lastSeq != null,
  );

  /// Zadania z serwera po id, a za nimi nowe (id -1, -2, …).
  static int _wKolejnosci(Task a, Task b) => switch ((a.id < 0, b.id < 0)) {
    (false, true) => -1,
    (true, false) => 1,
    _ => a.id.abs().compareTo(b.id.abs()),
  };
}

/// Repozytorium zalogowanego użytkownika. Inny użytkownik dostaje nowe
/// repozytorium, które widzi tylko jego kopie.
@Riverpod(keepAlive: true)
RepozytoriumZadan repozytoriumZadan(Ref ref) {
  final email = ref.watch(
    sesjaProvider.select(
      (sesja) => switch (sesja.value) {
        Zalogowany(:final email) => email,
        _ => '', // bez sesji: pusty właściciel, nie pasuje do żadnej kopii
      },
    ),
  );
  return RepozytoriumZadanLokalne(
    ref.watch(bazaProvider),
    ref.watch(apiProvider),
    uzytkownik: email,
  );
}
```

</details>

Z `lib/dane/repozytoria_api.dart` znika implementacja zadań przez REST razem z providerem; zostają projekty:

```diff
   Future<List<Project>> pobierzProjekty() => _api.listProjects();
 }
 
-/// Zadania przez REST. Tłumaczy odpowiedzi HTTP na język domeny.
-class RepozytoriumZadanApi implements RepozytoriumZadan {
-  RepozytoriumZadanApi(this._api);
-
-  final TaskboardApi _api;
-
-  @override
-  Future<StronaZadan> pobierzStrone(int projektId, {String? kursor}) async {
-    final strona = await _api.listTasks(projektId, cursor: kursor);
-    return (zadania: strona.items, nastepna: strona.nextCursor);
-  }
-
-  @override
-  Future<Task> pobierzZadanie(int id) => _api.getTask(id);
-
-  @override
-  Future<Task> dodaj(int projektId, String tytul, {String? klucz}) async {
-    try {
-      return await _api.createTask(
-        projektId,
-        NewTask(title: tytul),
-        idempotencyKey: klucz,
-      );
-    } on ApiException catch (e) {
-      if (e.status == 422) {
-        throw NiepoprawneDane({
-          for (final blad in e.problem.errors) blad.field,
-        });
-      }
-      rethrow;
-    }
-  }
-
-  @override
-  Future<Task> ustawZrobione(Task zadanie, {required bool zrobione}) async {
-    try {
-      return await _api.updateTask(
-        zadanie.id,
-        TaskPatch(done: zrobione, version: zadanie.version),
-      );
-    } on ApiException catch (e) {
-      if (e.status == 409) throw KonfliktWersji(zadanie.id);
-      rethrow;
-    }
-  }
-
-  @override
-  Future<void> usun(int id) async {
-    try {
-      await _api.deleteTask(id);
-    } on ApiException catch (e) {
-      // Zadania już nie ma (ktoś je usunął): cel osiągnięty.
-      if (e.status != 404) rethrow;
-    }
-  }
-}
-
 @Riverpod(keepAlive: true)
 RepozytoriumProjektow repozytoriumProjektow(Ref ref) =>
     RepozytoriumProjektowApi(ref.watch(apiProvider));
-
-@Riverpod(keepAlive: true)
-RepozytoriumZadan repozytoriumZadan(Ref ref) =>
-    RepozytoriumZadanApi(ref.watch(apiProvider));
```

<details><summary>Pełny plik po zmianach: <code>lib/dane/repozytoria_api.dart</code> (21 linii)</summary>

```dart
// plik: lib/dane/repozytoria_api.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../domena/repozytoria.dart';
import 'api.dart';

part 'repozytoria_api.g.dart';

/// Projekty przez REST.
class RepozytoriumProjektowApi implements RepozytoriumProjektow {
  RepozytoriumProjektowApi(this._api);

  final TaskboardApi _api;

  @override
  Future<List<Project>> pobierzProjekty() => _api.listProjects();
}

@Riverpod(keepAlive: true)
RepozytoriumProjektow repozytoriumProjektow(Ref ref) =>
    RepozytoriumProjektowApi(ref.watch(apiProvider));
```

</details>

## 5. Providery ekranu: strumień i synchronizacja

`ZadaniaProjektu` zostaje rodziną po `projektId`, ale `build` zwraca teraz `Stream`. Generator robi z takiej klasy `StreamNotifier`: provider ma typ `ZadaniaProjektuProvider extends $StreamNotifierProvider<ZadaniaProjektu, KopiaZadan>`, a stan to `AsyncValue<KopiaZadan>`, aktualizowany każdą wartością strumienia. Notifier nie ustawia już stanu sam: dodaje zmianę do kopii, a nowy stan przychodzi z bazy. `_wstaw`, `scal` i `wczytajWiecej` przestają być potrzebne.

Po każdej zmianie notifier zleca synchronizację, ale na nią nie czeka. `unawaited` mówi czytelnikowi i analizatorowi, że to zamierzone: użytkownik widzi swoją zmianę od razu, a brak sieci nie jest błędem tej zmiany, tylko stanem synchronizacji.

`Synchronizacja` to drugi notifier, też rodzina po `projektId`. `build` synchronizuje przy pierwszym użyciu, czyli przy otwarciu ekranu. `synchronizuj()` robi to ponownie, na żądanie albo po zmianie. Ustawia przy tym `state = const AsyncLoading()`, a Riverpod 3 przenosi do niego poprzednią wartość albo błąd: przy ustawianiu stanu notifiera `AsyncLoading` przechodzi przez `copyWithPrevious` (`asyncTransition` w `riverpod/lib/src/core/element.dart`). Pasek synchronizacji może więc pokazać postęp, a lista nie znika. Test `nowe zadanie: od razu w kopii…` sprawdza, że po nieudanej próbie stan w trakcie następnej to `AsyncLoading` z poprzednim błędem. Zmień `lib/ui/zadania/zadania_projektu.dart`:

```dart
// plik: lib/ui/zadania/zadania_projektu.dart
import 'dart:async';

import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/repozytorium_zadan.dart';
import '../../domena/model.dart';
import '../../domena/repozytoria.dart';

part 'zadania_projektu.g.dart';

/// Zadania jednego projektu z lokalnej kopii. Stan płynie z bazy: każda
/// zmiana, lokalna czy z synchronizacji, daje nową wartość strumienia.
@riverpod
class ZadaniaProjektu extends _$ZadaniaProjektu {
  @override
  Stream<KopiaZadan> build(int projektId) =>
      ref.watch(repozytoriumZadanProvider).obserwuj(projektId);

  RepozytoriumZadan get _repozytorium => ref.read(repozytoriumZadanProvider);

  Future<void> dodaj(String tytul) async {
    await _repozytorium.dodaj(projektId, tytul);
    _wyslij();
  }

  Future<void> przelacz(Task zadanie) async {
    await _repozytorium.ustawZrobione(
      projektId,
      zadanie.id,
      zrobione: !zadanie.done,
    );
    _wyslij();
  }

  Future<void> usun(Task zadanie) async {
    await _repozytorium.usun(projektId, zadanie.id);
    _wyslij();
  }

  /// Zmiana jest już w kopii; na serwer pójdzie w tle. Bez `await`:
  /// użytkownik nie czeka na sieć, a jej brak nie jest błędem zmiany.
  void _wyslij() {
    if (!ref.mounted) return;
    unawaited(
      ref.read(synchronizacjaProvider(projektId).notifier).synchronizuj(),
    );
  }
}

/// Synchronizacja kopii projektu z serwerem: przy otwarciu ekranu, po
/// każdej zmianie i na żądanie. Stan to wynik ostatniej próby.
@riverpod
class Synchronizacja extends _$Synchronizacja {
  @override
  Future<WynikSynchronizacji> build(int projektId) =>
      ref.watch(repozytoriumZadanProvider).synchronizuj(projektId);

  /// Ponowna synchronizacja. Do jej końca stan zachowuje poprzedni wynik.
  Future<void> synchronizuj() async {
    state = const AsyncLoading();
    final wynik = await AsyncValue.guard(
      () => ref.read(repozytoriumZadanProvider).synchronizuj(projektId),
    );
    if (ref.mounted) state = wynik;
  }
}
```

Oba providery są `autoDispose` (domyślnie z `@riverpod`): po wyjściu z ekranu znikają, a strumień zapytania zostaje zamknięty. Synchronizacja w toku dokończy się w repozytorium (jest `keepAlive`), tylko jej wyniku nikt już nie pokaże.

## 6. Ekran: co czeka na wysłanie

Ekran zmienia się w czterech miejscach:

1. **Treść listy** zależy od dwóch providerów naraz. `switch` na rekordzie `(zadania, stanSynchronizacji)` wybiera: listę, gdy kopia ma stan z serwera (albo choć zadania dodane bez sieci), błąd, gdy pierwszej kopii nie udało się pobrać, a w pozostałych przypadkach wskaźnik ładowania.
2. **`PasekSynchronizacji`** pod polem nowego zadania: pasek postępu w trakcie synchronizacji, a po błędzie opis błędu, liczba zmian w kolejce i przycisk „Synchronizuj”. Przycisk z ikoną `sync` w pasku aplikacji zastępuje „Odśwież”.
3. **Wiersz** zadania, którego zmiana czeka, ma podpis „Czeka na wysłanie”.
4. **Konflikty**: `ref.listen` na synchronizacji pokazuje SnackBar, gdy raport zawiera konflikty. Opisy z pakietu wspólnego są po polsku i dla programisty, więc zgodnie z zasadą z modułu 2.4 trafiają do logu, a użytkownik dostaje zdanie z ARB.

```dart nocheck
    ref.listen(synchronizacja, (_, stan) {
      if (stan case AsyncData(value: (:final konflikty, wyslane: _))
          when konflikty.isNotEmpty) {
        for (final konflikt in konflikty) {
          debugPrint('Synchronizacja: $konflikt');
        }
        ScaffoldMessenger.of(
          context,
        ).showSnackBar(SnackBar(content: Text(context.l10n.zadaniaKonflikty)));
      }
    });
```

Wzorzec `AsyncData(...)` pasuje tylko do zakończonej synchronizacji. `AsyncLoading` z poprzednim wynikiem ma ten sam `value`, więc warunek na samo `stan.value` pokazałby komunikat drugi raz, na początku następnej synchronizacji.

Pasek wybiera z kopii tylko liczbę oczekujących zmian (`select`), żeby nie przebudowywać się przy każdej zmianie listy:

```dart nocheck
    final synchronizacja = ref.watch(synchronizacjaProvider(projektId));
    final oczekujace = ref.watch(
      zadaniaProjektuProvider(projektId)
          .select((kopia) => kopia.value?.oczekujace ?? 0),
    );
    if (synchronizacja.isLoading) return const LinearProgressIndicator();
```

Kolejność sprawdzeń ma znaczenie: `AsyncLoading` po błędzie ma też `hasError`, więc `isLoading` musi być pierwsze.

Z ekranu znikają `PrzyciskWiecej` i klucz w `PoleNowegoZadania`. Formularz łapie `NiepoprawneDane` jak dotąd, tylko teraz zgłasza go walidacja w repozytorium. Pełny plik po zmianach:

<details><summary>Pełny plik po zmianach: <code>lib/ui/zadania/ekran_zadan.dart</code> (296 linii)</summary>

```dart
// plik: lib/ui/zadania/ekran_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../domena/repozytoria.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import '../projekty/projekty.dart';
import 'zadania_projektu.dart';

class EkranZadan extends ConsumerWidget {
  const EkranZadan({super.key, required this.projektId});

  final int projektId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Adres niesie tylko id: nazwę i rolę bierzemy z listy projektów.
    return switch (ref.watch(projektProvider(projektId))) {
      AsyncValue(:final value, hasValue: true) when value != null => WidokZadan(
        projekt: value,
      ),
      AsyncValue(hasValue: true) => Scaffold(
        appBar: AppBar(),
        body: Center(child: Text(context.l10n.zadaniaBrakProjektu)),
      ),
      AsyncError(:final error, isLoading: false) => Scaffold(
        appBar: AppBar(),
        body: WidokBledu(
          tytul: context.l10n.projektyBlad,
          blad: error,
          onPonow: () => ref.invalidate(projektyProvider),
        ),
      ),
      _ => Scaffold(
        appBar: AppBar(),
        body: const Center(child: CircularProgressIndicator()),
      ),
    };
  }
}

/// Zadania projektu, gdy projekt jest już znany.
class WidokZadan extends ConsumerWidget {
  const WidokZadan({super.key, required this.projekt});

  final Project projekt;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final zadania = ref.watch(zadaniaProjektuProvider(projekt.id));
    final synchronizacja = synchronizacjaProvider(projekt.id);
    final stanSynchronizacji = ref.watch(synchronizacja);
    // Konflikty rozwiązała już synchronizacja (wygrywają pola zmienione
    // tutaj); użytkownik powinien jednak wiedzieć, że coś nadpisał.
    ref.listen(synchronizacja, (_, stan) {
      if (stan case AsyncData(value: (:final konflikty, wyslane: _))
          when konflikty.isNotEmpty) {
        for (final konflikt in konflikty) {
          debugPrint('Synchronizacja: $konflikt');
        }
        ScaffoldMessenger.of(
          context,
        ).showSnackBar(SnackBar(content: Text(context.l10n.zadaniaKonflikty)));
      }
    });
    final mozeEdytowac = projekt.role.includes(ProjectRole.editor);
    return Scaffold(
      appBar: AppBar(
        title: Text(projekt.name),
        actions: [
          IconButton(
            tooltip: context.l10n.zadaniaSynchronizuj,
            icon: const Icon(Icons.sync),
            onPressed: () => ref.read(synchronizacja.notifier).synchronizuj(),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: Column(
            children: [
              if (mozeEdytowac)
                Padding(
                  padding: const EdgeInsets.all(16),
                  child: PoleNowegoZadania(projektId: projekt.id),
                ),
              PasekSynchronizacji(projektId: projekt.id),
              Expanded(
                child: switch ((zadania, stanSynchronizacji)) {
                  // Kopia z serwera albo choć zadania dodane bez sieci.
                  (AsyncValue(:final value?), _)
                      when value.pobrana || value.zadania.isNotEmpty =>
                    ListaZadan(
                      projektId: projekt.id,
                      kopia: value,
                      mozeEdytowac: mozeEdytowac,
                    ),
                  // Pustej kopii nie pobrano, bo synchronizacja się nie udała.
                  (_, AsyncError(:final error, isLoading: false)) => WidokBledu(
                    tytul: context.l10n.zadaniaBlad,
                    blad: error,
                    onPonow: () =>
                        ref.read(synchronizacja.notifier).synchronizuj(),
                  ),
                  _ => const Center(child: CircularProgressIndicator()),
                },
              ),
            ],
          ),
        ),
      ),
    );
  }
}

/// Pasek pod polem: synchronizacja w toku albo brak połączenia i liczba
/// zmian, które czekają na wysłanie.
class PasekSynchronizacji extends ConsumerWidget {
  const PasekSynchronizacji({super.key, required this.projektId});

  final int projektId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final synchronizacja = ref.watch(synchronizacjaProvider(projektId));
    final oczekujace = ref.watch(
      zadaniaProjektuProvider(projektId)
          .select((kopia) => kopia.value?.oczekujace ?? 0),
    );
    if (synchronizacja.isLoading) return const LinearProgressIndicator();
    if (synchronizacja case AsyncError(:final error)) {
      final motyw = Theme.of(context);
      return ListTile(
        leading: Icon(Icons.cloud_off, color: motyw.colorScheme.error),
        title: Text(opisBledu(context, error)),
        subtitle: Text(context.l10n.zadaniaOczekujace(oczekujace)),
        trailing: TextButton(
          onPressed: () => ref
              .read(synchronizacjaProvider(projektId).notifier)
              .synchronizuj(),
          child: Text(context.l10n.zadaniaSynchronizuj),
        ),
      );
    }
    return const SizedBox.shrink();
  }
}

class ListaZadan extends StatelessWidget {
  const ListaZadan({
    super.key,
    required this.projektId,
    required this.kopia,
    required this.mozeEdytowac,
  });

  final int projektId;
  final KopiaZadan kopia;
  final bool mozeEdytowac;

  @override
  Widget build(BuildContext context) {
    if (kopia.zadania.isEmpty) {
      return Center(child: Text(context.l10n.zadaniaPusto));
    }
    return ListView(
      children: [
        for (final zadanie in kopia.zadania)
          WierszZadania(
            key: ValueKey(zadanie.id),
            projektId: projektId,
            zadanie: zadanie,
            niewyslane: kopia.niewyslane.contains(zadanie.id),
            mozeEdytowac: mozeEdytowac,
          ),
      ],
    );
  }
}

class WierszZadania extends ConsumerWidget {
  const WierszZadania({
    super.key,
    required this.projektId,
    required this.zadanie,
    required this.niewyslane,
    required this.mozeEdytowac,
  });

  final int projektId;
  final Task zadanie;

  /// Zmiana tego zadania czeka na wysłanie.
  final bool niewyslane;
  final bool mozeEdytowac;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    ZadaniaProjektu notifier() =>
        ref.read(zadaniaProjektuProvider(projektId).notifier);
    return CheckboxListTile(
      controlAffinity: ListTileControlAffinity.leading,
      value: zadanie.done,
      title: Text(zadanie.title),
      subtitle: niewyslane ? Text(context.l10n.zadaniaNiewyslane) : null,
      // Bez prawa edycji: pole wyłączone (null), przycisku usuwania brak.
      onChanged: mozeEdytowac
          ? (_) => zapisz(context, () => notifier().przelacz(zadanie))
          : null,
      secondary: mozeEdytowac
          ? IconButton(
              tooltip: context.l10n.zadaniaUsun,
              icon: const Icon(Icons.delete_outline),
              onPressed: () => zapisz(context, () => notifier().usun(zadanie)),
            )
          : null,
    );
  }
}

/// Pole nowego zadania. Na czas zapisu przycisk jest wyłączony.
class PoleNowegoZadania extends ConsumerStatefulWidget {
  const PoleNowegoZadania({super.key, required this.projektId});

  final int projektId;

  @override
  ConsumerState<PoleNowegoZadania> createState() => _PoleNowegoZadaniaState();
}

class _PoleNowegoZadaniaState extends ConsumerState<PoleNowegoZadania> {
  final _kontroler = TextEditingController();
  var _trwa = false;
  var _tytulOdrzucony = false;

  @override
  void dispose() {
    _kontroler.dispose();
    super.dispose();
  }

  void _zmienionyTytul(String _) {
    if (_tytulOdrzucony) setState(() => _tytulOdrzucony = false);
  }

  Future<void> _dodaj() async {
    final tytul = _kontroler.text.trim();
    if (tytul.isEmpty || _trwa) return;
    setState(() => _trwa = true);
    try {
      await ref
          .read(zadaniaProjektuProvider(widget.projektId).notifier)
          .dodaj(tytul);
      if (mounted) _kontroler.clear();
    } on NiepoprawneDane catch (blad) {
      if (mounted && blad.pola.contains('title')) {
        setState(() => _tytulOdrzucony = true);
      }
    } on Exception catch (blad) {
      if (mounted) pokazBlad(context, blad);
    } finally {
      if (mounted) setState(() => _trwa = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Expanded(
          child: TextField(
            controller: _kontroler,
            decoration: InputDecoration(
              labelText: context.l10n.zadaniaNowe,
              // Błąd walidacji przy polu, którego dotyczy.
              errorText: _tytulOdrzucony
                  ? context.l10n.zadaniaTytulNiepoprawny(maxTaskTitleLength)
                  : null,
            ),
            onChanged: _zmienionyTytul,
            onSubmitted: (_) => _dodaj(),
          ),
        ),
        const SizedBox(width: 8),
        FilledButton.icon(
          onPressed: _trwa ? null : _dodaj,
          icon: const Icon(Icons.add),
          label: Text(context.l10n.zadaniaDodaj),
        ),
      ],
    );
  }
}
```

</details>

`KonfliktWersji` już nie istnieje, więc znika jego gałąź w `opisBledu`. Zmień `lib/ui/komunikaty.dart`:

```diff
 /// Błąd jako zdanie dla użytkownika, zawsze z ARB. Treść od serwera
 /// (`detail`) jest po polsku i dla programisty: trafia tylko do logu.
 String opisBledu(BuildContext context, Object blad) => switch (blad) {
-  KonfliktWersji() => context.l10n.zadaniaKonflikt,
   NiepoprawneDane() => context.l10n.bladNiepoprawneDane,
   ApiException(upgradeRequired: true) => context.l10n.bladZaStaraWersja,
   ApiException(status: 401) => context.l10n.bladSesjaWygasla,
```

### Teksty

Usuń z obu plików ARB klucze `zadaniaWiecej` i `zadaniaKonflikt` (razem z opisami `@…` w `app_pl.arb`). Dopisz do `lib/l10n/app_pl.arb`:

```json
  "zadaniaSynchronizuj": "Synchronizuj",
  "@zadaniaSynchronizuj": {"description": "Przycisk synchronizacji kopii zadań z serwerem (moduł 2.5)"},
  "zadaniaNiewyslane": "Czeka na wysłanie",
  "@zadaniaNiewyslane": {"description": "Podpis zadania, którego zmiana nie dotarła jeszcze na serwer (moduł 2.5)"},
  "zadaniaOczekujace": "{n, plural, =0{Wszystkie zmiany są na serwerze} one{1 zmiana czeka na wysłanie} few{{n} zmiany czekają na wysłanie} many{{n} zmian czeka na wysłanie} other{{n} zmiany czeka na wysłanie}}",
  "@zadaniaOczekujace": {"description": "Liczba zmian w kolejce, gdy synchronizacja się nie udała (moduł 2.5)", "placeholders": {"n": {"type": "int"}}},
  "zadaniaKonflikty": "Ktoś zmienił te same zadania w tym samym czasie. Zostały twoje zmiany.",
  "@zadaniaKonflikty": {"description": "Synchronizacja nadpisała cudze zmiany tych samych pól (moduł 2.5)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "zadaniaSynchronizuj": "Sync",
  "zadaniaNiewyslane": "Waiting to be sent",
  "zadaniaOczekujace": "{n, plural, =0{All changes are on the server} one{1 change waiting to be sent} other{{n} changes waiting to be sent}}",
  "zadaniaKonflikty": "Someone changed the same tasks at the same time. Your changes were kept."
```

`zadaniaOczekujace` to pierwsza liczba mnoga w aplikacji: polska ma osobne formy dla 1 (`one`), 2–4 (`few`) i 5 i więcej (`many`), angielska tylko `one` i `other`. Po zapisaniu: `flutter gen-l10n` i `dart run build_runner build`.

## 7. Na prawdziwym serwerze

Uruchom serwer z modułu 2.1 (`dart run --enable-vm-service tool/dev.dart` z `CORS_ORIGINS`) i aplikację w przeglądarce. Zaloguj się jako Ala i otwórz projekt Dom. Teraz zatrzymaj serwer (Ctrl+C w jego terminalu), dodaj zadanie „Kupić jajka” i zaznacz „Umyć okna”. Obie zmiany są na liście od razu, z podpisem „Czeka na wysłanie”, a synchronizacja w tle kończy się błędem połączenia:

![Ekran zadań bez serwera: pasek z komunikatem „Nie udało się połączyć z serwerem” i „2 zmiany czekają na wysłanie”, przycisk Synchronizuj, zadania „Umyć okna” i „Kupić jajka” z podpisem „Czeka na wysłanie”](img/m2_5_bez_sieci.png)

Uruchom serwer ponownie i kliknij „Synchronizuj”. Pasek znika, podpisy też, a „Kupić jajka” dostaje id z serwera i przesuwa się na swoje miejsce na liście:

![Ekran zadań po synchronizacji: osiem zadań bez podpisów, „Umyć okna” zaznaczone, „Kupić jajka” na końcu listy](img/m2_5_po_synchronizacji.png)

Klient CLI potwierdza, że obie zmiany są na serwerze:

```console
$ dart run taskboard_client tasks 1
1	[x] Mleko  v2
2	[x] Chleb  v2
3	[x] Umyć okna  v2
4	[x] Zapłacić rachunki  v2
5	[ ] Odebrać paczkę  v1
7	[ ] Kupić mleko  v1
8	[ ] Wynieść śmieci  v1
9	[ ] Kupić jajka  v1
```

Jedno ograniczenie zostaje. Kopia zadań przetrwa zamknięcie aplikacji, ale po ponownym uruchomieniu bez serwera ekran zadań jej nie pokaże: nazwę i rolę projektu bierze z listy projektów (`projektProvider`), a ta nadal przychodzi tylko z serwera. Przeniesienie projektów do bazy to ten sam wzorzec co w tym module, tylko bez kolejki zmian, bo aplikacja projektów nie zmienia.

> **Na desktopie:** zamiast IndexedDB plik `tablica.sqlite` w katalogu danych aplikacji. Na macOS aplikacja działa w piaskownicy, więc ten katalog leży w jej kontenerze w `~/Library/Containers/`.

## 8. Testy

### Baza w pamięci

Testy nie mogą otwierać bazy przez `driftDatabase`, bo w teście nie ma wtyczki `path_provider`. Zamiast pliku dostają bazę w pamięci (`NativeDatabase.memory()` z `package:drift/native.dart`), osobną w każdym teście. Dopisz do `test/pomocnicze.dart`:

```dart nocheck
/// Baza w pamięci zamiast pliku na dysku: każdy test zaczyna od pustej.
Override bazaTestowa() => bazaProvider.overrideWith((ref) {
  final baza = BazaTablicy(NativeDatabase.memory());
  ref.onDispose(baza.close);
  return baza;
});
```

`bazaTestowa()` trafia do `overrides` każdego testu, który otwiera ekran zadań albo używa repozytorium zadań. Testy samego logowania jej nie potrzebują, bo `bazaProvider` powstaje dopiero przy pierwszym użyciu.

> **Pułapka:** pierwszy test widgetu z ekranem zadań kończy się błędem, choć wszystkie sprawdzenia przeszły:
>
> ```
> The following assertion was thrown running invariant verifications after a test:
> A Timer is still pending even after the widget tree was disposed.
> ```
>
> Stos wskazuje `StreamQueryStore.markAsClosed` w `drift`. Gdy ostatni słuchacz strumienia zapytania odchodzi, `drift` trzyma wynik jeszcze przez jeden obieg pętli zdarzeń (`Timer.run`), na wypadek gdyby ktoś zaraz zasubskrybował to samo zapytanie. Słuchacz odchodzi, gdy `flutter_test` po teście rozbiera drzewo widgetów, a z nim `ProviderScope`. Minutnik powstaje więc po ostatnim `pump`. Test musi rozebrać drzewo sam i dać minutnikowi wykonać się przed końcem. `tester.pump()` bez argumentu nie przesuwa zegara testu i minutnika nie uruchomi; `pump(Duration.zero)` już tak:
>
> ```dart nocheck
> Future<void> rozbierz(WidgetTester tester) async {
>   await tester.pumpWidget(const SizedBox());
>   await tester.pump(Duration.zero);
> }
> ```
>
> Każdy test widgetu z ekranem zadań kończy się więc wywołaniem `await rozbierz(tester);`.

Obie zmiany dotyczą też testów z wcześniejszych modułów. W `test/ui/sesja_test.dart` dopisz `bazaTestowa()` do `overrides`, a `await rozbierz(tester);` na końcu testów, które dochodzą do ekranu zadań. Przycisk w pasku ekranu zadań ma teraz podpowiedź „Synchronizuj” zamiast „Odśwież” (lista projektów zostaje przy „Odśwież”), więc na ekranie zadań `find.byTooltip('Odśwież')` zamień na `find.byTooltip('Synchronizuj')`.

### Atrapa z dziennikiem zmian

Synchronizacja pyta o `GET /projects/1/changes`, więc atrapa serwera dostaje dziennik zmian jak `task_events` na serwerze: każde dodanie, zmiana i usunięcie dopisuje `TaskChanged` z kolejnym numerem. Bez `since` odpowiada pełnym stanem, z `since` zmianami po nim. Flaga `bezSieci` udaje wyłączony serwer: każde zapytanie kończy się `ClientException`, tak jak odrzucone połączenie. Zmień `test/atrapa_serwera.dart`:

```diff
 
 import 'package:http/http.dart' as http;
 import 'package:tablica/domena/model.dart';
+import 'package:taskboard_shared/taskboard_shared.dart'
+    show TaskChange, TaskChanged;
 
 import 'pomocnicze.dart';
 
 /// Serwer tablicy w pamięci. Umie tylko to, czego używa aplikacja:
-/// logowanie, projekt nr 1 i jego zadania, po dwa na stronie, z wersjami.
+/// logowanie, projekt nr 1 i jego zadania, po dwa na stronie, z wersjami
+/// i dziennikiem zmian do synchronizacji.
 class AtrapaSerwera {
   AtrapaSerwera({this.rola = ProjectRole.owner});
 
 …
   /// Za dużo nieudanych prób logowania: 429.
   var ograniczLogowanie = false;
 
+  /// Serwer nieosiągalny: każde zapytanie kończy się błędem połączenia.
+  var bezSieci = false;
+
+  /// Dziennik zmian zadań, jak task_events na serwerze (moduł 6.2).
+  final dziennik = <TaskChanged>[];
+
   /// Klucz idempotencji → treść żądania i zapamiętana odpowiedź.
   final _klucze = <String, (String, http.Response)>{};
 
   void dodajZadanie(String tytul, {bool zrobione = false}) {
     final id = _noweId++;
     zadania[id] = _zadanie(id, tytul, zrobione, 1);
+    _zapisz(TaskChange.created, zadania[id]!);
   }
 
   /// Ktoś inny zmienia zadanie: na serwerze powstaje nowa wersja.
   void zmienZadanie(int id, {required bool zrobione}) {
     final z = zadania[id]!;
     zadania[id] = _zadanie(id, z.title, zrobione, z.version + 1);
+    _zapisz(TaskChange.updated, zadania[id]!);
   }
 
   Future<http.Response> obsluz(http.Request zapytanie) async {
     final metoda = zapytanie.method;
     final sciezka = zapytanie.url.pathSegments;
     zapytania.add('$metoda ${zapytanie.url.path}');
+    if (bezSieci) throw http.ClientException('Brak połączenia z serwerem');
     if ((metoda, sciezka) case ('GET', ['api', 'info'])) {
       return odpowiedzJson({
         'apiVersion': 1,
 …
           'role': rola.name,
         },
       ]),
+      ('GET', ['api', 'projects', '1', 'changes']) => _zmiany(
+        int.tryParse(zapytanie.url.queryParameters['since'] ?? ''),
+      ),
       ('GET', ['api', 'projects', '1', 'tasks']) => _strona(
         int.tryParse(zapytanie.url.queryParameters['cursor'] ?? '') ?? 0,
       ),
 …
       ),
       ('PATCH', ['api', 'tasks', final id]) => _zmien(int.parse(id), zapytanie),
       ('DELETE', ['api', 'tasks', final id]) =>
-        zadania.remove(int.parse(id)) == null
-            ? odpowiedzProblem(404, 'Nie ma zadania')
-            : http.Response('', 204),
+        usunZadanie(int.parse(id))
+            ? http.Response('', 204)
+            : odpowiedzProblem(404, 'Nie ma zadania'),
       _ => odpowiedzProblem(404, 'Nie ma'),
     };
   }
+
+  /// Usuwa zadanie (także „ktoś inny usuwa”); false: nie było go.
+  bool usunZadanie(int id) {
+    final usuniete = zadania.remove(id);
+    if (usuniete == null) return false;
+    _zapisz(TaskChange.deleted, usuniete);
+    return true;
+  }
+
+  void _zapisz(TaskChange zmiana, Task zadanie) => dziennik.add(
+    TaskChanged(
+      seq: dziennik.length + 1,
+      projectId: 1,
+      change: zmiana,
+      taskId: zadanie.id,
+      task: zmiana == TaskChange.deleted ? null : zadanie,
+    ),
+  );
+
+  /// GET /changes: bez [od] pełny stan, inaczej zmiany po numerze [od].
+  http.Response _zmiany(int? od) => odpowiedzJson({
+    'lastSeq': dziennik.length,
+    if (od == null)
+      'snapshot': [for (final z in zadania.values) z.toJson()]
+    else ...{
+      'changes': [for (final zmiana in dziennik.skip(od)) zmiana.toJson()],
+      'hasMore': false,
+    },
+  });
 
   http.Response _noweTokeny() {
     _numerTokenu++;
 …
     }
     final zmienione = _zadanie(
       id,
-      z.title,
-      dane['done'] as bool,
+      dane['title'] as String? ?? z.title,
+      dane['done'] as bool? ?? z.done,
       z.version + 1,
     );
     zadania[id] = zmienione;
+    _zapisz(TaskChange.updated, zmienione);
     return odpowiedzJson(zmienione.toJson());
   }
 
```

### Co sprawdzają testy

Testy z modułów 2.2 i 2.4, które zakładały wynik z serwera przy każdej zmianie, opisują teraz nowe zachowanie:

| Test | Plik | Co sprawdza |
|---|---|---|
| `dodawanie, przełączanie i usuwanie` | `test/ui/aplikacja_test.dart` | cała kopia bez stron; zmiany docierają na serwer w tle |
| `bez sieci: zmiany w kopii, wysłane po powrocie` | jw. | podpisy, pasek z liczbą zmian, wysłanie po „Synchronizuj” |
| `konflikt: zostaje zmiana Ali, a ona o tym wie` | jw. | `409`, pobranie zadania, zmiana Ali wygrywa, SnackBar |
| `zgubione odpowiedzi: druga synchronizacja nie dubluje zadania` | `test/ui/bledy_test.dart` | klucz z `PendingCreate`: cztery `POST`, jedno zadanie |
| `nowe zadanie: od razu w kopii, po synchronizacji z id serwera` | `test/ui/zadania_projektu_test.dart` | id `-1`, potem `2`; `AsyncLoading` z poprzednim błędem |
| `zmiany bez sieci czekają w kolejce, także po ponownym uruchomieniu` | `test/dane/repozytoria_test.dart` | baza w pliku, nowy kontener, kolejka wysłana |
| `kopia innego użytkownika jest niewidoczna` | jw. | właściciel kopii |

Test `konflikt` odtwarza scenariusz z modułu 6.2 backendu, w którym ktoś inny zmienia to samo pole. Ala bez sieci odznacza Mleko i zaraz zaznacza z powrotem, więc w kolejce czeka `done: false`. W tym czasie Olek ustawia `done: true`:

```dart nocheck
    // Ala bez sieci odznacza Mleko i zaraz się rozmyśla.
    serwer.bezSieci = true;
    await tester.tap(find.text('Mleko'));
    await tester.pumpAndSettle();
    await tester.tap(find.text('Mleko'));
    await tester.pumpAndSettle();
    // W tym czasie Olek odznacza je na swoim urządzeniu.
    serwer.zmienZadanie(1, zrobione: true);

    serwer.bezSieci = false;
    await tester.tap(find.text('Synchronizuj'));
    await tester.pumpAndSettle();
```

Test z bazą w pliku symuluje ponowne uruchomienie: pierwszy kontener dodaje zmiany bez sieci i zostaje zamknięty, a drugi, z tą samą bazą i sesją z preferencji, widzi kolejkę i ją wysyła:

```dart nocheck
    final ponownie = drugi.read(repozytoriumZadanProvider);
    final kopia = await ponownie.obserwuj(1).first;
    expect(kopia.zadania.map((z) => z.title), ['Mleko', 'Jajka']);
    expect(kopia.niewyslane, {1, -1});

    final wynik = await ponownie.synchronizuj(1);

    expect(wynik.wyslane, 2);
```

Test `moduł 2.4, ćwiczenie 1` z `test/ui/cwiczenia_test.dart` znika: opisywał klucz w formularzu, którego już nie ma. Całość:

```console
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 9.6s)
$ flutter test
…
00:08 +40: All tests passed!
```

Układ `lib/` po tym module:

```
lib/
├── dane/
│   ├── baza.dart                tabele Kopie i Zadania, BazaTablicy, bazaProvider (nowy)
│   ├── repozytoria_api.dart     tylko projekty
│   ├── repozytorium_zadan.dart  RepozytoriumZadanLokalne, repozytoriumZadanProvider (nowy)
│   └── …
├── domena/
│   └── repozytoria.dart         KopiaZadan, WynikSynchronizacji, nowa umowa RepozytoriumZadan
├── ui/
│   ├── zadania/                 ZadaniaProjektu (StreamNotifier), Synchronizacja, PasekSynchronizacji
│   └── …
└── …
```

## Ćwiczenia

### Ćwiczenie 1: Bez kolejki operacji (Przewidź wynik)

Ktoś usuwa z repozytorium `_poKolei`: `_zmien` i `synchronizuj` wczytują, zmieniają i zapisują kopię od razu. Kopia projektu Dom jest pusta (pierwsze otwarcie), a serwer ma zadanie Mleko i odpowiada wolno. Synchronizacja wczytuje kopię i wysyła `GET /changes`. Zanim przyjdzie odpowiedź, użytkownik dodaje „Jajka”. Co będzie w bazie, gdy wszystko się skończy? Co zobaczy użytkownik?

<details>
<summary>Odpowiedź</summary>

W bazie będzie tylko Mleko, z pustą kolejką. Dodanie wczytało pustą kopię, dodało „Jajka” (id `-1` i `PendingCreate` w kolejce) i zapisało ją. Synchronizacja trzymała w pamięci kopię wczytaną wcześniej, bez „Jajek”. Po odpowiedzi serwera wstawiła do niej Mleko i zapisała ją, zastępując kopię z „Jajkami”. Użytkownik zobaczy „Jajka” na liście przez chwilę (strumień z bazy pokazał zapis dodania), a potem zadanie zniknie. Na serwer nie trafi nigdy, bo zniknęło także z kolejki.

Testy `moduł 2.5, ćwiczenie 1` w `test/dane/cwiczenia_test.dart` odtwarzają oba warianty: bez kolejki operacji (na `BazaTablicy` i `synchronize` wprost) zostaje samo Mleko, a przez repozytorium „Jajka” czekają w kolejce na następną synchronizację.

</details>

### Ćwiczenie 2: Drugi użytkownik (Pytanie)

Ala ma dwie niewysłane zmiany w projekcie Dom i wylogowuje się. Na tym samym komputerze loguje się Olek (Dom ma udostępniony do odczytu) i otwiera Dom. Co zobaczy? Co stanie się ze zmianami Ali? A co, gdyby Olek otworzył tylko swój projekt Praca, a Ala zalogowała się ponownie następnego dnia?

<details>
<summary>Odpowiedź</summary>

Olek zobaczy Dom w stanie z serwera, bez zmian Ali. Zapytanie widzi tylko kopie z `uzytkownik` równym jego e-mailowi, więc kopia Ali wygląda jak brak kopii. Synchronizacja pobiera pełny stan i zapisuje kopię Olka. Kopie mają jednak klucz główny `projektId`, więc zapis zastępuje wiersz Ali: jej niewysłane zmiany przepadają. Test `kopia innego użytkownika jest niewidoczna` w `test/dane/repozytoria_test.dart` sprawdza pierwszą część.

Gdyby Olek otworzył tylko Pracę, kopia Domu zostałaby nietknięta. Następnego dnia Ala otworzyłaby Dom, a pierwsza synchronizacja wysłałaby jej zmiany. Kto chce chronić także pierwszy przypadek, dodaje `uzytkownik` do klucza głównego obu tabel. Kopie różnych użytkowników mogą wtedy istnieć obok siebie, kosztem miejsca na dysku i kolejnej wersji schematu.

</details>

### Ćwiczenie 3: Zatruta kolejka (Przewidź wynik)

Repozytorium nie sprawdza tytułu przed dodaniem. Użytkownik bez sieci dodaje zadanie z tytułem o 201 znakach, a potem odznacza Mleko. Sieć wraca. Co się stanie przy synchronizacji, a co przy każdej następnej? Czy Mleko dotrze na serwer odznaczone?

<details>
<summary>Odpowiedź</summary>

Pierwsza zmiana w kolejce to `PendingCreate` z za długim tytułem. Serwer odpowiada `422`, a `synchronize` przy tworzeniu zadania nie obsługuje żadnego błędu: `ApiException` z kodem `422` przerywa synchronizację. Zmiana zostaje na początku kolejki, a odznaczenie Mleka czeka za nią. Każda następna synchronizacja zaczyna od tej samej zmiany i kończy się tak samo. Mleko nie dotrze na serwer nigdy, a użytkownik widzi tylko „Serwer odrzucił wpisane dane” przy każdej próbie.

Test `moduł 2.5, ćwiczenie 3` w `test/dane/cwiczenia_test.dart` wkłada takie zadanie do kopii z pominięciem `dodaj`, dwa razy synchronizuje (dwa razy `422`) i sprawdza, że Mleko na serwerze jest nadal niezrobione, a w kolejce czekają dwie zmiany. Walidacja przed dodaniem do kolejki to jedyna obrona: kolejka offline może zawierać tylko zmiany, które serwer przyjmie.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `class X extends Table` | tabela; kolumny to gettery (`integer()()`, `text()()`) | schemat bazy |
| `@DataClassName('…')` | nazwa wygenerowanej klasy wiersza | czytelne nazwy |
| `@DriftDatabase(tables: […])` | klasa bazy z tabelami | jedna na aplikację |
| `select(a).join([leftOuterJoin(b, …)])` | złączenie; wiersz `a` także bez `b` | kopia z zadaniami |
| `.get()` / `.watch()` | wynik raz / strumień wyników po każdym zapisie | odczyt / stan ekranu |
| `transaction(() async {…})` | zapis w całości albo wcale; strumienie po zatwierdzeniu | zapis kopii |
| `insertOnConflictUpdate`, `XCompanion.insert`, `Value` | wstaw albo zastąp; `Value` odróżnia „null” od „bez zmian” | wiersz kopii |
| `driftDatabase(name:, native:, web:)` | baza właściwa dla platformy (`drift_flutter`) | provider bazy |
| `web/sqlite3.wasm`, `web/drift_worker.js` | SQLite w przeglądarce | build web |
| `store_date_time_values_as_text` | daty jako tekst ISO, UTC zostaje UTC | `build.yaml` |
| `NativeDatabase.memory()` | baza w pamięci | testy |
| `Stream<T> build()` w `@riverpod` | `StreamNotifier`: stan z kolejnych wartości strumienia | stan z bazy |
| `state = const AsyncLoading()` | ładowanie z poprzednią wartością lub błędem (Riverpod 3) | ponowna synchronizacja |
| `ProjectReplica`, `synchronize` | kopia z kolejką; wysyłka, potem pobranie zmian | praca offline |
| kolejka operacji (`_poKolei`) | jedna operacja „wczytaj, zmień, zapisz” naraz | każda zmiana kopii |
| `validateNewTask` | reguły serwera w aplikacji | przed dodaniem do kolejki |
| `rozbierz(tester)` | drzewo rozebrane i `pump(Duration.zero)` przed końcem | test widgetu ze strumieniem `drift` |

## Podsumowanie

1. Ekran zadań czyta z lokalnej bazy. Zmiany lokalne i synchronizacja zapisują kopię, a `watch()` z `drift` w `StreamNotifier` dostarcza ekranowi każdy nowy stan.
2. Baza ma dwie tabele: kopie (z `lastSeq`, licznikiem lokalnych id, kolejką w JSON i właścicielem) i zadania. Na desktopie to plik w katalogu danych aplikacji, w przeglądarce SQLite w WebAssembly z `sqlite3.wasm` i `drift_worker.js`.
3. `ProjectReplica` i `synchronize` z pakietu wspólnego robią to samo co w CLI: kolejka, klucze idempotencji, konflikty rozwiązywane na poziomie pól, `404` przy usuwaniu jako sukces.
4. Operacje na kopii idą po kolei, a synchronizacja zapisuje kopię także po błędzie. Tytuł jest sprawdzany przed dodaniem do kolejki, żeby jedna odrzucona zmiana nie zablokowała pozostałych.
5. Ekran pokazuje zadania, które czekają na wysłanie, liczbę zmian w kolejce po nieudanej synchronizacji i komunikat o rozwiązanych konfliktach.
6. Na prawdziwym serwerze zmiany zrobione po jego zatrzymaniu dotarły do niego po ponownym uruchomieniu i jednym „Synchronizuj”. W [module 2.6](06-na-zywo.md) synchronizacja ruszy sama, gdy wróci połączenie, a zmiany innych pojawią się bez klikania.
