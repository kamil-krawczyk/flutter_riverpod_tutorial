---
id: "0.2"
title: "Projekt stan krok po kroku"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Riverpod w pigułce"
---

# 0.2 Projekt `stan` krok po kroku

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Riverpod w pigułce](01-riverpod-w-pigulce.md); z tutorialu podstaw [Narzędzia i pierwszy projekt](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/00-start/02-narzedzia-i-projekt.md) (instalacja, `flutter doctor`, `material_ui`, hot reload) i [Języki od pierwszego dnia](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/04-jezyki.md)
- **Cele nauki:**
  1. Utworzyć projekt `stan` i dodać do niego pakiety tutorialu, wiedząc, do czego służy każdy z nich
  2. Odtworzyć ramę przykładów: tłumaczenia, motyw jasny i ciemny, wybór języka i motywu przy uruchomieniu
  3. Umieścić `ProviderScope` w `runApp` i wiedzieć, co się stanie bez niego
  4. Uruchomić `build_runner` jednorazowo i w trybie `watch`
  5. Uruchomić aplikację w Chrome i na desktopie oraz napisać pierwszy test z `ProviderScope`

---

W tym module przygotujesz projekt `stan`, w którym będziesz pracować przez całą część 1 tutorialu. Układ jest taki sam jak w tutorialu podstaw: każdy moduł dokłada katalog `lib/mX_Y/`, a każdy przykład ma własne `main` i uruchamiasz go osobno.

Większość kroków znasz już z modułu [Narzędzia i pierwszy projekt](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/00-start/02-narzedzia-i-projekt.md), więc tutaj idą szybciej. Nowe są trzy rzeczy: pakiety Riverpoda i generatorów kodu, `ProviderScope` na szczycie aplikacji i `build_runner`. Na końcu będziesz mieć projekt, który przechodzi analizę i test, i działa po polsku i po angielsku, w trybie jasnym i ciemnym.

## 1. Tworzymy projekt

Instalację Fluttera i `flutter doctor` opisuje tutorial podstaw. Ten tutorial zakłada Fluttera 3.50 albo nowszego. Utwórz projekt tak samo jak tam, tylko z inną nazwą:

```console
$ flutter create --empty --platforms macos,linux,web --org pl.tutorial stan
Creating project stan...
Got dependencies in `stan`.
Wrote 52 files.

All done!
You can find general documentation for Flutter at: https://docs.flutter.dev/
Detailed API documentation is available at: https://api.flutter.dev/
If you prefer video documentation, consider: https://www.youtube.com/c/flutterdev

In order to run your empty application, type:

  $ cd stan
  $ flutter run

Your empty application code is in stan/lib/main.dart.
```

Przypomnienie opcji: `--empty` daje minimalny `lib/main.dart` bez komentarzy i bez katalogu `test/`, `--platforms` ogranicza katalogi platform do macOS, Linuksa i webu, a `--org` ustala identyfikator aplikacji (`pl.tutorial.stan`). Szablon sam dodaje pakiet `material_ui` i importuje `package:material_ui/material_ui.dart`, nie przestarzały `package:flutter/material.dart`.

## 2. Pakiety

Wejdź do katalogu projektu i dodaj wszystkie pakiety części 1 jednym poleceniem. Przedrostek `dev:` oznacza zależność deweloperską:

```console
$ cd stan
$ flutter pub add flutter_riverpod intl freezed_annotation json_annotation dev:build_runner dev:freezed dev:json_serializable
Resolving dependencies...
Downloading packages...
+ _fe_analyzer_shared 111.0.0
+ analyzer 14.7.0
…
+ flutter_riverpod 3.5.0
+ freezed 4.0.3
+ freezed_annotation 3.1.0
…
  intl 0.20.3 (from transitive dependency to direct dependency)
…
+ json_annotation 4.12.0
+ json_serializable 6.15.2
…
+ riverpod 3.5.0
…
Changed 47 dependencies!
3 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
```

Lista jest skrócona (`…`). Pełna ma kilkadziesiąt linii, bo generatory kodu przyciągają sporo pakietów pośrednich, m.in. `analyzer`, `build` i `source_gen`.

Co robi każdy pakiet:

