---
id: "4.1"
title: "Projekt: dokończ klienta tablicy"
difficulty: "advanced"
section: "04-projekt"
prerequisites:
  - "Warstwy aplikacji i providery infrastruktury"
  - "Praca bez sieci: lokalna baza i synchronizacja"
  - "Ustawienia: język i motyw jako providery"
  - "Testy providerów"
  - "Testy widgetów ze stanem"
---

# 4.1 Projekt: dokończ klienta tablicy

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** cała część 2 ([Warstwy](../02-aplikacja/01-warstwy.md) … [Ustawienia](../02-aplikacja/07-ustawienia.md)) i część 3 ([Testy providerów](../03-testy/01-testy-providerow.md), [Testy widgetów ze stanem](../03-testy/02-testy-widgetow.md)); z tutorialu podstaw [Responsywność](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/03-responsywnosc.md) i [Projekt: przeglądarka notatek](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/07-projekt/01-przegladarka-notatek.md); z tutorialu backendu [Podłączenie aplikacji Flutter](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/02-aplikacja-flutter.md)
- **Cele nauki:**
  1. Samodzielnie dodać do aplikacji z Riverpodem funkcję od warstwy danych po ekran, korzystając z wzorców z wcześniejszych modułów
  2. Edytować dane przez kopię offline i rozumieć, gdzie trafia konflikt `409`
  3. Ograniczać interfejs według roli użytkownika i tłumaczyć błędy serwera na wyjątki domeny
  4. Zbudować układ „lista obok szczegółów” sterowany szerokością okna i adresem
  5. Zmienić schemat bazy `drift` z migracją, która nie gubi danych
  6. Zbudować wersje wydawnicze na web i macOS i połączyć aplikację desktopową z serwerem po HTTPS

---

Klient tablicy z części 2 loguje się, pokazuje projekty i zadania, działa bez sieci, dostaje zmiany na żywo i pamięta ustawienia. Brakuje mu kilku rzeczy, bez których trudno go nazwać gotowym: nie da się zmienić tytułu zadania ani ustawić terminu, nie widać, kto jeszcze ma dostęp do projektu, na szerokim monitorze lista zadań zajmuje wąski pas na środku, a moduł 2.5 zostawił dwa ograniczenia lokalnej kopii. Na koniec aplikacja rozmawiała dotąd z serwerem do ćwiczeń po HTTP.

W tym module dokończysz klienta sam. Każda funkcja ma **specyfikację** (co ma działać), **wskazówki** (który wzorzec z którego modułu się przyda i na co uważać) i **rozwiązanie referencyjne** w rozwijanym bloku, z testami. Spróbuj najpierw bez niego. Gotowa aplikacja na szerokim oknie wygląda tak:

![Ekran projektu Dom w oknie 1280 px: po lewej pole nowego zadania i lista dziesięciu zadań z przyciskami usuwania i strzałkami szczegółów, ostatnie zadanie wyróżnione; po prawej szczegóły zadania „Zawieźć auto do przeglądu” z polem Zrobione, terminem „poniedziałek, 21 grudnia 2026”, przyciskami zmiany i usunięcia terminu oraz datą ostatniej zmiany](img/m4_1_szeroki.png)

## 1. Jak pracować z tym modułem

Punktem wyjścia jest stan projektu `tablica` po module 3.2 (85 testów). Rozwiązania referencyjne zmieniają go tak samo jak dotychczasowe moduły: nowe pliki w całości, zmienione jako diff, a pliki po zmianach w rozwijanym bloku. Wyjątkiem są dwa najdłuższe pliki, `ekran_zadan.dart` i `baza.dart`: dla nich wystarczą diffy, bo ich ostatnie pełne wersje pokazują moduły 2.5 (`baza.dart`) i 2.6 (`ekran_zadan.dart`; moduł 2.7 dołożył do niego tylko przycisk ustawień). Kolejność sekcji jest kolejnością pracy: najpierw teksty, potem cztery funkcje, a na końcu HTTPS i wersje wydawnicze.

Każda funkcja składa się z elementów, które już znasz:

