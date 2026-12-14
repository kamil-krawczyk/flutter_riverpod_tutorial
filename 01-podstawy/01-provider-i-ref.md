---
id: "1.1"
title: "Provider i ref: watch, read, listen"
difficulty: "beginner"
section: "01-podstawy"
prerequisites:
  - "Riverpod w pigułce"
  - "Projekt stan krok po kroku"
---

# 1.1 Provider i ref: `watch`, `read`, `listen`

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Riverpod w pigułce](../00-start/01-riverpod-w-pigulce.md), [Projekt stan krok po kroku](../00-start/02-projekt.md); z tutorialu podstaw [Stan widgetu: StatefulWidget, setState i klucze](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/01-widgety/04-stan-widgetu.md) i [Navigator i dialogi](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/01-navigator-dialogi.md) (`SnackBar`)
- **Cele nauki:**
  1. Deklarować `Provider` i czytać go w `ConsumerWidget` przez `ref.watch`
  2. Trzymać prosty stan zmienny w `Notifier` i zmieniać go z obsługi zdarzeń przez `ref.read(….notifier)`
  3. Budować providery zależne od innych providerów i sprawdzać je w teście z `ProviderContainer`
  4. Wywoływać efekty uboczne (SnackBar) przez `ref.listen`
  5. Ograniczać przebudowy przez `Consumer`, `select` i podział na mniejsze widgety; łączyć stan lokalny i wspólny w `ConsumerStatefulWidget`
  6. Rozpoznawać trzy typowe błędy: `ref.read` w `build`, `ref.watch` i `ref.listen` w obsłudze zdarzeń

---

W tym module zbudujesz pierwszy ekran ze stanem w Riverpodzie: licznik zadań zrobionych dziś. Masz dzienny cel (5 zadań), przycisk „Zrobione!”, który zwiększa licznik, przycisk „Cofnij” i pasek postępu. Po osiągnięciu celu pojawia się SnackBar z gratulacjami. Licznik to stan wspólny: mogłyby go czytać inne ekrany, więc nie trzymasz go w `setState`, tylko w providerze.

Przykład rośnie w czterech krokach. Najpierw sam cel w zwykłym `Provider`. Potem licznik i wartości od niego zależne, sprawdzone testem bez żadnego widgetu. Potem pełny ekran z `watch`, `read` i `listen`. Na końcu ten sam ekran podzielony tak, żeby kliknięcie przebudowywało tylko to, co musi.

## 1. Pierwszy provider i `ConsumerWidget`

Zacznij od tekstów całego modułu. Dzienny cel ma polską liczbę mnogą („1 zadanie”, „3 zadania”, „5 zadań”), a procent postępu formatuje `intl` (`percentPattern`). Dopisz do `lib/l10n/app_pl.arb`:

```json
  "refTytul": "Dzisiejsze zadania",
  "@refTytul": {"description": "Tytuł paska aplikacji w przykładach modułu 1.1"},
  "refCel": "Cel na dziś: {cel, plural, =0{brak zadań} one{1 zadanie} few{{cel} zadania} many{{cel} zadań} other{{cel} zadania}}",
  "@refCel": {"description": "Dzienny cel: liczba zadań do zrobienia (moduł 1.1)", "placeholders": {"cel": {"type": "int"}}},
  "refPostep": "Zrobione: {zrobione} z {cel}",
  "@refPostep": {"description": "Licznik zrobionych zadań względem celu (moduł 1.1)", "placeholders": {"zrobione": {"type": "int"}, "cel": {"type": "int"}}},
  "refProcent": "Zrobione: {postep}",
  "@refProcent": {"description": "Postęp jako procent celu (moduł 1.1)", "placeholders": {"postep": {"type": "double", "format": "percentPattern"}}},
  "refDodaj": "Zrobione!",
  "@refDodaj": {"description": "Przycisk: zaliczam kolejne zadanie (moduł 1.1)"},
  "refCofnij": "Cofnij",
  "@refCofnij": {"description": "Przycisk: odejmuję ostatnio zaliczone zadanie (moduł 1.1)"},
  "refPokazProcenty": "Pokaż procenty",
  "@refPokazProcenty": {"description": "Przełącznik sposobu pokazywania postępu (moduł 1.1)"},
  "refCelOsiagniety": "Cel osiągnięty. Brawo!",
  "@refCelOsiagniety": {"description": "SnackBar po osiągnięciu dziennego celu (moduł 1.1)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "refTytul": "Today's tasks",
  "refCel": "Today's goal: {cel, plural, =0{no tasks} one{1 task} other{{cel} tasks}}",
  "refPostep": "Done: {zrobione} of {cel}",
  "refProcent": "Done: {postep}",
  "refDodaj": "Done!",
  "refCofnij": "Undo",
  "refPokazProcenty": "Show percentages",
  "refCelOsiagniety": "Goal reached. Well done!"
```

Pamiętaj o przecinku po poprzednim wpisie i o `flutter gen-l10n` po zapisaniu obu plików.

Pierwszy provider przechowuje dzienny cel. Na razie to stała, ale już jako provider: każdy widget i każdy inny provider może po nią sięgnąć, a test może ją podmienić. Deklaracja to jedna linia: `Provider<int>` z funkcją, która dostaje `ref` i zwraca wartość. Konwencja nazw w Riverpodzie to przyrostek `Provider` (`celProvider`), żeby w kodzie od razu było widać, że to deklaracja, a nie sama wartość.

Ekran, który chce czytać providery, dziedziczy po `ConsumerWidget` zamiast `StatelessWidget`. Różnica jest jedna: `build` dostaje drugi parametr, `WidgetRef ref`. Przez `ref.watch(celProvider)` ekran odczytuje cel i zapisuje się jako jego obserwator. Utwórz `lib/m1_1/cel.dart`:

```dart
// plik: lib/m1_1/cel.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';

/// Ile zadań chcesz dziś zrobić. Na razie wartość stała.
final celProvider = Provider<int>((ref) => 5);

void main() {
  runApp(const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranCelu())));
}

class EkranCelu extends ConsumerWidget {
  const EkranCelu({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final cel = ref.watch(celProvider);
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.refTytul)),
      body: Center(
        child: Text(
          context.l10n.refCel(cel),
          style: Theme.of(context).textTheme.headlineMedium,
        ),
      ),
    );
  }
}
```

Uruchom:

```console
$ flutter run -d chrome -t lib/m1_1/cel.dart
```

Na środku ekranu zobaczysz „Cel na dziś: 5 zadań”, a po angielsku (`--dart-define=JEZYK=en`) „Today's goal: 5 tasks”.

### Jak to działa

`ProviderScope` w `main` utworzył pusty `ProviderContainer`. Przy pierwszym `build` ekranu `ref.watch(celProvider)` zapytał kontener o wartość. Kontener jej nie miał, więc wywołał funkcję z deklaracji (`(ref) => 5`), zapamiętał wynik i zapisał `EkranCelu` jako obserwatora. Kolejne odczyty, z dowolnego miejsca aplikacji, dostają tę samą zapamiętaną wartość bez ponownego wywołania funkcji. Gdyby wartość providera się zmieniła, kontener oznaczyłby `EkranCelu` do przebudowy, tak jak robi to `setState`.

`celProvider` jest zmienną najwyższego poziomu, ale sama liczba 5 żyje w kontenerze. Dlatego w teście albo w innej aplikacji możesz dać mu inną wartość bez zmiany deklaracji. Zrobisz to w ćwiczeniu 1.

> **Pułapka:** w pliku `cel.dart` łatwo zapomnieć o `ProviderScope` i napisać `runApp(const AplikacjaPrzykladu(ekran: EkranCelu()))`. Kod się skompiluje, ale pierwszy `ref.watch` rzuci `Bad state: No ProviderScope found` i zamiast ekranu zobaczysz błąd. Każdy przykład tego tutorialu ma `ProviderScope` we własnym `main`.

## 2. Stan zmienny: minimalny `Notifier`

Cel się nie zmienia, ale licznik zadań tak. Do stanu, który zmienia użytkownik, służy `Notifier`: klasa, która trzyma stan i ma metody do jego zmiany. W tym module wystarczy jego najprostsza postać. [Moduł 1.2](02-notifier-freezed.md) omawia go dokładnie, na liście zadań.

Notifier dla licznika ma trzy elementy:

- **`build()`** zwraca stan początkowy, tu `0`. Riverpod wywołuje go przy pierwszym odczycie providera, tak jak funkcję w `Provider`.
- **`state`** to bieżąca wartość. Przypisanie do niego (`state++`, `state--`) ustawia nowy stan i powiadamia obserwatorów, jeśli nowa wartość jest różna od starej.
- **metody** (`dodaj`, `cofnij`) to jedyne drogi zmiany stanu. Widget nie ustawia licznika na dowolną liczbę, tylko prosi notifier o konkretną operację. Dzięki temu reguła „licznik nie schodzi poniżej zera” jest w jednym miejscu.

Provider dla notifiera deklaruje się przez `NotifierProvider<Zrobione, int>(Zrobione.new)`. Pierwszy parametr typu to klasa notifiera, drugi to typ stanu, a `Zrobione.new` to konstruktor, którym Riverpod utworzy notifier. `ref.watch(zrobioneProvider)` zwraca stan (`int`), a `ref.read(zrobioneProvider.notifier)` sam obiekt notifiera, na którym wywołujesz metody.

W tym samym pliku są dwa providery **zależne**. `postepProvider` wylicza postęp od 0 do 1 z licznika i celu. Czyta je przez `ref.watch`, więc przelicza się sam, gdy zmieni się którykolwiek z nich. `celOsiagnietyProvider` odpowiada na pytanie „czy cel osiągnięty”. Linia z `debugPrint` w `postepProvider` jest tylko po to, żeby zobaczyć, kiedy provider naprawdę liczy. Utwórz `lib/m1_1/postep.dart`:

```dart
// plik: lib/m1_1/postep.dart
import 'package:flutter/foundation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'cel.dart';

/// Licznik zadań zrobionych dziś. Stan to jedna liczba całkowita.
class Zrobione extends Notifier<int> {
  @override
  int build() => 0;

  void dodaj() => state++;

  void cofnij() {
    if (state > 0) state--;
  }
}

final zrobioneProvider = NotifierProvider<Zrobione, int>(Zrobione.new);

/// Postęp od 0 do 1, wyliczany z dwóch innych providerów.
final postepProvider = Provider<double>((ref) {
  final zrobione = ref.watch(zrobioneProvider);
  final cel = ref.watch(celProvider);
  debugPrint('postepProvider: liczę dla $zrobione z $cel');
  if (cel == 0) return 1;
  return (zrobione / cel).clamp(0.0, 1.0);
});

/// Czy cel jest osiągnięty. Też wyliczany, ale typu bool.
final celOsiagnietyProvider = Provider<bool>((ref) {
  return ref.watch(zrobioneProvider) >= ref.watch(celProvider);
});
```

Przy celu 0 postęp to 1 (nie ma czego robić), a `clamp(0.0, 1.0)` przycina wynik, gdy zrobisz więcej zadań, niż planowałeś. Pasek postępu (`LinearProgressIndicator`) przyjmuje tylko wartości od 0 do 1.

