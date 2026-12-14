---
id: "1.2"
title: "Notifier i niezmienny stan z freezed"
difficulty: "beginner"
section: "01-podstawy"
prerequisites:
  - "Provider i ref: watch, read, listen"
---

# 1.2 `Notifier` i niezmienny stan z `freezed`

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Provider i ref: watch, read, listen](01-provider-i-ref.md); z tutorialu podstaw [Listy i siatki](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/01-widgety/03-listy.md), [Stan widgetu: StatefulWidget, setState i klucze](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/01-widgety/04-stan-widgetu.md) i [Formularze](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/03-formularze/01-formularze.md) (`TextEditingController`)
- **Cele nauki:**
  1. Rozumieć, dlaczego zmiana listy w miejscu nie przebudowuje interfejsu, i zmieniać stan przez nowe obiekty
  2. Opisywać niezmienne dane klasą `freezed` z `copyWith`, `==`, `toString` i JSON oraz uruchamiać `build_runner`
  3. Pisać `Notifier` z listą zadań: dodawanie, przełączanie, usuwanie, filtr i wartości pochodne
  4. Zwracać wynik operacji jako unię `freezed` i obsługiwać ją wyczerpującym `switch`
  5. Decydować, kiedy notifier ma powiadamiać obserwatorów, przez `updateShouldNotify`

---

W [module 1.1](01-provider-i-ref.md) stan był jedną liczbą, a `state++` tworzył nową wartość sam z siebie. Lista zadań jest inna: to obiekt, który da się zmienić w miejscu (`add`, `remove`), i właśnie to jest najczęstsze źródło błędów w kodzie z Riverpodem. Zaczniesz od tej pułapki, bo jej zrozumienie tłumaczy wszystko dalej: dlaczego stan w Riverpodzie ma być **niezmienny** i dlaczego do tego przydaje się `freezed`.

Potem zbudujesz listę zadań w pamięci: pole do dodawania z walidacją, przełączanie „zrobione”, usuwanie, filtr i licznik zadań do zrobienia. Ten sam model `Zadanie` posłuży w [module 1.3](03-async-notifier.md), gdy zadania przyjdą z udawanego serwera.

## 1. Pułapka: lista zmieniona w miejscu

Weź najprostszy notifier z listą tytułów. Metoda `dodaj` dopisuje tytuł do bieżącej listy przez `state.add`, a potem, „dla pewności”, przypisuje `state = state`. Obok jest poprawna wersja, która tworzy nową listę z rozwinięciem `...state` (operator rozwinięcia z serii Darta). Utwórz `lib/m1_2/mutacja.dart`:

```dart
// plik: lib/m1_2/mutacja.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

/// ❌ Zmienia listę w miejscu. Stan się zmienia, ale nikt się o tym nie dowie.
class TytulyWMiejscu extends Notifier<List<String>> {
  @override
  List<String> build() => [];

  void dodaj(String tytul) {
    state.add(tytul); // ❌ ta sama lista, zmieniona w miejscu
    state = state; // nic nie daje: stara i nowa wartość to ten sam obiekt
  }
}

final tytulyWMiejscuProvider = NotifierProvider<TytulyWMiejscu, List<String>>(
  TytulyWMiejscu.new,
);

/// ✅ Każda zmiana tworzy nową listę.
class Tytuly extends Notifier<List<String>> {
  @override
  List<String> build() => [];

  void dodaj(String tytul) => state = [...state, tytul];
}

final tytulyProvider = NotifierProvider<Tytuly, List<String>>(Tytuly.new);
```

Obie wersje się kompilują i obie zmieniają zawartość listy. Różnicę pokaże test. W module 1.1 test czytał wartości przez `container.read`. Tutaj potrzebujesz czegoś więcej: chcesz wiedzieć, czy obserwatorzy **dostali powiadomienie**. Służy do tego `container.listen(provider, (poprzednia, nowa) {...})`, odpowiednik `ref.listen` w teście: funkcja jest wywoływana przy każdym powiadomieniu, więc wystarczy zbierać wartości do listy. Utwórz `test/m1_2/mutacja_test.dart`:

```dart
// plik: test/m1_2/mutacja_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_2/mutacja.dart';

void main() {
  test('zmiana w miejscu: stan inny, powiadomień brak', () {
    final container = ProviderContainer.test();
    final powiadomienia = <List<String>>[];
    container.listen(
      tytulyWMiejscuProvider,
      (_, nowa) => powiadomienia.add(nowa),
    );

    container.read(tytulyWMiejscuProvider.notifier).dodaj('Kupić mleko');

    expect(container.read(tytulyWMiejscuProvider), ['Kupić mleko']);
    expect(powiadomienia, isEmpty);
  });

  test('nowa lista: jedno powiadomienie na zmianę', () {
    final container = ProviderContainer.test();
    final powiadomienia = <List<String>>[];
    container.listen(tytulyProvider, (_, nowa) => powiadomienia.add(nowa));

    container.read(tytulyProvider.notifier).dodaj('Kupić mleko');

    expect(container.read(tytulyProvider), ['Kupić mleko']);
    expect(powiadomienia, [
      ['Kupić mleko'],
    ]);
  });
}
```

```console
$ flutter test test/m1_2/mutacja_test.dart
00:00 +0: loading /…/stan/test/m1_2/mutacja_test.dart
00:00 +0: zmiana w miejscu: stan inny, powiadomień brak
00:00 +1: nowa lista: jedno powiadomienie na zmianę
00:00 +2: All tests passed!
```

Oba testy przechodzą, a pierwszy opisuje błąd. W wersji z `state.add` lista w kontenerze zawiera „Kupić mleko”, ale żaden obserwator się o tym nie dowiedział. Gdyby to był ekran, nadal pokazywałby pustą listę, aż przebuduje się z innego powodu.

### Jak to działa

