---
id: "1.3"
title: "Dane asynchroniczne: FutureProvider, AsyncNotifier i AsyncValue"
difficulty: "intermediate"
section: "01-podstawy"
prerequisites:
  - "Notifier i niezmienny stan z freezed"
---

# 1.3 Dane asynchroniczne: `FutureProvider`, `AsyncNotifier` i `AsyncValue`

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Notifier i niezmienny stan z freezed](02-notifier-freezed.md); z tutorialu podstaw [Dane asynchroniczne: FutureBuilder i StreamBuilder](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/05-async/01-dane-asynchroniczne.md)
- **Cele nauki:**
  1. Pobierać dane przez `FutureProvider` i pokazywać ładowanie, błąd i dane na podstawie `AsyncValue`
  2. Odświeżać dane przez `ref.invalidate` i `ref.refresh`, pokazując w tym czasie stare dane
  3. Rozumieć automatyczne ponawianie w Riverpodzie 3, widzieć je w interfejsie, konfigurować i wyłączać
  4. Pisać `AsyncNotifier`, który ładuje listę z serwera i zmienia ją metodami
  5. Zabezpieczać metody asynchroniczne przez `ref.mounted`

---

Tutorial podstaw kończył moduł o danych asynchronicznych listą problemów, których `FutureBuilder` sam nie rozwiązuje: współdzielenie danych między ekranami, odświeżanie po zmianie, pamięć podręczna i podmiana danych w testach. W tym module rozwiążesz je providerami. Wzorzec „czekanie, błąd, dane” zostaje, zmienia się to, kto trzyma `Future`: nie widget, tylko provider w kontenerze.

Zadania przestają żyć w pamięci notifiera. Przychodzą z udawanego serwera, który odpowiada z opóźnieniem i czasem zawodzi. Najpierw zbudujesz ekran tylko do odczytu na `FutureProvider`, potem pełną listę na `AsyncNotifier`, w której dodawanie, przełączanie i usuwanie idą przez serwer.

## 1. Udawany serwer

Repozytorium udaje serwer z [tutorialu backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/02-modele-json.md). Dane trzyma w pamięci jako mapy JSON z angielskimi kluczami (`title`, `done`), a na zewnątrz oddaje obiekty `Zadanie` z [modułu 1.2](02-notifier-freezed.md), utworzone przez `Zadanie.fromJson`. Każda operacja przechodzi przez `_odpowiedz`: czeka (domyślnie 0,8 s), a potem z prawdopodobieństwem `szansaBledu` rzuca `BladSerwera`:

```dart nocheck
  Future<void> _odpowiedz() async {
    await Future<void>.delayed(opoznienie);
    if (_los.nextDouble() < szansaBledu) throw const BladSerwera();
  }
```

Błąd jest losowy w aplikacji, ale sterowalny. `nextDouble()` zwraca liczbę z przedziału [0, 1), więc `szansaBledu: 0` znaczy „nigdy”, a `1` znaczy „zawsze”. Testy używają tylko tych dwóch wartości i są w pełni powtarzalne. W aplikacji szansę ustawiasz przy uruchomieniu, tak jak język i motyw: `--dart-define=SZANSA_BLEDU=1`. Bez tej opcji wynosi 0,25.

`BladSerwera` implementuje `Exception`, a nie `Error`. To ma znaczenie, bo Riverpod ponawia wyjątki, ale nie błędy programisty (sekcja 4). Licznik `liczbaPobran` przyda się, żeby zobaczyć ponawianie w testach.

