---
id: "2.7"
title: "Ustawienia: język i motyw jako providery"
difficulty: "intermediate"
section: "02-aplikacja"
prerequisites:
  - "Na żywo: kanał WebSocket w providerze"
---

# 2.7 Ustawienia: język i motyw jako providery

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Na żywo: kanał WebSocket w providerze](06-na-zywo.md); [Sesja: trwałe tokeny, wygasanie i router](03-sesja.md) (preferencje); z tutorialu podstaw [Motyw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/01-motyw.md) i [Języki od pierwszego dnia](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/04-jezyki.md)
- **Cele nauki:**
  1. Trzymać język i tryb motywu w providerach, które czyta `MaterialApp` i zmienia dowolny ekran
  2. Zapamiętać wybór w `shared_preferences` i odróżnić „jak w systemie” od braku wyboru
  3. Wiedzieć, jak Flutter reaguje na zmianę języka i jasności systemu w czasie działania aplikacji
  4. Wczytać ustawienia przed pierwszą klatką, żeby aplikacja nie mignęła domyślnym wyglądem
  5. Formatować daty i liczby w języku, który aplikacja naprawdę wybrała

---

Od [modułu 2.1](01-warstwy.md) język i motyw tablicy ustala `--dart-define=JEZYK` i `--dart-define=MOTYW`, a bez nich system albo przeglądarka. Użytkownik nie ma na to wpływu. [Moduł 2.1 tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/01-motyw.md) zbudował przełącznik motywu na `setState` w korzeniu aplikacji i skończył dwiema wadami: wybór przepadał po zamknięciu aplikacji, a tryb i funkcję do jego zmiany trzeba było przekazywać przez wszystkie widgety po drodze do ekranu ustawień. Zapowiedział też, że stan ustawień przejmie Riverpod.

W tym module język i tryb motywu staną się providerami. `MaterialApp` je obserwuje, ekran ustawień je zmienia, a wybór trafia do preferencji, z których [moduł 2.3](03-sesja.md) czyta już sesję. Zostaje też obietnica z [modułu 0.2](../00-start/02-projekt.md): `jezykUruchomienia()` i `trybMotywuUruchomienia()` posłużą za wartości początkowe. Na koniec rozwiążesz problem, którego `setState` nie miał: preferencje czyta się asynchronicznie, a `MaterialApp` potrzebuje motywu już w pierwszej klatce.

## 1. Plan: skąd bierze się język i motyw

Każde z dwóch ustawień ma teraz trzy możliwe źródła, w kolejności ważności:

| Źródło | Język | Motyw |
|---|---|---|
| wybór użytkownika zapisany w preferencjach | `pl`, `en` albo „jak w systemie” | jasny, ciemny albo „jak w systemie” |
| `--dart-define` przy uruchomieniu, gdy nic nie zapisano | `JEZYK=pl\|en` | `MOTYW=jasny\|ciemny` |
| system albo przeglądarka, gdy nie ma żadnego z powyższych | lista języków użytkownika | jasność systemu |

Wartość `--dart-define` jest więc **wartością początkową**: obowiązuje, dopóki użytkownik czegoś nie wybierze. Dzięki temu narzędzie zrzutów ekranu i testy na żywo nadal startują w przewidywalnym języku i motywie, a wybór użytkownika i tak wygrywa.

`MaterialApp` przyjmuje oba ustawienia wprost. `themeMode` to `ThemeMode` z wartością `system` dla „jak w systemie”. `locale` to `Locale?`, gdzie `null` oznacza „wybierz z języków systemu”. Providery będą miały dokładnie te typy, a `null` w języku stanie się pełnoprawną wartością, a nie brakiem danych. Wrócimy do tego w sekcji 3, bo to źródło subtelnego błędu.

Odczyt preferencji jest asynchroniczny, tak jak odczyt sesji w module 2.3. Dlatego oba providery to `AsyncNotifier`: `build` czyta zapis i zwraca `Future`, a metoda `ustaw` zmienia stan i zapisuje wybór. Oba są `keepAlive`, bo korzeń aplikacji używa ich przez cały czas jej działania, a w sekcji 4 przekonasz się, że bez tego cały pomysł z wczytaniem na starcie by się rozsypał.

## 2. Providery ustawień

Ustawienia dotyczą interfejsu i mają własny ekran, więc trafiają obok niego, do `lib/ui/ustawienia/` (zasada z modułu 2.1: providery stanu ekranu obok ekranu, infrastruktura w `dane/`). Plik ma dwa notifiery o tej samej budowie.

### Zapis „jak w systemie”

Wybór zapisujemy jako tekst pod kluczami `ustawienia.jezyk` i `ustawienia.motyw`. Język to kod (`pl`, `en`), motyw to nazwa wartości `ThemeMode` (`light`, `dark`, `system`). Zostaje pytanie, jak zapisać wybrane „jak w systemie” dla języka. Usunięcie klucza nie wystarczy: brak zapisu oznacza „użytkownik nic nie wybrał”, a wtedy obowiązuje `--dart-define`. Aplikacja zbudowana z `JEZYK=en` po usunięciu klucza wracałaby do angielskiego, choć użytkownik wybrał język systemu. Dlatego „jak w systemie” to osobna wartość:

```dart nocheck
/// Zapisana wartość „jak w systemie”, odróżniona od braku zapisu.
const _systemowy = 'system';
```

### Odczyt

`build` czyta zapis i zamienia go na stan. `switch` obsługuje trzy przypadki: brak zapisu (wartość początkowa z `--dart-define`), zapisane „jak w systemie” (`null`) i kod języka. Wzorzec `_systemowy` to wzorzec stałej: pasuje, gdy zapis jest równy tej stałej.

```dart nocheck
  @override
  Future<Locale?> build() async {
    final zapisany = await ref.watch(preferencjeProvider).getString(klucz);
    return switch (zapisany) {
      null => jezykUruchomienia(),
      _systemowy => null,
      final kod => Locale(kod),
    };
  }
```

Motyw ma prościej, bo `ThemeMode.system` jest zwykłą wartością. `ThemeMode.values.asNameMap()` daje mapę od nazwy do wartości, a nieznana nazwa (np. zapis z innej wersji aplikacji) daje `null` i wartość początkową. `ThemeMode.values.byName` rzuciłby w takiej sytuacji `ArgumentError` i provider skończyłby w stanie błędu.

```dart nocheck
    // Nieznana nazwa (np. z innej wersji aplikacji) to brak wyboru.
    return ThemeMode.values.asNameMap()[zapisany] ?? trybMotywuUruchomienia();
```

### Zmiana

`ustaw` najpierw zmienia stan, a dopiero potem zapisuje. Interfejs reaguje od razu, a zapis na dysk (albo do `localStorage`) dzieje się za nim. Gdyby zapis się nie udał, wybór działa do końca sesji, a po ponownym uruchomieniu wraca poprzedni.

```dart nocheck
  Future<void> ustaw(Locale? jezyk) async {
    // Wynik trwającego build nadpisałby wybór: najpierw koniec wczytywania.
    await _poWczytaniu(future);
    // Potem stan: interfejs zmienia się od razu, zapis idzie za nim.
    state = AsyncData(jezyk);
```

Pierwsza linia wymaga wyjaśnienia. Co się stanie, gdy użytkownik zmieni motyw, zanim `build` skończy czytać preferencje? Test bez tej linii (provider odczytany, a zaraz potem `ustaw(ThemeMode.dark)`) kończy się tak:

```
Expected: ThemeMode:<ThemeMode.dark>
  Actual: ThemeMode:<ThemeMode.system>
```

> **Pułapka:** przypisanie `state` w trakcie wczytywania nie przerywa `build`. Riverpod nasłuchuje na `Future` z `build` i gdy ten się zakończy, ustawia jego wynik jako stan, niezależnie od tego, co przypisano w międzyczasie (`handleFuture` w `riverpod/lib/src/core/element.dart`: `futureOr.then((value) { if (!running) return; data(value); … })`; `running` zmienia tylko ponowne zbudowanie). Wybór użytkownika przepada w interfejsie, choć trafia do preferencji. Dlatego metoda, która zmienia stan wczytywany w `build`, najpierw czeka na `future`.

Samo `await future` miałoby jednak wadę: po błędzie odczytu preferencji `future` kończy się wyjątkiem, więc `ustaw` też rzuciłby wyjątek i ustawienia nie dałoby się zmienić. Funkcja pomocnicza czeka na koniec wczytywania, udanego albo nie:

```dart nocheck
/// Czeka na koniec wczytywania, także nieudanego: po błędzie odczytu
/// wybór i tak ma się dać zmienić.
Future<void> _poWczytaniu(Future<Object?> wczytanie) =>
    wczytanie.then((_) {}, onError: (Object _) {});
```

Utwórz `lib/ui/ustawienia/ustawienia.dart`:

<details><summary>Pełny plik: <code>lib/ui/ustawienia/ustawienia.dart</code> (62 linie)</summary>

```dart
// plik: lib/ui/ustawienia/ustawienia.dart
import 'package:material_ui/material_ui.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/preferencje.dart';
import '../../wspolne/rama.dart';

part 'ustawienia.g.dart';

/// Zapisana wartość „jak w systemie”, odróżniona od braku zapisu.
const _systemowy = 'system';

/// Język wybrany w ustawieniach; null: język systemu albo przeglądarki.
/// Bez zapisanego wyboru: --dart-define=JEZYK albo system.
@Riverpod(keepAlive: true)
class JezykAplikacji extends _$JezykAplikacji {
  static const klucz = 'ustawienia.jezyk';

  @override
  Future<Locale?> build() async {
    final zapisany = await ref.watch(preferencjeProvider).getString(klucz);
    return switch (zapisany) {
      null => jezykUruchomienia(),
      _systemowy => null,
      final kod => Locale(kod),
    };
  }

  Future<void> ustaw(Locale? jezyk) async {
    // Wynik trwającego build nadpisałby wybór: najpierw koniec wczytywania.
    await _poWczytaniu(future);
    // Potem stan: interfejs zmienia się od razu, zapis idzie za nim.
    state = AsyncData(jezyk);
    await ref
        .read(preferencjeProvider)
        .setString(klucz, jezyk?.languageCode ?? _systemowy);
  }
}

/// Tryb motywu wybrany w ustawieniach (system, jasny, ciemny).
/// Bez zapisanego wyboru: --dart-define=MOTYW albo system.
@Riverpod(keepAlive: true)
class TrybMotywu extends _$TrybMotywu {
  static const klucz = 'ustawienia.motyw';

  @override
  Future<ThemeMode> build() async {
    final zapisany = await ref.watch(preferencjeProvider).getString(klucz);
    // Nieznana nazwa (np. z innej wersji aplikacji) to brak wyboru.
    return ThemeMode.values.asNameMap()[zapisany] ?? trybMotywuUruchomienia();
  }

  Future<void> ustaw(ThemeMode tryb) async {
    await _poWczytaniu(future);
    state = AsyncData(tryb);
    await ref.read(preferencjeProvider).setString(klucz, tryb.name);
  }
}

/// Czeka na koniec wczytywania, także nieudanego: po błędzie odczytu
/// wybór i tak ma się dać zmienić.
Future<void> _poWczytaniu(Future<Object?> wczytanie) =>
    wczytanie.then((_) {}, onError: (Object _) {});
```

</details>

Wygeneruj providery:

```console
$ dart run build_runner build
```

Powstają `jezykAplikacjiProvider` i `trybMotywuProvider` (`AsyncNotifierProvider`, bez `autoDispose`).

## 3. `MaterialApp` z providerów

Korzeń aplikacji jest już `ConsumerWidget` (router z modułu 2.3), więc wystarczy obserwować oba providery i przekazać wartości do `MaterialApp`. Do czasu odczytu preferencji, a także po błędzie odczytu, provider nie ma wartości. Wtedy obowiązują wartości z `--dart-define`.

Dla motywu to jedna linia: `value ?? trybMotywuUruchomienia()`. Dla języka ten sam zapis byłby błędem:

```dart nocheck
    // Do czasu odczytu preferencji (i po błędzie odczytu): wartości
    // z --dart-define. null w AsyncData to wybrany „język systemu”.
    final jezyk = switch (ref.watch(jezykAplikacjiProvider)) {
      AsyncValue(:final value, hasValue: true) => value,
      _ => jezykUruchomienia(),
    };
```

> **Pułapka:** `AsyncValue<Locale?>.value` zwraca `null` w dwóch różnych sytuacjach: gdy wartości jeszcze nie ma i gdy wartością jest `null`, czyli wybrany język systemu. `ref.watch(jezykAplikacjiProvider).value ?? jezykUruchomienia()` wygląda niewinnie, ale w aplikacji zbudowanej z `JEZYK=en` zamienia wybrane „jak w systemie” z powrotem na angielski. Wzorzec `AsyncValue(:final value, hasValue: true)` z modułu 2.3 (podpowiedź `riverpod_lint` `async_value_nullable_pattern`) rozróżnia te przypadki.

Zmień `lib/ui/aplikacja.dart`:

```diff
 import '../wspolne/motyw.dart';
 import '../wspolne/rama.dart';
 import 'nawigacja/trasy.dart';
+import 'ustawienia/ustawienia.dart';
 
 /// Korzeń aplikacji: motywy, języki i router.
 class AplikacjaTablicy extends ConsumerWidget {
 …
 
   @override
   Widget build(BuildContext context, WidgetRef ref) {
+    // Do czasu odczytu preferencji (i po błędzie odczytu): wartości
+    // z --dart-define. null w AsyncData to wybrany „język systemu”.
+    final jezyk = switch (ref.watch(jezykAplikacjiProvider)) {
+      AsyncValue(:final value, hasValue: true) => value,
+      _ => jezykUruchomienia(),
+    };
+    final tryb =
+        ref.watch(trybMotywuProvider).value ?? trybMotywuUruchomienia();
     return MaterialApp.router(
       routerConfig: ref.watch(routerProvider),
       onGenerateTitle: (context) => context.l10n.tytulAplikacji,
       theme: motyw(Brightness.light),
       darkTheme: motyw(Brightness.dark),
-      themeMode: trybMotywuUruchomienia(),
+      themeMode: tryb,
       localizationsDelegates: AppLocalizations.localizationsDelegates,
       supportedLocales: AppLocalizations.supportedLocales,
-      locale: jezykUruchomienia(),
+      locale: jezyk,
       debugShowCheckedModeBanner: false,
     );
   }
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/aplikacja.dart</code> (36 linii)</summary>

```dart
// plik: lib/ui/aplikacja.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import '../wspolne/motyw.dart';
import '../wspolne/rama.dart';
import 'nawigacja/trasy.dart';
import 'ustawienia/ustawienia.dart';