- **Szczegóły i edycja zadania** — zmiana w kopii i kolejce ([2.5](../02-aplikacja/05-offline.md#4-repozytorium-na-kopii-lokalnej)), rodzina providerów z dwoma argumentami ([1.4](../01-podstawy/04-rodziny-cykl-zycia.md), [1.5](../01-podstawy/05-generator.md#4-rodziny-i-dane-asynchroniczne)), walidacja przed kolejką ([2.4](../02-aplikacja/04-bledy.md#4-walidacja-422-przy-polu), [2.5](../02-aplikacja/05-offline.md)), daty w języku z ustawień ([2.7](../02-aplikacja/07-ustawienia.md)).
- **Członkowie projektu** — repozytorium i wyjątki domeny ([2.1](../02-aplikacja/01-warstwy.md#2-trzy-warstwy), [2.4](../02-aplikacja/04-bledy.md)), `AsyncNotifier` z odświeżeniem po zmianie ([1.3](../01-podstawy/03-async-notifier.md#5-asyncnotifier-dane-z-serwera-które-użytkownik-zmienia)), interfejs według roli ([2.2](../02-aplikacja/02-klient-rest.md#7-ekran-zadań)), trasa `go_router` ([2.3](../02-aplikacja/03-sesja.md#5-router-zamiast-bramki)).
- **Układ responsywny** — klasy szerokości ([basics 2.3](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/03-responsywnosc.md)), adres jako jedyne źródło otwartego elementu ([basics 7.1](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/07-projekt/01-przegladarka-notatek.md)).
- **Kopie per użytkownik i wylogowanie** — schemat `drift` i kolejka operacji ([2.5](../02-aplikacja/05-offline.md#3-baza-kopie-i-zadania)), sesja ([2.3](../02-aplikacja/03-sesja.md)).
- **HTTPS i wersje wydawnicze** — połączenie zależne od platformy i konfiguracja z `local.json` ([2.1](../02-aplikacja/01-warstwy.md#3-providery-infrastruktury), [backend 9.2](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/02-aplikacja-flutter.md)).
- **Testy** — atrapa serwera, kontener testu, start pod adresem, rozmiar okna ([3.1](../03-testy/01-testy-providerow.md), [3.2](../03-testy/02-testy-widgetow.md)).

Nowe i zmienione pliki:

```
tablica/
├── .gitignore                         + local.json
├── tool/local_config.sh               kopia z taskboard_app (moduł 9.2 backendu)
├── lib/
│   ├── domena/model.dart              + Member, TaskPatch
│   ├── domena/repozytoria.dart        członkowie, zmien, oczekujaceRazem, usunKopie, OstatniWlasciciel
│   ├── dane/repozytoria_api.dart      członkowie przez REST, 422 i 409 jako wyjątki domeny
│   ├── dane/baza.dart                 klucz (projekt, użytkownik), schemat 2 z migracją
│   ├── dane/repozytorium_zadan.dart   zmien, oczekujaceRazem, usunKopie
│   ├── wspolne/klasa_szerokosci.dart  klasy szerokości okna
│   ├── l10n/app_pl.arb, app_en.arb    prefiksy szczegoly, czlonkowie, projekty
│   └── ui/
│       ├── komunikaty.dart            + OstatniWlasciciel
│       ├── nawigacja/trasy.dart       ?zadanie=, /projekty/:id/czlonkowie
│       ├── projekty/ekran_projektow.dart   wylogowanie z pytaniem
│       ├── zadania/zadania_projektu.dart   zmien, zadanieProvider
│       ├── zadania/szczegoly_zadania.dart  szczegóły, kalendarz, dialog tytułu
│       ├── zadania/ekran_zadan.dart        układ lista + szczegóły
│       └── czlonkowie/                     czlonkowie.dart, ekran_czlonkow.dart
└── test/
    ├── atrapa_serwera.dart, atrapy.dart   członkowie, termin, cudza zmiana tytułu
    ├── dane/projekt_koncowy_test.dart     repozytoria, migracja, konflikt
    ├── ui/projekt_koncowy_test.dart       cała aplikacja: układ, edycja, członkowie, wylogowanie
    └── widgety/szczegoly_test.dart        termin po polsku i po angielsku, dialog tytułu
```

## 2. Teksty

Wszystkie teksty interfejsu idą przez ARB, także te z dialogów. Prefiks wynika z ekranu: `szczegoly` (panel zadania), `czlonkowie` (ekran członków), `projekty` (pytanie przy wylogowaniu, bo przycisk jest na ekranie projektów). `anuluj` i `zapisz` są wspólne dla dialogów, więc nie mają prefiksu, jak `odswiez` z modułu 2.2.

Dwa wpisy mają parametr `DateTime` z formatem, jak daty w [projekcie z tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/07-projekt/01-przegladarka-notatek.md). Wygenerowany kod sam wywoła `DateFormat` z językiem, który wybrał `MaterialApp`, czyli z ustawień z modułu 2.7. `projektyWylogowacTresc` to polska liczba mnoga, a role członków w formularzu i na liście korzystają z istniejącego `projektyRola`.

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "anuluj": "Anuluj",
  "@anuluj": {"description": "Przycisk zamykający dialog bez zmian (moduł 4.1)"},
  "zapisz": "Zapisz",
  "@zapisz": {"description": "Przycisk zapisu w dialogu (moduł 4.1)"},
  "projektyWylogowacTytul": "Wylogować?",
  "@projektyWylogowacTytul": {"description": "Tytuł pytania przed wylogowaniem, gdy zmiany czekają na wysłanie (moduł 4.1)"},
  "projektyWylogowacTresc": "{n, plural, one{1 zmiana nie dotarła na serwer. Po wylogowaniu przepadnie.} few{{n} zmiany nie dotarły na serwer. Po wylogowaniu przepadną.} many{{n} zmian nie dotarło na serwer. Po wylogowaniu przepadną.} other{{n} zmiany nie dotarło na serwer. Po wylogowaniu przepadną.}}",
  "@projektyWylogowacTresc": {"description": "Ile zmian zginie razem z lokalnymi kopiami (moduł 4.1)", "placeholders": {"n": {"type": "int"}}},
  "szczegolyOtworz": "Szczegóły",
  "@szczegolyOtworz": {"description": "Podpowiedź przycisku otwierającego szczegóły zadania (moduł 4.1)"},
  "szczegolyWybierz": "Wybierz zadanie z listy",
  "@szczegolyWybierz": {"description": "Pusty panel szczegółów na szerokim oknie (moduł 4.1)"},
  "szczegolyBrakZadania": "Tego zadania nie ma w projekcie",
  "@szczegolyBrakZadania": {"description": "Adres wskazuje zadanie, którego nie ma w kopii projektu (moduł 4.1)"},
  "szczegolyZmienTytul": "Zmień tytuł",
  "@szczegolyZmienTytul": {"description": "Podpowiedź przycisku i tytuł dialogu zmiany tytułu (moduł 4.1)"},
  "szczegolyTytul": "Tytuł",
  "@szczegolyTytul": {"description": "Pole tytułu w dialogu (moduł 4.1)"},
  "szczegolyZrobione": "Zrobione",
  "@szczegolyZrobione": {"description": "Pole wyboru w szczegółach zadania (moduł 4.1)"},
  "szczegolyTermin": "Termin: {data}",
  "@szczegolyTermin": {"description": "Termin zadania (moduł 4.1)", "placeholders": {"data": {"type": "DateTime", "format": "yMMMMEEEEd"}}},
  "szczegolyBezTerminu": "Bez terminu",
  "@szczegolyBezTerminu": {"description": "Zadanie nie ma terminu (moduł 4.1)"},
  "szczegolyUstawTermin": "Ustaw termin",
  "@szczegolyUstawTermin": {"description": "Podpowiedź przycisku otwierającego kalendarz (moduł 4.1)"},
  "szczegolyUsunTermin": "Usuń termin",
  "@szczegolyUsunTermin": {"description": "Podpowiedź przycisku usuwającego termin (moduł 4.1)"},
  "szczegolyZmieniono": "Ostatnia zmiana na serwerze: {data}",
  "@szczegolyZmieniono": {"description": "Pole updatedAt zadania w strefie użytkownika (moduł 4.1)", "placeholders": {"data": {"type": "DateTime", "format": "yMMMMd"}}},
  "czlonkowieTytul": "Członkowie",
  "@czlonkowieTytul": {"description": "Tytuł ekranu członków projektu i podpowiedź przycisku na pasku (moduł 4.1)"},
  "czlonkowieTy": "{email} (ty)",
  "@czlonkowieTy": {"description": "Własny wiersz na liście członków (moduł 4.1)", "placeholders": {"email": {"type": "String"}}},
  "czlonkowieEmail": "E-mail członka",
  "@czlonkowieEmail": {"description": "Pole adresu w formularzu dodania członka (moduł 4.1)"},
  "czlonkowieDodaj": "Dodaj",
  "@czlonkowieDodaj": {"description": "Przycisk dodania członka albo zmiany jego roli (moduł 4.1)"},
  "czlonkowieUsun": "Usuń z projektu",
  "@czlonkowieUsun": {"description": "Podpowiedź przycisku usuwania członka (moduł 4.1)"},
  "czlonkowieBlad": "Nie udało się pobrać członków",
  "@czlonkowieBlad": {"description": "Błąd ładowania listy członków (moduł 4.1)"},
  "czlonkowieBrakKonta": "Nie ma konta z takim adresem",
  "@czlonkowieBrakKonta": {"description": "Serwer odrzucił adres członka (422 przy polu email, moduł 4.1)"},
  "czlonkowieOstatniWlasciciel": "Projekt musi mieć co najmniej jednego właściciela",
  "@czlonkowieOstatniWlasciciel": {"description": "Serwer nie pozwolił usunąć ani zdegradować ostatniego właściciela (409, moduł 4.1)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "anuluj": "Cancel",
  "zapisz": "Save",
  "projektyWylogowacTytul": "Log out?",
  "projektyWylogowacTresc": "{n, plural, one{1 change has not reached the server. It will be lost when you log out.} other{{n} changes have not reached the server. They will be lost when you log out.}}",
  "szczegolyOtworz": "Details",
  "szczegolyWybierz": "Select a task from the list",
  "szczegolyBrakZadania": "This task is not in the project",
  "szczegolyZmienTytul": "Edit title",
  "szczegolyTytul": "Title",
  "szczegolyZrobione": "Done",
  "szczegolyTermin": "Due: {data}",
  "szczegolyBezTerminu": "No due date",
  "szczegolyUstawTermin": "Set due date",
  "szczegolyUsunTermin": "Remove due date",
  "szczegolyZmieniono": "Last changed on the server: {data}",
  "czlonkowieTytul": "Members",
  "czlonkowieTy": "{email} (you)",
  "czlonkowieEmail": "Member's email",
  "czlonkowieDodaj": "Add",
  "czlonkowieUsun": "Remove from project",
  "czlonkowieBlad": "Could not load members",
  "czlonkowieBrakKonta": "There is no account with this address",
  "czlonkowieOstatniWlasciciel": "The project must have at least one owner"
```

Po zmianie ARB uruchom `flutter gen-l10n` (analizator i testy same tłumaczeń nie odświeżą).

## 3. Szczegóły i edycja zadania

### Specyfikacja

- Każdy wiersz listy zadań ma przycisk „Szczegóły” (strzałka). Otwiera on panel z tytułem, polem „Zrobione”, terminem i datą ostatniej zmiany na serwerze. Przycisk widzi także przeglądający (rola `viewer`).
- Z prawem edycji (`editor`, `owner`) można zmienić tytuł w dialogu, ustawić termin w kalendarzu, usunąć termin i przełączyć „Zrobione”. Przeglądający widzi same dane, bez przycisków.
- Pusty albo za długi tytuł zostaje w dialogu z komunikatem pod polem. Dialog zamyka się dopiero po udanym zapisie.
- Daty i kalendarz są w języku wybranym w ustawieniach.
- Edycja działa bez sieci, jak dodawanie i przełączanie: zmiana trafia do kopii i kolejki, a na serwer przy synchronizacji. Gdy ktoś w tym czasie zmienił to samo pole, użytkownik dostaje komunikat o konflikcie z modułu 2.5.
- Test: termin wyświetla się po polsku i po angielsku; pusty tytuł nie zamyka dialogu; edycja offline z cudzą zmianą tytułu kończy się konfliktem, w którym wygrywa twój tytuł.

### Wskazówki

**Edycja idzie przez kopię.** Repozytorium zadań ma już `ustawZrobione`. Edycja tytułu i terminu to ta sama operacja „wczytaj, zmień, zapisz” w `_zmien`, z `ProjectReplica.update` i `TaskPatch` z pakietu wspólnego. `TaskPatch` trzeba tylko udostępnić w `domena/model.dart`. Przed kolejką sprawdź zmianę funkcją `validateTaskPatch`, tak jak `dodaj` sprawdza nowe zadanie: kolejka offline może zawierać tylko zmiany, które serwer przyjmie (moduł 2.5, ćwiczenie 3).

**Gdzie jest `409`.** W module 2.2 przełączenie zadania szło od razu na serwer z polem `version`, a `409` kończył się komunikatem i odświeżeniem. Od modułu 2.5 każda zmiana trafia najpierw do kopii, a `PendingUpdate` pamięta `base`, czyli zadanie w wersji z serwera sprzed zmiany. Wysyła ją `synchronize` z pakietu wspólnego: `PATCH` z `version` z `base`. Gdy serwer ma nowszą wersję, odpowiada `409`, a `synchronize` pobiera aktualne zadanie, porównuje pola z `base` i wysyła zmianę jeszcze raz, z nową wersją. Pola zmienione przez ciebie wygrywają. Jeśli ktoś zmienił to samo pole na inną wartość, w wyniku synchronizacji pojawia się konflikt, a `WidokZadan` z modułu 2.5 pokazuje „Ktoś zmienił te same zadania w tym samym czasie. Zostały twoje zmiany.”. Ekran szczegółów nie potrzebuje więc własnej obsługi `409`. Wystarczy, że jego zmiany idą tą samą drogą.

**Jedno zadanie z kopii.** Panel potrzebuje jednego zadania, a `zadaniaProjektuProvider(projektId)` daje całą kopię. Provider wyliczany z rodziny z dwoma argumentami, `zadanieProvider(projektId, id)`, wybiera je z niej. Generator pakuje oba argumenty w rekord, który ma `==` (moduł 1.5). Wynik to `AsyncValue<Task?>`: ładowanie i błąd kopii przechodzą bez zmian, a `null` w danych znaczy „w kopii nie ma takiego zadania”.

**Termin to dzień, nie chwila.** Serwer trzyma `due` jako chwilę w UTC. Kalendarz zwraca północ dnia w strefie użytkownika, a ta w UTC wypada w Polsce o 23:00 dnia poprzedniego. Rozwiązanie zapisuje wybrany dzień jako północ UTC (`DateTime.utc(rok, miesiąc, dzień)`) i formatuje go bez `toLocal()`. `DateFormat` formatuje pola obiektu `DateTime` tak, jak są, a dla daty w UTC są to pola w UTC. Datę ostatniej zmiany (`updatedAt`) formatuje się odwrotnie, przez `toLocal()`, bo to prawdziwa chwila.

> **Pułapka:** z `toLocal()` termin zależy od strefy czasowej komputera. W Polsce nic nie widać: północ UTC 21 grudnia to 1:00 tego samego dnia. Ten sam kod uruchomiony ze strefą `America/New_York` (`TZ=America/New_York flutter test …`) pokazuje dla `DateTime.utc(2026, 12, 21)` `Monday, December 21, 2026` bez `toLocal()` i `Sunday, December 20, 2026` z `toLocal()`. Test terminu z rozwiązania przechodzi w obu strefach.

**Kalendarz w języku aplikacji.** `showDatePicker` bierze teksty z `MaterialLocalizations` dla języka z `Localizations` (tłumaczenia Materiala z `GlobalMaterialLocalizations`, które `gen-l10n` dodał do `AppLocalizations.localizationsDelegates`). Po wybraniu polskiego w ustawieniach kalendarz ma nagłówek „Wybierz datę”, bez dodatkowej konfiguracji.

**Dialog zamyka się po zapisie.** `showDialog` z prostym `AlertDialog` zwraca wpisany tekst, ale wtedy błąd walidacji pojawiłby się dopiero po zamknięciu dialogu. Rozwiązanie daje dialogowi funkcję zapisu: dialog sam ją woła, na `NiepoprawneDane` pokazuje komunikat pod polem, a po sukcesie się zamyka.

<details><summary>Rozwiązanie referencyjne: szczegóły i edycja zadania</summary>

Domena udostępnia `TaskPatch` i `Member` (ten drugi przyda się w sekcji 4):

```diff
 export 'package:taskboard_shared/taskboard_shared.dart'
     show
         ApiException,
+        Member,
         Problem,
         Project,
         ProjectRole,
         Task,
         TaskChanged,
+        TaskPatch,
         maxTaskTitleLength;
```

Kontrakty repozytoriów dostają wszystkie metody z tego modułu naraz: członków (sekcja 4), edycję zadania, liczbę zmian w kolejkach i usuwanie kopii (sekcja 6):

```diff
 /// Projekty zalogowanego użytkownika.
 abstract interface class RepozytoriumProjektow {
   Future<List<Project>> pobierzProjekty();
+
+  Future<List<Member>> pobierzCzlonkow(int projektId);
+
+  /// Dodaje członka albo zmienia jego rolę. Rzuca [NiepoprawneDane]
+  /// z polem `email`, gdy nie ma konta z tym adresem, i [OstatniWlasciciel].
+  Future<void> ustawCzlonka(int projektId, String email, ProjectRole rola);
+
+  /// Rzuca [OstatniWlasciciel], gdy to jedyny właściciel projektu.
+  Future<void> usunCzlonka(int projektId, int uzytkownikId);
 }
 
 /// Lokalna kopia zadań projektu, tak jak widzi ją ekran.
 …
 
   Future<void> ustawZrobione(int projektId, int id, {required bool zrobione});
 
+  /// Zmienia tytuł albo termin. Rzuca [NiepoprawneDane], gdy tytuł jest
+  /// pusty albo za długi.
+  Future<void> zmien(int projektId, int id, TaskPatch zmiana);
+
   Future<void> usun(int projektId, int id);
 
   /// Wysyła kolejkę zmian i pobiera zmiany innych. Rzuca, gdy serwer
 …
   /// Wprowadza do kopii zmianę z kanału na żywo. false: kopia nie jest
   /// [aktualna], więc zamiast tego trzeba ją zsynchronizować.
   Future<bool> zastosuj(int projektId, TaskChanged zmiana);
+
+  /// Ile zmian we wszystkich kopiach użytkownika czeka na wysłanie.
+  Future<int> oczekujaceRazem();
+
+  /// Usuwa wszystkie kopie użytkownika, także niewysłane zmiany.
+  Future<void> usunKopie();
 }
 
 /// Dane odrzucone przez walidację. [pola] to nazwy pól z błędami,
 …
   @override
   String toString() => 'NiepoprawneDane: $pola';
 }
+
+/// Serwer nie pozwolił zabrać projektowi ostatniego właściciela (409).
+class OstatniWlasciciel implements Exception {
+  const OstatniWlasciciel();
+}
```

Implementacja edycji w `lib/dane/repozytorium_zadan.dart` (pozostałe zmiany tego pliku omawia sekcja 6):

```dart nocheck
  @override
  Future<void> zmien(int projektId, int id, TaskPatch zmiana) async {
    // Te same reguły co przy dodawaniu: kolejka offline przyjmuje tylko
    // zmiany, które serwer przyjmie (moduł 2.5, ćwiczenie 3).
    final bledy = validateTaskPatch(zmiana);
    if (bledy.isNotEmpty) {
      throw NiepoprawneDane({for (final blad in bledy) blad.field});
    }
    await _zmien(projektId, (kopia) {
      if (kopia.tasks.containsKey(id)) kopia.update(id, zmiana);
    });
  }
```

Notifier zadań dostaje `zmien`, a obok niego powstaje provider jednego zadania:

```diff
     _wyslij();
   }
 
+  /// Nowy tytuł albo termin. Walidację robi repozytorium.
+  Future<void> zmien(Task zadanie, TaskPatch zmiana) async {
+    await _repozytorium.zmien(projektId, zadanie.id, zmiana);
+    _wyslij();
+  }
+
   Future<void> usun(Task zadanie) async {
     await _repozytorium.usun(projektId, zadanie.id);
     _wyslij();
 …
     );
   }
 }
+
+/// Jedno zadanie z kopii projektu: dane, gdy kopia jest wczytana (null,
+/// gdy zadania w niej nie ma), albo stan ładowania lub błędu kopii.
+@riverpod
+AsyncValue<Task?> zadanie(Ref ref, int projektId, int id) => ref
+    .watch(zadaniaProjektuProvider(projektId))
+    .whenData((kopia) => kopia.zadania.where((z) => z.id == id).firstOrNull);
 
 /// Synchronizacja kopii projektu z serwerem: przy otwarciu ekranu, po
 /// każdej zmianie i na żądanie. Stan to wynik ostatniej próby.
```

Panel szczegółów, funkcja kalendarza i dialog tytułu są w jednym pliku. `SzczegolyZadania` obserwuje tylko `zadanieProvider`, więc przebudowuje się po każdej zmianie kopii: lokalnej, z synchronizacji i z kanału na żywo. Akcje idą przez `zapisz` z modułu 2.4, więc nieoczekiwany wyjątek kończy się komunikatem w SnackBarze. Wzorzec `AsyncValue(:final value, hasValue: true) when value != null` zamiast `AsyncValue(:final value?)` wymusza reguła `async_value_nullable_pattern` z `riverpod_lint` (moduł 2.3), bo `value` jest typu `Task?`.

<details><summary>Pełny plik: <code>lib/ui/zadania/szczegoly_zadania.dart</code> (195 linii)</summary>

```dart
// plik: lib/ui/zadania/szczegoly_zadania.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../domena/repozytoria.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import 'zadania_projektu.dart';

/// Szczegóły jednego zadania z kopii projektu: obok listy na szerokim
/// oknie, zamiast niej na wąskim. Edycja tylko z prawem edycji.
class SzczegolyZadania extends ConsumerWidget {
  const SzczegolyZadania({
    super.key,
    required this.projektId,
    required this.zadanieId,
    required this.mozeEdytowac,
  });

  final int projektId;
  final int zadanieId;
  final bool mozeEdytowac;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return switch (ref.watch(zadanieProvider(projektId, zadanieId))) {
      AsyncValue(:final value, hasValue: true) when value != null => _szczegoly(
        context,
        ref,
        value,
      ),
      // Kopia wczytana, a zadania w niej nie ma: usunięte albo zły adres.
      AsyncValue(hasValue: true) => Center(
        child: Text(context.l10n.szczegolyBrakZadania),
      ),
      AsyncError(:final error) => Center(
        child: Text(opisBledu(context, error)),
      ),
      _ => const Center(child: CircularProgressIndicator()),
    };
  }

  Widget _szczegoly(BuildContext context, WidgetRef ref, Task zadanie) {
    final motyw = Theme.of(context);
    final l10n = context.l10n;
    ZadaniaProjektu notifier() =>
        ref.read(zadaniaProjektuProvider(projektId).notifier);
    void zmien(TaskPatch zmiana) =>
        zapisz(context, () => notifier().zmien(zadanie, zmiana));
    final termin = zadanie.due;
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        ListTile(
          title: Text(zadanie.title, style: motyw.textTheme.headlineSmall),
          trailing: mozeEdytowac
              ? IconButton(
                  tooltip: l10n.szczegolyZmienTytul,
                  icon: const Icon(Icons.edit_outlined),
                  onPressed: () => showDialog<void>(
                    context: context,
                    builder: (_) => DialogTytulu(
                      tytul: zadanie.title,
                      zapisz: (tytul) =>
                          notifier().zmien(zadanie, TaskPatch(title: tytul)),
                    ),
                  ),
                )
              : null,
        ),
        CheckboxListTile(
          controlAffinity: ListTileControlAffinity.leading,
          title: Text(l10n.szczegolyZrobione),
          value: zadanie.done,
          onChanged: mozeEdytowac
              ? (_) => zapisz(context, () => notifier().przelacz(zadanie))
              : null,
        ),
        ListTile(
          leading: const Icon(Icons.event_outlined),
          // Termin to dzień, zapisany jako północ UTC: formatujemy go
          // bez toLocal(), inaczej na zachód od Greenwich wyszedłby
          // dzień wcześniejszy.
          title: Text(
            termin == null
                ? l10n.szczegolyBezTerminu
                : l10n.szczegolyTermin(termin),
          ),
          trailing: mozeEdytowac
              ? Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    IconButton(
                      tooltip: l10n.szczegolyUstawTermin,
                      icon: const Icon(Icons.edit_calendar_outlined),
                      onPressed: () async {
                        final dzien = await wybierzTermin(context, termin);
                        if (dzien == null || !context.mounted) return;
                        zmien(TaskPatch(due: (value: dzien)));
                      },
                    ),
                    if (termin != null)
                      IconButton(
                        tooltip: l10n.szczegolyUsunTermin,
                        icon: const Icon(Icons.event_busy_outlined),
                        onPressed: () =>
                            zmien(const TaskPatch(due: (value: null))),
                      ),
                  ],
                )
              : null,
        ),
        ListTile(
          leading: const Icon(Icons.history),
          title: Text(l10n.szczegolyZmieniono(zadanie.updatedAt.toLocal())),
        ),
      ],
    );
  }
}