Repozytorium udostępnia zwykły `Provider`, jak obiekt usługi z [modułu 0.1](../00-start/01-riverpod-w-pigulce.md#4-rodzaje-providerów). Dzięki temu test podmieni je przez `repozytoriumProvider.overrideWithValue(...)` na wersję bez opóźnienia albo zawsze zawodną. Utwórz `lib/m1_3/repozytorium.dart`:

<details><summary>Pełny plik: <code>lib/m1_3/repozytorium.dart</code> (77 linii)</summary>

```dart
// plik: lib/m1_3/repozytorium.dart
import 'dart:math';

import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';

/// Błąd udawanego serwera. To Exception, więc Riverpod będzie go ponawiać.
class BladSerwera implements Exception {
  const BladSerwera();

  @override
  String toString() => 'BladSerwera: serwer nie odpowiada';
}

/// Udawany serwer zadań: dane w pamięci w postaci JSON, opóźnienie
/// i błędy z zadanym prawdopodobieństwem.
class RepozytoriumZadan {
  RepozytoriumZadan({
    this.opoznienie = const Duration(milliseconds: 800),
    this.szansaBledu = 0,
    Random? los,
  }) : _los = los ?? Random();

  final Duration opoznienie;

  /// Od 0 (nigdy nie zawodzi) do 1 (zawodzi zawsze).
  double szansaBledu;

  final Random _los;
  var _nastepneId = 4;
  final _wiersze = <Map<String, Object?>>[
    {'id': 1, 'title': 'Kupić mleko', 'done': false},
    {'id': 2, 'title': 'Napisać testy', 'done': true},
    {'id': 3, 'title': 'Umyć okna', 'done': false},
  ];

  /// Ile razy wywołano pobierz(). Tylko do obserwacji ponawiania.
  var liczbaPobran = 0;

  Future<void> _odpowiedz() async {
    await Future<void>.delayed(opoznienie);
    if (_los.nextDouble() < szansaBledu) throw const BladSerwera();
  }

  Future<List<Zadanie>> pobierz() async {
    liczbaPobran++;
    await _odpowiedz();
    return [for (final wiersz in _wiersze) Zadanie.fromJson(wiersz)];
  }

  Future<Zadanie> dodaj(String tytul) async {
    await _odpowiedz();
    final wiersz = {'id': _nastepneId++, 'title': tytul, 'done': false};
    _wiersze.add(wiersz);
    return Zadanie.fromJson(wiersz);
  }

  Future<Zadanie> przelacz(int id) async {
    await _odpowiedz();
    final wiersz = _wiersze.firstWhere((w) => w['id'] == id);
    wiersz['done'] = wiersz['done'] != true;
    return Zadanie.fromJson(wiersz);
  }

  Future<void> usun(int id) async {
    await _odpowiedz();
    _wiersze.removeWhere((w) => w['id'] == id);
  }
}

/// Szansa błędu z --dart-define=SZANSA_BLEDU=0.5; domyślnie 0,25.
double szansaBleduUruchomienia() =>
    double.tryParse(const String.fromEnvironment('SZANSA_BLEDU')) ?? 0.25;

final repozytoriumProvider = Provider<RepozytoriumZadan>((ref) {
  return RepozytoriumZadan(szansaBledu: szansaBleduUruchomienia());
});
```

</details>

## 2. `FutureProvider` i `AsyncValue`

Zacznij od tekstów całego modułu. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "asyncTytul": "Zadania z serwera",
  "@asyncTytul": {"description": "Tytuł paska aplikacji w przykładach modułu 1.3"},
  "asyncOdswiez": "Odśwież",
  "@asyncOdswiez": {"description": "Podpowiedź przycisku odświeżania listy (moduł 1.3)"},
  "asyncPonawiam": "Serwer nie odpowiada. Ponawiam…",
  "@asyncPonawiam": {"description": "Pod wskaźnikiem ładowania, gdy Riverpod ponawia nieudane pobranie (moduł 1.3)"},
  "asyncBladLadowania": "Nie udało się pobrać zadań",
  "@asyncBladLadowania": {"description": "Komunikat błędu pobierania listy (moduł 1.3)"},
  "asyncSprobujPonownie": "Spróbuj ponownie",
  "@asyncSprobujPonownie": {"description": "Przycisk ponowienia po błędzie (moduł 1.3)"},
  "asyncPusto": "Brak zadań",
  "@asyncPusto": {"description": "Serwer zwrócił pustą listę (moduł 1.3)"},
  "asyncBladZapisu": "Serwer nie odpowiada. Zmiana nie została zapisana.",
  "@asyncBladZapisu": {"description": "SnackBar po nieudanym dodaniu, przełączeniu lub usunięciu zadania (moduł 1.3)"},
  "asyncBladOdswiezania": "Nie udało się odświeżyć listy. Widzisz ostatnie pobrane dane.",
  "@asyncBladOdswiezania": {"description": "SnackBar, gdy odświeżenie się nie powiodło, ale stara lista została (moduł 1.3)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "asyncTytul": "Tasks from the server",
  "asyncOdswiez": "Refresh",
  "asyncPonawiam": "The server is not responding. Retrying…",
  "asyncBladLadowania": "Could not load tasks",
  "asyncSprobujPonownie": "Try again",
  "asyncPusto": "No tasks",
  "asyncBladZapisu": "The server is not responding. The change was not saved.",
  "asyncBladOdswiezania": "Could not refresh the list. You are seeing the last loaded data."
```

Po zapisaniu: `flutter gen-l10n`. Ekran zadań w sekcji 7 używa też kluczy `notifierNoweZadanie`, `notifierDodaj` i `notifierUsun` z modułu 1.2.

`FutureProvider` to provider, którego funkcja zwraca `Future`. Deklaracja wygląda prawie jak zwykły `Provider`:

```dart nocheck
final zadaniaZSerweraProvider = FutureProvider<List<Zadanie>>((ref) {
  return ref.watch(repozytoriumProvider).pobierz();
});
```

Różnica jest w tym, co dostaje obserwator. `ref.watch(zadaniaZSerweraProvider)` nie zwraca `List<Zadanie>`, bo listy na początku jeszcze nie ma. Zwraca `AsyncValue<List<Zadanie>>`: wartość, która opisuje stan operacji asynchronicznej. To ten sam wzorzec co `AsyncSnapshot` z `FutureBuilder`, ale z ważną różnicą: `AsyncValue` jest klasą `sealed` z trzema podtypami, więc obsłużysz go wyczerpującym `switch`, jak unię z modułu 1.2:

- `AsyncLoading`: trwa ładowanie;
- `AsyncData`: są dane, w polu `value`;
- `AsyncError`: operacja się nie powiodła, w polach `error` i `stackTrace`.

Ekran podglądu zamienia każdy stan na inny widok:

```dart nocheck
            child: switch (stan) {
              AsyncData(:final value) => ListaPodgladu(zadania: value),
              AsyncError() => WidokBledu(
                onPonow: () => ref.invalidate(zadaniaZSerweraProvider),
              ),
```

Gałąź `AsyncLoading()` pokazuje kółko postępu, a pod nim tekst „Ponawiam…”, gdy trwa ponawianie (sekcja 4). `WidokBledu` to ikona, komunikat i przycisk „Spróbuj ponownie”. Komunikat pochodzi z ARB, a nie z `error.toString()`: treść wyjątku jest dla programisty, nie dla użytkownika. Klasy `ListaPodgladu` i `WidokBledu` są zwykłymi `StatelessWidget`, bo dostają wszystko przez konstruktor. `WidokBledu` przyda się też w sekcji 7. Utwórz `lib/m1_3/podglad.dart`:

<details><summary>Pełny plik: <code>lib/m1_3/podglad.dart</code> (117 linii)</summary>

```dart
// plik: lib/m1_3/podglad.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../m1_2/zadanie.dart';
import '../wspolne/aplikacja.dart';
import 'repozytorium.dart';

/// Lista zadań pobrana z serwera. Tylko do odczytu.
final zadaniaZSerweraProvider = FutureProvider<List<Zadanie>>((ref) {
  return ref.watch(repozytoriumProvider).pobierz();
});

void main() {
  runApp(
    const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranPodgladu())),
  );
}

class EkranPodgladu extends ConsumerWidget {
  const EkranPodgladu({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final stan = ref.watch(zadaniaZSerweraProvider);
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.asyncTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.asyncOdswiez,
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(zadaniaZSerweraProvider),
          ),
        ],
      ),
      body: Column(
        children: [
          // Odświeżanie: stare dane zostają, a nad nimi pasek postępu.
          if (stan.isLoading && stan.hasValue) const LinearProgressIndicator(),
          Expanded(
            child: switch (stan) {
              AsyncData(:final value) => ListaPodgladu(zadania: value),
              AsyncError() => WidokBledu(
                onPonow: () => ref.invalidate(zadaniaZSerweraProvider),
              ),
              AsyncLoading() => Center(
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    const CircularProgressIndicator(),
                    if (stan.retrying) ...[
                      const SizedBox(height: 16),
                      Text(context.l10n.asyncPonawiam),
                    ],
                  ],
                ),
              ),
            },
          ),
        ],
      ),
    );
  }
}

