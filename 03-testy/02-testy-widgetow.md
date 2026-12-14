---
id: "3.2"
title: "Testy widgetów ze stanem"
difficulty: "advanced"
section: "03-testy"
prerequisites:
  - "Testy providerów"
---

# 3.2 Testy widgetów ze stanem

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Testy providerów](01-testy-providerow.md); z tutorialu podstaw [Testy widgetów](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md) i [go_router i adresy](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/02-go-router.md)
- **Cele nauki:**
  1. Budować test widgetu z `ProviderScope` i nadpisaniami tak, żeby `riverpod_lint` go akceptował
  2. Testować jeden ekran w izolacji: stany ładowania, błędu i danych z nadpisanych providerów, także rodzin
  3. Uruchamiać całą aplikację na kontenerze testu (`UncontrolledProviderScope`): przygotować stan przed pierwszą klatką i sprawdzić go po interakcji
  4. Otwierać aplikację pod wskazanym adresem `go_router` i sprawdzać, dokąd trafił użytkownik
  5. Sprawdzać ekran we wszystkich kombinacjach języka i motywu (`ValueVariant`), razem z kontrastem tekstu i etykietami przycisków
  6. Unikać porażek, które nie są błędem aplikacji: nieskończony wskaźnik ładowania, błąd utworzony przed testem, zegary `drift`

---

Testów widgetów uczył [moduł 6.1 tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md): `pumpWidget`, findery, `tap`, `pump` kontra `pumpAndSettle`, język i jasność testu. Tamte ekrany trzymały stan w sobie albo dostawały go w konstruktorze. Ekrany tablicy biorą stan z providerów, więc w teście pojawiają się dwa nowe pytania: skąd test bierze stan, który ekran pokaże, i jak sprawdza stan, który ekran zmienił.

W części 2 testy widgetów odpowiadały na nie zawsze tak samo: cała aplikacja, atrapa serwera, logowanie przez formularz, a na koniec tekst na ekranie. To dobre testy przepływu, ale ciężkie: test komunikatu o błędzie listy projektów musiałby się najpierw zalogować, a potem zepsuć atrapę serwera. W tym module dopiszesz do `test/widgety/` testy lżejsze i dokładniejsze: jeden ekran z nadpisanymi providerami, aplikację z kontenerem przygotowanym przed pierwszą klatką, start pod wskazanym adresem i przegląd wyglądu we wszystkich językach i motywach. Kod aplikacji się nie zmienia.

## 1. `ProviderScope` w teście

