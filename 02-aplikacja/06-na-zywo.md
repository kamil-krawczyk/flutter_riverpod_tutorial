---
id: "2.6"
title: "Na żywo: kanał WebSocket w providerze"
difficulty: "advanced"
section: "02-aplikacja"
prerequisites:
  - "Praca bez sieci: lokalna baza i synchronizacja"
---

# 2.6 Na żywo: kanał WebSocket w providerze

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Praca bez sieci: lokalna baza i synchronizacja](05-offline.md); z tutorialu backendu [Protokół WebSocket](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/05-live/02-protokol.md) i [Nadrabianie zaległości](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/05-live/04-nadrabianie.md)
- **Cele nauki:**
  1. Opakować `LiveWatcher` z pakietu wspólnego w `StreamProvider` napisany jako `async*`
  2. Wprowadzać zdarzenia `taskChanged` do lokalnej kopii z modułu 2.5, tak żeby kanał i synchronizacja się nie gryzły
  3. Synchronizować automatycznie po ponownym połączeniu i po `resyncRequired`
  4. Wiedzieć, co dzieje się z kanałem, gdy ekranu nie widać: po wyjściu, po zasłonięciu i w ukrytym oknie
  5. Testować kanał na żywo bez serwera, gniazdem WebSocket w pamięci

---

Po module 2.5 aplikacja działa bez sieci, ale o zmianach innych dowiaduje się tylko przy synchronizacji: po otwarciu ekranu, po własnej zmianie albo po kliknięciu „Synchronizuj”. Gdy Olek zaznaczy zadanie, Ala zobaczy to dopiero, gdy sama coś zrobi. Gdy wróci sieć, zmiany Ali czekają, aż kliknie przycisk.

Backend ma na to kanał na żywo (moduły 5.2–5.4): serwer wysyła przez WebSocket każdą zmianę zadań projektu, a po ponownym połączeniu odtwarza to, co klient przegapił. Pakiet wspólny ma też gotowego klienta tego kanału, `LiveWatcher`, z ponownym łączeniem i nadrabianiem. W tym module opakujesz go w provider, połączysz z kopią lokalną i sprawdzisz, co robi Riverpod z kanałem, gdy ekranu nie widać. Na koniec zmienisz zadanie w terminalu, a aplikacja w przeglądarce pokaże tę zmianę bez odświeżania.

## 1. Plan: kanał zasila kopię, nie ekran

Najprostsze podejście to dopisywanie zdarzeń z kanału prosto do listy na ekranie, tak jak w aplikacji z modułu 9.2 backendu (`_tasks[task.id] = task`). Tutaj ekran nie ma już własnej listy: czyta kopię z bazy. Kanał zapisuje więc zmiany do kopii, a ekran zobaczy je tak samo jak każdą inną zmianę, przez `watch()` z `drift`:

```mermaid
flowchart TD
    S["serwer"] -->|"WebSocket"| W["LiveWatcher"]
    W -->|"updates"| K["kanalProjektuProvider<br/>(StreamProvider)"]
    K -->|"LiveTaskChanged:<br/>zastosuj()"| R["RepozytoriumZadanLokalne"]
    K -->|"LiveConnected, LiveResyncNeeded,<br/>zastosuj() == false"| Y["synchronizacjaProvider"]
    Y -->|"synchronizuj()"| R
    R -->|"zapisz kopię"| B[("baza drift")]
    B -.->|"nowy wynik zapytania"| Z["zadaniaProjektuProvider"]
    Z --> E["WidokZadan"]
    K -->|"stan kanału"| I["IkonaKanalu"]
```

`LiveWatcher` zgłasza sześć rodzajów zdarzeń (`LiveUpdate`, moduł 5.4 backendu). Każde dostaje w aplikacji jedną reakcję:

| Zdarzenie | Znaczenie | Reakcja aplikacji |
|---|---|---|
| `LiveConnected` | połączono i odtworzono zaległości | synchronizacja, jeśli w kopii coś czeka; ikona „na żywo” |
| `LiveTaskChanged` | zmiana zadania | zapis do kopii, a gdy się nie da, synchronizacja |
| `LiveResyncNeeded` | zaległości za duże albo usunięte z dziennika | synchronizacja |
| `LiveDisconnected` | połączenie zerwane, następna próba za chwilę | ikona „brak połączenia” |
| `LiveSessionEnded` | token odrzucony, odświeżenie się nie udało | nic: sesją zajmuje się już router z modułu 2.3 |
| `LiveUpgradeRequired` | serwer odrzucił wersję aplikacji (`4426`) | ten sam ekran aktualizacji co przy `426` z modułu 2.4 |

Trudność jest jedna: zdarzenia z kanału i synchronizacja zmieniają tę samą kopię. Synchronizacja może pobrać zmianę, która za chwilę przyjdzie też kanałem. Zdarzenie może przyjść, gdy w kopii czeka niewysłana zmiana tego samego zadania. Sekcja 2 rozwiązuje to w repozytorium.

Do testów potrzebny jest jeszcze jeden pakiet, `stream_channel`. Zapewnia `StreamChannelMixin`, z którego testowe gniazdo WebSocket zrobi sekcja 7:

```console
$ flutter pub add dev:stream_channel
Resolving dependencies in `/Users/kamil/Projects/robocze_riverpod/taskboard`...
Downloading packages...
  material_color_utilities 0.13.0 (0.13.1 available)
  test 1.32.0 (1.34.0 available)
  test_api 0.7.14 (0.7.16 available)
  test_core 0.6.20 (0.6.22 available)
Got dependencies in `/Users/kamil/Projects/robocze_riverpod/taskboard`!
4 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
```

Pakiet już był w workspace (zależność `web_socket_channel`), więc nic nie doszło do `pubspec.lock`. Zmiana w `pubspec.yaml`:

```diff
   riverpod_generator: ^4.0.10
   shared_preferences_platform_interface: ^2.4.2
   drift_dev: ^2.36.0
+  stream_channel: ^2.1.4
 
 flutter:
   uses-material-design: true
```

## 2. Repozytorium: zdarzenie z kanału w kopii

Repozytorium dostaje trzy metody. Wszystkie idą przez `_poKolei` z modułu 2.5, więc nie wejdą w środek synchronizacji ani zmiany lokalnej:

- **`ostatniaZmiana`**: numer ostatniej zmiany w kopii (`lastSeq`). Od niego `LiveWatcher` poprosi o zaległości przy pierwszym połączeniu. Metoda czeka na trwającą synchronizację, więc gdy ta już ruszyła, kanał dostanie numer z właśnie pobranej kopii.
- **`aktualna`**: czy kopia jest pobrana i nic w niej nie czeka na wysłanie.
- **`zastosuj`**: zapisuje zmianę z kanału w kopii. Zwraca `false`, gdy kopia nie jest aktualna. Wtedy kopię trzeba zsynchronizować.

Zdarzenie musi zawierać `TaskChanged`, a ten typ przychodzi z pakietu wspólnego. Dopisz go do eksportów w `lib/domena/model.dart`:

```diff
 library;
 
 export 'package:taskboard_shared/taskboard_shared.dart'
-    show ApiException, Problem, Project, ProjectRole, Task, maxTaskTitleLength;
+    show
+        ApiException,
+        Problem,
+        Project,
+        ProjectRole,
+        Task,
+        TaskChanged,
+        maxTaskTitleLength;
```

Zmień `lib/domena/repozytoria.dart`:

```diff
   /// Wysyła kolejkę zmian i pobiera zmiany innych. Rzuca, gdy serwer
   /// nie odpowiada; niewysłane zmiany zostają wtedy w kolejce.
   Future<WynikSynchronizacji> synchronizuj(int projektId);
+
+  /// Numer ostatniej zmiany z serwera w kopii; null: kopii nie pobrano.
+  /// Czeka na trwające operacje, np. pierwszą synchronizację.
+  Future<int?> ostatniaZmiana(int projektId);
+
+  /// Czy kopia jest pobrana i nic w niej nie czeka na wysłanie.
+  Future<bool> aktualna(int projektId);
+
+  /// Wprowadza do kopii zmianę z kanału na żywo. false: kopia nie jest
+  /// [aktualna], więc zamiast tego trzeba ją zsynchronizować.
+  Future<bool> zastosuj(int projektId, TaskChanged zmiana);
 }
 
 /// Dane odrzucone przez walidację. [pola] to nazwy pól z błędami,
```

<details><summary>Pełny plik po zmianach: <code>lib/domena/repozytoria.dart</code> (66 linii)</summary>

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

  /// Numer ostatniej zmiany z serwera w kopii; null: kopii nie pobrano.
  /// Czeka na trwające operacje, np. pierwszą synchronizację.
  Future<int?> ostatniaZmiana(int projektId);

  /// Czy kopia jest pobrana i nic w niej nie czeka na wysłanie.
  Future<bool> aktualna(int projektId);

  /// Wprowadza do kopii zmianę z kanału na żywo. false: kopia nie jest
  /// [aktualna], więc zamiast tego trzeba ją zsynchronizować.
  Future<bool> zastosuj(int projektId, TaskChanged zmiana);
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

Implementacja w `RepozytoriumZadanLokalne`:

```dart nocheck
  @override
  Future<bool> zastosuj(int projektId, TaskChanged zmiana) =>
      _poKolei(() async {
        final kopia = await _baza.wczytaj(projektId, uzytkownik);
        if (!_aktualna(kopia)) return false;
        // Zmiana, którą kopia już ma, np. własna, pobrana przy synchronizacji.
        if (zmiana.seq <= kopia.lastSeq!) return true;
        kopia
          ..apply(zmiana)
          ..lastSeq = zmiana.seq;
        await _baza.zapisz(kopia, uzytkownik);
        return true;
      });

  /// Pobrana i bez kolejki. Zmiana z serwera w kopii z kolejką mogłaby
  /// nadpisać zadanie zmienione lokalnie; to rozstrzyga synchronizacja.
  static bool _aktualna(ProjectReplica kopia) =>
      kopia.lastSeq != null && kopia.pending.isEmpty;
```

### Jak to działa

Numery zdarzeń (`seq`) rosną w obrębie całego serwera, a dziennik zmian (`GET /changes`) i kanał na żywo używają tych samych numerów. Kopia z `lastSeq` równym 41 zna więc każdą zmianę projektu do numeru 41. Zdarzenie numer 40 już w niej jest, bo przyszło wcześniej albo przy synchronizacji. Zdarzenie 42 jest nowe: `apply` wstawia zadanie albo je usuwa, a `lastSeq` przesuwa się na 42. Twoje własne zmiany wracają kanałem tak samo jak cudze. Zwykle przychodzą po synchronizacji, która je wysłała i pobrała, więc kopia je pomija.

Ten warunek zakłada, że kopia nie ma dziur: wszystkie zmiany do `lastSeq` są w niej, a te, które przyjdą kanałem, przychodzą po kolei. Kanał to zapewnia. Serwer odtwarza zaległości od numeru podanego w `subscribe` i dopiero potem dopisuje klienta do odbiorców nowych zdarzeń (moduł 5.4 backendu). Dziura mogłaby się więc pojawić tylko wtedy, gdy kopia pominie zdarzenie, które dostała. Tak się dzieje, gdy `zastosuj` zwraca `false`. Wtedy jednak zawsze rusza synchronizacja, która pobiera wszystko od `lastSeq`.

Dlaczego `false`, gdy w kolejce coś czeka? Ala bez sieci zaznaczyła Mleko, a Olek zmienił jego tytuł. Zdarzenie od Olka zawiera całe zadanie w wersji serwera, z `done: false`. `apply` wstawiłoby je w miejsce lokalnego, więc zaznaczenie Ali zniknęłoby z listy, choć jej zmiana wciąż czeka w kolejce. Synchronizacja robi to dobrze: wysyła zmianę Ali, przy `409` scala pola (moduł 2.5) i dopiero potem pobiera stan.

<details><summary>Pełny plik po zmianach: <code>lib/dane/repozytorium_zadan.dart</code> (152 linie)</summary>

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

  @override
  Future<int?> ostatniaZmiana(int projektId) => _poKolei(
    () async => (await _baza.wczytaj(projektId, uzytkownik)).lastSeq,
  );

  @override
  Future<bool> aktualna(int projektId) => _poKolei(
    () async => _aktualna(await _baza.wczytaj(projektId, uzytkownik)),
  );

  @override
  Future<bool> zastosuj(int projektId, TaskChanged zmiana) =>
      _poKolei(() async {
        final kopia = await _baza.wczytaj(projektId, uzytkownik);
        if (!_aktualna(kopia)) return false;
        // Zmiana, którą kopia już ma, np. własna, pobrana przy synchronizacji.
        if (zmiana.seq <= kopia.lastSeq!) return true;
        kopia
          ..apply(zmiana)
          ..lastSeq = zmiana.seq;
        await _baza.zapisz(kopia, uzytkownik);
        return true;
      });

  /// Pobrana i bez kolejki. Zmiana z serwera w kopii z kolejką mogłaby
  /// nadpisać zadanie zmienione lokalnie; to rozstrzyga synchronizacja.
  static bool _aktualna(ProjectReplica kopia) =>
      kopia.lastSeq != null && kopia.pending.isEmpty;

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

## 3. Obserwator w warstwie danych

`LiveWatcher` potrzebuje `TaskboardApi`, od którego bierze adres i tokeny, oraz funkcji otwierającej gniazdo. Tę funkcję połączenie z [modułu 2.1](01-warstwy.md) ma od początku (`otworzKanal`). Obserwator tworzy mała funkcja w warstwie danych. Ten sam plik eksportuje typy zdarzeń, żeby warstwa UI nie importowała pakietu wspólnego wprost:

```dart
// plik: lib/dane/na_zywo.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'api.dart';
import 'polaczenie.dart';

export 'package:taskboard_shared/taskboard_shared.dart'
    show
        LiveConnected,
        LiveDisconnected,
        LiveResyncNeeded,
        LiveSessionEnded,
        LiveTaskChanged,
        LiveUpdate,
        LiveUpgradeRequired;

/// Obserwator projektu na żywo (LiveWatcher z pakietu wspólnego) na
/// połączeniu aplikacji. Zamyka kanał, gdy [ref] zostaje zniszczony.
LiveWatcher obserwatorProjektu(Ref ref, int projektId) {
  final obserwator = LiveWatcher(
    ref.watch(apiProvider),
    projektId,
    connect: ref.watch(polaczenieProvider).otworzKanal,
  );
  ref.onDispose(obserwator.stop);
  return obserwator;
}
```