/// Kalendarz w języku aplikacji (bierze go z Localizations, jak
/// wszystko w material_ui). Wynik: wybrany dzień jako północ UTC.
Future<DateTime?> wybierzTermin(BuildContext context, DateTime? termin) async {
  final teraz = DateTime.now();
  final dzien = await showDatePicker(
    context: context,
    initialDate: termin == null
        ? teraz
        : DateTime(termin.year, termin.month, termin.day),
    firstDate: DateTime(2000),
    lastDate: DateTime(teraz.year + 10),
  );
  return dzien == null
      ? null
      : DateTime.utc(dzien.year, dzien.month, dzien.day);
}

/// Nowy tytuł zadania. Zamyka się dopiero po udanym zapisie; tytuł
/// odrzucony przez walidację zostaje w polu z komunikatem pod nim.
class DialogTytulu extends StatefulWidget {
  const DialogTytulu({super.key, required this.tytul, required this.zapisz});

  final String tytul;
  final Future<void> Function(String tytul) zapisz;

  @override
  State<DialogTytulu> createState() => _DialogTytuluState();
}

class _DialogTytuluState extends State<DialogTytulu> {
  late final _kontroler = TextEditingController(text: widget.tytul);
  var _odrzucony = false;

  @override
  void dispose() {
    _kontroler.dispose();
    super.dispose();
  }

  Future<void> _zapisz() async {
    try {
      await widget.zapisz(_kontroler.text.trim());
      if (mounted) Navigator.of(context).pop();
    } on NiepoprawneDane {
      if (mounted) setState(() => _odrzucony = true);
    }
  }

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    return AlertDialog(
      title: Text(l10n.szczegolyZmienTytul),
      content: TextField(
        controller: _kontroler,
        autofocus: true,
        decoration: InputDecoration(
          labelText: l10n.szczegolyTytul,
          errorText: _odrzucony
              ? l10n.zadaniaTytulNiepoprawny(maxTaskTitleLength)
              : null,
        ),
        onSubmitted: (_) => _zapisz(),
      ),
      actions: [
        TextButton(
          onPressed: () => Navigator.of(context).pop(),
          child: Text(l10n.anuluj),
        ),
        FilledButton(onPressed: _zapisz, child: Text(l10n.zapisz)),
      ],
    );
  }
}
```

</details>

**Testy.** `test/widgety/szczegoly_test.dart` sprawdza panel w izolacji (moduł 3.2): `zadaniaProjektuProvider.overrideWithBuild` daje kopię z zadaniem o terminie `DateTime.utc(2026, 12, 21)`, a test w dwóch językach oczekuje „Termin: poniedziałek, 21 grudnia 2026” i „Due: Monday, December 21, 2026”. Drugi test woła `DialogTytulu` z funkcją zapisu, która rzuca `NiepoprawneDane` dla pustego tytułu. Konflikt sprawdza `test/dane/projekt_koncowy_test.dart` na atrapie serwera. Atrapa dostała `zmienZadanie(id, tytul: …)` (cudza zmiana) i obsługę `due` w `PATCH`:

```dart nocheck
    test('409: ktoś zmienił tytuł w tym czasie, zostaje twój', () async {
      final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
      final kontener = await kontenerAli(serwer);
      final repozytorium = kontener.read(repozytoriumZadanProvider);
      await repozytorium.synchronizuj(1);
      serwer.bezSieci = true;
      await repozytorium.zmien(1, 1, const TaskPatch(title: 'Mleko 2%'));
      serwer
        ..bezSieci = false
        ..zmienZadanie(1, tytul: 'Mleko bez laktozy'); // Olek

      final wynik = await repozytorium.synchronizuj(1);

      expect(serwer.zapytania.where((z) => z == 'PATCH /api/tasks/1'), [
        'PATCH /api/tasks/1', // 409: wersja 1, a na serwerze już 2
        'PATCH /api/tasks/1', // ponowienie z wersją 2
      ]);
      expect(wynik.konflikty.single, contains('title'));
      expect(serwer.zadania[1]!.title, 'Mleko 2%');
    });
```

Test całej aplikacji w `test/ui/projekt_koncowy_test.dart` zmienia tytuł przez dialog i ustawia termin w kalendarzu (szuka nagłówka „Wybierz datę”, wybiera dzień 21 i „OK”), a potem sprawdza, że oba dotarły na atrapę serwera: termin jako `DateTime.utc(rok, miesiąc, 21)`.

</details>

## 4. Członkowie projektu

### Specyfikacja

- Na pasku ekranu zadań jest przycisk „Członkowie”. Prowadzi pod adres `/projekty/<id>/czlonkowie`, ze strzałką powrotu do zadań.
- Ekran pokazuje listę członków z rolami. Twój wiersz ma dopisek „(ty)”.
- Tylko właściciel widzi formularz: adres e-mail, wybór roli (tylko odczyt, edytor, właściciel) i „Dodaj”. Ten sam formularz zmienia rolę kogoś, kto już jest w projekcie. Właściciel widzi też przycisk „Usuń z projektu” przy każdym wierszu oprócz własnego.
- Adres bez konta: komunikat pod polem e-mail. Próba odebrania projektowi ostatniego właściciela: komunikat „Projekt musi mieć co najmniej jednego właściciela”.
- Członkowie nie mają kopii offline: lista przychodzi z serwera, a zmienić ją można tylko z połączeniem.
- Test: przeglądający nie ma formularza ani przycisków usuwania; właściciel dodaje i usuwa członka, a oba błędy serwera kończą się właściwym komunikatem.

### Wskazówki

**API już jest.** `TaskboardApi` z pakietu wspólnego ma `listMembers`, `setMember` (dodanie albo zmiana roli) i `removeMember`. Serwer z tutorialu backendu wpuszcza do listy każdego członka projektu (rola co najmniej `viewer`), a do zmian tylko właściciela. Dwa błędy mają znaczenie dla użytkownika: `422` z błędem pola `email` („nie ma konta z tym adresem”) i `409`, gdy zmiana zostawiłaby projekt bez właściciela (`LastOwner` w `project_routes.dart` serwera).

**Wyjątki domeny.** Ekran nie powinien znać kodów HTTP. Tak jak repozytorium zadań zamienia `422` na `NiepoprawneDane` (moduł 2.4), repozytorium projektów zamienia odpowiedzi tych dwóch zapytań na `NiepoprawneDane({'email'})` i nowy wyjątek `OstatniWlasciciel`. Formularz pokazuje pierwszy przy polu, a `opisBledu` dostaje gałąź dla drugiego, więc trafia on do SnackBara przez zwykłe `pokazBlad` i `zapisz`.

**Stan ekranu.** Lista członków to `AsyncNotifier` z rodziny po `projektId`, z metodami `ustaw` i `usun` (moduł 1.3, tu z generatora). Po udanej zmianie notifier wywołuje `ref.invalidateSelf()` i czeka na `future`. Getter `future` najpierw wykonuje zaległe przeliczenie (`element.flush()` w `riverpod/lib/src/core/modifiers/future.dart`), więc `await future` czeka na nową listę z serwera, a nie oddaje od razu starej. Riverpod 3 zostawia w stanie ładowania poprzednią wartość, więc ekran pokazuje starą listę z paskiem postępu, a nie pusty ekran.

**Uprawnienia w interfejsie.** Rolę zalogowanego w projekcie zna `projektProvider(id)` z listy projektów (moduł 2.3). Twój adres daje `sesjaProvider`. Ukrywanie przycisków to wygoda, a nie zabezpieczenie: serwer i tak odrzuci zmianę od kogoś, kto nie jest właścicielem (`403`).

**Trasa.** Ekran członków to trasa podrzędna `czlonkowie` pod `/projekty/:id(\d+)`. Jak każda trasa podrzędna w `go_router` buduje stos: pod spodem leży ekran zadań, a `AppBar` sam dodaje strzałkę powrotu.

<details><summary>Rozwiązanie referencyjne: członkowie projektu</summary>

Repozytorium projektów tłumaczy odpowiedzi serwera na wyjątki domeny:

```dart
// plik: lib/dane/repozytoria_api.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../domena/repozytoria.dart';
import 'api.dart';

