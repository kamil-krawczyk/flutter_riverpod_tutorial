---
id: "2.1"
title: "Warstwy aplikacji i providery infrastruktury"
difficulty: "intermediate"
section: "02-aplikacja"
prerequisites:
  - "Generator providerów: @riverpod i riverpod_lint"
---

# 2.1 Warstwy aplikacji i providery infrastruktury

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Generator providerów: @riverpod i riverpod_lint](../01-podstawy/05-generator.md); z tutorialu backendu [Backend tablicy zadań](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/01-backend.md) (działający serwer) i [Podłączenie aplikacji Flutter](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/02-aplikacja-flutter.md)
- **Cele nauki:**
  1. Utworzyć aplikację `tablica` w workspace serwera i korzystać z modeli i klienta API z pakietu wspólnego
  2. Podzielić kod na warstwy danych, domeny i interfejsu i wiedzieć, co wolno importować w każdej z nich
  3. Zbudować łańcuch providerów infrastruktury: konfiguracja, połączenie, klient API, repozytoria
  4. Wyłączyć ponawianie w Riverpodzie tam, gdzie ponawia już klient API
  5. Podmieniać połączenie w testach przez `overrides` i `MockClient`, bez serwera

---

W części 1 zadania przychodziły z udawanego serwera: klasy w pamięci, która czekała 0,8 s i czasem rzucała wyjątek. W części 2 rozmawiasz z prawdziwym serwerem tablicy zadań z [tutorialu backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/README.md). Ma konta, tokeny, projekty z rolami, zadania z wersjami, stronicowanie i kanał na żywo. Moduł 9.2 tamtego tutorialu podłączył do niego minimalną aplikację Flutter bez zarządzania stanem: klient API wędrował przez konstruktory z ekranu do ekranu, a każdy ekran sam pilnował ładowania i błędów. Tutaj zbudujesz jej dorosłą wersję z Riverpodem.

W tym module powstaje szkielet aplikacji `tablica`: projekt w workspace serwera, podział na warstwy, providery, które dostarczają połączenie i klienta API, oraz repozytoria. Dowodem, że całość działa, będzie mały ekran z informacjami o serwerze. Logowanie, projekty i zadania dojdą w [module 2.2](02-klient-rest.md).

Od tego modułu pracujesz w jednej rosnącej aplikacji, a nie w zbiorze przykładów. Nowy plik pokazujemy w całości. Plik, który już znasz, kolejne moduły zmieniają diffem, a pełną wersję po zmianach chowają pod nim w `<details>`. Ścieżki w `// plik:` są względne wobec katalogu aplikacji, `packages/tablica`.

## 1. Serwer i aplikacja w workspace

### Serwer do ćwiczeń

Potrzebujesz workspace `taskboard` z tutorialu backendu. W [module 9.1](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/01-backend.md) serwer działa po HTTPS z lokalnym CA. Do pracy nad aplikacją wygodniejszy jest zwykły HTTP: przeglądarka nie musi ufać twojemu CA, a aplikacja desktopowa nie potrzebuje certyfikatu. Uruchom serwer w osobnym terminalu, w katalogu `packages/taskboard_server`:

```console
$ CORS_ORIGINS=http://localhost:5000 dart run bin/server.dart
2026-12-14T12:52:42.688993Z INFO    migrations applied=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
2026-12-14T12:52:42.725507Z INFO    listening url=http://127.0.0.1:8080
```

Linia z migracjami pojawia się tylko przy nowej bazie. Jeśli przechodziłeś backend, serwer użyje tej samej bazy w `data/` co wersja HTTPS, razem z kontami i projektami. `CORS_ORIGINS` wpuszcza aplikację webową, która będzie działać pod adresem `http://localhost:5000` (więcej w sekcji 4). Serwer odpowiada na publiczny endpoint `/api/info` bez logowania:

```console
$ curl http://localhost:8080/api/info
{"apiVersion":1,"serverTime":"2026-12-14T13:05:38.144503Z"}
```

Zamiast `bin/server.dart` możesz używać `dart run --enable-vm-service tool/dev.dart`, serwera z przeładowaniem kodu z [modułu 9.2](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/02-aplikacja-flutter.md). Też słucha na porcie 8080 i też czyta `CORS_ORIGINS`.

### Nowa aplikacja

Aplikacja powstaje obok `taskboard_app` z modułu 9.2, w katalogu `packages` workspace. Polecenie jest takie samo jak przy projekcie `stan`, z inną nazwą:

```console
$ cd packages
$ flutter create --empty --platforms macos,linux,web --org pl.tutorial tablica
Creating project tablica...
Got dependencies in `tablica`.
Wrote 52 files.
…
```

`flutter create` pobrał zależności tak, jakby `tablica` była osobnym projektem. Żeby stała się członkiem workspace, potrzebne są dwie zmiany. W głównym `pubspec.yaml` workspace (w katalogu `taskboard`) dopisz ją na liście:

```diff
 workspace:
   - packages/taskboard_shared
   - packages/taskboard_server
   - packages/taskboard_client
   - packages/taskboard_idp
   - packages/taskboard_app
+  - packages/tablica
```

A w `packages/tablica/pubspec.yaml`, pod linią `version`, dopisz `resolution: workspace`, jak w każdym członku workspace ([moduł 0.3 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/00-start/03-monorepo-i-wspolny-kod.md)):

```diff
 version: 0.1.0+1
+resolution: workspace
```

Teraz `flutter pub get` w katalogu aplikacji rozwiązuje zależności dla całego workspace i sprząta po `flutter create`:

```console
$ cd tablica
$ flutter pub get
…
Got dependencies in `/…/taskboard`!
4 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
Deleting old lock-file: `../../packages/tablica/pubspec.lock`.
Deleting old package config: `../../packages/tablica/.dart_tool/package_config.json`.
See https://dart.dev/go/workspaces-stray-files for details.
```

Workspace ma jeden `pubspec.lock` i jeden `package_config.json`, w katalogu głównym. Pliki, które `flutter create` zostawił w aplikacji, kłóciłyby się z nimi, więc pub je usuwa.

### Pakiety

Dodaj pakiety jednym poleceniem:

```console
$ flutter pub add flutter_riverpod riverpod_annotation intl http taskboard_shared web_socket_channel dev:build_runner dev:riverpod_generator
Resolving dependencies in `/…/taskboard`...
Downloading packages...
…
+ flutter_riverpod 3.5.0
…
+ riverpod 3.5.0
+ riverpod_analyzer_utils 1.0.0
+ riverpod_annotation 4.0.8
+ riverpod_generator 4.0.10
…
Changed 22 dependencies in `/…/taskboard`!
4 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
```