Przypisanie do `state` nie powiadamia bezwarunkowo. Notifier najpierw pyta metodę `updateShouldNotify(poprzedni, nowy)`, czy jest o czym mówić. Domyślna wersja w Riverpodzie 3 zwraca `poprzedni != nowy` (`ProviderElement.defaultUpdateShouldNotify` w pakiecie `riverpod`), czyli porównuje przez `==`, jak wspominał [moduł 0.1](../00-start/01-riverpod-w-pigulce.md#5-riverpod-3-a-riverpod-2).

W pierwszej wersji `state.add` zmienia **ten sam obiekt** listy, który był stanem. Przy `state = state` stara i nowa wartość to jeden obiekt, więc `==` zwraca `true`, a `updateShouldNotify` zwraca `false`. Nie ma tu nawet czego porównywać: po zmianie w miejscu poprzedni stan już nie istnieje, bo został nadpisany. W drugiej wersji `[...state, tytul]` tworzy nową listę. Lista w Darcie porównuje się przez `==` tak samo jak przez `identical` (dwie różne listy nigdy nie są równe, nawet z tą samą zawartością), więc nowa lista zawsze jest „inna” i obserwatorzy dostają powiadomienie.

Stąd zasada na cały tutorial: **stanu nie zmieniasz, tylko go zastępujesz.** Nowa lista, nowy obiekt zadania. Dla list Dart ma do tego wygodne narzędzia (rozwinięcie `...`, `for` i `if` wewnątrz literału listy). Dla własnych klas danych potrzebujesz metody, która tworzy kopię ze zmienionym polem. To robi `freezed`.

## 2. Niezmienne zadanie z `freezed`

Zadanie ma trzy pola: `id`, `tytul` i `zrobione`. Żeby było niezmienne i wygodne w użyciu, klasa potrzebuje:

- pól `final` i konstruktora `const`;
- metody `copyWith`, która tworzy kopię z wybranymi polami zmienionymi (`zadanie.copyWith(zrobione: true)`);
- `operator ==` i `hashCode` porównujących pola, a nie tożsamość obiektu. Dzięki temu dwa zadania o tych samych polach są równe, a Riverpod nie powiadamia, gdy nic się naprawdę nie zmieniło;
- czytelnego `toString` (komunikaty testów, `debugPrint`);
- konwersji z JSON i do JSON, bo w części 2 zadania przyjdą z serwera.

Napisane ręcznie to kilkadziesiąt linii, które trzeba poprawiać przy każdym nowym polu. Zapomniane pole w `==` albo w `copyWith` to błąd, którego kompilator nie zauważy. `freezed` generuje to wszystko z krótkiej deklaracji. Pakiety dodałeś w [module 0.2](../00-start/02-projekt.md#2-pakiety): `freezed_annotation` i `json_annotation` jako zależności, `freezed` i `json_serializable` jako generatory.

Deklaracja wygląda tak:

- `@freezed` nad klasą `abstract class Zadanie with _$Zadanie`. Klasa jest abstrakcyjna, bo prawdziwą implementację (`_Zadanie`) wygeneruje `freezed`. Domieszka `_$Zadanie` dostarczy pola, `copyWith`, `==`, `hashCode` i `toString`. W `freezed` 4 słowo `abstract` (albo `sealed`, zobaczysz je w sekcji 4) jest obowiązkowe.
- Konstruktor `const factory Zadanie({...}) = _Zadanie;` wymienia pola. To jedyne miejsce, w którym je opisujesz.
- `@Default(false)` nadaje wartość domyślną: nowe zadanie nie jest zrobione.
- `@JsonKey(name: 'title')` mówi, pod jakim kluczem pole leży w JSON. Serwer z [tutorialu backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/02-modele-json.md) używa angielskich nazw (`title`, `done`), a w kodzie aplikacji zostają polskie.
- `factory Zadanie.fromJson(...) => _$ZadanieFromJson(json);` włącza serializację. `toJson` `freezed` dopisze sam.
- Dwie dyrektywy `part` łączą plik z plikami wygenerowanymi: `zadanie.freezed.dart` (od `freezed`) i `zadanie.g.dart` (od `json_serializable`).

Utwórz `lib/m1_2/zadanie.dart`:

```dart
// plik: lib/m1_2/zadanie.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'zadanie.freezed.dart';
part 'zadanie.g.dart';

/// Jedno zadanie. Niezmienne: zmiana oznacza nowy obiekt z copyWith.
@freezed
abstract class Zadanie with _$Zadanie {
  const factory Zadanie({
    required int id,
    @JsonKey(name: 'title') required String tytul,
    @JsonKey(name: 'done') @Default(false) bool zrobione,
  }) = _Zadanie;

  factory Zadanie.fromJson(Map<String, Object?> json) =>
      _$ZadanieFromJson(json);
}
```

Analizator od razu zgłosi błędy, bo plików z dyrektyw `part` jeszcze nie ma. Wygeneruj je (albo zostaw włączone `dart run build_runner watch` z modułu 0.2):

```console
$ dart run build_runner build
  0s freezed on 23 inputs; lib/l10n/app_localizations.dart
  0s freezed on 23 inputs: 3 skipped, 1 output, 19 no-op
  0s json_serializable on 46 inputs; lib/l10n/app_localizations.dart
  4s json_serializable on 46 inputs: 1 no-op; spent 3s analyzing; lib/l10n/app_localizations.freezed.dart
  4s json_serializable on 46 inputs: 23 skipped, 1 output, 22 no-op; spent 3s analyzing
  0s source_gen:combining_builder on 46 inputs; lib/l10n/app_localizations.dart
  0s source_gen:combining_builder on 46 inputs: 29 skipped, 1 output, 16 no-op
  Built with build_runner/aot in 5s; wrote 3 outputs.
```

Liczby wejść zależą od tego, ile plików masz w projekcie. Ważne są wyniki `1 output`: `freezed` wygenerował `zadanie.freezed.dart`, a `json_serializable` swoją część, którą `combining_builder` zapisał jako `zadanie.g.dart`. Generatory nie musiały się kompilować od nowa, bo zrobiłeś to w module 0.2.

Do wygenerowanych plików nie musisz zaglądać, ale warto raz zobaczyć, co w nich jest. Na przykład `hashCode` uwzględnia wszystkie trzy pola:

```dart nocheck
int get hashCode {
  final _this = this as Zadanie;
  return Object.hash(runtimeType,_this.id,_this.tytul,_this.zrobione);
}
```

(Formatowanie jest nietypowe, bo plik zaczyna się od `// dart format off`. Nie poprawiaj go: przy następnym uruchomieniu `build_runner` i tak go nadpisze.)

Co dostałeś, pokazuje test. `copyWith` zwraca nowy obiekt i nie zmienia starego. Dwa zadania z tymi samymi polami są równe (`==`), choć to różne obiekty (`identical` zwraca `false`). JSON używa nazw z `@JsonKey`, a brakujące `done` przyjmuje wartość z `@Default`. Utwórz `test/m1_2/zadanie_test.dart`:

```dart
// plik: test/m1_2/zadanie_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_2/zadanie.dart';

void main() {
  test('copyWith, == i toString', () {
    const mleko = Zadanie(id: 1, tytul: 'Kupić mleko');
    final zrobione = mleko.copyWith(zrobione: true);

    expect(mleko.zrobione, isFalse);
    expect(zrobione.zrobione, isTrue);
    expect(zrobione.tytul, 'Kupić mleko');
    expect(zrobione == mleko.copyWith(zrobione: true), isTrue);
    expect(identical(zrobione, mleko.copyWith(zrobione: true)), isFalse);
    expect(zrobione == mleko, isFalse);
    expect(
      zrobione.toString(),
      'Zadanie(id: 1, tytul: Kupić mleko, zrobione: true)',
    );
  });

  test('JSON z nazwami pól serwera', () {
    final zadanie = Zadanie.fromJson({
      'id': 7,
      'title': 'Napisać testy',
      'done': true,
    });
    expect(
      zadanie,
      const Zadanie(id: 7, tytul: 'Napisać testy', zrobione: true),
    );
    expect(
      Zadanie.fromJson({'id': 8, 'title': 'Bez pola done'}).zrobione,
      isFalse,
    );
    expect(zadanie.toJson(), {'id': 7, 'title': 'Napisać testy', 'done': true});
  });
}
```

> **Pułapka:** po zmianie pól klasy z `@freezed` zapomniany `build_runner` daje błędy, które wyglądają, jakby deklaracja była zła. Po dopisaniu pola `@Default(false) bool wazne` bez generowania analizator zgłasza przy deklaracji `The redirected constructor '_Zadanie Function({required int id, required String tytul, bool zrobione})' has incompatible parameters with 'Zadanie Function({required int id, required String tytul, bool wazne, bool zrobione})'.`, a w miejscach użycia `The getter 'wazne' isn't defined for the type 'Zadanie'.` i `The named parameter 'wazne' isn't defined.` (przy `copyWith`). Plik `.freezed.dart` opisuje wtedy jeszcze starą wersję klasy. Podczas pracy z modelami trzymaj w osobnym terminalu `dart run build_runner watch`.

## 3. Notifier z listą zadań

Teraz stan całej listy. `Zadania` to `Notifier<List<Zadanie>>`, taki sam w budowie jak licznik z modułu 1.1: `build()` zwraca stan początkowy (pustą listę), a metody zastępują `state` nową wartością. Kilka rzeczy jest jednak nowych.

**Cykl życia notifiera.** Riverpod tworzy obiekt notifiera konstruktorem podanym w deklaracji (`Zadania.new`) przy pierwszym odczycie providera, a potem wywołuje `build()`. Obiekt żyje tak długo jak provider. Gdy provider przelicza się od nowa (np. zmienił się provider, który notifier obserwuje w `build` przez `ref.watch`), `build()` wykonuje się ponownie na **tym samym** obiekcie. Dlatego początkowy stan ustawiasz w `build()`, a nie w konstruktorze: w konstruktorze `ref` i `state` nie są jeszcze dostępne i ich użycie kończy się błędem `Tried to use a notifier in an uninitialized state.`

**Każda metoda tworzy nową listę.** `przelacz` i `usun` budują listę literałem z pętlą `for` i warunkiem `if`. Zadanie do przełączenia zastępuje kopia z `copyWith`, pozostałe trafiają do nowej listy bez zmian (te same obiekty):

```dart nocheck
  void przelacz(int id) {
    state = [
      for (final z in state)
        if (z.id == id) z.copyWith(zrobione: !z.zrobione) else z,
    ];
  }
```

**Reguły są w notifierze.** `dodaj` przycina spacje, odrzuca pusty tytuł i tytuł, który już jest na liście (bez względu na wielkość liter), i nadaje nowe `id` o jeden większe od największego. Widget nie wie nic o tych regułach. Ale musi się jakoś dowiedzieć, czy dodanie się udało, a jeśli nie, to dlaczego, żeby pokazać komunikat. Dlatego `dodaj` zwraca wynik typu `WynikDodania`, który poznasz w następnej sekcji. Notifier nie zwraca gotowego tekstu komunikatu: nie ma dostępu do `context.l10n`, a język jest sprawą interfejsu.

```dart nocheck
  WynikDodania dodaj(String tytul) {
    final oczyszczony = tytul.trim();
    if (oczyszczony.isEmpty) return const WynikDodania.pustyTytul();
    final maly = oczyszczony.toLowerCase();
    if (state.any((z) => z.tytul.toLowerCase() == maly)) {
      return WynikDodania.duplikat(oczyszczony);
    }
```

**Filtr to osobny provider.** Który filtr jest wybrany, to inny kawałek stanu niż sama lista: zmienia się z innego powodu i obchodzi inne widgety. Dostaje więc własny, maleńki `Notifier<Filtr>` z jedną metodą `ustaw`. Tak w Riverpodzie 3 wygląda odpowiednik dawnego `StateProvider` z `legacy.dart`. Zadania do pokazania wylicza `widoczneZadaniaProvider`, a liczbę zadań do zrobienia `pozostaloProvider`. Oba to zwykłe providery pochodne, jak `postepProvider` w module 1.1:

```dart nocheck
final widoczneZadaniaProvider = Provider<List<Zadanie>>((ref) {
  final zadania = ref.watch(zadaniaProvider);
  return switch (ref.watch(filtrProvider)) {
    Filtr.wszystkie => zadania,
    Filtr.aktywne => [
      for (final z in zadania)
        if (!z.zrobione) z,
    ],
```

Na końcu klasy `Zadania` jest jeszcze nadpisane `updateShouldNotify`. Omówimy je w sekcji 6. Utwórz `lib/m1_2/zadania.dart`:

<details><summary>Pełny plik: <code>lib/m1_2/zadania.dart</code> (97 linii)</summary>

```dart
// plik: lib/m1_2/zadania.dart
import 'dart:math';

import 'package:flutter/foundation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:freezed_annotation/freezed_annotation.dart';

import 'zadanie.dart';

part 'zadania.freezed.dart';

/// Wynik próby dodania zadania: dokładnie jeden z trzech wariantów.
@freezed
sealed class WynikDodania with _$WynikDodania {
  const factory WynikDodania.dodano(Zadanie zadanie) = Dodano;
  const factory WynikDodania.pustyTytul() = PustyTytul;
  const factory WynikDodania.duplikat(String tytul) = Duplikat;
}

/// Lista zadań w pamięci. Każda metoda tworzy nową listę.
class Zadania extends Notifier<List<Zadanie>> {
  @override
  List<Zadanie> build() => const [];

  WynikDodania dodaj(String tytul) {
    final oczyszczony = tytul.trim();
    if (oczyszczony.isEmpty) return const WynikDodania.pustyTytul();
    final maly = oczyszczony.toLowerCase();
    if (state.any((z) => z.tytul.toLowerCase() == maly)) {
      return WynikDodania.duplikat(oczyszczony);
    }
    final id = state.fold(0, (najwieksze, z) => max(najwieksze, z.id)) + 1;
    final zadanie = Zadanie(id: id, tytul: oczyszczony);
    state = [...state, zadanie];
    return WynikDodania.dodano(zadanie);
  }

  void przelacz(int id) {
    state = [
      for (final z in state)
        if (z.id == id) z.copyWith(zrobione: !z.zrobione) else z,
    ];
  }

  void usun(int id) {
    state = [
      for (final z in state)
        if (z.id != id) z,
    ];
  }

  void usunZrobione() {
    state = [
      for (final z in state)
        if (!z.zrobione) z,
    ];
  }

  /// Powiadamiaj tylko wtedy, gdy zmieniła się zawartość listy.
  @override
  bool updateShouldNotify(List<Zadanie> previous, List<Zadanie> next) =>
      !listEquals(previous, next);
}

final zadaniaProvider = NotifierProvider<Zadania, List<Zadanie>>(Zadania.new);

/// Które zadania pokazać.
enum Filtr { wszystkie, aktywne, zrobione }

class FiltrZadan extends Notifier<Filtr> {
  @override
  Filtr build() => Filtr.wszystkie;

  void ustaw(Filtr filtr) => state = filtr;
}

final filtrProvider = NotifierProvider<FiltrZadan, Filtr>(FiltrZadan.new);

/// Zadania po zastosowaniu filtra.
final widoczneZadaniaProvider = Provider<List<Zadanie>>((ref) {
  final zadania = ref.watch(zadaniaProvider);
  return switch (ref.watch(filtrProvider)) {
    Filtr.wszystkie => zadania,
    Filtr.aktywne => [
      for (final z in zadania)
        if (!z.zrobione) z,
    ],
    Filtr.zrobione => [
      for (final z in zadania)
        if (z.zrobione) z,
    ],
  };
});

/// Ile zadań zostało do zrobienia.
final pozostaloProvider = Provider<int>((ref) {
  return ref.watch(zadaniaProvider).where((z) => !z.zrobione).length;
});
```

</details>

Plik ma własne `part 'zadania.freezed.dart';`, więc po zapisaniu znowu potrzebny jest `build_runner` (albo działający `watch`).

## 4. Unie: wynik jako zamknięty zbiór wariantów

Dodanie zadania kończy się na jeden z trzech sposobów: dodano (i wtedy jest nowe zadanie), pusty tytuł albo duplikat (i wtedy jest tytuł, który się powtórzył). Każdy wariant niesie inne dane. Można by to zakodować wartością `null` i wyjątkami, ale typ, który wprost wymienia warianty, jest czytelniejszy i bezpieczniejszy. Taki typ nazywa się **unią** (albo klasą zamkniętą, `sealed`).

W `freezed` unię deklarujesz jako `sealed class` z kilkoma nazwanymi konstruktorami. Każdy konstruktor ma po `=` nazwę klasy, którą `freezed` wygeneruje dla tego wariantu (`Dodano`, `PustyTytul`, `Duplikat`):

```dart nocheck
@freezed
sealed class WynikDodania with _$WynikDodania {
  const factory WynikDodania.dodano(Zadanie zadanie) = Dodano;
  const factory WynikDodania.pustyTytul() = PustyTytul;
  const factory WynikDodania.duplikat(String tytul) = Duplikat;
}
```

`sealed` to mechanizm samego Darta (seria Darta omawia go przy dopasowywaniu wzorców). Kompilator wie, że poza tymi trzema klasami nie ma innych wariantów. `freezed` dokłada do każdego wariantu `==`, `hashCode` i `toString`. Dzięki `==` test może po prostu porównać wynik: `expect(zadania.dodaj('   '), const WynikDodania.pustyTytul())`.

Wynik odczytujesz przez `switch` ze wzorcami. Widget pola tekstowego zamienia go na komunikat błędu albo `null` (brak błędu). Wzorzec `Duplikat(:final tytul)` jednocześnie sprawdza wariant i wyciąga z niego pole, a `null || Dodano()` łączy dwa przypadki, w których komunikatu nie ma:

```dart nocheck
    final blad = switch (_wynik) {
      null || Dodano() => null,
      PustyTytul() => context.l10n.notifierBladPusty,
      Duplikat(:final tytul) => context.l10n.notifierBladDuplikat(tytul),
    };
```

Ten `switch` nie ma gałęzi „w pozostałych przypadkach” (`_`) i nie potrzebuje jej, bo pokrywa wszystkie warianty. To jego największa zaleta: gdy kiedyś dopiszesz czwarty wariant, analizator wskaże każde miejsce, które trzeba uzupełnić (ćwiczenie 3). `freezed` generuje jeszcze metody `when` i `map`, które służyły do tego przed Dartem 3, ale jego dokumentacja opisuje je jako narzędzie dla starszego kodu i zaleca wbudowany `switch`.

## 5. Ekran listy zadań

Najpierw teksty. Licznik zadań do zrobienia ma polską liczbę mnogą, a komunikat o duplikacie wstawia tytuł zadania. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "notifierTytul": "Lista zadań",
  "@notifierTytul": {"description": "Tytuł paska aplikacji w przykładach modułu 1.2"},
  "notifierNoweZadanie": "Nowe zadanie",
  "@notifierNoweZadanie": {"description": "Etykieta pola tytułu nowego zadania (moduł 1.2)"},
  "notifierDodaj": "Dodaj",
  "@notifierDodaj": {"description": "Przycisk dodający zadanie (moduł 1.2)"},
  "notifierBladPusty": "Wpisz tytuł zadania",
  "@notifierBladPusty": {"description": "Błąd pola: pusty tytuł (moduł 1.2)"},
  "notifierBladDuplikat": "Zadanie „{tytul}” już jest na liście",
  "@notifierBladDuplikat": {"description": "Błąd pola: zadanie o tym tytule już istnieje (moduł 1.2)", "placeholders": {"tytul": {"type": "String"}}},
  "notifierFiltrWszystkie": "Wszystkie",
  "@notifierFiltrWszystkie": {"description": "Filtr: wszystkie zadania (moduł 1.2)"},
  "notifierFiltrAktywne": "Do zrobienia",
  "@notifierFiltrAktywne": {"description": "Filtr: zadania niezrobione (moduł 1.2)"},
  "notifierFiltrZrobione": "Zrobione",
  "@notifierFiltrZrobione": {"description": "Filtr: zadania zrobione (moduł 1.2)"},
  "notifierPozostalo": "{n, plural, =0{Wszystko zrobione} one{Zostało 1 zadanie} few{Zostały {n} zadania} many{Zostało {n} zadań} other{Zostało {n} zadania}}",
  "@notifierPozostalo": {"description": "Liczba zadań do zrobienia (moduł 1.2)", "placeholders": {"n": {"type": "int"}}},
  "notifierPusto": "Brak zadań do pokazania",
  "@notifierPusto": {"description": "Lista po filtrowaniu jest pusta (moduł 1.2)"},
  "notifierUsun": "Usuń",
  "@notifierUsun": {"description": "Podpowiedź przycisku usuwania zadania (moduł 1.2)"},
  "notifierUsunZrobione": "Usuń zrobione",
  "@notifierUsunZrobione": {"description": "Podpowiedź przycisku usuwania wszystkich zrobionych zadań (moduł 1.2)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "notifierTytul": "Task list",
  "notifierNoweZadanie": "New task",
  "notifierDodaj": "Add",
  "notifierBladPusty": "Enter a task title",
  "notifierBladDuplikat": "The task “{tytul}” is already on the list",
  "notifierFiltrWszystkie": "All",
  "notifierFiltrAktywne": "To do",
  "notifierFiltrZrobione": "Done",
  "notifierPozostalo": "{n, plural, =0{All done} one{1 task left} other{{n} tasks left}}",
  "notifierPusto": "No tasks to show",
  "notifierUsun": "Delete",
  "notifierUsunZrobione": "Delete completed"
```

Po zapisaniu: `flutter gen-l10n`.

Ekran składa się z małych widgetów, z których każdy obserwuje tylko to, czego potrzebuje (jak `EkranPrzebudow` w module 1.1). Plik ma ponad 200 linii, więc najpierw najważniejsze fragmenty.

**Pole dodawania łączy stan lokalny i wspólny.** `PoleNowegoZadania` to `ConsumerStatefulWidget`. Kontroler pola tekstowego i ostatni wynik dodawania należą tylko do tego widgetu, więc trzyma je w `State` i zmienia przez `setState`. Lista zadań jest wspólna, więc zmienia ją przez notifier. Zwróć uwagę, że w stanie widgetu leży `WynikDodania`, a nie gotowy tekst błędu. Tekst powstaje dopiero w `build` (fragment z sekcji 4), więc po zmianie języka komunikat też się przetłumaczy:

```dart nocheck
  void _dodaj() {
    final wynik = ref.read(zadaniaProvider.notifier).dodaj(_kontroler.text);
    if (wynik is Dodano) _kontroler.clear();
    setState(() => _wynik = wynik);
  }
```

**Wiersz zadania wywołuje metody notifiera.** `WierszZadania` dostaje zadanie przez konstruktor i niczego nie obserwuje. Zaznaczenie pola wyboru i przycisk kosza wywołują `przelacz` i `usun` przez `ref.read` w obsłudze zdarzeń. Przekreślenie zrobionego zadania to styl z motywu (`textTheme.bodyLarge` z dodanym `decoration`), a nie styl na sztywno. Każdy wiersz dostaje klucz `ValueKey(zadanie.id)`, żeby element drzewa był związany z zadaniem, a nie z pozycją na liście (moduł o kluczach w tutorialu podstaw):

```dart nocheck
      itemBuilder: (context, i) =>
          WierszZadania(key: ValueKey(zadania[i].id), zadanie: zadania[i]),
```

**Przycisk „Usuń zrobione” obserwuje warunek.** Jest wyłączony, gdy nic nie jest zrobione. Przez `select` obserwuje tylko to, czy jakieś zadanie jest zrobione, więc dodawanie kolejnych niezrobionych zadań go nie przebudowuje:

```dart nocheck
    final saZrobione = ref.watch(
      zadaniaProvider.select((zadania) => zadania.any((z) => z.zrobione)),
    );
```

Filtr to `SegmentedButton<Filtr>`. Jego `selected` to zbiór z jedną wartością (`{filtr}`), a `onSelectionChanged` przekazuje wybrany element do `ref.read(filtrProvider.notifier).ustaw(...)`. Utwórz `lib/m1_2/ekran_zadan.dart`:

<details><summary>Pełny plik: <code>lib/m1_2/ekran_zadan.dart</code> (203 linie)</summary>

```dart
// plik: lib/m1_2/ekran_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../wspolne/aplikacja.dart';
import 'zadanie.dart';
import 'zadania.dart';

void main() {
  runApp(const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranZadan())));
}

class EkranZadan extends StatelessWidget {
  const EkranZadan({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.notifierTytul),
        actions: const [PrzyciskUsunZrobione()],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: const Padding(
            padding: EdgeInsets.all(16),
            child: Column(
              children: [
                PoleNowegoZadania(),
                SizedBox(height: 16),
                WyborFiltra(),
                SizedBox(height: 8),
                Pozostalo(),
                Expanded(child: ListaZadan()),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

/// Pole i przycisk dodawania. Kontroler i ostatni wynik to stan lokalny.
class PoleNowegoZadania extends ConsumerStatefulWidget {
  const PoleNowegoZadania({super.key});

  @override
  ConsumerState<PoleNowegoZadania> createState() => _PoleNowegoZadaniaState();
}

class _PoleNowegoZadaniaState extends ConsumerState<PoleNowegoZadania> {
  final _kontroler = TextEditingController();
  WynikDodania? _wynik;

  @override
  void dispose() {
    _kontroler.dispose();
    super.dispose();
  }

  void _dodaj() {
    final wynik = ref.read(zadaniaProvider.notifier).dodaj(_kontroler.text);
    if (wynik is Dodano) _kontroler.clear();
    setState(() => _wynik = wynik);
  }

  @override
  Widget build(BuildContext context) {
    final blad = switch (_wynik) {
      null || Dodano() => null,
      PustyTytul() => context.l10n.notifierBladPusty,
      Duplikat(:final tytul) => context.l10n.notifierBladDuplikat(tytul),
    };
    return Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Expanded(
          child: TextField(
            controller: _kontroler,
            decoration: InputDecoration(
              labelText: context.l10n.notifierNoweZadanie,
              errorText: blad,
            ),
            onSubmitted: (_) => _dodaj(),
          ),
        ),
        const SizedBox(width: 8),
        FilledButton.icon(
          onPressed: _dodaj,
          icon: const Icon(Icons.add),
          label: Text(context.l10n.notifierDodaj),
        ),
      ],
    );
  }
}

class WyborFiltra extends ConsumerWidget {
  const WyborFiltra({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final filtr = ref.watch(filtrProvider);
    return SegmentedButton<Filtr>(
      segments: [
        ButtonSegment(
          value: Filtr.wszystkie,
          label: Text(context.l10n.notifierFiltrWszystkie),
        ),
        ButtonSegment(
          value: Filtr.aktywne,
          label: Text(context.l10n.notifierFiltrAktywne),
        ),
        ButtonSegment(
          value: Filtr.zrobione,
          label: Text(context.l10n.notifierFiltrZrobione),
        ),
      ],
      selected: {filtr},
      onSelectionChanged: (wybrane) =>
          ref.read(filtrProvider.notifier).ustaw(wybrane.single),
    );
  }
}

class Pozostalo extends ConsumerWidget {
  const Pozostalo({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final pozostalo = ref.watch(pozostaloProvider);
    return Text(
      context.l10n.notifierPozostalo(pozostalo),
      style: Theme.of(context).textTheme.titleMedium,
    );
  }
}

class ListaZadan extends ConsumerWidget {
  const ListaZadan({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final zadania = ref.watch(widoczneZadaniaProvider);
    if (zadania.isEmpty) {
      return Center(child: Text(context.l10n.notifierPusto));
    }
    return ListView.builder(
      itemCount: zadania.length,
      itemBuilder: (context, i) =>
          WierszZadania(key: ValueKey(zadania[i].id), zadanie: zadania[i]),
    );
  }
}

class WierszZadania extends ConsumerWidget {
  const WierszZadania({super.key, required this.zadanie});

  final Zadanie zadanie;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final motyw = Theme.of(context);
    return CheckboxListTile(
      controlAffinity: ListTileControlAffinity.leading,
      value: zadanie.zrobione,
      onChanged: (_) => ref.read(zadaniaProvider.notifier).przelacz(zadanie.id),
      title: Text(
        zadanie.tytul,
        style: zadanie.zrobione
            ? motyw.textTheme.bodyLarge?.copyWith(
                decoration: TextDecoration.lineThrough,
                color: motyw.colorScheme.onSurfaceVariant,
              )
            : null,
      ),
      secondary: IconButton(
        tooltip: context.l10n.notifierUsun,
        icon: const Icon(Icons.delete_outline),
        onPressed: () => ref.read(zadaniaProvider.notifier).usun(zadanie.id),
      ),
    );
  }
}

class PrzyciskUsunZrobione extends ConsumerWidget {
  const PrzyciskUsunZrobione({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final saZrobione = ref.watch(
      zadaniaProvider.select((zadania) => zadania.any((z) => z.zrobione)),
    );
    return IconButton(
      tooltip: context.l10n.notifierUsunZrobione,
      icon: const Icon(Icons.delete_sweep_outlined),
      onPressed: saZrobione
          ? () => ref.read(zadaniaProvider.notifier).usunZrobione()
          : null,
    );
  }
}
```

</details>

Uruchom:

```console
$ flutter run -d chrome -t lib/m1_2/ekran_zadan.dart
```

Dodaj kilka zadań (Enter albo „Dodaj”), zaznacz jedno, przełącz filtry. Spróbuj dodać to samo zadanie małymi literami:

![Ekran „Lista zadań”: pole „Nowe zadanie” z tekstem „kupić mleko” i błędem „Zadanie „kupić mleko” już jest na liście”, filtry „Wszystkie”, „Do zrobienia”, „Zrobione”, napis „Zostały 2 zadania” i trzy zadania, z których „Umyć okna” jest zaznaczone i przekreślone](img/m1_2_lista.png)

## 6. Kiedy powiadamiać: `updateShouldNotify`

Wróć do klasy `Zadania`. Metoda `usunZrobione` zawsze tworzy nową listę, nawet gdy żadne zadanie nie jest zrobione i nowa lista ma dokładnie tę samą zawartość co stara. Domyślne porównanie przez `==` uznałoby ją za inną (to różne obiekty list), więc wszyscy obserwatorzy przebudowaliby się bez powodu. To samo przy `przelacz` z `id`, którego nie ma na liście.

`Notifier` pozwala zmienić regułę: nadpisujesz `updateShouldNotify(previous, next)` i zwracasz `true`, gdy obserwatorzy mają się dowiedzieć o zmianie. `listEquals` z `package:flutter/foundation.dart` porównuje listy element po elemencie, a elementy, czyli zadania z `freezed`, porównują się po polach:

```dart nocheck
  @override
  bool updateShouldNotify(List<Zadanie> previous, List<Zadanie> next) =>
      !listEquals(previous, next);
```

Test sprawdza obie strony. `container.listen` liczy powiadomienia: dwie operacje, które nic nie zmieniają, nie dają żadnego, a prawdziwe przełączenie daje jedno. Ten i pozostałe testy notifiera są w `test/m1_2/zadania_test.dart`:

```dart nocheck
    zadania.usunZrobione(); // nic nie jest zrobione: nowa lista, ta sama treść
    zadania.przelacz(99); // nie ma takiego id
    expect(powiadomienia, 0);

    zadania.przelacz(1);
    expect(powiadomienia, 1);
```

Dla porównania `widoczneZadaniaProvider`. To zwykły `Provider`, który nie ma `updateShouldNotify` do nadpisania, więc zostaje przy `==`. Przełączenie filtra z „Wszystkie” na „Do zrobienia”, gdy nic nie jest zrobione, daje listę z tymi samymi zadaniami, ale nowy obiekt listy, i obserwatorzy dostają powiadomienie:

```dart nocheck
    // Nic nie jest zrobione, więc „aktywne” to te same zadania co „wszystkie”.
    container.read(filtrProvider.notifier).ustaw(Filtr.aktywne);
    container.read(widoczneZadaniaProvider);
    expect(powiadomienia, 1);
```

Czy to problem? Przy kilkudziesięciu zadaniach nie: jedna zbędna przebudowa listy nic nie kosztuje. Nadpisuj `updateShouldNotify` wtedy, gdy wiesz, że zbędne powiadomienia są częste albo drogie, a nie odruchowo. Działa to też w drugą stronę: dokumentacja Riverpoda podaje jako przykład porównanie przez `identical`, gdy pełne `==` dużej struktury byłoby zbyt kosztowne.

> **Pułapka:** `updateShouldNotify` porównuje to, co dostaje, więc nie ratuje przed zmianą w miejscu. Gdy notifier zrobi `state.add(...)`, a potem `state = [...state]`, poprzedni stan to ten sam, już zmieniony obiekt, `listEquals` uzna obie listy za równe i powiadomienia nie będzie (ćwiczenie 1). Niezmienność to warunek, a `updateShouldNotify` tylko ją wykorzystuje.

## Ćwiczenia

### Ćwiczenie 1: Kopia po fakcie (Przewidź wynik)

Kolega „poprawia” metodę `dodaj` w notifierze, który ma takie samo `updateShouldNotify` jak `Zadania`:

```dart nocheck
  void dodaj(Zadanie zadanie) {
    state.add(zadanie);
    state = [...state];
  }
```

Przecież do `state` trafia nowa lista. Czy obserwatorzy dostaną powiadomienie? A gdyby `updateShouldNotify` nie był nadpisany?

<details>
<summary>Odpowiedź</summary>

Nie dostaną. `state.add` zmienia w miejscu listę, która jest poprzednim stanem, więc w chwili przypisania `previous` zawiera już nowe zadanie. `next` to jego kopia z tą samą zawartością, `listEquals` zwraca `true`, a `updateShouldNotify` zwraca `false`. Test w `test/m1_2/cwiczenia_test.dart` to potwierdza: lista w kontenerze ma jeden element, powiadomień jest zero. Bez nadpisanego `updateShouldNotify` powiadomienie by przyszło, bo domyślne `==` porównuje tożsamość list, a to dwa różne obiekty. Kod „działałby” przez przypadek, a `listener` dostałby jako poprzednią wartość listę, która już zawiera nowe zadanie. Poprawnie: `state = [...state, zadanie];`.

</details>

### Ćwiczenie 2: Postęp listy (Zadanie)

Napisz w `lib/m1_2/cwiczenie_postep.dart` provider `postepListyProvider` typu `double`: część zrobionych zadań od 0 do 1, a dla pustej listy 0. Dodaj widget `PasekPostepuListy`, który pokazuje `LinearProgressIndicator` z tym postępem, a przy pustej liście nie pokazuje niczego.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_2/cwiczenie_postep.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import 'zadania.dart';

/// Część zrobionych zadań, od 0 do 1. Pusta lista daje 0.
final postepListyProvider = Provider<double>((ref) {
  final zadania = ref.watch(zadaniaProvider);
  if (zadania.isEmpty) return 0;
  return zadania.where((z) => z.zrobione).length / zadania.length;
});

/// Pasek postępu listy. Przy pustej liście nie pokazuje niczego.
class PasekPostepuListy extends ConsumerWidget {
  const PasekPostepuListy({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final pusta = ref.watch(zadaniaProvider.select((z) => z.isEmpty));
    if (pusta) return const SizedBox.shrink();
    return LinearProgressIndicator(value: ref.watch(postepListyProvider));
  }
}
```

Provider pochodny obserwuje listę przez `ref.watch`, więc przelicza się po każdej zmianie. Warunek „lista pusta” widget obserwuje przez `select`, a sam postęp przez osobny `ref.watch`. Test w `test/m1_2/cwiczenia_test.dart` sprawdza wartość 0,25 dla czterech zadań z jednym zrobionym i to, że pasek pojawia się dopiero po dodaniu zadań. Wstaw `const PasekPostepuListy()` np. pod licznikiem w `EkranZadan`.

</details>

### Ćwiczenie 3: Czwarty wariant (Przewidź wynik)

Dopisujesz do `WynikDodania` wariant dla zbyt długiego tytułu:

```dart nocheck
  const factory WynikDodania.duplikat(String tytul) = Duplikat;
```

pod nim: `const factory WynikDodania.zaDlugi(int maks) = ZaDlugi;`. Uruchamiasz `build_runner`. Co powie `flutter analyze`, zanim jeszcze dopiszesz sprawdzanie długości w `dodaj`?

<details>
<summary>Odpowiedź</summary>

Błąd w ekranie, w `switch` z pola tekstowego:

```
error • The type 'WynikDodania?' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'ZaDlugi()'. Try adding a wildcard pattern or cases that match 'ZaDlugi()' • lib/m1_2/ekran_zadan.dart:70:18 • non_exhaustive_switch_expression
```

Klasa `sealed` ma teraz cztery warianty, a `switch` obsługuje trzy (i `null`). Analizator nie pozwoli uruchomić aplikacji, dopóki nie dopiszesz gałęzi `ZaDlugi(:final maks) => …` z nowym kluczem ARB. Gdyby `switch` miał gałąź `_ => null`, kod skompilowałby się bez słowa, a nowy błąd po cichu nie miałby komunikatu. Dlatego przy uniach unikaj `_`.

</details>

### Ćwiczenie 4: Filtr w stanie listy? (Pytanie)

Dlaczego filtr jest osobnym providerem, a nie polem w stanie notifiera `Zadania` (np. klasa `freezed` z polami `zadania` i `filtr`)? Co by się zmieniło w przebudowach?

<details>
<summary>Odpowiedź</summary>

Oba podejścia działają, ale osobne providery lepiej oddają, co od czego zależy. Wspólny stan oznacza, że zmiana filtra powiadamia każdego, kto obserwuje listę, np. `pozostaloProvider` przeliczyłby się po przełączeniu filtra, choć liczba zadań do zrobienia się nie zmieniła (wynik byłby ten sam, więc dalej by nie poszło, ale praca została wykonana). Do tego `updateShouldNotify` musiałby porównywać dwa różne rodzaje zmian naraz. Przy osobnych providerach `WyborFiltra` obserwuje tylko filtr, `Pozostalo` tylko listę, a `widoczneZadaniaProvider` łączy oba. Zasada: jeden provider na jeden kawałek stanu, który zmienia się z jednego powodu.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `state = [...state, x]` | nowa lista zamiast zmiany w miejscu | każda zmiana listy w notifierze |
| `[for (final z in state) if (…) z]` | nowa lista z filtrem lub podmianą | `usun`, `przelacz` |
| `container.listen(p, (poprz, nowa) {…})` | zbiera powiadomienia w teście | sprawdzanie, czy obserwatorzy się dowiedzą |
| `@freezed abstract class X with _$X` | klasa danych z `copyWith`, `==`, `toString` | modele, stan |
| `const factory X({…}) = _X;` | jedyne miejsce, gdzie opisujesz pola | razem z `@freezed` |
| `@Default(v)`, `@JsonKey(name: …)` | wartość domyślna, nazwa w JSON | pola modelu |
| `factory X.fromJson(…) => _$XFromJson(json);` | włącza `fromJson` i `toJson` | modele z serwera |
| `part 'x.freezed.dart';` / `part 'x.g.dart';` | łączy plik z wygenerowanym kodem | każdy plik z `@freezed` / JSON |
| `dart run build_runner build` / `watch` | generuje pliki | po każdej zmianie modelu / podczas pracy |
| `@freezed sealed class X` + kilka konstruktorów | unia: zamknięty zbiór wariantów | wynik operacji, stany |
| `switch (x) { A() => …, B(:final pole) => … }` | wyczerpujące dopasowanie wariantów | odczyt unii; bez `_` |
| `updateShouldNotify(previous, next)` | czy powiadamiać obserwatorów | gdy `==` daje zbędne powiadomienia |
| `listEquals(a, b)` | porównanie list element po elemencie | w `updateShouldNotify` dla list |

## Podsumowanie

1. Notifier powiadamia obserwatorów tylko wtedy, gdy `updateShouldNotify` zwróci `true`, a domyślnie porównuje starą i nową wartość przez `==`. Lista zmieniona w miejscu to ten sam obiekt, więc nikt nie dostaje powiadomienia.
2. Stanu nie zmieniasz, tylko go zastępujesz: nowa lista (`...`, `for`, `if` w literale), nowy obiekt (`copyWith`).
3. `freezed` generuje z jednej deklaracji `copyWith`, `==`, `hashCode`, `toString`, a z `json_serializable` także `fromJson` i `toJson`. Po każdej zmianie modelu potrzebny jest `build_runner`.
4. Obiekt notifiera żyje tak długo jak provider, a `build()` ustala stan początkowy i może się wykonać ponownie. Reguły zmiany stanu siedzą w metodach notifiera, a filtr i wartości pochodne to osobne providery.
5. Unia `freezed` (`sealed class`) opisuje wynik z kilkoma wariantami. `switch` bez gałęzi `_` jest wyczerpujący, więc nowy wariant od razu wskazuje miejsca do poprawienia.
6. Widget trzyma w `setState` tylko stan lokalny (kontroler, ostatni wynik), a tekst komunikatu tworzy w `build` z `context.l10n`.
7. `updateShouldNotify` w notifierze pozwala pominąć powiadomienia, gdy zawartość się nie zmieniła. Zwykły `Provider` zawsze porównuje przez `==`.