class ListaPodgladu extends StatelessWidget {
  const ListaPodgladu({super.key, required this.zadania});

  final List<Zadanie> zadania;

  @override
  Widget build(BuildContext context) {
    if (zadania.isEmpty) return Center(child: Text(context.l10n.asyncPusto));
    return ListView(
      children: [
        for (final z in zadania)
          ListTile(
            key: ValueKey(z.id),
            leading: Icon(
              z.zrobione ? Icons.check_circle : Icons.radio_button_unchecked,
            ),
            title: Text(z.tytul),
          ),
      ],
    );
  }
}

/// Komunikat błędu z przyciskiem ponowienia. Używa go też ekran_zadan.dart.
class WidokBledu extends StatelessWidget {
  const WidokBledu({super.key, required this.onPonow});

  final VoidCallback onPonow;

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(Icons.cloud_off, size: 48, color: motyw.colorScheme.error),
          const SizedBox(height: 16),
          Text(
            context.l10n.asyncBladLadowania,
            style: motyw.textTheme.titleMedium,
          ),
          const SizedBox(height: 16),
          FilledButton.tonal(
            onPressed: onPonow,
            child: Text(context.l10n.asyncSprobujPonownie),
          ),
        ],
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m1_3/podglad.dart
```

Przez 0,8 s widać kółko, potem trzy zadania. Przy domyślnej szansie błędu co czwarte pobranie się nie udaje, ale zwykle tego nie zauważysz. Dlaczego, wyjaśnia sekcja 4.

### Jak to działa

Przy pierwszym `ref.watch` kontener wywołuje funkcję providera, dostaje `Future` i od razu ustawia stan `AsyncLoading`. Gdy `Future` się zakończy, stan zmienia się na `AsyncData` z listą albo `AsyncError` z wyjątkiem, a obserwatorzy dostają powiadomienie. Wynik zostaje w kontenerze. Drugi ekran, który obserwuje ten sam provider, nie pobiera danych ponownie, tylko dostaje gotowe `AsyncData`. To odpowiedź na dwa problemy z tutorialu podstaw: współdzielenie i pamięć podręczną. Nie ma też pułapki „`Future` tworzony w `build`”: widget nie tworzy `Future`, tylko obserwuje provider, a ten wywołuje funkcję raz.

Poza podtypami `AsyncValue` ma pola, które działają w każdym stanie. Przydadzą się w następnych sekcjach:

| Pole | Co zwraca |
|---|---|
| `value` | dane albo `null`, gdy ich nie ma. W stanie ładowania i błędu zwraca **poprzednie** dane, jeśli były |
| `hasValue` | czy `value` jest dostępne |
| `isLoading` | czy trwa ładowanie, także wtedy, gdy są już (stare) dane |
| `hasError`, `error` | czy był błąd i jaki |
| `requireValue` | dane; w stanie błędu rzuca `ProviderException` z błędem w środku, w stanie ładowania `AsyncValueIsLoadingException` |
| `retrying` | czy Riverpod właśnie ponawia nieudane ładowanie |

`value` zmieniło się w Riverpodzie 3. W wersji 2 rzucało wyjątek w stanie błędu, a do bezpiecznego odczytu służyło `valueOrNull`. W wersji 3 `valueOrNull` usunięto, a `value` zwraca `null`, gdy danych nie ma („`AsyncValue.value` now returns `null` during errors”, `CHANGELOG.md` pakietu `riverpod`). Przykłady z sieci z `valueOrNull` są pisane dla wersji 2.

Zamiast `switch` możesz użyć metody `when(data: …, error: …, loading: …)`. Robi to samo, ale ma ustawienia domyślne, o których warto wiedzieć, zanim po nią sięgniesz (następna sekcja).

## 3. Odświeżanie: `invalidate`, `refresh` i stare dane

Przycisk odświeżania w pasku aplikacji i przycisk „Spróbuj ponownie” wywołują `ref.invalidate(zadaniaZSerweraProvider)`. `invalidate` oznacza provider jako nieaktualny. Kontener przelicza go przy najbliższym odczycie albo na końcu klatki, a kilka wywołań `invalidate` w tej samej klatce daje jedno przeliczenie. Funkcja providera wykonuje się ponownie, a `repozytorium.pobierz()` idzie do serwera jeszcze raz.

Druga metoda, `ref.refresh(provider)`, przelicza provider od razu i zwraca nową wartość. Jest oznaczona `@useResult`, więc gdy wyniku nie używasz, analizator ostrzega (ćwiczenie 3). Reguła z dokumentacji Riverpoda: jeśli nie potrzebujesz wyniku, używaj `invalidate`. `refresh` przydaje się z `RefreshIndicator` (gest „pociągnij, żeby odświeżyć”), który potrzebuje `Future` do czekania: `onRefresh: () => ref.refresh(zadaniaZSerweraProvider.future)`. `.future` to widok providera, który zamiast `AsyncValue` daje `Future` z danymi.

> **Na desktopie:** gest „pociągnij, żeby odświeżyć” nie działa myszą. Przeciąganie myszą nie przewija list na desktopie i w przeglądarce (`ScrollBehavior.dragDevices`, opisane w module [Listy i siatki](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/01-widgety/03-listy.md) tutorialu podstaw), więc `RefreshIndicator` nie ma czego „pociągnąć”. Dlatego przykłady mają przycisk odświeżania w pasku aplikacji.

Co widzi ekran po kliknięciu „Odśwież”? Stan **nie** wraca do pustego `AsyncLoading`. Riverpod zachowuje poprzednie dane i tylko zaznacza, że trwa ładowanie. Poniższa tabela pokazuje stany, które sprawdza test `test/m1_3/fakty_test.dart`:

| Sytuacja | Typ | `isLoading` | `value` |
|---|---|---|---|
| pierwsze ładowanie | `AsyncLoading` | `true` | `null` |
| dane | `AsyncData` | `false` | lista |
| odświeżanie (`invalidate`, `refresh`) | `AsyncData` | `true` | stara lista |
| przeliczenie po zmianie obserwowanego providera | `AsyncLoading` | `true` | stara lista |
| błąd, wcześniej bez danych | `AsyncError` | `false` | `null` |
| błąd odświeżania | `AsyncError` | `false` | stara lista |

Podczas odświeżania stan jest więc nadal `AsyncData`, a `switch` w ekranie podglądu dalej pokazuje listę. Żeby użytkownik widział, że coś się dzieje, ekran dokłada nad listą cienki pasek postępu, gdy trwa ładowanie, a dane już są:

```dart nocheck
          // Odświeżanie: stare dane zostają, a nad nimi pasek postępu.
          if (stan.isLoading && stan.hasValue) const LinearProgressIndicator(),
