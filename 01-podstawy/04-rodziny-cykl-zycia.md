---
id: "1.4"
title: "Rodziny i cykl życia: family, autoDispose, keepAlive"
difficulty: "intermediate"
section: "01-podstawy"
prerequisites:
  - "Dane asynchroniczne: FutureProvider, AsyncNotifier i AsyncValue"
---

# 1.4 Rodziny i cykl życia: `family`, `autoDispose`, `keepAlive`

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Dane asynchroniczne: FutureProvider, AsyncNotifier i AsyncValue](03-async-notifier.md); z tutorialu podstaw [Navigator i dialogi](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/01-navigator-dialogi.md)
- **Cele nauki:**
  1. Deklarować rodziny providerów (`family`) i rozumieć, dlaczego argument musi mieć sensowne `==`
  2. Sprzątać nieużywane providery przez `autoDispose` i wiedzieć, kiedy dokładnie to następuje
  3. Reagować na zdarzenia cyklu życia: `ref.onCancel`, `ref.onResume`, `ref.onDispose`
  4. Zatrzymywać provider przy życiu przez `ref.keepAlive` i budować z tego pamięć podręczną z czasem wygaśnięcia
  5. Pisać notifier z argumentem i wiedzieć, jak cykl życia wpływa na licznik ponowień

---

Do tej pory każdy provider miał jedną wartość na cały kontener: jeden licznik, jedną listę zadań. Ekran szczegółów zadania potrzebuje czegoś innego: osobnych danych dla zadania 1, zadania 2 i każdego kolejnego. Zadeklarowanie osobnego providera dla każdego id jest niemożliwe, bo id poznajesz dopiero w trakcie działania aplikacji. Do tego służą **rodziny**: jedna deklaracja, która dla każdego argumentu tworzy osobny provider.

Rodziny od razu stawiają drugie pytanie: co się dzieje z providerem zadania 7, gdy użytkownik zamknie jego ekran i nigdy do niego nie wróci? Domyślnie zostaje w pamięci na zawsze. W tym module nauczysz się decydować, jak długo provider żyje: sprzątać go, gdy nikt go nie używa (`autoDispose`), reagować na kolejne etapy jego życia i trzymać dane jeszcze przez chwilę po zamknięciu ekranu, żeby powrót był natychmiastowy. Na końcu zbudujesz listę zadań z ekranem szczegółów, który robi to wszystko naraz.

## 1. Zapytanie o jedno zadanie