part 'repozytoria_api.g.dart';

/// Projekty i ich członkowie przez REST.
class RepozytoriumProjektowApi implements RepozytoriumProjektow {
  RepozytoriumProjektowApi(this._api);

  final TaskboardApi _api;

  @override
  Future<List<Project>> pobierzProjekty() => _api.listProjects();

  @override
  Future<List<Member>> pobierzCzlonkow(int projektId) =>
      _api.listMembers(projektId);

  @override
  Future<void> ustawCzlonka(int projektId, String email, ProjectRole rola) =>
      _bledyDomeny(
        () =>
            _api.setMember(projektId, MemberRequest(email: email, role: rola)),
      );

  @override
  Future<void> usunCzlonka(int projektId, int uzytkownikId) =>
      _bledyDomeny(() => _api.removeMember(projektId, uzytkownikId));

  /// Odpowiedzi, które ekran członków pokazuje po swojemu, jako wyjątki
  /// domeny: 422 przy polu formularza, 409 jako osobny komunikat.
  Future<void> _bledyDomeny(Future<Object?> Function() zapytanie) async {
    try {
      await zapytanie();
    } on ApiException catch (blad) {
      throw switch (blad.status) {
        422 => NiepoprawneDane({for (final e in blad.problem.errors) e.field}),
        409 => const OstatniWlasciciel(),
        _ => blad,
      };
    }
  }
}

@Riverpod(keepAlive: true)
RepozytoriumProjektow repozytoriumProjektow(Ref ref) =>
    RepozytoriumProjektowApi(ref.watch(apiProvider));
```

Notifier listy członków:

```dart
// plik: lib/ui/czlonkowie/czlonkowie.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/repozytoria_api.dart';
import '../../domena/model.dart';
import '../../domena/repozytoria.dart';

part 'czlonkowie.g.dart';

/// Członkowie projektu prosto z serwera: bez kopii offline, bo zmieniać
/// ich może tylko właściciel, i to tylko z połączeniem.
@riverpod
class Czlonkowie extends _$Czlonkowie {
  @override
  Future<List<Member>> build(int projektId) =>
      ref.watch(repozytoriumProjektowProvider).pobierzCzlonkow(projektId);

  RepozytoriumProjektow get _repozytorium =>
      ref.read(repozytoriumProjektowProvider);

  /// Dodaje członka albo zmienia rolę istniejącego. Błąd idzie do
  /// wywołującego (formularz), lista zostaje bez zmian.
  Future<void> ustaw(String email, ProjectRole rola) async {
    await _repozytorium.ustawCzlonka(projektId, email, rola);
    await _odswiez();
  }

  Future<void> usun(Member czlonek) async {
    await _repozytorium.usunCzlonka(projektId, czlonek.userId);
    await _odswiez();
  }