## 3. Sprawdzenie bez widgetów: `ProviderContainer`

Providery nie zależą od widgetów, więc można je sprawdzić zwykłym testem jednostkowym, bez `testWidgets` i bez pompowania drzewa. Zamiast `ProviderScope` tworzysz kontener sam, przez `ProviderContainer.test()`. Ta wersja konstruktora sama zamyka kontener po teście (rejestruje `dispose` przez `addTearDown`). W kontenerze używasz tych samych metod co w widgecie: `container.read(…)`, `container.read(….notifier).dodaj()`.

Trzeci test pokazuje **nadpisanie**: `celProvider.overrideWithValue(2)` każe kontenerowi zwracać 2 zamiast wyniku funkcji z deklaracji. Testy jednostkowe nie mają interfejsu, więc nie potrzebują tłumaczeń ani ustawiania języka. Utwórz `test/m1_1/postep_test.dart`:

```dart
// plik: test/m1_1/postep_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_1/cel.dart';
import 'package:stan/m1_1/postep.dart';

void main() {
  test('postęp rośnie razem z licznikiem', () {
    final container = ProviderContainer.test();
    expect(container.read(postepProvider), 0);

    container.read(zrobioneProvider.notifier).dodaj();
    container.read(zrobioneProvider.notifier).dodaj();

    expect(container.read(zrobioneProvider), 2);
    expect(container.read(postepProvider), 0.4);
    expect(container.read(celOsiagnietyProvider), isFalse);
  });

  test('cofnij nie schodzi poniżej zera', () {
    final container = ProviderContainer.test();
    container.read(zrobioneProvider.notifier).cofnij();
    expect(container.read(zrobioneProvider), 0);
  });

  test('inny cel przez nadpisanie', () {
    final container = ProviderContainer.test(
      overrides: [celProvider.overrideWithValue(2)],
    );
    for (var i = 0; i < 3; i++) {
      container.read(zrobioneProvider.notifier).dodaj();
    }
    expect(container.read(zrobioneProvider), 3);
    expect(container.read(postepProvider), 1.0);
    expect(container.read(celOsiagnietyProvider), isTrue);
  });
}
```

Uruchom tylko ten plik:

```console
$ flutter test test/m1_1/postep_test.dart
00:00 +0: loading /…/stan/test/m1_1/postep_test.dart
00:00 +0: postęp rośnie razem z licznikiem
postepProvider: liczę dla 0 z 5
postepProvider: liczę dla 2 z 5
00:00 +1: cofnij nie schodzi poniżej zera
00:00 +2: inny cel przez nadpisanie
postepProvider: liczę dla 3 z 2
00:00 +3: All tests passed!
```

### Jak to działa: providery liczą leniwie

Przyjrzyj się wypisanym liniom. W pierwszym teście licznik zmienił się dwa razy (0 → 1 → 2), a `postepProvider` policzył się tylko dwa razy: przy pierwszym odczycie (`0 z 5`) i przy drugim (`2 z 5`). Wartości `1 z 5` nie liczył nikt. Po zmianie licznika kontener tylko oznaczył `postepProvider` jako nieaktualny, a przeliczył go dopiero wtedy, gdy ktoś poprosił o wartość. W drugim teście postęp nie policzył się ani razu, bo nikt go nie czytał. Leniwość ma znaczenie, gdy provider wykonuje coś kosztownego, np. pobiera dane z sieci: robi to tylko wtedy, gdy wynik jest komuś potrzebny.

## 4. Ekran licznika: `watch` w `build`, `read` w zdarzeniach

Teraz ekran. `EkranLicznika` to `ConsumerWidget`, który pokazuje „Zrobione: 3 z 5”, pasek postępu i dwa przyciski. Plik ma ponad 70 linii, więc najpierw omówimy dwa ważne fragmenty, a pełny plik jest na końcu sekcji.

> **Jak czytać kod.** Fragmenty bez ścieżki w pierwszej linii (`// plik: …`) pochodzą z pełnego pliku, który jest pokazany w całości pod nimi. Nie przepisuj ich osobno, tylko zapisz pełny plik.

Na początku `build` ekran odczytuje trzy wartości przez `ref.watch`. Każde wywołanie zapisuje ekran jako obserwatora danego providera, więc ekran przebuduje się, gdy zmieni się którakolwiek z nich:

```dart nocheck
    final zrobione = ref.watch(zrobioneProvider);
    final cel = ref.watch(celProvider);
    final postep = ref.watch(postepProvider);
```

Przyciski zmieniają licznik. W `onPressed` używasz `ref.read`, a nie `ref.watch`: chcesz tylko jednorazowo dostać notifier i wywołać na nim metodę w chwili kliknięcia, a nie obserwować czegokolwiek. `zrobioneProvider.notifier` to osobny „widok” providera, który zwraca obiekt `Zrobione` zamiast liczby. Przycisk „Cofnij” jest wyłączony (`onPressed: null`), gdy licznik wynosi 0:

```dart nocheck
                  OutlinedButton.icon(
                    // Zdarzenie: ref.read, bo nie chcemy nasłuchiwać.
                    onPressed: zrobione > 0
                        ? () => ref.read(zrobioneProvider.notifier).cofnij()
                        : null,
                    icon: const Icon(Icons.undo),
                    label: Text(context.l10n.refCofnij),
                  ),
                  const SizedBox(width: 16),
                  FilledButton.icon(
                    onPressed: () =>
                        ref.read(zrobioneProvider.notifier).dodaj(),
```