Każdy test widgetu, który dotyka providerów, potrzebuje `ProviderScope` nad testowanym drzewem. Ten `ProviderScope` tworzy własny kontener (`ProviderScopeState.initState` w `flutter_riverpod/lib/src/core/provider_scope.dart`) i usuwa go, gdy znika z drzewa, czyli najpóźniej po teście. Każdy test zaczyna więc od świeżego stanu, jak z `ProviderContainer.test()` w [module 3.1](01-testy-providerow.md#2-kontener-na-test). Parametry są te same: `overrides`, `observers`, `retry`.

Od modułu 2.1 testy wkładają `ProviderScope` bezpośrednio do `tester.pumpWidget(…)`, nawet gdy kod się powtarza. Powód to reguła `riverpod_lint`, który w tym projekcie działa także na testach ([moduł 1.5](../01-podstawy/05-generator.md#7-riverpod_lint)).

> **Pułapka:** funkcja pomocnicza, która zwraca cały `ProviderScope`, np. `Widget ekranProjektow(AsyncValue<List<Never>> projekty) => ProviderScope(overrides: [projektyProvider.overrideWithValue(projekty), …], child: …)` wołana jako `tester.pumpWidget(ekranProjektow(…))`, daje przy `flutter analyze` ostrzeżenie dla każdego nadpisanego providera z generatora:
>
> ```
> warning • Scoped providers must specify a list of dependencies • test/…:13:5 • scoped_providers_should_specify_dependencies
> ```
>
> Reguła uznaje za korzeń tylko `ProviderScope` wpisany wprost w `runApp(…)` albo `pumpWidget(…)` (`isProviderScopeScoped` w `riverpod_lint/lib/src/lints/scoped_providers_should_specify_dependencies.dart`). Każdy inny traktuje jak zagnieżdżony, a nadpisanie w zagnieżdżonym `ProviderScope` wymaga providera z listą zależności. Rozwiązanie: funkcja pomocnicza zwraca listę nadpisań (`List<Override>`), a `ProviderScope` zostaje w `pumpWidget`. Tak zbudowany jest test ekranu zadań w sekcji 3.

Drugie ograniczenie dotyczy testów, które wołają `pumpWidget` kilka razy z tym samym `ProviderScope`. Kontener zostaje ten sam i dostaje nowe nadpisania przez `updateOverrides`, ale ich liczba nie może się zmienić. W trybie debugowania kończy się to asercją `Tried to change the number of overrides. This is not allowed – overrides cannot be removed/added, they can only be updated.` (`riverpod/lib/src/core/provider_container.dart`). Inny zestaw nadpisań to osobny test.

Pozostaje język: test mówi po angielsku, dopóki go nie zmienisz ([basics 6.1](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md#3-pułapka-test-mówi-po-angielsku)). Testy w tym module są po polsku albo po angielsku; oba języki razem sprawdza sekcja 6.

## 2. Jeden ekran: stany z nadpisań

Ekran projektów ma cztery stany: ładowanie, błąd z przyciskiem „Spróbuj ponownie”, pusta lista i lista. W teście całej aplikacji stan błędu wymagałby zalogowania i atrapy serwera, która na żądanie przestaje działać. Ekran sam w sobie potrzebuje jednak tylko dwóch providerów: `projektyProvider` i `sesjaProvider` (dla e-maila w nagłówku). Wystarczy je nadpisać i osadzić ekran w `ramaTestu` z `test/pomocnicze.dart`, bez routera i bez korzenia aplikacji.

**Stan nieruchomy: nadpisana wartość.** Pustą listę daje `overrideWithValue` z gotowym `AsyncData`, a sesję `SesjaTestowa` z [modułu 3.1](01-testy-providerow.md#4-gdzie-postawić-atrapę). Test nie ustawia języka, więc sprawdza tekst angielski:

```dart nocheck
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          projektyProvider.overrideWithValue(const AsyncData([])),
          sesjaProvider.overrideWith(SesjaTestowa.new),
        ],
        child: ramaTestu(const EkranProjektow()),
      ),
    );
    expect(find.text('You have no projects yet'), findsOneWidget);
```

Nadpisany stan jest gotowy od pierwszej klatki, więc nie trzeba nawet `pump`.

**Przejścia: atrapa repozytorium.** Stan, który się zmienia (ładowanie, potem błąd, ponowienie, dane), wymaga atrapy, którą test steruje. `RepozytoriumProjektowTestowe` z `wstrzymaj: true` zatrzymuje każde pobranie do wywołania `odpowiedz()`, a pole `blad` decyduje, czy odpowiedź będzie błędem. Test przechodzi wszystkie stany po kolei:

```dart nocheck
    await tester.pump(); // sesja z build: jedna klatka później
    expect(find.text('Zalogowano jako ala@example.com'), findsOneWidget);
    expect(find.byType(CircularProgressIndicator), findsOneWidget);

    repozytorium.odpowiedz();
    await tester.pump();
    expect(find.text('Nie udało się pobrać projektów'), findsOneWidget);
    expect(find.text('Nie udało się połączyć z serwerem'), findsOneWidget);

    repozytorium.blad = null;
    final pobrania = repozytorium.pobrania;
    await tester.tap(find.text('Spróbuj ponownie'));
    await tester.pump();
    expect(find.byType(CircularProgressIndicator), findsOneWidget);

    repozytorium.odpowiedz();
    await tester.pump();
    expect(find.text('Dom'), findsOneWidget);
    expect(repozytorium.pobrania, pobrania + 1);
```

Każde `pump()` to jedna klatka: mikrozadania (odpowiedź atrapy, nowy stan providera) wykonują się przed nią, a klatka rysuje ekran z nowym stanem. Pierwsze `pump()` czeka na `SesjaTestowa.build`, który jest asynchroniczny. Licznik `pobrania` sprawdza, że „Spróbuj ponownie” wywołał dokładnie jedno nowe pobranie (`ref.invalidate(projektyProvider)` w `WidokBledu`). Liczba bezwzględna byłaby tu myląca, bo lista pobiera się dwa razy już na starcie, gdy sesja kończy wczytywanie ([ćwiczenie 3 z modułu 3.1](01-testy-providerow.md#ćwiczenie-3-po-co-czekać-na-sesję-przewidź-wynik)).

> **Pułapka:** w stanie ładowania nie wołaj `pumpAndSettle`. `CircularProgressIndicator` kręci się bez końca, więc `pumpAndSettle` nigdy nie doczeka końca animacji i po dziesięciu minutach sztucznego czasu kończy test:
>
> ```
> The following assertion was thrown running a test:
> pumpAndSettle timed out
> ```
>
> Tak kończy się np. `projektyProvider.overrideWithValue(const AsyncLoading())` z `pumpAndSettle` zamiast `pump`. Gdy ekran ładuje, rysuj klatki pojedynczo (`pump()`) albo przesuwaj czas o konkretną wartość (`pump(Duration)`), jak w [basics 6.1](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md#5-klatki-i-czas-pump-kontra-pumpandsettle). `pumpAndSettle` zostaw na stany bez nieskończonej animacji.

<details><summary>Pełny plik: <code>test/widgety/ekran_projektow_test.dart</code> (66 linii)</summary>

```dart
// plik: test/widgety/ekran_projektow_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/dane/repozytoria_api.dart';
import 'package:tablica/sesja/sesja.dart';
import 'package:tablica/ui/projekty/ekran_projektow.dart';
import 'package:tablica/ui/projekty/projekty.dart';

import '../atrapy.dart';
import '../pomocnicze.dart';

void main() {
  testWidgets('ładowanie, błąd, ponowienie, dane', (tester) async {
    tester.platformDispatcher.localesTestValue = [const Locale('pl')];
    addTearDown(tester.platformDispatcher.clearLocalesTestValue);
    final repozytorium = RepozytoriumProjektowTestowe([
      nowyProjekt(1, 'Dom'),
    ], wstrzymaj: true)..blad = http.ClientException('brak sieci');
    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: [
          repozytoriumProjektowProvider.overrideWithValue(repozytorium),
          sesjaProvider.overrideWith(
            () => SesjaTestowa(const Zalogowany('ala@example.com')),
          ),
        ],
        child: ramaTestu(const EkranProjektow()),
      ),
    );
    await tester.pump(); // sesja z build: jedna klatka później
    expect(find.text('Zalogowano jako ala@example.com'), findsOneWidget);
    expect(find.byType(CircularProgressIndicator), findsOneWidget);

    repozytorium.odpowiedz();
    await tester.pump();
    expect(find.text('Nie udało się pobrać projektów'), findsOneWidget);
    expect(find.text('Nie udało się połączyć z serwerem'), findsOneWidget);

    repozytorium.blad = null;
    final pobrania = repozytorium.pobrania;
    await tester.tap(find.text('Spróbuj ponownie'));
    await tester.pump();
    expect(find.byType(CircularProgressIndicator), findsOneWidget);

    repozytorium.odpowiedz();
    await tester.pump();
    expect(find.text('Dom'), findsOneWidget);
    expect(repozytorium.pobrania, pobrania + 1);
  });

  testWidgets('pusta lista, po angielsku', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          projektyProvider.overrideWithValue(const AsyncData([])),
          sesjaProvider.overrideWith(SesjaTestowa.new),
        ],
        child: ramaTestu(const EkranProjektow()),
      ),
    );
    expect(find.text('You have no projects yet'), findsOneWidget);
  });
}
```

</details>

## 3. Rodziny: ekran zadań bez bazy i bez serwera

Ekran zadań jest trudniejszy. `EkranZadan(projektId: 1)` czyta `projektProvider(1)`, a `WidokZadan` pod nim trzy kolejne rodziny: `zadaniaProjektuProvider(1)` (kopia z bazy `drift`), `synchronizacjaProvider(1)` i `kanalProjektuProvider(1)` (kanał na żywo). Testy z części 2 dochodziły do tego ekranu przez logowanie, atrapę serwera z kanałem i bazę w pamięci. Do sprawdzenia, co ekran pokazuje w każdym stanie, nie potrzeba niczego z tego: wystarczy nadpisać cztery rodziny.

Nadpisania składa funkcja `ekranBezDanych`, która zwraca listę, a nie `ProviderScope` (pułapka z sekcji 1). Każda rodzina dostaje nadpisanie odpowiednie dla swojego rodzaju ([moduł 3.1](01-testy-providerow.md#3-nadpisania)): rodziny z funkcji `overrideWith((ref, id) => …)`, rodziny notifierów `overrideWithBuild`, bo metod notifierów ten test nie wywołuje:

```dart nocheck
/// Ekran zadań bez serwera i bez bazy: każdy provider ekranu nadpisany.
List<Override> ekranBezDanych({
  required ProjectRole rola,
  required Stream<KopiaZadan> Function() zadania,
  required Future<WynikSynchronizacji> Function() synchronizacja,
}) => [
  projektProvider.overrideWith((ref, id) async => nowyProjekt(id, 'Dom', rola)),
  zadaniaProjektuProvider.overrideWithBuild((ref, notifier) => zadania()),
  synchronizacjaProvider.overrideWithBuild((ref, notifier) => synchronizacja()),
  kanalProjektuProvider.overrideWith(
    (ref, id) => Stream.value(StanKanalu.polaczony),
  ),
];
```

Kopia i synchronizacja przychodzą jako funkcje, które tworzą strumień i przyszłość dopiero wtedy, gdy provider się buduje. To nie jest zbędna ostrożność.

> **Pułapka:** pierwsza wersja tego pliku przyjmowała gotowe wartości (`Future<WynikSynchronizacji> synchronizacja`), a test błędu podawał `synchronizacja: Future.error(http.ClientException('brak sieci'))`. Taki test kończy się porażką, choć ekran pokazuje błąd poprawnie:
>
> ```
> ══╡ EXCEPTION CAUGHT BY FLUTTER TEST FRAMEWORK ╞════════════════════════════════════════════════════
> The following ClientException was thrown running a test:
> brak sieci
> ```
>
> `Future.error` powstaje w treści testu, zanim provider go dostanie, i przez pierwsze mikrozadania nikt go nie obsługuje. Dart zgłasza wtedy błąd nieobsłużony w strefie testu, a `testWidgets` traktuje go jak wyjątek testu. Funkcja `() => Future.error(…)` tworzy przyszłość dopiero w `build`, gdzie od razu słucha jej Riverpod.

Trzy testy pokazują trzy gałęzie ekranu. Kopia jeszcze niepobrana i synchronizacja w toku (przyszłość, która nigdy się nie kończy) to wskaźnik ładowania pod nazwą projektu. Ta sama kopia z nieudaną synchronizacją to komunikat z przyciskiem ponowienia. Kopia z dwoma zadaniami w projekcie, w którym użytkownik jest tylko przeglądającym (`ProjectRole.viewer`), to lista bez pola nowego zadania i bez przycisków usuwania:

```dart nocheck
    await tester.pumpAndSettle();
    expect(find.text('Mleko'), findsOneWidget);
    expect(find.text('Chleb'), findsOneWidget);
    expect(find.byType(TextField), findsNothing);
    expect(find.byTooltip('Delete'), findsNothing);
    expect(find.byTooltip('Changes by others appear live'), findsOneWidget);
```

W teście ładowania wystarcza jedno `pump()`, w dwóch pozostałych potrzeba kilku klatek: projekt, potem `WidokZadan`, potem stan kopii i synchronizacji. Tam nie ma wskaźnika ładowania, więc `pumpAndSettle` sam rysuje tyle klatek, ile trzeba.

Test sprawdza tylko widok. Klik na zadaniu wywołałby prawdziwą metodę `przelacz`, a ta prawdziwe repozytorium z bazą, bo `overrideWithBuild` podmienia tylko `build`. Interakcję sprawdzają testy całej aplikacji, z sekcji 4 i z części 2.

<details><summary>Pełny plik: <code>test/widgety/ekran_zadan_test.dart</code> (106 linii)</summary>

```dart
// plik: test/widgety/ekran_zadan_test.dart
import 'dart:async';

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_riverpod/misc.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/domena/model.dart';
import 'package:tablica/domena/repozytoria.dart';
import 'package:tablica/ui/projekty/projekty.dart';
import 'package:tablica/ui/zadania/ekran_zadan.dart';
import 'package:tablica/ui/zadania/kanal_projektu.dart';
import 'package:tablica/ui/zadania/zadania_projektu.dart';

import '../atrapy.dart';
import '../pomocnicze.dart';

Task zadanie(int id, String tytul, {bool zrobione = false}) => Task(
  id: id,
  projectId: 1,
  title: tytul,
  done: zrobione,
  due: null,
  version: 1,
  updatedAt: DateTime.utc(2026, 12, 14),
);

KopiaZadan kopia(List<Task> zadania, {bool pobrana = true}) =>
    (zadania: zadania, niewyslane: const {}, oczekujace: 0, pobrana: pobrana);

/// Ekran zadań bez serwera i bez bazy: każdy provider ekranu nadpisany.
List<Override> ekranBezDanych({
  required ProjectRole rola,
  required Stream<KopiaZadan> Function() zadania,
  required Future<WynikSynchronizacji> Function() synchronizacja,
}) => [
  projektProvider.overrideWith((ref, id) async => nowyProjekt(id, 'Dom', rola)),
  zadaniaProjektuProvider.overrideWithBuild((ref, notifier) => zadania()),
  synchronizacjaProvider.overrideWithBuild((ref, notifier) => synchronizacja()),
  kanalProjektuProvider.overrideWith(
    (ref, id) => Stream.value(StanKanalu.polaczony),
  ),
];

void main() {
  testWidgets('kopia jeszcze niepobrana: ładowanie', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: ekranBezDanych(
          rola: ProjectRole.owner,
          zadania: () => Stream.value(kopia([], pobrana: false)),
          synchronizacja: () => Completer<WynikSynchronizacji>().future,
        ),
        child: ramaTestu(const EkranZadan(projektId: 1)),
      ),
    );
    await tester.pump();
    expect(find.text('Dom'), findsOneWidget);
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
  });

  testWidgets('synchronizacja się nie udała: błąd z ponowieniem', (
    tester,
  ) async {
    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: ekranBezDanych(
          rola: ProjectRole.owner,
          zadania: () => Stream.value(kopia([], pobrana: false)),
          synchronizacja: () =>
              Future.error(http.ClientException('brak sieci')),
        ),
        child: ramaTestu(const EkranZadan(projektId: 1)),
      ),
    );
    await tester.pumpAndSettle();
    expect(find.text('Could not load tasks'), findsOneWidget);
    expect(find.text('Try again'), findsOneWidget);
  });

  testWidgets('dane: przeglądający nie ma pola ani usuwania', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: ekranBezDanych(
          rola: ProjectRole.viewer,
          zadania: () => Stream.value(
            kopia([zadanie(1, 'Mleko'), zadanie(2, 'Chleb', zrobione: true)]),
          ),
          synchronizacja: () =>
              Future.value((wyslane: 0, konflikty: <String>[])),
        ),
        child: ramaTestu(const EkranZadan(projektId: 1)),
      ),
    );
    await tester.pumpAndSettle();
    expect(find.text('Mleko'), findsOneWidget);
    expect(find.text('Chleb'), findsOneWidget);
    expect(find.byType(TextField), findsNothing);
    expect(find.byTooltip('Delete'), findsNothing);
    expect(find.byTooltip('Changes by others appear live'), findsOneWidget);
  });
}
```

</details>

## 4. Cała aplikacja na kontenerze testu

Testy przepływu, czyli całej aplikacji od logowania do listy zadań, zostają potrzebne: sprawdzają współpracę routera, sesji, bazy i serwera. Dwie rzeczy da się w nich jednak zrobić prościej. Każdy test logował się przez formularz, choć logowanie ma własny test. A stan po interakcji test sprawdzał na ekranie albo sięgał po kontener z drzewa przez `ProviderScope.containerOf(tester.element(…))` ([moduł 2.7](../02-aplikacja/07-ustawienia.md#7-testy)).

Oba problemy rozwiązuje kontener, który test tworzy sam i przekazuje aplikacji przez `UncontrolledProviderScope`, tak jak `main` od [modułu 2.7](../02-aplikacja/07-ustawienia.md#4-bez-mignięcia-przy-starcie). Test ma do niego dostęp przed pierwszą klatką i po każdej interakcji. `UncontrolledProviderScope` nie usuwa kontenera (tak mówi jego dokumentacja w `provider_scope.dart`), ale `ProviderContainer.test()` robi to sam po teście.

Nowy plik `test/widgety/start_na_trasie_test.dart` tworzy kontener w `setUp`, z atrapą serwera i bazą w pamięci jak w części 2:

```dart nocheck
  setUp(() {
    serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    kontener = ProviderContainer.test(
      retry: bezPonawiania,
      overrides: [polaczenieTestowe(serwer.obsluz), bazaTestowa()],
    );
  });
```

Pierwszy test loguje się wprost przez notifier, zanim narysuje cokolwiek. Formularz logowania nie jest tu przedmiotem testu, a `zaloguj` przechodzi przez prawdziwe `TaskboardApi` i atrapę serwera, więc tokeny są takie, jak po logowaniu przez ekran:

```dart nocheck
    // Stan przygotowany bez ekranu logowania: wprost przez notifier.
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('ala@example.com', AtrapaSerwera.haslo);
    otworzPod(tester, '/projekty/1');

    await tester.pumpWidget(
      UncontrolledProviderScope(
        container: kontener,
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.pumpAndSettle();

    expect(adres(), '/projekty/1');
    expect(find.text('Mleko'), findsOneWidget);
    await rozbierz(tester);
```

`otworzPod` i `adres` to temat sekcji 5. Drugi test idzie w drugą stronę: interakcja przez ekran, a sprawdzenie stanu wprost w kontenerze, bez szukania tekstu:

```dart nocheck
    // Stan po interakcji: wprost z kontenera testu.
    expect(
      kontener.read(sesjaProvider).value,
      isA<Zalogowany>().having((s) => s.email, 'email', 'ala@example.com'),
    );
```

`having` z pakietu `matcher` sprawdza pole obiektu i w razie porażki podaje jego nazwę (tu `email`). Na końcu obu testów stoi `rozbierz(tester)` z [modułu 2.5](../02-aplikacja/05-offline.md#8-testy): ekran zadań obserwuje strumień `drift`, a ten zamyka się dopiero w następnym obiegu pętli zdarzeń. Bez rozebrania drzewa test kończy się z czekającym zegarem (sekcja 7).

Kiedy który zakres? `ProviderScope` w `pumpWidget`, gdy test tylko nadpisuje providery i ogląda ekran (sekcje 2 i 3). `UncontrolledProviderScope` z kontenerem testu, gdy test przygotowuje stan wywołaniami notifierów albo sprawdza stan providerów po interakcji.

## 5. `go_router`: start pod adresem

Test z modułu 2.3 sprawdzał przekierowania, przechodząc do adresu po starcie (`routerProvider` z kontenera i `go`). Użytkownik przeglądarki robi jednak co innego: wpisuje adres albo otwiera zakładkę i aplikacja **startuje** pod tym adresem.

`go_router` bierze adres startowy z `platformDispatcher.defaultRouteName`, gdy router nie ma `initialLocation` (`_effectiveInitialLocation` w `go_router/lib/src/router.dart`). Nasz `routerProvider` go nie ma, a w teście `defaultRouteName` ustawiasz tak samo jak język: przez wartość testową platformy. Funkcja `otworzPod` robi to razem z językiem polskim i sprząta po sobie:

```dart nocheck
/// Aplikacja otwarta pod [adres], jak po wpisaniu go w pasek przeglądarki.
void otworzPod(WidgetTester tester, String adres) {
  tester.platformDispatcher.defaultRouteNameTestValue = adres;
  addTearDown(tester.platformDispatcher.clearDefaultRouteNameTestValue);
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
}
```

Gdzie użytkownik jest teraz, mówi router: `GoRouter.state.uri` to adres bieżącej trasy, łącznie z parametrami zapytania. Router żyje w kontenerze, więc test czyta go stamtąd:

```dart nocheck
  String adres() => kontener.read(routerProvider).state.uri.toString();
```

Drugi test otwiera `/projekty/1` bez sesji. Przekierowanie z modułu 2.3 prowadzi przez `/start` na logowanie z zapamiętanym celem, a po zalogowaniu z powrotem do projektu:

```dart nocheck
    otworzPod(tester, '/projekty/1');
    await tester.pumpWidget(
      UncontrolledProviderScope(
        container: kontener,
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.pumpAndSettle();
    expect(adres(), '/logowanie?dalej=%2Fprojekty%2F1');
```

Porównanie adresu jest dokładniejsze niż szukanie tytułu „Logowanie”: sprawdza też parametr `dalej`, którego na ekranie nie widać.

<details><summary>Pełny plik: <code>test/widgety/start_na_trasie_test.dart</code> (79 linii)</summary>

```dart
// plik: test/widgety/start_na_trasie_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/sesja/sesja.dart';
import 'package:tablica/ui/aplikacja.dart';
import 'package:tablica/ui/nawigacja/trasy.dart';

import '../atrapa_serwera.dart';
import '../pomocnicze.dart';

/// Aplikacja otwarta pod [adres], jak po wpisaniu go w pasek przeglądarki.
void otworzPod(WidgetTester tester, String adres) {
  tester.platformDispatcher.defaultRouteNameTestValue = adres;
  addTearDown(tester.platformDispatcher.clearDefaultRouteNameTestValue);
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
}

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

  String adres() => kontener.read(routerProvider).state.uri.toString();

  testWidgets('zalogowany: od razu projekt spod adresu', (tester) async {
    // Stan przygotowany bez ekranu logowania: wprost przez notifier.
    await kontener
        .read(sesjaProvider.notifier)
        .zaloguj('ala@example.com', AtrapaSerwera.haslo);
    otworzPod(tester, '/projekty/1');

    await tester.pumpWidget(
      UncontrolledProviderScope(
        container: kontener,
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.pumpAndSettle();

    expect(adres(), '/projekty/1');
    expect(find.text('Mleko'), findsOneWidget);
    await rozbierz(tester);
  });

  testWidgets('bez sesji: logowanie z celem, po nim projekt', (tester) async {
    otworzPod(tester, '/projekty/1');
    await tester.pumpWidget(
      UncontrolledProviderScope(
        container: kontener,
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.pumpAndSettle();
    expect(adres(), '/logowanie?dalej=%2Fprojekty%2F1');

    await tester.enterText(find.byType(TextField).at(0), 'ala@example.com');
    await tester.enterText(find.byType(TextField).at(1), AtrapaSerwera.haslo);
    await tester.tap(find.text('Zaloguj'));
    await tester.pumpAndSettle();

    expect(adres(), '/projekty/1');
    expect(find.text('Mleko'), findsOneWidget);
    // Stan po interakcji: wprost z kontenera testu.
    expect(
      kontener.read(sesjaProvider).value,
      isA<Zalogowany>().having((s) => s.email, 'email', 'ala@example.com'),
    );
    await rozbierz(tester);
  });
}
```

</details>

## 6. Język, motyw i dostępność: wszystkie warianty

Seria od pierwszego przykładu nie ma tekstów ani kolorów na sztywno. Testy części 2 sprawdzały to wyrywkowo: jeden test po angielsku, jeden z ciemnym motywem. Ekran logowania, pierwszy, który widzi każdy użytkownik, warto sprawdzić we wszystkich czterech kombinacjach języka i jasności, a przy okazji to, czego w jednym wariancie nie widać: czy tekst jest czytelny na tle i czy każdy przycisk ma etykietę dla czytnika ekranu.

**Warianty.** Zamiast czterech kopii testu `flutter_test` ma `variant:`. Znasz go z `TargetPlatformVariant` w [basics 6.1](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md#6-środowisko-testu-motyw-rozmiar-okna-platforma). Ogólna wersja to `ValueVariant` ze zbiorem dowolnych wartości: test uruchamia się raz dla każdej, a bieżącą podaje `currentValue`. Tu wartością jest rekord z językiem i jasnością:

```dart nocheck
typedef Wariant = ({String jezyk, Brightness jasnosc});

/// Każdy test z tym wariantem uruchamia się cztery razy.
final warianty = ValueVariant<Wariant>({
  for (final jezyk in ['pl', 'en'])
    for (final jasnosc in Brightness.values) (jezyk: jezyk, jasnosc: jasnosc),
});
```

Test ustawia język i jasność systemu jak w [module 2.7](../02-aplikacja/07-ustawienia.md#jak-to-działa-jak-w-systemie-w-czasie-działania): bez zapisanego wyboru aplikacja idzie za systemem. Potem uruchamia całą aplikację, która bez sesji pokazuje logowanie.

**Dostępność.** `flutter_test` ma gotowe sprawdzenia wytycznych dostępności, uruchamiane przez `expectLater(tester, meetsGuideline(…))`. Działają na drzewie semantyki, które w teście trzeba włączyć: `tester.ensureSemantics()` na początku i `dispose()` uchwytu na końcu. Dwa sprawdzenia dotyczą tekstu i przycisków:

- `textContrastGuideline` szuka w drzewie semantyki tekstów, robi zrzut obszaru każdego z nich, dzieli piksele na jasne i ciemne i liczy kontrast między dominującym kolorem jednej i drugiej grupy według WCAG: co najmniej 4,5 dla zwykłego tekstu i 3,0 dla dużego (od 18 pikseli, pogrubionego od 14). Progi to stałe `MinimumTextContrastGuideline` w `flutter_test/lib/src/accessibility.dart`.
- `labeledTapTargetGuideline` wymaga etykiety od każdego elementu, który da się kliknąć. `IconButton` bez `tooltip` jej nie ma (wytyczna zgłasza wtedy `expected tappable node to have semantic label, but none was found.`) i czytnik ekranu nie powie, co przycisk robi.

Treść testu:

```dart nocheck
    final (:jezyk, :jasnosc) = warianty.currentValue!;
    tester.platformDispatcher.localesTestValue = [Locale(jezyk)];
    addTearDown(tester.platformDispatcher.clearLocalesTestValue);
    tester.platformDispatcher.platformBrightnessTestValue = jasnosc;
    addTearDown(tester.platformDispatcher.clearPlatformBrightnessTestValue);
    final semantyka = tester.ensureSemantics();
```

Po uruchomieniu aplikacji test sprawdza tytuł w języku wariantu, jasność motywu, którą dostał ekran, i obie wytyczne:

```dart nocheck
    final tytul = find.widgetWithText(AppBar, tytulLogowania[jezyk]!);
    expect(tytul, findsOneWidget);
    expect(Theme.of(tester.element(tytul)).brightness, jasnosc);
    await expectLater(tester, meetsGuideline(textContrastGuideline));
    await expectLater(tester, meetsGuideline(labeledTapTargetGuideline));
    semantyka.dispose();
```

Ekran logowania przechodzi oba sprawdzenia w obu motywach. To nie przypadek: kolory pochodzą z ról `ColorScheme`, które Material dobiera w parach (tekst `onSurface` na tle `surface` i tak dalej). Kolor z motywu nie gwarantuje jednak kontrastu, jeśli użyjesz złej roli; przykład w ćwiczeniu 3.

**Duży tekst.** Drugi test ustawia skalowanie tekstu systemu na 200% (`textScaleFactorTestValue`) i sprawdza, że ekran rysuje się bez wyjątku. Przepełnienie układu (`A RenderFlex overflowed…`) Flutter zgłasza w teście jako wyjątek, a `expect(tester.takeException(), isNull)` mówi wprost, że żadnego nie było. Ustawienie skali wygląda jak inne wartości testowe platformy:

```dart nocheck
    tester.platformDispatcher.textScaleFactorTestValue = 2;
    addTearDown(tester.platformDispatcher.clearTextScaleFactorTestValue);
```

W wyniku każdy wariant to osobny test z opisem wartości:

```console
$ flutter test test/widgety/wyglad_test.dart
00:00 +0: loading /…/tablica/test/widgety/wyglad_test.dart
00:00 +0: logowanie w każdym języku i motywie (variant: (jasnosc: Brightness.dark, jezyk: pl))
00:00 +1: logowanie w każdym języku i motywie (variant: (jasnosc: Brightness.light, jezyk: pl))
00:00 +2: logowanie w każdym języku i motywie (variant: (jasnosc: Brightness.dark, jezyk: en))
00:00 +3: logowanie w każdym języku i motywie (variant: (jasnosc: Brightness.light, jezyk: en))
00:00 +4: duży tekst: logowanie bez przepełnień
00:00 +5: All tests passed!
```

Język wybrany w ustawieniach aplikacji (a nie systemu) testujesz tak jak w module 2.7: zapisem w preferencjach w `setUp` przed uruchomieniem aplikacji albo wprost przez `jezykAplikacjiProvider.notifier` w kontenerze testu (sekcja 4).

<details><summary>Pełny plik: <code>test/widgety/wyglad_test.dart</code> (64 linie)</summary>

```dart
// plik: test/widgety/wyglad_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/ui/aplikacja.dart';

import '../atrapa_serwera.dart';
import '../pomocnicze.dart';

typedef Wariant = ({String jezyk, Brightness jasnosc});

/// Każdy test z tym wariantem uruchamia się cztery razy.
final warianty = ValueVariant<Wariant>({
  for (final jezyk in ['pl', 'en'])
    for (final jasnosc in Brightness.values) (jezyk: jezyk, jasnosc: jasnosc),
});

const tytulLogowania = {'pl': 'Logowanie', 'en': 'Log in'};

void main() {
  testWidgets('logowanie w każdym języku i motywie', (tester) async {
    final (:jezyk, :jasnosc) = warianty.currentValue!;
    tester.platformDispatcher.localesTestValue = [Locale(jezyk)];
    addTearDown(tester.platformDispatcher.clearLocalesTestValue);
    tester.platformDispatcher.platformBrightnessTestValue = jasnosc;
    addTearDown(tester.platformDispatcher.clearPlatformBrightnessTestValue);
    final semantyka = tester.ensureSemantics();

    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: [polaczenieTestowe(AtrapaSerwera().obsluz)],
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.pumpAndSettle();

    final tytul = find.widgetWithText(AppBar, tytulLogowania[jezyk]!);
    expect(tytul, findsOneWidget);
    expect(Theme.of(tester.element(tytul)).brightness, jasnosc);
    await expectLater(tester, meetsGuideline(textContrastGuideline));
    await expectLater(tester, meetsGuideline(labeledTapTargetGuideline));
    semantyka.dispose();
  }, variant: warianty);

  testWidgets('duży tekst: logowanie bez przepełnień', (tester) async {
    tester.platformDispatcher.localesTestValue = [const Locale('pl')];
    addTearDown(tester.platformDispatcher.clearLocalesTestValue);
    tester.platformDispatcher.textScaleFactorTestValue = 2;
    addTearDown(tester.platformDispatcher.clearTextScaleFactorTestValue);

    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: [polaczenieTestowe(AtrapaSerwera().obsluz)],
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.pumpAndSettle();

    expect(find.widgetWithText(AppBar, 'Logowanie'), findsOneWidget);
    expect(tester.takeException(), isNull);
  });
}
```

</details>

## 7. `drift`, zegary i testy złote

Część porażek testów widgetów nie wynika z błędu w aplikacji, tylko z tego, co zostało po teście. Riverpod dokłada do listy z [basics 6.1](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md#7-porażki-które-nie-są-błędem-w-aplikacji) niewiele, bo kontener znika razem z `ProviderScope`. Kłopoty sprawia to, co providery trzymają: strumienie bazy i połączenia.

Zasady z [modułu 2.5](../02-aplikacja/05-offline.md#8-testy) obowiązują w każdym teście z prawdziwą bazą:

- Na końcu testu `rozbierz(tester)`: pusty widget zamiast aplikacji i `pump(Duration.zero)`. `drift` zamyka strumień zapytania w następnym obiegu pętli zdarzeń, a `testWidgets` nie pozwala skończyć testu z czekającym zegarem (`A Timer is still pending even after the widget tree was disposed.`).
- W treści `testWidgets` nie czekaj (`await`) na strumień `drift`, np. na `obserwuj(1).first`. Treść testu działa na udawanym zegarze, a strumień potrzebuje kolejnych obiegów pętli zdarzeń, których nikt nie wywoła: proces testu staje. Zapisuj zdarzenia przez `listen`, jak test zasłoniętego ekranu z [modułu 2.6](../02-aplikacja/06-na-zywo.md#8-testy).

Najprostszy sposób na oba kłopoty to nie mieć bazy w teście. Testy z sekcji 2 i 3 nadpisują providery, które z niej czytają, i nie potrzebują ani `bazaTestowa`, ani `rozbierz`.

**Testy złote** (golden) porównują zrzut ekranu z zapisanym wzorcem co do piksela. Do wyglądu we wszystkich językach i motywach pasują idealnie, ale nie są tak niezawodne jak reszta testów tego modułu: w teście Flutter rysuje tekst czcionką testową, w której litery są prostokątami, a wzorzec nagrany na jednej platformie potrafi różnić się pikselami od wyniku na innej. Jak je pisać, żeby nie zawodziły, i jak trzymać wzorce, omawia tutorial o testowaniu i wydajności w dalszej części serii.

## 8. Uruchomienie

Wszystkie testy projektu:

```console
$ flutter test -j 2
…
00:15 +85: All tests passed!
```

Z 85 testów 14 dodał moduł 3.1, a 14 ten moduł (w tym cztery warianty jednego testu i dwa rozwiązania ćwiczeń w `test/widgety/cwiczenia_test.dart`).

## Ćwiczenia

### Ćwiczenie 1: Bez `rozbierz` (Pytanie)

Testy z `start_na_trasie_test.dart` kończą się `await rozbierz(tester)`, a testy z `ekran_zadan_test.dart` nie, choć oba pokazują ekran zadań. Dlaczego drugie nie zgłaszają czekającego zegara?

<details>
<summary>Odpowiedź</summary>

Czekający zegar zostawia strumień zapytania `drift`, który zamyka się w następnym obiegu pętli zdarzeń. W `start_na_trasie_test.dart` ekran zadań obserwuje prawdziwy `zadaniaProjektuProvider`, a ten strumień z bazy w pamięci. W `ekran_zadan_test.dart` `zadaniaProjektuProvider` ma podmienione `build`: zwraca `Stream.value(kopia)`, bez bazy. Ani `bazaProvider`, ani repozytorium nie powstają, bo nikt ich nie czyta, więc nie ma czego zamykać. To częsty zysk z nadpisywania providerów: test nie tylko jest szybszy, ale też nie dziedziczy kłopotów warstw, których nie sprawdza.

</details>

### Ćwiczenie 2: Projekt, którego nie ma (Zadanie)

`EkranZadan` pokazuje „Nie ma takiego projektu albo nie masz do niego dostępu”, gdy `projektProvider(id)` daje `null`. W części 2 sprawdzał to test całej aplikacji z logowaniem i adresem `/projekty/99`. Napisz test samego ekranu, po polsku, z jednym nadpisaniem.

<details>
<summary>Rozwiązanie referencyjne</summary>

Wystarczy nadpisać jednego członka rodziny gotową wartością. `EkranZadan` przy `null` nie buduje `WidokZadan`, więc pozostałe providery nie są potrzebne:

```dart nocheck
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          projektProvider(1).overrideWithValue(const AsyncData(null)),
        ],
        child: ramaTestu(const EkranZadan(projektId: 1)),
      ),
    );

    expect(
      find.text('Nie ma takiego projektu albo nie masz do niego dostępu'),
      findsOneWidget,
    );
```

Stan jest gotowy od pierwszej klatki, więc test nie potrzebuje `pump`. Przed `pumpWidget` stoi jeszcze ustawienie języka polskiego. Całość jest w `test/widgety/cwiczenia_test.dart`.

</details>

### Ćwiczenie 3: Kolor z motywu, a jednak nieczytelny (Przewidź wynik)

Ktoś chce wyróżnić nagłówek listy delikatnym kolorem i bierze go z motywu, jak każe zasada serii:

```dart nocheck
            body: Text(
              'Zadania na dziś',
              style: TextStyle(
                color: Theme.of(context).colorScheme.surfaceContainerHighest,
              ),
            ),
```

Czy taki ekran przejdzie `meetsGuideline(textContrastGuideline)` w jasnym motywie tablicy?

<details>
<summary>Odpowiedź</summary>

Nie. `surfaceContainerHighest` to kolor **tła** (w jasnym motywie najciemniejszy z kontenerów na powierzchni), a nie tekstu. Na tle `surface` daje kontrast około 1,2 zamiast wymaganych 4,5:

```
Expected: Text contrast should follow WCAG guidelines
  Actual: <Instance of 'WidgetTester'>
   Which: SemanticsNode#4(Rect.fromLTRB(0.0, 0.0, 213.8, 20.0), label: "Zadania na dziś",
textDirection: ltr):
          Expected contrast ratio of at least 4.5 but found 1.23 for a font size of 14.0.
```

Zasada „kolory tylko z motywu” chroni przed kolorem, który nie zmienia się z motywem, ale nie przed złą rolą. Tekst bierze role `on…` (`onSurface`, `onSurfaceVariant` dla tekstu drugorzędnego), a tła role bez `on`. Test `ćwiczenie 3` w `test/widgety/cwiczenia_test.dart` sprawdza tę porażkę wprost: zamiast `meetsGuideline` woła `textContrastGuideline.evaluate(tester)` i oczekuje wyniku z `passed` równym `false`.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `tester.pumpWidget(ProviderScope(overrides: […], child: …))` | świeży kontener dla testu, usuwany z drzewem | każdy test widgetu z providerami |
| `List<Override> nadpisania(…)` | wspólne nadpisania bez ostrzeżenia `riverpod_lint` | zamiast funkcji zwracającej `ProviderScope` |
| `scoped_providers_should_specify_dependencies` | `ProviderScope` nie wprost w `pumpWidget`/`runApp` | sygnał, że zakres jest w funkcji pomocniczej |
| `ramaTestu(ekran)` | jeden ekran z tłumaczeniami i motywem, bez routera | test ekranu w izolacji |
| `p.overrideWithValue(AsyncData/AsyncError/AsyncLoading)` | stan nieruchomy od pierwszej klatki | wygląd jednego stanu |
| atrapa z `wstrzymaj`/`odpowiedz` | stan zmieniany przez test | przejścia: ładowanie → błąd → dane |
| `rodzina.overrideWith((ref, id) => …)`, `rodzina.overrideWithBuild(…)` | ekran z rodzinami bez bazy i serwera | ekrany z `projektId` |
| `() => Future.error(…)` zamiast `Future.error(…)` | przyszłość powstaje w `build`, nie w teście | atrapy błędów |
| `pump()` zamiast `pumpAndSettle()` | jedna klatka | gdy na ekranie jest wskaźnik ładowania |
| `UncontrolledProviderScope(container: kontener, …)` | aplikacja na kontenerze testu | stan przed pierwszą klatką, sprawdzanie po interakcji |
| `kontener.read(p.notifier).metoda()` przed `pumpWidget` | przygotowanie stanu bez ekranu | logowanie, ustawienia |
| `platformDispatcher.defaultRouteNameTestValue` | adres startowy aplikacji | start pod adresem, przekierowania |
| `kontener.read(routerProvider).state.uri` | bieżący adres z parametrami | sprawdzanie nawigacji |
| `variant: ValueVariant({…})`, `currentValue` | ten sam test dla wielu wartości | język × motyw |
| `tester.ensureSemantics()` + `meetsGuideline(textContrastGuideline)` | kontrast tekstu według WCAG | oba motywy |
| `meetsGuideline(labeledTapTargetGuideline)` | etykiety elementów do kliknięcia | przyciski z ikonami |
| `platformDispatcher.textScaleFactorTestValue` | skalowanie tekstu systemu | przepełnienia przy dużym tekście |
| `rozbierz(tester)` | zamyka strumienie `drift` przed końcem testu | testy z prawdziwą bazą |

## Podsumowanie

1. `ProviderScope` w `pumpWidget` daje każdemu testowi świeży kontener. Wspólne nadpisania trzymaj w funkcji zwracającej listę, a `ProviderScope` wprost w `pumpWidget`, bo inaczej `riverpod_lint` uzna go za zagnieżdżony.
2. Jeden ekran testujesz w `ramaTestu` z nadpisanymi providerami: stan nieruchomy przez `overrideWithValue`, przejścia przez atrapę, którą test steruje. Przy wskaźniku ładowania rysujesz klatki przez `pump`, bo `pumpAndSettle` się nie doczeka.
3. Rodziny nadpisujesz jak w teście kontenera. Ekran zadań da się sprawdzić bez bazy, serwera i kanału, a wtedy test nie potrzebuje też `rozbierz`.
4. Atrapa, która zwraca błąd, tworzy go dopiero w `build`. Przyszłość z błędem utworzona w treści testu to nieobsłużony wyjątek testu.
5. `UncontrolledProviderScope` z kontenerem testu pozwala przygotować stan przez notifiery przed pierwszą klatką i sprawdzić stan providerów po interakcji, bez szukania tekstów.
6. `defaultRouteNameTestValue` otwiera aplikację pod adresem, jak wpisanie go w przeglądarce. `routerProvider.state.uri` mówi, dokąd przekierowania zaprowadziły użytkownika.
7. `ValueVariant` uruchamia ten sam test dla każdej kombinacji języka i motywu. Wytyczne dostępności sprawdzają przy tym kontrast tekstu i etykiety przycisków, a skalowanie tekstu odkrywa przepełnienia.
8. Testy złote sprawdzają wygląd co do piksela, ale wymagają osobnej dyscypliny; omawia je tutorial o testowaniu i wydajności.