```

Dwa wiersze tabeli różnią się typem, choć w obu są stare dane i trwa ładowanie. Riverpod rozróżnia **odświeżenie** (ręczne `invalidate` albo `refresh`; pole `isRefreshing`) i **przeliczenie** (zmienił się provider obserwowany przez `ref.watch`, więc dane mogą być nieaktualne; pole `isReloading`). Dlatego `when` ma dwa ustawienia: `skipLoadingOnRefresh` (domyślnie `true`, przy odświeżeniu pokazuje dane) i `skipLoadingOnReload` (domyślnie `false`, przy przeliczeniu woła `loading`). `switch` po typach zachowuje się tak samo jak `when` z ustawieniami domyślnymi.

## 4. Automatyczne ponawianie

Uruchom podgląd z serwerem, który zawsze zawodzi:

```console
$ flutter run -d chrome -t lib/m1_3/podglad.dart --dart-define=SZANSA_BLEDU=1
```

Ekran błędu nie pojawia się od razu. Najpierw kręci się kółko z napisem „Serwer nie odpowiada. Ponawiam…”:

![Ekran „Zadania z serwera” w ciemnym motywie: kółko postępu i napis „Serwer nie odpowiada. Ponawiam…”](img/m1_3_ponawianie_ciemny.png)

Dopiero po mniej więcej 47 sekundach zobaczysz widok błędu:

![Ten sam ekran po 47 sekundach: ikona chmury, napis „Nie udało się pobrać zadań” i przycisk „Spróbuj ponownie”](img/m1_3_blad_ciemny.png)

### Jak to działa

[Moduł 0.1](../00-start/01-riverpod-w-pigulce.md#5-riverpod-3-a-riverpod-2) zapowiadał, że Riverpod 3 sam ponawia providery, które rzuciły wyjątek. Teraz widać, jak to wygląda w interfejsie. Domyślna strategia (`ProviderContainer.defaultRetry`) robi do 10 ponowień z przerwami 200 ms, 400 ms, 800 ms, 1,6 s, 3,2 s i dalej po 6,4 s. Przerwy sumują się do 38,2 s, a do tego 11 prób po 0,8 s opóźnienia serwera: razem 47 s. Test `test/m1_3/podglad_test.dart` sprawdza, że po 46 s ekran błędu jeszcze się nie pojawia, a po 48 s już tak, i że serwer dostał 11 zapytań.

Przez cały ten czas provider jest w stanie **`AsyncLoading`**, a nie `AsyncError`. Błąd ostatniej próby jest dostępny (`hasError` zwraca `true`), a `retrying` mówi, że zaplanowano kolejną próbę. Ekran podglądu sprawdza to pole w gałęzi ładowania i pokazuje napis „Ponawiam…”. Dopiero gdy strategia zwróci `null` („nie ponawiaj”), stan zmienia się na `AsyncError` z `retrying` równym `false`.

Dlatego przy szansie błędu 0,25 nie widzisz błędów: nieudane pobranie jest po 200 ms ponawiane i zwykle druga próba się udaje. Dla użytkownika to tylko dłuższe ładowanie.

> **Pułapka:** `switch` po typach chowa stare dane, gdy odświeżenie się nie uda. Załaduj listę w podglądzie, wywołaj odświeżenie przy zawodnym serwerze, a lista zniknie i pojawi się kółko z „Ponawiam…”. Podczas ponawiania stan to `AsyncLoading` z poprzednią wartością w `value`, więc wygrywa gałąź `AsyncLoading()`. Test `nieudane odświeżenie: switch po typach chowa stare dane` w `test/m1_3/podglad_test.dart` to pokazuje. Ekran w sekcji 7 sprawdza najpierw, czy są dane, i tego problemu nie ma.

### Własna strategia albo żadna

Czy 47 s czekania to dobry pomysł, zależy od aplikacji. Strategię ustawiasz parametrem `retry` w trzech miejscach: w `ProviderScope` (dla całej aplikacji), w `ProviderContainer` (np. w teście) albo w deklaracji pojedynczego providera. Wygrywa najbardziej szczegółowe ustawienie: provider, potem kontener, potem strategia domyślna. `retry` to funkcja, która dostaje numer ponowienia (od 0) i błąd, a zwraca przerwę przed kolejną próbą albo `null`, gdy ma nie ponawiać.

Lista zadań z sekcji 5 dostanie strategię krótszą i bardziej wybiórczą: tylko błędy serwera, najwyżej 3 razy, co sekundę. Funkcja trafi do pliku `lib/m1_3/zadania_serwera.dart`:

```dart nocheck
/// Ponawiaj tylko błędy serwera: najwyżej 3 razy, co sekundę.
Duration? ponawiajBledySerwera(int proba, Object blad) {
  if (blad is! BladSerwera || proba >= 3) return null;
  return const Duration(seconds: 1);
}
```

Ponawianie wyłączasz funkcją, która zawsze zwraca `null`, np. dla całej aplikacji: `ProviderScope(retry: (_, _) => null, child: …)`. Tak robi część testów w `test/m1_3/fakty_test.dart`, żeby błąd pojawiał się od razu.

> **Pułapka:** w Riverpodzie 3.5.0 licznik ponowień nie zeruje się ani po udanym ładowaniu, ani po ręcznym `invalidate`. Zeruje go przeliczenie wywołane zmianą obserwowanego providera (`ProviderElement.buildState` w `riverpod/lib/src/core/element.dart`), `invalidate` z parametrem `asReload: true` i usunięcie providera ([moduł 1.4](04-rodziny-cykl-zycia.md#8-cykl-życia-a-licznik-ponowień)). Bez nich limit z `retry` dotyczy całego życia providera, a nie jednego ładowania. Gdy w podglądzie po 47 s klikniesz „Spróbuj ponownie” i serwer nadal nie działa, błąd pojawi się po jednej próbie, bez ponawiania. Test `licznik prób nie zeruje się po udanym ładowaniu` w `test/m1_3/fakty_test.dart` pokazuje, że tak samo jest po udanym ładowaniu w międzyczasie.

## 5. `AsyncNotifier`: dane z serwera, które użytkownik zmienia

`FutureProvider` tylko pobiera. Lista zadań ma też metody: dodaj, przełącz, usuń. Do tego służy `AsyncNotifier`, asynchroniczny odpowiednik `Notifier` z modułu 1.2:

- `build()` zwraca `Future` ze stanem początkowym. Riverpod przed jego wywołaniem ustawia `AsyncLoading`, a po zakończeniu `AsyncData` albo `AsyncError`, dokładnie jak w `FutureProvider`.
- `state` ma typ `AsyncValue<List<Zadanie>>`, a nie samą listę.
- Metody są zwykle `async`: najpierw serwer, potem nowy stan.

W `build()` repozytorium czytasz przez `ref.watch`, a w metodach przez `ref.read`. To ta sama reguła co w widgetach: `build` ma się przeliczyć, gdy zmieni się zależność (np. test podmieni repozytorium), a metoda potrzebuje repozytorium tylko w chwili wywołania.

Każda metoda czeka na serwer, a dopiero potem ustawia nowy stan z listy, którą już ma. `state.requireValue` daje bieżącą listę; tu jest bezpieczne, bo metody wywołuje się z listy na ekranie, a ta istnieje tylko wtedy, gdy dane są załadowane. Po zakończeniu `await` metoda sprawdza `ref.mounted`. Co to daje, opisuje sekcja 6:

```dart nocheck
  Future<void> dodaj(String tytul) async {
    final nowe = await ref.read(repozytoriumProvider).dodaj(tytul);
    if (!ref.mounted) return;
    state = AsyncData([...state.requireValue, nowe]);
  }