  /// Lista od nowa z serwera; do jej nadejścia widać poprzednią.
  Future<void> _odswiez() async {
    if (!ref.mounted) return;
    ref.invalidateSelf();
    await future;
  }
}
```

`OstatniWlasciciel` w opisie błędów:

```diff
 /// (`detail`) jest po polsku i dla programisty: trafia tylko do logu.
 String opisBledu(BuildContext context, Object blad) => switch (blad) {
   NiepoprawneDane() => context.l10n.bladNiepoprawneDane,
+  OstatniWlasciciel() => context.l10n.czlonkowieOstatniWlasciciel,
   ApiException(upgradeRequired: true) => context.l10n.bladZaStaraWersja,
   ApiException(status: 401) => context.l10n.bladSesjaWygasla,
   ApiException(status: 403) => context.l10n.bladBrakUprawnien,
```

Ekran: lista z rolami i formularz właściciela. `FormularzCzlonka` ma tę samą budowę co `PoleNowegoZadania` z modułu 2.4: flaga `_trwa` wyłącza przycisk na czas zapisu, a `NiepoprawneDane` z polem `email` włącza `errorText`. Wybór roli to `SegmentedButton` z modułu 2.7, z podpisami z `projektyRola`.

<details><summary>Pełny plik: <code>lib/ui/czlonkowie/ekran_czlonkow.dart</code> (187 linii)</summary>

```dart
// plik: lib/ui/czlonkowie/ekran_czlonkow.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../domena/repozytoria.dart';
import '../../sesja/sesja.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import '../projekty/projekty.dart';
import 'czlonkowie.dart';

/// Członkowie projektu. Zmieniać ich może tylko właściciel; pozostali
/// widzą samą listę.
class EkranCzlonkow extends ConsumerWidget {
  const EkranCzlonkow({super.key, required this.projektId});

  final int projektId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final czlonkowie = ref.watch(czlonkowieProvider(projektId));
    final wlasciciel =
        ref.watch(projektProvider(projektId)).value?.role == ProjectRole.owner;
    final ja = switch (ref.watch(sesjaProvider).value) {
      Zalogowany(:final email) => email,
      _ => null,
    };
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.czlonkowieTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: Column(
            children: [
              if (wlasciciel)
                Padding(
                  padding: const EdgeInsets.all(16),
                  child: FormularzCzlonka(projektId: projektId),
                ),
              if (czlonkowie.isLoading && czlonkowie.hasValue)
                const LinearProgressIndicator(),
              Expanded(
                child: switch (czlonkowie) {
                  AsyncValue(:final value?) => ListView(
                    children: [
                      for (final czlonek in value)
                        ListTile(
                          key: ValueKey(czlonek.userId),
                          leading: const Icon(Icons.person_outline),
                          title: Text(
                            czlonek.email == ja
                                ? context.l10n.czlonkowieTy(czlonek.email)
                                : czlonek.email,
                          ),
                          subtitle: Text(
                            context.l10n.projektyRola(czlonek.role.name),
                          ),
                          // Siebie właściciel nie usuwa: zostałby bez
                          // dostępu do projektu, którym zarządza.
                          trailing: wlasciciel && czlonek.email != ja
                              ? IconButton(
                                  tooltip: context.l10n.czlonkowieUsun,
                                  icon: const Icon(
                                    Icons.person_remove_outlined,
                                  ),
                                  onPressed: () => zapisz(
                                    context,
                                    () => ref
                                        .read(
                                          czlonkowieProvider(projektId)
                                              .notifier,
                                        )
                                        .usun(czlonek),
                                  ),
                                )
                              : null,
                        ),
                    ],
                  ),
                  AsyncError(:final error, isLoading: false) => WidokBledu(
                    tytul: context.l10n.czlonkowieBlad,
                    blad: error,
                    onPonow: () =>
                        ref.invalidate(czlonkowieProvider(projektId)),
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

/// Adres i rola nowego członka. Ten sam formularz zmienia rolę kogoś,
/// kto już jest w projekcie: serwer traktuje to jak ponowne dodanie.
class FormularzCzlonka extends ConsumerStatefulWidget {
  const FormularzCzlonka({super.key, required this.projektId});

  final int projektId;

  @override
  ConsumerState<FormularzCzlonka> createState() => _FormularzCzlonkaState();
}

class _FormularzCzlonkaState extends ConsumerState<FormularzCzlonka> {
  final _email = TextEditingController();
  var _rola = ProjectRole.editor;
  var _trwa = false;
  var _emailOdrzucony = false;

  @override
  void dispose() {
    _email.dispose();
    super.dispose();
  }

  Future<void> _dodaj() async {
    final email = _email.text.trim();
    if (email.isEmpty || _trwa) return;
    setState(() => _trwa = true);
    try {
      await ref
          .read(czlonkowieProvider(widget.projektId).notifier)
          .ustaw(email, _rola);
      if (mounted) _email.clear();
    } on NiepoprawneDane catch (blad) {
      if (mounted && blad.pola.contains('email')) {
        setState(() => _emailOdrzucony = true);
      }
    } on Exception catch (blad) {
      if (mounted) pokazBlad(context, blad);
    } finally {
      if (mounted) setState(() => _trwa = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        TextField(
          controller: _email,
          keyboardType: TextInputType.emailAddress,
          decoration: InputDecoration(
            labelText: context.l10n.czlonkowieEmail,
            errorText: _emailOdrzucony
                ? context.l10n.czlonkowieBrakKonta
                : null,
          ),
          onChanged: (_) {
            if (_emailOdrzucony) setState(() => _emailOdrzucony = false);
          },
          onSubmitted: (_) => _dodaj(),
        ),
        const SizedBox(height: 12),
        Row(
          children: [
            Expanded(
              child: SegmentedButton<ProjectRole>(
                segments: [
                  for (final rola in ProjectRole.values)
                    ButtonSegment(
                      value: rola,
                      label: Text(context.l10n.projektyRola(rola.name)),
                    ),
                ],
                selected: {_rola},
                onSelectionChanged: (wybor) =>
                    setState(() => _rola = wybor.single),
              ),
            ),
            const SizedBox(width: 8),
            FilledButton.icon(
              onPressed: _trwa ? null : _dodaj,
              icon: const Icon(Icons.person_add_outlined),
              label: Text(context.l10n.czlonkowieDodaj),
            ),
          ],
        ),
      ],
    );
  }
}
```

</details>

Trasa podrzędna i parametr `?zadanie=` z sekcji 5 w routerze:

```diff
 
 import '../../dane/wersja.dart';
 import '../../sesja/sesja.dart';
+import '../czlonkowie/ekran_czlonkow.dart';
 import '../logowanie/ekran_logowania.dart';
 import '../projekty/ekran_projektow.dart';
 import '../serwer/ekran_serwera.dart';
 …
         routes: [
           GoRoute(
             path: r':id(\d+)',
-            builder: (_, state) =>
-                EkranZadan(projektId: int.parse(state.pathParameters['id']!)),
+            // Otwarte zadanie w parametrze zapytania: ta sama trasa, więc
+            // ta sama strona. Zmiana zadania tylko ją przebudowuje.
+            builder: (_, state) => EkranZadan(
+              projektId: int.parse(state.pathParameters['id']!),
+              zadanieId: int.tryParse(
+                state.uri.queryParameters['zadanie'] ?? '',
+              ),
+            ),
+            routes: [
+              GoRoute(
+                path: 'czlonkowie',
+                builder: (_, state) => EkranCzlonkow(
+                  projektId: int.parse(state.pathParameters['id']!),
+                ),
+              ),
+            ],
           ),
         ],
       ),
```

Przycisk „Członkowie” na pasku ekranu zadań jest częścią diffu `ekran_zadan.dart` w sekcji 5.

**Testy.** Atrapa serwera obsługuje członków projektu 1 jak prawdziwy serwer: nieznany adres to `422` z polem `email`, odebranie ostatniego właściciela to `409`. `RepozytoriumProjektowTestowe` z `test/atrapy.dart` musiało dostać nowe metody, bo implementuje interfejs. Test właściciela w `test/ui/projekt_koncowy_test.dart` startuje pod adresem `/projekty/1/czlonkowie` (moduł 3.2) i przechodzi przez oba błędy:

```dart nocheck
    // Ala odbiera sobie rolę właściciela: serwer odpowiada 409.
    await tester.enterText(find.byType(TextField), 'ala@example.com');
    await tester.tap(find.text('edytor'));
    await tester.tap(find.text('Dodaj'));
    await tester.pumpAndSettle();
    expect(
      find.text('Projekt musi mieć co najmniej jednego właściciela'),
      findsOneWidget,
    );
```

</details>

Ekran członków właściciela projektu Dom, z prawdziwym serwerem:

![Ekran Członkowie: pole „E-mail członka”, przełącznik ról „tylko odczyt / edytor / właściciel” z zaznaczonym edytorem, przycisk Dodaj; poniżej ala@example.com (ty) jako właściciel bez przycisku usuwania i olek@example.com z rolą tylko odczyt i przyciskiem usuwania](img/m4_1_czlonkowie.png)

## 5. Układ responsywny: lista obok szczegółów

### Specyfikacja

- W szerokim oknie (co najmniej 840 px, klasa „szeroka” z tutorialu podstaw) lista zadań ma stałą szerokość po lewej, a panel szczegółów zajmuje resztę. Bez otwartego zadania panel mówi „Wybierz zadanie z listy”. Otwarte zadanie jest wyróżnione na liście.
- W węższym oknie otwarte zadanie zastępuje listę, a strzałka na pasku wraca do listy (zamiast do projektów).
- Otwarte zadanie wynika z adresu: `/projekty/1?zadanie=7`. Zmiana szerokości okna nie zamyka zadania i nie zmienia adresu.
- Test: 1280 px — po kliknięciu „Szczegóły” lista nadal jest widoczna, a adres ma `?zadanie=`; 500 px — pod adresem z zadaniem listy nie ma, a strzałka prowadzi do `/projekty/1`.

### Wskazówki

**Klasy szerokości.** Funkcję `klasaSzerokosci` znasz z [modułu 2.3 tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/03-responsywnosc.md). Tutaj dostaje własny plik w `lib/wspolne/`, bez `nazwaKlasy`, za to z pomocniczym `klasaOkna(context)`. O szkielecie ekranu decyduje okno, więc pytamy `MediaQuery`, nie `LayoutBuilder`.

**Adres, nie stan widgetu.** Jak w [projekcie z tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/07-projekt/01-przegladarka-notatek.md): o układzie decyduje szerokość, a o otwartym zadaniu adres. Dzięki temu po zwężeniu okna zadanie zostaje otwarte, a adres z zadaniem działa po odświeżeniu strony i w teście startującym pod adresem.

**Parametr zapytania zamiast trasy podrzędnej.** Trasa podrzędna `zadania/:zid` zbudowałaby stos dwóch stron: ekran listy pod spodem i nad nim drugi ekran zadań, tym razem z panelem. Na szerokim oknie pierwsze kliknięcie animowałoby przejście do strony, która wygląda prawie tak samo. Parametr `?zadanie=` zostawia jedną trasę `/projekty/:id(\d+)`. `go_router` nadaje stronie klucz ze wzorca dopasowanej trasy (`pageKey: ValueKey<String>(newMatchedPath)` w `go_router/lib/src/match.dart`), a parametry zapytania nie są jego częścią. Zmiana zadania tylko przebudowuje tę samą stronę, bez animacji.

**Strzałka powrotu.** Ekran zadań jest trasą podrzędną `/projekty`, więc `AppBar` sam pokazuje strzałkę do projektów. Na wąskim oknie z otwartym zadaniem `leading: BackButton(onPressed: …)` zmienia jej cel na `context.go('/projekty/<id>')`. Podpowiedź przycisku pochodzi z `MaterialLocalizations`, więc nie trzeba jej dopisywać do ARB.

**Przycisk zamiast kliknięcia w wiersz.** Kliknięcie w tytuł wiersza przełącza „zrobione” od modułu 2.2 i na tym opiera się kilka testów. Szczegóły otwiera więc osobny przycisk ze strzałką obok kosza. `CheckboxListTile` ma jedno miejsce na dodatkowy widget (`secondary`), stąd `Row` z `mainAxisSize: MainAxisSize.min`. Wyróżnienie otwartego wiersza daje `selected: true` z `selectedTileColor` z motywu.

<details><summary>Rozwiązanie referencyjne: układ responsywny</summary>

Klasy szerokości:

```dart
// plik: lib/wspolne/klasa_szerokosci.dart
import 'package:flutter/widgets.dart';

/// Klasy szerokości okna z Material 3 (tutorial podstaw, moduł 2.3).
enum KlasaSzerokosci { waska, srednia, szeroka }

/// Granice: poniżej 600 px wąska, poniżej 840 px średnia, dalej szeroka.
KlasaSzerokosci klasaSzerokosci(double szerokosc) => switch (szerokosc) {
  < 600 => KlasaSzerokosci.waska,
  < 840 => KlasaSzerokosci.srednia,
  _ => KlasaSzerokosci.szeroka,
};

/// Klasa okna, w którym stoi [context].
KlasaSzerokosci klasaOkna(BuildContext context) =>
    klasaSzerokosci(MediaQuery.sizeOf(context).width);
```

Ekran zadań. Kolumna z polem nowego zadania, paskiem synchronizacji i listą powstaje raz jako `lista`, a `switch` na rekordzie `(szeroki, zadanieId)` wybiera jeden z trzech układów (ten sam wzorzec co skrzynka w module 2.3 tutorialu podstaw):

```diff
 
 import '../../domena/model.dart';
 import '../../domena/repozytoria.dart';
+import '../../wspolne/klasa_szerokosci.dart';
 import '../../wspolne/rama.dart';
 import '../komunikaty.dart';
 import '../projekty/projekty.dart';
 import 'kanal_projektu.dart';
+import 'szczegoly_zadania.dart';
 import 'zadania_projektu.dart';
 
 class EkranZadan extends ConsumerWidget {
-  const EkranZadan({super.key, required this.projektId});
-
-  final int projektId;
+  const EkranZadan({super.key, required this.projektId, this.zadanieId});
+
+  final int projektId;
+
+  /// Otwarte zadanie z adresu (`?zadanie=7`); null: żadne.
+  final int? zadanieId;
 
   @override
   Widget build(BuildContext context, WidgetRef ref) {
 …
     return switch (ref.watch(projektProvider(projektId))) {
       AsyncValue(:final value, hasValue: true) when value != null => WidokZadan(
         projekt: value,
+        zadanieId: zadanieId,
       ),
       AsyncValue(hasValue: true) => Scaffold(
         appBar: AppBar(),
 …
   }
 }
 
-/// Zadania projektu, gdy projekt jest już znany.
+/// Zadania projektu, gdy projekt jest już znany. Na szerokim oknie lista
+/// i szczegóły stoją obok siebie, na węższym otwarte zadanie zastępuje
+/// listę. O układzie decyduje szerokość, o otwartym zadaniu adres.
 class WidokZadan extends ConsumerWidget {
-  const WidokZadan({super.key, required this.projekt});
+  const WidokZadan({super.key, required this.projekt, this.zadanieId});
 
   final Project projekt;
+  final int? zadanieId;
 
   @override
   Widget build(BuildContext context, WidgetRef ref) {
 …
       }
     });
     final mozeEdytowac = projekt.role.includes(ProjectRole.editor);
+    final szeroki = klasaOkna(context) == KlasaSzerokosci.szeroka;
+    final lista = Column(
+      children: [
+        if (mozeEdytowac)
+          Padding(
+            padding: const EdgeInsets.all(16),
+            child: PoleNowegoZadania(projektId: projekt.id),
+          ),
+        PasekSynchronizacji(projektId: projekt.id),
+        Expanded(
+          child: switch ((zadania, stanSynchronizacji)) {
+            // Kopia z serwera albo choć zadania dodane bez sieci.
+            (AsyncValue(:final value?), _)
+                when value.pobrana || value.zadania.isNotEmpty =>
+              ListaZadan(
+                projektId: projekt.id,
+                kopia: value,
+                mozeEdytowac: mozeEdytowac,
+                wybraneId: zadanieId,
+              ),
+            // Pustej kopii nie pobrano, bo synchronizacja się nie udała.
+            (_, AsyncError(:final error, isLoading: false)) => WidokBledu(
+              tytul: context.l10n.zadaniaBlad,
+              blad: error,
+              onPonow: () => ref.read(synchronizacja.notifier).synchronizuj(),
+            ),
+            _ => const Center(child: CircularProgressIndicator()),
+          },
+        ),
+      ],
+    );
+    Widget szczegoly(int id) => SzczegolyZadania(
+      projektId: projekt.id,
+      zadanieId: id,
+      mozeEdytowac: mozeEdytowac,
+    );
     return Scaffold(
       appBar: AppBar(
+        // Wąskie okno z otwartym zadaniem: strzałka wraca do listy. Bez niej
+        // AppBar sam pokazałby powrót do projektów.
+        leading: !szeroki && zadanieId != null
+            ? BackButton(onPressed: () => context.go('/projekty/${projekt.id}'))
+            : null,
         title: Text(projekt.name),
         actions: [
           IkonaKanalu(projektId: projekt.id),
 …
             onPressed: () => ref.read(synchronizacja.notifier).synchronizuj(),
           ),
           IconButton(
+            tooltip: context.l10n.czlonkowieTytul,
+            icon: const Icon(Icons.group_outlined),
+            onPressed: () => context.go('/projekty/${projekt.id}/czlonkowie'),
+          ),
+          IconButton(
             tooltip: context.l10n.ustawieniaTytul,
             icon: const Icon(Icons.settings_outlined),
             onPressed: () => context.push('/ustawienia'),
           ),
         ],
       ),
-      body: Center(
-        child: ConstrainedBox(
-          constraints: const BoxConstraints(maxWidth: 600),
-          child: Column(
-            children: [
-              if (mozeEdytowac)
-                Padding(
-                  padding: const EdgeInsets.all(16),
-                  child: PoleNowegoZadania(projektId: projekt.id),
-                ),
-              PasekSynchronizacji(projektId: projekt.id),
-              Expanded(
-                child: switch ((zadania, stanSynchronizacji)) {
-                  // Kopia z serwera albo choć zadania dodane bez sieci.
-                  (AsyncValue(:final value?), _)
-                      when value.pobrana || value.zadania.isNotEmpty =>
-                    ListaZadan(
-                      projektId: projekt.id,
-                      kopia: value,
-                      mozeEdytowac: mozeEdytowac,
-                    ),
-                  // Pustej kopii nie pobrano, bo synchronizacja się nie udała.
-                  (_, AsyncError(:final error, isLoading: false)) => WidokBledu(
-                    tytul: context.l10n.zadaniaBlad,
-                    blad: error,
-                    onPonow: () =>
-                        ref.read(synchronizacja.notifier).synchronizuj(),
-                  ),
-                  _ => const Center(child: CircularProgressIndicator()),
-                },
-              ),
-            ],
-          ),
-        ),
-      ),
+      body: switch ((szeroki, zadanieId)) {
+        (true, _) => Row(
+          children: [
+            SizedBox(width: 420, child: lista),
+            const VerticalDivider(width: 1),
+            Expanded(
+              child: switch (zadanieId) {
+                final id? => szczegoly(id),
+                null => Center(child: Text(context.l10n.szczegolyWybierz)),
+              },
+            ),
+          ],
+        ),
+        (false, final id?) => szczegoly(id),
+        (false, null) => Center(
+          child: ConstrainedBox(
+            constraints: const BoxConstraints(maxWidth: 600),
+            child: lista,
+          ),
+        ),
+      },
     );
   }
 }
 …
     required this.projektId,
     required this.kopia,
     required this.mozeEdytowac,
+    this.wybraneId,
   });
 
   final int projektId;
   final KopiaZadan kopia;
   final bool mozeEdytowac;
+  final int? wybraneId;
 
   @override
   Widget build(BuildContext context) {
 …
             zadanie: zadanie,
             niewyslane: kopia.niewyslane.contains(zadanie.id),
             mozeEdytowac: mozeEdytowac,
+            wybrane: zadanie.id == wybraneId,
           ),
       ],
     );
 …
     required this.zadanie,
     required this.niewyslane,
     required this.mozeEdytowac,