Zwróć uwagę, czego tu nie ma: `setState`. Kliknięcie zmienia stan w notifierze, notifier powiadamia kontener, a kontener oznacza do przebudowy ekran, bo ten obserwuje licznik przez `ref.watch`. Ekran nie musi wiedzieć, kto i gdzie zmienił licznik.

Na początku `build` jest jeszcze `ref.listen`, omówiony w następnej sekcji. Utwórz `lib/m1_1/licznik.dart`:

<details><summary>Pełny plik: <code>lib/m1_1/licznik.dart</code> (74 linie)</summary>

```dart
// plik: lib/m1_1/licznik.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'cel.dart';
import 'postep.dart';

void main() {
  runApp(
    const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranLicznika())),
  );
}

class EkranLicznika extends ConsumerWidget {
  const EkranLicznika({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Efekt uboczny: SnackBar w chwili osiągnięcia celu.
    ref.listen(celOsiagnietyProvider, (poprzednio, osiagniety) {
      if (osiagniety) {
        ScaffoldMessenger.of(
          context,
        ).showSnackBar(SnackBar(content: Text(context.l10n.refCelOsiagniety)));
      }
    });

    // Wartości do wyświetlenia: ekran przebuduje się, gdy któraś się zmieni.
    final zrobione = ref.watch(zrobioneProvider);
    final cel = ref.watch(celProvider);
    final postep = ref.watch(postepProvider);

    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.refTytul)),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 400),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(
                context.l10n.refPostep(zrobione, cel),
                style: Theme.of(context).textTheme.headlineMedium,
              ),
              const SizedBox(height: 16),
              LinearProgressIndicator(value: postep),
              const SizedBox(height: 24),
              Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  OutlinedButton.icon(
                    // Zdarzenie: ref.read, bo nie chcemy nasłuchiwać.
                    onPressed: zrobione > 0
                        ? () => ref.read(zrobioneProvider.notifier).cofnij()
                        : null,
                    icon: const Icon(Icons.undo),
                    label: Text(context.l10n.refCofnij),
                  ),
                  const SizedBox(width: 16),
                  FilledButton.icon(
                    onPressed: () =>
                        ref.read(zrobioneProvider.notifier).dodaj(),
                    icon: const Icon(Icons.check),
                    label: Text(context.l10n.refDodaj),
                  ),
                ],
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

```console
$ flutter run -d chrome -t lib/m1_1/licznik.dart
```

## 5. `ref.listen`: efekt uboczny przy zmianie

Po osiągnięciu celu ekran ma pokazać SnackBar z gratulacjami. SnackBar nie jest częścią drzewa, które zwraca `build`. To akcja: „pokaż teraz komunikat” (wywołanie `ScaffoldMessenger.of(context).showSnackBar`, znane z [modułu o dialogach w tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/01-navigator-dialogi.md)). Nie możesz jej wykonać w samym `build`, bo `build` wykonuje się przy każdej przebudowie i nie wie, czy coś właśnie się zmieniło.

Do takich akcji służy `ref.listen`. Rejestrujesz go w `build`, a Riverpod wywołuje twoją funkcję **po każdej zmianie** wartości providera, z dwiema wartościami: poprzednią i nową. Przy samej przebudowie funkcja nie jest wywoływana, więc SnackBar nie pojawi się dwa razy:

```dart nocheck
    ref.listen(celOsiagnietyProvider, (poprzednio, osiagniety) {
      if (osiagniety) {
        ScaffoldMessenger.of(
          context,
        ).showSnackBar(SnackBar(content: Text(context.l10n.refCelOsiagniety)));
      }
    });