To zwykła funkcja z `Ref`, a nie provider. `LiveWatcher.updates` można słuchać tylko raz: to strumień z jednym słuchaczem (`StreamController` bez `broadcast`), a obserwacja zaczyna się przy subskrypcji. Gdyby obserwator był osobnym providerem, provider kanału po przebudowie dostałby tego samego obserwatora i próbowałby słuchać go drugi raz. Tutaj każde zbudowanie providera kanału tworzy własnego obserwatora, a `ref.onDispose(obserwator.stop)` zamyka go razem z providerem.

## 4. Provider kanału: `async*`

Provider kanału zwraca `Stream<StanKanalu>`, więc generator robi z niego `StreamProvider` (rodzinę po `projektId`, `autoDispose`). Stan łączy trzy możliwości z `enum` i jedną z `AsyncValue`: łączenie to `AsyncLoading`.

Strumień powstaje z funkcji `async*`. Taka funkcja zwraca strumień, a każde `yield` wysyła w nim kolejną wartość. Pętla `await for` po `obserwator.updates` czyta zdarzenia po kolei i dla każdego robi swoje: zapisuje zmianę, zleca synchronizację albo wysyła nowy stan. Utwórz `lib/ui/zadania/kanal_projektu.dart`:

```dart
// plik: lib/ui/zadania/kanal_projektu.dart
import 'dart:async';

import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/na_zywo.dart';
import '../../dane/repozytorium_zadan.dart';
import '../../dane/wersja.dart';
import 'zadania_projektu.dart';

part 'kanal_projektu.g.dart';

/// Stan kanału na żywo. Łączenie to AsyncLoading providera.
enum StanKanalu { polaczony, rozlaczony, zakonczony }

/// Kanał na żywo projektu: zmiany innych trafiają do lokalnej kopii,
/// a po każdym połączeniu kopia jest synchronizowana, jeśli trzeba.
@riverpod
Stream<StanKanalu> kanalProjektu(Ref ref, int projektId) async* {
  final repozytorium = ref.watch(repozytoriumZadanProvider);
  final obserwator = obserwatorProjektu(ref, projektId);

  void synchronizuj() {
    if (!ref.mounted) return;
    unawaited(
      ref.read(synchronizacjaProvider(projektId).notifier).synchronizuj(),
    );
  }

  // Od ostatniej zmiany w kopii: serwer odtworzy wszystko, co po niej.
  obserwator.lastSeq = await repozytorium.ostatniaZmiana(projektId);
  if (!ref.mounted) return;

  await for (final zdarzenie in obserwator.updates) {
    switch (zdarzenie) {
      case LiveConnected():
        // Kolejka z czasu bez połączenia albo kopia jeszcze niepobrana.
        if (!await repozytorium.aktualna(projektId)) synchronizuj();
        yield StanKanalu.polaczony;
      case LiveTaskChanged(:final event):
        if (!await repozytorium.zastosuj(projektId, event)) synchronizuj();
      case LiveResyncNeeded():
        synchronizuj();
      case LiveDisconnected():
        yield StanKanalu.rozlaczony;
      case LiveSessionEnded():
        // Tokeny usunął już TaskboardApi, a sesja przeszła w wygasłą.
        yield StanKanalu.zakonczony;
      case LiveUpgradeRequired():
        if (ref.mounted) {
          ref.read(wymaganaAktualizacjaProvider.notifier).zglos();
        }
        yield StanKanalu.zakonczony;
    }
  }
}
```

### Jak to działa

1. **Najpierw numer z kopii.** Jeśli synchronizacja z otwarcia ekranu już trwa, `ostatniaZmiana` czeka na jej koniec, więc `LiveWatcher` subskrybuje projekt od numeru, który właśnie pobrano. Zmiana zrobiona między pobraniem a subskrypcją przyjdzie w zaległościach. Gdyby kanał subskrybował bez numeru, serwer nie odtworzyłby niczego i taka zmiana poczekałaby do następnej synchronizacji.
2. **`ref.mounted` po każdym `await`.** Użytkownik mógł w tym czasie wyjść z ekranu. Provider został wtedy zniszczony, a `ref.read` na zniszczonym `Ref` rzuca wyjątek. Stąd sprawdzenie po `ostatniaZmiana` i w `synchronizuj()`.
3. **`LiveConnected`.** Przy pierwszym połączeniu kopia jest zwykle aktualna, bo synchronizacja z otwarcia ekranu właśnie się skończyła: drugiej nie trzeba. Po powrocie sieci kopia ma w kolejce zmiany z czasu bez połączenia i synchronizacja rusza sama, bez klikania „Synchronizuj”.
4. **Synchronizacja przez notifier ekranu.** Kanał zleca ją przez `synchronizacjaProvider(projektId).notifier`, a nie przez repozytorium wprost. Dzięki temu `PasekSynchronizacji` z modułu 2.5 pokazuje postęp i błędy także tej synchronizacji, a po udanej znika.
5. **Koniec sesji.** `LiveSessionEnded` przychodzi, gdy serwer odrzucił token, a odświeżenie się nie udało. `TaskboardApi` usunął już wtedy tokeny z magazynu (`tokens.write(null)` w `_refresh`). Sesja z modułu 2.3 przeszła w `SesjaWygasla`, a router przeniósł użytkownika do logowania. Kanał tylko się zatrzymuje.
6. **Za stara wersja.** Kanał nie przechodzi przez `KlientSprawdzajacyWersje`, więc `4426` trzeba zgłosić ręcznie, tym samym `wymaganaAktualizacjaProvider` co w module 2.4. Dalej wszystko dzieje się jak przy `426`: router pokazuje ekran aktualizacji.

`LiveWatcher` sam łączy się ponownie: pierwsza próba po 250–500 ms, a każda następna po dwa razy dłuższym czasie, do 30 s, z losowym rozrzutem (`_backoff` w `live_watcher.dart`). Provider tego nie powtarza. Dostaje tylko `LiveDisconnected` i `LiveConnected`.

## 5. Ekran: ikona kanału

Ekran musi obserwować `kanalProjektuProvider`, bo provider `autoDispose` bez słuchacza nie istnieje. Robi to mała ikona w pasku aplikacji: chmurka z ptaszkiem, gdy kanał działa, przekreślona, gdy się łączy albo połączenie jest zerwane. Opis przy najechaniu mówi, co to znaczy. Po końcu sesji albo odrzuceniu wersji ikona znika, bo za chwilę zniknie cały ekran. Zmień `lib/ui/zadania/ekran_zadan.dart`:

```diff
 import '../../wspolne/rama.dart';
 import '../komunikaty.dart';
 import '../projekty/projekty.dart';
+import 'kanal_projektu.dart';
 import 'zadania_projektu.dart';
 
 class EkranZadan extends ConsumerWidget {
 …
       appBar: AppBar(
         title: Text(projekt.name),
         actions: [
+          IkonaKanalu(projektId: projekt.id),
           IconButton(
             tooltip: context.l10n.zadaniaSynchronizuj,
             icon: const Icon(Icons.sync),
 …
   }
 }
 
+/// Czy zmiany innych docierają na bieżąco. Oglądając ten widget, ekran
+/// utrzymuje kanał na żywo otwarty.
+class IkonaKanalu extends ConsumerWidget {
+  const IkonaKanalu({super.key, required this.projektId});
+
+  final int projektId;
+
+  @override
+  Widget build(BuildContext context, WidgetRef ref) {
+    final (ikona, opis) = switch (ref.watch(kanalProjektuProvider(projektId))) {
+      AsyncData(value: StanKanalu.polaczony) => (
+        Icons.cloud_done_outlined,
+        context.l10n.zadaniaNaZywo,
+      ),
+      // Sesja albo wersja aplikacji się skończyła: zajmie się tym router.
+      AsyncData(value: StanKanalu.zakonczony) => (null, null),
+      // Łączenie, ponowna próba po zerwaniu albo błąd.
+      _ => (Icons.cloud_off_outlined, context.l10n.zadaniaBezPolaczenia),
+    };
+    if (ikona == null) return const SizedBox.shrink();
+    return Tooltip(
+      message: opis,
+      child: Padding(
+        padding: const EdgeInsets.symmetric(horizontal: 8),
+        child: Icon(ikona),
+      ),
+    );
+  }
+}
+
 /// Pasek pod polem: synchronizacja w toku albo brak połączenia i liczba
 /// zmian, które czekają na wysłanie.
 class PasekSynchronizacji extends ConsumerWidget {
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/zadania/ekran_zadan.dart</code> (328 linii)</summary>

```dart
// plik: lib/ui/zadania/ekran_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../domena/repozytoria.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import '../projekty/projekty.dart';
import 'kanal_projektu.dart';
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
          IkonaKanalu(projektId: projekt.id),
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

/// Czy zmiany innych docierają na bieżąco. Oglądając ten widget, ekran
/// utrzymuje kanał na żywo otwarty.
class IkonaKanalu extends ConsumerWidget {
  const IkonaKanalu({super.key, required this.projektId});