+    this.wybrane = false,
   });
 
   final int projektId;
 …
   /// Zmiana tego zadania czeka na wysłanie.
   final bool niewyslane;
   final bool mozeEdytowac;
+
+  /// Otwarte w szczegółach: wiersz wyróżniony.
+  final bool wybrane;
 
   @override
   Widget build(BuildContext context, WidgetRef ref) {
 …
       value: zadanie.done,
       title: Text(zadanie.title),
       subtitle: niewyslane ? Text(context.l10n.zadaniaNiewyslane) : null,
+      selected: wybrane,
+      selectedTileColor: Theme.of(context).colorScheme.secondaryContainer,
       // Bez prawa edycji: pole wyłączone (null), przycisku usuwania brak.
       onChanged: mozeEdytowac
           ? (_) => zapisz(context, () => notifier().przelacz(zadanie))
           : null,
-      secondary: mozeEdytowac
-          ? IconButton(
+      secondary: Row(
+        mainAxisSize: MainAxisSize.min,
+        children: [
+          if (mozeEdytowac)
+            IconButton(
               tooltip: context.l10n.zadaniaUsun,
               icon: const Icon(Icons.delete_outline),
               onPressed: () => zapisz(context, () => notifier().usun(zadanie)),
-            )
-          : null,
+            ),
+          // Szczegóły także dla przeglądającego: adres zmienia się,
+          // ekran zostaje ten sam.
+          IconButton(
+            tooltip: context.l10n.szczegolyOtworz,
+            icon: const Icon(Icons.chevron_right),
+            onPressed: () =>
+                context.go('/projekty/$projektId?zadanie=${zadanie.id}'),
+          ),
+        ],
+      ),
     );
   }
 }
```

**Testy.** `test/ui/projekt_koncowy_test.dart` ustawia rozmiar okna przez `tester.view.physicalSize` (moduł 6.1 tutorialu podstaw), język i adres startowy przez `platformDispatcher` (moduł 3.2), a stan sprawdza przez kontener testu:

```dart nocheck
  testWidgets('wąsko: zadanie zamiast listy, strzałka wraca do listy', (
    tester,
  ) async {
    przygotujOkno(tester, 500, '/projekty/1?zadanie=1');
    await uruchom(tester);
    expect(find.text('Mleko'), findsOneWidget);
    expect(find.text('Chleb'), findsNothing);

    await tester.tap(find.byType(BackButton));
    await tester.pumpAndSettle();
    expect(adres(), '/projekty/1');
    expect(find.text('Chleb'), findsOneWidget);
    await rozbierz(tester);
  });
```

</details>

Ten sam ekran w oknie 500 px, po angielsku i w ciemnym motywie. Zadanie zastąpiło listę, a strzałka na pasku wraca do niej:

![Wąskie okno 500 px w ciemnym motywie, po angielsku: pasek z tytułem Dom i strzałką powrotu, pod nim szczegóły zadania „Zawieźć auto do przeglądu” z polem Done, terminem „Due: Monday, December 21, 2026” i datą „Last changed on the server: December 14, 2026”](img/m4_1_waski_en_ciemny.png)

Tytuł zadania zostaje po polsku: to dane użytkownika, a tłumaczy się interfejs i format daty, jak w projekcie z tutorialu podstaw.

## 6. Kopie per użytkownik i wylogowanie

### Specyfikacja

- Każdy użytkownik urządzenia ma własną kopię każdego projektu. Synchronizacja Olka nie nadpisuje kopii Ali ani jej niewysłanych zmian (moduł 2.5, ćwiczenie 2).
- Wylogowanie usuwa wszystkie kopie wylogowanego użytkownika: na wspólnym komputerze nie zostają jego zadania. Wygaśnięcie sesji ich nie usuwa: użytkownik zaloguje się ponownie, a kolejka poczeka.
- Jeśli w kopiach czekają niewysłane zmiany, przycisk „Wyloguj” najpierw pyta, ile ich przepadnie. „Anuluj” zostawia użytkownika zalogowanego.
- Baza z modułów 2.5–3.2 przechodzi na nowy schemat bez utraty kopii i kolejek.
- Test: kolejka Ali przeżywa synchronizację Olka; usuwanie kopii dotyczy tylko jednego użytkownika; migracja ze schematu 1 zachowuje dane; wylogowanie z niewysłaną zmianą pyta, a po potwierdzeniu kopia znika.

### Wskazówki

**Klucz główny.** Moduł 2.5 dał tabeli `kopie` kolumnę `uzytkownik`, ale klucz główny `projektId`. Kopia Olka zastępowała więc wiersz Ali. Klucz `{projektId, uzytkownik}` w `kopie` i `{projektId, uzytkownik, id}` w `zadania` (zadania też dostają kolumnę `uzytkownik`) pozwalają kopiom stać obok siebie. Złączenie w `_kopia` łączy zadania z kopią po obu kolumnach, a `zapisz` usuwa i wstawia tylko zadania swojego użytkownika.

> **Pułapka:** po zmianie klucza `build_runner` generuje inne `KopieCompanion.insert`, a analizator zgłasza w `zapisz`: `The argument type 'Value<int>' can't be assigned to the parameter type 'int'.` Pojedyncza kolumna `INTEGER` jako klucz główny jest w SQLite aliasem `rowid`, więc `drift` traktował `projektId` jak kolumnę, którą baza może wypełnić sama, i przyjmował ją jako `Value`. W kluczu złożonym to zwykła wymagana kolumna: `projektId: kopia.projectId`.

**Migracja.** Baza czytelnika istnieje już na dysku (macOS, Linux) albo w magazynie przeglądarki, w schemacie 1. Sama zmiana klas tabel jej nie zmieni: `drift` porównuje `schemaVersion` z numerem zapisanym w pliku (`PRAGMA user_version`) i woła `onUpgrade` z `MigrationStrategy`. SQLite nie zmienia klucza głównego istniejącej tabeli, więc `Migrator.alterTable` przebudowuje ją według procedury zalecanej przez SQLite: nowa tabela, skopiowanie wierszy, zamiana nazw. Nowej kolumnie `zadania.uzytkownik` wartość daje `columnTransformer` z zapytaniem do `kopie`. `coalesce(…, '')` zabezpiecza zadanie bez kopii, bo kolumna jest `NOT NULL`.

**Wylogowanie i cykl zależności.** Najprostsze miejsce na usuwanie kopii to `Sesja.wyloguj()`. Nie da się go jednak tam umieścić: `repozytoriumZadanProvider` obserwuje `sesjaProvider` (właściciel kopii), a Riverpod nie pozwala providerowi czytać providera, który od niego zależy, nawet przez `ref.read` w metodzie.

> **Pułapka:** `ref.read(repozytoriumZadanProvider)` w `Sesja.wyloguj` kompiluje się i przechodzi analizę, ale przy wywołaniu kończy się błędem:
>
> ```
> CircularDependencyError: Circular dependency detected.
> This happens when a provider somehow depends on itself.
>
> The circular dependency chain is as follows:
>   repozytoriumZadanProvider
> ```
>
> Sprawdza to `Ref._debugAssertCanDependOn` w `riverpod/lib/src/core/ref.dart`: przeszukuje providery zależne od bieżącego i rzuca, gdy znajdzie wśród nich czytany. Ten sam błąd dałby `bazaProvider`, gdyby zależał od sesji.

Rozwiązanie składa wylogowanie w funkcji `wyloguj(context, ref)` obok przycisku na ekranie projektów: `WidgetRef` może czytać oba providery. Funkcja **najpierw** bierze repozytorium zalogowanego użytkownika, potem pyta o niewysłane zmiany, wylogowuje i na końcu usuwa kopie przez to samo repozytorium. Po wylogowaniu `repozytoriumZadanProvider` tworzy nowe, puste repozytorium, ale stary obiekt nadal działa. Jego kolejka operacji (`_poKolei` z modułu 2.5) sprawia, że trwająca synchronizacja skończy się przed usunięciem i nie zapisze kopii z powrotem.

<details><summary>Rozwiązanie referencyjne: kopie per użytkownik i wylogowanie</summary>

Schemat, migracja i dwa nowe zapytania w bazie:

```diff
 class Kopie extends Table {
   IntColumn get projektId => integer()();
 
-  /// E-mail właściciela. Inny użytkownik tego urządzenia nie zobaczy
-  /// cudzej kopii ani nie wyśle cudzej kolejki.
+  /// E-mail właściciela. Każdy użytkownik tego urządzenia ma własną
+  /// kopię projektu i własną kolejkę zmian.
   TextColumn get uzytkownik => text()();
 
   /// `lastSeq` z ProjectReplica; null: stanu projektu jeszcze nie pobrano.
 …
   TextColumn get kolejka => text()();
 
   @override
-  Set<Column> get primaryKey => {projektId};
+  Set<Column> get primaryKey => {projektId, uzytkownik};
 }
 
 /// Zadania z kopii. Ujemne id: zadanie jeszcze nie dotarło na serwer.
 @DataClassName('ZapisZadania')
 class Zadania extends Table {
   IntColumn get projektId => integer()();
+  TextColumn get uzytkownik => text()();
   IntColumn get id => integer()();
   TextColumn get tytul => text()();
   BoolColumn get zrobione => boolean()();
 …
   DateTimeColumn get zmienione => dateTime()();
 
   @override
-  Set<Column> get primaryKey => {projektId, id};
+  Set<Column> get primaryKey => {projektId, uzytkownik, id};
 }
 
 /// Lokalna baza aplikacji: kopie projektów do pracy bez sieci.
 …
 class BazaTablicy extends _$BazaTablicy {
   BazaTablicy(super.polaczenie);
 
-  @override
-  int get schemaVersion => 1;
+  /// 2: kopie osobno dla każdego użytkownika (moduł 4.1).
+  @override
+  int get schemaVersion => 2;
+
+  @override
+  MigrationStrategy get migration => MigrationStrategy(
+    onUpgrade: (migrator, od, _) async {
+      if (od < 2) {
+        // Nowy klucz główny wymaga przebudowy tabeli; alterTable kopiuje
+        // wiersze do nowej. Zadanie dostaje właściciela swojej kopii.
+        await migrator.alterTable(
+          TableMigration(
+            zadania,
+            newColumns: [zadania.uzytkownik],
+            columnTransformer: {
+              zadania.uzytkownik: const CustomExpression<String>(
+                "coalesce((SELECT uzytkownik FROM kopie "
+                "WHERE kopie.projekt_id = zadania.projekt_id), '')",
+              ),
+            },
+          ),
+        );
+        await migrator.alterTable(TableMigration(kopie));
+      }
+    },
+  );
 
   /// Kopia z zadaniami w jednym zapytaniu. Złączenie zewnętrzne: kopia
   /// bez zadań to wciąż jeden wiersz.
 …
     String uzytkownik,
   ) =>
       select(kopie).join([
-        leftOuterJoin(zadania, zadania.projektId.equalsExp(kopie.projektId)),
+        leftOuterJoin(
+          zadania,
+          zadania.projektId.equalsExp(kopie.projektId) &
+              zadania.uzytkownik.equalsExp(kopie.uzytkownik),
+        ),
       ])..where(
         kopie.projektId.equals(projektId) & kopie.uzytkownik.equals(uzytkownik),
       );
 …
         final json = kopia.toJson();
         await into(kopie).insertOnConflictUpdate(
           KopieCompanion.insert(
-            projektId: Value(kopia.projectId),
+            projektId: kopia.projectId,
             uzytkownik: uzytkownik,
             ostatniaZmiana: Value(kopia.lastSeq),
             nastepneLokalneId: json['nextLocalId'] as int,
             kolejka: jsonEncode(json['pending']),
           ),
         );
-        await (delete(
-          zadania,
-        )..where((z) => z.projektId.equals(kopia.projectId))).go();
+        await (delete(zadania)..where(
+              (z) =>
+                  z.projektId.equals(kopia.projectId) &
+                  z.uzytkownik.equals(uzytkownik),
+            ))
+            .go();
         await batch(
           (b) => b.insertAll(zadania, [
             for (final z in kopia.tasks.values)
               ZadaniaCompanion.insert(
                 projektId: kopia.projectId,
+                uzytkownik: uzytkownik,
                 id: z.id,
                 tytul: z.title,
                 zrobione: z.done,
 …
           ]),
         );
       });
+
+  /// Kolejki zmian wszystkich kopii użytkownika (JSON, jak w [zapisz]).
+  Future<List<String>> kolejki(String uzytkownik) =>
+      (selectOnly(kopie)
+            ..addColumns([kopie.kolejka])
+            ..where(kopie.uzytkownik.equals(uzytkownik)))
+          .map((wiersz) => wiersz.read(kopie.kolejka)!)
+          .get();
+
+  /// Usuwa wszystkie kopie użytkownika razem z kolejkami zmian.
+  Future<void> usunKopie(String uzytkownik) => transaction(() async {
+    await (delete(zadania)..where((z) => z.uzytkownik.equals(uzytkownik))).go();
+    await (delete(kopie)..where((k) => k.uzytkownik.equals(uzytkownik))).go();
+  });
 
   ProjectReplica _replika(int projektId, List<TypedResult> wiersze) {
     // Brak wiersza: kopii nie ma albo należy do innego użytkownika.
```