```

Dlaczego słuchasz `celOsiagnietyProvider`, a nie samego licznika? Bo `celOsiagnietyProvider` zmienia wartość tylko przy przekroczeniu progu: z `false` na `true` przy piątym kliknięciu i z `true` na `false` przy cofnięciu poniżej celu. Szóste kliknięcie zmienia licznik, ale `celOsiagnietyProvider` nadal zwraca `true`. Nowa wartość jest równa starej (`==`), więc słuchacz nie dostaje powiadomienia i drugi SnackBar się nie pojawia. Test tego przykładu sprawdza dokładnie ten scenariusz. Gdybyś słuchał licznika, musiałbyś w funkcji porównywać `poprzednio` i nową wartość z celem.

Pięć kliknięć „Zrobione!”: licznik 5 z 5, pełny pasek i SnackBar na dole:

![Ekran „Dzisiejsze zadania”: „Zrobione: 5 z 5”, pełny pasek postępu, przyciski „Cofnij” i „Zrobione!”, na dole SnackBar „Cel osiągnięty. Brawo!”](img/m1_1_licznik_cel.png)

## 6. Mniej przebudów: `Consumer`, `select` i `ConsumerStatefulWidget`

`EkranLicznika` obserwuje wszystko na najwyższym poziomie, więc każde kliknięcie przebudowuje cały `Scaffold`: pasek aplikacji, oba przyciski, odstępy. Przy małym ekranie to bez znaczenia. W dużym ekranie warto, żeby przebudowywało się tylko to, co pokazuje zmienioną wartość. Riverpod daje na to trzy narzędzia, a nowy przykład używa wszystkich naraz. Każdy `build` wypisuje swoją nazwę przez `debugPrint`, żeby było widać, co się przebudowuje.

**Mniejsze widgety.** `EkranPrzebudow` jest zwykłym `StatelessWidget` i niczego nie obserwuje. Obserwują dopiero jego dzieci, każde to, czego potrzebuje. `PrzyciskDodaj` nie obserwuje niczego (`ref.read` tylko w `onPressed`), więc po pierwszym zbudowaniu nie przebudowuje się nigdy.

**`Consumer`** to widget z funkcją `builder(context, ref, child)`, która dostaje `ref`. Przydaje się, gdy mały fragment większego widgetu ma obserwować provider, a nie chcesz tworzyć dla niego osobnej klasy. Tutaj ikona pucharu w pasku aplikacji pojawia się po osiągnięciu celu. Przebudowuje się tylko `Consumer`, nie cały ekran. (Parametr `child` pozwala przekazać fragment, który nie zależy od providera i nie musi się przebudowywać. Tu go nie używamy.)

```dart nocheck
          Consumer(
            builder: (context, ref, child) {
              debugPrint('build: Consumer z pucharem');
              final osiagniety = ref.watch(celOsiagnietyProvider);
              if (!osiagniety) return const SizedBox.shrink();
```

**`select`** zawęża obserwację do części wartości. `PrzyciskCofnij` nie potrzebuje licznika, tylko informacji, czy jest większy od zera. `zrobioneProvider.select((n) => n > 0)` obserwuje wynik tej funkcji: widget przebuduje się tylko wtedy, gdy wynik się zmieni (`==`), czyli przy przejściu 0 → 1 i 1 → 0. Przy kolejnych kliknięciach licznik rośnie, a `select` za każdym razem daje `true`, więc przycisk stoi w miejscu:

```dart nocheck
    final moznaCofnac = ref.watch(zrobioneProvider.select((n) => n > 0));
```

**`ConsumerStatefulWidget`** to odpowiednik `StatefulWidget`. Potrzebujesz go, gdy widget ma i stan wspólny z providerów, i stan lokalny w `setState`. `KartaPostepu` pokazuje postęp jako „3 z 5” albo jako procent, a wybór sposobu wyświetlania należy tylko do tej karty: nikt inny go nie potrzebuje, więc nie ma powodu robić z niego providera. To dokładnie ten rodzaj stanu, dla którego zostaje `setState`. Klasa stanu dziedziczy po `ConsumerState` i ma `ref` jako pole, dostępne we wszystkich metodach, więc `build` ma zwykłą sygnaturę z samym `context`:

```dart nocheck
class _KartaPostepuState extends ConsumerState<KartaPostepu> {
  var _procenty = false;

  @override
  Widget build(BuildContext context) {
    debugPrint('build: KartaPostepu');
    final zrobione = ref.watch(zrobioneProvider);
    final cel = ref.watch(celProvider);
    final postep = ref.watch(postepProvider);
```

Utwórz `lib/m1_1/przebudowy.dart`:

<details><summary>Pełny plik: <code>lib/m1_1/przebudowy.dart</code> (135 linii)</summary>

```dart
// plik: lib/m1_1/przebudowy.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'cel.dart';
import 'postep.dart';

void main() {
  runApp(
    const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranPrzebudow())),
  );
}

/// Ekran nie obserwuje niczego, więc kliknięcia go nie przebudowują.
class EkranPrzebudow extends StatelessWidget {
  const EkranPrzebudow({super.key});

  @override
  Widget build(BuildContext context) {
    debugPrint('build: EkranPrzebudow');
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.refTytul),
        actions: [
          // Consumer: mały fragment, który obserwuje provider.
          Consumer(
            builder: (context, ref, child) {
              debugPrint('build: Consumer z pucharem');
              final osiagniety = ref.watch(celOsiagnietyProvider);
              if (!osiagniety) return const SizedBox.shrink();
              return Tooltip(
                message: context.l10n.refCelOsiagniety,
                child: const Padding(
                  padding: EdgeInsets.all(16),
                  child: Icon(Icons.emoji_events),
                ),
              );
            },
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 400),
          child: const Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              KartaPostepu(),
              SizedBox(height: 24),
              Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  PrzyciskCofnij(),
                  SizedBox(width: 16),
                  PrzyciskDodaj(),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}

/// Stan lokalny (sposób wyświetlania) w setState, stan wspólny w ref.watch.
class KartaPostepu extends ConsumerStatefulWidget {
  const KartaPostepu({super.key});

  @override
  ConsumerState<KartaPostepu> createState() => _KartaPostepuState();
}

class _KartaPostepuState extends ConsumerState<KartaPostepu> {
  var _procenty = false;

  @override
  Widget build(BuildContext context) {
    debugPrint('build: KartaPostepu');
    final zrobione = ref.watch(zrobioneProvider);
    final cel = ref.watch(celProvider);
    final postep = ref.watch(postepProvider);
    return Column(
      children: [
        Text(
          _procenty
              ? context.l10n.refProcent(postep)
              : context.l10n.refPostep(zrobione, cel),
          style: Theme.of(context).textTheme.headlineMedium,
        ),
        const SizedBox(height: 16),
        LinearProgressIndicator(value: postep),
        const SizedBox(height: 8),
        SwitchListTile(
          title: Text(context.l10n.refPokazProcenty),
          value: _procenty,
          onChanged: (wartosc) => setState(() => _procenty = wartosc),
        ),
      ],
    );
  }
}

/// Obserwuje tylko to, czy licznik jest większy od zera.
class PrzyciskCofnij extends ConsumerWidget {
  const PrzyciskCofnij({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    debugPrint('build: PrzyciskCofnij');
    final moznaCofnac = ref.watch(zrobioneProvider.select((n) => n > 0));
    return OutlinedButton.icon(
      onPressed: moznaCofnac
          ? () => ref.read(zrobioneProvider.notifier).cofnij()
          : null,
      icon: const Icon(Icons.undo),
      label: Text(context.l10n.refCofnij),
    );
  }
}

/// Nie obserwuje niczego: ref.read tylko w obsłudze kliknięcia.
class PrzyciskDodaj extends ConsumerWidget {
  const PrzyciskDodaj({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    debugPrint('build: PrzyciskDodaj');
    return FilledButton.icon(
      onPressed: () => ref.read(zrobioneProvider.notifier).dodaj(),
      icon: const Icon(Icons.check),
      label: Text(context.l10n.refDodaj),
    );
  }
}
```

</details>

Uruchom przykład i otwórz konsolę przeglądarki (w Chrome: Narzędzia dla deweloperów, karta Console). Przełącz „Pokaż procenty”, a potem kliknij pięć razy „Zrobione!”. Konsola pokaże:

```console
build: EkranPrzebudow
build: KartaPostepu
postepProvider: liczę dla 0 z 5
build: PrzyciskCofnij
build: PrzyciskDodaj
build: Consumer z pucharem
build: KartaPostepu
build: KartaPostepu
postepProvider: liczę dla 1 z 5
build: PrzyciskCofnij
build: KartaPostepu
postepProvider: liczę dla 2 z 5
build: KartaPostepu
postepProvider: liczę dla 3 z 5
build: KartaPostepu
postepProvider: liczę dla 4 z 5
build: KartaPostepu
postepProvider: liczę dla 5 z 5
build: KartaPostepu
build: Consumer z pucharem
```

Pierwsze sześć linii to start: każdy widget buduje się raz, a postęp liczy się przy pierwszym odczycie. Przełącznik (siódma linia) przebudował tylko `KartaPostepu` i nie przeliczył postępu: `ref.watch(postepProvider)` oddał zapamiętaną wartość, bo nic się nie zmieniło. Pierwsze kliknięcie przebudowało kartę i przycisk „Cofnij” (warunek `n > 0` zmienił się z `false` na `true`). Kliknięcia 2–4 przebudowały już tylko kartę. Piąte przebudowało kartę i `Consumer` z pucharem. `EkranPrzebudow` i `PrzyciskDodaj` nie przebudowały się ani razu. W `EkranLicznika` każde z tych kliknięć przebudowywało cały ekran.

![Ten sam ekran po angielsku w ciemnym motywie: „Done: 100%”, włączony przełącznik „Show percentages” i ikona pucharu w pasku aplikacji](img/m1_1_przebudowy_en_ciemny.png)

> **Na webie:** wyjście `debugPrint` trafia na webie do konsoli przeglądarki, a w terminalu z `flutter run -d chrome` pojawia się bez przedrostka `flutter: `, który widzisz na desktopie.

Nie zaczynaj jednak od optymalizacji. Pierwsza wersja ekranu może obserwować wszystko na górze jak `EkranLicznika`. Dziel ją, gdy ekran rośnie albo gdy narzędzia (DevTools, test z licznikiem przebudów) pokażą, że przebudowy kosztują.

## 7. Trzy typowe błędy

Każdy z tych błędów się kompiluje, a dwa z nich nie dają żadnego komunikatu. Plik `lib/m1_1/bledy.dart` zawiera wszystkie trzy jako osobne widgety, a `test/m1_1/bledy_test.dart` pokazuje, co się z nimi dzieje.

**Błąd 1: `ref.read` w `build`.** Widget odczytuje licznik raz, przy budowaniu, i nie zapisuje się jako obserwator. Kliknięcie zmienia stan w notifierze (test sprawdza, że licznik w kontenerze wynosi 1), ale tekst nadal pokazuje 0, bo nikt nie każe widgetowi się przebudować:

```dart nocheck
    final zrobione = ref.read(zrobioneProvider); // ❌ powinno być ref.watch
```

Reguła: wszystko, co wpływa na wygląd, czytasz w `build` przez `ref.watch`.

**Błąd 2: `ref.listen` w obsłudze zdarzenia.** Słuchacza rejestruje się w `build`, a nie w `onPressed`:

```dart nocheck
      onPressed: () {
        ref.read(zrobioneProvider.notifier).dodaj();
        // ❌ listen należy do build, nie do obsługi kliknięcia
        ref.listen(celOsiagnietyProvider, (poprzednio, osiagniety) {});
      },
```

W trybie debug kliknięcie kończy się asercją:

```
'package:flutter_riverpod/src/core/consumer.dart': Failed assertion: line 538 pos 7: 'debugDoingBuild': ref.listen can only be used within the build method of a ConsumerWidget
```

W trybie release asercji nie ma i błąd przechodzi po cichu. Jeśli naprawdę potrzebujesz słuchacza poza `build` (np. w `initState` w `ConsumerStatefulWidget`), `WidgetRef` ma do tego osobną metodę `ref.listenManual`.

**Błąd 3: `ref.watch` w obsłudze zdarzenia.** Najbardziej podstępny, bo wszystko działa. `ref.watch` poza `build` nie rzuca błędu, tylko dopisuje widget do obserwatorów providera. Widget `ZleWatchWZdarzeniu` nie wyświetla licznika, a mimo to przebudowuje się po każdym kliknięciu (test liczy: 1 zbudowanie na starcie i 3 kolejne po 3 kliknięciach):

```dart nocheck
        // ❌ watch poza build: dopisuje widget do obserwatorów licznika
        final cel = ref.watch(celProvider);
        if (ref.watch(zrobioneProvider) < cel) {
          ref.read(zrobioneProvider.notifier).dodaj();
        }
```

W obsłudze zdarzenia potrzebujesz wartości z chwili kliknięcia, więc właściwe jest `ref.read`.

<details><summary>Pełny plik: <code>lib/m1_1/bledy.dart</code> (93 linie)</summary>

```dart
// plik: lib/m1_1/bledy.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'cel.dart';
import 'postep.dart';

// Celowo błędne widgety: kompilują się, ale działają źle.

void main() {
  runApp(const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranBledow())));
}

class EkranBledow extends StatelessWidget {
  const EkranBledow({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.refTytul)),
      body: const Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            ZleReadWBuild(),
            SizedBox(height: 32),
            ZleListenWZdarzeniu(),
            SizedBox(height: 32),
            ZleWatchWZdarzeniu(),
          ],
        ),
      ),
    );
  }
}