Na liście nie ma `taskboard_shared`. Pub nie pobiera go z pub.dev, bo pakiet o tej nazwie jest członkiem workspace: każda zależność od niego wskazuje na katalog `packages/taskboard_shared`. Dlatego wystarczy sama nazwa, bez `path:`. `http` i `web_socket_channel` są zależnościami `taskboard_shared`, ale aplikacja importuje je we własnym kodzie, więc muszą być też jej bezpośrednimi zależnościami (powód opisuje [moduł 0.2](../00-start/02-projekt.md#2-pakiety)). `freezed` i `json_serializable` nie są potrzebne: modele przychodzą gotowe z pakietu wspólnego (sekcja 2).

Dopisz jeszcze `generate: true` w sekcji `flutter:`. Plik po zmianach:

```yaml
name: tablica
description: "A new Flutter project."
publish_to: 'none'
version: 0.1.0+1
resolution: workspace

environment:
  sdk: ^3.14.2

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^3.5.0
  http: ^1.7.0
  intl: ^0.20.3
  material_ui: ^1.1.0
  riverpod_annotation: ^4.0.8
  taskboard_shared: ^0.1.0
  web_socket_channel: ^3.0.3

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  build_runner: ^2.17.1
  riverpod_generator: ^4.0.10

flutter:
  uses-material-design: true
  generate: true
```

### Rama: tłumaczenia, motyw, analiza

Rama jest taka sama jak w projekcie `stan` z [modułu 0.2](../00-start/02-projekt.md#3-tłumaczenia-i-rama-przykładów). Skopiuj stamtąd `l10n.yaml` i `lib/wspolne/motyw.dart` bez zmian. W `analysis_options.yaml` dopisz na końcu wtyczkę `riverpod_lint`, jak w [module 1.5](../01-podstawy/05-generator.md#7-riverpod_lint):

```diff
     - linux/**
+
+plugins:
+  riverpod_lint: ^3.2.0
```

Wtyczka działa także w pakiecie, który jest członkiem workspace: wystarczy wpis w jego własnym `analysis_options.yaml`, a uwagi pokazuje `flutter analyze` uruchomione w katalogu aplikacji.

Klucze ARB w `stan` miały przedrostek modułu, bo każdy moduł miał osobne przykłady. W aplikacji klucze grupują się według ekranu: `serwer…`, `logowanie…`, `projekty…`, `zadania…`, a klucze wspólne nie mają przedrostka. Utwórz `lib/l10n/app_pl.arb`:

```json
{
  "@@locale": "pl",
  "tytulAplikacji": "Tablica zadań",
  "@tytulAplikacji": {"description": "Tytuł karty przeglądarki"},
  "serwerTytul": "Serwer",
  "@serwerTytul": {"description": "Tytuł ekranu z informacjami o serwerze (moduł 2.1)"},
  "serwerAdres": "Adres: {adres}",
  "@serwerAdres": {"description": "Adres serwera z konfiguracji (moduł 2.1)", "placeholders": {"adres": {"type": "String"}}},
  "serwerPolaczono": "Połączono z serwerem",
  "@serwerPolaczono": {"description": "Serwer odpowiedział na GET /api/info (moduł 2.1)"},
  "serwerWersjaApi": "Wersja API: {wersja}",
  "@serwerWersjaApi": {"description": "Wersja API podana przez serwer (moduł 2.1)", "placeholders": {"wersja": {"type": "int"}}},
  "serwerCzas": "Czas serwera: {czas}",
  "@serwerCzas": {"description": "Czas serwera w strefie użytkownika (moduł 2.1)", "placeholders": {"czas": {"type": "DateTime", "format": "Hms"}}},
  "serwerBrakPolaczenia": "Nie udało się połączyć z serwerem",
  "@serwerBrakPolaczenia": {"description": "Błąd sieci przy sprawdzaniu serwera (moduł 2.1)"},
  "serwerBladOdpowiedzi": "Serwer odpowiedział błędem {status}",
  "@serwerBladOdpowiedzi": {"description": "Serwer odpowiedział kodem 4xx albo 5xx (moduł 2.1)", "placeholders": {"status": {"type": "int"}}},
  "serwerSprawdzPonownie": "Sprawdź ponownie",
  "@serwerSprawdzPonownie": {"description": "Przycisk ponownego sprawdzenia połączenia (moduł 2.1)"}
}
```

I `lib/l10n/app_en.arb`:

```json
{
  "@@locale": "en",
  "tytulAplikacji": "Task board",
  "serwerTytul": "Server",
  "serwerAdres": "Address: {adres}",
  "serwerPolaczono": "Connected to the server",
  "serwerWersjaApi": "API version: {wersja}",
  "serwerCzas": "Server time: {czas}",
  "serwerBrakPolaczenia": "Could not connect to the server",
  "serwerBladOdpowiedzi": "The server responded with error {status}",
  "serwerSprawdzPonownie": "Check again"
}
```

Placeholder `czas` ma typ `DateTime` i format `Hms`: wygenerowana metoda `serwerCzas` przyjmie datę i sama zapisze ją jako godzinę z minutami i sekundami, w formacie bieżącego języka. Po zapisaniu: `flutter gen-l10n`.

Funkcje opcji uruchomienia i skrót `context.l10n` są w `stan` w pliku `aplikacja.dart`, razem z ramą przykładów `AplikacjaPrzykladu`. Tu ramy przykładów nie ma, a korzeń aplikacji będzie się zmieniał w kolejnych modułach (router w 2.3, ustawienia w 2.7). Dlatego to, co stałe, trafia do osobnego pliku. Utwórz `lib/wspolne/rama.dart`:

```dart
// plik: lib/wspolne/rama.dart
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';

/// Język wymuszony przy uruchomieniu (--dart-define=JEZYK=en) albo null,
/// gdy decyduje system lub przeglądarka.
Locale? jezykUruchomienia() {
  const jezyk = String.fromEnvironment('JEZYK');
  return jezyk.isEmpty ? null : Locale(jezyk);
}

/// Motyw wymuszony przy uruchomieniu (--dart-define=MOTYW=jasny|ciemny).
ThemeMode trybMotywuUruchomienia() =>
    switch (const String.fromEnvironment('MOTYW')) {
      'jasny' => ThemeMode.light,
      'ciemny' => ThemeMode.dark,
      _ => ThemeMode.system,
    };

/// Skrót: context.l10n zamiast AppLocalizations.of(context).
extension Tlumaczenia on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this);
}
```

### Uprawnienia na macOS

Aplikacja na macOS działa w piaskownicy, która bez uprawnienia `com.apple.security.network.client` nie pozwala nawiązywać połączeń. Dlaczego i co się dzieje bez niego, opisuje moduł 9.2 backendu (sekcja „Budowanie i sprawdzenie połączenia”). Dopisz je w obu plikach, `macos/Runner/DebugProfile.entitlements` i `macos/Runner/Release.entitlements`, pod `app-sandbox`:

```diff
 	<key>com.apple.security.app-sandbox</key>
 	<true/>
+	<key>com.apple.security.network.client</key>
+	<true/>
```

> **Na desktopie:** to ustawienie dotyczy tylko macOS. Katalog `linux/` z szablonu `flutter create` nie ma plików `.entitlements`.

## 2. Trzy warstwy

W części 1 każdy przykład był jednym albo dwoma plikami: provider, ekran i udawany serwer obok siebie. Aplikacja, która rośnie przez siedem modułów, potrzebuje porządku: gdzie leży kod rozmawiający z siecią, gdzie decyzje o tym, co pokazać, a gdzie widgety. Podział na **warstwy** odpowiada na to tak:

| Katalog | Warstwa | Co wie | Czego nie importuje |
|---|---|---|---|
| `lib/dane/` | dane | jak rozmawiać z serwerem: adres, klient HTTP, `TaskboardApi`, kody HTTP | Fluttera (`material_ui`) |
| `lib/domena/` | domena | modele i operacje, których potrzebuje aplikacja, bez szczegółów protokołu | Fluttera, `http`, `TaskboardApi` |
| `lib/ui/` | interfejs | ekrany, widgety i providery stanu ekranów | `taskboard_shared` i `http` wprost |
| `lib/wspolne/` | rama | motyw, opcje uruchomienia, `context.l10n` | |

W [module 2.2](02-klient-rest.md) dojdzie katalog `lib/sesja/` z providerem zalogowanego użytkownika. Sesja dotyczy całej aplikacji, a nie jednego ekranu, i korzysta wprost z `TaskboardApi`, więc nie pasuje ani do `ui/`, ani do `domena/`.

Kierunek zależności jest jeden: `ui` korzysta z `domena` i z providerów z `dane`, `dane` implementuje interfejsy z `domena`, a `domena` nie zależy od nikogo poza pakietem wspólnym. Riverpod łączy warstwy: provider z `dane` zwraca typ z `domena`, a widget obserwuje provider i nie wie, co jest pod spodem.

```mermaid
flowchart LR
    subgraph ui["ui/"]
      E["EkranSerwera,<br/>ekrany z 2.2"]
    end
    subgraph domena["domena/"]
      M["model.dart:<br/>Project, Task"]
      R["repozytoria.dart:<br/>interfejsy"]
    end
    subgraph dane["dane/"]
      K["konfiguracjaProvider"] --> P["polaczenieProvider"]
      P --> A["apiProvider:<br/>TaskboardApi"]
      A --> RA["repozytoria_api.dart:<br/>implementacje i providery"]
    end
    E -->|"ref.watch"| RA
    E -->|"ref.watch"| I["infoSerweraProvider"]
    A --> I
    RA -.->|"implementuje"| R
    E -.->|"typy"| M
```

Co to daje w praktyce? Ekrany nie wiedzą, że pod spodem jest HTTP. W [module 2.5](05-offline.md) repozytorium zadań zacznie korzystać z lokalnej bazy i synchronizacji, a ekrany zostaną bez zmian. Testy mogą podmienić dowolne ogniwo łańcucha: samo połączenie (sekcja 5) albo całe repozytorium.

### Modele z pakietu wspólnego

W części 1 model zadania był twoją klasą `Zadanie` z `freezed`, z kluczami JSON dopasowanymi do backendu przez `@JsonKey(name: 'title')`. Teraz nie piszesz modelu wcale: `Task` i `Project` pochodzą z `taskboard_shared`, z którego korzysta też serwer. To jest właśnie powód, dla którego backend ma pakiet wspólny ([moduł 0.3 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/00-start/03-monorepo-i-wspolny-kod.md)): opis JSON-a istnieje raz. Gdy ktoś zmieni nazwę pola w `Task`, kompilator wskaże miejsca do poprawienia po obu stronach, w serwerze i w aplikacji. Własny `Zadanie` byłby drugą kopią tego opisu, którą trzeba ręcznie utrzymywać w zgodzie z serwerem, a rozbieżność wyszłaby dopiero w działaniu. Dostajesz też za darmo `TaskboardApi`: klienta, który dokłada token, odświeża go po `401` i ponawia żądania po błędach sieci.

Ma to swoją cenę. Klasy z pakietu wspólnego są zwykłymi klasami Darta: nie mają `copyWith` ani `==`. Dwa obiekty `Task` z tego samego JSON-a nie są sobie równe (test `modele ze wspólnego pakietu nie mają ==` w `test/dane/repozytoria_test.dart`). Dla Riverpoda ma to dwa skutki:

- **Nie używaj modelu jako argumentu rodziny.** Jak wiesz z [modułu 1.4](../01-podstawy/04-rodziny-cykl-zycia.md#3-równość-argumentów), argument bez `==` daje nowy provider przy każdym nowym obiekcie. Rodzina zadań projektu w module 2.2 dostaje więc `int` z identyfikatorem, a nie `Project`.
- **Nowy stan to zawsze nowy obiekt.** Riverpod porównuje stany przez `==`, a dla tych klas oznacza to porównanie tożsamości. Zmienione zadanie z serwera jest nowym obiektem, więc obserwatorzy dostaną powiadomienie. Ten sam obiekt ustawiony ponownie nie wywoła przebudowy.

Pakiet wspólny ma też klasę `Page` (strona wyników listy), a Flutter swoją (strona nawigacji). Plik, który importuje oba pakiety, nie skompiluje się przy pierwszym użyciu tej nazwy (pułapka z modułu 9.2). Zamiast pamiętać o `hide Page` w każdym ekranie, aplikacja ma jedno miejsce, które decyduje, co z pakietu wspólnego widzi reszta kodu. Utwórz `lib/domena/model.dart`:

```dart
// plik: lib/domena/model.dart
/// Modele wspólne z serwerem. Reszta aplikacji bierze je stąd, a nie wprost
/// z taskboard_shared: ten plik decyduje, co z pakietu wspólnego widać.
/// Bez `Page`, bo Flutter ma własną klasę o tej nazwie.
library;

export 'package:taskboard_shared/taskboard_shared.dart'
    show ApiException, Problem, Project, ProjectRole, Task;
```

`export … show` przekazuje dalej tylko wymienione nazwy. Ekran, który importuje `domena/model.dart`, widzi `Task` i `Project`, ale nie widzi `Page`, `TaskboardApi` ani `LiveWatcher`. Gdy kolejny moduł będzie potrzebował nowego typu w interfejsie, dopisze go tutaj.

### Repozytoria jako interfejsy

Repozytorium to obiekt, który daje aplikacji dane i operacje na nich w języku domeny: „pobierz stronę zadań”, „oznacz zadanie jako zrobione”. `TaskboardApi` też ma takie metody, ale mówi językiem protokołu: `updateTask(id, TaskPatch(done: …, version: …))` i `ApiException` ze statusem `409`. Repozytorium chowa te szczegóły. Wersja w żądaniu (optimistic locking z [modułu 3.4 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/03-sqlite/04-optimistic-locking.md)) staje się parametrem „zadanie, które widział użytkownik”, a odpowiedź `409` wyjątkiem domenowym `KonfliktWersji`.

Interfejs (`abstract interface class`) zawiera tylko sygnatury. Kod, który z niego korzysta, nie wie, czy pod spodem jest HTTP, lokalna baza z synchronizacją, czy atrapa z testu. Strona listy to rekord `StronaZadan` z listą i kursorem następnej strony, a nie `Page<Task>`, więc ekrany nie muszą znać `Page`. Utwórz `lib/domena/repozytoria.dart`:

```dart
// plik: lib/domena/repozytoria.dart
import 'model.dart';

/// Projekty zalogowanego użytkownika.
abstract interface class RepozytoriumProjektow {
  Future<List<Project>> pobierzProjekty();
}

/// Strona listy zadań. [nastepna] to kursor kolejnej strony; null oznacza
/// koniec listy.
typedef StronaZadan = ({List<Task> zadania, String? nastepna});

/// Zadania w projektach.
abstract interface class RepozytoriumZadan {
  /// Pierwsza strona albo, z [kursor], strona po nim.
  Future<StronaZadan> pobierzStrone(int projektId, {String? kursor});

  Future<Task> pobierzZadanie(int id);

  Future<Task> dodaj(int projektId, String tytul);

  /// Zmiana z wersją, którą widział użytkownik. Rzuca [KonfliktWersji],
  /// gdy ktoś zmienił zadanie w międzyczasie.
  Future<Task> ustawZrobione(Task zadanie, {required bool zrobione});

  Future<void> usun(int id);
}

/// Zadanie zmieniło się na serwerze, odkąd je pobrano.
class KonfliktWersji implements Exception {
  const KonfliktWersji(this.zadanieId);

  final int zadanieId;

  @override
  String toString() => 'KonfliktWersji: zadanie $zadanieId zmieniło się';
}
```

## 3. Providery infrastruktury

Aplikacja z modułu 9.2 tworzyła klienta HTTP i `TaskboardApi` w `main` i przekazywała je w dół przez konstruktory każdego ekranu. Tu robią to providery. Łańcuch ma cztery ogniwa, każde w osobnym pliku w `lib/dane/`:

1. `konfiguracjaProvider`: adres serwera, certyfikat CA i wersja aplikacji;
2. `polaczenieProvider`: klient HTTP (na desktopie z lokalnym CA) i funkcja otwierająca WebSocket;
3. `apiProvider`: `TaskboardApi` z pakietu wspólnego;
4. `repozytoriumProjektowProvider` i `repozytoriumZadanProvider`: implementacje interfejsów z domeny.

Każdy obserwuje poprzedni przez `ref.watch`. Wszystkie mają adnotację **`@Riverpod(keepAlive: true)`**. Z [modułu 1.5](../01-podstawy/05-generator.md#3-klasa-i-domyślne-autodispose) wiesz, że provider z generatora jest domyślnie `autoDispose` i znika chwilę po utracie ostatniego słuchacza. Dla infrastruktury to byłby błąd. Klient HTTP ma żyć przez cały czas działania aplikacji, bo utrzymuje otwarte połączenia. `TaskboardApi` trzyma w pamięci tokeny zalogowanego użytkownika: gdyby provider zniknął między dwoma ekranami, nowy obiekt nie miałby tokenów i serwer odpowiedziałby `401`. Ćwiczenie 1 pokazuje, co na to `riverpod_lint`.

### Konfiguracja

Adres serwera i certyfikat CA przychodzą przy budowaniu przez `--dart-define`, tak jak w module 9.2. Nazwy są te same (`TASKBOARD_SERVER`, `TASKBOARD_CA`), więc plik `local.json` z tamtego modułu (adres HTTPS i CA w base64) nadaje się bez zmian do `--dart-define-from-file`. Domyślny adres to serwer HTTP do ćwiczeń. Bez `TASKBOARD_CA` stała jest pustym napisem, po dekodowaniu z base64 też pustym, i połączenie korzysta tylko z zaufania systemu.

Konfiguracja to rekord z nazwanymi polami, a provider tylko go zwraca. Po co provider, skoro wartości są stałymi czasu kompilacji? Żeby test mógł podać inne (ćwiczenie 2), a kolejne ogniwa łańcucha brały konfigurację z jednego miejsca. Utwórz `lib/dane/konfiguracja.dart`:

```dart
// plik: lib/dane/konfiguracja.dart
import 'dart:convert';

import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'konfiguracja.g.dart';

/// Wersja wysyłana w nagłówku x-app-version: ta sama co `version`
/// w pubspec.yaml, bez numeru kompilacji.
const wersjaAplikacji = '0.1.0';

/// Z jakim serwerem rozmawia aplikacja. [zaufaneCa] to certyfikat
/// lokalnego CA (PEM) albo pusty napis, gdy wystarczy zaufanie systemu.
typedef Konfiguracja = ({
  Uri adresSerwera,
  String zaufaneCa,
  String wersjaAplikacji,
});

/// Wartości z --dart-define albo z pliku --dart-define-from-file=local.json
/// (te same nazwy co w aplikacji z modułu 9.2 backendu).
@Riverpod(keepAlive: true)
Konfiguracja konfiguracja(Ref ref) {
  const adres = String.fromEnvironment(
    'TASKBOARD_SERVER',
    defaultValue: 'http://localhost:8080',
  );
  const caBase64 = String.fromEnvironment('TASKBOARD_CA');
  return (
    adresSerwera: Uri.parse(adres),
    zaufaneCa: utf8.decode(base64.decode(caBase64)),
    wersjaAplikacji: wersjaAplikacji,
  );
}
```

Wersję aplikacji serwer dostaje w nagłówku `x-app-version` i może odrzucić za starą kodem `426` (moduł 6.1 backendu, w tutorialu moduł 2.4). Stała musi zgadzać się z `version` w `pubspec.yaml`. Szablon `flutter create` ustawia `0.1.0+1`, a serwer pomija część po `+`.

### Połączenie

Połączenie zależy od platformy: na desktopie aplikacja sama decyduje, którym certyfikatom ufa (`dart:io`, `SecurityContext`), w przeglądarce decyduje przeglądarka. Kod jest taki sam jak w [module 9.2 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/09-capstone/02-aplikacja-flutter.md) (sekcja „Połączenie zależne od platformy”), tylko z polskimi nazwami, więc tutaj bez ponownego omawiania. Import warunkowy wybiera plik w czasie kompilacji. Utwórz `lib/dane/polaczenie_io.dart`:

```dart
// plik: lib/dane/polaczenie_io.dart
import 'dart:convert';
import 'dart:io';

import 'package:http/io_client.dart';
import 'package:web_socket_channel/io.dart';

import 'polaczenie.dart';

/// Desktop: zaufanie systemu plus, jeśli podano, lokalne CA serwera.
Polaczenie utworzPolaczenie(String zaufaneCa) {
  HttpClient klientHttp() {
    if (zaufaneCa.isEmpty) return HttpClient();
    final kontekst = SecurityContext(withTrustedRoots: true)
      ..setTrustedCertificatesBytes(utf8.encode(zaufaneCa));
    return HttpClient(context: kontekst);
  }

  return (
    klient: IOClient(klientHttp()),
    otworzKanal: (Uri adres) =>
        IOWebSocketChannel.connect(adres, customClient: klientHttp()),
  );
}
```

I `lib/dane/polaczenie_web.dart`:

```dart
// plik: lib/dane/polaczenie_web.dart
import 'package:http/http.dart' as http;
import 'package:web_socket_channel/web_socket_channel.dart';

import 'polaczenie.dart';

/// Przeglądarka: o zaufaniu do certyfikatów decyduje ona sama.
Polaczenie utworzPolaczenie(String zaufaneCa) =>
    (klient: http.Client(), otworzKanal: WebSocketChannel.connect);
```

Typ `Polaczenie` i provider są we wspólnym pliku. `otworzKanal` przyda się dopiero w [module 2.6](06-na-zywo.md), gdy `LiveWatcher` otworzy kanał na żywo. Nowe jest tylko jedno: `ref.onDispose(polaczenie.klient.close)`. Provider `keepAlive` znika dopiero razem z kontenerem (np. na końcu testu), a wtedy zamyka klienta HTTP. Utwórz `lib/dane/polaczenie.dart`:

```dart
// plik: lib/dane/polaczenie.dart
import 'package:http/http.dart' as http;
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import 'konfiguracja.dart';
// Import warunkowy jak w module 9.2 backendu: wersja z dart:io trafia
// do aplikacji tylko tam, gdzie dart:io istnieje (desktop).
import 'polaczenie_web.dart'
    if (dart.library.io) 'polaczenie_io.dart'
    as platforma;

part 'polaczenie.g.dart';

/// Klient HTTP dla TaskboardApi i funkcja otwierająca kanał WebSocket
/// dla LiveWatcher (moduł 2.6).
typedef Polaczenie = ({
  http.Client klient,
  WebSocketChannel Function(Uri) otworzKanal,
});

/// Jedno połączenie na całą aplikację, zamykane razem z kontenerem.
@Riverpod(keepAlive: true)
Polaczenie polaczenie(Ref ref) {
  final zaufaneCa = ref.watch(konfiguracjaProvider).zaufaneCa;
  final polaczenie = platforma.utworzPolaczenie(zaufaneCa);
  ref.onDispose(polaczenie.klient.close);
  return polaczenie;
}
```

### Klient API i ponawianie

`apiProvider` składa `TaskboardApi` z adresu, klienta HTTP i wersji. Tokenów nie podajesz: `TaskboardApi` domyślnie trzyma je w pamięci (`MemoryTokenStore`), a [moduł 2.3](03-sesja.md) zastąpi to trwałym magazynem.

W tym samym pliku jest drugi provider, `infoSerweraProvider`, który pobiera `GET /api/info` i zamienia mapę JSON na rekord. To zwykły provider `autoDispose`: dane potrzebne tylko ekranowi serwera mogą zniknąć razem z nim. Dlaczego nie repozytorium? Bo informacja o serwerze nie jest częścią domeny (projektów i zadań), tylko diagnostyką połączenia.

Zostaje sprawa, której w części 1 nie było: **kto ponawia**. `TaskboardApi` ponawia żądanie: najwyżej trzy próby, z przerwami do 200 i do 400 ms, gdy sieć zawiedzie, minie 15 s albo serwer odpowie `503`, i tylko wtedy, gdy powtórzenie jest bezpieczne (moduł 6.3 backendu). Riverpod 3 też ponawia, domyślnie do 10 razy przez około 38 s ([moduł 1.3](../01-podstawy/03-async-notifier.md#4-automatyczne-ponawianie)). Razem dałoby to do 33 zapytań i ponad pół minuty kółka, zanim użytkownik zobaczy, że serwer nie działa. Do tego Riverpod ponawiałby też błędy `4xx`, np. `404` albo `401`, a te nie miną od powtórzenia.

Dlatego aplikacja ma jedną strategię dla całego kontenera: Riverpod nie ponawia niczego, a to, co warto ponowić, ponawia klient API, który zna protokół. Funkcja `bezPonawiania` trafi do `ProviderScope` w `main`. Utwórz `lib/dane/api.dart`:

```dart
// plik: lib/dane/api.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'konfiguracja.dart';
import 'polaczenie.dart';

part 'api.g.dart';

/// Klient API z pakietu wspólnego. Trzyma tokeny, odświeża je po 401
/// i ponawia żądania, które bezpiecznie powtórzyć.
@Riverpod(keepAlive: true)
TaskboardApi api(Ref ref) {
  final konfiguracja = ref.watch(konfiguracjaProvider);
  return TaskboardApi(
    konfiguracja.adresSerwera,
    client: ref.watch(polaczenieProvider).klient,
    appVersion: konfiguracja.wersjaAplikacji,
  );
}

/// Strategia ponawiania dla ProviderScope: Riverpod nie ponawia niczego.
/// Błędy sieci ponawia już TaskboardApi, a błędów 4xx ponawiać nie warto.
Duration? bezPonawiania(int proba, Object blad) => null;

/// Odpowiedź GET /api/info.
typedef InfoSerwera = ({int wersjaApi, DateTime czasSerwera});

/// Dowód połączenia: publiczny endpoint, działa bez logowania.
@riverpod
Future<InfoSerwera> infoSerwera(Ref ref) async {
  final info = await ref.watch(apiProvider).info();
  return (
    wersjaApi: info['apiVersion'] as int,
    czasSerwera: dateFromJson(info['serverTime']),
  );
}
```

Test `bez bezPonawiania Riverpod ponawia na dokładkę` w `test/ui/ekran_serwera_test.dart` pokazuje, co by było bez tej strategii: przy wyłączonym serwerze ekran pokazuje kółko jeszcze po 30 s, komunikat o błędzie pojawia się przed upływem 60 s, a serwer dostaje 33 zapytania (11 prób Riverpoda po 3 próby `TaskboardApi`). Z `bezPonawiania` są 3 zapytania i komunikat po ułamku sekundy. Moduł 2.4 wróci do ponawiania przy zapisach i kluczach idempotencji.

### Repozytoria

Implementacje repozytoriów są cienkie: przekładają wywołania na `TaskboardApi` i odpowiedzi na typy domeny. Jedyna decyzja jest w `ustawZrobione`: `ApiException` ze statusem `409` zamienia się w `KonfliktWersji`, a każdy inny błąd leci dalej bez zmian (`rethrow`). Ta zamiana jest tutaj, a nie w ekranie, bo tylko warstwa danych wie, że konflikt wersji to w HTTP akurat `409`.

Providery repozytoriów zwracają typ interfejsu (`RepozytoriumProjektow`), a nie klasy z implementacją. W tym miejscu interfejs spotyka implementację, i tylko tu: kod, który obserwuje `repozytoriumProjektowProvider`, dostaje interfejs, a test może przez `overrideWithValue` podać dowolną inną implementację. Utwórz `lib/dane/repozytoria_api.dart`:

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

/// Zadania przez REST. Tłumaczy odpowiedzi HTTP na język domeny.
class RepozytoriumZadanApi implements RepozytoriumZadan {
  RepozytoriumZadanApi(this._api);

  final TaskboardApi _api;

  @override
  Future<StronaZadan> pobierzStrone(int projektId, {String? kursor}) async {
    final strona = await _api.listTasks(projektId, cursor: kursor);
    return (zadania: strona.items, nastepna: strona.nextCursor);
  }

  @override
  Future<Task> pobierzZadanie(int id) => _api.getTask(id);

  @override
  Future<Task> dodaj(int projektId, String tytul) =>
      _api.createTask(projektId, NewTask(title: tytul));

  @override
  Future<Task> ustawZrobione(Task zadanie, {required bool zrobione}) async {
    try {
      return await _api.updateTask(
        zadanie.id,
        TaskPatch(done: zrobione, version: zadanie.version),
      );
    } on ApiException catch (e) {
      if (e.status == 409) throw KonfliktWersji(zadanie.id);
      rethrow;
    }
  }

  @override
  Future<void> usun(int id) => _api.deleteTask(id);
}

@Riverpod(keepAlive: true)
RepozytoriumProjektow repozytoriumProjektow(Ref ref) =>
    RepozytoriumProjektowApi(ref.watch(apiProvider));

@Riverpod(keepAlive: true)
RepozytoriumZadan repozytoriumZadan(Ref ref) =>
    RepozytoriumZadanApi(ref.watch(apiProvider));
```

Uruchom generator: `dart run build_runner build`. Analizator przestanie zgłaszać brak plików `*.g.dart`.

## 4. Ekran serwera

Ekran pokazuje adres z konfiguracji i wynik `GET /api/info`: ikonę, wersję API i czas serwera albo komunikat o błędzie. Ma przycisk „Sprawdź ponownie”, który unieważnia `infoSerweraProvider`.

Jedna rzecz różni ten ekran od list z modułu 1.3. Tam pierwsza gałąź `switch` pokazywała dane, także stare, podczas odświeżania, bo lista zadań sprzed sekundy jest lepsza niż kółko. Tu jest odwrotnie: ekran odpowiada na pytanie „czy serwer działa **teraz**”, więc stary wynik nie może udawać aktualnego. Dane i błąd mają warunek `isLoading: false`, a każde trwające sprawdzenie, pierwsze i ponowne, trafia do gałęzi `_` z kółkiem:

```dart nocheck
                  switch (info) {
                    AsyncData(:final value, isLoading: false) => Polaczono(
                      info: value,
                    ),
                    AsyncError(:final error, isLoading: false) =>
                      BrakPolaczenia(blad: error),
                    // Trwa sprawdzanie, także ponowne: stary wynik
                    // nie może udawać aktualnego.
                    _ => const CircularProgressIndicator(),
                  },
```

Komunikat o błędzie rozróżnia dwie sytuacje. `ApiException` oznacza, że serwer odpowiedział, ale kodem błędu, np. `426` dla za starej wersji aplikacji. Każdy inny wyjątek (`ClientException` z pakietu `http`, przekroczenie czasu) oznacza, że odpowiedzi nie było wcale. `ApiException` pochodzi z `domena/model.dart`, więc ekran nie importuje `taskboard_shared`. Czas serwera przychodzi w UTC; `toLocal()` przelicza go na strefę użytkownika, a format wybiera wygenerowana metoda `serwerCzas`. Utwórz `lib/ui/serwer/ekran_serwera.dart`:

<details><summary>Pełny plik: <code>lib/ui/serwer/ekran_serwera.dart</code> (105 linii)</summary>

```dart
// plik: lib/ui/serwer/ekran_serwera.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../dane/api.dart';
import '../../dane/konfiguracja.dart';
import '../../domena/model.dart';
import '../../wspolne/rama.dart';

/// Adres serwera i wynik GET /api/info: dowód, że aplikacja się łączy.
class EkranSerwera extends ConsumerWidget {
  const EkranSerwera({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final adres = ref.watch(konfiguracjaProvider).adresSerwera;
    final info = ref.watch(infoSerweraProvider);
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.serwerTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 480),
          child: Card(
            child: Padding(
              padding: const EdgeInsets.all(24),
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text(context.l10n.serwerAdres('$adres')),
                  const SizedBox(height: 24),
                  switch (info) {
                    AsyncData(:final value, isLoading: false) => Polaczono(
                      info: value,
                    ),
                    AsyncError(:final error, isLoading: false) =>
                      BrakPolaczenia(blad: error),
                    // Trwa sprawdzanie, także ponowne: stary wynik
                    // nie może udawać aktualnego.
                    _ => const CircularProgressIndicator(),
                  },
                  const SizedBox(height: 24),
                  FilledButton.tonal(
                    onPressed: info.isLoading
                        ? null
                        : () => ref.invalidate(infoSerweraProvider),
                    child: Text(context.l10n.serwerSprawdzPonownie),
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}

class Polaczono extends StatelessWidget {
  const Polaczono({super.key, required this.info});

  final InfoSerwera info;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Column(
      children: [
        Icon(Icons.cloud_done, size: 48, color: motyw.colorScheme.primary),
        const SizedBox(height: 8),
        Text(context.l10n.serwerPolaczono, style: motyw.textTheme.titleMedium),
        const SizedBox(height: 8),
        Text(context.l10n.serwerWersjaApi(info.wersjaApi)),
        Text(context.l10n.serwerCzas(info.czasSerwera.toLocal())),
      ],
    );
  }
}

class BrakPolaczenia extends StatelessWidget {
  const BrakPolaczenia({super.key, required this.blad});

  final Object blad;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Column(
      children: [
        Icon(Icons.cloud_off, size: 48, color: motyw.colorScheme.error),
        const SizedBox(height: 8),
        Text(
          switch (blad) {
            // Serwer odpowiedział, ale kodem błędu (np. 426, 503).
            ApiException(:final status) => context.l10n.serwerBladOdpowiedzi(
              status,
            ),
            // Brak odpowiedzi: serwer nie działa, CORS, certyfikat.
            _ => context.l10n.serwerBrakPolaczenia,
          },
          style: motyw.textTheme.titleMedium,
          textAlign: TextAlign.center,
        ),
      ],
    );
  }
}
```

</details>

Korzeń aplikacji to `MaterialApp` z motywami i językami, jak `AplikacjaPrzykladu` w projekcie `stan`, tylko z ekranem serwera na start. Utwórz `lib/ui/aplikacja.dart`:

```dart
// plik: lib/ui/aplikacja.dart
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import '../wspolne/motyw.dart';
import '../wspolne/rama.dart';
import 'serwer/ekran_serwera.dart';

/// Korzeń aplikacji: motywy, języki i pierwszy ekran.
class AplikacjaTablicy extends StatelessWidget {
  const AplikacjaTablicy({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: trybMotywuUruchomienia(),
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: jezykUruchomienia(),
      debugShowCheckedModeBanner: false,
      home: const EkranSerwera(),
    );
  }
}
```

`main` ustawia strategię ponawiania dla całego kontenera. Parametr `retry` w `ProviderScope` znasz z [modułu 1.3](../01-podstawy/03-async-notifier.md#własna-strategia-albo-żadna). Zastąp wygenerowany `lib/main.dart`:

```dart
// plik: lib/main.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import 'dane/api.dart';
import 'ui/aplikacja.dart';

void main() {
  runApp(const ProviderScope(retry: bezPonawiania, child: AplikacjaTablicy()));
}
```

### Uruchomienie

Przy działającym serwerze uruchom aplikację w Chrome na porcie, który serwer zna z `CORS_ORIGINS`:

```console
$ flutter run -d chrome --web-port 5000
```

![Ekran „Serwer”: adres http://localhost:8080, ikona chmury z ptaszkiem, „Połączono z serwerem”, „Wersja API: 1”, czas serwera i przycisk „Sprawdź ponownie”](img/m2_1_serwer.png)

Na desktopie: `flutter run -d macos` albo `flutter run -d linux`. Do serwera HTTPS z lokalnym CA zbuduj aplikację z plikiem konfiguracji z modułu 9.2: `flutter run -d macos --dart-define-from-file=../taskboard_app/local.json` (skrypt `tool/local_config.sh` aplikacji `taskboard_app` zapisuje go w jej katalogu).

> **Pułapka:** w przeglądarce origin aplikacji musi być na liście `CORS_ORIGINS`. `flutter run -d chrome` bez `--web-port` wybiera za każdym razem inny port, a origin to adres razem z portem: `http://localhost:5000` i `http://localhost:5001` to dwa różne originy. Aplikacja z originu spoza listy dostaje ten sam ekran co przy wyłączonym serwerze:
>
> ![Ten sam ekran po angielsku w ciemnym motywie: przekreślona chmura i „Could not connect to the server”](img/m2_1_cors_en_ciemny.png)
>
> Przyczynę widać tylko w konsoli przeglądarki (Ctrl+Shift+J w Chrome, na macOS Cmd+Option+J), tu dla aplikacji z portu 8801:
>
> ```
> Access to fetch at 'http://localhost:8080/api/info' from origin 'http://localhost:8801' has been blocked by CORS policy: Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested resource.
> ```
>
> Komunikat pojawia się trzy razy: to trzy próby `TaskboardApi`. Dla aplikacji ten błąd to zwykły `ClientException`, bez szczegółów, więc ekran nie może powiedzieć nic więcej niż „nie udało się połączyć”. Przeglądarka celowo nie zdradza stronie, dlaczego zapytanie zostało zablokowane. Działanie CORS i jego konfigurację opisuje [moduł 4.6 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/04-security/06-bezpieczenstwo-w-praktyce.md).

## 5. Testy: podmiana połączenia

Testy widgetów nie łączą się z siecią: `flutter_test` podmienia `HttpClient` na atrapę, która każdemu żądaniu odpowiada `400` (moduł 9.2 backendu). Aplikacja z modułu 9.2 przekazywała więc atrapę `MockClient` do konstruktora `TaskboardApi`. Z providerami robisz to przez `overrides`, a pytanie brzmi tylko: które ogniwo łańcucha podmienić?

Im niżej, tym więcej prawdziwego kodu sprawdza test. Nadpisanie `polaczenieProvider` zostawia prawdziwe `TaskboardApi` (nagłówki, tokeny, ponawianie, dekodowanie JSON-a i błędów) i prawdziwe repozytoria, a zastępuje tylko wysyłanie bajtów. `MockClient` z `package:http/testing.dart` to klient HTTP, który zamiast sieci woła twoją funkcję: dostaje `http.Request` i zwraca `http.Response`. Nadpisanie repozytorium przydaje się wtedy, gdy test dotyczy samego ekranu i nie chce budować odpowiedzi HTTP.

Wspólne narzędzia testów są w jednym pliku. `polaczenieTestowe` nadpisuje połączenie, `odpowiedzJson` i `odpowiedzProblem` budują odpowiedzi takie jak z prawdziwego serwera, z `charset=utf-8` (bez niego „ł” w treści kończy się wyjątkiem, pułapka z modułu 9.2), a `ramaTestu` osadza pojedynczy ekran w `MaterialApp` z tłumaczeniami, bez korzenia aplikacji. Utwórz `test/pomocnicze.dart`:

```dart
// plik: test/pomocnicze.dart
import 'dart:convert';

import 'package:flutter_riverpod/misc.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/polaczenie.dart';
import 'package:tablica/l10n/app_localizations.dart';
import 'package:tablica/wspolne/motyw.dart';

/// Nadpisanie połączenia: zamiast sieci MockClient z funkcją [obsluga].
Override polaczenieTestowe(MockClientHandler obsluga) =>
    polaczenieProvider.overrideWithValue((
      klient: MockClient(obsluga),
      otworzKanal: (_) => throw UnimplementedError('kanał na żywo: 2.6'),
    ));

/// Odpowiedź JSON jak z prawdziwego serwera: z charset, bo bez niego
/// http.Response koduje treść jako Latin-1 (moduł 9.2 backendu).
http.Response odpowiedzJson(Object? tresc, [int status = 200]) => http.Response(
  jsonEncode(tresc),
  status,
  headers: {'content-type': 'application/json; charset=utf-8'},
);

/// Błąd w formacie Problem Details, jak z prawdziwego serwera.
http.Response odpowiedzProblem(int status, String tytul) => http.Response(
  jsonEncode({'type': 'about:blank', 'title': tytul, 'status': status}),
  status,
  headers: {'content-type': 'application/problem+json; charset=utf-8'},
);

/// Pojedynczy ekran w MaterialApp z tłumaczeniami i motywem aplikacji.
Widget ramaTestu(Widget ekran) => MaterialApp(
  theme: motyw(Brightness.light),
  localizationsDelegates: AppLocalizations.localizationsDelegates,
  supportedLocales: AppLocalizations.supportedLocales,
  home: ekran,
);
```

Typ `Override` pochodzi z `package:flutter_riverpod/misc.dart`, bo zwykły import `flutter_riverpod.dart` go nie eksportuje.

Testy repozytoriów nie potrzebują ekranu, tylko kontenera z [modułu 1.1](../01-podstawy/01-provider-i-ref.md#3-sprawdzenie-bez-widgetów-providercontainer). Pierwszy sprawdza całą drogę w dół i z powrotem: repozytorium woła `TaskboardApi`, ten wysyła żądanie pod adres z konfiguracji z nagłówkiem wersji, a JSON z odpowiedzi staje się obiektem `Project`. Drugi sprawdza zamianę `409` na `KonfliktWersji` i treść żądania `PATCH` z wersją. Trzeci dokumentuje brak `==` w modelach. Utwórz `test/dane/repozytoria_test.dart`:

```dart
// plik: test/dane/repozytoria_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:tablica/dane/repozytoria_api.dart';
import 'package:tablica/domena/model.dart';
import 'package:tablica/domena/repozytoria.dart';

import '../pomocnicze.dart';

final zadanieJson = {
  'id': 7,
  'projectId': 1,
  'title': 'Mleko',
  'done': false,
  'due': null,
  'version': 3,
  'updatedAt': '2026-12-14T10:00:00.000Z',
};

void main() {
  test('projekty z serwera jako Project ze wspólnego pakietu', () async {
    final zapytania = <http.Request>[];
    final container = ProviderContainer.test(
      overrides: [
        polaczenieTestowe((zapytanie) async {
          zapytania.add(zapytanie);
          return odpowiedzJson([
            {
              'id': 1,
              'name': 'Dom',
              'createdAt': '2026-12-14T10:00:00.000Z',
              'role': 'owner',
            },
          ]);
        }),
      ],
    );

    final repozytorium = container.read(repozytoriumProjektowProvider);
    final projekty = await repozytorium.pobierzProjekty();

    expect(projekty.single.name, 'Dom');
    expect(projekty.single.role, ProjectRole.owner);
    final zapytanie = zapytania.single;
    expect(zapytanie.url, Uri.parse('http://localhost:8080/api/projects'));
    expect(zapytanie.headers['x-app-version'], '0.1.0');
  });

  test('zmiana zadania wysyła wersję, a 409 to KonfliktWersji', () async {
    final zapytania = <http.Request>[];
    final container = ProviderContainer.test(
      overrides: [
        polaczenieTestowe((zapytanie) async {
          zapytania.add(zapytanie);
          return odpowiedzProblem(409, 'Konflikt wersji');
        }),
      ],
    );
    final zadanie = Task.fromJson(zadanieJson);

    final zmiana = container
        .read(repozytoriumZadanProvider)
        .ustawZrobione(zadanie, zrobione: true);

    await expectLater(zmiana, throwsA(isA<KonfliktWersji>()));
    expect(zapytania.single.method, 'PATCH');
    expect(zapytania.single.body, '{"done":true,"version":3}');
  });

  test('modele ze wspólnego pakietu nie mają ==', () {
    expect(Task.fromJson(zadanieJson) == Task.fromJson(zadanieJson), isFalse);
  });
}
```

```console
$ flutter test test/dane/repozytoria_test.dart
00:00 +0: loading /…/tablica/test/dane/repozytoria_test.dart
00:00 +0: projekty z serwera jako Project ze wspólnego pakietu
00:00 +1: zmiana zadania wysyła wersję, a 409 to KonfliktWersji
00:00 +2: modele ze wspólnego pakietu nie mają ==
00:00 +3: All tests passed!
```

Testy ekranu (`test/ui/ekran_serwera_test.dart`) pompują `ProviderScope` z tą samą strategią ponawiania co w `main` i z nadpisanym połączeniem. Pamiętaj o pułapce z modułu 1.5: `ProviderScope` z `overrides` stoi wprost w `tester.pumpWidget`, a nie w funkcji pomocniczej, inaczej `riverpod_lint` zgłosi `scoped_providers_should_specify_dependencies`. Dlatego `ramaTestu` zwraca samo `MaterialApp`. Najciekawszy z testów wyłącza serwer, a potem go włącza:

```dart nocheck
          polaczenieTestowe((zapytanie) async {
            zapytania++;
            if (!dziala) {
              throw http.ClientException('Connection refused', zapytanie.url);
            }
            return odpowiedzJson(info);
          }),
```

`MockClient` rzuca `ClientException` tak jak prawdziwy klient, gdy serwer nie odpowiada. Po `pumpAndSettle` ekran pokazuje „Could not connect to the server”, a licznik wynosi 3: trzy próby `TaskboardApi`, żadnej Riverpoda. Po `dziala = true` i kliknięciu „Check again” ekran pokazuje „Connected to the server”. Pozostałe testy w tym pliku sprawdzają wersję polską z adresem, błąd `426` i ponawianie bez `bezPonawiania` z sekcji 3.

```console
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 8.6s)
$ flutter test
…
00:00 +8: All tests passed!
```

Aplikacja ma teraz taki układ (bez katalogów platform i plików wygenerowanych):

```
lib/
├── dane/
│   ├── api.dart                 apiProvider, infoSerweraProvider, bezPonawiania
│   ├── konfiguracja.dart        konfiguracjaProvider
│   ├── polaczenie.dart          polaczenieProvider
│   ├── polaczenie_io.dart       desktop
│   ├── polaczenie_web.dart      przeglądarka
│   └── repozytoria_api.dart     repozytoriumProjektowProvider, repozytoriumZadanProvider
├── domena/
│   ├── model.dart               modele z taskboard_shared
│   └── repozytoria.dart         interfejsy, StronaZadan, KonfliktWersji
├── l10n/
│   ├── app_en.arb
│   └── app_pl.arb
├── ui/
│   ├── serwer/
│   │   └── ekran_serwera.dart
│   └── aplikacja.dart           AplikacjaTablicy
├── wspolne/
│   ├── motyw.dart
│   └── rama.dart
└── main.dart
test/
├── dane/
│   ├── cwiczenia_test.dart      (ćwiczenie 2)
│   └── repozytoria_test.dart
├── ui/
│   └── ekran_serwera_test.dart
└── pomocnicze.dart
```

## Ćwiczenia

### Ćwiczenie 1: Klient API bez `keepAlive` (Przewidź wynik)

W `lib/dane/api.dart` zamieniasz `@Riverpod(keepAlive: true)` przy `api` na `@riverpod` i uruchamiasz generator. Co powie `flutter analyze`? Co mogłoby się stać w działającej aplikacji, gdy w module 2.2 dojdzie logowanie, które zapisuje tokeny w `TaskboardApi`?

<details>
<summary>Odpowiedź</summary>

`riverpod_lint` zgłosi dwa ostrzeżenia, w `lib/dane/repozytoria_api.dart` przy `ref.watch(apiProvider)` w obu providerach repozytoriów:

```
warning • If a provider is declared as `keepAlive`, it can only use providers that are also declared as `keepAlive`. Either stop marking this provider as `keepAlive` or mark the used provider as `keepAlive` too • lib/dane/repozytoria_api.dart:57:30 • only_use_keep_alive_inside_keep_alive
```

Trwałe repozytorium obserwowałoby provider `autoDispose`, więc w praktyce i tak trzymałoby go przy życiu, ale tylko od chwili, gdy samo powstanie. Do tego czasu `apiProvider` znika chwilę po każdym odczycie bez słuchacza. Logowanie z modułu 2.2 czyta klienta przez `ref.read`, zapisuje w nim tokeny, a zaraz potem provider jest usuwany razem z tokenami. Kolejne żądanie dostaje nowy `TaskboardApi` bez tokenów i serwer odpowiada `401`. Sprawdzone: z `api` bez `keepAlive` test logowania z modułu 2.2 po poprawnym haśle nie widzi listy projektów.

</details>

### Ćwiczenie 2: Inny serwer w teście (Zadanie)

Napisz w `test/dane/cwiczenia_test.dart` test, który podaje inną konfigurację (adres `https://tablica.example.com`, wersja `9.9.9`) i sprawdza, że zapytanie `infoSerweraProvider` idzie pod ten adres i z tą wersją w nagłówku `x-app-version`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: test/dane/cwiczenia_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:tablica/dane/api.dart';
import 'package:tablica/dane/konfiguracja.dart';

import '../pomocnicze.dart';

void main() {
  test('ćwiczenie 2: adres i wersja z konfiguracji', () async {
    final zapytania = <http.Request>[];
    final container = ProviderContainer.test(
      overrides: [
        konfiguracjaProvider.overrideWithValue((
          adresSerwera: Uri.parse('https://tablica.example.com'),
          zaufaneCa: '',
          wersjaAplikacji: '9.9.9',
        )),
        polaczenieTestowe((zapytanie) async {
          zapytania.add(zapytanie);
          return odpowiedzJson({
            'apiVersion': 1,
            'serverTime': '2026-12-14T12:00:00.000Z',
          });
        }),
      ],
    );

    await container.read(infoSerweraProvider.future);

    expect(
      zapytania.single.url,
      Uri.parse('https://tablica.example.com/api/info'),
    );
    expect(zapytania.single.headers['x-app-version'], '9.9.9');
  });
}
```

`konfiguracjaProvider.overrideWithValue` podaje rekord zamiast wartości z `--dart-define`. `apiProvider` obserwuje konfigurację przez `ref.watch`, więc zbuduje `TaskboardApi` z nowym adresem i wersją. Połączenie też jest nadpisane, więc nadpisana konfiguracja nie dociera do `utworzPolaczenie`: pole `zaufaneCa` nie ma tu znaczenia. Kolejność nadpisań na liście nie gra roli.

</details>

### Ćwiczenie 3: Gdzie zamienić `409`? (Pytanie)

Kolega proponuje usunąć `KonfliktWersji` i sprawdzać w ekranie zadań `ApiException` ze statusem `409`, „bo tak jest krócej”. Jakie dwa argumenty przemawiają za zamianą w repozytorium?

<details>
<summary>Odpowiedź</summary>

Po pierwsze, ekran musiałby znać protokół HTTP: wiedzieć, że konflikt wersji to akurat `409`, a nie np. `412`. Ta wiedza należy do warstwy danych i powinna być w jednym miejscu, a nie w każdym ekranie, który zmienia zadania. Po drugie, w [module 2.5](05-offline.md) zadania będą zapisywane także offline i synchronizowane później. Konflikt wykryje wtedy synchronizacja, a nie odpowiedź na `PATCH`. Ekran, który łapie `KonfliktWersji`, zadziała z obiema implementacjami repozytorium; ekran, który łapie `ApiException(status: 409)`, tylko z pierwszą.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `resolution: workspace` + wpis w głównym `pubspec.yaml` | aplikacja jako członek workspace | nowa aplikacja obok serwera |
| `taskboard_shared` w zależnościach | modele, `TaskboardApi`, `Problem`, `ApiException` z pakietu serwera | zamiast własnych modeli |
| `export '…' show A, B` | jedno miejsce decyduje, co z pakietu widać | `domena/model.dart`, kolizja `Page` |
| `abstract interface class` | repozytorium jako kontrakt | gdy implementacja może się zmienić (2.5) |
| `@Riverpod(keepAlive: true)` | provider żyje tak długo jak kontener | konfiguracja, połączenie, klient API, repozytoria |
| `ref.onDispose(klient.close)` | sprzątanie przy usunięciu providera | zasoby infrastruktury |
| `ProviderScope(retry: bezPonawiania, …)` | Riverpod nie ponawia | gdy ponawia już klient API |
| `--dart-define=TASKBOARD_SERVER=…` / `--dart-define-from-file=local.json` | adres serwera i CA przy budowaniu | inny serwer, HTTPS |
| `xProvider.overrideWithValue(…)` | podmiana ogniwa łańcucha | testy |
| `MockClient((request) async => …)` | klient HTTP bez sieci | `polaczenieTestowe` |
| `CORS_ORIGINS=http://localhost:5000` + `--web-port 5000` | serwer wpuszcza aplikację webową | `flutter run -d chrome` |

## Podsumowanie

1. Aplikacja `tablica` jest członkiem workspace serwera. Korzysta z `taskboard_shared` bez kopiowania kodu: modele, klient API i błędy są te same co po stronie serwera.
2. Kod dzieli się na warstwy: `dane` zna HTTP i `TaskboardApi`, `domena` zawiera interfejsy repozytoriów i modele, `ui` ekrany. Ekrany nie importują `taskboard_shared` ani `http` wprost.
3. Modele z pakietu wspólnego nie mają `==`. Nie używaj ich jako argumentów rodzin; identyfikator wystarczy.
4. Infrastruktura to łańcuch providerów `keepAlive`: konfiguracja, połączenie, klient API, repozytoria. Każde ogniwo obserwuje poprzednie i każde można podmienić.
5. Ponawia jedno miejsce: `TaskboardApi`, który wie, co bezpiecznie powtórzyć. `ProviderScope(retry: bezPonawiania)` wyłącza ponawianie Riverpoda.
6. Testy podmieniają połączenie na `MockClient`, więc sprawdzają prawdziwy klient API i repozytoria bez serwera.
7. W przeglądarce aplikacja działa tylko z originu z listy `CORS_ORIGINS`; inaczej widzi błąd sieci bez szczegółów.