| Pakiet | Rodzaj | Do czego | Od modułu |
|---|---|---|---|
| `flutter_riverpod` | zależność | Riverpod dla Fluttera: `ProviderScope`, `ConsumerWidget`, `WidgetRef`. Eksportuje też cały rdzeń z pakietu `riverpod` (`Provider`, `Notifier`, `Ref`, `ProviderContainer`), więc importujesz tylko jego | 0.2 |
| `intl` | zależność | formaty liczb i dat oraz liczba mnoga w wygenerowanych tłumaczeniach | 0.2 |
| `freezed_annotation` | zależność | adnotacje `@freezed` dla klas niezmiennych | 1.2 |
| `json_annotation` | zależność | adnotacje dla serializacji JSON | 1.2 |
| `build_runner` | deweloperska | uruchamia generatory kodu | 0.2 |
| `freezed` | deweloperska | generator: `copyWith`, `==`, `hashCode`, `toString`, unie | 1.2 |
| `json_serializable` | deweloperska | generator: `fromJson` i `toJson` | 1.2 |

Zależności deweloperskie są potrzebne tylko podczas pracy nad kodem: generatory działają przed kompilacją i nie trafiają do zbudowanej aplikacji. Same adnotacje (`freezed_annotation`, `json_annotation`) są zwykłymi zależnościami, bo twój kod je importuje. Pakiet `riverpod` pojawił się na liście sam, jako zależność `flutter_riverpod`. Generator providerów (`riverpod_annotation`, `riverpod_generator`) dodasz dopiero w [module 1.5](../01-podstawy/05-generator.md), gdy znasz już ręczną składnię.

Linia `intl 0.20.3 (from transitive dependency to direct dependency)` mówi, że `intl` był już w projekcie, bo potrzebuje go `material_ui`. Teraz jest twoją bezpośrednią zależnością, więc możesz go importować we własnym kodzie (dlaczego to ważne, wyjaśnia tutorial podstaw).

Na koniec dopisz w sekcji `flutter:` linię `generate: true`, która każe generować klasy tłumaczeń przy `flutter pub get`, `flutter run` i hot reload:

```diff
 flutter:
   uses-material-design: true
+  generate: true
```

<details><summary>Pełny plik po zmianach: <code>pubspec.yaml</code></summary>

```yaml
name: stan
description: "A new Flutter project."
publish_to: 'none'
version: 0.1.0+1

environment:
  sdk: ^3.14.2

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^3.5.0
  freezed_annotation: ^3.1.0
  intl: ^0.20.3
  json_annotation: ^4.12.0
  material_ui: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  build_runner: ^2.17.1
  freezed: ^4.0.3
  json_serializable: ^6.15.2

flutter:
  uses-material-design: true
  generate: true
```

</details>

## 3. Tłumaczenia i rama przykładów

Ta część jest prawie taka sama jak w tutorialu podstaw, więc tylko krótko. Pełne omówienie plików ARB jest w module [Języki od pierwszego dnia](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/04-jezyki.md).

W katalogu głównym projektu utwórz `l10n.yaml`. Pliki ARB leżą w `lib/l10n/`, wzorcem jest polski plik, a `nullable-getter: false` sprawia, że `AppLocalizations.of(context)` nie zwraca `null`:

```yaml
arb-dir: lib/l10n
template-arb-file: app_pl.arb
output-localization-file: app_localizations.dart
nullable-getter: false
```

Utwórz katalog `lib/l10n/` i w nim dwa pliki. Wzorzec `lib/l10n/app_pl.arb`, z opisem przy każdym kluczu:

```json
{
  "@@locale": "pl",
  "tytulAplikacji": "Stan w Riverpodzie",
  "@tytulAplikacji": {"description": "Tytuł paska aplikacji i karty przeglądarki"},
  "startPowitanie": "Projekt gotowy. Czas na stan!",
  "@startPowitanie": {"description": "Tekst pierwszego ekranu (moduł 0.2)"}
}
```

I `lib/l10n/app_en.arb`, z tymi samymi kluczami, bez opisów:

```json
{
  "@@locale": "en",
  "tytulAplikacji": "State with Riverpod",
  "startPowitanie": "The project is ready. Time for state!"
}
```

Klucze kolejnych modułów mają przedrostek modułu (`ref…` w 1.1, `notifier…` w 1.2 i tak dalej), więc nie zderzają się ze sobą. Wygeneruj klasy:

```console
$ flutter gen-l10n
Because l10n.yaml exists, the options defined there will be used instead.
To use the command line arguments, delete the l10n.yaml file in the Flutter project.
```

W `lib/l10n/` pojawiły się `app_localizations.dart`, `app_localizations_pl.dart` i `app_localizations_en.dart`. Nie edytuj ich. Pamiętaj, że `flutter analyze` i `flutter test` same ich nie odświeżają: po zmianie ARB wykonaj `flutter gen-l10n` (albo `flutter pub get`), inaczej analizator nie zobaczy nowych kluczy.

### Motyw

Motyw jest identyczny jak w tutorialu podstaw: jeden kolor źródłowy, z którego Material 3 wylicza paletę jasną i ciemną. To jedyne miejsce w projekcie z konkretnym kolorem. Utwórz `lib/wspolne/motyw.dart`:

```dart
// plik: lib/wspolne/motyw.dart
import 'package:material_ui/material_ui.dart';

/// Kolor źródłowy: Material 3 wylicza z niego całą paletę barw.
const kolorZrodlowy = Color(0xFF3F6FB5);

/// Motyw jasny i ciemny z tego samego koloru źródłowego.
ThemeData motyw(Brightness jasnosc) => ThemeData(
  colorScheme: ColorScheme.fromSeed(
    seedColor: kolorZrodlowy,
    brightness: jasnosc,
  ),
);
```

### Rama przykładów

`AplikacjaPrzykladu` opakowuje ekran przykładu w `MaterialApp` z oboma motywami i tłumaczeniami. Różni się od wersji z tutorialu podstaw jednym szczegółem: odczyt opcji uruchomienia siedzi w dwóch **publicznych** funkcjach, a nie w prywatnych stałych.

- `jezykUruchomienia()` zwraca `Locale` z `--dart-define=JEZYK=pl|en` albo `null`, gdy opcji nie podano (wtedy decyduje system lub przeglądarka).
- `trybMotywuUruchomienia()` zamienia `--dart-define=MOTYW=jasny|ciemny` na `ThemeMode`; brak opcji to `ThemeMode.system`.

Dlaczego publiczne? W module 2.7 język i motyw staną się providerami, które użytkownik zmienia w ustawieniach, a aplikacja zbuduje własne `MaterialApp`. Wartości z `--dart-define` będą wtedy wartościami początkowymi tych providerów, więc inne pliki muszą móc je odczytać. W tutorialu podstaw moduły, które budowały własne `MaterialApp`, musiały powtarzać odczyt `String.fromEnvironment`.

`String.fromEnvironment` to stała czasu kompilacji, więc zmiana `--dart-define` wymaga nowego `flutter run`, a nie hot reload. Rozszerzenie `Tlumaczenia` daje skrót `context.l10n`. Utwórz `lib/wspolne/aplikacja.dart`:

```dart
// plik: lib/wspolne/aplikacja.dart
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import 'motyw.dart';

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

/// Wspólna rama przykładów: motyw jasny i ciemny oraz języki.
class AplikacjaPrzykladu extends StatelessWidget {
  const AplikacjaPrzykladu({super.key, required this.ekran});

  /// Ekran, który pokazuje dany przykład.
  final Widget ekran;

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
      home: ekran,
    );
  }
}

/// Skrót: context.l10n zamiast AppLocalizations.of(context).
extension Tlumaczenia on BuildContext {
  AppLocalizations get l10n => AppLocalizations.of(this);
}
```

## 4. `ProviderScope` w `runApp`