Serwer z [tutorialu backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/01-http/03-routing.md) ma osobną trasę `GET /tasks/<id>`, która zwraca jedno zadanie albo odpowiedź 404, gdy takiego nie ma. Udawany serwer z [modułu 1.3](03-async-notifier.md#1-udawany-serwer) umie oddać tylko całą listę. Zamiast zmieniać plik z poprzedniego modułu, dopiszesz do niego **rozszerzenie** (`extension`), które wybiera jedno zadanie z listy, a gdy go nie znajdzie, rzuca `BrakZadania`, odpowiednik 404.

`BrakZadania` implementuje `Exception`, tak jak `BladSerwera`. Domyślna strategia ponawiania ponawiałaby go więc przez 47 sekund, choć zadanie nie pojawi się na serwerze tylko dlatego, że zapytasz jeszcze raz. Dlatego providery szczegółów dostaną strategię `ponawiajBledySerwera` z modułu 1.3, która ponawia tylko `BladSerwera`. Rozszerzenie wywołuje `pobierz()`, więc każde zapytanie o jedno zadanie zwiększa licznik `liczbaPobran`. Przyda się w testach do sprawdzania, ile razy naprawdę pytasz serwer. Utwórz `lib/m1_4/repozytorium_szczegolow.dart`:

```dart
// plik: lib/m1_4/repozytorium_szczegolow.dart
import '../m1_2/zadanie.dart';
import '../m1_3/repozytorium.dart';

/// Serwer nie zna zadania o tym id (w prawdziwym API: odpowiedź 404).
class BrakZadania implements Exception {
  const BrakZadania(this.id);

  final int id;

  @override
  String toString() => 'BrakZadania: nie ma zadania $id';
}

/// Zapytanie o jedno zadanie, jak `GET /tasks/<id>` w backendzie.
/// Udawany serwer z modułu 1.3 oddaje tylko całą listę, więc wybieramy z niej.
extension ZapytanieOZadanie on RepozytoriumZadan {
  Future<Zadanie> pobierzZadanie(int id) async {
    for (final zadanie in await pobierz()) {
      if (zadanie.id == id) return zadanie;
    }
    throw BrakZadania(id);
  }
}
```

## 2. Rodzina: jeden provider na każdy argument

Rodzinę deklarujesz, dopisując `.family` do rodzaju providera. Funkcja dostaje wtedy drugi parametr, argument, a typ argumentu jest ostatnim parametrem typu:

```dart nocheck
final zadanieProvider = FutureProvider.family<Zadanie, int>((ref, id) {
```

`zadanieProvider` nie jest providerem, tylko rodziną: przepisem na providery. Konkretny provider dostajesz, wywołując rodzinę z argumentem: `zadanieProvider(1)`, `zadanieProvider(2)`. Każdy z nich ma w kontenerze własny stan, własne ładowanie i własny błąd, a `ref.watch(zadanieProvider(1))` zwraca `AsyncValue<Zadanie>` jak każdy `FutureProvider`. Linia z `debugPrint` pokaże, kiedy provider naprawdę pyta serwer. Utwórz `lib/m1_4/zadanie_po_id.dart`:

```dart
// plik: lib/m1_4/zadanie_po_id.dart
import 'package:flutter/foundation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/repozytorium.dart';
import 'repozytorium_szczegolow.dart';

/// Jedno zadanie z serwera. Rodzina: osobny provider dla każdego id.
final zadanieProvider = FutureProvider.family<Zadanie, int>((ref, id) {
  debugPrint('zadanieProvider($id): pobieram');
  return ref.watch(repozytoriumProvider).pobierzZadanie(id);
});
```

Jak zachowuje się rodzina, najprościej sprawdzić bez ekranu, w kontenerze z [modułu 1.1](01-provider-i-ref.md#3-sprawdzenie-bez-widgetów-providercontainer). Pierwszy test czyta zadanie 1, zadanie 2 i jeszcze raz zadanie 1. `container.allProviders(family: …)` zwraca providery z rodziny, które żyją w kontenerze. Utwórz `test/m1_4/rodzina_test.dart`:

```dart
// plik: test/m1_4/rodzina_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_3/repozytorium.dart';
import 'package:stan/m1_4/zadanie_po_id.dart';

void main() {
  test('każde id to osobny provider z własnym stanem', () async {
    final repo = RepozytoriumZadan(opoznienie: Duration.zero);
    final container = ProviderContainer.test(
      overrides: [repozytoriumProvider.overrideWithValue(repo)],
    );

    final pierwsze = await container.read(zadanieProvider(1).future);
    final drugie = await container.read(zadanieProvider(2).future);
    final znowuPierwsze = await container.read(zadanieProvider(1).future);

    expect(pierwsze.tytul, 'Kupić mleko');
    expect(drugie.tytul, 'Napisać testy');
    expect(znowuPierwsze, same(pierwsze));
    expect(repo.liczbaPobran, 2);
    expect(container.allProviders(family: zadanieProvider), hasLength(2));
  });

  test('równe argumenty dają równe providery', () {
    expect(zadanieProvider(1), equals(zadanieProvider(1)));
    expect(zadanieProvider(1), isNot(equals(zadanieProvider(2))));
  });
}
```

```console
$ flutter test test/m1_4/rodzina_test.dart
00:00 +0: loading /…/stan/test/m1_4/rodzina_test.dart
00:00 +0: każde id to osobny provider z własnym stanem
zadanieProvider(1): pobieram
zadanieProvider(2): pobieram
00:00 +1: równe argumenty dają równe providery
00:00 +2: All tests passed!
```

Serwer dostał dwa zapytania, nie trzy. Drugi odczyt zadania 1 trafił do tego samego providera co pierwszy i dostał zapamiętany wynik, ten sam obiekt (`same`).

### Jak to działa

`zadanieProvider(1)` za każdym razem tworzy **nowy obiekt** providera. Kontener nie porównuje ich przez `identical`, tylko przez `==`, a dwa providery z rodziny są równe, gdy pochodzą z tej samej rodziny i mają równe argumenty (`LegacyProviderMixin.operator ==` w `riverpod/lib/src/core/provider/provider.dart`). Dlatego `zadanieProvider(1)` w widgecie i `zadanieProvider(1)` w teście albo w innym providerze wskazują ten sam stan, choć to różne obiekty. Kontener trzyma wartości w mapie, której kluczem jest provider, więc liczą się `==` i `hashCode` argumentu.

Rodzinę można też unieważnić w całości: `ref.invalidate(zadanieProvider)` (bez argumentu) przelicza wszystkie żyjące providery z tej rodziny. `ref.invalidate(zadanieProvider(1))` przelicza tylko jeden.

## 3. Równość argumentów

Skoro kontener szuka providera po `==` argumentu, argument musi mieć sensowne `==`. `int`, `String`, `bool` i `enum` mają je z natury. Kłopot zaczyna się, gdy chcesz przekazać kilka wartości naraz, np. filtr wyszukiwania z tekstem i flagą. Zwykła klasa bez nadpisanego `==` porównuje obiekty po tożsamości: `Filtr('a') == Filtr('a')` to `false`.

> **Pułapka:** argument bez `==` daje nieskończone ładowanie. W `build` piszesz `ref.watch(wynikProvider(Filtr('a')))`. Każde wywołanie `build` tworzy nowy obiekt `Filtr`, więc kontener widzi nowy provider, którego jeszcze nie ma, i zaczyna ładowanie od zera. Gdy dane przyjdą, widget się przebudowuje, tworzy kolejny `Filtr` i znowu widzi pusty provider. Ekran na zawsze zostaje w stanie ładowania, a serwer dostaje zapytanie za zapytaniem. Test `argument bez ==: każda przebudowa to nowy provider` w `test/m1_4/fakty_test.dart` liczy co najmniej pięć wywołań w pół sekundy, a tekst na ekranie przez cały czas to „ładowanie”. Analizator tego nie zauważy. Pakiet `riverpod_lint` z [modułu 1.5](05-generator.md) ma na to regułę `provider_parameters`.

Są trzy dobre rozwiązania:

- **Rekord.** Rekordy w Darcie mają `==` porównujące pola, więc `rekordProvider((od: 0, ile: 10))` w dwóch miejscach to ten sam provider. Najprostsze, gdy parametrów jest kilka (ćwiczenie 2).
- **Klasa z `freezed`.** `freezed` generuje `==` i `hashCode` ([moduł 1.2](02-notifier-freezed.md#2-niezmienne-zadanie-z-freezed)). Dobre, gdy argument to model, którego i tak używasz gdzie indziej.
- **Stała.** Obiekty `const` z tymi samymi polami to ten sam obiekt, więc są równe nawet bez `==`. Działa tylko dla wartości znanych w czasie kompilacji.

Listy, mapy i zbiory **nie** porównują zawartości: `[1, 2] == [1, 2]` to `false`. Nie przekazuj literału listy jako argumentu rodziny.

## 4. `autoDispose`: sprzątanie nieużywanych providerów

Provider zadeklarowany ręcznie żyje tak długo jak kontener. W [module 0.1](../00-start/01-riverpod-w-pigulce.md#5-riverpod-3-a-riverpod-2) padło, że w Riverpodzie 3 ręczny provider domyślnie **nie** jest `autoDispose`. Dla listy zadań to dobrze: ma być dostępna przez cały czas działania aplikacji. Dla rodziny to wyciek. Użytkownik, który obejrzał sto zadań, ma w kontenerze sto providerów, a każdy trzyma zadanie, którego być może nigdy więcej nie zobaczy. Komentarz do `family` w źródłach Riverpoda (`riverpod/lib/src/builder.dart`) mówi wprost: łącz `family` z `autoDispose`.

Provider **`autoDispose`** jest usuwany z kontenera, gdy nikt go już nie obserwuje. Deklarujesz go, dopisując `.autoDispose`, także razem z rodziną (`FutureProvider.autoDispose.family<…>`). Równoważny zapis to parametr `isAutoDispose: true` (`FutureProvider.family<Zadanie, int>(…, isAutoDispose: true)`), który Riverpod 3 dodał obok starszej formy.

„Obserwuje” znaczy tu: ma słuchacza. Słuchaczem jest każdy `ref.watch` i `ref.listen`, w widgecie i w innym providerze. Gdy znika ostatni (widget opuszcza drzewo, provider zależny zostaje usunięty, test zamyka subskrypcję), provider `autoDispose` traci stan. Następny odczyt zaczyna od zera: woła funkcję providera jeszcze raz i znowu pyta serwer.

Usunięcie nie następuje w chwili zniknięcia słuchacza, tylko chwilę później, w osobnym kroku planisty Riverpoda (klasa `ProviderScheduler` w `riverpod/lib/src/core/scheduler.dart`: „Providers are disposed if they spent at least one full frame without any listener”). Jeśli w tym czasie pojawi się nowy słuchacz, provider nie jest usuwany. Dzięki temu widget, który przy przebudowie przestaje obserwować provider i od razu zaczyna znowu, nie traci danych. W teście bez widgetów ten krok wykonuje `await container.pump()`.

> **Pułapka:** `ref.read` nie jest słuchaczem. Gdy w obsłudze kliknięcia wywołujesz `ref.read(licznikProvider.notifier).dodaj()` na notifierze `autoDispose`, którego nikt nie obserwuje, `read` tworzy provider, `dodaj` zmienia stan, a chwilę później provider znika razem ze zmianą. Test `read notifiera autoDispose bez słuchacza: stan ginie` w `test/m1_4/fakty_test.dart`: zaraz po `dodaj()` stan to 1, po `container.pump()` provider dostaje `onDispose`, a kolejny odczyt daje 0. Stan, który ma przetrwać bez obserwatorów, nie może być `autoDispose` (albo musi użyć `keepAlive`, sekcja 6).

## 5. Cykl życia: `onCancel`, `onResume`, `onDispose`

Provider może zareagować na każdy etap swojego życia. W funkcji providera (albo w `build` notifiera) rejestrujesz funkcje, które Riverpod wywoła w odpowiedniej chwili:

| Metoda | Kiedy Riverpod ją wywołuje |
|---|---|
| `ref.onCancel` | provider stracił ostatniego aktywnego słuchacza: ostatni zniknął albo wszystkie zostały wstrzymane |
| `ref.onResume` | po `onCancel` provider znowu ma aktywnego słuchacza: nowego albo wznowionego |
| `ref.onDispose` | stan providera jest niszczony: przed **każdym** przeliczeniem i przy usunięciu providera |
| `ref.onAddListener`, `ref.onRemoveListener` | przy każdym dodaniu i usunięciu słuchacza (rzadziej potrzebne) |

`onDispose` zasługuje na uwagę. Nazwa sugeruje „provider znika”, ale Riverpod woła ją także wtedy, gdy provider się przelicza: po zmianie obserwowanej zależności, po `invalidate` i przed każdą próbą ponowienia (`ProviderElement.runOnDispose` w `riverpod/lib/src/core/element.dart`). To właściwe miejsce na sprzątanie wszystkiego, co utworzyło **jedno wykonanie** funkcji providera: zamknięcie strumienia, anulowanie minutnika, przerwanie zapytania. Po wywołaniu Riverpod czyści listy zarejestrowanych funkcji, a nowe wykonanie rejestruje je od nowa.

Wstrzymanie znasz z [modułu 0.1](../00-start/01-riverpod-w-pigulce.md#5-riverpod-3-a-riverpod-2): ekran zasłonięty przez inny w `Navigator` wstrzymuje swoje `ref.watch`. Provider, którego wszyscy słuchacze są wstrzymani, dostaje `onCancel`, ale nie jest usuwany, nawet gdy jest `autoDispose`, bo słuchacze wciąż istnieją. Po powrocie na ekran dostaje `onResume`.

Pełny obraz pokazuje diagram:

```mermaid
stateDiagram-v2
  state "Aktywny" as A
  state "Bez aktywnych słuchaczy" as B
  state "Usunięty" as U
  [*] --> A: pierwszy watch/listen<br/>build()
  A --> A: przeliczenie (zmiana zależności, invalidate)<br/>onDispose, potem build()
  A --> B: ostatni słuchacz znika albo wszyscy wstrzymani<br/>onCancel
  B --> A: nowy słuchacz albo wznowienie<br/>onResume
  B --> U: autoDispose, brak keepAlive i żadnego słuchacza<br/>onDispose (w najbliższej klatce)
  U --> [*]
```

Wersja `zadanieProvider` z `autoDispose` wypisuje każde z tych zdarzeń. Utwórz `lib/m1_4/sprzatanie.dart`:

```dart
// plik: lib/m1_4/sprzatanie.dart
import 'package:flutter/foundation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/repozytorium.dart';
import 'repozytorium_szczegolow.dart';

/// Jak zadanieProvider, ale sprzątany, gdy nikt go już nie obserwuje.
/// Wypisuje każde zdarzenie cyklu życia.
final zadanieSprzataneProvider = FutureProvider.autoDispose
    .family<Zadanie, int>((ref, id) {
      debugPrint('zadanie $id: pobieram');
      ref.onCancel(() => debugPrint('zadanie $id: onCancel'));
      ref.onResume(() => debugPrint('zadanie $id: onResume'));
      ref.onDispose(() => debugPrint('zadanie $id: onDispose'));
      return ref.watch(repozytoriumProvider).pobierzZadanie(id);
    });
```

Test przeprowadza provider przez cały cykl. `ProviderSubscription`, czyli wynik `container.listen`, ma metody `pause()` i `resume()`: robią to samo, co `TickerMode` z widgetem. Utwórz `test/m1_4/sprzatanie_test.dart`:

```dart
// plik: test/m1_4/sprzatanie_test.dart
import 'package:flutter/foundation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_3/repozytorium.dart';
import 'package:stan/m1_4/sprzatanie.dart';

void main() {
  test('cykl życia providera autoDispose', () async {
    final container = ProviderContainer.test(
      overrides: [
        repozytoriumProvider.overrideWithValue(
          RepozytoriumZadan(opoznienie: Duration.zero),
        ),
      ],
    );
    final rodzina = zadanieSprzataneProvider;

    debugPrint('--- pierwszy słuchacz');
    final sub = container.listen(rodzina(1), (_, _) {});
    await container.read(rodzina(1).future);

    debugPrint('--- wstrzymanie i wznowienie');
    sub.pause();
    sub.resume();

    debugPrint('--- ostatni słuchacz znika');
    sub.close();
    expect(container.allProviders(family: rodzina), hasLength(1));
    await container.pump();
    expect(container.allProviders(family: rodzina), isEmpty);
  });
}
```

```console
$ flutter test test/m1_4/sprzatanie_test.dart
00:00 +0: loading /…/stan/test/m1_4/sprzatanie_test.dart
00:00 +0: cykl życia providera autoDispose
--- pierwszy słuchacz
zadanie 1: pobieram
--- wstrzymanie i wznowienie
zadanie 1: onCancel
zadanie 1: onResume
--- ostatni słuchacz znika
zadanie 1: onCancel
zadanie 1: onDispose
00:00 +1: All tests passed!
```

`onCancel` przychodzi dwa razy: przy wstrzymaniu jedynego słuchacza i przy jego zamknięciu. `onDispose` tylko raz, po zamknięciu, i dopiero po `container.pump()`. Zaraz po `sub.close()` provider wciąż jest w kontenerze (`hasLength(1)`).

## 6. `keepAlive` i pamięć podręczna z czasem wygaśnięcia

`autoDispose` rozwiązuje wyciek, ale tworzy nowy problem. Użytkownik otwiera szczegóły zadania, wraca do listy i po sekundzie otwiera je znowu. Provider został usunięty, więc ekran pokazuje kółko i pyta serwer o dane, które miał przed chwilą. Lepiej trzymać dane jeszcze przez jakiś czas po zamknięciu ekranu: dość długo, żeby powrót był natychmiastowy, i dość krótko, żeby nie gromadzić niepotrzebnych zadań.

Narzędziem jest **`ref.keepAlive()`**. Wywołany w providerze `autoDispose` blokuje usunięcie i zwraca `KeepAliveLink`. Dopóki ten obiekt nie zostanie zamknięty (`link.close()`), provider nie zniknie, nawet bez słuchaczy. Gdy zamkniesz ostatni link, a słuchaczy nadal nie ma, provider jest usuwany jak zwykle. Przy przeliczeniu Riverpod porzuca wszystkie linki razem z funkcjami cyklu życia, więc funkcja providera wywołuje `keepAlive` od nowa przy każdym wykonaniu.

Pamięć podręczna z czasem wygaśnięcia to `keepAlive` połączony z cyklem życia:

- `onCancel` (ostatni słuchacz zniknął): włącz minutnik, który po upływie czasu zamknie link;
- `onResume` (ktoś wrócił przed czasem): wyłącz minutnik, link zostaje;
- `onDispose` (przeliczenie albo usunięcie): wyłącz minutnik, żeby nie zamknął linku nowego wykonania.

Te trzy kroki przydadzą się w każdym providerze, który ma pamiętać dane przez określony czas. Dlatego zamykasz je w rozszerzeniu `Ref`, a provider wywołuje jedną linię: `ref.zachowajPrzez(const Duration(seconds: 30))`. Utwórz `lib/m1_4/pamiec_podreczna.dart`:

```dart
// plik: lib/m1_4/pamiec_podreczna.dart
import 'dart:async';

import 'package:flutter_riverpod/flutter_riverpod.dart';

extension ZachowajPrzez on Ref {
  /// Provider autoDispose nie znika od razu, gdy przestaje być obserwowany,
  /// tylko po [czas]. Jeśli ktoś wróci wcześniej, odliczanie się zeruje.
  void zachowajPrzez(Duration czas) {
    final link = keepAlive();
    Timer? minutnik;
    onCancel(() => minutnik = Timer(czas, link.close));
    onResume(() => minutnik?.cancel());
    onDispose(() => minutnik?.cancel());
  }
}
```

### Jak to działa

`zachowajPrzez` wywołuje `keepAlive()` od razu, więc provider jest zablokowany przed usunięciem przez cały czas, gdy ktoś go obserwuje, i jeszcze 30 s potem. Dwa testy w `test/m1_4/fakty_test.dart` sprawdzają szczegóły. Pierwszy: po zniknięciu słuchacza provider żyje 29 s, po 31 s już nie, a powrót słuchacza w trakcie odliczania zatrzymuje je, więc następne odliczanie zaczyna się od zera. Drugi dotyczy wstrzymania: `onCancel` włącza minutnik także wtedy, gdy słuchacz jest tylko wstrzymany. Po 30 s link się zamyka, ale provider nie znika, bo wstrzymany słuchacz nadal istnieje. Zniknie dopiero wtedy, gdy ten słuchacz zostanie zamknięty.

Gotowego parametru „trzymaj przez N sekund” Riverpod 3.5 nie ma. Konstruktory providerów przyjmują tylko `name`, `dependencies`, `retry` i `isAutoDispose` (`riverpod/lib/src/builder.dart`), więc taki mechanizm składasz sam z `keepAlive`, `onCancel` i minutnika, jak wyżej.

## 7. Ekran szczegółów: rodzina notifierów

Ekran szczegółów pokazuje zadanie i pozwala je przełączyć, więc potrzebuje notifiera, a nie `FutureProvider`. Rodzina notifierów działa trochę inaczej niż rodzina funkcji. Argument nie trafia do `build()`, tylko do **konstruktora** notifiera. `AsyncNotifierProvider.family` dostaje funkcję, która z argumentu tworzy notifier, a `SzczegolyZadania.new` to dokładnie taka funkcja: konstruktor z jednym parametrem.

```dart nocheck
class SzczegolyZadania extends AsyncNotifier<Zadanie> {
  SzczegolyZadania(this._id);

  final int _id;
```

Pole `_id` jest prywatne. Notifier nie powinien wystawiać publicznych pól poza `state`, bo widget mógłby je czytać z pominięciem obserwowania (reguła `avoid_public_notifier_properties` z `riverpod_lint`). Id i tak zna widget, który wywołał `szczegolyZadaniaProvider(id)`.

`build()` łączy wszystko z tego modułu: wypisuje, kiedy pyta serwer i kiedy stan jest niszczony, zatrzymuje dane na 30 s po zamknięciu ekranu i pobiera zadanie przez rozszerzenie z sekcji 1:

```dart nocheck
  @override
  Future<Zadanie> build() {
    debugPrint('szczegóły $_id: pobieram');
    ref.onDispose(() => debugPrint('szczegóły $_id: onDispose'));
    ref.zachowajPrzez(const Duration(seconds: 30));
    return ref.watch(repozytoriumProvider).pobierzZadanie(_id);
  }
```

Deklaracja ma trzy parametry typu: klasę notifiera, typ stanu i typ argumentu. `retry` działa jak w module 1.3:

```dart nocheck
final szczegolyZadaniaProvider = AsyncNotifierProvider.autoDispose
    .family<SzczegolyZadania, Zadanie, int>(
      SzczegolyZadania.new,
      retry: ponawiajBledySerwera,
    );
```

Metoda `przelacz` robi to samo co w `ZadaniaSerwera` z modułu 1.3: czeka na serwer, sprawdza `ref.mounted` i ustawia stan. Na końcu unieważnia `zadaniaZSerweraProvider` z podglądu w module 1.3, bo lista pod ekranem szczegółów ma już nieaktualny stan tego zadania. Lista jest w tym czasie wstrzymana (zasłania ją ekran szczegółów), więc pobierze się ponownie po powrocie.

Zacznij od tekstów. Dopisz do `lib/l10n/app_pl.arb`:

```json
  "rodzinyTytul": "Zadanie nr {id}",
  "@rodzinyTytul": {"description": "Tytuł ekranu szczegółów zadania (moduł 1.4)", "placeholders": {"id": {"type": "int"}}},
  "rodzinyZrobione": "Zrobione",
  "@rodzinyZrobione": {"description": "Stan zadania na ekranie szczegółów (moduł 1.4)"},
  "rodzinyDoZrobienia": "Do zrobienia",
  "@rodzinyDoZrobienia": {"description": "Stan zadania na ekranie szczegółów (moduł 1.4)"},
  "rodzinyOznaczZrobione": "Oznacz jako zrobione",
  "@rodzinyOznaczZrobione": {"description": "Przycisk na ekranie szczegółów niezrobionego zadania (moduł 1.4)"},
  "rodzinyOznaczNiezrobione": "Oznacz jako niezrobione",
  "@rodzinyOznaczNiezrobione": {"description": "Przycisk na ekranie szczegółów zrobionego zadania (moduł 1.4)"},
  "rodzinyBlad": "Nie udało się pobrać zadania",
  "@rodzinyBlad": {"description": "Błąd pobierania szczegółów zadania (moduł 1.4)"},
  "rodzinyBrak": "Nie ma takiego zadania",
  "@rodzinyBrak": {"description": "Serwer nie zna zadania o danym id (moduł 1.4)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "rodzinyTytul": "Task #{id}",
  "rodzinyZrobione": "Done",
  "rodzinyDoZrobienia": "To do",
  "rodzinyOznaczZrobione": "Mark as done",
  "rodzinyOznaczNiezrobione": "Mark as not done",
  "rodzinyBlad": "Could not load the task",
  "rodzinyBrak": "There is no such task"
```

Po zapisaniu: `flutter gen-l10n`. Ekrany używają też kluczy `asyncTytul` i `asyncSprobujPonownie` z modułu 1.3.

Plik ma dwa ekrany. `EkranListy` pokazuje zadania z `zadaniaZSerweraProvider` tak jak ekran z sekcji 7 modułu 1.3 (gałąź z danymi najpierw), a kliknięcie wiersza otwiera szczegóły przez `Navigator.push` z [tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/01-navigator-dialogi.md). `EkranSzczegolow` dostaje `id` w konstruktorze i obserwuje `szczegolyZadaniaProvider(id)`. Jego `switch` ma dwie gałęzie błędu. Pierwsza rozpoznaje `BrakZadania` wzorcem obiektu na polu `error`, bo takiego błędu nie ma sensu ponawiać:

```dart nocheck
          AsyncError(error: BrakZadania()) => Text(
            context.l10n.rodzinyBrak,
            style: tekst.titleMedium,
          ),
```

Druga obsługuje pozostałe błędy i ma przycisk „Spróbuj ponownie”. Ten przycisk unieważnia provider z parametrem `asReload: true`. Dlaczego, wyjaśnia sekcja 8:

```dart nocheck
                onPressed: () => ref.invalidate(
                  szczegolyZadaniaProvider(id),
                  asReload: true,
                ),
```

Utwórz `lib/m1_4/szczegoly.dart`:

<details><summary>Pełny plik: <code>lib/m1_4/szczegoly.dart</code> (153 linie)</summary>

```dart
// plik: lib/m1_4/szczegoly.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/ekran_zadan.dart' show zapisz;
import '../m1_3/podglad.dart';
import '../m1_3/repozytorium.dart';
import '../m1_3/zadania_serwera.dart' show ponawiajBledySerwera;
import '../wspolne/aplikacja.dart';
import 'pamiec_podreczna.dart';
import 'repozytorium_szczegolow.dart';

/// Szczegóły jednego zadania. Argument rodziny trafia do konstruktora.
class SzczegolyZadania extends AsyncNotifier<Zadanie> {
  SzczegolyZadania(this._id);

  final int _id;

  @override
  Future<Zadanie> build() {
    debugPrint('szczegóły $_id: pobieram');
    ref.onDispose(() => debugPrint('szczegóły $_id: onDispose'));
    ref.zachowajPrzez(const Duration(seconds: 30));
    return ref.watch(repozytoriumProvider).pobierzZadanie(_id);
  }

  Future<void> przelacz() async {
    final zmienione = await ref.read(repozytoriumProvider).przelacz(_id);
    if (!ref.mounted) return;
    state = AsyncData(zmienione);
    // Lista na poprzednim ekranie ma już nieaktualny stan tego zadania.
    ref.invalidate(zadaniaZSerweraProvider);
  }
}

final szczegolyZadaniaProvider = AsyncNotifierProvider.autoDispose
    .family<SzczegolyZadania, Zadanie, int>(
      SzczegolyZadania.new,
      retry: ponawiajBledySerwera,
    );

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
$ flutter run -d chrome -t lib/m1_4/szczegoly.dart --dart-define=SZANSA_BLEDU=0
```

Kliknij „Kupić mleko”:

![Ekran „Zadanie nr 1”: tytuł „Kupić mleko”, etykieta „Do zrobienia” i przycisk „Oznacz jako zrobione”](img/m1_4_szczegoly.png)

Wróć strzałką i otwórz to samo zadanie jeszcze raz przed upływem 30 s: szczegóły pojawiają się od razu, bez kółka, a w konsoli nie ma nowego „pobieram”. Odczekaj dłużej niż 30 s na liście i otwórz je znowu: konsola pokaże `szczegóły 1: onDispose` (po upływie czasu), a przy ponownym otwarciu `szczegóły 1: pobieram`. Ten sam scenariusz, z czasem przewijanym przez test, sprawdza pierwszy test w `test/m1_4/szczegoly_test.dart`:

```console
$ flutter test test/m1_4/szczegoly_test.dart --plain-name 'zostają w pamięci'
00:00 +0: loading /…/stan/test/m1_4/szczegoly_test.dart
00:00 +0: szczegóły zostają w pamięci przez 30 s po wyjściu
--- otwieram zadanie 1
szczegóły 1: pobieram
--- wracam i po 10 s otwieram ponownie
--- wracam i czekam 31 s
szczegóły 1: onDispose
--- otwieram ponownie
szczegóły 1: pobieram
szczegóły 1: onDispose
00:00 +1: All tests passed!
```

Ostatnie `onDispose` to zamknięcie kontenera po teście. Pozostałe testy w tym pliku sprawdzają przełączanie (po powrocie lista ma zaktualizowaną ikonę), nieistniejące zadanie (`EkranSzczegolow(id: 99)` pokazuje „Nie ma takiego zadania” po jednym zapytaniu, bez ponawiania), przycisk „Spróbuj ponownie” i wersję angielską.

> **Pułapka:** w teście ekranu z przyciskiem wstecz nie zadziała `tester.pageBack()`. Kończy się komunikatem `One back button expected on screen`, bo szuka klasy `BackButton` z `package:flutter/material.dart`, a `AppBar` z `material_ui` tworzy `BackButton` z `material_ui`. Testy w tym module stukają wprost: `await tester.tap(find.byType(BackButton));`, gdzie `BackButton` pochodzi z importu `material_ui`.

## 8. Cykl życia a licznik ponowień

[Moduł 1.3](03-async-notifier.md#własna-strategia-albo-żadna) zostawił otwarte pytanie. Licznik ponowień nie zeruje się po udanym ładowaniu ani po zwykłym `invalidate`, więc gdy strategia raz wyczerpie limit, „Spróbuj ponownie” daje już tylko jedną próbę. Co zeruje licznik?

Licznik jest polem obiektu, który w kontenerze przechowuje stan providera (`ProviderElement._retryCount` w `riverpod/lib/src/core/element.dart`). Zerują go dwie rzeczy:

1. **Usunięcie providera.** Provider `autoDispose`, który stracił słuchaczy i został usunięty, przy następnym odczycie dostaje nowy obiekt stanu, a z nim licznik równy 0. Test `licznik ponowień: usunięty provider autoDispose zaczyna od 0` w `test/m1_4/fakty_test.dart`: strategia z dwoma ponowieniami daje 3 próby, a po usunięciu i ponownym słuchaniu kolejne 3. Dla ekranu szczegółów znaczy to, że wyjście z ekranu i powrót po wygaśnięciu pamięci podręcznej zaczyna ponawianie od nowa.
2. **Przeliczenie typu „reload”.** `buildState` zeruje licznik, gdy przeliczenie wywołała zmiana obserwowanej zależności. To samo oznaczenie ustawia `ref.invalidate(provider, asReload: true)` (`invalidateSelf` w tym samym pliku). Test `licznik ponowień: invalidate nie zeruje, asReload zeruje`: po wyczerpaniu limitu zwykłe `invalidate` daje jedną próbę, a `invalidate` z `asReload: true` znowu próbę i dwa ponowienia.

Dlatego przycisk „Spróbuj ponownie” w `EkranSzczegolow` używa `asReload: true`. Gdy użytkownik sam prosi o ponowienie, należy mu się pełna strategia, a nie jedna próba. Test `„Spróbuj ponownie” z asReload: ponawianie od nowa` w `test/m1_4/szczegoly_test.dart` sprawdza, że przy zawsze zawodnym serwerze pierwsze ładowanie i ponowienie po kliknięciu wysyłają po 4 zapytania.

`asReload` ma też drugi skutek: stan w czasie przeliczenia jest traktowany jak po zmianie zależności (`isReloading`, a nie `isRefreshing`), więc `when` z ustawieniami domyślnymi pokaże `loading` zamiast starych danych ([moduł 1.3, sekcja 3](03-async-notifier.md#3-odświeżanie-invalidate-refresh-i-stare-dane)). Na ekranie błędu bez danych nie ma to znaczenia. Zachowanie z punktu 2 nie jest opisane w dokumentacji `invalidate`, wynika z kodu Riverpoda 3.5.0 i sprawdza je test. Po aktualizacji Riverpoda uruchom testy, zanim na nim polegniesz.

Lista zadań z modułu 1.3 (`zadaniaSerweraProvider`) nie jest `autoDispose` i ma żyć przez cały czas działania aplikacji, więc punkt 1 jej nie dotyczy. Jeśli jej przycisk „Spróbuj ponownie” ma dawać pełne ponawianie, dopisz do jego `invalidate` parametr `asReload: true`.

## Ćwiczenia

### Ćwiczenie 1: Filtr bez równości (Przewidź wynik)

Masz rodzinę `wynikProvider = FutureProvider.family<String, Filtr>(…)`, w której `Filtr` to zwykła klasa z jednym polem `tekst`, bez nadpisanego `==`. W `build` widgetu piszesz `ref.watch(wynikProvider(Filtr('a')))`, a funkcja providera czeka 100 ms na wynik. Co zobaczy użytkownik? Jak to naprawić bez zmiany wywołania w widgecie?

<details>
<summary>Odpowiedź</summary>

Wieczne ładowanie. Każde `build` tworzy nowy `Filtr`, a bez `==` dwa obiekty nie są równe, więc każde `build` obserwuje nowy provider w stanie `AsyncLoading`. Gdy jakiś provider skończy ładowanie, widget się przebudowuje i trafia na kolejny nowy. Test `argument bez ==: każda przebudowa to nowy provider` w `test/m1_4/fakty_test.dart` liczy co najmniej pięć wywołań w ciągu pół sekundy. Naprawa bez zmiany wywołania: nadaj klasie `Filtr` równość, np. przez `@freezed` albo ręczne `operator ==` i `hashCode`. Gdyby wolno było zmienić wywołanie, wystarczyłby rekord `(tekst: 'a')` albo `const Filtr('a')` z konstruktorem `const`.

</details>

### Ćwiczenie 2: Strona listy (Zadanie)

Napisz w `lib/m1_4/cwiczenie_strona.dart` rodzinę `stronaZadanProvider`, która zwraca fragment listy zadań z serwera: od pozycji `od`, najwyżej `ile` zadań. Oba parametry mają być jednym argumentem rodziny. Provider ma być sprzątany, gdy nikt go nie obserwuje.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_4/cwiczenie_strona.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/repozytorium.dart';

/// Dwa parametry w jednym argumencie: rekord ma == porównujące pola.
typedef Strona = ({int od, int ile});

final stronaZadanProvider = FutureProvider.autoDispose
    .family<List<Zadanie>, Strona>((ref, strona) async {
      final wszystkie = await ref.watch(repozytoriumProvider).pobierz();
      return wszystkie.skip(strona.od).take(strona.ile).toList();
    });
```

Rekord `({int od, int ile})` ma `==` i `hashCode` liczone z pól, więc `stronaZadanProvider((od: 1, ile: 2))` w dwóch miejscach to ten sam provider. Alias `typedef Strona` skraca zapis typu. `.autoDispose` jest tu ważne, bo stron może być wiele, a każda kombinacja `od` i `ile` to osobny provider. Test w `test/m1_4/cwiczenia_test.dart` sprawdza, że strona `(od: 1, ile: 2)` zawiera zadania 2 i 3 i że serwer dostał jedno zapytanie.

</details>

### Ćwiczenie 3: Bez zapamiętywania błędów (Zadanie)

`zachowajPrzez` w `SzczegolyZadania` zapamiętuje także błąd: jeśli pobranie zawiodło, a użytkownik wróci w ciągu 30 s, zobaczy ten sam błąd zamiast nowej próby. Napisz w `lib/m1_4/cwiczenie_tylko_dane.dart` rodzinę `zadanieTylkoDaneProvider` (wystarczy `FutureProvider`), która zapamiętuje na 30 s tylko udane pobranie.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
// plik: lib/m1_4/cwiczenie_tylko_dane.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../m1_2/zadanie.dart';
import '../m1_3/repozytorium.dart';
import '../m1_3/zadania_serwera.dart' show ponawiajBledySerwera;
import 'pamiec_podreczna.dart';
import 'repozytorium_szczegolow.dart';

/// Zapamiętuje tylko udane pobranie. Błąd znika razem z ostatnim słuchaczem.
final zadanieTylkoDaneProvider = FutureProvider.autoDispose
    .family<Zadanie, int>((ref, id) async {
      final zadanie = await ref.watch(repozytoriumProvider).pobierzZadanie(id);
      if (ref.mounted) ref.zachowajPrzez(const Duration(seconds: 30));
      return zadanie;
    }, retry: ponawiajBledySerwera);
```

`zachowajPrzez` jest wywoływane dopiero po udanym `await`. Gdy pobranie rzuci wyjątek, ta linia się nie wykona, provider nie ma linku `keepAlive` i znika razem z ostatnim słuchaczem. Sprawdzenie `ref.mounted` jest konieczne: jeśli użytkownik zamknie ekran w trakcie pobierania, provider zostanie usunięty, zanim serwer odpowie, a `keepAlive()` na usuniętym providerze rzuca wyjątek (moduł 1.3, sekcja 6). Dwa testy w `test/m1_4/cwiczenia_test.dart` sprawdzają oba przypadki: po błędzie provider znika zaraz po zamknięciu słuchacza, po sukcesie żyje jeszcze 29 s.

</details>

### Ćwiczenie 4: Licznik, który się zeruje (Pytanie)

Kolega zmienia `zrobioneProvider` z modułu 1.1 na `NotifierProvider.autoDispose`, „żeby nie zajmował pamięci”. Ekran licznika działa jak wcześniej. Potem dodaje drugi ekran, który tylko wywołuje `ref.read(zrobioneProvider.notifier).dodaj()`, bez żadnego `watch`, i otwiera go zamiast ekranu licznika. Po powrocie do ekranu licznika widzi 0. Dlaczego?

<details>
<summary>Odpowiedź</summary>

Gdy otwarty jest tylko drugi ekran, nikt nie obserwuje `zrobioneProvider`: `ref.read` nie jest słuchaczem. Każde kliknięcie tworzy provider, zwiększa stan, a chwilę później provider jest usuwany razem ze zmianą. Ekran licznika po powrocie tworzy go od nowa, z `build()` zwracającym 0. Jeśli ekran licznika został pod spodem w `Navigator`, to nadal jest słuchaczem (wstrzymanym) i provider nie znika. Problem pojawia się, gdy ekran licznika został zamknięty albo zastąpiony. Stan, który ma żyć niezależnie od ekranów, nie powinien być `autoDispose`. Test `read notifiera autoDispose bez słuchacza: stan ginie` w `test/m1_4/fakty_test.dart` pokazuje to na samym kontenerze.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `FutureProvider.family<T, A>((ref, arg) => …)` | rodzina: osobny provider dla każdego argumentu | dane zależne od id, filtra, strony |
| `rodzina(arg)` | konkretny provider z rodziny | `ref.watch(zadanieProvider(id))` |
| `AsyncNotifierProvider.family<N, T, A>(N.new)` | rodzina notifierów; argument trafia do konstruktora | szczegóły z metodami |
| `==` argumentu | decyduje, czy dwa wywołania to ten sam provider | prymitywy, rekordy, `freezed`, `const` |
| `.autoDispose` / `isAutoDispose: true` | usuń provider, gdy nie ma słuchaczy | rodziny, dane jednego ekranu |
| `ref.read` na providerze `autoDispose` | nie jest słuchaczem; stan może zaraz zniknąć | tylko gdy ktoś inny obserwuje |
| `ref.onCancel` / `ref.onResume` | brak aktywnych słuchaczy / ponownie są | minutniki, wstrzymywanie pracy |
| `ref.onDispose` | przed każdym przeliczeniem i przy usunięciu | sprzątanie zasobów jednego wykonania |
| `ref.keepAlive()` → `KeepAliveLink` | blokuje usunięcie do `link.close()` | pamięć podręczna |
| `ref.zachowajPrzez(czas)` | własne rozszerzenie: `keepAlive` + minutnik | dane, do których użytkownik często wraca |
| `ref.invalidate(rodzina)` | przelicza wszystkie providery z rodziny | odświeżenie wszystkich szczegółów |
| `ref.invalidate(p, asReload: true)` | przeliczenie jak po zmianie zależności; zeruje licznik ponowień (3.5.0) | ręczne „Spróbuj ponownie” |
| `container.allProviders(family: …)` | żyjące providery z rodziny | testy |
| `container.pump()` | wykonuje zaplanowane przeliczenia i usunięcia | testy `autoDispose` bez widgetów |

## Podsumowanie

1. Rodzina (`.family`) to jedna deklaracja, która dla każdego argumentu tworzy osobny provider z własnym stanem. `zadanieProvider(1)` i `zadanieProvider(1)` to różne obiekty, ale ten sam provider, bo kontener porównuje je przez `==`.
2. Argument rodziny musi mieć sensowne `==` i `hashCode`. Zwykła klasa albo literał listy tworzony w `build` daje nowy provider przy każdej przebudowie i wieczne ładowanie. Używaj prymitywów, rekordów, klas z `freezed` albo stałych.
3. Ręczne providery domyślnie żyją tak długo jak kontener. `autoDispose` usuwa provider chwilę po tym, jak stracił ostatniego słuchacza. `ref.read` nie jest słuchaczem.
4. `onCancel` i `onResume` mówią o utracie i powrocie aktywnych słuchaczy, także przez wstrzymanie. `onDispose` jest wywoływane przed każdym przeliczeniem i przy usunięciu providera.
5. `ref.keepAlive()` blokuje usunięcie do zamknięcia linku. Z `onCancel`, `onResume` i minutnikiem daje pamięć podręczną z czasem wygaśnięcia.
6. Notifier z rodziny dostaje argument w konstruktorze i trzyma go w prywatnym polu.
7. Licznik ponowień zerują usunięcie providera i przeliczenie typu „reload”, w tym `invalidate(…, asReload: true)`. Ręczne „Spróbuj ponownie” powinno z niego korzystać.