Repozytorium liczy zmiany w kolejkach (zapisanych jako JSON, jak w module 2.5) i usuwa kopie w kolejce operacji. Diff zawiera też `zmien` z sekcji 3:

```diff
+import 'dart:convert';
+
 import 'package:flutter_riverpod/flutter_riverpod.dart'
     show ProviderListenableSelect;
 import 'package:riverpod_annotation/riverpod_annotation.dart';
 …
       });
 
   @override
+  Future<void> zmien(int projektId, int id, TaskPatch zmiana) async {
+    // Te same reguły co przy dodawaniu: kolejka offline przyjmuje tylko
+    // zmiany, które serwer przyjmie (moduł 2.5, ćwiczenie 3).
+    final bledy = validateTaskPatch(zmiana);
+    if (bledy.isNotEmpty) {
+      throw NiepoprawneDane({for (final blad in bledy) blad.field});
+    }
+    await _zmien(projektId, (kopia) {
+      if (kopia.tasks.containsKey(id)) kopia.update(id, zmiana);
+    });
+  }
+
+  @override
   Future<void> usun(int projektId, int id) => _zmien(projektId, (kopia) {
     if (kopia.tasks.containsKey(id)) kopia.delete(id);
   });
 …
         return true;
       });
 
+  @override
+  Future<int> oczekujaceRazem() async {
+    final kolejki = await _baza.kolejki(uzytkownik);
+    return kolejki.fold<int>(
+      0,
+      (suma, kolejka) => suma + (jsonDecode(kolejka) as List).length,
+    );
+  }
+
+  @override
+  Future<void> usunKopie() => _poKolei(() => _baza.usunKopie(uzytkownik));
+
   /// Pobrana i bez kolejki. Zmiana z serwera w kopii z kolejką mogłaby
   /// nadpisać zadanie zmienione lokalnie; to rozstrzyga synchronizacja.
   static bool _aktualna(ProjectReplica kopia) =>
```

Wylogowanie z pytaniem na ekranie projektów:

```diff
 import 'package:go_router/go_router.dart';
 import 'package:material_ui/material_ui.dart';
 
+import '../../dane/repozytorium_zadan.dart';
 import '../../sesja/sesja.dart';
 import '../../wspolne/rama.dart';
 import '../komunikaty.dart';
 …
           IconButton(
             tooltip: context.l10n.projektyWyloguj,
             icon: const Icon(Icons.logout),
-            onPressed: () => ref.read(sesjaProvider.notifier).wyloguj(),
+            onPressed: () => wyloguj(context, ref),
           ),
         ],
       ),
 …
     );
   }
 }
+
+/// Wylogowanie usuwa kopie projektów: na urządzeniu nie zostają dane
+/// użytkownika. Jeśli coś w nich czeka na wysłanie, użytkownik najpierw
+/// o tym wie i może zrezygnować.
+Future<void> wyloguj(BuildContext context, WidgetRef ref) async {
+  // Repozytorium tego użytkownika: po wylogowaniu provider da nowe, puste.
+  // To dokończy trwające operacje na kopiach, zanim je usunie.
+  final repozytorium = ref.read(repozytoriumZadanProvider);
+  final oczekujace = await repozytorium.oczekujaceRazem();
+  if (oczekujace > 0) {
+    if (!context.mounted) return;
+    final l10n = context.l10n;
+    final potwierdzone = await showDialog<bool>(
+      context: context,
+      builder: (context) => AlertDialog(
+        title: Text(l10n.projektyWylogowacTytul),
+        content: Text(l10n.projektyWylogowacTresc(oczekujace)),
+        actions: [
+          TextButton(
+            onPressed: () => Navigator.of(context).pop(false),
+            child: Text(l10n.anuluj),
+          ),
+          FilledButton(
+            onPressed: () => Navigator.of(context).pop(true),
+            child: Text(l10n.projektyWyloguj),
+          ),
+        ],
+      ),
+    );
+    if (potwierdzone != true) return;
+  }
+  if (!context.mounted) return;
+  await ref.read(sesjaProvider.notifier).wyloguj();
+  await repozytorium.usunKopie();
+}
```

**Testy.** Testy repozytoriów w `test/dane/projekt_koncowy_test.dart` działają na kontenerze (moduł 3.1). Test migracji buduje bazę w schemacie 1 surowym SQL-em w `setup` bazy w pamięci, ustawia `user_version` i dopiero wtedy otwiera `BazaTablicy`:

```dart nocheck
              ..execute(
                "INSERT INTO kopie VALUES (1, 'ala@example.com', 3, -2, "
                '\'[{"op":"create","localId":-1,'
                '"task":{"title":"Jajka"},"key":"k1"}]\')',
              )
```

Po otwarciu kopia Ali ma `lastSeq` 3, oba zadania i jedno `PendingCreate` w kolejce. Test wylogowania w `test/ui/projekt_koncowy_test.dart` dodaje zadanie bez sieci, sprawdza tekst pytania („1 zmiana nie dotarła na serwer. Po wylogowaniu przepadnie.”), „Anuluj”, a po potwierdzeniu czyta bazę z kontenera testu.

Jeden stary test wymagał zmiany. Test ćwiczenia 1 z modułu 2.2 (`test/ui/cwiczenia_test.dart`) wylogowuje się bez nadpisanej bazy. Teraz wylogowanie czyta repozytorium zadań, a to otwiera prawdziwą bazę na dysku, której w teście nie ma. Dostał `bazaTestowa()` w `overrides`.

</details>

## 7. HTTPS na desktopie

### Specyfikacja

- Serwer działa po HTTPS z lokalnym CA (`tool/start_https.sh` z tutorialu backendu).
- Wersja wydawnicza na macOS łączy się z nim po HTTPS, ufając temu CA, bez zmiany zaufania w systemie. Dowodem są wpisy z jej zapytaniami w logu serwera.
- `local.json` z adresem i CA nie trafia do repozytorium.

### Kroki

Cała mechanika jest już w aplikacji od modułu 2.1: `konfiguracjaProvider` czyta `TASKBOARD_SERVER` i `TASKBOARD_CA`, a `polaczenie_io.dart` dokłada CA do `SecurityContext` klienta HTTP i kanału WebSocket. Dlaczego CA idzie w base64 przez `--dart-define-from-file` i po co uprawnienie `network.client` w obu plikach `.entitlements`, wyjaśnia [moduł 9.2 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/02-aplikacja-flutter.md). Zostaje uruchomienie.

Serwer po HTTPS, w katalogu `packages/taskboard_server`, w osobnym terminalu:

```console
$ bash tool/start_https.sh
```

Przy pierwszym uruchomieniu skrypt tworzy CA i certyfikat serwera w `certs/`. Serwer nasłuchuje na `https://localhost:8443` i przekierowuje z portu 8080, więc serwer do ćwiczeń (`tool/dev.dart`) musi być wtedy wyłączony. Oba serwery domyślnie trzymają dane w `data/` (`DATA_DIR`), więc konta Ali i Olka z modułu 2.2 działają bez zmian.

W `packages/tablica` skopiuj skrypt z aplikacji z modułu 9.2. Ścieżka do `certs/ca.crt` jest względna i z `packages/tablica` wskazuje ten sam plik. Komentarz w nagłówku skryptu zostaje z backendu: ścieżka `taskboard_app` i „moduł 4.1” odnoszą się do tamtego tutorialu (moduł TLS), nie do tego projektu.

```console
$ mkdir -p tool
$ cp ../taskboard_app/tool/local_config.sh tool/
$ bash tool/local_config.sh
Zapisano local.json
```

Dopisz `local.json` do `.gitignore` aplikacji: to konfiguracja twojego komputera, a nie kod.

```diff
+
+# Adres serwera i CA dla --dart-define-from-file (moduł 4.1)
+local.json
```

Wersja wydawnicza z tą konfiguracją i sprawdzenie uprawnienia w podpisanej aplikacji:

```console
$ flutter build macos --release --dart-define-from-file=local.json
…
✓ Built build/macos/Build/Products/Release/tablica.app (52.2MB)
$ codesign -d --entitlements - build/macos/Build/Products/Release/tablica.app | grep -A1 network.client
	[Key] com.apple.security.network.client
	[Value]
```

Uruchom aplikację (`open build/macos/Build/Products/Release/tablica.app` albo dwuklik w Finderze) i zaloguj się jako Ala. Serwer z `start_https.sh` loguje w formacie JSON (`LOG_FORMAT=json`). Lista projektów pobrana przez aplikację wygląda w logu tak (skrócone):

```
{"time":"2026-12-14T18:55:49.235616Z","level":"info","msg":"request","method":"GET","path":"/api/projects","status":200,"ms":8.481,…}
```

Serwer przyjmuje zapytania tylko po HTTPS na porcie 8443, a port 8080 odpowiada wyłącznie przekierowaniem, więc status 200 oznacza połączenie TLS, któremu aplikacja zaufała. Certyfikat serwera podpisało lokalne CA, którego system nie zna: aplikacja ufa mu dzięki `TASKBOARD_CA` z `local.json` (mechanizm z modułu 9.2 backendu).

> **Na webie:** CA z `local.json` nic nie zmienia w przeglądarce: tam o zaufaniu decyduje przeglądarka, a `polaczenie_web.dart` ignoruje `TASKBOARD_CA`. Aplikacja webowa po HTTPS wymaga CA w zaufanych certyfikatach systemu i `CORS_ORIGINS` na serwerze, jak w module 9.2 backendu. Do pracy nad interfejsem wygodniejszy jest serwer do ćwiczeń po HTTP.

## 8. Wersje wydawnicze i Linux

Wersja webowa nie potrzebuje CA, wystarczy adres serwera:

```console
$ flutter build web --release --dart-define=TASKBOARD_SERVER=https://localhost:8443
…
Compiling lib/main.dart for the Web...                             30.6s
✓ Built build/web
```

Wersję macOS zbudowałeś w sekcji 7. Obie przechodzą przez ten sam kod: `polaczenie.dart` wybiera implementację importem warunkowym, `drift_flutter` bazę właściwą dla platformy (moduł 2.5), a `shared_preferences` magazyn ustawień i tokenów (moduł 2.3).