/// Korzeń aplikacji: motywy, języki i router.
class AplikacjaTablicy extends ConsumerWidget {
  const AplikacjaTablicy({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Do czasu odczytu preferencji (i po błędzie odczytu): wartości
    // z --dart-define. null w AsyncData to wybrany „język systemu”.
    final jezyk = switch (ref.watch(jezykAplikacjiProvider)) {
      AsyncValue(:final value, hasValue: true) => value,
      _ => jezykUruchomienia(),
    };
    final tryb =
        ref.watch(trybMotywuProvider).value ?? trybMotywuUruchomienia();
    return MaterialApp.router(
      routerConfig: ref.watch(routerProvider),
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: tryb,
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: jezyk,
      debugShowCheckedModeBanner: false,
    );
  }
}
```

</details>

Po zmianie providera `AplikacjaTablicy` buduje się ponownie, `MaterialApp` dostaje nowe `locale` albo `themeMode` i zmienia się cała aplikacja, łącznie z ekranami pod spodem w stosie nawigacji. Motyw nie przeskakuje, tylko przenika się przez 200 ms (`themeAnimationDuration`, jak w tutorialu podstaw).

### Jak to działa: „jak w systemie” w czasie działania

Tryb „jak w systemie” to nie jednorazowy odczyt przy starcie. Gdy użytkownik zmieni język albo jasność systemu, aplikacja reaguje bez ponownego uruchomienia, i nie musisz pisać do tego ani linii kodu:

- **Język.** `MaterialApp` przekazuje `locale`, `supportedLocales` i ewentualne funkcje `localeListResolutionCallback`/`localeResolutionCallback` do `LocalizationsResolver` (`flutter/lib/src/widgets/localizations.dart`). Ten przy `locale: null` dopasowuje do `supportedLocales` listę języków platformy (`PlatformDispatcher.locales`) algorytmem z [modułu 2.4 podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/04-jezyki.md), a do tego rejestruje się jako obserwator `WidgetsBinding`. Na zdarzenie `didChangeLocales` dopasowuje język od nowa, z wywołaniem funkcji `…Callback`, jeśli je podałeś, i przebudowuje drzewo, gdy wynik się zmienił. Tablica nie podaje żadnej funkcji: domyślne dopasowanie wystarcza.
- **Wybrany język** (`locale: Locale('pl')`) przechodzi przez to samo dopasowanie, ale **tylko on**: języki systemu nie są wtedy brane pod uwagę, więc zmiana systemu nic nie zmienia. To ta sama zasada, co w pułapce z `--dart-define=JEZYK=de` w module 2.4 podstaw.
- **Motyw.** Przy `ThemeMode.system` `MaterialApp` wybiera motyw jasny albo ciemny według `MediaQuery.platformBrightnessOf(context)` (`material/app.dart`). `MediaQuery` przebudowuje zależne widgety, gdy platforma zgłosi nową jasność.

Skąd platforma wie o zmianie? W przeglądarce silnik Fluttera nasłuchuje zdarzenia `languagechange` okna i zapytania `prefers-color-scheme` (`flutter_web_sdk/lib/_engine/engine/platform_dispatcher.dart`), więc zmiana języka w ustawieniach przeglądarki albo przełączenie trybu ciemnego w systemie dociera do działającej aplikacji. Silnik macOS korzysta z systemowych powiadomień o zmianie wyglądu (`AppleInterfaceThemeChangedNotification`) i ustawień regionalnych (`NSCurrentLocaleDidChangeNotification`). Nie każda zmiana w ustawieniach systemu dociera jednak do działających programów. Gdy system jej nie zgłosi, aplikacja dostanie nowy język przy następnym uruchomieniu. Kod aplikacji jest w obu przypadkach ten sam.

W testach widgetów zdarzenia platformy udaje `tester.platformDispatcher`: `localesTestValue` i `platformBrightnessTestValue` wywołują te same powiadomienia co prawdziwy system. Test `jak w systemie: zmiana w systemie działa bez restartu` (sekcja 7) zmienia język z polskiego na angielski i jasność na ciemną w trakcie działania aplikacji.

## 4. Bez mignięcia przy starcie

Aplikacja działa, ale ma wadę widoczną przy każdym uruchomieniu. Załóżmy, że użytkownik wybrał wcześniej angielski i ciemny motyw. `runApp` buduje `AplikacjaTablicy` od razu, a odczyt preferencji dopiero się zaczyna. Pierwsza klatka powstaje więc z wartościami początkowymi: jasny motyw, język systemu. Chwilę później przychodzą zapisane wartości i aplikacja przeskakuje na ciemny motyw i angielski. Test `bez wczytania przed runApp: najpierw wygląd domyślny` pokazuje to wprost: zaraz po `pumpWidget` motyw jest jasny, a po `pumpAndSettle` ciemny.

Możliwe są trzy wyjścia:

1. **Pogodzić się z mignięciem.** Najprostsze, ale to pierwsze wrażenie użytkownika, a w ciemnym pokoju jasny błysk jest bardzo widoczny.
2. **Pokazać ekran ładowania do czasu odczytu.** Tylko że ekran ładowania też potrzebuje motywu i języka. Pusty ekran w kolorze z wartości początkowej to nadal mignięcie, tylko mniejsze.
3. **Wczytać ustawienia przed `runApp`.** Pierwsza klatka od razu ma właściwy wygląd. Kosztem jest czas odczytu przed startem, zwykle kilka milisekund, w którym aplikacja jeszcze niczego nie rysuje.

Wybieramy trzecie. Pytanie brzmi, jak wczytać provider, zanim powstanie `ProviderScope`. Odpowiedź: utworzyć kontener samemu. `ProviderScope` to w gruncie rzeczy widget, który tworzy `ProviderContainer` i udostępnia go drzewu. Gdy kontener tworzysz sam, w `main`, możesz z niego czytać jeszcze przed `runApp`, a do drzewa przekazujesz go widgetem `UncontrolledProviderScope`. `riverpod_lint` akceptuje oba widgety w `runApp` (reguła `missing_provider_scope`).

`main` robi teraz cztery rzeczy:

1. `WidgetsFlutterBinding.ensureInitialized()` łączy Darta z silnikiem Fluttera. `runApp` robi to sam, ale my korzystamy z wtyczki wcześniej. Wtyczki komunikujące się z platformą przez kanały (`MethodChannel`) bez tego rzucają `Binding has not yet been initialized.`. Akurat `shared_preferences` na platformach tej serii kanałów nie używa: na macOS woła kod systemu przez FFI (`shared_preferences_foundation` od wersji 2.6.0), na Linuksie czyta plik JSON w Darcie, a w przeglądarce `localStorage`. Aplikacja zbudowana dla macOS bez tej linii też startuje. Jedno tanie wywołanie chroni jednak przed zmianą implementacji wtyczki i przed kolejną wtyczką dodaną przed `runApp`.
2. `ProviderContainer(retry: bezPonawiania)` przejmuje ustawienie, które do tej pory miał `ProviderScope`.
3. `await kontener.read(….future)` dla obu providerów. Dlatego muszą być `keepAlive`: provider `autoDispose` odczytany przez `read`, bez słuchaczy, zostałby usunięty, zanim ktokolwiek zacząłby go obserwować, a `MaterialApp` znów czekałby na odczyt. Błąd odczytu nie blokuje startu: aplikacja ruszy z wartościami początkowymi, tak jak w sekcji 3.
4. `runApp(UncontrolledProviderScope(container: kontener, …))`. Nazwa mówi, że widget nie zarządza kontenerem: nie usunie go przy zniszczeniu (dokumentacja w `flutter_riverpod/lib/src/core/provider_scope.dart`). Tutaj kontener żyje tyle co aplikacja, więc to bez znaczenia.

Zmień `lib/main.dart`:

```diff
 
 import 'dane/api.dart';
 import 'ui/aplikacja.dart';
+import 'ui/ustawienia/ustawienia.dart';
 
-void main() {
-  runApp(const ProviderScope(retry: bezPonawiania, child: AplikacjaTablicy()));
+Future<void> main() async {
+  // Wtyczki przed runApp potrzebują połączenia z silnikiem Fluttera,
+  // które inaczej utworzyłby dopiero runApp.
+  WidgetsFlutterBinding.ensureInitialized();
+  final kontener = ProviderContainer(retry: bezPonawiania);
+  // Język i motyw wczytane przed pierwszą klatką: aplikacja nie mignie
+  // domyślnym wyglądem. Błąd odczytu nie blokuje startu.
+  try {
+    await kontener.read(jezykAplikacjiProvider.future);
+    await kontener.read(trybMotywuProvider.future);
+  } on Exception catch (blad) {
+    debugPrint('Ustawienia: $blad');
+  }
+  runApp(
+    UncontrolledProviderScope(
+      container: kontener,
+      child: const AplikacjaTablicy(),
+    ),
+  );
 }
```

<details><summary>Pełny plik po zmianach: <code>lib/main.dart</code> (27 linii)</summary>

```dart
// plik: lib/main.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import 'dane/api.dart';
import 'ui/aplikacja.dart';
import 'ui/ustawienia/ustawienia.dart';

Future<void> main() async {
  // Wtyczki przed runApp potrzebują połączenia z silnikiem Fluttera,
  // które inaczej utworzyłby dopiero runApp.
  WidgetsFlutterBinding.ensureInitialized();
  final kontener = ProviderContainer(retry: bezPonawiania);
  // Język i motyw wczytane przed pierwszą klatką: aplikacja nie mignie
  // domyślnym wyglądem. Błąd odczytu nie blokuje startu.
  try {
    await kontener.read(jezykAplikacjiProvider.future);
    await kontener.read(trybMotywuProvider.future);
  } on Exception catch (blad) {
    debugPrint('Ustawienia: $blad');
  }
  runApp(
    UncontrolledProviderScope(
      container: kontener,
      child: const AplikacjaTablicy(),
    ),
  );
}
```

</details>

Test `wczytane przed runApp: od razu zapisany wygląd` robi to samo co `main`: tworzy kontener, czeka na oba providery i dopiero wtedy pompuje aplikację. Pierwsza klatka jest od razu ciemna.

Sesji nie wczytujemy w ten sposób. Jej odczyt trwa dłużej (tokeny, e-mail), a do czasu odczytu aplikacja pokazuje ekran startu z modułu 2.3. To już nie mignięcie: ekran startu ma właściwy motyw i język, a po chwili zastępuje go właściwy ekran.

## 5. Ekran ustawień

### Trasa i przycisk na pasku

Ekran ustawień dostaje trasę `/ustawienia`. Ma być dostępny także przed zalogowaniem, żeby użytkownik mógł wybrać język, zanim zobaczy formularz logowania. Funkcja `przekierowanie` z modułu 2.3 odsyłała każdy adres spoza logowania na `/logowanie`, gdy nie ma sesji. Teraz przepuszcza `/ustawienia`, gdy stan sesji jest już znany. W czasie wczytywania sesji nadal obowiązuje ekran startu z celem w `?dalej=`, więc link do `/ustawienia` otwarty przy starcie zadziała po wczytaniu sesji.

Zmień `lib/ui/nawigacja/trasy.dart`:

```diff
 import '../logowanie/ekran_logowania.dart';
 import '../projekty/ekran_projektow.dart';
 import '../serwer/ekran_serwera.dart';
+import '../ustawienia/ekran_ustawien.dart';
 import '../zadania/ekran_zadan.dart';
 import 'ekrany.dart';
 
 …
           GoRoute(path: 'serwer', builder: (_, _) => const EkranSerwera()),
         ],
       ),