```

Czego tu nie ma? Ustawiania `state = AsyncLoading()` na czas zapisu ani łapania błędów. Gdyby metoda ustawiła `AsyncLoading`, lista zniknęłaby z ekranu na czas każdego kliknięcia. Gdyby zamieniła błąd zapisu na `AsyncError` (np. przez `AsyncValue.guard`), cała lista zamieniłaby się w widok błędu z powodu jednego nieudanego dodania. Zamiast tego błąd leci do wywołującego: stan zostaje bez zmian, a widget, który wywołał metodę, pokazuje SnackBar (sekcja 7). Błędy *ładowania* listy dalej trafiają do `state` jako `AsyncError`, bo rzuca je `build()`.

Deklaracja providera wygląda jak dla `Notifier`, tylko z `AsyncNotifierProvider`, i dostaje strategię ponawiania z poprzedniej sekcji. Strategia dotyczy `build()`. Metody `dodaj`, `przelacz` i `usun` nie są ponawiane, bo ich błędy nie trafiają do stanu providera. Utwórz `lib/m1_3/zadania_serwera.dart`:

```dart
// plik: lib/m1_3/zadania_serwera.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';
import 'repozytorium.dart';

/// Lista zadań z serwera, którą użytkownik może też zmieniać.
class ZadaniaSerwera extends AsyncNotifier<List<Zadanie>> {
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

/// Ponawiaj tylko błędy serwera: najwyżej 3 razy, co sekundę.
Duration? ponawiajBledySerwera(int proba, Object blad) {
  if (blad is! BladSerwera || proba >= 3) return null;
  return const Duration(seconds: 1);
}

final zadaniaSerweraProvider =
    AsyncNotifierProvider<ZadaniaSerwera, List<Zadanie>>(
      ZadaniaSerwera.new,
      retry: ponawiajBledySerwera,
    );
```

Testy notifiera nie potrzebują ekranu. `await container.read(zadaniaSerweraProvider.future)` czeka, aż `build()` się zakończy, a `repozytoriumProvider.overrideWithValue(...)` podmienia serwer na szybki (`opoznienie: Duration.zero`). Cztery testy w `test/m1_3/zadania_serwera_test.dart` sprawdzają zmiany listy, nieudany zapis (wyjątek dla wywołującego, lista bez zmian), `ref.mounted` i ponawianie: przy zawsze zawodnym serwerze `build()` wykonuje się 4 razy (pierwsza próba i 3 ponowienia), potem stan to `AsyncError`.

## 6. `ref.mounted`: gdy provider zniknął w trakcie `await`

Metoda asynchroniczna może trwać dłużej niż życie providera. Użytkownik klika „Dodaj” i zamyka ekran, zanim serwer odpowie. Jeśli provider jest sprzątany razem z ekranem (`autoDispose`, [moduł 1.4](04-rodziny-cykl-zycia.md)), to po `await` notifier próbuje ustawić stan providera, którego już nie ma. Riverpod 3 traktuje to jako błąd: każde użycie `ref` albo `state` po usunięciu providera rzuca wyjątek:

```
Cannot use the Ref of AsyncNotifierProvider<Licznik, int>#36c6a after it has been disposed. This
typically happens if:
- A provider rebuilt, but the previous "build" was still pending and is still performing operations.
  You should therefore either use `ref.onDispose` to cancel pending work, or
  check `ref.mounted` after async gaps or anything that could invalidate the provider.
…
```

(Komunikat pochodzi z testu w `test/m1_3/fakty_test.dart`, stąd nazwa `Licznik`.) Komunikat sam podpowiada rozwiązanie. `ref.mounted` zwraca `false`, gdy provider został usunięty. Jest jedyną częścią `ref`, której wolno użyć po usunięciu („All ref and notifier methods besides "mounted" now throw if used after getting disposed.”, `CHANGELOG.md`). Dlatego każda metoda `ZadaniaSerwera` sprawdza go zaraz po `await` i kończy się po cichu, gdy providera już nie ma. Serwer zapisał zmianę, ale nie ma już stanu, który trzeba by zaktualizować.

W tym module provider żyje tak długo jak aplikacja, więc usunięcie zdarza się tylko przy zamknięciu kontenera. Test robi to wprost, w trakcie zapisu:

```dart nocheck
      await container.read(zadaniaSerweraProvider.future);
      final zapis = container.read(zadaniaSerweraProvider.notifier).dodaj('X');
      container.dispose();
      await zapis; // bez sprawdzenia ref.mounted: UnmountedRefException
```

Bez linii `if (!ref.mounted) return;` ten test kończy się wyjątkiem z komunikatem powyżej.

`ref.mounted` w notifierze i w `FutureProvider` zachowuje się nieco inaczej. Test w `test/m1_3/fakty_test.dart` sprawdza oba przypadki:

- **W `FutureProvider`** `ref` to parametr funkcji i należy do jednego wykonania. Gdy provider przeliczy się w trakcie `await` (np. przez `invalidate`), stary `ref` przestaje być aktywny: `ref.mounted` zwraca w nim `false`, choć provider istnieje. Dzięki temu stare wykonanie wie, że jego wynik nikogo już nie obchodzi.
- **W notifierze** `ref` to pole obiektu, który żyje tak długo jak provider, i zawsze wskazuje bieżące wykonanie `build`. Po przeliczeniu w trakcie metody `ref.mounted` zwraca `true`. `false` oznacza tylko, że provider został usunięty.

`ref.mounted` to odpowiednik `context.mounted` z widgetów: oba odpowiadają na pytanie „czy po `await` nadal jest dla kogo pracować”. Ekran w następnej sekcji używa obu.

Drugie narzędzie, `ref.onDispose(...)`, rejestruje funkcję wywoływaną przy usunięciu providera. Dokumentacja Riverpoda zaleca je, gdy da się przerwać samą operację (np. anulować zapytanie HTTP), bo zwalnia zasoby od razu, a `ref.mounted` pozwala operacji się skończyć i tylko pomija jej wynik. Więcej o cyklu życia w module 1.4.

## 7. Ekran zadań z serwera

Pełny ekran łączy wszystko z tego modułu. Trzy fragmenty są nowe w stosunku do podglądu.

**Kolejność gałęzi `switch`.** Pierwsza gałąź pyta nie o typ, tylko o to, czy są dane: wzorzec `AsyncValue(:final value?)` pasuje do każdego stanu, w którym `value` nie jest `null`. Stare dane zostają więc na ekranie podczas odświeżania, ponawiania i po nieudanym odświeżeniu, czyli w przypadku z pułapki w sekcji 4. Widok błędu pojawia się tylko dla błędu bez danych, gdy nic się już nie ładuje (`AsyncError(isLoading: false)`). Pozostałe przypadki (pierwsze ładowanie, ponawianie bez danych, ponowna próba po błędzie) pokazują kółko:

```dart nocheck
                  // Są dane, także stare: podczas odświeżania i ponawiania.
                  AsyncValue(:final value?) => ListView(
```

```dart nocheck
                  // Błąd bez danych i bez trwającej próby.
                  AsyncError(isLoading: false) => WidokBledu(
                    onPonow: () => ref.invalidate(zadaniaSerweraProvider),
                  ),
                  // Pierwsze ładowanie albo ponowna próba bez danych.
                  _ => const Center(child: CircularProgressIndicator()),
```

Tu gałąź `_` jest potrzebna, bo pierwsze dwa wzorce zależą od wartości pól, a nie tylko od typu, i kompilator nie może sprawdzić, że razem pokrywają wszystko.

**Nieudane odświeżenie przez `ref.listen`.** Skoro po nieudanym odświeżeniu lista zostaje, użytkownik powinien wiedzieć, że widzi stare dane. To efekt uboczny, więc obsługuje go `ref.listen` z modułu 1.1. Warunek łapie dokładnie ten przypadek: błąd, koniec prób, są dane:

```dart nocheck
    ref.listen(zadaniaSerweraProvider, (poprzedni, nowy) {
      if (nowy case AsyncError(isLoading: false, hasValue: true)) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text(context.l10n.asyncBladOdswiezania)),
        );
      }
    });