/// Błąd 1: ref.read w build. Widget nie dowie się o zmianie licznika.
class ZleReadWBuild extends ConsumerWidget {
  const ZleReadWBuild({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final zrobione = ref.read(zrobioneProvider); // ❌ powinno być ref.watch
    final cel = ref.read(celProvider);
    return Column(
      children: [
        Text(context.l10n.refPostep(zrobione, cel)),
        FilledButton(
          onPressed: () => ref.read(zrobioneProvider.notifier).dodaj(),
          child: Text(context.l10n.refDodaj),
        ),
      ],
    );
  }
}

/// Błąd 2: ref.listen w obsłudze zdarzenia. W trybie debug: asercja.
class ZleListenWZdarzeniu extends ConsumerWidget {
  const ZleListenWZdarzeniu({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return FilledButton(
      onPressed: () {
        ref.read(zrobioneProvider.notifier).dodaj();
        // ❌ listen należy do build, nie do obsługi kliknięcia
        ref.listen(celOsiagnietyProvider, (poprzednio, osiagniety) {});
      },
      child: Text(context.l10n.refDodaj),
    );
  }
}

/// Błąd 3: ref.watch w obsłudze zdarzenia. Widget nie pokazuje licznika,
/// a mimo to przebudowuje się po każdym kliknięciu.
class ZleWatchWZdarzeniu extends ConsumerWidget {
  const ZleWatchWZdarzeniu({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    debugPrint('build: ZleWatchWZdarzeniu');
    return FilledButton(
      onPressed: () {
        // ❌ watch poza build: dopisuje widget do obserwatorów licznika
        final cel = ref.watch(celProvider);
        if (ref.watch(zrobioneProvider) < cel) {
          ref.read(zrobioneProvider.notifier).dodaj();
        }
      },
      child: Text(context.l10n.refDodaj),
    );
  }
}
```

</details>

Tych błędów nie wychwyci `flutter analyze`. Pakiet `riverpod_lint`, który poznasz w [module 1.5](05-generator.md), wykrywa m.in. brak `ProviderScope` (reguła `missing_provider_scope`), ale w wersji 3.2.0 nie ma reguły dla żadnego z tych trzech błędów. Pilnujesz ich sam: `watch` w `build`, `read` w zdarzeniach, `listen` w `build`.

## Ćwiczenia

### Ćwiczenie 1: Inny cel bez zmiany deklaracji (Zadanie)

Uruchom `EkranCelu` z celem 3 zadań, nie zmieniając ani `celProvider`, ani `EkranCelu`. Zapisz rozwiązanie jako `lib/m1_1/cwiczenie_cel.dart`. Jaki tekst zobaczysz po polsku?

<details>
<summary>Rozwiązanie referencyjne</summary>

`ProviderScope` przyjmuje listę `overrides`, tak jak `ProviderContainer.test` w teście z sekcji 3:

```dart
// plik: lib/m1_1/cwiczenie_cel.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'cel.dart';

void main() {
  runApp(
    ProviderScope(
      overrides: [celProvider.overrideWithValue(3)],
      child: const AplikacjaPrzykladu(ekran: EkranCelu()),
    ),
  );
}
```

Zobaczysz „Cel na dziś: 3 zadania” (forma `few` z ARB). `overrides` przy `ProviderScope` służą głównie testom i podglądom, ale działają w każdej aplikacji.

Jedno ograniczenie, na które łatwo trafić w testach: liczba nadpisań w danym `ProviderScope` nie może się zmieniać między przebudowami. Gdy test najpierw pompuje `ProviderScope` bez nadpisań, a potem z jednym, Riverpod zgłasza: `Tried to change the number of overrides. This is not allowed – overrides cannot be removed/added, they can only be updated.` Zmieniać wolno same wartości (np. `overrideWithValue(3)` na `overrideWithValue(12)`).

</details>

### Ćwiczenie 2: Ile razy policzy się postęp? (Przewidź wynik)

W przykładzie `przebudowy.dart` licznik wynosi 3. Włączasz i wyłączasz „Pokaż procenty”. Ile razy przebuduje się `KartaPostepu` i ile linii `postepProvider: liczę…` pojawi się w konsoli?

<details>
<summary>Odpowiedź</summary>

`KartaPostepu` przebuduje się dwa razy (każde `setState`), a linii `postepProvider: liczę…` nie będzie żadnej. Przełącznik zmienia tylko stan lokalny karty. `ref.watch(postepProvider)` w nowym `build` dostaje zapamiętaną wartość, bo licznik i cel się nie zmieniły, więc provider nie jest nieaktualny. Test `test/m1_1/przebudowy_test.dart` sprawdza to dla jednego przełączenia.

</details>

### Ćwiczenie 3: Puchar z `select` (Zadanie)

Napisz `ConsumerWidget` o nazwie `Puchar` (plik `lib/m1_1/cwiczenie_puchar.dart`), który pokazuje dużą ikonę `Icons.emoji_events` w kolorze `primary` z motywu, gdy postęp osiągnie 1, a w przeciwnym razie nic. Widget ma obserwować `postepProvider`, ale przebudowywać się tylko przy przekroczeniu progu. Ikona ma mieć etykietę dla czytników ekranu z tekstem `refCelOsiagniety`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_1/cwiczenie_puchar.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'postep.dart';

/// Puchar widoczny po osiągnięciu celu. Obserwuje tylko warunek postep >= 1.
class Puchar extends ConsumerWidget {
  const Puchar({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    debugPrint('build: Puchar');
    final osiagniety = ref.watch(postepProvider.select((p) => p >= 1));
    if (!osiagniety) return const SizedBox.shrink();
    return Icon(
      Icons.emoji_events,
      size: 48,
      color: Theme.of(context).colorScheme.primary,
      semanticLabel: context.l10n.refCelOsiagniety,
    );
  }
}
```

`postepProvider.select((p) => p >= 1)` zamienia ułamek na wartość logiczną, więc przy kolejnych kliknięciach (0,2, 0,4, …) wynik się nie zmienia i widget się nie przebudowuje. Test w `test/m1_1/cwiczenia_test.dart` zlicza zbudowania przy sześciu zmianach licznika: są dokładnie dwa, pierwsze i przy przejściu z 4 na 5. Kolor pochodzi z `colorScheme`, a etykieta z ARB, więc puchar działa w obu motywach i obu językach.

</details>

### Ćwiczenie 4: Słuchać licznika czy warunku? (Pytanie)

Kolega proponuje usunąć `celOsiagnietyProvider` i w `EkranLicznika` napisać `ref.listen(zrobioneProvider, …)`, a w funkcji sprawdzać `if (nowa >= cel)`. Co się zmieni w działaniu SnackBara?

<details>
<summary>Odpowiedź</summary>

Słuchacz licznika jest wywoływany przy każdej zmianie licznika. Warunek `nowa >= cel` jest spełniony przy piątym, szóstym, siódmym… kliknięciu, więc SnackBar pojawiałby się za każdym razem (kolejne czekają w kolejce `ScaffoldMessenger`). Żeby tego uniknąć, trzeba porównać też poprzednią wartość: `poprzednia < cel && nowa >= cel`. `celOsiagnietyProvider` robi to za ciebie: zmienia wartość tylko przy przekroczeniu progu, a Riverpod nie powiadamia, gdy nowa wartość jest równa starej. Do tego warunek „cel osiągnięty” jest teraz w jednym miejscu i mogą z niego korzystać inne widgety, jak `Consumer` z pucharem.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `Provider<T>((ref) => …)` | wartość wyliczana, zapamiętywana w kontenerze | stałe, wartości pochodne, usługi |
| `Notifier<T>` + `build()` + `state` | stan zmieniany metodami | stan zmieniany przez użytkownika |
| `NotifierProvider<N, T>(N.new)` | deklaracja providera dla notifiera | razem z `Notifier` |
| `ConsumerWidget` | `build(context, ref)` | widget czytający providery |
| `ConsumerStatefulWidget` + `ConsumerState` | `ref` jako pole stanu | stan lokalny (`setState`) i wspólny razem |
| `Consumer(builder: (context, ref, child) …)` | mały fragment obserwujący provider | bez tworzenia nowej klasy |
| `ref.watch(p)` | odczyt i obserwowanie | w `build` i w ciele providera |
| `ref.read(p)` / `ref.read(p.notifier)` | odczyt jednorazowy / notifier | w obsłudze zdarzeń |
| `ref.listen(p, (poprzednia, nowa) {…})` | funkcja po każdej zmianie | SnackBar, nawigacja; rejestrowany w `build` |
| `ref.watch(p.select((v) => …))` | obserwuje część wartości | gdy widget potrzebuje tylko fragmentu |
| `ProviderContainer.test()` | kontener w teście jednostkowym | testy providerów bez widgetów |
| `overrides: [p.overrideWithValue(v)]` | podmienia wartość providera | testy, warianty aplikacji |
| `Bad state: No ProviderScope found` | brak `ProviderScope` nad widgetem | dodaj go w `runApp` |

## Podsumowanie

1. `Provider` deklaruje wartość wyliczaną. Wartość powstaje przy pierwszym odczycie, jest zapamiętywana w kontenerze i przeliczana dopiero wtedy, gdy zmieni się zależność i ktoś znów jej potrzebuje.
2. `ConsumerWidget` dostaje w `build` `WidgetRef`. `ref.watch` w `build` odczytuje wartość i zapisuje widget jako obserwatora, więc przebuduje się on przy zmianie, bez `setState`.
3. Stan zmieniany przez użytkownika trzymasz w `Notifier`: `build()` daje stan początkowy, metody zmieniają `state`. Z obsługi zdarzeń wywołujesz je przez `ref.read(provider.notifier)`.
4. Providery zależne czytają inne providery przez `ref.watch`. Sprawdzisz je testem jednostkowym z `ProviderContainer.test()`, a zależności podmienisz przez `overrides`.
5. `ref.listen` w `build` wywołuje funkcję przy każdej zmianie wartości i służy do efektów ubocznych, takich jak SnackBar. Słuchając warunku zamiast surowej wartości, dostajesz powiadomienie tylko przy przekroczeniu progu.
6. Przebudowy ograniczasz, dzieląc ekran na mniejsze widgety, używając `Consumer` dla małych fragmentów i `select` dla części wartości. `ConsumerStatefulWidget` łączy stan lokalny w `setState` ze stanem wspólnym z providerów.
7. Trzy błędy, które się kompilują: `ref.read` w `build` (widok się nie odświeża), `ref.listen` w obsłudze zdarzenia (asercja w trybie debug) i `ref.watch` w obsłudze zdarzenia (zbędne przebudowy).