+      GoRoute(path: '/ustawienia', builder: (_, _) => const EkranUstawien()),
       GoRoute(
         path: '/projekty',
         builder: (_, _) => const EkranProjektow(),
 …
   // Dokąd użytkownik chciał trafić: zapamiętane w ?dalej= albo tutaj.
   final dalej = adres.queryParameters['dalej'] ?? (wejscie ? null : '$adres');
   final stan = sesja.hasError ? const BrakSesji() : sesja.value;
+  // Ustawienia są dostępne z sesją i bez niej (np. język przed logowaniem).
+  if (stan != null && sciezka == '/ustawienia') return null;
   return switch (stan) {
     // Sesja jeszcze się wczytuje z magazynu.
     null => sciezka == '/start' ? null : _zCelem('/start', dalej),
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/nawigacja/trasy.dart</code> (114 linii)</summary>

```dart
// plik: lib/ui/nawigacja/trasy.dart
import 'package:flutter/foundation.dart';
import 'package:go_router/go_router.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/wersja.dart';
import '../../sesja/sesja.dart';
import '../logowanie/ekran_logowania.dart';
import '../projekty/ekran_projektow.dart';
import '../serwer/ekran_serwera.dart';
import '../ustawienia/ekran_ustawien.dart';
import '../zadania/ekran_zadan.dart';
import 'ekrany.dart';

part 'trasy.g.dart';

/// Jeden router na całą aplikację. Przekierowania zależą od sesji.
@Riverpod(keepAlive: true)
GoRouter router(Ref ref) {
  // Most do go_routera: router słucha Listenable, a ten dostaje każdy
  // nowy stan sesji.
  final sesja = ValueNotifier<AsyncValue<StanSesji>>(const AsyncLoading());
  ref.listen(
    sesjaProvider,
    (_, stan) => sesja.value = stan,
    fireImmediately: true,
  );
  // Tak samo dla odrzuconej wersji aplikacji (moduł 2.4).
  final aktualizacja = ValueNotifier(false);
  ref.listen(
    wymaganaAktualizacjaProvider,
    (_, wymagana) => aktualizacja.value = wymagana,
    fireImmediately: true,
  );
  final router = GoRouter(
    refreshListenable: Listenable.merge([sesja, aktualizacja]),
    redirect: (context, state) => przekierowanie(
      sesja.value,
      state.uri,
      wymaganaAktualizacja: aktualizacja.value,
    ),
    routes: [
      GoRoute(path: '/', redirect: (_, _) => '/projekty'),
      GoRoute(path: '/start', builder: (_, _) => const EkranStartu()),
      GoRoute(
        path: '/aktualizacja',
        builder: (_, _) => const EkranAktualizacji(),
      ),
      GoRoute(
        path: '/logowanie',
        builder: (_, _) => const EkranLogowania(),
        routes: [
          GoRoute(path: 'serwer', builder: (_, _) => const EkranSerwera()),
        ],
      ),
      GoRoute(path: '/ustawienia', builder: (_, _) => const EkranUstawien()),
      GoRoute(
        path: '/projekty',
        builder: (_, _) => const EkranProjektow(),
        routes: [
          GoRoute(
            path: r':id(\d+)',
            builder: (_, state) =>
                EkranZadan(projektId: int.parse(state.pathParameters['id']!)),
          ),
        ],
      ),
    ],
    errorBuilder: (_, state) => EkranNieZnaleziono(adres: state.uri),
  );
  ref.onDispose(() {
    router.dispose();
    sesja.dispose();
    aktualizacja.dispose();
  });
  return router;
}

/// Dokąd przekierować przy danym stanie sesji; null: zostań pod [adres].
/// Odrzucona wersja aplikacji ([wymaganaAktualizacja]) wygrywa ze wszystkim.
String? przekierowanie(
  AsyncValue<StanSesji> sesja,
  Uri adres, {
  bool wymaganaAktualizacja = false,
}) {
  final sciezka = adres.path;
  if (wymaganaAktualizacja) {
    return sciezka == '/aktualizacja' ? null : '/aktualizacja';
  }
  final wejscie = sciezka == '/start' || sciezka.startsWith('/logowanie');
  // Dokąd użytkownik chciał trafić: zapamiętane w ?dalej= albo tutaj.
  final dalej = adres.queryParameters['dalej'] ?? (wejscie ? null : '$adres');
  final stan = sesja.hasError ? const BrakSesji() : sesja.value;
  // Ustawienia są dostępne z sesją i bez niej (np. język przed logowaniem).
  if (stan != null && sciezka == '/ustawienia') return null;
  return switch (stan) {
    // Sesja jeszcze się wczytuje z magazynu.
    null => sciezka == '/start' ? null : _zCelem('/start', dalej),
    Zalogowany() => wejscie ? _wewnetrzny(dalej) ?? '/projekty' : null,
    BrakSesji() || SesjaWygasla() =>
      sciezka.startsWith('/logowanie') ? null : _zCelem('/logowanie', dalej),
  };
}

String _zCelem(String sciezka, String? dalej) => Uri(
  path: sciezka,
  queryParameters: dalej == null ? null : {'dalej': dalej},
).toString();

/// Tylko adres w aplikacji: `?dalej=https://…` nie wyprowadzi nikogo na
/// zewnątrz.
String? _wewnetrzny(String? adres) =>
    adres != null && adres.startsWith('/') && !adres.startsWith('//')
    ? adres
    : null;
```

</details>

Przycisk z ikoną koła zębatego trafia na pasek ekranu logowania, projektów i zadań. Otwiera ustawienia przez `context.push`, a nie `context.go`. `go` zastępuje cały stos ekranów stosem trasy `/ustawienia`, a ta jest trasą najwyższego poziomu, więc nie byłoby strzałki powrotu. `push` kładzie ustawienia na bieżący ekran, a strzałka wraca tam, skąd użytkownik przyszedł. Adres w pasku przeglądarki zostaje przy tym bez zmian (np. `#/projekty`): `go_router` domyślnie nie pokazuje w nim tras otwartych przez `push` (`GoRouter.optionURLReflectsImperativeAPIs`, domyślnie `false`). Odświeżenie strony na ekranie ustawień wraca więc do ekranu pod nim.

Zmień `lib/ui/projekty/ekran_projektow.dart`:

```diff
             tooltip: context.l10n.odswiez,
             icon: const Icon(Icons.refresh),
             onPressed: () => ref.invalidate(projektyProvider),
+          ),
+          IconButton(
+            tooltip: context.l10n.ustawieniaTytul,
+            icon: const Icon(Icons.settings_outlined),
+            onPressed: () => context.push('/ustawienia'),
           ),
           IconButton(
             tooltip: context.l10n.projektyWyloguj,
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/projekty/ekran_projektow.dart</code> (83 linie)</summary>

```dart
// plik: lib/ui/projekty/ekran_projektow.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../../sesja/sesja.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import 'projekty.dart';

class EkranProjektow extends ConsumerWidget {
  const EkranProjektow({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final projekty = ref.watch(projektyProvider);
    final email = switch (ref.watch(sesjaProvider).value) {
      Zalogowany(:final email) => email,
      _ => '',
    };
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.projektyTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.odswiez,
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(projektyProvider),
          ),
          IconButton(
            tooltip: context.l10n.ustawieniaTytul,
            icon: const Icon(Icons.settings_outlined),
            onPressed: () => context.push('/ustawienia'),
          ),
          IconButton(
            tooltip: context.l10n.projektyWyloguj,
            icon: const Icon(Icons.logout),
            onPressed: () => ref.read(sesjaProvider.notifier).wyloguj(),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: Column(
            children: [
              ListTile(title: Text(context.l10n.projektyZalogowanoJako(email))),
              if (projekty.isLoading && projekty.hasValue)
                const LinearProgressIndicator(),
              Expanded(
                child: switch (projekty) {
                  AsyncValue(:final value?) when value.isEmpty => Center(
                    child: Text(context.l10n.projektyPusto),
                  ),
                  AsyncValue(:final value?) => ListView(
                    children: [
                      for (final projekt in value)
                        ListTile(
                          key: ValueKey(projekt.id),
                          leading: const Icon(Icons.folder_outlined),
                          title: Text(projekt.name),
                          subtitle: Text(
                            context.l10n.projektyRola(projekt.role.name),
                          ),
                          trailing: const Icon(Icons.chevron_right),
                          onTap: () => context.go('/projekty/${projekt.id}'),
                        ),
                    ],
                  ),
                  AsyncError(:final error, isLoading: false) => WidokBledu(
                    tytul: context.l10n.projektyBlad,
                    blad: error,
                    onPonow: () => ref.invalidate(projektyProvider),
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
```

</details>

Ten sam przycisk dopisz w `lib/ui/logowanie/ekran_logowania.dart`, przed przyciskiem serwera:

```diff
         title: Text(context.l10n.logowanieTytul),
         actions: [
           IconButton(
+            tooltip: context.l10n.ustawieniaTytul,
+            icon: const Icon(Icons.settings_outlined),
+            onPressed: () => context.push('/ustawienia'),
+          ),
+          IconButton(
             tooltip: context.l10n.serwerTytul,
             icon: const Icon(Icons.dns_outlined),
             onPressed: () => context.go('/logowanie/serwer'),
```

i w `lib/ui/zadania/ekran_zadan.dart`, za przyciskiem synchronizacji (tu dochodzi też import `go_router`):

```diff
 import 'package:flutter_riverpod/flutter_riverpod.dart';
+import 'package:go_router/go_router.dart';
 import 'package:material_ui/material_ui.dart';
 
 import '../../domena/model.dart';
 …
             tooltip: context.l10n.zadaniaSynchronizuj,
             icon: const Icon(Icons.sync),
             onPressed: () => ref.read(synchronizacja.notifier).synchronizuj(),
+          ),
+          IconButton(
+            tooltip: context.l10n.ustawieniaTytul,
+            icon: const Icon(Icons.settings_outlined),
+            onPressed: () => context.push('/ustawienia'),
           ),
         ],
       ),
```

### Wybór języka i motywu

Ekran ma dwa `SegmentedButton`, znane z przełącznika motywu w tutorialu podstaw. Odczytuje oba providery przez `ref.watch`, a w `onSelectionChanged` woła `ustaw` przez `ref.read`. Nie przekazujesz mu nic przez konstruktor: to cała różnica w stosunku do `setState` w korzeniu.

Typ wartości przycisku języka to `Locale?`, a pierwszy segment ma wartość `null`, czyli „jak w systemie”. Pozostałe segmenty powstają z `AppLocalizations.supportedLocales`, więc język dodany w nowym pliku ARB sam pojawi się na liście. Podpis każdego języka jest zapisany **w nim samym**: „Polski” i „English” niezależnie od bieżącego języka aplikacji, bo użytkownik, który przypadkiem przełączył aplikację na nieznany sobie język, musi rozpoznać swój. Służy do tego klucz `ustawieniaNazwaJezyka`, który każdy plik ARB tłumaczy na nazwę swojego języka, i funkcja `lookupAppLocalizations(locale)` wygenerowana przez gen-l10n. Daje ona tłumaczenia dowolnego obsługiwanego języka, niezależnie od tego, który wybrał `MaterialApp`:

```dart nocheck
                  // Każdy język podpisany w nim samym: „Polski”, „English”.
                  for (final dostepny in AppLocalizations.supportedLocales)
                    ButtonSegment(
                      value: dostepny,
                      label: Text(
                        lookupAppLocalizations(dostepny).ustawieniaNazwaJezyka,
                      ),
                    ),
```

`expandedInsets: EdgeInsets.zero` rozciąga przycisk na całą szerokość, a segmenty dostają równe części (`constraints.maxWidth / childCount` w `segmented_button.dart`). Bez tego szerokość segmentu zależy od najdłuższego podpisu, czyli od języka.

### Daty i liczby w wybranym języku

Pod przyciskami ekran pokazuje przykładową datę, godzinę i liczbę. Podpisy pochodzą z ARB, a wartości formatują `DateFormat` i `NumberFormat` z pakietu `intl`. Tutorial podstaw ([moduł 2.4](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/04-jezyki.md)) ustalił zasadę: język podajesz im zawsze jawnie, bo bez niego `intl` formatuje po angielsku, nawet w polskiej aplikacji.

Skąd wziąć ten język? Nie z providera. Przy „jak w systemie” provider ma wartość `null`, a język wybrał dopiero `MaterialApp` na podstawie systemu. Właściwe źródło to język, który `MaterialApp` naprawdę ustawił: `Localizations.localeOf(context)` albo, krócej, `context.l10n.localeName`:

```dart nocheck
    // Język, który MaterialApp naprawdę wybrał: także przy „jak w systemie”.
    final jezyk = l10n.localeName;
```

`PodgladFormatow` nie obserwuje żadnego providera, a mimo to przebudowuje się po zmianie języka: `context.l10n` to `Localizations.of`, czyli zależność od `InheritedWidget`, którą Flutter odświeża po zmianie języka. To ogólna zasada: wszystko, co zależy od języka albo motywu, czytaj z `context` pod `MaterialApp`, a nie z providerów ustawień.

Utwórz `lib/ui/ustawienia/ekran_ustawien.dart`:

<details><summary>Pełny plik: <code>lib/ui/ustawienia/ekran_ustawien.dart</code> (120 linii)</summary>

```dart
// plik: lib/ui/ustawienia/ekran_ustawien.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:intl/intl.dart';
import 'package:material_ui/material_ui.dart';

import '../../l10n/app_localizations.dart';
import '../../wspolne/rama.dart';
import 'ustawienia.dart';

/// Język i motyw: zmiana działa od razu i zostaje zapamiętana.
class EkranUstawien extends ConsumerWidget {
  const EkranUstawien({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final l10n = context.l10n;
    final naglowek = Theme.of(context).textTheme.titleMedium;
    // main() wczytał oba przed pierwszą klatką, więc wartości już są.
    final jezyk = ref.watch(jezykAplikacjiProvider).value;
    final tryb =
        ref.watch(trybMotywuProvider).value ?? trybMotywuUruchomienia();
    return Scaffold(
      appBar: AppBar(title: Text(l10n.ustawieniaTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: ListView(
            padding: const EdgeInsets.all(16),
            children: [
              Text(l10n.ustawieniaJezyk, style: naglowek),
              const SizedBox(height: 8),
              SegmentedButton<Locale?>(
                expandedInsets: EdgeInsets.zero,
                segments: [
                  ButtonSegment(
                    value: null,
                    label: Text(l10n.ustawieniaJakWSystemie),
                  ),
                  // Każdy język podpisany w nim samym: „Polski”, „English”.
                  for (final dostepny in AppLocalizations.supportedLocales)
                    ButtonSegment(
                      value: dostepny,
                      label: Text(
                        lookupAppLocalizations(dostepny).ustawieniaNazwaJezyka,
                      ),
                    ),
                ],
                selected: {jezyk},
                onSelectionChanged: (wybor) => ref
                    .read(jezykAplikacjiProvider.notifier)
                    .ustaw(wybor.single),
              ),
              const SizedBox(height: 24),
              Text(l10n.ustawieniaMotyw, style: naglowek),
              const SizedBox(height: 8),
              SegmentedButton<ThemeMode>(
                expandedInsets: EdgeInsets.zero,
                segments: [
                  ButtonSegment(
                    value: ThemeMode.system,
                    icon: const Icon(Icons.brightness_auto),
                    label: Text(l10n.ustawieniaJakWSystemie),
                  ),
                  ButtonSegment(
                    value: ThemeMode.light,
                    icon: const Icon(Icons.light_mode),
                    label: Text(l10n.ustawieniaMotywJasny),
                  ),
                  ButtonSegment(
                    value: ThemeMode.dark,
                    icon: const Icon(Icons.dark_mode),
                    label: Text(l10n.ustawieniaMotywCiemny),
                  ),
                ],
                selected: {tryb},
                onSelectionChanged: (wybor) =>
                    ref.read(trybMotywuProvider.notifier).ustaw(wybor.single),
              ),
              const SizedBox(height: 24),
              Text(l10n.ustawieniaFormaty, style: naglowek),
              const PodgladFormatow(),
            ],
          ),
        ),
      ),
    );
  }
}

/// Przykładowa data i liczba w zapisie bieżącego języka aplikacji.
class PodgladFormatow extends StatelessWidget {
  const PodgladFormatow({super.key});

  /// Ta sama chwila i liczba w każdym języku: zmienia się tylko zapis.
  static final przykladowaChwila = DateTime(2026, 12, 31, 14, 30);
  static const przykladowaLiczba = 1234567.89;

  @override
  Widget build(BuildContext context) {
    final l10n = context.l10n;
    // Język, który MaterialApp naprawdę wybrał: także przy „jak w systemie”.
    final jezyk = l10n.localeName;
    final wiersze = [
      (
        l10n.ustawieniaData,
        DateFormat.yMMMMEEEEd(jezyk).format(przykladowaChwila),
      ),
      (l10n.ustawieniaGodzina, DateFormat.jm(jezyk).format(przykladowaChwila)),
      (
        l10n.ustawieniaLiczba,
        NumberFormat.decimalPattern(jezyk).format(przykladowaLiczba),
      ),
    ];
    return Column(
      children: [
        for (final (etykieta, wartosc) in wiersze)
          ListTile(title: Text(wartosc), subtitle: Text(etykieta)),
      ],
    );
  }
}
```

</details>

### Teksty

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "ustawieniaTytul": "Ustawienia",
  "@ustawieniaTytul": {"description": "Tytuł ekranu ustawień i podpowiedź przycisku na pasku (moduł 2.7)"},
  "ustawieniaJezyk": "Język",
  "@ustawieniaJezyk": {"description": "Nagłówek wyboru języka (moduł 2.7)"},
  "ustawieniaNazwaJezyka": "Polski",
  "@ustawieniaNazwaJezyka": {"description": "Nazwa tego języka zapisana w nim samym, na przycisku wyboru języka (moduł 2.7)"},
  "ustawieniaJakWSystemie": "Jak w systemie",
  "@ustawieniaJakWSystemie": {"description": "Język albo motyw taki jak w systemie lub przeglądarce (moduł 2.7)"},
  "ustawieniaMotyw": "Motyw",
  "@ustawieniaMotyw": {"description": "Nagłówek wyboru motywu (moduł 2.7)"},
  "ustawieniaMotywJasny": "Jasny",
  "@ustawieniaMotywJasny": {"description": "Motyw jasny (moduł 2.7)"},
  "ustawieniaMotywCiemny": "Ciemny",
  "@ustawieniaMotywCiemny": {"description": "Motyw ciemny (moduł 2.7)"},
  "ustawieniaFormaty": "Daty i liczby",
  "@ustawieniaFormaty": {"description": "Nagłówek podglądu formatów daty i liczby (moduł 2.7)"},
  "ustawieniaData": "Data",
  "@ustawieniaData": {"description": "Podpis przykładowej daty (moduł 2.7)"},
  "ustawieniaGodzina": "Godzina",
  "@ustawieniaGodzina": {"description": "Podpis przykładowej godziny (moduł 2.7)"},
  "ustawieniaLiczba": "Liczba",
  "@ustawieniaLiczba": {"description": "Podpis przykładowej liczby (moduł 2.7)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "ustawieniaTytul": "Settings",
  "ustawieniaJezyk": "Language",
  "ustawieniaNazwaJezyka": "English",
  "ustawieniaJakWSystemie": "System",
  "ustawieniaMotyw": "Theme",
  "ustawieniaMotywJasny": "Light",
  "ustawieniaMotywCiemny": "Dark",
  "ustawieniaFormaty": "Dates and numbers",
  "ustawieniaData": "Date",
  "ustawieniaGodzina": "Time",
  "ustawieniaLiczba": "Number"
```

`ustawieniaNazwaJezyka` to jedyny klucz, który nie jest tłumaczeniem tego samego zdania, tylko nazwą języka pliku. `ustawieniaJakWSystemie` służy obu przyciskom. Po zmianie ARB wygeneruj tłumaczenia:

```console
$ flutter gen-l10n
```

## 6. Uruchomienie z serwerem

Uruchom serwer i aplikację w przeglądarce z wartościami początkowymi, tak jak do tej pory:

```console
$ flutter run -d chrome --web-port 5000 --dart-define=JEZYK=pl --dart-define=MOTYW=jasny
```

Zaloguj się jako Ala i kliknij koło zębate na pasku projektów. Zaznaczone są „Polski” i „Jasny”, a nie „Jak w systemie”: użytkownik niczego jeszcze nie wybrał, więc obowiązują wartości z `--dart-define`. Data, godzina i liczba mają polski zapis, z twardymi spacjami w liczbie:

![Ekran „Ustawienia” w jasnym motywie: przyciski języka „Jak w systemie”, „English”, „Polski” (zaznaczony), przyciski motywu z zaznaczonym „Jasny” oraz podgląd „czwartek, 31 grudnia 2026”, „14:30”, „1 234 567,89”](img/m2_7_ustawienia_pl_jasny.png)

Kliknij „English”, a potem „Dark”. Po każdym kliknięciu zmienia się cały ekran, bez ponownego uruchomienia:

![Ten sam ekran po angielsku w ciemnym motywie: tytuł „Settings”, zaznaczone „English” i „Dark”, podgląd „Thursday, December 31, 2026”, „2:30 PM”, „1,234,567.89”](img/m2_7_ustawienia_en_ciemny.png)

Zwróć uwagę na podpisy języków: „English” i „Polski” wyglądają tak samo na obu zrzutach. Wróć strzałką do projektów: lista też jest po angielsku i ciemna, a rola w projekcie to „owner”. Teraz odśwież stronę klawiszem F5. Aplikacja startuje od razu po angielsku i w ciemnym motywie, bez jasnego błysku, choć zbudowano ją z `JEZYK=pl` i `MOTYW=jasny`: zapisany wybór wygrywa z wartością początkową. Wybór leży w `localStorage` przeglądarki, a na desktopie w pliku preferencji (moduł 2.3).

## 7. Testy

Nowe testy są w `test/ui/ustawienia_test.dart`, a `test/ui/trasy_test.dart` dostaje przypadek dla `/ustawienia`. Testy nie potrzebują żadnego przygotowania preferencji: `test/flutter_test_config.dart` z modułu 2.3 daje każdemu testowi pusty magazyn w pamięci.

| Test | Co sprawdza |
|---|---|
| `bez zapisanego wyboru: wartości z --dart-define` | wartość początkowa to `jezykUruchomienia()` i `trybMotywuUruchomienia()` |
| `wybór przetrwa ponowne uruchomienie` | zapis w jednym kontenerze, odczyt w nowym |
| `wybór w trakcie wczytywania nie przepada` | pułapka z sekcji 2 |
| `przełączenie zmienia teksty i motyw w locie` | ekran ustawień, teksty, formaty, motyw, ekran pod spodem, zapis w preferencjach |
| `jak w systemie: zmiana w systemie działa bez restartu` | sekcja 3; wybór w ustawieniach ma pierwszeństwo przed systemem |
| `bez wczytania przed runApp: najpierw wygląd domyślny` | mignięcie z sekcji 4 |
| `wczytane przed runApp: od razu zapisany wygląd` | rozwiązanie z sekcji 4 |

„Ponowne uruchomienie” w teście to nowy `ProviderContainer`. Pierwszy kontener zapisuje wybór i znika, drugi zaczyna od zera, jak aplikacja po restarcie, ale magazyn preferencji zostaje ten sam, bo to instancja platformy ustawiona w `setUp`. Test zapisuje przy okazji „jak w systemie” dla języka, żeby sprawdzić, że zapis odróżnia się od braku wyboru:

```dart nocheck
    final pierwszy = ProviderContainer.test();
    await pierwszy.read(jezykAplikacjiProvider.notifier).ustaw(null);
    await pierwszy.read(trybMotywuProvider.notifier).ustaw(ThemeMode.dark);
    pierwszy.dispose();

    // „Restart”: nowy kontener, ten sam magazyn preferencji.
    final drugi = ProviderContainer.test();
    // Zapisane „jak w systemie” wygrywa z --dart-define=JEZYK.
    expect(await drugi.read(jezykAplikacjiProvider.future), isNull);
    expect(await drugi.read(trybMotywuProvider.future), ThemeMode.dark);
```

Test przełączania przechodzi całą drogę użytkownika: przycisk na pasku logowania, „English”, „Dark”, strzałka powrotu. Motyw sprawdza przez `Theme.of` w kontekście widgetu na ekranie. Tytuł szuka na pasku (`find.widgetWithText(AppBar, …)`), bo po angielsku „Log in” to także napis na przycisku. Polska liczba zawiera twarde spacje, więc w oczekiwanym tekście stoi ` `:

```dart nocheck
    await tester.tap(find.text('English'));
    await tester.pumpAndSettle();
    expect(tytul('Settings'), findsOneWidget);
    expect(find.text('Thursday, December 31, 2026'), findsOneWidget);
    expect(find.text('1,234,567.89'), findsOneWidget);

    await tester.tap(find.text('Dark'));
    await tester.pumpAndSettle();
    expect(jasnosc(tester, tytul('Settings')), Brightness.dark);
```

Test „jak w systemie” zmienia języki i jasność platformy w trakcie działania aplikacji. Potem pobiera kontener z drzewa przez `ProviderScope.containerOf` i ustawia wybór wprost przez notifiery, bez klikania po ekranie ustawień:

```dart nocheck
    // Użytkownik zmienia język i wygląd systemu (albo przeglądarki).
    tester.platformDispatcher.localesTestValue = [const Locale('en')];
    tester.platformDispatcher.platformBrightnessTestValue = Brightness.dark;
    addTearDown(tester.platformDispatcher.clearPlatformBrightnessTestValue);
    await tester.pumpAndSettle();
    expect(tytul('Log in'), findsOneWidget);
    expect(jasnosc(tester, tytul('Log in')), Brightness.dark);
```

<details><summary>Pełny plik: <code>test/ui/ustawienia_test.dart</code> (172 linie)</summary>

```dart
// plik: test/ui/ustawienia_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/ui/aplikacja.dart';
import 'package:tablica/ui/ustawienia/ustawienia.dart';
import 'package:tablica/wspolne/rama.dart';

import '../atrapa_serwera.dart';
import '../pomocnicze.dart';

/// Jasność motywu, który widzi widget znaleziony przez [szukany].
Brightness jasnosc(WidgetTester tester, Finder szukany) =>
    Theme.of(tester.element(szukany)).brightness;

/// Tytuł ekranu na pasku ("Log in" jest też na przycisku).
Finder tytul(String tekst) => find.widgetWithText(AppBar, tekst);

Future<void> uruchom(WidgetTester tester) async {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
  await tester.pumpWidget(
    ProviderScope(
      retry: bezPonawiania,
      overrides: [polaczenieTestowe(AtrapaSerwera().obsluz), bazaTestowa()],
      child: const AplikacjaTablicy(),
    ),
  );
  await tester.pumpAndSettle();
}

void main() {
  test('bez zapisanego wyboru: wartości z --dart-define', () async {
    final kontener = ProviderContainer.test();
    expect(
      await kontener.read(jezykAplikacjiProvider.future),
      jezykUruchomienia(),
    );
    expect(
      await kontener.read(trybMotywuProvider.future),
      trybMotywuUruchomienia(),
    );
  });

  test('wybór przetrwa ponowne uruchomienie', () async {
    final pierwszy = ProviderContainer.test();
    await pierwszy.read(jezykAplikacjiProvider.notifier).ustaw(null);
    await pierwszy.read(trybMotywuProvider.notifier).ustaw(ThemeMode.dark);
    pierwszy.dispose();

    // „Restart”: nowy kontener, ten sam magazyn preferencji.
    final drugi = ProviderContainer.test();
    // Zapisane „jak w systemie” wygrywa z --dart-define=JEZYK.
    expect(await drugi.read(jezykAplikacjiProvider.future), isNull);
    expect(await drugi.read(trybMotywuProvider.future), ThemeMode.dark);
  });

  test('wybór w trakcie wczytywania nie przepada', () async {
    final kontener = ProviderContainer.test();
    kontener.read(trybMotywuProvider); // build ruszył, jeszcze trwa
    await kontener.read(trybMotywuProvider.notifier).ustaw(ThemeMode.dark);
    expect(kontener.read(trybMotywuProvider).value, ThemeMode.dark);
  });

  testWidgets('przełączenie zmienia teksty i motyw w locie', (tester) async {
    await uruchom(tester);
    await tester.tap(find.byTooltip('Ustawienia'));
    await tester.pumpAndSettle();
    expect(find.text('Jak w systemie'), findsNWidgets(2));
    expect(find.text('czwartek, 31 grudnia 2026'), findsOneWidget);
    expect(find.text('1\u00a0234\u00a0567,89'), findsOneWidget);
    expect(jasnosc(tester, tytul('Ustawienia')), Brightness.light);

    await tester.tap(find.text('English'));
    await tester.pumpAndSettle();
    expect(tytul('Settings'), findsOneWidget);
    expect(find.text('Thursday, December 31, 2026'), findsOneWidget);
    expect(find.text('1,234,567.89'), findsOneWidget);

    await tester.tap(find.text('Dark'));
    await tester.pumpAndSettle();
    expect(jasnosc(tester, tytul('Settings')), Brightness.dark);

    // Powrót: ekran pod spodem też jest już po angielsku i ciemny.
    await tester.tap(find.byType(BackButton));
    await tester.pumpAndSettle();
    expect(jasnosc(tester, tytul('Log in')), Brightness.dark);

    final preferencje = SharedPreferencesAsync();
    expect(await preferencje.getString(JezykAplikacji.klucz), 'en');
    expect(await preferencje.getString(TrybMotywu.klucz), 'dark');
    await rozbierz(tester);
  });

  testWidgets('jak w systemie: zmiana w systemie działa bez restartu', (
    tester,
  ) async {
    await uruchom(tester);
    expect(tytul('Logowanie'), findsOneWidget);
    expect(jasnosc(tester, tytul('Logowanie')), Brightness.light);

    // Użytkownik zmienia język i wygląd systemu (albo przeglądarki).
    tester.platformDispatcher.localesTestValue = [const Locale('en')];
    tester.platformDispatcher.platformBrightnessTestValue = Brightness.dark;
    addTearDown(tester.platformDispatcher.clearPlatformBrightnessTestValue);
    await tester.pumpAndSettle();
    expect(tytul('Log in'), findsOneWidget);
    expect(jasnosc(tester, tytul('Log in')), Brightness.dark);

    // Wybór w ustawieniach ma pierwszeństwo przed systemem.
    final kontener = ProviderScope.containerOf(
      tester.element(find.byType(AplikacjaTablicy)),
    );
    await kontener
        .read(jezykAplikacjiProvider.notifier)
        .ustaw(const Locale('pl'));
    await kontener.read(trybMotywuProvider.notifier).ustaw(ThemeMode.light);
    await tester.pumpAndSettle();
    expect(tytul('Logowanie'), findsOneWidget);
    expect(jasnosc(tester, tytul('Logowanie')), Brightness.light);
    await rozbierz(tester);
  });

  group('pierwsza klatka', () {
    setUp(() async {
      // Zapis z poprzedniego uruchomienia.
      final preferencje = SharedPreferencesAsync();
      await preferencje.setString(JezykAplikacji.klucz, 'en');
      await preferencje.setString(TrybMotywu.klucz, 'dark');
    });

    testWidgets('bez wczytania przed runApp: najpierw wygląd domyślny', (
      tester,
    ) async {
      await tester.pumpWidget(
        ProviderScope(
          retry: bezPonawiania,
          overrides: [polaczenieTestowe(AtrapaSerwera().obsluz), bazaTestowa()],
          child: const AplikacjaTablicy(),
        ),
      );
      final ekran = find.byType(Scaffold);
      expect(jasnosc(tester, ekran), Brightness.light);
      await tester.pumpAndSettle();
      expect(jasnosc(tester, ekran), Brightness.dark);
      await rozbierz(tester);
    });

    testWidgets('wczytane przed runApp: od razu zapisany wygląd', (
      tester,
    ) async {
      final kontener = ProviderContainer.test(
        retry: bezPonawiania,
        overrides: [polaczenieTestowe(AtrapaSerwera().obsluz), bazaTestowa()],
      );
      // Jak w main(): czekamy na oba, zanim cokolwiek się narysuje.
      await kontener.read(jezykAplikacjiProvider.future);
      await kontener.read(trybMotywuProvider.future);
      await tester.pumpWidget(
        UncontrolledProviderScope(
          container: kontener,
          child: const AplikacjaTablicy(),
        ),
      );
      expect(jasnosc(tester, find.byType(Scaffold)), Brightness.dark);
      await tester.pumpAndSettle();
      expect(tytul('Log in'), findsOneWidget);
      await rozbierz(tester);
    });
  });
}
```

</details>

Uruchom wszystkie testy:

```console
$ flutter test -j 2
…
00:10 +57: All tests passed!
```

Testy zakładają, że `JEZYK` i `MOTYW` nie są ustawione. `flutter test --dart-define=JEZYK=en --dart-define=MOTYW=ciemny` zmienia wartości początkowe także w testach: testy providerów nadal przechodzą (porównują z `jezykUruchomienia()`), ale testy widgetów, które zakładają język i jasność systemu, nie.

## Ćwiczenia

### Ćwiczenie 1: Wartość początkowa a „jak w systemie” (Przewidź wynik)

Aplikacja zbudowana z `--dart-define=JEZYK=en` działa na komputerze z polskim systemem. Użytkownik otwiera ustawienia po raz pierwszy. Który przycisk języka jest zaznaczony? Użytkownik klika „Jak w systemie” i zamyka aplikację. W jakim języku wystartuje ta sama aplikacja następnym razem? A gdyby `ustaw(null)` usuwało klucz z preferencji zamiast zapisywać `system`?

<details>
<summary>Odpowiedź</summary>

Na początku zaznaczone jest „English”: nic nie zapisano, więc `build` zwraca `jezykUruchomienia()`, czyli `Locale('en')`. Po kliknięciu „Jak w systemie” stan to `null`, aplikacja przechodzi na polski, a w preferencjach leży `system`. Po ponownym uruchomieniu `build` czyta `system` i zwraca `null`: aplikacja startuje po polsku. Test `wybór przetrwa ponowne uruchomienie` uruchomiony z `--dart-define=JEZYK=en` przechodzi, więc sprawdza dokładnie ten przypadek.

Gdyby `ustaw(null)` usuwało klucz, po ponownym uruchomieniu `build` nie znalazłby zapisu i wróciłby do `jezykUruchomienia()`: aplikacja wystartowałaby po angielsku, choć użytkownik wybrał język systemu. Dlatego „jak w systemie” ma własną zapisaną wartość (sekcja 2).

</details>

### Ćwiczenie 2: Podgląd w złym języku (Znajdź błąd)

Ktoś uprościł podgląd formatów i bierze język z providera, który i tak obserwuje cały ekran:

```dart nocheck
    final jezyk = ref.watch(jezykAplikacjiProvider).value?.languageCode;
    return Text(DateFormat.yMMMMEEEEd(jezyk).format(DateTime(2026, 12, 31)));
```

Po wybraniu „Polski” i „English” wszystko działa. Kiedy podgląd się myli i co pokazuje?

<details>
<summary>Odpowiedź</summary>

Przy „jak w systemie”. Provider ma wtedy wartość `null`, więc `DateFormat` dostaje `null` jako język i formatuje według `Intl.defaultLocale`, którego Flutter nie ustawia. Wynik jest angielski: „Thursday, December 31, 2026”, choć cała aplikacja na polskim systemie jest po polsku. Test `moduł 2.7, ćwiczenie 2` w `test/ui/cwiczenia_test.dart` pokazuje to na widgecie `ZlyPodglad`. Provider mówi, co użytkownik **wybrał**, a nie, w jakim języku aplikacja **działa**. Język do formatowania bierz z `context.l10n.localeName` albo `Localizations.localeOf(context)`.

</details>

### Ćwiczenie 3: Przywróć ustawienia domyślne (Zadanie)

Dodaj do `TrybMotywu` metodę `przywroc()`, po której aplikacja zachowuje się tak, jakby użytkownik nigdy nie wybierał motywu: wraca wartość z `--dart-define`, a po ponownym uruchomieniu też. Nie powtarzaj logiki z `build`.

<details>
<summary>Odpowiedź</summary>

Brak wyboru to brak klucza w preferencjach, a „wartość jak przy braku wyboru” wylicza już `build`. Wystarczy usunąć klucz i kazać providerowi zbudować się od nowa:

```dart nocheck
  Future<void> przywroc() async {
    await ref.read(preferencjeProvider).remove(TrybMotywu.klucz);
    ref.invalidateSelf();
  }
```

`ref.invalidateSelf()` oznacza provider jako nieaktualny. Ponieważ `AplikacjaTablicy` go obserwuje, Riverpod od razu uruchamia `build`, a ten nie znajduje zapisu i zwraca `trybMotywuUruchomienia()`. W czasie odczytu stan to `AsyncData` z `isLoading: true` i poprzednią wartością (moduł 1.3), więc `MaterialApp` do końca odczytu zachowuje dotychczasowy motyw.

Rozwiązanie jest w `test/ui/cwiczenia_test.dart` jako podklasa `TrybMotywuZPrzywracaniem`, podstawiona przez `trybMotywuProvider.overrideWith`. Test `moduł 2.7, ćwiczenie 3` ustawia ciemny motyw, przywraca domyślny i sprawdza, że wartość to `trybMotywuUruchomienia()`, a klucza w preferencjach nie ma.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `@Riverpod(keepAlive: true)` + `Future<T> build()` z preferencji | ustawienie wczytywane na starcie | język, motyw |
| `Locale?` z `null` | „jak w systemie” jako wartość | `MaterialApp.locale` |
| osobna zapisana wartość `system` | odróżnia wybrane „jak w systemie” od braku wyboru | wartość początkowa z `--dart-define` |
| `ThemeMode.values.asNameMap()[nazwa]` | nazwa → wartość, nieznana → `null` | odczyt enuma z zapisu |
| `await _poWczytaniu(future)` przed `state =` | wynik `build` nie nadpisze wyboru | metody notifiera z `build` asynchronicznym |
| `AsyncValue(:final value, hasValue: true)` | dane obecne, także `null` | `AsyncValue<T?>` z wartością zapasową |
| `MaterialApp(locale: null)` | języki systemu, ponowne dopasowanie po `didChangeLocales` | „jak w systemie” |
| `ThemeMode.system` | `MediaQuery.platformBrightnessOf` | „jak w systemie” |
| `WidgetsFlutterBinding.ensureInitialized()` | łączy Darta z silnikiem przed `runApp` | wtyczki w `main` |
| `ProviderContainer` + `await read(p.future)` | wczytanie providera przed pierwszą klatką | bez mignięcia przy starcie |
| `UncontrolledProviderScope(container: …)` | własny kontener w drzewie, nieusuwany przez widget | kontener z `main` |
| `context.push('/ustawienia')` | ekran na stosie, ze strzałką powrotu | ekran otwierany z kilku miejsc |
| `lookupAppLocalizations(locale)` | tłumaczenia wskazanego języka | nazwa języka w nim samym |
| `SegmentedButton(expandedInsets: EdgeInsets.zero)` | pełna szerokość, równe segmenty | podpisy różnej długości |
| `DateFormat.x(context.l10n.localeName)` | format w języku, który wybrał `MaterialApp` | daty i liczby poza ARB |
| `tester.platformDispatcher.localesTestValue`, `platformBrightnessTestValue` | udawana zmiana języka i jasności systemu | testy „jak w systemie” |
| `ProviderScope.containerOf(context)` | kontener z drzewa widgetów | test, który zmienia providery wprost |

## Podsumowanie

1. Język i tryb motywu to dwa `AsyncNotifier` z `keepAlive`. `build` czyta wybór z preferencji, a bez zapisu zwraca wartość z `--dart-define` (`jezykUruchomienia()`, `trybMotywuUruchomienia()`), co spełnia obietnicę z modułu 0.2.
2. „Jak w systemie” ma własną zapisaną wartość, bo brak zapisu oznacza wartość początkową. W stanie to `null` dla języka i `ThemeMode.system` dla motywu, czyli dokładnie to, co przyjmuje `MaterialApp`.
3. `ustaw` czeka na koniec `build`, zmienia stan i dopiero potem zapisuje. Stan przypisany w trakcie wczytywania nadpisałby wynik `build`.
4. `AplikacjaTablicy` obserwuje oba providery i przekazuje je `MaterialApp`. Zmiana działa od razu w całej aplikacji. Przy „jak w systemie” Flutter sam reaguje na zmianę języka i jasności systemu albo przeglądarki.
5. `main` wczytuje oba providery we własnym `ProviderContainer` i przekazuje go przez `UncontrolledProviderScope`. Pierwsza klatka ma od razu zapisany wygląd, bez mignięcia.
6. Ekran ustawień pod `/ustawienia` jest dostępny z paska logowania, projektów i zadań, także bez sesji. Daty i liczby formatuje w języku z `context.l10n.localeName`, a nie z providera.
7. Testy sprawdzają przełączanie w locie, „restart” w nowym kontenerze, zmiany systemu i pierwszą klatkę z wczytaniem przed `runApp` i bez niego.