```

**Błędy zapisu.** Metody notifiera rzucają `BladSerwera` do wywołującego. Funkcja `zapisz` opakowuje wywołanie: czeka na nie, a przy błędzie pokazuje SnackBar. Po `await` sprawdza `context.mounted`, bo widget, który kliknięto (np. wiersz usuwanego zadania), mógł w tym czasie zniknąć z drzewa:

```dart nocheck
  try {
    await akcja();
  } on BladSerwera {
    if (!context.mounted) return;
```

Pole nowego zadania na czas zapisu wyłącza przycisk „Dodaj” (stan lokalny `_zapisuje` w `setState`), żeby podwójne kliknięcie nie dodało zadania dwa razy. Pole czyści się tylko po udanym zapisie, więc po błędzie wpisany tytuł zostaje i można spróbować ponownie. Utwórz `lib/m1_3/ekran_zadan.dart`:

<details><summary>Pełny plik: <code>lib/m1_3/ekran_zadan.dart</code> (167 linii)</summary>

```dart
// plik: lib/m1_3/ekran_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../m1_2/zadanie.dart';
import '../wspolne/aplikacja.dart';
import 'podglad.dart';
import 'repozytorium.dart';
import 'zadania_serwera.dart';

void main() {
  runApp(
    const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranZadanSerwera())),
  );
}

/// Wykonuje akcję na serwerze; gdy się nie uda, pokazuje SnackBar.
Future<void> zapisz(BuildContext context, Future<void> Function() akcja) async {
  try {
    await akcja();
  } on BladSerwera {
    if (!context.mounted) return;
    ScaffoldMessenger.of(context)
        .showSnackBar(SnackBar(content: Text(context.l10n.asyncBladZapisu)));
  }
}

