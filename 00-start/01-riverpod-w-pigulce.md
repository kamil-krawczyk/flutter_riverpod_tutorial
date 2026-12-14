---
id: "0.1"
title: "Riverpod w pigułce"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Dane asynchroniczne: FutureBuilder i StreamBuilder"
  - "Testy widgetów"
---

# 0.1 Riverpod w pigułce

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** z tutorialu [Flutter od podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/README.md) przynajmniej [Dane asynchroniczne: FutureBuilder i StreamBuilder](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/05-async/01-dane-asynchroniczne.md) i [Testy widgetów](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/06-testy/01-testy-widgetow.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego stan współdzielony przez kilka ekranów jest trudny w samym Flutterze (przekazywanie w dół, `InheritedWidget`, rozproszone `setState`)
  2. Znać podstawowe pojęcia Riverpoda: provider, `ref`, `ProviderScope` i `ProviderContainer`
  3. Wiedzieć, jaki rodzaj providera wybrać do jakiego zadania
  4. Odróżniać `ref.watch`, `ref.read` i `ref.listen`
  5. Wiedzieć, czym Riverpod 3 różni się od wersji 2, żeby rozpoznawać nieaktualne przykłady w internecie

---

Tutorial [Flutter od podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/README.md) kończył moduł o danych asynchronicznych sekcją „Dlaczego to się nie skaluje”. `FutureBuilder` i `setState` wystarczają, dopóki dane należą do jednego widgetu. Gdy dwa ekrany potrzebują tej samej listy, gdy zmiana w jednym miejscu ma odświeżyć drugie, gdy chcesz w teście podać inne dane, zaczynają się kłopoty. Ten tutorial rozwiązuje je jednym narzędziem: **Riverpodem 3**.

Ten moduł nie ma jeszcze projektu (utworzysz go w [module 0.2](02-projekt.md)). Zbudujesz za to mapę pojęć, do której będziesz wracać. Krótkie fragmenty kodu pochodzą z przykładu, który w całości napiszesz w [module 1.1](../01-podstawy/01-provider-i-ref.md): licznika zadań zrobionych dziś, z paskiem postępu względem dziennego celu.

Mapa pojęć:

| Pojęcie | Jednym zdaniem | Gdzie dalej |
|---|---|---|
| provider | deklaracja kawałka stanu: jak go utworzyć i od czego zależy | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `ProviderContainer` | obiekt, w którym naprawdę żyją wartości providerów | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `ProviderScope` | widget na szczycie drzewa, który tworzy i trzyma `ProviderContainer` | [0.2](02-projekt.md) |
| `ref` | twój dostęp do providerów: w providerze `Ref`, w widgecie `WidgetRef` | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `ref.watch` | odczytaj i obserwuj: przebuduj mnie, gdy wartość się zmieni | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `ref.read` | odczytaj raz, bez obserwowania (w obsłudze zdarzeń) | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `ref.listen` | wykonaj akcję przy zmianie (np. pokaż SnackBar), bez przebudowy | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `Notifier` | klasa z metodami, które zmieniają stan providera | [1.2](../01-podstawy/02-notifier-freezed.md) |
| `AsyncValue` | stan danych asynchronicznych: ładowanie, błąd albo dane | [1.3](../01-podstawy/03-async-notifier.md) |
| rodzina, `autoDispose` | provider z argumentem; provider sprzątany, gdy nikt go nie słucha | [1.4](../01-podstawy/04-rodziny-cykl-zycia.md) |

## 1. Problem: stan, który należy do kilku widgetów

Weź licznik zadań zrobionych dziś. Na jednym ekranie jest przycisk „Zrobione!”, który go zwiększa. W pasku aplikacji jest ikona pucharu, która pojawia się po osiągnięciu celu. Na innym ekranie jest podsumowanie dnia. Wszystkie trzy miejsca muszą znać tę samą liczbę, a zmiana w jednym musi być widoczna w pozostałych. Sam Flutter daje trzy sposoby, żeby to zrobić, i każdy ma swoją cenę.

**Przekazywanie w dół.** Stan trzyma najbliższy wspólny przodek, `StatefulWidget` z [modułu 1.4 tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/01-widgety/04-stan-widgetu.md). Wartość schodzi do dzieci przez konstruktory, a zmiany wracają w górę przez funkcje zwrotne (`onDodaj: () => setState(...)`). Działa, ale każdy widget po drodze musi przyjąć i przekazać parametry, których sam nie używa. Przy kilku poziomach i kilku wartościach konstruktory puchną, a przeniesienie widgetu w inne miejsce drzewa oznacza przepinanie całej ścieżki.

**`InheritedWidget`.** Tak działają `Theme.of(context)` i twoje `context.l10n`: dane wiszą w drzewie, a każdy potomek sięga po nie bez pośredników i automatycznie przebudowuje się, gdy się zmienią ([moduł 2.1 tutorialu podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/02-wyglad/01-motyw.md)). Ale `InheritedWidget` jest niezmienny. Żeby zmieniać dane, potrzebujesz jeszcze `StatefulWidget`, który go opakowuje, i własnej klasy z metodą `of`. Dane powstają od razu, nawet jeśli nikt ich nie czyta. Asynchroniczność (ładowanie, błąd), sprzątanie zasobów i zależności między kawałkami stanu musisz dopisać sam.

**Rozproszone `setState`.** Każdy ekran trzyma własną kopię i pobiera dane sam, w `initState`. Kopie szybko przestają się zgadzać, a logika (co się dzieje po kliknięciu, kiedy pobrać dane ponownie) miesza się z kodem widgetów i trudno ją przetestować bez interfejsu.

Riverpod bierze z tych podejść to, co najlepsze. Jak `InheritedWidget`, daje dostęp do stanu bez przekazywania przez konstruktory i przebudowuje tylko tych, którzy go obserwują. Jak `StatefulWidget`, pozwala stan zmieniać. Do tego tworzy wartości leniwie (dopiero przy pierwszym odczycie), pamięta je, sam śledzi zależności między nimi, obsługuje stany asynchroniczne i pozwala w testach podmienić dowolny kawałek.

## 2. Provider: deklaracja, a nie wartość

Podstawowa jednostka Riverpoda to **provider**. To obiekt, który mówi, *jak* utworzyć wartość. Najprostszy wygląda tak:

```dart nocheck
final celProvider = Provider<int>((ref) => 5);
```

To zmienna najwyższego poziomu, więc widać ją z każdego pliku, który ją zaimportuje. Wygląda jak zmienna globalna, ale nie jest globalnym stanem. `celProvider` nie przechowuje liczby 5. Przechowuje funkcję, która ją tworzy. Sama wartość powstaje dopiero wtedy, gdy ktoś o nią poprosi, i trafia do **`ProviderContainer`**: obiektu, który pamięta wartości wszystkich użytych providerów i zależności między nimi.

Ten podział ma praktyczne skutki:

- **Dwa kontenery, dwa niezależne stany.** Każdy test tworzy własny kontener, więc testy nie widzą swoich zmian, chociaż używają tych samych deklaracji.
- **Podmiana w jednym miejscu.** Kontener może dostać listę nadpisań (`overrides`) i zamiast funkcji z deklaracji użyć innej wartości, np. udawanego repozytorium w teście.
- **Leniwość.** Provider, którego nikt nie odczytał, nic nie kosztuje.

We Flutterze kontener tworzy widget **`ProviderScope`**. Umieszczasz go na samym szczycie drzewa, w `runApp`, i odtąd każdy widget poniżej ma dostęp do providerów:

```dart nocheck
  runApp(const ProviderScope(child: AplikacjaPrzykladu(ekran: EkranCelu())));
```

Bez `ProviderScope` pierwszy widget, który sięgnie po provider, zakończy się błędem `Bad state: No ProviderScope found`. Poza Flutterem (w testach jednostkowych, w programie Darta) tworzysz `ProviderContainer` sam.

## 3. `ref`: jak sięgasz po providery

Do providerów nie sięgasz bezpośrednio, tylko przez **`ref`**. Dostajesz go w dwóch miejscach:

- **W providerze** funkcja tworząca dostaje `Ref`. Dzięki temu provider może zależeć od innych providerów. Postęp dnia wylicza się z licznika i celu:

  ```dart nocheck
  final postepProvider = Provider<double>((ref) {
    final zrobione = ref.watch(zrobioneProvider);
    final cel = ref.watch(celProvider);
  ```

- **W widgecie** zamiast `StatelessWidget` dziedziczysz po `ConsumerWidget`, a `build` dostaje drugi parametr, `WidgetRef ref`:

  ```dart nocheck
  class EkranCelu extends ConsumerWidget {
    const EkranCelu({super.key});

    @override
    Widget build(BuildContext context, WidgetRef ref) {
      final cel = ref.watch(celProvider);
  ```

Przez `ref` robisz trzy rzeczy, a wybór między nimi to najważniejsza decyzja w kodzie z Riverpodem:

| Metoda | Co robi | Gdzie używać |
|---|---|---|
| `ref.watch(p)` | zwraca wartość i zapisuje cię jako obserwatora: przy zmianie widget się przebuduje, a provider przeliczy | w `build` widgetu i w ciele providera |
| `ref.read(p)` | zwraca bieżącą wartość, bez obserwowania | w obsłudze zdarzeń (`onPressed`), w metodach `Notifier` |
| `ref.listen(p, (poprzednia, nowa) {...})` | wywołuje funkcję przy każdej zmianie, bez przebudowy | efekty uboczne: SnackBar, nawigacja, dialog |

Reguła na start: **w `build` zawsze `watch`, w reakcji na zdarzenie `read`, a efekty przez `listen`.** Moduł 1.1 pokazuje, co się psuje, gdy je pomylisz.

### Jak to działa: od kliknięcia do nowego ekranu

`ProviderContainer` pamięta nie tylko wartości, ale i to, kto czyta co przez `watch`. W przykładzie z modułu 1.1 `postepProvider` obserwuje `zrobioneProvider` i `celProvider`, a ekran obserwuje wszystkie trzy. Oto, co dzieje się po kliknięciu „Zrobione!”:

```mermaid
flowchart TD
  A["Kliknięcie: ref.read(zrobioneProvider.notifier).dodaj()"] --> B["Notifier: state++<br/>zrobioneProvider ma nowy stan (0 → 1)"]
  B --> C["Stan różny od poprzedniego (==)?<br/>Tak: powiadom obserwatorów"]
  C --> D["postepProvider oznaczony jako nieaktualny<br/>(obserwuje zrobioneProvider przez ref.watch)"]
  C --> E["EkranLicznika oznaczony do przebudowy<br/>(obserwuje zrobioneProvider przez ref.watch)"]
  E --> F["Klatka: build() ekranu"]
  F --> G["ref.watch(postepProvider): nieaktualny,<br/>więc przelicza się teraz: 1 / 5 = 0,2"]
  G --> H["Nowe drzewo widgetów: „Zrobione: 1 z 5”, pasek 20%"]
  D -.-> G
```

Dwie rzeczy warto zapamiętać. Po pierwsze, provider pochodny nie przelicza się w chwili zmiany, tylko przy najbliższym odczycie. Jeśli nikt go wcześniej nie przeczyta, a ma obserwatorów, Riverpod odświeża go sam pod koniec bieżącego cyklu (opis klasy `ProviderScheduler` w źródłach pakietu `riverpod`: „Providers are typically refreshed at the end of the frame where they notified that they wanted to rebuild”). Po drugie, powiadomienie idzie dalej tylko wtedy, gdy nowa wartość jest różna od starej według `==`. Provider „czy cel osiągnięty” zmienia wartość tylko dwa razy, choć licznik zmienia się przy każdym kliknięciu, więc jego obserwatorzy przebudowują się tylko te dwa razy.

## 4. Rodzaje providerów

Wszystkie providery działają tak samo (deklaracja, kontener, `ref`). Różnią się tym, jaki rodzaj wartości wystawiają i kto może ją zmieniać:

| Provider | Wartość | Kto zmienia stan | Typowe użycie | Moduł |
|---|---|---|---|---|
| `Provider` | zwykła wartość, wyliczana | nikt; przelicza się, gdy zmienią się zależności | stałe, wartości pochodne, obiekty usług (repozytorium, klient HTTP) | [1.1](../01-podstawy/01-provider-i-ref.md) |
| `NotifierProvider` | zwykła wartość | metody klasy `Notifier` | stan, który zmienia użytkownik: licznik, lista zadań, filtr | [1.1](../01-podstawy/01-provider-i-ref.md), [1.2](../01-podstawy/02-notifier-freezed.md) |
| `FutureProvider` | `AsyncValue` z jednego `Future` | nikt; można go odświeżyć | jednorazowe pobranie danych | [1.3](../01-podstawy/03-async-notifier.md) |
| `AsyncNotifierProvider` | `AsyncValue` | metody klasy `AsyncNotifier` | dane z serwera, które użytkownik też zmienia | [1.3](../01-podstawy/03-async-notifier.md) |
| `StreamProvider` | `AsyncValue` z kolejnych zdarzeń `Stream` | źródło strumienia | dane na żywo, np. WebSocket | 2.6 |
| `StreamNotifierProvider` | `AsyncValue` ze strumienia | strumień i metody klasy `StreamNotifier` | strumień plus własne akcje | — |

Wybór jest prostszy, niż sugeruje tabela. Wartość wyliczana z innych albo obiekt usługi: `Provider`. Stan zmieniany przez użytkownika: `NotifierProvider`. Dane, na które trzeba poczekać: `FutureProvider`, a gdy użytkownik ma je też zmieniać, `AsyncNotifierProvider`. Od [modułu 1.5](../01-podstawy/05-generator.md) te same providery będziesz deklarować krócej, adnotacją `@riverpod` i generatorem kodu, ale pojęcia zostają.

## 5. Riverpod 3 a Riverpod 2

W internecie przeważają przykłady dla Riverpoda 2. Riverpod 3.0 wyszedł we wrześniu 2025 roku, a ten tutorial używa wersji 3.5. Poniższe różnice sprawdziliśmy w źródłach i w pliku `CHANGELOG.md` pakietów `riverpod` i `flutter_riverpod` 3.5.0 (a większość także testami w projekcie tutorialu). Dzięki nim rozpoznasz kod, którego nie warto kopiować.

**Stare providery przeniesione do `legacy.dart`.** `StateProvider`, `StateNotifierProvider` i `ChangeNotifierProvider` nie są już eksportowane z `package:flutter_riverpod/flutter_riverpod.dart`. Kod z Riverpoda 2, który ich używa, kończy się błędem analizatora `The function 'StateProvider' isn't defined.` (reguła `undefined_function`). Działają nadal po imporcie `package:flutter_riverpod/legacy.dart`, ale nowy kod pisze się na `Notifier` i `AsyncNotifier`. W tym tutorialu ich nie używamy.

**Jeden `Ref`.** Riverpod 2 miał osobny typ `ref` dla każdego rodzaju providera (np. `FutureProviderRef`). W wersji 3 usunięto wszystkie podklasy i zostało jedno `Ref`, bez parametru typu („Removed all `Ref` subclasses (such `FutureProviderRef`). Use `Ref` directly instead.”, `CHANGELOG.md`).

**Mniej wariantów `Notifier`.** Zniknęły osobne klasy `AutoDisposeNotifier` i `FamilyNotifier` (z odmianami). Jest jeden `Notifier`, a czy jest sprzątany automatycznie i czy ma argument, decyduje deklaracja providera. Ręcznie zadeklarowany provider domyślnie **nie** jest `autoDispose` (konstruktor `Provider` ma `isAutoDispose = false`). Sprzątanie włączasz przez `Provider.autoDispose(...)` albo parametr `isAutoDispose: true` ([moduł 1.4](../01-podstawy/04-rodziny-cykl-zycia.md)).

**Automatyczne ponawianie.** Provider, który rzuci wyjątek, jest ponawiany sam. Domyślna strategia (`ProviderContainer.defaultRetry` w `riverpod/lib/src/core/provider_container.dart`) to do 10 prób, z opóźnieniem 200 ms podwajanym przy każdej próbie, najwyżej do 6,4 s. Ponawiane jest wszystko, co provider rzuci, z dwoma wyjątkami: błędy programisty (podklasy `Error`, np. `StateError`) i błędy przekazane z innego providera (`ProviderException`). Ponawianie wyłączasz albo zmieniasz parametrem `retry` w `ProviderScope`, w `ProviderContainer` albo w pojedynczym providerze. Funkcja zwracająca `null` oznacza „nie ponawiaj”. Szczegóły i wpływ na interfejs w [module 1.3](../01-podstawy/03-async-notifier.md).

**Wstrzymywanie nasłuchu niewidocznych widgetów.** `ConsumerWidget` sprawdza `TickerMode` i gdy jest wyłączony, wstrzymuje (`pause`) swoje subskrypcje założone przez `ref.watch`. Flutter wyłącza `TickerMode` m.in. dla ekranów zasłoniętych przez inny, nieprzezroczysty ekran w `Navigator` (klasa `Overlay`) i dla niewidocznych dzieci `IndexedStack`. Provider, którego wszyscy słuchacze są wstrzymani, sam jest wstrzymany: dostaje `ref.onCancel`, ale nie jest usuwany, nawet gdy jest `autoDispose`, a po powrocie widgetu dostaje `ref.onResume`. Stary ekran pod nowym nie pobiera więc danych na próżno, a po powrocie ma je od razu.

**Porównanie przez `==`.** Wszystkie providery filtrują powiadomienia przez `==` (w Riverpodzie 2 część z nich, np. `Notifier` i `StateProvider`, porównywała przez `identical`). Nowa wartość równa starej nie przebudowuje nikogo. To ważne przy niezmiennym stanie z `freezed` ([moduł 1.2](../01-podstawy/02-notifier-freezed.md)).

**Błędy opakowane w `ProviderException`.** Gdy `ref.watch` albo `ref.read` trafia na provider w stanie błędu, rzuca `ProviderException` z oryginalnym błędem w środku, a nie sam oryginalny błąd.

**Nowe narzędzia.** `ref.mounted` (czy provider nie został w międzyczasie usunięty, [moduł 1.3](../01-podstawy/03-async-notifier.md)), `ProviderContainer.test()` do testów (zamyka się sam po teście), `AsyncValue.value` zwracające `null` w stanie błędu (w miejsce usuniętego `valueOrNull`). Funkcje oznaczone jako eksperymentalne (mutacje, zapis stanu offline) leżą w `package:flutter_riverpod/experimental/...` i według `CHANGELOG.md` mogą się zmienić bez nowej wersji głównej. Ten tutorial z nich nie korzysta.

## 6. Plan tutorialu

Część 1 uczy Riverpoda na małej dziedzinie: zadaniach do zrobienia, najpierw w pamięci, potem w udawanym, asynchronicznym repozytorium. Kolejne moduły dokładają po jednym pojęciu: provider i `ref` (1.1), `Notifier` z niezmiennym stanem z `freezed` (1.2), dane asynchroniczne (1.3), rodziny i cykl życia (1.4), generator kodu (1.5). Część 2 przenosi to na prawdziwą aplikację: klienta tablicy zadań z [tutorialu backendu w Darcie](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/README.md), z logowaniem, pracą offline i danymi na żywo. Część 3 uczy testować to wszystko, a część 4 to projekt końcowy.

Zasady z tutorialu podstaw obowiązują dalej: żadnych tekstów ani kolorów na sztywno. Wszystkie przykłady działają po polsku i po angielsku, w trybie jasnym i ciemnym, na macOS, Linuksie i w przeglądarce.

## Ćwiczenia

### Ćwiczenie 1: Który provider? (Dopasuj)

Do każdej sytuacji dobierz rodzaj providera: (a) aktualny kurs waluty pobierany raz przy starcie ekranu; (b) lista zadań, do której użytkownik dodaje i z której usuwa; (c) liczba zadań niezrobionych, wyliczana z listy zadań; (d) obiekt klienta HTTP używany przez repozytoria; (e) wiadomości przychodzące przez WebSocket.

<details>
<summary>Odpowiedź</summary>

(a) `FutureProvider`: jedna wartość, na którą trzeba poczekać, bez akcji użytkownika. (b) `NotifierProvider`: stan zmieniany metodami (`dodaj`, `usun`); gdyby lista pochodziła z serwera, `AsyncNotifierProvider`. (c) `Provider`: wartość wyliczana, która przelicza się sama, gdy lista się zmieni (`ref.watch` listy w ciele providera). (d) `Provider`: obiekt usługi; zyskujesz to, że w teście podmienisz go przez `overrides`. (e) `StreamProvider`: kolejne wartości ze strumienia.

</details>

### Ćwiczenie 2: `watch`, `read` czy `listen`? (Pytanie)

Gdzie użyjesz której metody: (a) w `build` wyświetlasz liczbę zrobionych zadań; (b) w `onPressed` przycisku wywołujesz metodę `dodaj` notifiera; (c) po osiągnięciu celu chcesz pokazać SnackBar; (d) w ciele providera postępu potrzebujesz wartości celu.

<details>
<summary>Odpowiedź</summary>

(a) `ref.watch`: widget ma się przebudować, gdy liczba się zmieni. (b) `ref.read`: chcesz tylko wywołać metodę w chwili kliknięcia, a nie obserwować. (c) `ref.listen` w `build`: SnackBar to efekt uboczny, a nie część drzewa widgetów, więc nie powinien powstawać przy każdej przebudowie, tylko raz, przy zmianie. (d) `ref.watch`: postęp ma się przeliczyć, gdy zmieni się cel. `ref.read` w ciele providera dałby wartość z chwili pierwszego wyliczenia i postęp nie zauważyłby zmiany.

</details>

### Ćwiczenie 3: Kod z forum (Przewidź wynik)

Znajdujesz w sieci przykład dla Riverpoda 2:

```dart nocheck
final licznik = StateProvider<int>((ref) => 0);
```

Wklejasz go do projektu z `flutter_riverpod` 3.5, w którym jest tylko `import 'package:flutter_riverpod/flutter_riverpod.dart';`. Co się stanie i co z tym zrobić?

<details>
<summary>Odpowiedź</summary>

Analizator zgłosi `The function 'StateProvider' isn't defined.` (`undefined_function`), bo `StateProvider` przeniesiono do `package:flutter_riverpod/legacy.dart`. Dodanie tego importu „naprawia” kod, ale lepiej przepisać licznik na `Notifier<int>` z metodami, np. `dodaj()`. Tak wygląda licznik w module 1.1. Zmiana nie jest tylko kosmetyczna: metody notifiera mówią, *jak* wolno zmieniać stan, a `StateProvider` pozwalał każdemu ustawić dowolną wartość.

</details>

### Ćwiczenie 4: Ponawianie (Przewidź wynik)

Provider pobiera dane z serwera, który jest wyłączony, i za każdym razem rzuca `SocketException` (to `Exception`). Ile razy Riverpod 3 wywoła go łącznie przy domyślnych ustawieniach i co się zmieni, gdy zamiast tego rzuci `StateError`?

<details>
<summary>Odpowiedź</summary>

Pierwsze wywołanie i do 10 ponowień, czyli najwyżej 11 wywołań. Opóźnienia przed kolejnymi próbami to 200, 400, 800, 1600, 3200 ms, a potem 6400 ms (górny limit). `StateError` dziedziczy po `Error`, a domyślna strategia błędów programisty nie ponawia: będzie jedno wywołanie i od razu stan błędu.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Uwagi |
|---|---|---|
| `final xProvider = Provider<T>((ref) => …)` | deklaruje wartość wyliczaną | zmienna najwyższego poziomu; wartość żyje w kontenerze |
| `ProviderScope(child: …)` | tworzy `ProviderContainer` dla aplikacji | w `runApp`, nad `MaterialApp` |
| `ProviderContainer` / `.test()` | kontener poza Flutterem / w testach | każdy test: własny kontener |
| `ConsumerWidget` | widget z `WidgetRef ref` w `build` | zamiast `StatelessWidget` |
| `ref.watch` | odczyt z obserwowaniem | w `build` i w ciele providera |
| `ref.read` | odczyt jednorazowy | w obsłudze zdarzeń |
| `ref.listen` | reakcja na zmianę | efekty uboczne; w `build` |
| `Notifier` / `AsyncNotifier` | stan z metodami, które go zmieniają | w miejsce `StateProvider` i `StateNotifier` |
| `package:flutter_riverpod/legacy.dart` | `StateProvider`, `StateNotifierProvider`, `ChangeNotifierProvider` | tylko dla starego kodu |
| `retry:` | strategia ponawiania; `(_, _) => null` wyłącza | domyślnie 10 prób, 200 ms → 6,4 s, tylko `Exception` |
| `TickerMode` | wyłączony wstrzymuje `ref.watch` widgetu | provider dostaje `onCancel`/`onResume`, nie jest usuwany |

## Podsumowanie

1. Stan potrzebny w kilku miejscach drzewa jest w samym Flutterze kłopotliwy: przekazywanie w dół puchnie, `InheritedWidget` wymaga dużo kodu, a rozproszone `setState` rozjeżdża kopie danych.
2. Provider to deklaracja: przepis na wartość i jej zależności. Wartości żyją w `ProviderContainer`, który we Flutterze tworzy `ProviderScope` na szczycie drzewa.
3. Po providery sięgasz przez `ref`: `Ref` w providerze, `WidgetRef` w `ConsumerWidget`. W `build` używasz `watch`, w zdarzeniach `read`, efekty uboczne robisz przez `listen`.
4. Kontener śledzi zależności, przelicza providery pochodne leniwie i powiadamia tylko wtedy, gdy nowa wartość różni się od starej według `==`.
5. Rodzaj providera wybierasz po rodzaju wartości: wyliczana (`Provider`), zmieniana metodami (`NotifierProvider`), asynchroniczna (`FutureProvider`, `AsyncNotifierProvider`, `StreamProvider`).
6. Riverpod 3 przeniósł stare providery do `legacy.dart`, ma jeden `Ref` i jeden `Notifier`, sam ponawia providery, które rzuciły wyjątek, i wstrzymuje nasłuch niewidocznych widgetów. Przykłady z sieci, które tego nie uwzględniają, są pisane dla wersji 2.