Jak wiesz z [modułu 0.1](01-riverpod-w-pigulce.md#2-provider-deklaracja-a-nie-wartość), wartości providerów żyją w `ProviderContainer`, a we Flutterze tworzy go widget `ProviderScope`. Ma on stać **nad** `MaterialApp`, na samym szczycie drzewa. Wtedy widzą go wszystkie ekrany, dialogi i trasy nawigacji, bo wszystkie są potomkami `MaterialApp`. `ProviderScope` jest `StatefulWidget`: tworzy kontener raz, przy pierwszym zbudowaniu, i trzyma go w swoim stanie przez całe życie aplikacji.

Zastąp wygenerowany `lib/main.dart`. Ekran startowy nie używa jeszcze żadnego providera, ale każdy punkt wejścia w tym tutorialu zaczyna się tak samo, od `ProviderScope` w `runApp`:

```dart
// plik: lib/main.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import 'wspolne/aplikacja.dart';

void main() {
  runApp(
    const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranStartowy())),
  );
}

class EkranStartowy extends StatelessWidget {
  const EkranStartowy({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.tytulAplikacji)),
      body: Center(child: Text(context.l10n.startPowitanie)),
    );
  }
}
```

`EkranStartowy` to zwykły `StatelessWidget`: oba teksty z `context.l10n`, styl z motywu. Gdy ekran zechce czytać providery, dziedziczy po `ConsumerWidget`. Tak będzie od modułu 1.1.

> **Pułapka:** brak `ProviderScope` nie przeszkadza w kompilacji. Błąd pojawia się dopiero wtedy, gdy pierwszy `ConsumerWidget` sięgnie po provider: `Bad state: No ProviderScope found`. W tutorialu każdy przykład ma własne `main`, więc łatwo zapomnieć o `ProviderScope` w nowym pliku. Ten sam błąd zobaczysz w teście, który pompuje widget bez `ProviderScope`.

## 5. `build_runner`

`freezed`, `json_serializable`, a od modułu 1.5 także `riverpod_generator`, to generatory kodu. Czytają twoje pliki z adnotacjami i obok nich zapisują pliki wygenerowane (`*.freezed.dart`, `*.g.dart`). Uruchamia je `build_runner`. Jak działa w środku, opisuje [tutorial generowania kodu w Darcie](https://github.com/kamil-krawczyk/dart_codegen_tutorial/blob/main/01-build-runner/01-jak-dziala-build-runner.md). Tutaj wystarczą dwa polecenia.

Pierwsze uruchomienie:

```console
$ dart run build_runner build
  compiling builders/aot
  14s compiling builders/aot
  0s freezed on 7 inputs; lib/l10n/app_localizations.dart
  1s freezed on 7 inputs: 7 no-op
  0s json_serializable on 14 inputs; lib/l10n/app_localizations.dart
  4s json_serializable on 14 inputs: 1 no-op; spent 3s analyzing; lib/l10n/app_localizations.freezed.dart
  4s json_serializable on 14 inputs: 7 skipped, 7 no-op; spent 3s analyzing
  0s source_gen:combining_builder on 14 inputs; lib/l10n/app_localizations.dart
  0s source_gen:combining_builder on 14 inputs: 7 skipped, 7 no-op
  Built with build_runner/aot in 19s; wrote 0 outputs.
```

Projekt nie ma jeszcze żadnej adnotacji, więc nic nie powstało (`wrote 0 outputs`). Warto jednak to zrobić teraz, bo pierwsze uruchomienie jest najdłuższe: `build_runner` kompiluje generatory do kodu maszynowego (`compiling builders/aot`, tu 14 s). Generatory sprawdzają wszystkie pliki Darta w `lib/` i `test/` (`7 inputs`), a pliki bez adnotacji pomijają (`no-op`). Drugie uruchomienie bez zmian w kodzie kończy się w ułamku sekundy (`Built with build_runner/aot in 0s`).

Podczas pracy wygodniej jest uruchomić generator w trybie ciągłym, w osobnym terminalu:

```console
$ dart run build_runner watch
```

`watch` robi to samo co `build`, a potem zostaje uruchomiony i generuje pliki na nowo po każdym zapisie pliku źródłowego. Kończysz go przez Ctrl+C. Pliki wygenerowane są zwykłym kodem Darta: `flutter analyze` i `flutter run` widzą je tak jak twoje własne. W tekście tutorialu ich nie pokazujemy (powstają z twoich plików), ale możesz do nich zaglądać.

## 6. Uruchamianie

Uruchom ekran startowy w Chrome. Bez `-t` Flutter uruchamia `lib/main.dart`:

```console
$ flutter run -d chrome
```

Na desktopie to samo z `-d macos` albo `-d linux`. Przykłady z kolejnych modułów uruchamiasz, podając plik z `main`:

```console
$ flutter run -d chrome -t lib/m1_1/licznik.dart
$ flutter run -d macos -t lib/m1_1/licznik.dart
```

Język i motyw wymuszasz przez `--dart-define`. Ekran startowy po angielsku w ciemnym motywie:

```console
$ flutter run -d chrome --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
```

![Ekran startowy po angielsku w ciemnym motywie: tytuł „State with Riverpod” i tekst „The project is ready. Time for state!”](img/m0_2_start_en_ciemny.png)

> **Na desktopie:** `onGenerateTitle` zmienia tylko tytuł karty przeglądarki. Okno na macOS i Linuksie nazywa się „stan” niezależnie od języka, bo tytuł pochodzi z projektu natywnego: `PRODUCT_NAME = stan` w `macos/Runner/Configs/AppInfo.xcconfig` i `gtk_window_set_title(window, "stan");` w `linux/runner/my_application.cc`.

## 7. Pierwszy test

Ostatni element szkieletu to test, który sprawdza, że rama działa w obu językach. Utwórz katalog `test/` (szablon `--empty` go nie tworzy) i w nim plik `test/start_test.dart`. Dwie rzeczy w nim są ważne na cały tutorial:

- Test pompuje dokładnie to samo drzewo co `main`, **razem z `ProviderScope`**. Każdy test zaczyna od pustego drzewa, więc jego `ProviderScope` tworzy świeży `ProviderContainer` i testy nie dzielą stanu.
- Testy widgetów domyślnie mówią po angielsku (język en-US). Test polskich tekstów ustawia język przez `tester.platformDispatcher.localesTestValue` i przywraca go w `addTearDown`. Szczegóły w [module o testach widgetów](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md).

```dart
// plik: test/start_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:stan/main.dart';
import 'package:stan/wspolne/aplikacja.dart';

void main() {
  testWidgets('ekran startowy po polsku', (tester) async {
    tester.platformDispatcher.localesTestValue = [const Locale('pl')];
    addTearDown(tester.platformDispatcher.clearLocalesTestValue);
    await tester.pumpWidget(
      const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranStartowy())),
    );
    expect(find.text('Stan w Riverpodzie'), findsOneWidget);
    expect(find.text('Projekt gotowy. Czas na stan!'), findsOneWidget);
  });

  testWidgets('ekran startowy po angielsku', (tester) async {
    await tester.pumpWidget(
      const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranStartowy())),
    );
    expect(find.text('State with Riverpod'), findsOneWidget);
    expect(find.text('The project is ready. Time for state!'), findsOneWidget);
  });
}
```

Sprawdź analizę i uruchom testy:

```console
$ flutter analyze
Analyzing stan...
No issues found! (ran in 1.3s)
$ flutter test
00:00 +0: loading /…/stan/test/start_test.dart
00:00 +0: ekran startowy po polsku
00:00 +1: ekran startowy po angielsku
00:00 +2: All tests passed!
```

Projekt ma teraz taki układ (bez katalogów platform):

```
lib/
├── l10n/
│   ├── app_en.arb
│   ├── app_pl.arb
│   ├── app_localizations.dart       wygenerowany
│   ├── app_localizations_en.dart    wygenerowany
│   └── app_localizations_pl.dart    wygenerowany
├── wspolne/
│   ├── aplikacja.dart
│   └── motyw.dart
└── main.dart
test/
└── start_test.dart
l10n.yaml
pubspec.yaml
```

## Ćwiczenia

### Ćwiczenie 1: Zapomniany `ProviderScope` (Przewidź wynik)

W `lib/main.dart` usuwasz `ProviderScope` i zostawiasz `runApp(const AplikacjaPrzykladu(ekran: EkranStartowy()));`. Czy projekt się skompiluje? Czy ekran startowy się wyświetli? Co zmieni się w module 1.1, gdy ekran zacznie dziedziczyć po `ConsumerWidget` i czytać provider?

<details>
<summary>Odpowiedź</summary>

Skompiluje się, a ekran startowy wyświetli się poprawnie, bo `EkranStartowy` nie sięga po żaden provider. `ProviderScope` jest zwykłym widgetem i nic nie wymusza jego obecności. Gdy pierwszy `ConsumerWidget` wywoła `ref.watch`, Riverpod poszuka `ProviderScope` w przodkach i rzuci `Bad state: No ProviderScope found`. Dlatego `ProviderScope` stoi w każdym `main` od początku, nawet gdy jeszcze nie jest potrzebny.

</details>

### Ćwiczenie 2: Gdzie ten pakiet? (Pytanie)

Dlaczego `freezed` jest w `dev_dependencies`, a `freezed_annotation` w `dependencies`? Co by się stało, gdyby oba były w `dev_dependencies`?

<details>
<summary>Odpowiedź</summary>

`freezed` to generator: działa tylko przy `dart run build_runner …` i jego kod nie trafia do aplikacji. `freezed_annotation` zawiera adnotację `@freezed`, którą importuje twój kod w `lib/`, więc musi być zwykłą zależnością. Zależności deweloperskie są przeznaczone dla testów i narzędzi, a nie dla kodu w `lib/`. Gdyby `freezed_annotation` był w `dev_dependencies`, analizator zgłosiłby przy imporcie w `lib/` uwagę `The imported package 'freezed_annotation' isn't a dependency of the importing package.` (reguła `depend_on_referenced_packages`).

</details>

### Ćwiczenie 3: Trzecie uruchomienie (Zadanie)

Uruchom ekran startowy na macOS (albo na Linuksie) po polsku w jasnym motywie, niezależnie od ustawień systemu. Jakie polecenie wpiszesz?

<details>
<summary>Odpowiedź</summary>

```console
$ flutter run -d macos --dart-define=JEZYK=pl --dart-define=MOTYW=jasny
```

Na Linuksie `-d linux`. Bez `-t`, bo ekran startowy jest w `lib/main.dart`. Okno nazywa się „stan”, a w pasku aplikacji jest „Stan w Riverpodzie”.

</details>

## Ściągawka

| Zadanie | Polecenie / plik |
|---|---|
| nowy projekt | `flutter create --empty --platforms macos,linux,web --org pl.tutorial stan` |
| pakiety | `flutter pub add flutter_riverpod intl freezed_annotation json_annotation dev:build_runner dev:freezed dev:json_serializable` |
| tłumaczenia | `generate: true`, `l10n.yaml`, `lib/l10n/app_pl.arb` (wzorzec) i `app_en.arb`; po zmianie ARB `flutter gen-l10n` |
| rama przykładu | `AplikacjaPrzykladu(ekran: …)` z `lib/wspolne/aplikacja.dart` |
| opcje uruchomienia w kodzie | `jezykUruchomienia()`, `trybMotywuUruchomienia()` |
| punkt wejścia | `runApp(const ProviderScope(child: AplikacjaPrzykladu(ekran: …)))` |
| generatory | `dart run build_runner build`; podczas pracy `dart run build_runner watch` |
| uruchomienie | `flutter run -d chrome\|macos\|linux [-t lib/mX_Y/plik.dart]` |
| język i motyw | `--dart-define=JEZYK=pl\|en --dart-define=MOTYW=jasny\|ciemny` |
| test z Riverpodem | `pumpWidget(const ProviderScope(child: …))`; polski: `localesTestValue` |
| kontrola | `flutter analyze` → `No issues found!`, `flutter test` |

## Podsumowanie

1. Projekt `stan` powstaje z szablonu `--empty` dla macOS, Linuksa i webu. Szablon sam dodaje `material_ui`.
2. Jedno `flutter pub add` dodaje `flutter_riverpod` (który eksportuje też rdzeń `riverpod`), `intl`, adnotacje `freezed` i `json_serializable` oraz, z przedrostkiem `dev:`, generatory i `build_runner`.
3. Tłumaczenia i motyw działają jak w tutorialu podstaw. Rama `AplikacjaPrzykladu` udostępnia publicznie `jezykUruchomienia()` i `trybMotywuUruchomienia()`, bo w module 2.7 język i motyw staną się providerami.
4. `ProviderScope` stoi w `runApp`, nad `MaterialApp`. Bez niego pierwszy odczyt providera kończy się błędem `No ProviderScope found`.
5. `dart run build_runner build` uruchamia generatory raz; pierwsze uruchomienie kompiluje je i trwa najdłużej. `watch` generuje pliki na bieżąco przy każdym zapisie.
6. Testy pompują drzewo razem z `ProviderScope`, więc każdy test ma własny stan. Test polskich tekstów ustawia język, bo domyślnie testy mówią po angielsku.