class EkranZadanSerwera extends ConsumerWidget {
  const EkranZadanSerwera({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Odświeżenie nie powiodło się, ale stare dane zostały: powiedz o tym.
    ref.listen(zadaniaSerweraProvider, (poprzedni, nowy) {
      if (nowy case AsyncError(isLoading: false, hasValue: true)) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text(context.l10n.asyncBladOdswiezania)),
        );
      }
    });

    final stan = ref.watch(zadaniaSerweraProvider);
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.asyncTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.asyncOdswiez,
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(zadaniaSerweraProvider),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: Column(
            children: [
              const Padding(
                padding: EdgeInsets.all(16),
                child: PoleZadaniaSerwera(),
              ),
              if (stan.isLoading && stan.hasValue)
                const LinearProgressIndicator(),
              Expanded(
                child: switch (stan) {
                  // Są dane, także stare: podczas odświeżania i ponawiania.
                  AsyncValue(:final value?) => ListView(
                    children: [
                      for (final z in value)
                        WierszZadaniaSerwera(key: ValueKey(z.id), zadanie: z),
                    ],
                  ),
                  // Błąd bez danych i bez trwającej próby.
                  AsyncError(isLoading: false) => WidokBledu(
                    onPonow: () => ref.invalidate(zadaniaSerweraProvider),
                  ),
                  // Pierwsze ładowanie albo ponowna próba bez danych.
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

/// Pole nowego zadania. Na czas zapisu przycisk jest wyłączony.
class PoleZadaniaSerwera extends ConsumerStatefulWidget {
  const PoleZadaniaSerwera({super.key});

  @override
  ConsumerState<PoleZadaniaSerwera> createState() => _PoleZadaniaSerweraState();
}

class _PoleZadaniaSerweraState extends ConsumerState<PoleZadaniaSerwera> {
  final _kontroler = TextEditingController();
  var _zapisuje = false;

  @override
  void dispose() {
    _kontroler.dispose();
    super.dispose();
  }

  Future<void> _dodaj() async {
    final tytul = _kontroler.text.trim();
    if (tytul.isEmpty || _zapisuje) return;
    setState(() => _zapisuje = true);
    await zapisz(context, () async {
      await ref.read(zadaniaSerweraProvider.notifier).dodaj(tytul);
      if (mounted) _kontroler.clear();
    });
    if (mounted) setState(() => _zapisuje = false);
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Expanded(
          child: TextField(
            controller: _kontroler,
            decoration: InputDecoration(
              labelText: context.l10n.notifierNoweZadanie,
            ),
            onSubmitted: (_) => _dodaj(),
          ),
        ),
        const SizedBox(width: 8),
        FilledButton.icon(
          onPressed: _zapisuje ? null : _dodaj,
          icon: const Icon(Icons.add),
          label: Text(context.l10n.notifierDodaj),
        ),
      ],
    );
  }
}

class WierszZadaniaSerwera extends ConsumerWidget {
  const WierszZadaniaSerwera({super.key, required this.zadanie});

  final Zadanie zadanie;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return CheckboxListTile(
      controlAffinity: ListTileControlAffinity.leading,
      value: zadanie.zrobione,
      onChanged: (_) => zapisz(
        context,
        () => ref.read(zadaniaSerweraProvider.notifier).przelacz(zadanie.id),
      ),
      title: Text(zadanie.tytul),
      secondary: IconButton(
        tooltip: context.l10n.notifierUsun,
        icon: const Icon(Icons.delete_outline),
        onPressed: () => zapisz(
          context,
          () => ref.read(zadaniaSerweraProvider.notifier).usun(zadanie.id),
        ),
      ),
    );
  }
}
```

</details>

```console
$ flutter run -d chrome -t lib/m1_3/ekran_zadan.dart --dart-define=SZANSA_BLEDU=0.5
```

Przy szansie 0,5 co drugie dodanie, przełączenie albo usunięcie kończy się SnackBarem, a lista się nie zmienia. Ładowanie listy zwykle się udaje, bo `build()` jest ponawiany. Testy w `test/m1_3/ekran_zadan_test.dart` sprawdzają oba scenariusze bez losowości: z serwerem, który działa (szansa 0), i z takim, który zawodzi zawsze (szansa 1).

## Ćwiczenia

### Ćwiczenie 1: Ile czekasz? (Przewidź wynik)

Uruchamiasz `ekran_zadan.dart` z `--dart-define=SZANSA_BLEDU=1`. Ile razy repozytorium dostanie zapytanie `pobierz` i po ilu mniej więcej sekundach zobaczysz widok błędu? Co się zmieni, gdy w deklaracji `zadaniaSerweraProvider` usuniesz parametr `retry`?

<details>
<summary>Odpowiedź</summary>

Strategia `ponawiajBledySerwera` pozwala na 3 ponowienia co sekundę. Zapytań będzie 4 (pierwsze i 3 ponowienia), a czas to 4 × 0,8 s pracy serwera i 3 × 1 s przerwy, razem 6,2 s. Test `błąd pierwszego pobrania i ponowienie` w `test/m1_3/ekran_zadan_test.dart` sprawdza widok błędu po 7 s i `liczbaPobran` równe 4. Bez parametru `retry` provider użyje strategii domyślnej, jak w podglądzie: 11 zapytań i około 47 s kółka.

</details>

### Ćwiczenie 2: Ile zostało na serwerze? (Zadanie)

Napisz w `lib/m1_3/cwiczenie_pozostalo.dart` provider `pozostaloSerweraProvider`, który podaje liczbę niezrobionych zadań z `zadaniaSerweraProvider`. Ma się przeliczać po każdej zmianie listy.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_3/cwiczenie_pozostalo.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'zadania_serwera.dart';

/// Ile zadań z serwera zostało do zrobienia. Czeka na listę przez .future.
final pozostaloSerweraProvider = FutureProvider<int>((ref) async {
  final zadania = await ref.watch(zadaniaSerweraProvider.future);
  return zadania.where((z) => !z.zrobione).length;
});
```

`ref.watch(zadaniaSerweraProvider.future)` daje `Future` z listą i jednocześnie obserwuje provider: gdy lista się zmieni (np. po `przelacz`), `pozostaloSerweraProvider` przeliczy się sam. Wynik to znowu `AsyncValue<int>`, więc ekran obsłuży go tak samo jak listę. Test w `test/m1_3/cwiczenia_test.dart` sprawdza wartości 2 i 1 przed przełączeniem i po nim.

</details>

### Ćwiczenie 3: `refresh` bez wyniku (Przewidź wynik)

W przycisku odświeżania piszesz:

```dart nocheck
            onPressed: () => ref.invalidate(zadaniaZSerweraProvider),
```

ale zamiast `invalidate` używasz `refresh` i ujmujesz wywołanie w nawiasy klamrowe: `onPressed: () { ref.refresh(zadaniaZSerweraProvider); }`. Co powie `flutter analyze`? Czy aplikacja zadziała inaczej?

<details>
<summary>Odpowiedź</summary>

Analizator zgłosi ostrzeżenie:

```
warning • The value of 'refresh' should be used. Try using the result by invoking a member, passing it to a function, or returning it from this function • … • unused_result
```

`refresh` jest oznaczone `@useResult`, bo jego sensem jest zwrócenie nowej wartości. Aplikacja zadziała prawie tak samo: provider przeliczy się od razu, a nie przy najbliższym odczycie. Skoro wyniku nie potrzebujesz, właściwe jest `invalidate`. W wersji ze strzałką (`() => ref.refresh(…)`) ostrzeżenia nie ma, bo wynik jest zwracany z funkcji, ale intencja jest ta sama i `invalidate` nadal jest lepszym wyborem.

</details>

### Ćwiczenie 4: Przełączanie bez czekania (Zadanie)

W `ZadaniaSerwera` przełączenie zadania widać dopiero po 0,8 s, gdy serwer odpowie. Napisz w `lib/m1_3/cwiczenie_optymistycznie.dart` klasę `ZadaniaOptymistycznie extends ZadaniaSerwera`, której `przelacz` zmienia stan od razu, a gdy serwer zawiedzie, przywraca poprzednią listę i przekazuje błąd dalej (żeby ekran pokazał SnackBar). Zadeklaruj dla niej provider.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_3/cwiczenie_optymistycznie.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';
import 'repozytorium.dart';
import 'zadania_serwera.dart';

/// Przełączanie bez czekania na serwer; po błędzie powrót do stanu sprzed.
class ZadaniaOptymistycznie extends ZadaniaSerwera {
  @override
  Future<void> przelacz(int id) async {
    final przed = state.requireValue;
    state = AsyncData([
      for (final z in przed) z.id == id ? z.copyWith(zrobione: !z.zrobione) : z,
    ]);
    try {
      await ref.read(repozytoriumProvider).przelacz(id);
    } on BladSerwera {
      if (ref.mounted) state = AsyncData(przed);
      rethrow;
    }
  }
}

final zadaniaOptymistycznieProvider =
    AsyncNotifierProvider<ZadaniaOptymistycznie, List<Zadanie>>(
      ZadaniaOptymistycznie.new,
      retry: ponawiajBledySerwera,
    );
```

To tak zwana aktualizacja optymistyczna: interfejs zakłada sukces, a w razie błędu się wycofuje. Stan sprzed zmiany zapamiętujesz przed `await`. Po błędzie sprawdzasz `ref.mounted`, bo przywracanie stanu po usunięciu providera rzuciłoby wyjątek, a `rethrow` przekazuje `BladSerwera` do `zapisz` w ekranie. Uproszczenie: jeśli w czasie oczekiwania zmienisz inne zadanie, wycofanie przywróci też jego stary stan, bo `przed` to cała lista. Test w `test/m1_3/cwiczenia_test.dart` sprawdza, że zmiana jest widoczna przed odpowiedzią serwera i znika po błędzie. Żeby użyć tej klasy w ekranie, zamień w `ekran_zadan.dart` `zadaniaSerweraProvider` na `zadaniaOptymistycznieProvider`.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `FutureProvider<T>((ref) => …)` | wynik jednego `Future` jako `AsyncValue<T>` | pobranie danych bez akcji użytkownika |
| `AsyncNotifier<T>` + `Future<T> build()` | dane asynchroniczne z metodami | dane z serwera, które użytkownik zmienia |
| `AsyncNotifierProvider<N, T>(N.new, retry: …)` | deklaracja dla `AsyncNotifier` | razem z `AsyncNotifier` |
| `switch (stan) { AsyncData() … AsyncError() … AsyncLoading() … }` | wyczerpujące rozróżnienie stanów | prosty ekran |
| `AsyncValue(:final value?)` jako pierwsza gałąź | pokazuje dane, także stare | gdy stare dane mają zostać podczas odświeżania i ponawiania |
| `value` / `hasValue` / `requireValue` | dane lub `null` / czy są / dane albo wyjątek | `requireValue` tam, gdzie dane muszą być |
| `isLoading`, `hasError`, `retrying` | trwa ładowanie / był błąd / trwa ponawianie | pasek postępu, komunikaty |
| `ref.invalidate(p)` | oznacza provider do przeliczenia | odświeżanie bez potrzeby wyniku |
| `ref.refresh(p)` / `ref.refresh(p.future)` | przelicza od razu i zwraca wynik | `RefreshIndicator`, gdy potrzebny `Future` |
| `ref.watch(p.future)` | `Future` z danymi, z obserwowaniem | provider zależny od asynchronicznego |
| `retry: (proba, blad) => Duration?` | strategia ponawiania; `null` = nie ponawiaj | `ProviderScope`, `ProviderContainer`, provider |
| `ProviderContainer.defaultRetry` | 10 ponowień, 200 ms → 6,4 s, tylko wyjątki | domyślnie |
| `ref.mounted` | czy provider nadal istnieje | po każdym `await` w metodach notifiera |
| `context.mounted` | czy widget nadal jest w drzewie | po `await` w kodzie widgetu |
| `--dart-define=SZANSA_BLEDU=…` | szansa błędu udawanego serwera | ręczne sprawdzanie błędów |

## Podsumowanie

1. `FutureProvider` i `AsyncNotifier` trzymają `Future` w kontenerze, a nie w widgecie. Wynik jest współdzielony, zapamiętany i daje się podmienić w testach przez `overrides`.
2. `AsyncValue` jest klasą `sealed` z podtypami `AsyncLoading`, `AsyncData` i `AsyncError`. Pola `value`, `hasValue`, `isLoading` i `retrying` działają w każdym stanie, a `value` zwraca `null`, gdy danych nie ma.
3. `ref.invalidate` odświeża provider przy najbliższym odczycie, `ref.refresh` od razu i zwraca wynik. Podczas odświeżania stan zachowuje stare dane, więc ekran może je pokazywać z paskiem postępu.
4. Riverpod 3 ponawia nieudane ładowanie: domyślnie do 10 razy, przez około 38 s przerw. W tym czasie stan to `AsyncLoading` z `retrying`. Strategię zmieniasz albo wyłączasz parametrem `retry`, a jej limit dotyczy całego życia providera.
5. `switch` po typach chowa stare dane podczas ponawiania. Gałąź `AsyncValue(:final value?)` na początku je zachowuje.
6. Metody `AsyncNotifier` najpierw czekają na serwer, potem ustawiają `state` z bieżącej listy. Błędy zapisu przekazują wywołującemu, zamiast zamieniać całą listę w `AsyncError`.
7. Po każdym `await` metoda sprawdza `ref.mounted`, a kod widgetu `context.mounted`. Użycie `ref` albo `state` po usunięciu providera rzuca wyjątek.
