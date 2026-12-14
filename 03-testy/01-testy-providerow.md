---
id: "3.1"
title: "Testy providerów"
difficulty: "advanced"
section: "03-testy"
prerequisites:
  - "Ustawienia: język i motyw jako providery"
---

# 3.1 Testy providerów

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Ustawienia: język i motyw jako providery](../02-aplikacja/07-ustawienia.md) (i cała część 2); [Provider i ref](../01-podstawy/01-provider-i-ref.md#3-sprawdzenie-bez-widgetów-providercontainer) (pierwszy `ProviderContainer`); [Rodziny i cykl życia](../01-podstawy/04-rodziny-cykl-zycia.md); z serii Darta [Testowanie z package:test](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/11-testing/01-testing.md)
- **Cele nauki:**
  1. Wybierać najniższy poziom testu, który wystarcza: funkcja, kontener albo widget
  2. Podmieniać providery w kontenerze: `overrideWithValue`, `overrideWith`, `overrideWithBuild`, całe rodziny i pojedynczych członków rodziny
  3. Decydować, gdzie postawić atrapę: na połączeniu (`MockClient` i `AtrapaSerwera`), na repozytorium czy na notifierze
  4. Zapisywać historię stanów providera przez `container.listen` i zdarzenia kontenera przez `ProviderObserver`
  5. Przesuwać czas w teście bez widgetów przez `fakeAsync`: ponawianie, pamięć podręczna z `keepAlive`
  6. Testować `autoDispose`: kto trzyma provider, kiedy znika, co liczy się od nowa

---

Od [modułu 2.1](../02-aplikacja/01-warstwy.md) każdy moduł kończył się testami. Powstawały „przy okazji”, w służbie jednej funkcji: podmiana połączenia, atrapa serwera, baza w pamięci, nowy kontener jako ponowne uruchomienie. Działają, ale ich wzorce nie mają nazw i trudno je przenieść na nowy przypadek. Do tego kilku rzeczy nie testowaliśmy wcale: kolejnych stanów providera (tylko stan końcowy), czasu w teście bez widgetów, podmiany pojedynczego członka rodziny.

Ten moduł porządkuje testy logiki, czyli wszystko, co da się sprawdzić bez drzewa widgetów. Nazwiesz wzorce, które już masz, i dopiszesz brakujące: cztery nowe pliki w `test/providery/` aplikacji `tablica`, wspólne atrapy w `test/atrapy.dart` i jeden test czasu w projekcie `stan`. Kod aplikacji się nie zmienia. Testy widgetów ze stanem to [moduł 3.2](02-testy-widgetow.md).

## 1. Mapa: co już masz

Testy aplikacji `tablica` sprawdzają kod na trzech poziomach. Im niżej, tym test szybszy i tym dokładniej wskazuje błąd, więc zawsze wybieraj najniższy, który wystarcza:

1. **Zwykła funkcja.** `przekierowanie(sesja, adres)` z [modułu 2.3](../02-aplikacja/03-sesja.md#przekierowania) nie zna ani Riverpoda, ani routera. `test/ui/trasy_test.dart` woła ją z gotowymi wartościami `AsyncValue` i porównuje wynik. Żadnego kontenera, żadnych atrap.
2. **Kontener.** Providery z prawdziwym kodem, ale bez widgetów: `test/dane/*_test.dart`, `test/ui/zadania_projektu_test.dart`, połowa `test/ui/ustawienia_test.dart`. Tym poziomem zajmuje się ten moduł.
3. **Widget.** Ekran albo cała aplikacja w sztucznym środowisku testu: większość `test/ui/`. To moduł 3.2.

Wspólne narzędzia leżą w czterech plikach, które powstawały po kolei:

| Plik | Co daje | Skąd |
|---|---|---|
| `test/pomocnicze.dart` | `polaczenieTestowe`, `odpowiedzJson`, `odpowiedzProblem`, `ramaTestu` | [2.1](../02-aplikacja/01-warstwy.md#5-testy-podmiana-połączenia) |
| | `bazaTestowa`, `rozbierz` | [2.5](../02-aplikacja/05-offline.md#baza-w-pamięci) |
| `test/atrapa_serwera.dart` | `AtrapaSerwera`: logowanie, projekt 1, zadania, tokeny, idempotencja, dziennik zmian, kanał | [2.2](../02-aplikacja/02-klient-rest.md#8-testy-na-atrapie-serwera), rozbudowa w 2.3–2.6 |
| `test/kanal_testowy.dart` | `KanalTestowy`: gniazdo WebSocket w pamięci | [2.6](../02-aplikacja/06-na-zywo.md#gniazdo-w-pamięci) |
| `test/flutter_test_config.dart` | pusty magazyn `shared_preferences` przed każdym testem | [2.3](../02-aplikacja/03-sesja.md#preferencje-w-testach) |

Wzorce z tych testów dostaną w tym module nazwy, którymi będziemy się dalej posługiwać:

| Wzorzec | Na czym polega | Gdzie już był | Tutaj |
|---|---|---|---|
| kontener na test | świeży `ProviderContainer.test()` w każdym teście | wszędzie od 1.1 | sekcja 2 |
| restart | `dispose()` pierwszego kontenera, drugi na tym samym magazynie | `test/dane/tokeny_test.dart`, `test/ui/ustawienia_test.dart` | sekcja 2 |
| podmiana ogniwa | `overrides` na jednym providerze łańcucha | `polaczenieTestowe`, `bazaTestowa` | sekcja 3 |
| atrapa serwera | `MockClient` z funkcją, która udaje cały serwer | `AtrapaSerwera` | sekcja 4 |
| słuchacz dla `autoDispose` | `container.listen(p, (_, _) {})` przed `await read(p.future)` | `test/ui/zadania_projektu_test.dart` | sekcje 2 i 7 |
| historia stanów | lista stanów zapisanych przez słuchacza | (nowe) | sekcja 5 |
| sztuczny czas | `fakeAsync` albo `tester.pump(Duration)` | `test/m1_3/fakty_test.dart` w `stan`, `przeczekajPonowienia` w 2.4 | sekcja 6 |

## 2. Kontener na test

Kontener testu tworzysz przez `ProviderContainer.test()` ([moduł 1.1](../01-podstawy/01-provider-i-ref.md#3-sprawdzenie-bez-widgetów-providercontainer)). W Riverpodzie 3.5 przyjmuje cztery parametry i różni się od zwykłego konstruktora jednym: sam rejestruje `addTearDown(container.dispose)`, więc kontener znika po teście razem ze wszystkimi providerami `keepAlive`. Jego sygnatura w `riverpod/lib/src/core/provider_container.dart` to `ProviderContainer.test({ProviderContainer? parent, List<Override> overrides = const [], List<ProviderObserver>? observers, Retry? retry})`.

Każdy parametr ma w testach swoje zadanie. `overrides` podmienia providery (sekcja 3). `observers` przyjmuje obserwatorów zdarzeń kontenera (sekcja 5). `retry` to strategia ponawiania. W `tablica` testy podają `retry: bezPonawiania`, tak jak `main` aplikacji: test ma sprawdzać aplikację w tej samej konfiguracji, w której działa. Bez tego Riverpod ponawia błędy providerów na dokładkę do ponowień `TaskboardApi`, co w sekcji 6 policzysz co do zapytania.

Świeży kontener w każdym teście to cała izolacja, jakiej potrzebujesz od Riverpoda: stan z jednego testu nie przecieka do następnego. Przecieka tylko to, co żyje poza kontenerem. W `tablica` to magazyn `shared_preferences`, dlatego `test/flutter_test_config.dart` z modułu 2.3 podstawia przed każdym testem pusty.

**Restart.** Ta sama właściwość pozwala udawać ponowne uruchomienie aplikacji. Pierwszy kontener zapisuje coś trwale i znika, drugi zaczyna od zera, ale z tym samym magazynem. Tak sprawdza się, czy tokeny przetrwają restart (`test/dane/tokeny_test.dart` z modułu 2.3):

```dart nocheck
    final pierwszy = ProviderContainer.test();
    await pierwszy.read(magazynTokenowProvider).write(para);
    expect(
      await pierwszy.read(preferencjeProvider).getString('tokeny'),
      contains('"refreshToken":"r"'),
    );

    // Nowy kontener to jak ponowne uruchomienie aplikacji.
    final drugi = ProviderContainer.test();
    final odczytane = await drugi.read(magazynTokenowProvider).read();
    expect(odczytane?.accessToken, 'a');
```

Tak samo działają test ustawień z modułu 2.7 i test kolejki offline z modułu 2.5, który zamiast bazy w pamięci daje obu kontenerom ten sam plik bazy.

**Słuchacz dla `autoDispose`.** Większość providerów ekranów to `autoDispose` (domyślne w generatorze, [moduł 1.5](../01-podstawy/05-generator.md#3-klasa-i-domyślne-autodispose)). `container.read(p)` nie jest słuchaczem: w źródle to `listen`, odczyt i od razu `close`. Provider bez słuchaczy trafia do kolejki usunięcia i znika w najbliższym kroku planisty Riverpoda, często w trakcie ładowania. Dlatego testy kontenera najpierw rejestrują słuchacza, a dopiero potem czekają na wynik:

```dart nocheck
    kontener.listen(projektProvider(1), (_, _) {});

    await expectLater(
      kontener.read(projektProvider(1).future),
      throwsA(isA<http.ClientException>()),
    );
```

> **Pułapka:** bez `listen` i bez `retry: bezPonawiania` ten test nie dostaje `ClientException`, tylko inny wyjątek:
>
> ```
> ProviderDisposedException: The provider projektProvider(1) was disposed during loading state, before it could emit a value.
> This is a normal lifecycle event caused by the provider being no longer listened to while still loading.
> ```
>
> Błąd projektu uruchomił domyślne ponawianie, provider przeszedł w `AsyncLoading` z `retrying: true` i czekał na kolejną próbę, a w tym czasie planista go usunął, bo nikt go nie słuchał. W źródle (`ElementWithFuture.dispose` w `riverpod/lib/src/core/element.dart`) widać, że `p.future` dostaje wynik trwającego właśnie `build` nawet po usunięciu providera, ale gdy żaden `build` nie trwa, tylko czeka ponowienie, zostaje ten wyjątek. Dlatego test bez słuchacza czasem przechodzi, a czasem nie, zależnie od tego, co provider robi w chwili usunięcia. Słuchacz usuwa tę zależność od przypadku.

## 3. Nadpisania

Nadpisanie (`Override`) mówi kontenerowi: zamiast deklaracji tego providera użyj czegoś innego. Wszystko inne zostaje prawdziwe, także providery, które od nadpisanego zależą. W tym tkwi siła nadpisań: podmieniasz jedno ogniwo i sprawdzasz prawdziwy kod nad nim.

Riverpod 3.5 ma kilka rodzajów nadpisań, zależnie od rodzaju providera. Wszystkie pokazuje nowy plik `test/providery/nadpisania_test.dart` (pełny plik na końcu sekcji).

**Wartość providera asynchronicznego: `overrideWithValue(AsyncValue)`.** Dla zwykłego `Provider` znasz `overrideWithValue(wartość)` (`polaczenieTestowe`). `FutureProvider` i `StreamProvider` przyjmują w tym miejscu gotowy stan `AsyncValue`: dane, błąd albo ładowanie. Pierwszy test sprawdza `projektProvider(id)`, czyli wybieranie projektu z listy, na liście podanej wprost, bez serwera i bez sesji:

```dart nocheck
    final kontener = ProviderContainer.test(
      overrides: [
        projektyProvider.overrideWithValue(AsyncData([dom, praca])),
      ],
    );
    kontener.listen(projektProvider(2), (_, _) {});
    kontener.listen(projektProvider(99), (_, _) {});

    expect(await kontener.read(projektProvider(2).future), praca);
    expect(await kontener.read(projektProvider(99).future), isNull);
```

`dom` i `praca` buduje funkcja `nowyProjekt` z `test/atrapy.dart` (sekcja 4). Modele z pakietu wspólnego nie mają `==` ([moduł 2.1](../02-aplikacja/01-warstwy.md#modele-z-pakietu-wspólnego)), ale `expect` porównuje tu ten sam obiekt, który test włożył do listy, więc wystarcza tożsamość. Drugi test podaje `AsyncError` i sprawdza, że błąd listy dociera do projektu (fragment w sekcji 2).

**Funkcja zamiast deklaracji: `overrideWith`.** Provider z funkcji (`@riverpod` na funkcji) nadpisujesz inną funkcją o tej samej sygnaturze. Tak działa `bazaTestowa` z modułu 2.5. Dla rodziny funkcja dostaje też argument, więc jedno nadpisanie obsługuje całą rodzinę. Pojedynczego członka rodziny nadpisujesz osobno, a nadpisanie członka wygrywa z nadpisaniem rodziny niezależnie od kolejności na liście:

```dart nocheck
        // Każdy projekt nazywa się „Projekt <id>”…
        projektProvider.overrideWith(
          (ref, id) async => nowyProjekt(id, 'Projekt $id'),
        ),
        // …poza projektem 7, do którego nie masz dostępu.
        projektProvider(7).overrideWithValue(const AsyncData(null)),
```

**Notifier: podklasa przez `overrideWith`.** Provider z klasy nadpisujesz fabryką notifiera, zwykle podklasy prawdziwego. `SesjaTestowa` z `test/atrapy.dart` dziedziczy po `Sesja` i zastępuje wszystkie trzy metody: `build` zwraca podany stan, a `zaloguj` i `wyloguj` tylko go zmieniają, bez serwera i bez magazynu. Test, który jej używa, jest w sekcji 4.

**Notifier: tylko `build` przez `overrideWithBuild`.** Często wystarczy podmienić stan początkowy, a metody zostawić prawdziwe. `overrideWithBuild` przyjmuje funkcję `(ref, notifier) => …`, która zastępuje samo `build`. Działa też dla rodziny notifierów, a argument rodziny jest polem notifiera:

```dart nocheck
        synchronizacjaProvider.overrideWithBuild(
          (ref, notifier) async =>
              (wyslane: notifier.projektId, konflikty: <String>[]),
        ),
```

Rodzina notifierów ma też `overrideWith2((argument) => Notifier())`, odpowiednik `overrideWith` z argumentem. Samo `overrideWith` na rodzinie notifierów jest w 3.5 przestarzałe; analizator zgłasza: `'overrideWith' is deprecated and shouldn't be used. Use overrideWith2 instead.`

Nadpisania różnych rodzajów możesz łączyć na jednej liście. Liczba nadpisań nie może się jednak zmieniać w trakcie życia kontenera, co ma znaczenie w testach widgetów (moduł 3.2).

<details><summary>Pełny plik: <code>test/providery/nadpisania_test.dart</code> (101 linii)</summary>

```dart
// plik: test/providery/nadpisania_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:tablica/dane/api.dart';
import 'package:tablica/dane/repozytoria_api.dart';
import 'package:tablica/sesja/sesja.dart';
import 'package:tablica/ui/projekty/projekty.dart';
import 'package:tablica/ui/zadania/zadania_projektu.dart';

import '../atrapy.dart';

void main() {
  final dom = nowyProjekt(1, 'Dom');
  final praca = nowyProjekt(2, 'Praca');

  test('projekt z gotowej listy: nadpisany FutureProvider', () async {
    final kontener = ProviderContainer.test(
      overrides: [
        projektyProvider.overrideWithValue(AsyncData([dom, praca])),
      ],
    );
    kontener.listen(projektProvider(2), (_, _) {});
    kontener.listen(projektProvider(99), (_, _) {});

    expect(await kontener.read(projektProvider(2).future), praca);
    expect(await kontener.read(projektProvider(99).future), isNull);
  });

  test('błąd listy przechodzi na projekt', () async {
    final kontener = ProviderContainer.test(
      retry: bezPonawiania,
      overrides: [
        projektyProvider.overrideWithValue(
          AsyncError(http.ClientException('brak sieci'), StackTrace.empty),
        ),
      ],
    );
    kontener.listen(projektProvider(1), (_, _) {});

    await expectLater(
      kontener.read(projektProvider(1).future),
      throwsA(isA<http.ClientException>()),
    );
  });

  test('atrapa repozytorium i notifiera: nowa sesja, nowe pobranie', () async {
    final repozytorium = RepozytoriumProjektowTestowe([dom]);
    final kontener = ProviderContainer.test(
      overrides: [
        repozytoriumProjektowProvider.overrideWithValue(repozytorium),
        sesjaProvider.overrideWith(
          () => SesjaTestowa(const Zalogowany('ala@example.com')),
        ),
      ],
    );
    await kontener.read(sesjaProvider.future);
    kontener.listen(projektyProvider, (_, _) {});
    expect(await kontener.read(projektyProvider.future), [dom]);

    repozytorium.projekty = [praca];
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('olek@example.com', 'dowolne');

    expect(await kontener.read(projektyProvider.future), [praca]);
    expect(repozytorium.pobrania, 2);
  });

  test('cała rodzina albo jeden jej członek', () async {
    final kontener = ProviderContainer.test(
      overrides: [
        // Każdy projekt nazywa się „Projekt <id>”…
        projektProvider.overrideWith(
          (ref, id) async => nowyProjekt(id, 'Projekt $id'),
        ),
        // …poza projektem 7, do którego nie masz dostępu.
        projektProvider(7).overrideWithValue(const AsyncData(null)),
      ],
    );
    kontener.listen(projektProvider(3), (_, _) {});
    kontener.listen(projektProvider(7), (_, _) {});

    expect((await kontener.read(projektProvider(3).future))?.name, 'Projekt 3');
    expect(await kontener.read(projektProvider(7).future), isNull);
  });

  test('rodzina notifierów: podmieniony tylko build', () async {
    final kontener = ProviderContainer.test(
      overrides: [
        synchronizacjaProvider.overrideWithBuild(
          (ref, notifier) async =>
              (wyslane: notifier.projektId, konflikty: <String>[]),
        ),
      ],
    );
    kontener.listen(synchronizacjaProvider(5), (_, _) {});

    final wynik = await kontener.read(synchronizacjaProvider(5).future);
    expect(wynik.wyslane, 5);
  });
}
```

</details>

## 4. Gdzie postawić atrapę

Atrapę możesz postawić na różnych wysokościach łańcucha `ekran → provider stanu → repozytorium → TaskboardApi → połączenie`. Wybór decyduje o tym, ile prawdziwego kodu sprawdza test i ile pracy kosztuje atrapa.

**Na połączeniu (`MockClient` i `AtrapaSerwera`).** Test przechodzi przez wszystko poza siecią: nagłówki, tokeny i ich odświeżanie, ponawianie, idempotencję, dekodowanie JSON-a i błędów, repozytoria, bazę. Cena to atrapa, która musi mówić protokołem serwera: `test/atrapa_serwera.dart` ma ponad 300 linii. Ten poziom wybieraj, gdy test dotyczy współpracy warstw: sesji z tokenami, synchronizacji, błędów HTTP.

**Na repozytorium.** Repozytoria są interfejsami w warstwie domeny ([moduł 2.1](../02-aplikacja/01-warstwy.md#repozytoria-jako-interfejsy)), więc atrapa to kilka linii z `implements`. Nie ma w niej HTTP, ale test ma pełną kontrolę nad tym, co i kiedy repozytorium zwraca. Ten poziom wybieraj, gdy test dotyczy providera stanu albo ekranu, a nie protokołu.

**Na notifierze.** Podklasa notifiera albo `overrideWithBuild` pomija wszystko pod spodem. Tak testujesz providery i ekrany, które od notifiera tylko zależą, np. listę projektów, która musi się przeliczyć po zmianie użytkownika.

Nowy plik `test/atrapy.dart` zbiera atrapy wyższych poziomów, wspólne dla tego i następnego modułu. Repozytorium projektów zwraca listę albo rzuca błąd, liczy pobrania i umie wstrzymać odpowiedź do sygnału testu. Wstrzymanie przyda się w module 3.2, gdzie test ogląda ekran w trakcie ładowania:

```dart nocheck
  @override
  Future<List<Project>> pobierzProjekty() async {
    pobrania++;
    if (wstrzymaj) {
      final czekaj = Completer<void>();
      _czekajace.add(czekaj);
      await czekaj.future;
    }
    if (blad case final blad?) throw blad;
    return projekty;
  }
```

`SesjaTestowa` zaczyna od stanu podanego w konstruktorze. Bez magazynu i bez serwera logowanie to tylko zmiana stanu:

```dart nocheck
class SesjaTestowa extends Sesja {
  SesjaTestowa([this.poczatek = const BrakSesji()]);

  final StanSesji poczatek;

  @override
  Future<StanSesji> build() async => poczatek;
```

Trzecia klasa w pliku, `DziennikProviderow`, to obserwator zdarzeń kontenera. Omawia go sekcja 5.

<details><summary>Pełny plik: <code>test/atrapy.dart</code> (103 linie)</summary>

```dart
// plik: test/atrapy.dart
import 'dart:async';

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:tablica/domena/model.dart';
import 'package:tablica/domena/repozytoria.dart';
import 'package:tablica/sesja/sesja.dart';

/// Projekt do testów, bez JSON-a.
Project nowyProjekt(
  int id,
  String nazwa, [
  ProjectRole rola = ProjectRole.owner,
]) => Project(
  id: id,
  name: nazwa,
  createdAt: DateTime.utc(2026, 12, 14),
  role: rola,
);

/// Repozytorium projektów bez HTTP: zwraca [projekty] albo rzuca [blad].
/// Z [wstrzymaj] odpowiedź czeka, aż test wywoła [odpowiedz].
class RepozytoriumProjektowTestowe implements RepozytoriumProjektow {
  RepozytoriumProjektowTestowe(this.projekty, {this.wstrzymaj = false});

  List<Project> projekty;
  Exception? blad;
  bool wstrzymaj;

  /// Ile razy ktoś pobrał projekty.
  var pobrania = 0;

  final _czekajace = <Completer<void>>[];

  /// Kończy wszystkie wstrzymane pobrania.
  void odpowiedz() {
    for (final c in _czekajace) {
      c.complete();
    }
    _czekajace.clear();
  }

  @override
  Future<List<Project>> pobierzProjekty() async {
    pobrania++;
    if (wstrzymaj) {
      final czekaj = Completer<void>();
      _czekajace.add(czekaj);
      await czekaj.future;
    }
    if (blad case final blad?) throw blad;
    return projekty;
  }
}

/// Sesja bez serwera i bez magazynu: zaczyna od [poczatek], a logowanie
/// i wylogowanie tylko zmieniają stan.
class SesjaTestowa extends Sesja {
  SesjaTestowa([this.poczatek = const BrakSesji()]);

  final StanSesji poczatek;

  @override
  Future<StanSesji> build() async => poczatek;

  @override
  Future<void> zaloguj(String email, String haslo) async =>
      state = AsyncData(Zalogowany(email));

  @override
  Future<void> wyloguj() async => state = const AsyncData(BrakSesji());
}

/// Dziennik zdarzeń kontenera: który provider powstał, zmienił się
/// i zniknął. Zapisuje tylko providery o nazwach z [nazwy].
final class DziennikProviderow extends ProviderObserver {
  DziennikProviderow(this.nazwy);

  final Set<String> nazwy;
  final wpisy = <String>[];

  void _zapisz(ProviderObserverContext kontekst, String zdarzenie) {
    final nazwa = kontekst.provider.name ?? '';
    if (nazwy.contains(nazwa)) {
      final argument = kontekst.provider.argument;
      wpisy.add('$nazwa${argument == null ? '' : '($argument)'}: $zdarzenie');
    }
  }

  @override
  void didAddProvider(ProviderObserverContext kontekst, Object? wartosc) =>
      _zapisz(kontekst, 'utworzony');

  @override
  void didUpdateProvider(
    ProviderObserverContext kontekst,
    Object? poprzednia,
    Object? nowa,
  ) => _zapisz(kontekst, 'zmiana');

  @override
  void didUnmountProvider(ProviderObserverContext kontekst) =>
      _zapisz(kontekst, 'usunięty');
}
```

</details>

Test z obiema atrapami sprawdza zachowanie, którego dotąd nic nie sprawdzało wprost: `projektyProvider` obserwuje sesję, więc logowanie innego użytkownika pobiera listę od nowa. Licznik w atrapie mówi, ile razy to się stało:

```dart nocheck
    final repozytorium = RepozytoriumProjektowTestowe([dom]);
    final kontener = ProviderContainer.test(
      overrides: [
        repozytoriumProjektowProvider.overrideWithValue(repozytorium),
        sesjaProvider.overrideWith(
          () => SesjaTestowa(const Zalogowany('ala@example.com')),
        ),
      ],
    );
    await kontener.read(sesjaProvider.future);
    kontener.listen(projektyProvider, (_, _) {});
    expect(await kontener.read(projektyProvider.future), [dom]);

    repozytorium.projekty = [praca];
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('olek@example.com', 'dowolne');

    expect(await kontener.read(projektyProvider.future), [praca]);
    expect(repozytorium.pobrania, 2);
```

Linia `await kontener.read(sesjaProvider.future)` przed słuchaczem nie jest ozdobą. Dlaczego, sprawdzisz w ćwiczeniu 3.

Liczniki i dzienniki zapytań to najprostszy sposób, żeby test widział to, czego nie widać w wyniku: ile razy coś się wykonało. `AtrapaSerwera.zapytania` z modułu 2.2 pełni tę samą rolę na poziomie HTTP.

## 5. Historia stanów

Testy z części 2 sprawdzały zwykle stan końcowy: po zalogowaniu `Zalogowany`, po synchronizacji `AsyncData`. Ekran pokazuje jednak także stany pośrednie: wskaźnik ładowania, stare dane w czasie odświeżania, błąd z poprzednią wartością. Jeśli zmiana w providerze zgubi stan pośredni albo doda zbędny, sam stan końcowy tego nie wykaże.

Historię zbiera słuchacz. `container.listen` z `fireImmediately: true` zapisuje stan bieżący od razu, a potem każdy nowy. Nowy plik `test/providery/historia_test.dart` zaczyna od dwóch funkcji pomocniczych. `historia` rejestruje słuchacza i oddaje listę, która rośnie w trakcie testu. `opis` zamienia `AsyncValue` na krótki napis, żeby oczekiwana historia była czytelna jak scenariusz:

```dart nocheck
List<String> historia<T>(
  ProviderContainer kontener,
  ProviderListenable<AsyncValue<T>> provider,
) {
  final wpisy = <String>[];
  kontener.listen(
    provider,
    (_, stan) => wpisy.add(opis(stan)),
    fireImmediately: true,
  );
  return wpisy;
}

String opis<T>(AsyncValue<T> stan) {
  final poprzednia = stan.hasValue ? ', było ${stan.value}' : '';
  return switch (stan) {
    AsyncData(:final value, isLoading: false) => 'dane $value',
    AsyncError(:final error, isLoading: false) =>
      'błąd ${error.runtimeType}$poprzednia',
    _ => 'ładowanie$poprzednia',
  };
}
```

Kolejność gałęzi powtarza wzorzec z [modułu 1.3](../01-podstawy/03-async-notifier.md): dane i błąd tylko wtedy, gdy nic się już nie ładuje, a wszystko inne (także odświeżanie i ponawianie) to ładowanie, z poprzednią wartością, jeśli jest.

**Sesja.** Pierwszy test przechodzi całe życie sesji na atrapie serwera: wczytanie z pustego magazynu, logowanie, a potem koniec sesji na innym urządzeniu. Stan sesji to `AsyncValue<StanSesji>`, a klasy stanów nie mają czytelnego `toString`, więc test obserwuje sesję przez `select`, który zamienia stan na napis (`whenData(opisSesji)`):

```dart nocheck
    final stany = historia(
      kontener,
      sesjaProvider.select((s) => s.whenData(opisSesji)),
    );
    await kontener.read(sesjaProvider.future);
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('ala@example.com', AtrapaSerwera.haslo);

    serwer.zakonczSesje(); // „wyloguj wszędzie” na innym urządzeniu
    // Pierwsze zapytanie po końcu sesji: 401, odświeżenie też 401.
    await expectLater(
      kontener.read(repozytoriumProjektowProvider).pobierzProjekty(),
      throwsA(isA<ApiException>()),
    );

    expect(stany, [
      'ładowanie',
      'dane brak',
      'dane ala@example.com',
      'dane wygasła',
    ]);
```

Ostatni stan to zasługa łańcucha z modułu 2.3: `TaskboardApi` nie zdołał odświeżyć tokenów i je usunął, magazyn wysłał zdarzenie `usuniete`, a `Sesja` przeszła w `SesjaWygasla`. Test nie dotyka żadnego z tych ogniw, tylko ogląda skutek. Drugi test sprawdza wylogowanie: historia kończy się na `'dane brak'` i nie ma w niej `'dane wygasła'`, bo `wyloguj` ustawia stan, zanim tokeny znikną.

**Synchronizacja.** Trzeci test pokazuje, co widzi ekran, gdy synchronizacja na żądanie się nie uda. `Synchronizacja.synchronizuj` ustawia `AsyncLoading`, a potem wynik `AsyncValue.guard`:

```dart nocheck
    expect(stany, [
      'ładowanie',
      'dane (konflikty: [], wyslane: 0)',
      'ładowanie, było (konflikty: [], wyslane: 0)',
      'błąd ClientException, było (konflikty: [], wyslane: 0)',
    ]);
```

Poprzedni wynik przetrwał i ładowanie, i błąd, choć notifier przypisał `state = const AsyncLoading()` i `state = wynik` bez żadnej wartości. Robi to Riverpod: każde przypisanie stanu w providerze asynchronicznym przechodzi przez `asyncTransition` (`riverpod/lib/src/core/element.dart`), który kopiuje do nowego stanu poprzednią wartość (`copyWithPrevious`). Dzięki temu `PasekSynchronizacji` może pokazać błąd, a lista zadań zostaje na ekranie.

<details><summary>Pełny plik: <code>test/providery/historia_test.dart</code> (115 linii)</summary>

```dart
// plik: test/providery/historia_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_riverpod/misc.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/domena/model.dart';
import 'package:tablica/sesja/sesja.dart';
import 'package:tablica/dane/repozytoria_api.dart';
import 'package:tablica/ui/zadania/zadania_projektu.dart';

import '../atrapa_serwera.dart';
import '../pomocnicze.dart';

/// Każdy stan, który zobaczyłby obserwator [provider], jako krótki opis.
List<String> historia<T>(
  ProviderContainer kontener,
  ProviderListenable<AsyncValue<T>> provider,
) {
  final wpisy = <String>[];
  kontener.listen(
    provider,
    (_, stan) => wpisy.add(opis(stan)),
    fireImmediately: true,
  );
  return wpisy;
}

String opis<T>(AsyncValue<T> stan) {
  final poprzednia = stan.hasValue ? ', było ${stan.value}' : '';
  return switch (stan) {
    AsyncData(:final value, isLoading: false) => 'dane $value',
    AsyncError(:final error, isLoading: false) =>
      'błąd ${error.runtimeType}$poprzednia',
    _ => 'ładowanie$poprzednia',
  };
}

String opisSesji(StanSesji sesja) => switch (sesja) {
  BrakSesji() => 'brak',
  Zalogowany(:final email) => email,
  SesjaWygasla() => 'wygasła',
};

void main() {
  late AtrapaSerwera serwer;
  late ProviderContainer kontener;

  setUp(() {
    serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    kontener = ProviderContainer.test(
      retry: bezPonawiania,
      overrides: [polaczenieTestowe(serwer.obsluz), bazaTestowa()],
    );
  });

  test('sesja: logowanie, a potem koniec sesji na serwerze', () async {
    final stany = historia(
      kontener,
      sesjaProvider.select((s) => s.whenData(opisSesji)),
    );
    await kontener.read(sesjaProvider.future);
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('ala@example.com', AtrapaSerwera.haslo);

    serwer.zakonczSesje(); // „wyloguj wszędzie” na innym urządzeniu
    // Pierwsze zapytanie po końcu sesji: 401, odświeżenie też 401.
    await expectLater(
      kontener.read(repozytoriumProjektowProvider).pobierzProjekty(),
      throwsA(isA<ApiException>()),
    );

    expect(stany, [
      'ładowanie',
      'dane brak',
      'dane ala@example.com',
      'dane wygasła',
    ]);
  });

  test('wylogowanie to nie wygaśnięcie', () async {
    final stany = historia(
      kontener,
      sesjaProvider.select((s) => s.whenData(opisSesji)),
    );
    final sesja = kontener.read(sesjaProvider.notifier);
    await sesja.zaloguj('ala@example.com', AtrapaSerwera.haslo);
    await sesja.wyloguj();

    expect(stany, [
      'ładowanie',
      'dane brak',
      'dane ala@example.com',
      'dane brak',
    ]);
    expect(serwer.zapytania.last, 'POST /api/auth/logout');
  });

  test('synchronizacja: stare dane w czasie ładowania i po błędzie', () async {
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('ala@example.com', AtrapaSerwera.haslo);
    final stany = historia(kontener, synchronizacjaProvider(1));
    await kontener.read(synchronizacjaProvider(1).future);

    serwer.bezSieci = true;
    await kontener.read(synchronizacjaProvider(1).notifier).synchronizuj();

    expect(stany, [
      'ładowanie',
      'dane (konflikty: [], wyslane: 0)',
      'ładowanie, było (konflikty: [], wyslane: 0)',
      'błąd ClientException, było (konflikty: [], wyslane: 0)',
    ]);
  });
}
```

</details>

### Jak to działa: `ProviderObserver`

Słuchacz widzi jeden provider. Gdy test dotyczy cyklu życia, czyli tego, kiedy providery powstają i znikają, potrzebujesz widoku całego kontenera. Daje go `ProviderObserver`, przekazywany przez `observers:`. W Riverpodzie 3.5 metody obserwatora dostają `ProviderObserverContext` z providerem i kontenerem. Najważniejsze to `didAddProvider` (provider powstał), `didUpdateProvider` (nowy stan), `providerDidFail` (błąd) i `didUnmountProvider` (provider usunięty); listę i opisy znajdziesz w klasie `ProviderObserver` w `riverpod/lib/src/core/provider_container.dart`.

`DziennikProviderow` z `test/atrapy.dart` zapisuje trzy z nich dla wybranych nazw providerów. Nazwę ma każdy provider z generatora (`synchronizacjaProvider`), a członek rodziny ma też `argument`:

```dart nocheck
  void _zapisz(ProviderObserverContext kontekst, String zdarzenie) {
    final nazwa = kontekst.provider.name ?? '';
    if (nazwy.contains(nazwa)) {
      final argument = kontekst.provider.argument;
      wpisy.add('$nazwa${argument == null ? '' : '($argument)'}: $zdarzenie');
    }
  }
```

Dziennik przyda się w sekcji 7, gdzie test sprawdza, kiedy provider `autoDispose` znika.

## 6. Czas: `fakeAsync`

Ponawianie, przekroczenia czasu, pamięć podręczna z minutnikiem: część logiki zależy od upływu czasu. Test, który naprawdę czeka, jest wolny, a do tego niepewny, bo na obciążonej maszynie wszystko trwa dłużej. Potrzebny jest zegar, który przesuwa test.

Znasz już jeden: `testWidgets` uruchamia test w sztucznym czasie, a `tester.pump(Duration)` go przesuwa ([basics 6.1](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md)). Tak sprawdzaliśmy ponawianie w module 1.3 (`test/m1_3/fakty_test.dart` w projekcie `stan` używa `testWidgets`, choć nie buduje żadnego widgetu) i ponowienia `TaskboardApi` w module 2.4 (`przeczekajPonowienia`). Dla testu bez widgetów prostsze i uczciwsze jest to samo narzędzie, na którym zbudowany jest `testWidgets`: `fakeAsync` z pakietu `fake_async`. `flutter_test` go używa, ale nie eksportuje, więc dodaj go do zależności deweloperskich (w katalogu `packages/tablica`):

```console
$ flutter pub add dev:fake_async
Resolving dependencies in `…/taskboard`...
Downloading packages...
…
Got dependencies in `…/taskboard`!
```

`fakeAsync((czas) { … })` uruchamia funkcję w strefie, w której zegary (`Timer`, `Future.delayed`) i mikrozadania nie ruszają same. Przesuwasz je ty: `czas.elapse(d)` przesuwa zegar o `d` i wykonuje wszystko, co w tym czasie wypadło, a `czas.flushMicrotasks()` wykonuje tylko oczekujące mikrozadania, bez przesuwania zegara.

**Ponawianie `TaskboardApi`.** `TaskboardApi` robi najwyżej trzy próby, a przerwy losuje z zakresu od połowy do całości 200 ms, a potem 400 ms (`_sendWithRetries` w `taskboard_shared/lib/src/client/taskboard_api.dart`). Test nie musi znać wylosowanej wartości: wystarczy przesunąć zegar o górną granicę. Zapisz jako `test/providery/czas_test.dart`:

```dart
// plik: test/providery/czas_test.dart
import 'package:fake_async/fake_async.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:tablica/dane/api.dart';

import '../pomocnicze.dart';

void main() {
  var zapytania = 0;

  /// Serwer, który nie odpowiada: każde zapytanie to błąd połączenia.
  Future<http.Response> nieodpowiada(http.Request zapytanie) async {
    zapytania++;
    throw http.ClientException('Connection refused', zapytanie.url);
  }

  setUp(() => zapytania = 0);

  test('TaskboardApi: trzy próby, przerwy do 200 i 400 ms', () {
    fakeAsync((czas) {
      final kontener = ProviderContainer.test(
        retry: bezPonawiania,
        overrides: [polaczenieTestowe(nieodpowiada)],
      );
      kontener.listen(infoSerweraProvider, (_, _) {});
      czas.flushMicrotasks();
      expect(zapytania, 1);

      czas.elapse(const Duration(milliseconds: 200));
      expect(zapytania, 2);
      czas.elapse(const Duration(milliseconds: 400));
      expect(zapytania, 3);
      expect(kontener.read(infoSerweraProvider), isA<AsyncError<Object>>());

      czas.elapse(const Duration(minutes: 1));
      expect(zapytania, 3); // nikt już nie ponawia
    });
  });

  test('bez bezPonawiania: Riverpod ponawia jeszcze 10 razy', () {
    fakeAsync((czas) {
      final kontener = ProviderContainer.test(
        overrides: [polaczenieTestowe(nieodpowiada)],
      );
      kontener.listen(infoSerweraProvider, (_, _) {});
      czas.elapse(const Duration(seconds: 1));
      final stan = kontener.read(infoSerweraProvider);
      expect(stan, isA<AsyncLoading<Object>>());
      expect(stan.retrying, isTrue);
      expect(stan.error, isA<http.ClientException>());

      czas.elapse(const Duration(minutes: 1));
      expect(zapytania, 33);
      expect(kontener.read(infoSerweraProvider), isA<AsyncError<Object>>());
    });
  });
}
```

Kilka rzeczy wymaga komentarza:

- **Funkcja w `fakeAsync` jest synchroniczna.** Nie ma w niej `await`: na przyszłość nie da się czekać, skoro czas stoi. Zamiast tego test przesuwa zegar i czyta stan przez `kontener.read`. Co się dzieje, gdy ktoś jednak napisze `async`, sprawdzisz w ćwiczeniu 1.
- **Kontener i słuchacz powstają wewnątrz `fakeAsync`.** Sztuczny jest tylko zegar utworzony w strefie `fakeAsync`, a zegary tworzą tu i `TaskboardApi`, i planista Riverpoda.
- **`flushMicrotasks` na starcie.** Wykonuje to, co nie czeka na zegar: zbudowanie providera i pierwsze zapytanie.
- **Drugi test** to ten sam serwer bez `bezPonawiania`. Po sekundzie provider jest w `AsyncLoading` z `retrying: true` i błędem pierwszej próby ([moduł 1.3](../01-podstawy/03-async-notifier.md#4-automatyczne-ponawianie)), a po minucie ma za sobą 11 prób Riverpoda po 3 próby `TaskboardApi`, czyli 33 zapytania. Test widgetu z modułu 2.1 liczył te same zapytania przez ekran serwera i minutę `pump`; tu wystarcza kontener.

Minuta sztucznego czasu mija w ułamku sekundy:

```console
$ flutter test test/providery/czas_test.dart
00:00 +0: loading /…/tablica/test/providery/czas_test.dart
00:00 +0: TaskboardApi: trzy próby, przerwy do 200 i 400 ms
00:00 +1: bez bezPonawiania: Riverpod ponawia jeszcze 10 razy
00:00 +2: All tests passed!
```

**Pamięć podręczna z `keepAlive`.** Drugi przypadek czasu to pamięć z minutnikiem. `ref.zachowajPrzez(czas)` z [modułu 1.4](../01-podstawy/04-rodziny-cykl-zycia.md#6-keepalive-i-pamięć-podręczna-z-czasem-wygaśnięcia) trzyma szczegóły zadania przez 30 sekund po zamknięciu ekranu. Ten przykład jest prostszy bez aplikacji, więc jest w projekcie `stan`. Tam też dodaj zależność (`flutter pub add dev:fake_async`) i utwórz `test/m3_1/pamiec_test.dart`:

```dart
// plik: test/m3_1/pamiec_test.dart
import 'package:fake_async/fake_async.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:stan/m1_3/repozytorium.dart';
import 'package:stan/m1_4/szczegoly.dart';

void main() {
  test('szczegóły zostają w pamięci 30 s po zamknięciu ekranu', () {
    fakeAsync((czas) {
      final repozytorium = RepozytoriumZadan(); // 0,8 s, bez błędów
      final kontener = ProviderContainer.test(
        overrides: [repozytoriumProvider.overrideWithValue(repozytorium)],
      );
      final szczegoly = szczegolyZadaniaProvider(1);

      final ekran = kontener.listen(szczegoly, (_, _) {});
      czas.elapse(const Duration(milliseconds: 800));
      expect(kontener.read(szczegoly).value?.tytul, 'Kupić mleko');

      ekran.close();
      czas.elapse(const Duration(seconds: 29));
      expect(
        kontener.allProviders(family: szczegolyZadaniaProvider),
        hasLength(1),
      );

      // Powrót na ekran przed upływem 30 s: dane od razu, bez pobierania.
      final powrot = kontener.listen(szczegoly, (_, _) {});
      expect(kontener.read(szczegoly).hasValue, isTrue);
      powrot.close();

      czas.elapse(const Duration(seconds: 30));
      expect(kontener.allProviders(family: szczegolyZadaniaProvider), isEmpty);
      expect(repozytorium.liczbaPobran, 1);
    });
  });
}
```

Słuchacz to „ekran”: `listen` to wejście na ekran, `close` to wyjście. Udawany serwer z modułu 1.3 odpowiada po 0,8 s, więc tyle trzeba przesunąć zegar, zanim pojawią się dane. Po 29 sekundach bez słuchacza provider wciąż żyje (`allProviders` z modułu 1.4). Powrót zatrzymuje odliczanie, a po drugim wyjściu i kolejnych 30 sekundach bez słuchacza provider znika (że odliczanie zaczyna się wtedy od nowa, sprawdza test z modułu 1.4). Przez cały test serwer odpowiedział raz.

```console
$ flutter test test/m3_1
00:00 +0: loading /…/stan/test/m3_1/pamiec_test.dart
00:00 +0: szczegóły zostają w pamięci 30 s po zamknięciu ekranu
szczegóły 1: pobieram
szczegóły 1: onDispose
00:00 +1: All tests passed!
```

Który zegar wybrać? W teście kontenera `fakeAsync`: nie udaje widgetu, którego nie ma, i nie pozwala na `await`, więc kolejność kroków jest jawna. W teście widgetu `tester.pump(Duration)`, bo `testWidgets` już działa w sztucznym czasie i rysuje przy tym klatki.

## 7. `autoDispose` w teście

Sekcja 2 traktowała usuwanie providerów `autoDispose` jako przeszkodę. Czasem to ono jest przedmiotem testu: czy ekran po zamknięciu zwalnia zasoby, czy powrót na ekran liczy dane od nowa. Do takiego testu potrzebujesz trzech narzędzi z [modułu 1.4](../01-podstawy/04-rodziny-cykl-zycia.md#4-autodispose-sprzątanie-nieużywanych-providerów): słuchacza jako „ekranu”, `container.pump()`, który wykonuje zaplanowane usunięcia, i `allProviders`, który pokazuje, co żyje.

`synchronizacjaProvider(1)` to `autoDispose` i przy każdym zbudowaniu pyta serwer o zmiany. Atrapa serwera liczy te zapytania, a `DziennikProviderow` z sekcji 5 zapisuje, co się działo z providerem. Zapisz jako `test/providery/sprzatanie_test.dart`:

```dart
// plik: test/providery/sprzatanie_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/sesja/sesja.dart';
import 'package:tablica/ui/zadania/zadania_projektu.dart';

import '../atrapa_serwera.dart';
import '../atrapy.dart';
import '../pomocnicze.dart';

void main() {
  late AtrapaSerwera serwer;
  late DziennikProviderow dziennik;
  late ProviderContainer kontener;

  int synchronizacje() =>
      serwer.zapytania.where((z) => z == 'GET /api/projects/1/changes').length;

  setUp(() async {
    serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    dziennik = DziennikProviderow({'synchronizacjaProvider'});
    kontener = ProviderContainer.test(
      retry: bezPonawiania,
      observers: [dziennik],
      overrides: [polaczenieTestowe(serwer.obsluz), bazaTestowa()],
    );
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('ala@example.com', AtrapaSerwera.haslo);
  });

  test(
    'read bez słuchacza: provider znika, następny read liczy od nowa',
    () async {
      await kontener.read(synchronizacjaProvider(1).future);
      await kontener.pump();
      expect(kontener.allProviders(family: synchronizacjaProvider), isEmpty);

      await kontener.read(synchronizacjaProvider(1).future);
      expect(synchronizacje(), 2);
      expect(dziennik.wpisy, [
        'synchronizacjaProvider(1): utworzony',
        'synchronizacjaProvider(1): zmiana',
        'synchronizacjaProvider(1): usunięty',
        'synchronizacjaProvider(1): utworzony',
        'synchronizacjaProvider(1): zmiana',
      ]);
    },
  );

  test('słuchacz trzyma provider; po close znika', () async {
    final ekran = kontener.listen(synchronizacjaProvider(1), (_, _) {});
    await kontener.read(synchronizacjaProvider(1).future);
    await kontener.pump();
    await kontener.read(synchronizacjaProvider(1).future);
    expect(synchronizacje(), 1);

    ekran.close(); // ekran zamknięty
    await kontener.pump();
    expect(kontener.allProviders(family: synchronizacjaProvider), isEmpty);
    expect(dziennik.wpisy.last, 'synchronizacjaProvider(1): usunięty');
  });
}
```

Pierwszy test czyta provider dwa razy bez słuchacza. Pierwszy odczyt dostaje wynik, ale po `container.pump()` providera już nie ma. Drugi odczyt buduje go od nowa i wysyła drugie zapytanie. Dziennik pokazuje cały cykl: powstanie, nowy stan, usunięcie i znowu to samo. Gdyby ekran czytał synchronizację przez `ref.read` zamiast ją obserwować, każdy odczyt budowałby provider od nowa i pytał serwer, a stan synchronizacji ginąłby zaraz po odczycie.

Drugi test to poprawny ekran: słuchacz trzyma provider przy życiu mimo `pump`, więc drugi odczyt nie pyta serwera. Dopiero `close` i kolejny `pump` usuwają provider.

## 8. Uruchomienie

Wszystkie nowe testy:

```console
$ flutter test -j 2 test/providery
…
00:01 +14: All tests passed!
```

Cały projekt ma teraz 71 testów:

```console
$ flutter test -j 2
…
00:11 +71: All tests passed!
```

Dwa z nich to rozwiązania ćwiczeń z tego modułu, w `test/providery/cwiczenia_test.dart`.

## Ćwiczenia

### Ćwiczenie 1: `async` w `fakeAsync` (Przewidź wynik)

Ktoś przerobił pierwszy test z `czas_test.dart`, bo chciał poczekać na wynik providera zamiast przesuwać zegar. Przy okazji wpisał oczekiwanie, które nie może się spełnić:

```diff
   test('TaskboardApi: trzy próby, przerwy do 200 i 400 ms', () {
-    fakeAsync((czas) {
+    fakeAsync((czas) async {
       final kontener = ProviderContainer.test(
         retry: bezPonawiania,
         overrides: [polaczenieTestowe(nieodpowiada)],
       );
       kontener.listen(infoSerweraProvider, (_, _) {});
-      czas.flushMicrotasks();
-      expect(zapytania, 1);
+      await kontener.read(infoSerweraProvider.future);
+      expect(zapytania, 1000);
 
       czas.elapse(const Duration(milliseconds: 200));
       expect(zapytania, 2);
```

Czym kończy się test?

<details>
<summary>Odpowiedź</summary>

Test przechodzi. `fakeAsync` wywołuje funkcję i zwraca jej wynik, tutaj `Future`, a `test` go nie czeka, bo funkcja testu jest synchroniczna. Funkcja dochodzi do pierwszego `await` i tam staje na zawsze: przyszłość czeka na zegary, a zegarów w `fakeAsync` nikt nie przesuwa. `expect(zapytania, 1000)` i wszystko dalej nigdy się nie wykonuje, a test kończy się sukcesem, nie sprawdziwszy niczego. Gdyby test zwracał wynik `fakeAsync` (`return fakeAsync(…)`), skończyłby się po 30 sekundach przekroczeniem czasu.

Analizator tego nie zgłasza (`flutter_lints` nie ma reguły na zgubioną przyszłość). Zasada: funkcja w `fakeAsync` jest zawsze synchroniczna, czas przesuwa `elapse`, a wynik czytasz przez `kontener.read`.

</details>

### Ćwiczenie 2: Aktualizacja z każdego zapytania (Zadanie)

W [module 2.4](../02-aplikacja/04-bledy.md#5-za-stara-wersja-426-w-jednym-miejscu) `KlientSprawdzajacyWersje` zauważa odpowiedź `426` z dowolnego zapytania i ustawia `wymaganaAktualizacjaProvider`. Testy z 2.4 sprawdzają to przez ekran. Napisz test kontenera: serwer na każde zapytanie odpowiada `426`, aplikacja pyta o `infoSerweraProvider`. Sprawdź historię `wymaganaAktualizacjaProvider` i błąd providera.

<details>
<summary>Rozwiązanie referencyjne</summary>

Połączenie z `odpowiedzProblem(426, …)` i historia flagi przez słuchacza z `fireImmediately`. `infoSerweraProvider` jest `autoDispose`, więc też dostaje słuchacza:

```dart nocheck
      final kontener = ProviderContainer.test(
        retry: bezPonawiania,
        overrides: [
          polaczenieTestowe(
            (_) async => odpowiedzProblem(
              426,
              'Upgrade Required',
              typ: 'upgrade-required',
            ),
          ),
        ],
      );
      final stany = <bool>[];
      kontener.listen(
        wymaganaAktualizacjaProvider,
        (_, wymagana) => stany.add(wymagana),
        fireImmediately: true,
      );
      kontener.listen(infoSerweraProvider, (_, _) {});

      await expectLater(
        kontener.read(infoSerweraProvider.future),
        throwsA(isA<ApiException>()),
      );
      expect(stany, [false, true]);
```

Historia `[false, true]` mówi więcej niż sam stan końcowy: flaga zmieniła się dokładnie raz. Test jest w `test/providery/cwiczenia_test.dart`.

</details>

### Ćwiczenie 3: Po co czekać na sesję? (Przewidź wynik)

W teście z sekcji 4 usuń linię `await kontener.read(sesjaProvider.future);`, a resztę zostaw. Ile razy repozytorium poda projekty do końca testu? Dlaczego w działającej aplikacji ten efekt nie występuje?

<details>
<summary>Odpowiedź</summary>

Trzy razy, a nie dwa. `SesjaTestowa.build` jest asynchroniczne, więc gdy słuchacz uruchamia `projektyProvider`, sesja jest jeszcze w `AsyncLoading`. Lista pobiera się po raz pierwszy, sesja kończy wczytywanie, `ref.watch(sesjaProvider)` widzi nowy stan (z `AsyncLoading` na `AsyncData`) i lista pobiera się drugi raz. Trzecie pobranie to logowanie Olka. Test `ćwiczenie 3` w `test/providery/cwiczenia_test.dart` to potwierdza.

W aplikacji ekran projektów pojawia się dopiero po wczytaniu sesji, bo router do tego czasu trzyma użytkownika na `/start` ([moduł 2.3](../02-aplikacja/03-sesja.md#przekierowania)). Licznik w atrapie pokazał jednak coś, co warto wiedzieć: `projektyProvider` reaguje na każdą zmianę stanu sesji, także na koniec wczytywania. Gdyby kiedyś lista projektów była potrzebna przed wczytaniem sesji, obserwowanie samego e-maila (`select`) usunęłoby zbędne pobranie.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `ProviderContainer.test(overrides:, retry:, observers:)` | kontener zamykany po teście | każdy test bez widgetów |
| `pierwszy.dispose()` + nowy kontener | „ponowne uruchomienie” na tym samym magazynie | trwałość: tokeny, ustawienia, kolejka |
| `container.listen(p, (_, _) {})` przed `await read(p.future)` | słuchacz trzyma provider `autoDispose` | każdy provider `autoDispose` w teście |
| `ProviderDisposedException: … disposed during loading state` | provider usunięty, zanim dał wartość | brak słuchacza, zwykle w trakcie ponawiania |
| `p.overrideWithValue(v)` / `p.overrideWithValue(AsyncData(v))` | gotowa wartość / gotowy stan | `Provider` / `FutureProvider`, `StreamProvider` |
| `p.overrideWith((ref) => …)`, `rodzina.overrideWith((ref, arg) => …)` | inna funkcja providera | provider z funkcji, cała rodzina |
| `rodzina(arg).overrideWith…` | jeden członek rodziny; wygrywa z nadpisaniem rodziny | wyjątek od reguły |
| `p.overrideWith(() => NotifierTestowy())` | inny notifier, zwykle podklasa | atrapa notifiera |
| `p.overrideWithBuild((ref, notifier) => …)` | inne `build`, prawdziwe metody | stan początkowy notifiera, także rodziny |
| `rodzina.overrideWith2((arg) => Notifier())` | inny notifier w rodzinie | zamiast przestarzałego `overrideWith` |
| `implements RepozytoriumX` | atrapa repozytorium bez HTTP | test providera stanu albo ekranu |
| `listen(p, …, fireImmediately: true)` | historia stanów od bieżącego | stany pośrednie |
| `p.select((s) => s.whenData(opis))` | historia w czytelnej postaci | stany bez `toString` |
| `ProviderObserver`: `didAddProvider`, `didUpdateProvider`, `didUnmountProvider` | zdarzenia całego kontenera | cykl życia, `autoDispose` |
| `fakeAsync((czas) { … })` | sztuczny zegar bez widgetów; funkcja bez `async` | ponawianie, minutniki |
| `czas.elapse(d)` / `czas.flushMicrotasks()` | przesuwa zegar / tylko mikrozadania | w `fakeAsync` |
| `await container.pump()` | wykonuje zaplanowane usunięcia i przeliczenia | test `autoDispose` |
| `container.allProviders(family: rodzina)` | żyjące providery | czy provider zniknął |

## Podsumowanie

1. Testy mają trzy poziomy: funkcja, kontener, widget. Wybieraj najniższy, który wystarcza; ten moduł zajmuje się kontenerem.
2. `ProviderContainer.test()` daje każdemu testowi świeży stan i sam się zamyka. Restart aplikacji to drugi kontener na tym samym magazynie.
3. Provider `autoDispose` w teście potrzebuje słuchacza, zanim test zaczeka na jego wynik. Bez słuchacza test zależy od przypadku i potrafi skończyć się `ProviderDisposedException`.
4. Nadpisanie podmienia jedno ogniwo, a wszystko nad nim zostaje prawdziwe: wartość, funkcja, notifier, samo `build`, cała rodzina albo jeden jej członek.
5. Atrapę stawiasz tak wysoko, jak pozwala cel testu: połączenie dla współpracy warstw, repozytorium dla providera stanu i ekranu, notifier dla tego, co od niego tylko zależy. Liczniki w atrapach pokazują, ile razy coś się wykonało.
6. Historia stanów ze słuchacza z `fireImmediately` sprawdza stany pośrednie, które widzi ekran. `ProviderObserver` pokazuje życie wszystkich providerów kontenera.
7. `fakeAsync` przesuwa czas w teście bez widgetów; funkcja w nim jest synchroniczna. Minuta ponawiania albo pół minuty pamięci podręcznej mija w ułamku sekundy.
8. `container.pump()` i `allProviders` pozwalają sprawdzić, kiedy provider `autoDispose` znika i co po powrocie liczy się od nowa.
