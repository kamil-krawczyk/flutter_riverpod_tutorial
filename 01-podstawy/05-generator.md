---
id: "1.5"
title: "Generator providerów: @riverpod i riverpod_lint"
difficulty: "intermediate"
section: "01-podstawy"
prerequisites:
  - "Rodziny i cykl życia: family, autoDispose, keepAlive"
---

# 1.5 Generator providerów: `@riverpod` i `riverpod_lint`

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Rodziny i cykl życia: family, autoDispose, keepAlive](04-rodziny-cykl-zycia.md); [Projekt stan krok po kroku](../00-start/02-projekt.md#5-build_runner) (`build_runner`)
- **Cele nauki:**
  1. Deklarować providery adnotacją `@riverpod` na funkcjach i klasach i uruchamiać `riverpod_generator`
  2. Wiedzieć, że wygenerowane providery są domyślnie `autoDispose`, i świadomie używać `@Riverpod(keepAlive: true)`
  3. Tworzyć rodziny przez parametry funkcji albo metody `build` i ustawiać `retry` w adnotacji
  4. Porównywać zapis ręczny i generowany i wiedzieć, co jedno ma wspólnego z drugim
  5. Włączyć `riverpod_lint` i czytać jego uwagi w `flutter analyze`

---

Przez cztery moduły pisałeś providery ręcznie. Przy każdym podejmowałeś te same decyzje: który rodzaj providera (`Provider`, `FutureProvider`, `NotifierProvider`, `AsyncNotifierProvider`), jakie parametry typu, czy `.family`, czy `.autoDispose`. Deklaracja szczegółów zadania z modułu 1.4 miała trzy parametry typu i dwa modyfikatory. Większość z tych informacji jest już w kodzie: typ zwracany przez funkcję mówi, czy wynik jest asynchroniczny, a parametr `id` mówi, że to rodzina.

**`riverpod_generator`** czyta te informacje sam. Piszesz zwykłą funkcję albo klasę z adnotacją `@riverpod`, a generator tworzy obok deklarację providera. W tym module przepiszesz na generator przykłady z modułów 1.1–1.4: licznik z celem, listę z serwera i ekran szczegółów, porównasz oba zapisy i włączysz `riverpod_lint`, który pilnuje reguł Riverpoda w `flutter analyze`. Od następnego modułu wszystkie providery w tym tutorialu będą generowane.

## 1. Pakiety

Generator to dwa pakiety, tak jak `freezed` w [module 0.2](../00-start/02-projekt.md#2-pakiety): adnotacje jako zwykła zależność (importuje je twój kod) i generator jako zależność deweloperska:

```console
$ flutter pub add riverpod_annotation dev:riverpod_generator
Resolving dependencies...
Downloading packages...
  material_color_utilities 0.13.0 (0.13.1 available)
+ riverpod_analyzer_utils 1.0.0
+ riverpod_annotation 4.0.8
+ riverpod_generator 4.0.10
  test_api 0.7.14 (0.7.16 available)
  vector_math 2.4.3 (2.4.4 available)
Changed 3 dependencies!
3 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
```

| Pakiet | Rodzaj | Do czego |
|---|---|---|
| `riverpod_annotation` | zależność | adnotacje `@riverpod` i `@Riverpod(…)`; eksportuje też `Ref`, `AsyncValue` i typy, których używa wygenerowany kod |
| `riverpod_generator` | deweloperska | generator: z funkcji i klas z adnotacją tworzy providery w plikach `*.g.dart` |
| `riverpod_analyzer_utils` | pośrednia | wspólny kod generatora i `riverpod_lint` do rozpoznawania providerów |

Numery wersji adnotacji nie pokrywają się z numerami Riverpoda. `riverpod_annotation` 4.0.8 zależy od `riverpod` 3.5.0, a według jego `CHANGELOG.md` dla Riverpoda 3 są wersje 3.x i 4.x. Przykład z sieci z `riverpod_annotation: ^2.…` jest pisany dla Riverpoda 2.

## 2. Provider z funkcji

Zacznij od celu z [modułu 1.1](01-provider-i-ref.md#1-pierwszy-provider-i-consumerwidget). Ręcznie wyglądał tak:

```dart nocheck
final celProvider = Provider<int>((ref) => 5);
```

Z generatorem piszesz funkcję, która dostaje `Ref` i zwraca wartość, i oznaczasz ją adnotacją `@riverpod`:

```dart nocheck
@riverpod
int cel(Ref ref) => 5;
```

Generator tworzy z niej zmienną `celProvider`: nazwa funkcji z przyrostkiem `Provider`. Rodzaj providera wynika z typu zwracanego: zwykła wartość daje odpowiednik `Provider`, `Future<T>` odpowiednik `FutureProvider`, a `Stream<T>` odpowiednik `StreamProvider`. Parametru typu nie podajesz, bo to typ zwracany funkcji.

Wygenerowany kod trafia do osobnego pliku, który jest **częścią** (`part`) twojego. Dlatego plik z adnotacjami ma dwie linie, które musisz dopisać sam: import adnotacji i dyrektywę `part` z nazwą pliku zakończoną na `.g.dart`. Dopóki generator nie utworzy tego pliku, analizator zgłasza błąd przy `part` i przy każdym użyciu tego, co z niego pochodzi, np.:

```
  error • Target of URI hasn't been generated: 'package:stan/m1_5/licznik.g.dart'. Try running the generator that will generate the file referenced by the URI • lib/m1_5/licznik.dart:4:6 • uri_has_not_been_generated
```

To normalne: błędy znikną po pierwszym `build_runner build`.

## 3. Klasa i domyślne `autoDispose`

Notifier z generatorem to klasa z adnotacją, która dziedziczy po wygenerowanej klasie bazowej `_$NazwaKlasy`. Typ stanu wynika z typu zwracanego przez `build()`. Nie ma już `NotifierProvider<Zrobione, int>(Zrobione.new)`: generator tworzy `zrobioneProvider` sam. Metody piszesz tak samo jak w ręcznym `Notifier`.

Utwórz `lib/m1_5/licznik.dart`, generowaną wersję `cel.dart` i `postep.dart` z modułu 1.1:

```dart
// plik: lib/m1_5/licznik.dart
import 'package:flutter/foundation.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'licznik.g.dart';

/// Ile zadań chcesz dziś zrobić.
@riverpod
int cel(Ref ref) => 5;

/// Licznik zadań zrobionych dziś. Ma przetrwać zamknięcie każdego ekranu.
@Riverpod(keepAlive: true)
class Zrobione extends _$Zrobione {
  @override
  int build() => 0;

  void dodaj() => state++;

  void cofnij() {
    if (state > 0) state--;
  }
}

/// Postęp od 0 do 1, wyliczany z dwóch innych providerów.
@riverpod
double postep(Ref ref) {
  final zrobione = ref.watch(zrobioneProvider);
  final cel = ref.watch(celProvider);
  debugPrint('postepProvider: liczę dla $zrobione z $cel');
  if (cel == 0) return 1;
  return (zrobione / cel).clamp(0.0, 1.0);
}
```

Uruchom generator:

```console
$ dart run build_runner build
```

Pierwsze uruchomienie po dodaniu nowego generatora znowu kompiluje generatory (`compiling builders/aot`), więc trwa kilkanaście sekund dłużej. Obok `licznik.dart` pojawi się `licznik.g.dart`. Nie edytujesz go i nie musisz go czytać, ale warto raz zajrzeć. Fragment konstruktora `celProvider`:

```dart nocheck
  CelProvider._()
    : super(
        from: null,
        argument: null,
        retry: null,
        name: r'celProvider',
        isAutoDispose: true,
        dependencies: null,
        $allTransitiveDependencies: null,
      );
```

`isAutoDispose: true`. To najważniejsza różnica między zapisem ręcznym a generowanym: **provider z generatora jest domyślnie `autoDispose`**, odwrotnie niż ręczny. Adnotacja `@riverpod` to skrót od `@Riverpod()`, a konstruktor `Riverpod` ma `keepAlive = false` (`riverpod_annotation/lib/src/riverpod_annotation.dart`). Wszystko, co wiesz o `autoDispose` z [modułu 1.4](04-rodziny-cykl-zycia.md#4-autodispose-sprzątanie-nieużywanych-providerów), dotyczy więc od razu każdego wygenerowanego providera: znika chwilę po utracie ostatniego słuchacza, a `ref.read` go nie podtrzymuje.

Dla celu i postępu to dobrze: przeliczą się od nowa, gdy ktoś ich znowu potrzebuje. Licznik zrobionych zadań to co innego. To stan całego dnia i nie może zniknąć tylko dlatego, że użytkownik zamknął ekran licznika. Dlatego `Zrobione` ma adnotację **`@Riverpod(keepAlive: true)`**: generator ustawi `isAutoDispose: false` i provider będzie żył tak długo jak kontener, jak ręczny `NotifierProvider` z modułu 1.1.

Test sprawdza obie rzeczy: działanie licznika, tak jak test z modułu 1.1, i to, które providery przetrwają chwilę bez słuchaczy. Utwórz `test/m1_5/licznik_test.dart`:

```dart
// plik: test/m1_5/licznik_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_5/licznik.dart';

void main() {
  test('postęp rośnie razem z licznikiem', () {
    final container = ProviderContainer.test();
    container.read(zrobioneProvider.notifier).dodaj();
    container.read(zrobioneProvider.notifier).dodaj();
    expect(container.read(zrobioneProvider), 2);
    expect(container.read(postepProvider), 0.4);
  });

  test('inny cel przez nadpisanie', () {
    final container = ProviderContainer.test(
      overrides: [celProvider.overrideWithValue(2)],
    );
    container.read(zrobioneProvider.notifier).dodaj();
    expect(container.read(postepProvider), 0.5);
  });

  test('bez słuchaczy: licznik zostaje, postęp znika', () async {
    final container = ProviderContainer.test();
    container.read(zrobioneProvider.notifier).dodaj();
    container.read(postepProvider);
    await container.pump();

    final zywe = container.allProviders().map((p) => p.provider);
    expect(zywe, [zrobioneProvider]);
    expect(container.read(zrobioneProvider), 1);
  });
}
```

```console
$ flutter test test/m1_5/licznik_test.dart
00:00 +0: loading /…/stan/test/m1_5/licznik_test.dart
00:00 +0: postęp rośnie razem z licznikiem
postepProvider: liczę dla 2 z 5
00:00 +1: inny cel przez nadpisanie
postepProvider: liczę dla 1 z 2
00:00 +2: bez słuchaczy: licznik zostaje, postęp znika
postepProvider: liczę dla 1 z 5
00:00 +3: All tests passed!
```

Trzeci test czyta licznik i postęp tylko przez `read`, więc żaden z nich nie ma słuchacza. Po `container.pump()` w kontenerze zostaje tylko `zrobioneProvider`, a `postepProvider` i `celProvider` zostały usunięte. Nadpisanie przez `overrideWithValue` działa tak samo jak przy ręcznym providerze.

> **Pułapka:** przepisując ręczny `NotifierProvider` na `@riverpod`, łatwo zmienić jego cykl życia, nie zmieniając ani jednej linii logiki. Ekran, który obserwuje licznik przez `ref.watch`, działa jak wcześniej, więc błąd wychodzi dopiero wtedy, gdy nikt go nie obserwuje, np. po zamknięciu ekranu. Przy każdym przepisaniu zadaj sobie pytanie z modułu 1.4: czy ten stan ma żyć dłużej niż jego obserwatorzy? Jeśli tak, `keepAlive: true`.

## 4. Rodziny i dane asynchroniczne

Rodzinę w generatorze tworzysz, dodając parametry. Funkcja z parametrem poza `ref` daje rodzinę, a każdy parametr staje się argumentem wywołania: `zadanieProvider(1)`. W klasie parametry dostaje metoda `build`, a generator udostępnia je w notifierze jako pola o tych samych nazwach. W `SzczegolyZadania` metoda `przelacz` używa więc `id` bez własnego konstruktora i bez prywatnego pola z modułu 1.4. Wygenerowana klasa bazowa ma dla niego getter:

```dart nocheck
abstract class _$SzczegolyZadania extends $AsyncNotifier<Zadanie> {
  late final _$args = ref.$arg as int;
  int get id => _$args;
```

Pozostałe ustawienia przechodzą do adnotacji. `@Riverpod(retry: ponawiajBledySerwera)` przekazuje strategię ponawiania z modułu 1.3, a `@Riverpod(keepAlive: true)` wyłącza `autoDispose`. Repozytorium i lista zadań mają żyć przez cały czas działania aplikacji, jak ręczne providery z modułu 1.3, więc dostają `keepAlive: true`. Zadanie po id i szczegóły zostają `autoDispose`: dokładnie tego chciałeś w module 1.4, a teraz nie musisz tego pisać.

Plik importuje z modułu 1.3 przez `show` tylko klasę `RepozytoriumZadan` i funkcję `szansaBleduUruchomienia`. `repozytoriumProvider` deklaruje teraz sam, w wygenerowanej części. Bez `show` miałby w zasięgu dwie zmienne o tej nazwie: własną i zaimportowaną. Dart nie zgłasza wtedy błędu, tylko po cichu wybiera własną deklarację, więc pomyłkę łatwo przeoczyć. Utwórz `lib/m1_5/zadania.dart` i uruchom `dart run build_runner build`:

```dart
// plik: lib/m1_5/zadania.dart
import 'package:flutter/foundation.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/repozytorium.dart'
    show RepozytoriumZadan, szansaBleduUruchomienia;
import '../m1_3/zadania_serwera.dart' show ponawiajBledySerwera;
import '../m1_4/pamiec_podreczna.dart';
import '../m1_4/repozytorium_szczegolow.dart';

part 'zadania.g.dart';

/// Udawany serwer. Jeden na całą aplikację.
@Riverpod(keepAlive: true)
RepozytoriumZadan repozytorium(Ref ref) {
  return RepozytoriumZadan(szansaBledu: szansaBleduUruchomienia());
}

/// Lista zadań z serwera, tylko do odczytu.
@Riverpod(keepAlive: true)
Future<List<Zadanie>> zadaniaZSerwera(Ref ref) {
  return ref.watch(repozytoriumProvider).pobierz();
}

/// Jedno zadanie po id: rodzina, bo funkcja ma parametr poza ref.
@Riverpod(retry: ponawiajBledySerwera)
Future<Zadanie> zadanie(Ref ref, int id) {
  return ref.watch(repozytoriumProvider).pobierzZadanie(id);
}

/// Szczegóły jednego zadania. Argument rodziny to parametr build.
@Riverpod(retry: ponawiajBledySerwera)
class SzczegolyZadania extends _$SzczegolyZadania {
  @override
  Future<Zadanie> build(int id) {
    debugPrint('szczegóły $id: pobieram');
    ref.onDispose(() => debugPrint('szczegóły $id: onDispose'));
    ref.zachowajPrzez(const Duration(seconds: 30));
    return ref.watch(repozytoriumProvider).pobierzZadanie(id);
  }

  Future<void> przelacz() async {
    final zmienione = await ref.read(repozytoriumProvider).przelacz(id);
    if (!ref.mounted) return;
    state = AsyncData(zmienione);
    ref.invalidate(zadaniaZSerweraProvider);
  }
}
```

Porównaj deklarację szczegółów z modułu 1.4:

```dart nocheck
final szczegolyZadaniaProvider = AsyncNotifierProvider.autoDispose
    .family<SzczegolyZadania, Zadanie, int>(
      SzczegolyZadania.new,
      retry: ponawiajBledySerwera,
    );
```

z jej odpowiednikiem:

```dart nocheck
@Riverpod(retry: ponawiajBledySerwera)
class SzczegolyZadania extends _$SzczegolyZadania {
  @override
  Future<Zadanie> build(int id) {
```

Generator wie z sygnatury `build` wszystko, co ręcznie podawałeś w parametrach typu: notifier asynchroniczny, bo `Future`; stan `Zadanie`; rodzina z argumentem `int`; `autoDispose`, bo nie ma `keepAlive`.

### Jak to działa: równość argumentów

Wygenerowana rodzina tworzy providery tak samo jak ręczna: każde wywołanie `szczegolyZadaniaProvider(2)` to nowy obiekt, a kontener porównuje je przez `==`. Różnica jest w tym, kto pisze `==`. Wygenerowana klasa providera ma własne `operator ==`, które porównuje argument, i własne `toString`, które daje czytelne `zadanieProvider(1)` zamiast `FutureProvider<Zadanie>#ccc9a(1)` z ręcznej rodziny. Gdy funkcja ma kilka parametrów, generator pakuje je w rekord, dokładnie jak w ćwiczeniu 2 z modułu 1.4 (ćwiczenie 2 poniżej). Reguła z modułu 1.4 obowiązuje dalej: każdy parametr musi mieć sensowne `==`.

## 5. Ekran szczegółów z generatora

Ekrany z modułu 1.4 nie wiedzą, jak provider został zadeklarowany. `ref.watch(szczegolyZadaniaProvider(id))`, `ref.read(….notifier).przelacz()` i `ref.invalidate(…, asReload: true)` wyglądają tak samo dla providera ręcznego i generowanego. Plik `lib/m1_5/szczegoly.dart` to więc ekrany z `lib/m1_4/szczegoly.dart` bez deklaracji providerów, z innymi importami:

```dart nocheck
import '../m1_3/ekran_zadan.dart' show zapisz;
import '../m1_3/podglad.dart' show WidokBledu;
import '../m1_4/repozytorium_szczegolow.dart';
import '../wspolne/aplikacja.dart';
import 'zadania.dart';
```

`zadania.dart` dostarcza `zadaniaZSerweraProvider` i `szczegolyZadaniaProvider`, a z modułu 1.3 potrzebne są tylko `zapisz` i `WidokBledu`. `show` jest konieczne: `podglad.dart` deklaruje też własny `zadaniaZSerweraProvider`, a dwa importy tej samej nazwy to błąd `ambiguous_import`. Utwórz `lib/m1_5/szczegoly.dart`:

<details><summary>Pełny plik: <code>lib/m1_5/szczegoly.dart</code> (122 linie)</summary>

```dart
// plik: lib/m1_5/szczegoly.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../m1_3/ekran_zadan.dart' show zapisz;
import '../m1_3/podglad.dart' show WidokBledu;
import '../m1_4/repozytorium_szczegolow.dart';
import '../wspolne/aplikacja.dart';
import 'zadania.dart';

// Ekrany jak w module 1.4; zmieniły się tylko importy providerów.
void main() {
  runApp(const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranListy())));
}

class EkranListy extends ConsumerWidget {
  const EkranListy({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final stan = ref.watch(zadaniaZSerweraProvider);
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.asyncTytul)),
      body: switch (stan) {
        AsyncValue(:final value?) => ListView(
          children: [
            for (final z in value)
              ListTile(
                key: ValueKey(z.id),
                leading: Icon(
                  z.zrobione
                      ? Icons.check_circle
                      : Icons.radio_button_unchecked,
                ),
                title: Text(z.tytul),
                trailing: const Icon(Icons.chevron_right),
                onTap: () => Navigator.of(context).push(
                  MaterialPageRoute<void>(
                    builder: (context) => EkranSzczegolow(id: z.id),
                  ),
                ),
              ),
          ],
        ),
        AsyncError(isLoading: false) => WidokBledu(
          onPonow: () => ref.invalidate(zadaniaZSerweraProvider),
        ),
        _ => const Center(child: CircularProgressIndicator()),
      },
    );
  }
}

class EkranSzczegolow extends ConsumerWidget {
  const EkranSzczegolow({super.key, required this.id});

  final int id;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final stan = ref.watch(szczegolyZadaniaProvider(id));
    final tekst = Theme.of(context).textTheme;
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.rodzinyTytul(id))),
      body: Center(
        child: switch (stan) {
          AsyncValue(:final value?) => Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(value.tytul, style: tekst.headlineMedium),
              const SizedBox(height: 16),
              Chip(
                avatar: Icon(
                  value.zrobione
                      ? Icons.check_circle
                      : Icons.radio_button_unchecked,
                ),
                label: Text(
                  value.zrobione
                      ? context.l10n.rodzinyZrobione
                      : context.l10n.rodzinyDoZrobienia,
                ),
              ),
              const SizedBox(height: 24),
              FilledButton.tonal(
                onPressed: () => zapisz(
                  context,
                  () => ref
                      .read(szczegolyZadaniaProvider(id).notifier)
                      .przelacz(),
                ),
                child: Text(
                  value.zrobione
                      ? context.l10n.rodzinyOznaczNiezrobione
                      : context.l10n.rodzinyOznaczZrobione,
                ),
              ),
            ],
          ),
          AsyncError(error: BrakZadania()) => Text(
            context.l10n.rodzinyBrak,
            style: tekst.titleMedium,
          ),
          AsyncError(isLoading: false) => Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(context.l10n.rodzinyBlad, style: tekst.titleMedium),
              const SizedBox(height: 16),
              FilledButton.tonal(
                onPressed: () => ref.invalidate(
                  szczegolyZadaniaProvider(id),
                  asReload: true,
                ),
                child: Text(context.l10n.asyncSprobujPonownie),
              ),
            ],
          ),
          _ => const CircularProgressIndicator(),
        },
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m1_5/szczegoly.dart --dart-define=JEZYK=en --dart-define=MOTYW=ciemny
```

Aplikacja działa tak samo jak w module 1.4. Szczegóły drugiego zadania po angielsku i w ciemnym motywie:

![Ekran „Task #2”: tytuł „Napisać testy”, etykieta „Done” i przycisk „Mark as not done”, ciemny motyw](img/m1_5_szczegoly_en_ciemny.png)

Testy w `test/m1_5/szczegoly_test.dart` sprawdzają listę, przełączenie, pamięć podręczną i wersję angielską, a `test/m1_5/fakty_test.dart` właściwości wygenerowanych providerów: które są `autoDispose`, jakie mają typy i nazwy, że `retry` z adnotacji działa (4 zapytania przy zawsze zawodnym serwerze) i że notifier z rodziny widzi `id`.

## 6. Ręcznie czy z generatora

Oba zapisy tworzą te same mechanizmy: kontener, `ref`, cykl życia, ponawianie, `AsyncValue`. Wszystko z modułów 1.1–1.4 obowiązuje dalej. Różnice:

| | Ręcznie | Z generatora |
|---|---|---|
| deklaracja | `final xProvider = FutureProvider<T>((ref) => …)` | `@riverpod Future<T> x(Ref ref) => …` |
| rodzaj providera | wybierasz sam | wynika z typu zwracanego i z tego, czy to funkcja, czy klasa |
| parametry typu | podajesz (`<N, T, A>`) | wynikają z sygnatury |
| `autoDispose` | domyślnie **nie**; `.autoDispose` | domyślnie **tak**; `@Riverpod(keepAlive: true)` wyłącza |
| rodzina | `.family`, jeden argument | parametry funkcji albo `build`, dowolnie wiele, także nazwane |
| argument w notifierze | konstruktor i własne pole | pole z wygenerowanej klasy bazowej (`id`) |
| `retry`, `name`, `dependencies` | parametry konstruktora providera | parametry `@Riverpod(…)` |
| `toString` providera z rodziny | `FutureProvider<Zadanie>#ccc9a(1)` | `zadanieProvider(1)` |
| typ providera | `FutureProvider<Zadanie>`, `NotifierProvider<…>` | własna klasa (`ZadanieProvider`, `ZrobioneProvider`) |
| hot reload po zmianie kodu providera | provider zachowuje stary stan | provider przelicza się sam |
| koszt | nic | `build_runner`, dyrektywa `part`, plik `.g.dart` |

Dwa wiersze wymagają komentarza.

**Typ providera.** Wygenerowany `zrobioneProvider` nie jest `NotifierProvider`, tylko klasą `ZrobioneProvider`, która dziedziczy po wewnętrznym `$NotifierProvider`, a wygenerowany notifier dziedziczy po `$Notifier`, a nie po `Notifier`. W zwykłym kodzie tego nie widać, bo `ref.watch`, `.notifier`, `.future` i `overrideWithValue` działają jak wcześniej. Ma to znaczenie tylko wtedy, gdy piszesz kod, który przyjmuje provider jako parametr typu `NotifierProvider<…>`: wygenerowanego tam nie przekażesz (test `typy i nazwy wygenerowanych providerów` w `test/m1_5/fakty_test.dart`).

**Hot reload.** Wygenerowany provider zna skrót (hash) kodu źródłowego swojej funkcji (`debugGetCreateSourceHash` w pliku `.g.dart`). Przy hot reload Riverpod porównuje skróty i przelicza providery, których kod się zmienił (`ProviderElement.debugReassemble` w `riverpod/lib/src/core/element.dart`). Ręczny provider nie ma skrótu (`LegacyProviderMixin` zwraca `null`), więc po zmianie jego funkcji i hot reload nadal pokazuje starą wartość, dopóki nie zrobisz hot restartu.

Która składnia jest lepsza? Ręczna nie wymaga generatora i jest tym, co zobaczysz w części przykładów w sieci. Generowana jest krótsza, trudniej w niej pomylić parametry typu, a `riverpod_lint` ma dla niej więcej reguł (następna sekcja). Ten tutorial od modułu 2.1 używa generatora, a ręczną składnię znasz na tyle, żeby czytać cudzy kod.

## 7. `riverpod_lint`

Riverpod ma reguły, których kompilator nie sprawdzi: `ProviderScope` w `runApp`, `==` argumentów rodziny, brak publicznych pól w notifierze. Pilnuje ich **`riverpod_lint`**, wtyczka analizatora. W wersji 3.2.0 jest zbudowana na `analysis_server_plugin`, nowym systemie wtyczek analizatora Darta, i włącza się ją inaczej niż starsze wersje: nie przez `flutter pub add`, tylko w sekcji `plugins` pliku `analysis_options.yaml` („Riverpod_lint is implemented using analysis_server_plugin. As such, it is installed through `analysis_options.yaml`”, `README.md` pakietu). Dopisz na końcu `analysis_options.yaml`:

```diff
 analyzer:
   exclude:
     - build/**
     - web/**
     - macos/**
     - linux/**
+
+plugins:
+  riverpod_lint: ^3.2.0
```

Wtyczki nie ma w `pubspec.yaml`. Serwer analizy sam tworzy dla niej osobny pakiet (w katalogu `~/.dartServer/.plugin_manager`), pobiera `riverpod_lint` i kompiluje go. Dlatego pierwsza analiza po dopisaniu wtyczki trwa dłużej, a każda kolejna i tak jest wolniejsza niż bez wtyczek (w projekcie `stan` około 7 s zamiast 1 s). Uwagi wtyczki pokazują zarówno `dart analyze`, jak i `flutter analyze`, a także edytor, bo wszystkie korzystają z tego samego serwera analizy:

```console
$ flutter analyze
Analyzing stan...                                               
No issues found! (ran in 6.9s)
```

Projekt jest czysty, bo moduł 1.4 trzymał się reguł, których pilnuje wtyczka. Jedyne miejsce, które łamie regułę celowo, to test pułapki z argumentem bez `==` w `test/m1_4/fakty_test.dart`. Wyłącza w nim uwagę komentarzem:

```dart nocheck
            // Celowy błąd z modułu 1.4; riverpod_lint go wykrywa.
            // ignore: riverpod_lint/provider_parameters
            final wynik = ref.watch(wynikProvider(Filtr('a')));
```

> **Pułapka:** w komentarzu `ignore` reguła wtyczki musi mieć przedrostek z nazwą wtyczki. Sam `// ignore: provider_parameters` nie działa i `flutter analyze` nadal zgłasza: `warning • Providers should not rely on parameters for their value. Instead, they should use a family or read other providers • test/m1_4/fakty_test.dart:83:51 • provider_parameters`. Nazwa w ostatniej kolumnie nie ma przedrostka, ale `ignore` go wymaga: `// ignore: riverpod_lint/provider_parameters`.

> **Pułapka:** w testach z wygenerowanymi providerami `ProviderScope` z `overrides` musi być argumentem `runApp` albo `tester.pumpWidget`. Testy z modułów 1.3 i 1.4 budują aplikację w funkcji pomocniczej `Widget aplikacja(…) => ProviderScope(overrides: […], …)`. Ta sama funkcja z `repozytoriumProvider` z generatora daje `warning • Scoped providers must specify a list of dependencies • test/m1_5/szczegoly_test.dart:13:19 • scoped_providers_should_specify_dependencies`. Reguła uznaje każdy `ProviderScope`, który nie stoi bezpośrednio w `runApp` ani w `pumpWidget`, za zagnieżdżony, a w zagnieżdżonym wolno nadpisywać tylko providery z listą `dependencies`. Dla providerów ręcznych reguła nie działa, dlatego starsze testy jej nie wywołują. `test/m1_5/szczegoly_test.dart` ma więc funkcję pomocniczą, która sama woła `tester.pumpWidget(ProviderScope(…))`.

Reguły, które najczęściej zobaczysz, z komunikatami z `flutter analyze`:

| Reguła | Komunikat | Co zrobić |
|---|---|---|
| `missing_provider_scope` | Flutter applications using Riverpod must contain a ProviderScope at the root of their widget tree | `runApp(ProviderScope(child: …))` |
| `provider_parameters` | Providers should not rely on parameters for their value. Instead, they should use a family or read other providers | argument rodziny z `==`: rekord, `freezed`, `const` (moduł 1.4) |
| `avoid_public_notifier_properties` | Notifiers should not have public properties/getters. Instead, all their public API should be exposed through the `state` property | pole prywatne albo część `state` |
| `only_use_keep_alive_inside_keep_alive` | If a provider is declared as `keepAlive`, it can only use providers that are also declared as `keepAlive`. Either stop marking this provider as `keepAlive` or mark the used provider as `keepAlive` too | ćwiczenie 3 |
| `prefer_keep_alive_annotation` | Providers that start by calling `ref.keepAlive()` are always kept alive. Remove `ref.keepAlive()` and annotate the provider with `@Riverpod(keepAlive: true)` | adnotacja zamiast `ref.keepAlive()` na początku |

Pełna lista jest w `README.md` pakietu. Część reguł działa tylko dla providerów z generatora (w `README.md` oznaczone „riverpod_generator only”): `only_use_keep_alive_inside_keep_alive` i `prefer_keep_alive_annotation` potrzebują adnotacji, żeby wiedzieć, który provider jest `keepAlive`. Ani `riverpod_lint` 3.2.0, ani analizator nie wykrywają trzech typowych błędów z [modułu 1.1](01-provider-i-ref.md#7-trzy-typowe-błędy): `ref.read` w `build` oraz `ref.watch` i `ref.listen` w obsłudze zdarzeń.

Według `README.md` wtyczka dodaje też w edytorze podpowiedzi (assists), m.in. zamianę widgetu na `ConsumerWidget` albo `ConsumerStatefulWidget`, opakowanie widgetu w `Consumer` i zamianę providera z funkcji na klasę i odwrotnie.

## 8. Jak to działa: generator od środka

`riverpod_generator` działa tak samo jak `json_serializable`: jest builderem dla `build_runner`, zbudowanym na pakiecie `source_gen`. Jego plik `build.yaml` deklaruje, że dla każdego pliku `.dart` tworzy fragment `.riverpod.g.part` w pamięci podręcznej `build_runner`, a `source_gen|combining_builder` składa fragmenty wszystkich generatorów (np. `riverpod_generator` i `json_serializable`) w jeden plik `.g.dart`. Dlatego plik z `@riverpod` i `@JsonSerializable` ma jedną dyrektywę `part '….g.dart'`, a nie dwie. Ten sam `build.yaml` wyłącza generator dla katalogu `test/` (poza `test/integration/`), więc `@riverpod` w zwykłym pliku testu nie wygeneruje providera. Providery do testów deklaruj w `lib/` albo ręcznie.

Jak działa taki generator od środka (adnotacje, `GeneratorForAnnotation`, części współdzielone i `combining_builder`), opisuje tutorial generowania kodu w Darcie: [Jak działa build_runner](https://github.com/kamil-krawczyk/dart_codegen_tutorial/blob/main/01-build-runner/01-jak-dziala-build-runner.md) i [source_gen i adnotacje](https://github.com/kamil-krawczyk/dart_codegen_tutorial/blob/main/02-wlasne-generatory/03-source-gen-adnotacje.md). W drugim z nich piszesz generator, który działa na tej samej zasadzie co `riverpod_generator`.

Podczas pracy z generatorem trzymaj w osobnym terminalu `dart run build_runner watch` ([moduł 0.2](../00-start/02-projekt.md#5-build_runner)). Każda zmiana sygnatury (nowy parametr, `keepAlive`, zmiana typu zwracanego) wymaga ponownego wygenerowania, a dopóki go nie ma, analizator pokazuje błędy w kodzie, który korzysta z providera.

## Ćwiczenia

### Ćwiczenie 1: Licznik bez `keepAlive` (Przewidź wynik)

W `lib/m1_5/licznik.dart` zamieniasz `@Riverpod(keepAlive: true)` przy `Zrobione` na `@riverpod` i uruchamiasz generator. Który test w `test/m1_5/licznik_test.dart` przestanie przechodzić i dlaczego? Czy zmieni się coś w aplikacji, w której ekran licznika obserwuje `zrobioneProvider` przez cały czas?

<details>
<summary>Odpowiedź</summary>

Przestanie przechodzić trzeci test, `bez słuchaczy: licznik zostaje, postęp znika`. Po `container.pump()` `zrobioneProvider` też zostanie usunięty, więc lista żywych providerów będzie pusta, a kolejny odczyt licznika da 0, nie 1. Dwa pierwsze testy przejdą: wszystkie odczyty są w tym samym zdarzeniu, zanim planista usunie provider. Tak samo zachowuje się ręczny `NotifierProvider.autoDispose` (test `read notifiera autoDispose bez słuchacza: stan ginie` w `test/m1_4/fakty_test.dart`). W aplikacji, w której ekran przez cały czas obserwuje licznik, nic się nie zmieni. Zmieni się, gdy ekran zostanie zamknięty: licznik zacznie od 0. Właśnie dlatego ten błąd łatwo przeoczyć.

</details>

### Ćwiczenie 2: Strona listy z generatorem (Zadanie)

Przepisz rodzinę `stronaZadanProvider` z ćwiczenia 2 modułu 1.4 na generator, w pliku `lib/m1_5/cwiczenie_strona.dart`. Zamiast rekordu użyj dwóch parametrów nazwanych: `stronaZadanProvider(od: 1, ile: 2)`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_5/cwiczenie_strona.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../m1_2/zadanie.dart';
import 'zadania.dart';

part 'cwiczenie_strona.g.dart';

/// Fragment listy zadań. Dwa parametry: generator sam porówna oba.
@riverpod
Future<List<Zadanie>> stronaZadan(
  Ref ref, {
  required int od,
  required int ile,
}) async {
  final wszystkie = await ref.watch(repozytoriumProvider).pobierz();
  return wszystkie.skip(od).take(ile).toList();
}
```

Parametry po `ref` (pozycyjne i nazwane) stają się parametrami wywołania rodziny. Wygenerowana metoda `call` pakuje je w rekord: `StronaZadanProvider._(argument: (od: od, ile: ile), from: this)`, a `==` porównuje ten rekord. To dokładnie rozwiązanie z modułu 1.4, tylko bez pisania typu rekordu. `@riverpod` bez `keepAlive` daje `autoDispose`, którego wymagało tamto ćwiczenie. Test w `test/m1_5/cwiczenia_test.dart` sprawdza zadania 2 i 3, równość providerów z tymi samymi argumentami i jedno zapytanie do serwera.

</details>

### Ćwiczenie 3: Trwały postęp (Przewidź wynik)

Ktoś zmienia w `lib/m1_5/licznik.dart` adnotację przy `postep` na `@Riverpod(keepAlive: true)`, „żeby postęp nie przeliczał się po każdym powrocie na ekran”. Kod się kompiluje, testy przechodzą. Co powie `flutter analyze` z `riverpod_lint` i dlaczego to ma sens?

<details>
<summary>Odpowiedź</summary>

Ostrzeżenie `only_use_keep_alive_inside_keep_alive` przy `ref.watch(celProvider)`: „If a provider is declared as `keepAlive`, it can only use providers that are also declared as `keepAlive`. Either stop marking this provider as `keepAlive` or mark the used provider as `keepAlive` too”. `postep` obserwuje `celProvider`, który jest `autoDispose`. Trwały `postep` byłby jego słuchaczem przez cały czas, więc `celProvider` też nigdy by nie zniknął, choć deklaracja mówi coś innego. Reguła wymaga, żeby to było napisane wprost: albo `postep` zostaje `autoDispose`, albo `cel` też dostaje `keepAlive: true`. `zrobioneProvider` jest już `keepAlive`, więc przy nim uwagi nie ma. Komunikat pochodzi z próbnego pliku z takim providerem, sprawdzonego `flutter analyze`.

</details>

### Ćwiczenie 4: Lista z serwera z generatorem (Zadanie)

Przepisz `ZadaniaSerwera` i `zadaniaSerweraProvider` z modułu 1.3 na generator w pliku `lib/m1_5/cwiczenie_zadania_serwera.dart`. Zachowaj strategię `ponawiajBledySerwera` i to, że lista żyje przez cały czas działania aplikacji. Repozytorium weź z `lib/m1_5/zadania.dart`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_5/cwiczenie_zadania_serwera.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/zadania_serwera.dart' show ponawiajBledySerwera;
import 'zadania.dart';

part 'cwiczenie_zadania_serwera.g.dart';

/// ZadaniaSerwera z modułu 1.3, zapisane z adnotacją.
@Riverpod(keepAlive: true, retry: ponawiajBledySerwera)
class ZadaniaSerwera extends _$ZadaniaSerwera {
  @override
  Future<List<Zadanie>> build() {
    return ref.watch(repozytoriumProvider).pobierz();
  }

  Future<void> dodaj(String tytul) async {
    final nowe = await ref.read(repozytoriumProvider).dodaj(tytul);
    if (!ref.mounted) return;
    state = AsyncData([...state.requireValue, nowe]);
  }

  Future<void> przelacz(int id) async {
    final zmienione = await ref.read(repozytoriumProvider).przelacz(id);
    if (!ref.mounted) return;
    state = AsyncData([
      for (final z in state.requireValue) z.id == id ? zmienione : z,
    ]);
  }

  Future<void> usun(int id) async {
    await ref.read(repozytoriumProvider).usun(id);
    if (!ref.mounted) return;
    state = AsyncData([
      for (final z in state.requireValue)
        if (z.id != id) z,
    ]);
  }
}
```

Metody są bez zmian, zmieniła się tylko deklaracja: adnotacja z `keepAlive: true` (ręczny provider z modułu 1.3 nie był `autoDispose`) i `retry`, klasa bazowa `_$ZadaniaSerwera` zamiast `AsyncNotifier<List<Zadanie>>` i brak osobnej zmiennej z providerem. Nazwa providera wynika z nazwy klasy: `ZadaniaSerwera` daje `zadaniaSerweraProvider`, więc ekran z modułu 1.3 po zmianie importu działałby bez zmian w kodzie. Testy w `test/m1_5/cwiczenia_test.dart` sprawdzają dodawanie, przełączanie, usuwanie i 4 próby przy zawsze zawodnym serwerze.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `flutter pub add riverpod_annotation dev:riverpod_generator` | dodaje adnotacje i generator | raz na projekt |
| `part 'plik.g.dart';` | dołącza wygenerowany kod | każdy plik z `@riverpod` |
| `@riverpod T x(Ref ref)` | provider z funkcji: `xProvider` | wartości wyliczane, `Future`, `Stream` |
| `@riverpod class X extends _$X { T build() … }` | provider z klasy: `xProvider`, `.notifier` | stan z metodami |
| `@Riverpod(keepAlive: true)` | wyłącza domyślne `autoDispose` | stan aplikacji, repozytoria, listy |
| `@Riverpod(retry: f)` | strategia ponawiania | jak `retry:` w module 1.3 |
| parametry po `ref` / w `build(…)` | rodzina; argumenty wywołania | `xProvider(1)`, `xProvider(od: 1, ile: 2)` |
| pole o nazwie parametru w notifierze | argument rodziny | `id` w metodach |
| `dart run build_runner build` / `watch` | generuje `*.g.dart` | po każdej zmianie sygnatury |
| `plugins: riverpod_lint: ^3.2.0` | włącza `riverpod_lint` | w `analysis_options.yaml` |
| `// ignore: riverpod_lint/reguła` | wyłącza uwagę wtyczki | celowe odstępstwa |

## Podsumowanie

1. `riverpod_generator` tworzy providery z funkcji i klas z adnotacją `@riverpod`. Rodzaj providera, typy i to, czy to rodzina, wynikają z sygnatury.
2. Wygenerowane providery są domyślnie `autoDispose`, odwrotnie niż ręczne. Stan, który ma przetrwać zamknięcie ekranów, dostaje `@Riverpod(keepAlive: true)`.
3. Rodzina to funkcja albo `build` z parametrami. Kilka parametrów generator pakuje w rekord, a w notifierze argument jest dostępny jako pole o nazwie parametru.
4. Mechanizmy pod spodem są te same co przy ręcznym zapisie: kontener, `ref`, cykl życia, ponawianie. Ekrany nie odróżniają providera ręcznego od wygenerowanego. Wygenerowany provider ma własną klasę, czytelne `toString` i przelicza się przy hot reload po zmianie kodu.
5. `riverpod_lint` 3.2.0 włącza się w sekcji `plugins` pliku `analysis_options.yaml`. Jego uwagi pokazują `flutter analyze`, `dart analyze` i edytor, a wyłącza się je komentarzem `// ignore: riverpod_lint/reguła`.
6. Od modułu 2.1 tutorial deklaruje providery generatorem.