  final int projektId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final (ikona, opis) = switch (ref.watch(kanalProjektuProvider(projektId))) {
      AsyncData(value: StanKanalu.polaczony) => (
        Icons.cloud_done_outlined,
        context.l10n.zadaniaNaZywo,
      ),
      // Sesja albo wersja aplikacji się skończyła: zajmie się tym router.
      AsyncData(value: StanKanalu.zakonczony) => (null, null),
      // Łączenie, ponowna próba po zerwaniu albo błąd.
      _ => (Icons.cloud_off_outlined, context.l10n.zadaniaBezPolaczenia),
    };
    if (ikona == null) return const SizedBox.shrink();
    return Tooltip(
      message: opis,
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 8),
        child: Icon(ikona),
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

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "zadaniaNaZywo": "Zmiany innych widać na bieżąco",
  "@zadaniaNaZywo": {"description": "Podpowiedź ikony: kanał na żywo działa (moduł 2.6)"},
  "zadaniaBezPolaczenia": "Brak połączenia na żywo. Łączę ponownie…",
  "@zadaniaBezPolaczenia": {"description": "Podpowiedź ikony: kanał na żywo zerwany albo jeszcze się łączy (moduł 2.6)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "zadaniaNaZywo": "Changes by others appear live",
  "zadaniaBezPolaczenia": "No live connection. Reconnecting…"
```

Po zapisaniu: `flutter gen-l10n` i `dart run build_runner build`.

## 6. Gdy ekranu nie widać

Moduł 1.4 pokazał, że provider bez aktywnych słuchaczy dostaje `onCancel`, a słuchacz ekranu zasłoniętego w `Navigator` jest wstrzymany. Co to znaczy dla gniazda WebSocket? Są trzy różne sytuacje.

**Wyjście z ekranu** (strzałka wstecz, inny projekt). Ostatni słuchacz znika, provider `autoDispose` zostaje zniszczony, `ref.onDispose` wywołuje `obserwator.stop()`, a ten zamyka gniazdo kodem 1000. Po powrocie powstaje nowy provider i nowe połączenie, od numeru z kopii.

**Zasłonięcie ekranu** innym ekranem w `Navigator`. Wstrzymany słuchacz nadal istnieje, więc provider nie znika. Riverpod wstrzymuje subskrypcję strumienia (`subscription.pause()` w `onCancel` elementu, `riverpod/lib/src/core/element.dart`), a `LiveWatcher` czyta z gniazda dalej, bo jego pętla nie zależy od słuchacza `updates`. Gniazdo zostaje otwarte. Co dzieje się ze zdarzeniami, zależy od tego, jak działa wstrzymanie w `async*`.

> **Pułapka:** wstrzymana subskrypcja strumienia z `async*` zatrzymuje funkcję dopiero na najbliższym `yield`. Pętla `await for` bez `yield` czyta i przetwarza dalej. Mały program sprawdza to wprost: generator dodaje każdy element źródła do listy, a `yield` robi tylko co dziesiąty raz:
>
> ```
> pauza; zrodlo.isPaused=false
> w pauzie przetworzone=[1, 2, 3] isPaused=false
> po wznowieniu przetworzone=[1, 2, 3]
> ```
>
> W providerze kanału oznacza to, że `LiveTaskChanged` (bez `yield`) trafia do kopii także wtedy, gdy ekran jest zasłonięty. Dopiero zdarzenie ze zmianą stanu (`LiveDisconnected`, `LiveConnected`) zatrzymuje funkcję na `yield` do powrotu ekranu. Kolejne zdarzenia czekają wtedy w buforze `LiveWatcher`. Takie zachowanie jest tu wygodne: kopia jest aktualna, a lista wstrzymanego `zadaniaProjektuProvider` odświeży się po powrocie. Kto jednak liczy na to, że wstrzymanie zatrzyma pracę, musi wiedzieć, gdzie są `yield`.

Test `zasłonięty ekran: kopia aktualna, lista stoi, kanał zostaje` sprawdza wszystkie trzy rzeczy naraz: zmiana z zasłoniętego kanału jest w bazie, lista pod zasłoną jej nie pokazuje, a po powrocie pokazuje, przez cały czas na tym samym połączeniu.

**Ukryta karta przeglądarki albo zminimalizowane okno.** Tu nic się nie wstrzymuje. Słuchacze w `flutter_riverpod` są wstrzymywane przez `TickerMode`, a ten wyłączają tylko widgety, które chowają część drzewa: `Overlay` (stąd `Navigator`), `IndexedStack`, `Hero` w locie, `AnimatedCrossFade` i podobne. Cykl życia aplikacji go nie zmienia. Kanał działa więc dalej, a kopia jest aktualna, gdy użytkownik wróci. Gdyby trzeba było oszczędzać baterię albo połączenia serwera, kanał można zamykać przy `AppLifecycleState.hidden` (`AppLifecycleListener`). W tej aplikacji nie jest to potrzebne.

Zamykanie kanału na czas zasłonięcia ekranu jest ćwiczeniem 3.

## 7. Na prawdziwym serwerze

Uruchom serwer i aplikację w przeglądarce, zaloguj się jako Ala i otwórz Dom. Ikona w pasku aplikacji pokazuje działający kanał:

![Ekran zadań projektu Dom: osiem zadań, „Odebrać paczkę” niezaznaczone, w pasku aplikacji ikona chmurki z ptaszkiem obok przycisku synchronizacji](img/m2_6_przed.png)

W terminalu dodaj zadanie i oznacz „Odebrać paczkę” jako zrobione, z konta Ali, tak jak w module 2.2:

```console
$ dart run taskboard_client task-add 1 "Podlać kwiaty"
10	[ ] Podlać kwiaty  v1
$ dart run taskboard_client task-done 5
5	[x] Odebrać paczkę  v2
```

Lista w przeglądarce zmienia się sama, bez odświeżania strony i bez klikania:

![Ten sam ekran po zmianach z terminala: „Odebrać paczkę” zaznaczone, na końcu nowe zadanie „Podlać kwiaty”, nad ikoną chmurki podpowiedź „Zmiany innych widać na bieżąco”](img/m2_6_na_zywo.png)

Konflikt wersji z [modułu 2.2](02-klient-rest.md), w którym Ala klikała nieaktualne Mleko, zdarza się teraz rzadko: zanim Ala kliknie, kanał zwykle zdąży pokazać jej zmianę z terminala.

> **Na desktopie:** kanał otwiera `IOWebSocketChannel` z `polaczenie_io.dart`, z tym samym zaufanym certyfikatem co klient HTTP (moduł 2.1). Na webie gniazdo otwiera przeglądarka, a certyfikatom ufa sama.

## 8. Testy

### Gniazdo w pamięci

Testy nie mają serwera WebSocket, więc `otworzKanal` dostaje gniazdo w pamięci, podobne do `FakeSocket` z testów `LiveWatcher` w pakiecie wspólnym. `StreamChannelMixin` z `stream_channel` daje resztę metod `StreamChannel`, a klasa implementuje tylko to, czego używa `LiveWatcher`: `ready`, `stream`, `sink` i `closeCode`. Wiadomości od aplikacji trafiają do funkcji `odbierz`, a atrapa serwera odpowiada przez `wyslij` i zamyka gniazdo przez `zamknij`. Utwórz `test/kanal_testowy.dart`:

<details><summary>Pełny plik: <code>test/kanal_testowy.dart</code> (75 linii)</summary>

```dart
// plik: test/kanal_testowy.dart
import 'dart:async';
import 'dart:convert';

import 'package:stream_channel/stream_channel.dart';
import 'package:taskboard_shared/taskboard_shared.dart'
    show ClientMessage, ServerMessage;
import 'package:web_socket_channel/web_socket_channel.dart';

/// Gniazdo WebSocket w pamięci, jak FakeSocket w testach LiveWatcher
/// (pakiet wspólny). Wiadomości od aplikacji trafiają do [odbierz],
/// a „serwer” odpowiada przez [wyslij] i [zamknij].
class KanalTestowy
    with StreamChannelMixin<dynamic>
    implements WebSocketChannel {
  KanalTestowy(this.odbierz) : ready = Future.value();

  /// Kanał, który się nie połączy: serwer nieosiągalny.
  KanalTestowy.nieudany()
    : odbierz = _nic,
      ready = Future.error(WebSocketChannelException('Brak połączenia'));

  final void Function(KanalTestowy kanal, ClientMessage wiadomosc) odbierz;
  final _przychodzace = StreamController<dynamic>();

  @override
  final Future<void> ready;
  @override
  int? closeCode;
  @override
  String? closeReason;

  void wyslij(ServerMessage wiadomosc) {
    if (!_przychodzace.isClosed) {
      _przychodzace.add(jsonEncode(wiadomosc.toJson()));
    }
  }

  void zamknij([int? kod]) {
    if (_przychodzace.isClosed) return;
    closeCode = kod;
    unawaited(_przychodzace.close());
  }

  bool get zamkniety => _przychodzace.isClosed;

  @override
  Stream<dynamic> get stream => _przychodzace.stream;
  @override
  late final WebSocketSink sink = _Wyjscie(this);
  @override
  String? get protocol => null;

  static void _nic(KanalTestowy _, ClientMessage _) {}
}

class _Wyjscie implements WebSocketSink {
  _Wyjscie(this._kanal);

  final KanalTestowy _kanal;

  @override
  void add(Object? data) => _kanal.odbierz(
    _kanal,
    ClientMessage.fromJson(jsonDecode(data as String) as Map<String, Object?>),
  );
  @override
  Future<void> close([int? closeCode, String? closeReason]) async =>
      _kanal.zamknij(closeCode);
  @override
  void addError(Object error, [StackTrace? stackTrace]) {}
  @override
  Future<void> addStream(Stream<dynamic> stream) => stream.forEach(add);
  @override
  Future<void> get done => Future.value();
}
```

</details>

`polaczenieTestowe` dostaje opcjonalny kanał. Bez niego gniazdo łączy się, ale serwer nic nie mówi, więc stare testy działają jak dotąd, z ikoną „brak połączenia”. Wcześniej `otworzKanal` rzucał `UnimplementedError`, a z ekranem obserwującym kanał rzucałby w każdym teście. Zmień `test/pomocnicze.dart`:

```diff
 import 'package:tablica/dane/polaczenie.dart';
 import 'package:tablica/l10n/app_localizations.dart';
 import 'package:tablica/wspolne/motyw.dart';
+import 'package:web_socket_channel/web_socket_channel.dart';
+
+import 'kanal_testowy.dart';
 
 /// Nadpisanie połączenia: zamiast sieci MockClient z funkcją [obsluga].
-Override polaczenieTestowe(MockClientHandler obsluga) =>
-    polaczenieProvider.overrideWithValue((
-      klient: MockClient(obsluga),
-      otworzKanal: (_) => throw UnimplementedError('kanał na żywo: 2.6'),
-    ));
+/// Bez [kanal] kanał na żywo łączy się, ale serwer nic przez niego nie mówi.
+Override polaczenieTestowe(
+  MockClientHandler obsluga, {
+  WebSocketChannel Function(Uri)? kanal,
+}) => polaczenieProvider.overrideWithValue((
+  klient: MockClient(obsluga),
+  otworzKanal: kanal ?? (_) => KanalTestowy((_, _) {}),
+));
 
 /// Baza w pamięci zamiast pliku na dysku: każdy test zaczyna od pustej.
 Override bazaTestowa() => bazaProvider.overrideWith((ref) {
```

### Atrapa z kanałem

Atrapa serwera dostaje skrót protokołu z modułu 5.2 backendu: `welcome` po połączeniu, `authenticated` dla ważnego tokenu (inaczej zamknięcie `4401`), zamknięcie `4426` przy odrzuconej wersji, a przy `subscribe` zaległości z dziennika i `subscribed`. Każdy wpis do dziennika idzie też do subskrybentów. `bezSieci` zrywa teraz otwarte kanały, a nowe nie mogą się połączyć. Flaga `wymagajResynchronizacji` udaje serwer z przyciętym dziennikiem. Zmień `test/atrapa_serwera.dart`:

```diff
 import 'package:http/http.dart' as http;
 import 'package:tablica/domena/model.dart';
 import 'package:taskboard_shared/taskboard_shared.dart'
-    show TaskChange, TaskChanged;
-
+    show
+        Authenticate,
+        Authenticated,
+        ClientMessage,
+        ResyncRequired,
+        Subscribe,
+        Subscribed,
+        TaskChange,
+        TaskChanged,
+        Welcome;
+import 'package:web_socket_channel/web_socket_channel.dart';
+
+import 'kanal_testowy.dart';
 import 'pomocnicze.dart';
 
 /// Serwer tablicy w pamięci. Umie tylko to, czego używa aplikacja:
 /// logowanie, projekt nr 1 i jego zadania, po dwa na stronie, z wersjami
-/// i dziennikiem zmian do synchronizacji.
+/// i dziennikiem zmian do synchronizacji, oraz kanał na żywo.
 class AtrapaSerwera {
   AtrapaSerwera({this.rola = ProjectRole.owner});
 
 …
   /// Za dużo nieudanych prób logowania: 429.
   var ograniczLogowanie = false;
 
-  /// Serwer nieosiągalny: każde zapytanie kończy się błędem połączenia.
-  var bezSieci = false;
+  /// Serwer nieosiągalny: każde zapytanie kończy się błędem połączenia,
+  /// a otwarte kanały na żywo się zrywają.
+  bool get bezSieci => _bezSieci;
+  set bezSieci(bool wartosc) {
+    _bezSieci = wartosc;
+    if (wartosc) zerwijKanaly();
+  }
+
+  var _bezSieci = false;
+
+  /// Przy subskrypcji z `since`: resyncRequired zamiast zaległych zdarzeń,
+  /// jak serwer po przycięciu dziennika (moduł 5.4 backendu).
+  var wymagajResynchronizacji = false;
+
+  /// Kanały na żywo subskrybujące projekt 1.
+  final _subskrybenci = <KanalTestowy>[];
+
+  /// Ile kanałów na żywo otworzyła aplikacja.
+  var otwarteKanaly = 0;
 
   /// Dziennik zmian zadań, jak task_events na serwerze (moduł 6.2).
   final dziennik = <TaskChanged>[];
 …
     return true;
   }
 
-  void _zapisz(TaskChange zmiana, Task zadanie) => dziennik.add(
-    TaskChanged(
+  void _zapisz(TaskChange zmiana, Task zadanie) {
+    final zdarzenie = TaskChanged(
       seq: dziennik.length + 1,
       projectId: 1,
       change: zmiana,
       taskId: zadanie.id,
       task: zmiana == TaskChange.deleted ? null : zadanie,
-    ),
-  );
+    );
+    dziennik.add(zdarzenie);
+    for (final kanal in _subskrybenci) {
+      kanal.wyslij(zdarzenie);
+    }
+  }
+
+  /// Kanał na żywo (`polaczenieTestowe(…, kanal: serwer.otworzKanal)`).
+  WebSocketChannel otworzKanal(Uri adres) {
+    if (bezSieci) return KanalTestowy.nieudany();
+    otwarteKanaly++;
+    return KanalTestowy(_naZywo)..wyslij(const Welcome(1));
+  }
+
+  /// Zrywa wszystkie kanały na żywo, jak restart serwera.
+  void zerwijKanaly() {
+    for (final kanal in _subskrybenci) {
+      kanal.zamknij();
+    }
+    _subskrybenci.clear();
+  }
+
+  /// Protokół z modułu 5.2 backendu, w skrócie: tylko projekt 1.
+  void _naZywo(KanalTestowy kanal, ClientMessage wiadomosc) {
+    switch (wiadomosc) {
+      case Authenticate() when odrzucWersje:
+        kanal.zamknij(4426);
+      case Authenticate(:final accessToken)
+          when _token != null && accessToken == _token:
+        kanal.wyslij(const Authenticated(1));
+      case Authenticate():
+        kanal.zamknij(4401);
+      case Subscribe(since: _?) when wymagajResynchronizacji:
+        kanal.wyslij(const ResyncRequired(1));
+        _subskrybuj(kanal);
+      case Subscribe(since: final od):
+        dziennik.skip(od ?? dziennik.length).forEach(kanal.wyslij);
+        _subskrybuj(kanal);
+      case _:
+        break;
+    }
+  }
+
+  void _subskrybuj(KanalTestowy kanal) {
+    _subskrybenci
+      ..removeWhere((k) => k.zamkniety)
+      ..add(kanal);
+    kanal.wyslij(Subscribed(1, lastSeq: dziennik.length));
+  }
 
   /// GET /changes: bez [od] pełny stan, inaczej zmiany po numerze [od].
   http.Response _zmiany(int? od) => odpowiedzJson({
```

### Co sprawdzają testy

Nowe testy są w `test/ui/na_zywo_test.dart`. Każdy otwiera aplikację z kanałem atrapy:

| Test | Co sprawdza |
|---|---|
| `zmiany innych na liście bez klikania` | dodanie, zmiana i usunięcie od Olka na liście; jedna synchronizacja przy otwarciu i żadnej więcej |
| `kanał wraca: zmiany bez sieci wysłane bez klikania` | ikona przy zerwanym kanale; po powrocie sieci synchronizacja sama wysyła kolejkę |
| `resyncRequired: zaległości przez synchronizację` | po `resyncRequired` druga synchronizacja pobiera to, co umknęło |
| `kanał odrzuca wersję: ekran aktualizacji` | `4426` z kanału pokazuje ten sam ekran co `426` |
| `zasłonięty ekran: kopia aktualna, lista stoi, kanał zostaje` | sekcja 6: wstrzymanie w `Navigator` |

Pierwszy test liczy zapytania `GET /changes`, żeby pokazać, że zmiany przyszły kanałem, a nie z synchronizacji:

```dart nocheck
    // Olek dodaje zadanie i odznacza Mleko na swoim urządzeniu.
    serwer
      ..dodajZadanie('Chleb')
      ..zmienZadanie(1, zrobione: true);
    await tester.pumpAndSettle();

    expect(find.text('Chleb'), findsOneWidget);
```

Test zasłoniętego ekranu dokłada ekran przez `NavigatorState.push`, a kopię podgląda bezpośrednio w bazie, z pominięciem providerów. Lista pod zasłoną dalej jest w drzewie widgetów, więc `skipOffstage: false` pozwala ją sprawdzić:

```dart nocheck
    expect(wKopii.last, ['Mleko', 'Chleb']); // zdarzenie zapisane w kopii
    // Lista jest w drzewie, ale poza sceną, i stoi w miejscu.
    expect(find.text('Mleko', skipOffstage: false), findsOneWidget);
    expect(find.text('Chleb', skipOffstage: false), findsNothing);
```

> **Pułapka:** pierwsza wersja tego testu czekała na kopię wprost: `await repozytorium.obserwuj(1).first` w treści `testWidgets`. Test nie skończył się wcale: proces testu stał bez użycia procesora, a nie przerwał go nawet `--timeout`. Treść testu widgetu działa na udawanym zegarze (`FakeAsync`), a strumień `drift` potrzebuje do odpowiedzi kolejnych obiegów pętli zdarzeń, których nikt nie wywołał, bo test czekał. To samo dotyczy `await` na anulowaniu subskrypcji takiego strumienia. W teście widgetu słuchaj strumienia przez `listen`, przesuwaj czas przez `pump` i nie czekaj na anulowanie (`unawaited(podglad.cancel())`; resztę zrobi `rozbierz`).

Pełny plik testów:

<details><summary>Pełny plik: <code>test/ui/na_zywo_test.dart</code> (178 linii)</summary>

```dart
// plik: test/ui/na_zywo_test.dart
import 'dart:async';

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/dane/repozytorium_zadan.dart';
import 'package:tablica/ui/aplikacja.dart';

import '../atrapa_serwera.dart';
import '../pomocnicze.dart';

/// Aplikacja z kanałem na żywo atrapy, zalogowana, na ekranie Domu.
Future<void> otworzDom(WidgetTester tester, AtrapaSerwera serwer) async {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
  await tester.pumpWidget(
    ProviderScope(
      retry: bezPonawiania,
      overrides: [
        polaczenieTestowe(serwer.obsluz, kanal: serwer.otworzKanal),
        bazaTestowa(),
      ],
      child: const AplikacjaTablicy(),
    ),
  );
  await tester.pumpAndSettle();
  await tester.enterText(find.byType(TextField).at(0), 'ala@example.com');
  await tester.enterText(find.byType(TextField).at(1), AtrapaSerwera.haslo);
  await tester.tap(find.text('Zaloguj'));
  await tester.pumpAndSettle();
  await tester.tap(find.text('Dom'));
  await tester.pumpAndSettle();
}

/// Czas na ponowne połączenie: pierwsza próba po 250–500 ms.
Future<void> poczekajNaPolaczenie(WidgetTester tester) async {
  await tester.pump(const Duration(seconds: 1));
  await tester.pumpAndSettle();
}

int ileSynchronizacji(AtrapaSerwera serwer) =>
    serwer.zapytania.where((z) => z == 'GET /api/projects/1/changes').length;

void main() {
  testWidgets('zmiany innych na liście bez klikania', (tester) async {
    final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    await otworzDom(tester, serwer);
    expect(find.byTooltip('Zmiany innych widać na bieżąco'), findsOneWidget);
    // Jedna synchronizacja przy otwarciu; połączenie jej nie powtarza.
    expect(ileSynchronizacji(serwer), 1);

    // Olek dodaje zadanie i odznacza Mleko na swoim urządzeniu.
    serwer
      ..dodajZadanie('Chleb')
      ..zmienZadanie(1, zrobione: true);
    await tester.pumpAndSettle();

    expect(find.text('Chleb'), findsOneWidget);
    expect(
      tester
          .widget<CheckboxListTile>(
            find.widgetWithText(CheckboxListTile, 'Mleko'),
          )
          .value,
      isTrue,
    );

    serwer.usunZadanie(2);
    await tester.pumpAndSettle();

    expect(find.text('Chleb'), findsNothing);
    expect(ileSynchronizacji(serwer), 1); // wszystko przyszło kanałem
    await rozbierz(tester);
  });

  testWidgets('kanał wraca: zmiany bez sieci wysłane bez klikania', (
    tester,
  ) async {
    final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    await otworzDom(tester, serwer);

    serwer.bezSieci = true;
    await tester.tap(find.text('Mleko'));
    await tester.pumpAndSettle();
    expect(find.text('Czeka na wysłanie'), findsOneWidget);
    expect(
      find.byTooltip('Brak połączenia na żywo. Łączę ponownie…'),
      findsOneWidget,
    );

    serwer.bezSieci = false;
    // Kolejne próby co 0,5 s, 1 s, 2 s…: najpóźniej po 4 s jest połączenie.
    await tester.pump(const Duration(seconds: 4));
    await tester.pumpAndSettle();

    expect(find.text('Czeka na wysłanie'), findsNothing);
    expect(serwer.zadania[1]!.done, isTrue);
    expect(find.byTooltip('Zmiany innych widać na bieżąco'), findsOneWidget);
    await rozbierz(tester);
  });

  testWidgets('resyncRequired: zaległości przez synchronizację', (
    tester,
  ) async {
    final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    await otworzDom(tester, serwer);

    serwer
      ..zerwijKanaly()
      ..wymagajResynchronizacji = true
      ..dodajZadanie('Chleb');
    await poczekajNaPolaczenie(tester);

    expect(find.text('Chleb'), findsOneWidget);
    expect(ileSynchronizacji(serwer), 2);
    await rozbierz(tester);
  });

  testWidgets('kanał odrzuca wersję: ekran aktualizacji', (tester) async {
    final serwer = AtrapaSerwera();
    await otworzDom(tester, serwer);

    serwer
      ..odrzucWersje = true
      ..zerwijKanaly();
    await poczekajNaPolaczenie(tester);

    expect(find.text('Potrzebna nowsza wersja'), findsOneWidget);
    await rozbierz(tester);
  });

  testWidgets('zasłonięty ekran: kopia aktualna, lista stoi, kanał zostaje', (
    tester,
  ) async {
    final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    await otworzDom(tester, serwer);
    // Podgląd bazy z pominięciem providerów: co jest w kopii.
    final kontener = ProviderScope.containerOf(
      tester.element(find.text('Mleko')),
    );
    final wKopii = <List<String>>[];
    final podglad = kontener
        .read(repozytoriumZadanProvider)
        .obserwuj(1)
        .listen(
          (kopia) => wKopii.add([for (final z in kopia.zadania) z.title]),
        );

    // Inny ekran zasłania listę, np. ustawienia.
    final nawigator = tester.state<NavigatorState>(
      find.byType(Navigator).first,
    );
    unawaited(
      nawigator.push(
        MaterialPageRoute<void>(
          builder: (_) => const Scaffold(body: Text('Zasłona')),
        ),
      ),
    );
    await tester.pumpAndSettle();
    serwer.dodajZadanie('Chleb');
    await tester.pumpAndSettle();

    expect(wKopii.last, ['Mleko', 'Chleb']); // zdarzenie zapisane w kopii
    // Lista jest w drzewie, ale poza sceną, i stoi w miejscu.
    expect(find.text('Mleko', skipOffstage: false), findsOneWidget);
    expect(find.text('Chleb', skipOffstage: false), findsNothing);

    nawigator.pop();
    await tester.pumpAndSettle();

    expect(find.text('Chleb'), findsOneWidget);
    expect(serwer.otwarteKanaly, 1); // to samo połączenie przez cały czas
    unawaited(podglad.cancel()); // dokończy się w rozbierz
    await rozbierz(tester);
  });
}
```

</details>

Całość:

```console
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 8.2s)
$ flutter test
…
00:09 +47: All tests passed!
```

Układ `lib/` po tym module:

```
lib/
├── dane/
│   ├── na_zywo.dart             obserwatorProjektu, typy zdarzeń LiveWatcher (nowy)
│   ├── repozytorium_zadan.dart  ostatniaZmiana, aktualna, zastosuj
│   └── …
├── domena/
│   ├── model.dart               eksport TaskChanged
│   └── repozytoria.dart         trzy nowe metody RepozytoriumZadan
├── ui/
│   ├── zadania/
│   │   ├── kanal_projektu.dart  StanKanalu, kanalProjektuProvider (nowy)
│   │   ├── ekran_zadan.dart     IkonaKanalu
│   │   └── …
│   └── …
└── …
```

## Ćwiczenia

### Ćwiczenie 1: Zerwanie pod zasłoną (Przewidź wynik)

Ala otwiera Dom, a potem ekran ustawień, który zasłania listę. W tym czasie serwer się restartuje: kanał zostaje zerwany, a po sekundzie `LiveWatcher` łączy się ponownie. Olek dodaje dwa zadania, jedno przed restartem, drugie po nim. Ala wraca do listy. Co było w kopii w trakcie, kiedy zadania pojawią się na liście i jaką ikonę Ala zobaczy po powrocie?

<details>
<summary>Odpowiedź</summary>

Pierwsze zadanie Olka trafia do kopii od razu, choć ekran jest zasłonięty: `LiveTaskChanged` nie ma `yield`, więc wstrzymanie go nie zatrzymuje (sekcja 6). Potem przychodzi `LiveDisconnected`, a funkcja `async*` staje na `yield StanKanalu.rozlaczony` i czeka na wznowienie subskrypcji. `LiveWatcher` w tym czasie działa dalej: łączy się ponownie, odtwarza zaległości i odbiera drugie zadanie, ale `LiveConnected` i drugie `LiveTaskChanged` czekają w jego buforze. Kopia ma więc tylko pierwsze zadanie.

Po powrocie Ali subskrypcja zostaje wznowiona. Funkcja wysyła stan `rozlaczony`, przetwarza `LiveConnected` (wysyła `polaczony`), a potem zapisuje drugie zadanie. Wszystko dzieje się w ułamku sekundy, więc Ala zobaczy oba zadania i ikonę działającego kanału. Test `zasłonięty ekran: kopia aktualna, lista stoi, kanał zostaje` w `test/ui/na_zywo_test.dart` sprawdza pierwszą część, a program z pułapki w sekcji 6 pokazuje zachowanie `async*`.

</details>

### Ćwiczenie 2: Zdarzenie a kolejka (Pytanie)

`zastosuj` zwraca `false`, gdy w kopii czeka choćby jedna zmiana, nawet jeśli dotyczy innego zadania niż zdarzenie. Czy wystarczyłoby sprawdzać, czy kolejka zawiera zmianę tego samego zadania? Co by się stało z `lastSeq`?

<details>
<summary>Odpowiedź</summary>

Dla samego zadania wystarczyłoby: zdarzenie o innym zadaniu nie nadpisze lokalnej zmiany. Kłopot jest z `lastSeq`. Synchronizacja najpierw wysyła kolejkę, a potem pobiera zmiany od `lastSeq`. Kopia z `lastSeq` przesuniętym przez zdarzenie nie pobrałaby zmian sprzed tego zdarzenia, które pominięto, bo dotyczyły zadania z kolejki. Ich numery są niższe. Kopia dostałaby dziurę: zadanie zmienione przez kogoś innego zostałoby w wersji lokalnej aż do kolejnej zmiany tego zadania. Prosty warunek „kolejka pusta” uniemożliwia dziury. Kosztuje dodatkową synchronizację w krótkim czasie, gdy kolejka nie jest pusta, a z siecią kolejka opróżnia się po pierwszej udanej synchronizacji.

</details>

### Ćwiczenie 3: Kanał zamknięty pod zasłoną (Zadanie)

Zmień provider kanału tak, żeby zamykał gniazdo, gdy ekran jest zasłonięty, i otwierał je po powrocie. Wykorzystaj `ref.onCancel` i `ref.onResume` z modułu 1.4. Po powrocie kopia ma nadrobić to, co przyszło w czasie zasłonięcia.

<details>
<summary>Odpowiedź</summary>

`onCancel` zatrzymuje obserwatora. Zatrzymanego `LiveWatcher` nie da się uruchomić ponownie, więc `onResume` przebudowuje cały provider. Nowe zbudowanie tworzy nowego obserwatora, a ten subskrybuje projekt od `ostatniaZmiana`, więc serwer odtworzy wszystko, co przyszło w międzyczasie:

```dart nocheck
  ref
    ..onCancel(obserwator.stop)
    ..onResume(
      () => scheduleMicrotask(() {
        if (ref.mounted) ref.invalidateSelf();
      }),
    );
```

Prostsze `..onResume(ref.invalidateSelf)` nie działa:

```
'package:riverpod/src/core/ref.dart': Failed assertion: line 241 pos 9: '_debugCallbackStack == 0': Cannot use Ref or modify other providers inside life-cycles/selectors.
```

W trakcie wywołań cyklu życia Riverpod blokuje `Ref`, więc unieważnienie trzeba odłożyć do mikrozadania, a w nim sprawdzić `ref.mounted`. `onCancel` przychodzi także przed zniszczeniem providera po wyjściu z ekranu. Wtedy `stop()` zostaje wywołane dwa razy, co `LiveWatcher` znosi (`if (_stopped) return`).

Rozwiązanie jest w `test/ui/kanal_zamykany.dart` jako osobny provider `kanalZamykanyProvider`. Dwa testy `moduł 2.6, ćwiczenie 3` w `test/ui/cwiczenia_test.dart` wstrzymują słuchacza (`ProviderSubscription.pause()`, jak `TickerMode`), dodają zadanie i wznawiają. Z `kanalProjektuProvider` aplikacja przez cały czas korzysta z jednego gniazda. Z rozwiązaniem otwiera drugie, a zadanie i tak trafia do kopii, z zaległości.

Czy warto? Gniazdo WebSocket kosztuje niewiele, a ponowne połączenie to kolejne zapytania `authenticate` i `subscribe` przy każdym powrocie na ekran. W tej aplikacji zostawiamy kanał otwarty.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `Stream<T> f(Ref ref) async* { … }` z `@riverpod` | `StreamProvider`; każde `yield` to nowy stan | stan z kolejnych zdarzeń |
| `await for (final x in strumien)` | zdarzenia po kolei, jedno naraz | przetwarzanie kanału |
| `LiveWatcher(api, projektId, connect:)` | klient kanału na żywo z ponownym łączeniem | `obserwatorProjektu` |
| `obserwator.lastSeq = …` przed `updates` | od którego numeru serwer odtworzy zaległości | pierwsze połączenie |
| `updates` | strumień z jednym słuchaczem; obserwacja startuje przy subskrypcji | jeden obserwator na zbudowanie providera |
| `ref.onDispose(obserwator.stop)` | zamyka gniazdo razem z providerem | wyjście z ekranu |
| `ref.mounted` po `await` | provider mógł zostać zniszczony | każdy `ref.read` po czekaniu |
| `zastosuj` / `aktualna` | zdarzenie do kopii; czy kopia nie wymaga synchronizacji | spójność kanału i kopii |
| wstrzymany słuchacz | `onCancel`, `subscription.pause()`; `async*` staje na `yield` | ekran zasłonięty w `Navigator` |
| `ref.onCancel` / `ref.onResume` | brak aktywnych słuchaczy / powrót | zamykanie kanału pod zasłoną |
| `scheduleMicrotask(ref.invalidateSelf)` | unieważnienie poza wywołaniem cyklu życia | w `onResume` |
| `StreamChannelMixin` | gniazdo WebSocket w pamięci | testy kanału |
| `find.text(…, skipOffstage: false)` | szuka także w zasłoniętych ekranach | test wstrzymania |

## Podsumowanie

1. Kanał na żywo zasila lokalną kopię, a nie ekran. Ekran widzi zmiany z kanału tak samo jak każdą inną, przez `watch()` z bazy.
2. `kanalProjektuProvider` to `StreamProvider` z `async*`: tworzy `LiveWatcher` od numeru z kopii, przekłada każde zdarzenie na zapis, synchronizację albo stan ikony i zamyka gniazdo w `onDispose`.
3. Zdarzenie trafia do kopii tylko wtedy, gdy jest pobrana i bez kolejki. W pozostałych przypadkach, a także po `resyncRequired` i po ponownym połączeniu z niewysłanymi zmianami, rusza synchronizacja z modułu 2.5.
4. `LiveSessionEnded` nie wymaga osobnej obsługi, bo sesję kończy już `TaskboardApi`. `LiveUpgradeRequired` zgłasza ten sam stan co `426`, więc pokazuje się ten sam ekran.
5. Wyjście z ekranu zamyka gniazdo. Zasłonięcie wstrzymuje subskrypcję, ale funkcja `async*` staje dopiero na `yield`, a gniazdo zostaje otwarte. Ukryte okno nie wstrzymuje niczego.
6. Na prawdziwym serwerze zmiana z terminala pojawiła się w przeglądarce bez odświeżania. Aplikacja działa teraz bez sieci, wysyła zmiany sama, gdy sieć wraca, i pokazuje zmiany innych na bieżąco.
