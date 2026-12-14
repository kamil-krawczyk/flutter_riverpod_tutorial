# Stan aplikacji Fluttera z Riverpodem: desktop i web

Samouczek dla osób, które znają podstawy Fluttera (np. z [samouczka Flutter od podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/README.md)) i chcą zarządzać stanem aplikacji tak, żeby rosła bez bałaganu. Uczy **Riverpoda 3**: od pierwszego providera, przez stan niezmienny, dane asynchroniczne, rodziny i cykl życia, po generator kodu. Potem buduje prawdziwą aplikację: klienta tablicy zadań, który rozmawia z serwerem z [samouczka backendu w Darcie](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/README.md). Aplikacja ma logowanie i trwałą sesję, obsługę błędów i ponawianie, pracę bez sieci z lokalną bazą, aktualizacje na żywo przez WebSocket oraz język i motyw zmieniane w trakcie działania. Tutorial kończą testy i projekt, w którym dokańczasz klienta samodzielnie.

**Urządzenia mobilne i Windows są świadomie pominięte.** Przykłady, uwagi o platformach i zrzuty dotyczą macOS, Linuksa i przeglądarki.

Riverpod jest w tej serii jedynym narzędziem do zarządzania stanem. `setState` zostaje tylko dla stanu lokalnego jednego widgetu, np. kontrolera pola tekstowego. Obowiązują też dwie zasady z pierwszego tutorialu: **żadnych tekstów na sztywno** (wszystko z plików ARB, każdy ekran po polsku i po angielsku) i **żadnych kolorów ani stylów na sztywno** (wszystko z motywu, każdy ekran w trybie jasnym i ciemnym).

## Środowisko

- Przykłady sprawdzono na macOS (Apple Silicon) z **Flutterem 3.50.2** (Dart 3.14.2) z Homebrew: w Chrome i jako aplikację macOS. Każdy przykład ma testy, a zrzuty ekranu pochodzą z prawdziwych buildów webowych. Zrzuty z części 2 i 4 powstały przy działającym serwerze tablicy zadań.
- Wersje pakietów: `flutter_riverpod` 3.5.0, `riverpod_annotation` 4.0.8, `riverpod_generator` 4.0.10, `riverpod_lint` 3.2.0, `freezed` 4.0.3, `go_router` 18.2.0, `shared_preferences` 2.5.6, `drift` 2.36.0 z `drift_flutter` 0.3.1. Tam, gdzie Riverpod 3 zachowuje się inaczej niż opisuje jego dokumentacja albo wcześniejsza wersja, moduły podają miejsce w źródłach i test, który to pokazuje.
- Material Design jest od Fluttera 3.47 osobnym pakietem `material_ui` (`import 'package:material_ui/material_ui.dart';`), tak jak w pierwszym tutorialu.
- **Część 2 i projekt potrzebują serwera** tablicy zadań z samouczka backendu (pakiety `taskboard_shared` i `taskboard_server`). Aplikacja `tablica` powstaje jako kolejny pakiet w jego workspace i korzysta ze wspólnego pakietu z modelami, klientem API i obserwatorem kanału na żywo. Moduł 2.1 pokazuje, jak uruchomić serwer i założyć konta klientem CLI.
- Linuksa traktujemy jako pełnoprawną platformę docelową. Tam, gdzie zachowanie różni się między platformami (miejsce zapisu preferencji i bazy, przechowywanie tokenów), moduły mówią o tym w ramkach „Na desktopie”. Build linuksowy (`flutter build linux`, x86_64, wersja wydawnicza) przykładu z projektu `stan` i aplikacji `tablica` sprawdzono w kontenerze Debiana uruchomionym przez Podman. Aplikacje uruchomiono tam na wirtualnym ekranie (Xvfb): `tablica` połączyła się z serwerem uruchomionym w tym samym kontenerze, odtworzyła sesję z preferencji, pokazała projekty i zadania, otworzyła kanał WebSocket, a preferencje i bazę zapisała w `~/.local/share/pl.tutorial.tablica/`.
- Pomocnicze narzędzia (np. `jq` dla skryptu konfiguracji HTTPS) pobieramy przez `nix-shell -p …`, jeśli nie ma ich w systemie.

## Jak korzystać

1. Sprawdź instalację: `flutter --version` (wymagany Flutter 3.50 lub nowszy) i `flutter doctor`.
2. Przejdź moduł 0.2. Tworzysz w nim projekt `stan`, w którym rosną przykłady z części 1: każdy moduł ma własny katalog `lib/mX_Y/`, a każdy przykład uruchamiasz osobno:
   ```console
   $ flutter run -d chrome -t lib/m1_1/licznik.dart
   $ flutter run -d macos -t lib/m1_1/licznik.dart
   ```
   Język i motyw możesz wymusić: `--dart-define=JEZYK=en`, `--dart-define=MOTYW=ciemny`.
3. Od modułu 1.2 część plików powstaje z generatora. Po zmianie adnotacji uruchom `dart run build_runner build` (albo zostaw włączone `dart run build_runner watch`).
4. W części 2 pracujesz w jednej rosnącej aplikacji `tablica` (`taskboard/packages/tablica`). Moduły zmieniają jej pliki: nowe pokazują w całości, zmienione jako diff, a pełną wersję po zmianach w rozwijanym bloku pod nim.
5. Bloki zaczynające się od `// plik: …` zapisuj pod podaną ścieżką, a wpisy z bloków „Dopisz do `lib/l10n/app_pl.arb`” dopisuj do obu plików tłumaczeń.
6. Rób ćwiczenia, zanim zajrzysz do rozwiązań. Projekt 4.1 to w całości ćwiczenie z rozwiązaniami referencyjnymi.

### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze pojęcia, API i decyzje w jednej tabeli |
| **Pełny plik** | Długie pliki pokazujemy najpierw we fragmentach z objaśnieniem, a w całości w rozwijanym bloku pod nimi |
| blok `diff` | Zmiany w pliku znanym z wcześniejszego modułu: linie z `+` dochodzą, z `-` znikają, reszta to kontekst |
| **Pułapka** | Miejsce, w którym łatwo o błąd, zwykle znalezione podczas pisania i sprawdzania tego tutorialu, z dosłownym komunikatem |
| **Na desktopie** / **Na webie** | Różnice między platformami |
| `// plik: lib/...` | Pełny plik: zapisz go pod tą ścieżką |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny, z dosłownym komunikatem analizatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |

## Spis treści

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Riverpod w pigułce](00-start/01-riverpod-w-pigulce.md) | beginner | Problem stanu współdzielonego, mapa pojęć: provider, `ref`, kontener, rodzaje providerów; co zmienił Riverpod 3. |
| 0.2 | [Projekt stan krok po kroku](00-start/02-projekt.md) | beginner | Projekt `stan`, pakiety i ich role, tłumaczenia i motyw, `ProviderScope`, pierwsze uruchomienie `build_runner`, pierwszy test. |

### 1. Podstawy Riverpoda
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Provider i ref: watch, read, listen](01-podstawy/01-provider-i-ref.md) | beginner | `Provider`, `ConsumerWidget`, zależności między providerami, `select`, `ref.listen` i SnackBar, trzy typowe błędy. |
| 1.2 | [Notifier i niezmienny stan z freezed](01-podstawy/02-notifier-freezed.md) | beginner | `Notifier`, dlaczego mutacja w miejscu nie przebudowuje UI, `freezed` i JSON, unie wyników, providery pochodne. |
| 1.3 | [Dane asynchroniczne: FutureProvider, AsyncNotifier i AsyncValue](01-podstawy/03-async-notifier.md) | intermediate | Ładowanie, błąd i dane, odświeżanie ze starymi danymi, automatyczne ponawianie w Riverpodzie 3, `ref.mounted`. |
| 1.4 | [Rodziny i cykl życia: family, autoDispose, keepAlive](01-podstawy/04-rodziny-cykl-zycia.md) | intermediate | Providery z argumentem, sprzątanie stanu, `onDispose`/`onCancel`/`onResume`, pamięć podręczna z czasem wygaśnięcia. |
| 1.5 | [Generator providerów: @riverpod i riverpod_lint](01-podstawy/05-generator.md) | intermediate | `@riverpod` dla funkcji i klas, różnice względem zapisu ręcznego (m.in. `autoDispose` i hot reload), `riverpod_lint`. |

### 2. Aplikacja z serwerem
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Warstwy aplikacji i providery infrastruktury](02-aplikacja/01-warstwy.md) | intermediate | Aplikacja `tablica` w workspace backendu, warstwy dane/domena/UI, repozytoria jako providery, dwie warstwy ponawiania, CORS, podmiana w testach. |
| 2.2 | [Klient REST: logowanie, projekty i zadania](02-aplikacja/02-klient-rest.md) | intermediate | Konta z CLI, logowanie, lista projektów, zadania ze stronicowaniem, dodawanie i zmiany z wersją (409), testy na atrapie serwera. |
| 2.3 | [Sesja: trwałe tokeny, wygasanie i router](02-aplikacja/03-sesja.md) | intermediate | Sesja jako provider, gdzie trzymać tokeny na macOS, Linuksie i webie, odświeżanie, `go_router` z przekierowaniem zależnym od sesji. |
| 2.4 | [Błędy, ponawianie i idempotencja](02-aplikacja/04-bledy.md) | intermediate | Problem Details na teksty z ARB, 422 przy polu formularza, klucz idempotencji, 426 i ekran aktualizacji, 429. |
| 2.5 | [Praca bez sieci: lokalna baza i synchronizacja](02-aplikacja/05-offline.md) | advanced | `drift` na desktopie i w przeglądarce (Wasm), lokalna kopia zadań, kolejka zmian, synchronizacja przez dziennik zmian serwera. |
| 2.6 | [Na żywo: kanał WebSocket w providerze](02-aplikacja/06-na-zywo.md) | advanced | Obserwator kanału jako `StreamProvider`, zmiany innych użytkowników bez odświeżania, ponowne łączenie, wstrzymany ekran. |
| 2.7 | [Ustawienia: język i motyw jako providery](02-aplikacja/07-ustawienia.md) | intermediate | Zmiana w locie, zapamiętanie wyboru, tryb „jak w systemie”, wartości z uruchomienia, start bez mignięcia. |

### 3. Testy
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Testy providerów](03-testy/01-testy-providerow.md) | advanced | `ProviderContainer.test`, nadpisania i atrapy, historia stanów, czas w testach (`fake_async`), sprzątanie `autoDispose`. |
| 3.2 | [Testy widgetów ze stanem](03-testy/02-testy-widgetow.md) | advanced | `ProviderScope` w teście, start pod adresem `go_router`, język i motyw, stany ładowania i błędu, dostępność. |

### 4. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Projekt: dokończ klienta tablicy](04-projekt/01-klient-tablicy.md) | advanced | Szczegóły i edycja zadania, członkowie projektu z rolami, lista ze szczegółami na szerokim oknie, kopie per użytkownik, HTTPS i wersje wydawnicze. |