> **Na desktopie (Linux):**
>
> - `flutter build linux` działa tylko na Linuksie: na innym systemie narzędzie kończy się komunikatem `"build linux" only supported on Linux hosts.` (`flutter_tools/lib/src/commands/build_linux.dart`). Budowanie wymaga `clang++`, `cmake`, `ninja`, `pkg-config` oraz bibliotek `gtk+-3.0`, `glib-2.0` i `gio-2.0` widocznych przez `pkg-config` (`flutter_tools/lib/src/linux/linux_doctor.dart`; `flutter doctor` zgłasza ich brak).
> - Linux nie ma plików `.entitlements`, więc krok z `network.client` go nie dotyczy (moduł 2.1).
> - Baza `tablica.sqlite` i preferencje (`shared_preferences.json`) leżą w katalogu z `getApplicationSupportDirectory()`: `$XDG_DATA_HOME/<id aplikacji>`, domyślnie `~/.local/share/pl.tutorial.tablica` (`path_provider_linux`, `shared_preferences_linux`; id to `APPLICATION_ID` z `linux/CMakeLists.txt`). Wylogowanie z sekcji 6 czyści więc kopie właśnie tam.
> - SQLite nie trzeba instalować: pakiet `sqlite3` 3.x dołącza go do aplikacji przez *build hooks* (README pakietu). Hook pobiera bibliotekę przy budowaniu, a w wersji wydawniczej leży ona w `build/linux/x64/release/bundle/lib/libsqlite3.so`, obok `libapp.so`.
> - CA z `local.json` działa tak samo jak na macOS: `SecurityContext(withTrustedRoots: true)` plus `setTrustedCertificatesBytes`. Według dokumentacji `SecurityContext.defaultContext` zaufane certyfikaty główne na Linuksie pochodzą z listy Mozilli, a nie z magazynu systemu, więc dodanie CA do systemu nie zastąpi `local.json` w aplikacji desktopowej.

## 9. Lista kontrolna: czego nauczył cię tutorial

Gotowy klient to przegląd całego tutorialu. Przy każdej pozycji jest moduł, który ją wprowadził. Jeśli którejś nie potrafisz już wyjaśnić, wróć do niego.

1. **Stan i providery.** Wartości wyliczane i zależności (`zadanieProvider` z `zadaniaProjektuProvider`) — [1.1](../01-podstawy/01-provider-i-ref.md); niezmienny stan i `==` — [1.2](../01-podstawy/02-notifier-freezed.md); `AsyncValue`, `AsyncNotifier`, `invalidateSelf` (lista członków) — [1.3](../01-podstawy/03-async-notifier.md); rodziny i `autoDispose` (stan ekranu per projekt) — [1.4](../01-podstawy/04-rodziny-cykl-zycia.md); generator i `riverpod_lint` — [1.5](../01-podstawy/05-generator.md).
2. **Warstwy.** Model wspólny z serwerem, repozytoria jako interfejsy, infrastruktura `keepAlive`, konfiguracja z `--dart-define` — [2.1](../02-aplikacja/01-warstwy.md).
3. **REST i role.** Lista projektów, rola w interfejsie, atrapa serwera w testach — [2.2](../02-aplikacja/02-klient-rest.md).
4. **Sesja i nawigacja.** Trwałe tokeny, trzy stany sesji, `go_router` z przekierowaniem, trasy podrzędne — [2.3](../02-aplikacja/03-sesja.md).
5. **Błędy.** Komunikaty z ARB, wyjątki domeny zamiast kodów HTTP (`NiepoprawneDane`, `OstatniWlasciciel`), błąd przy polu — [2.4](../02-aplikacja/04-bledy.md).
6. **Offline.** Kopia w `drift`, kolejka zmian, synchronizacja i konflikty `409`, schemat z migracją — [2.5](../02-aplikacja/05-offline.md).
7. **Na żywo.** Kanał WebSocket jako `StreamProvider`, zmiany innych w kopii — [2.6](../02-aplikacja/06-na-zywo.md).
8. **Ustawienia.** Język i motyw z providerów; daty i kalendarz w wybranym języku — [2.7](../02-aplikacja/07-ustawienia.md).
9. **Testy.** Kontener testu, nadpisania, historia stanów, czas — [3.1](../03-testy/01-testy-providerow.md); ekran w izolacji, aplikacja pod adresem, rozmiar okna, język i motyw — [3.2](../03-testy/02-testy-widgetow.md).
10. **Wdrożenie.** HTTPS z lokalnym CA, wersje wydawnicze web i macOS, wymagania Linuksa — ten moduł.

Sprawdzenie całości:

```console
$ dart run build_runner build
$ flutter gen-l10n
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 8.4s)
$ flutter test -j 2
…
00:18 +103: All tests passed!
```

## Ćwiczenia

### Ćwiczenie 1: Zadanie dodane bez sieci (Pytanie)

Bez sieci dodajesz zadanie „Jajka” i od razu otwierasz jego szczegóły: adres to `/projekty/1?zadanie=-1`. Sieć wraca i synchronizacja wysyła zadanie. Co pokaże panel szczegółów? Jak to poprawić?

<details>
<summary>Odpowiedź</summary>

Panel pokaże „Tego zadania nie ma w projekcie”. Ujemne id jest tylko lokalne: `synchronize` po utworzeniu zadania na serwerze usuwa z kopii wpis `-1` i wstawia zadanie z id nadanym przez serwer. `zadanieProvider(1, -1)` daje wtedy dane `null`. Odtwarza to test `ćwiczenie 1: zadanie dodane bez sieci zmienia id` w `test/dane/projekt_koncowy_test.dart`.

Poprawka wymaga informacji, której aplikacja dziś nie dostaje: jakie id dostało zadanie lokalne. Ma ją `synchronize` (zmienna `created` w `_push`), ale `SyncReport` jej nie zwraca. Można rozszerzyć raport w pakiecie wspólnym o mapę „lokalne id → id z serwera”, przekazać ją w `WynikSynchronizacji` i w `ref.listen` na synchronizacji zamienić adres przez `context.go('/projekty/1?zadanie=<nowe id>')`, jeśli otwarte jest zadanie z tej mapy.

</details>

### Ćwiczenie 2: Termin w Nowym Jorku (Przewidź wynik)

Ktoś „poprawia” `SzczegolyZadania` tak, żeby termin też szedł przez `toLocal()`, jak data ostatniej zmiany:

```dart nocheck
            termin == null
                ? l10n.szczegolyBezTerminu
                : l10n.szczegolyTermin(termin),
```

zamienione na `l10n.szczegolyTermin(termin.toLocal())`. Co pokaże test „termin w języku aplikacji: en” uruchomiony przez `TZ=America/New_York flutter test test/widgety/szczegoly_test.dart`?

<details>
<summary>Odpowiedź</summary>

Test nie przejdzie. Termin `DateTime.utc(2026, 12, 21)` to w Nowym Jorku 20 grudnia, 19:00, więc panel pokaże „Due: Sunday, December 20, 2026” zamiast oczekiwanego „Due: Monday, December 21, 2026”. W Polsce ten sam test przechodzi z `toLocal()` i bez niego, bo północ UTC wypada tu tego samego dnia. Dlatego zmiana mogłaby długo pozostać niezauważona. Termin jest dniem, a nie chwilą: zapisany jako północ UTC, formatowany bez zmiany strefy.

</details>

### Ćwiczenie 3: Projekty bez sieci (Pytanie)

Moduł 2.5 zostawił jeszcze jedno ograniczenie: po ponownym uruchomieniu bez sieci ekran zadań nic nie pokaże, bo nazwę i rolę projektu bierze z listy projektów, a ta przychodzi tylko z serwera. Jak to naprawić wzorcami z tego tutorialu? Co z rolą, która mogła się zmienić na serwerze?

<details>
<summary>Odpowiedź</summary>

Tak samo jak zadania: tabela `projekty` w `drift` z kluczem `{id, uzytkownik}` (sekcja 6), schemat 3 z migracją tworzącą tabelę, a `RepozytoriumProjektow` czyta z bazy i zapisuje do niej każdą listę pobraną z serwera. `projektyProvider` może wtedy obserwować strumień z bazy (`StreamNotifier`, moduł 2.5) i odświeżać go z serwera w tle. Kolejka zmian nie jest potrzebna, bo aplikacja projektów nie zmienia. Rola z kopii może być nieaktualna, ale to nie jest dziura w uprawnieniach: interfejs według roli to wygoda, a każdą zmianę i tak sprawdza serwer (`403` przy synchronizacji, obsłużone w `synchronize`). Wylogowanie powinno usuwać także te wiersze.

</details>

## Ściągawka

| Decyzja | Rozwiązanie w projekcie | Dlaczego |
|---|---|---|
| Edycja zadania | `TaskPatch` przez kopię i kolejkę, `validateTaskPatch` przed kolejką | działa offline; kolejka bez zmian, które serwer odrzuci |
| `409` przy edycji | rozstrzyga `synchronize`: twoje pola wygrywają, konflikt w wyniku | jedno miejsce dla zmian z sieci i bez niej |
| Jedno zadanie | `zadanieProvider(projektId, id)` z kopii projektu | rodzina z dwoma argumentami w rekordzie z `==` |
| Termin | dzień jako `DateTime.utc(r, m, d)`, bez `toLocal()` | ten sam dzień w każdej strefie |
| Daty i kalendarz | `DateTime` z `format` w ARB, `showDatePicker` | język z `MaterialApp.locale` (ustawienia) |
| Dialog z walidacją | dialog woła zapis i zamyka się po sukcesie | błąd przy polu, nie po zamknięciu |
| Błędy członków | `422` → `NiepoprawneDane({'email'})`, `409` → `OstatniWlasciciel` | ekran nie zna kodów HTTP |
| Lista po zmianie | `ref.invalidateSelf(); await future;` | `future` wykonuje zaległe przeliczenie |
| Uprawnienia | przyciski według `projekt.role` | wygoda; decyduje serwer |
| Układ | `klasaOkna(context) == KlasaSzerokosci.szeroka` → `Row` | jeden widget decyduje o układzie |
| Otwarte zadanie | `?zadanie=` w adresie | jedna strona, bez animacji; przeżywa zmianę szerokości |
| Powrót na wąskim oknie | `BackButton(onPressed: () => context.go(…))` | strzałka wraca do listy, nie do projektów |
| Kopie per użytkownik | klucz `{projektId, uzytkownik}`, schemat 2 | cudza synchronizacja nie nadpisuje kolejki |
| Migracja | `onUpgrade` + `Migrator.alterTable(TableMigration(…))` | SQLite nie zmienia klucza istniejącej tabeli |
| Wylogowanie | funkcja z `WidgetRef`: repozytorium, pytanie, `wyloguj`, `usunKopie` | `Sesja` nie może czytać providera, który od niej zależy |
| HTTPS na desktopie | `tool/local_config.sh` → `local.json` → `--dart-define-from-file` | CA w base64, poza repozytorium |
| Wersje wydawnicze | `flutter build web --release`, `flutter build macos --release` | `Release.entitlements` też ma `network.client` |

## Podsumowanie

1. Każda funkcja projektu to złożenie wzorców z wcześniejszych modułów: repozytorium i wyjątki domeny, provider stanu obok ekranu, tekst z ARB, kolor z motywu, test na atrapie serwera.
2. Edycja zadania idzie przez kopię offline jak każda inna zmiana. Konflikt `409` rozstrzyga synchronizacja, a ekran dowiaduje się o nim z jej wyniku.
3. Termin to dzień: zapisuj go jako północ UTC i formatuj bez `toLocal()`. Chwile, takie jak data ostatniej zmiany, formatuj w strefie użytkownika.
4. Ukrywanie przycisków według roli to wygoda. Uprawnienia sprawdza serwer, a aplikacja tłumaczy jego odpowiedzi na komunikaty.
5. O układzie decyduje szerokość okna, o otwartym elemencie adres. Parametr zapytania zostawia jedną stronę `go_router`, więc zmiana zadania niczego nie animuje.
6. Zmiana schematu `drift` wymaga `schemaVersion` i migracji. `alterTable` przebudowuje tabelę z nowym kluczem i zachowuje wiersze.
7. Provider nie może czytać providera, który od niego zależy, nawet przez `ref.read`. Operację, która dotyczy obu, składa warstwa wyżej, np. funkcja z `WidgetRef`.
8. Aplikacja desktopowa łączy się z serwerem HTTPS z lokalnym CA przez `local.json`. Na Linuksie mechanizm jest ten sam; różnią się katalog danych i to, że budować można tylko na Linuksie.
