---
id: "2.4"
title: "Błędy, ponawianie i idempotencja"
difficulty: "intermediate"
section: "02-aplikacja"
prerequisites:
  - "Sesja: trwałe tokeny, wygasanie i router"
---

# 2.4 Błędy, ponawianie i idempotencja

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Sesja: trwałe tokeny, wygasanie i router](03-sesja.md); z tutorialu backendu [Idempotencja i ponawianie](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/06-apps/03-idempotencja.md) i [Wersjonowanie API i aplikacji](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/06-apps/01-wersjonowanie.md)
- **Cele nauki:**
  1. Zamieniać błędy API na komunikaty z plików ARB i wiedzieć, co zrobić z tekstem od serwera
  2. Ustalić, która warstwa ponawia zapytania, tak żeby ponowienia się nie mnożyły
  3. Użyć klucza idempotencji tak, żeby ponowne „Dodaj” po zgubionej odpowiedzi nie tworzyło drugiego zadania
  4. Pokazać błąd walidacji `422` przy polu formularza, którego dotyczy
  5. Obsłużyć w jednym miejscu za starą wersję aplikacji (`426`), a także `429` i `404` przy usuwaniu

---

Do tej pory aplikacja zakładała, że błąd to wyjątek, a wyjątek to SnackBar. To wystarcza, dopóki wszystko działa. W prawdziwej sieci odpowiedź potrafi zginąć po tym, jak serwer wykonał operację. Serwer odrzuca dane, bo tytuł jest za długi, odmawia obsługi starej wersji aplikacji albo każe odczekać po zbyt wielu próbach. Każda z tych sytuacji wymaga innej reakcji: ponowienia z tym samym kluczem, komunikatu przy polu, osobnego ekranu albo po prostu sukcesu.

Ten moduł porządkuje błędy w aplikacji `tablica`. Komunikaty dostaną zasadę i komplet tekstów, ponawianie jasny podział ról między warstwami, a dodawanie zadania klucz idempotencji. Wszystkie scenariusze sprawdzisz na prawdziwym serwerze, z zawodną siecią z modułu 6.3 backendu.

## 1. Komunikaty: tekst z ARB, szczegóły do logu

Każda odpowiedź błędu serwera to Problem Details ([moduł 2.3 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/03-walidacja-bledy.md)): `type`, `title`, `status`, często `detail` i `requestId`, a przy walidacji lista `errors` z polami. `TaskboardApi` zamienia ją na `ApiException` z polem `problem`. Moduł 2.2 zostawił pytanie, czy pokazywać użytkownikowi tekst od serwera. Odpowiedź brzmi: **nie**.

- **Język.** `detail` serwera jest po polsku („Zły e-mail lub hasło”), a aplikacja działa po polsku i po angielsku.
- **Adresat.** `detail` i komunikaty pól pisze programista serwera dla programisty klienta: „Klucz użyty już z innym żądaniem; użyj nowego klucza” niewiele powie użytkownikowi. Aplikacja wie lepiej, co użytkownik właśnie zrobił i co może zrobić dalej.
- **Stabilność.** Serwer może zmienić treść komunikatu bez zmiany API. Status, `type` i nazwy pól są częścią kontraktu, tekst nie.

Aplikacja wybiera więc zdanie z ARB na podstawie statusu, typu i rodzaju wyjątku. Tekst serwera nie przepada: razem z `requestId` trafia do logu przez `debugPrint`. Gdy użytkownik zgłosi problem, `requestId` znajdziesz w logu serwera (moduł 8.1 backendu).

`opisBledu` dostaje gałęzie dla kolejnych statusów. Kolejność ma znaczenie, jak w module 2.2: szczegółowe wzorce stoją przed ogólnymi. `ApiException(upgradeRequired: true)` sprawdza getter `upgradeRequired` z pakietu wspólnego (typ `upgrade-required`), a gałąź `when status >= 500` łapie wszystkie błędy serwera jednym zdaniem. Z `zapisz` wydziela się funkcja `pokazBlad`, bo formularz nowego zadania (sekcja 4) łapie wyjątki sam, a SnackBar pokazuje tylko dla części z nich. Zmień `lib/ui/komunikaty.dart`:

```diff
 import '../domena/repozytoria.dart';
 import '../wspolne/rama.dart';
 
-/// Błąd jako zdanie dla użytkownika. Moduł 2.4 rozbuduje tę listę.
+/// Błąd jako zdanie dla użytkownika, zawsze z ARB. Treść od serwera
+/// (`detail`) jest po polsku i dla programisty: trafia tylko do logu.
 String opisBledu(BuildContext context, Object blad) => switch (blad) {
   KonfliktWersji() => context.l10n.zadaniaKonflikt,
+  NiepoprawneDane() => context.l10n.bladNiepoprawneDane,
+  ApiException(upgradeRequired: true) => context.l10n.bladZaStaraWersja,
   ApiException(status: 401) => context.l10n.bladSesjaWygasla,
+  ApiException(status: 403) => context.l10n.bladBrakUprawnien,
+  ApiException(status: 404) => context.l10n.bladNieZnaleziono,
+  ApiException(status: 429) => context.l10n.bladZaDuzoZapytan,
+  ApiException(:final status) when status >= 500 => context.l10n.bladSerwera,
   ApiException(:final status) => context.l10n.serwerBladOdpowiedzi(status),
   _ => context.l10n.serwerBrakPolaczenia,
 };
+
+/// SnackBar z opisem błędu. Szczegóły z serwera, z identyfikatorem
+/// żądania, idą do logu: po nim znajdziesz wpis w logu serwera.
+void pokazBlad(BuildContext context, Exception blad) {
+  if (blad case ApiException(:final problem)) debugPrint('API: $problem');
+  ScaffoldMessenger.of(context)
+      .showSnackBar(SnackBar(content: Text(opisBledu(context, blad))));
+}
 
 /// Wykonuje akcję; gdy się nie uda, pokazuje SnackBar z opisem błędu.
 Future<void> zapisz(BuildContext context, Future<void> Function() akcja) async {
 …
     await akcja();
   } on Exception catch (blad) {
     if (!context.mounted) return;
-    ScaffoldMessenger.of(context)
-        .showSnackBar(SnackBar(content: Text(opisBledu(context, blad))));
+    pokazBlad(context, blad);
   }
 }
 
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/komunikaty.dart</code> (74 linie)</summary>

```dart
// plik: lib/ui/komunikaty.dart
import 'package:material_ui/material_ui.dart';

import '../domena/model.dart';
import '../domena/repozytoria.dart';
import '../wspolne/rama.dart';

/// Błąd jako zdanie dla użytkownika, zawsze z ARB. Treść od serwera
/// (`detail`) jest po polsku i dla programisty: trafia tylko do logu.
String opisBledu(BuildContext context, Object blad) => switch (blad) {
  KonfliktWersji() => context.l10n.zadaniaKonflikt,
  NiepoprawneDane() => context.l10n.bladNiepoprawneDane,
  ApiException(upgradeRequired: true) => context.l10n.bladZaStaraWersja,
  ApiException(status: 401) => context.l10n.bladSesjaWygasla,
  ApiException(status: 403) => context.l10n.bladBrakUprawnien,
  ApiException(status: 404) => context.l10n.bladNieZnaleziono,
  ApiException(status: 429) => context.l10n.bladZaDuzoZapytan,
  ApiException(:final status) when status >= 500 => context.l10n.bladSerwera,
  ApiException(:final status) => context.l10n.serwerBladOdpowiedzi(status),
  _ => context.l10n.serwerBrakPolaczenia,
};

/// SnackBar z opisem błędu. Szczegóły z serwera, z identyfikatorem
/// żądania, idą do logu: po nim znajdziesz wpis w logu serwera.
void pokazBlad(BuildContext context, Exception blad) {
  if (blad case ApiException(:final problem)) debugPrint('API: $problem');
  ScaffoldMessenger.of(context)
      .showSnackBar(SnackBar(content: Text(opisBledu(context, blad))));
}

/// Wykonuje akcję; gdy się nie uda, pokazuje SnackBar z opisem błędu.
Future<void> zapisz(BuildContext context, Future<void> Function() akcja) async {
  try {
    await akcja();
  } on Exception catch (blad) {
    if (!context.mounted) return;
    pokazBlad(context, blad);
  }
}

/// Błąd ładowania z przyciskiem ponowienia.
class WidokBledu extends StatelessWidget {
  const WidokBledu({
    super.key,
    required this.tytul,
    required this.blad,
    required this.onPonow,
  });

  final String tytul;
  final Object blad;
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
          Text(tytul, style: motyw.textTheme.titleMedium),
          const SizedBox(height: 8),
          Text(opisBledu(context, blad)),
          const SizedBox(height: 16),
          FilledButton.tonal(
            onPressed: onPonow,
            child: Text(context.l10n.sprobujPonownie),
          ),
        ],
      ),
    );
  }
}
```

</details>

`NiepoprawneDane` to nowy wyjątek domeny z sekcji 4.

## 2. Kto ponawia

Ponawianie jest w trzech miejscach naraz, jeśli się o nie nie zadba: w kliencie HTTP, w Riverpodzie i w przyciskach. Moduł 2.1 wyłączył jedno z nich. Pełny podział ról wygląda tak:

| Warstwa | Co ponawia | Kiedy |
|---|---|---|
| `TaskboardApi` | błąd sieci, przekroczenie 15 s, `503` | tylko `GET`, `PUT`, `DELETE` i `POST` z kluczem idempotencji; najwyżej 3 próby, przerwy do 200 i do 400 ms |
| Riverpod | nic (`bezPonawiania` w `ProviderScope`) | |
| użytkownik | wszystko, co się nie udało | „Spróbuj ponownie” przy liście, ponowne „Dodaj” |

Riverpod nie ponawia, bo nie zna protokołu: ponowiłby `404` i `401`, a przy wyłączonym serwerze dałby 33 zapytania zamiast 3 (moduł 2.1). Notifier też nie ponawia sam. Pętla w `dodaj` (np. „spróbuj jeszcze dwa razy”) mnożyłaby się z ponowieniami `TaskboardApi` do 9 zapytań. Co gorsza, bez wspólnego klucza każda jej próba byłaby nową operacją (sekcja 3).

`TaskboardApi` nie ponawia `PATCH`, bo zmiana częściowa w ogólnym przypadku nie jest idempotentna. W tej aplikacji każda zmiana zadania niesie wersję, więc ponowienie zmiany, która już się wykonała, skończy się `409`: użytkownik zobaczy komunikat o konflikcie i aktualny stan zadania, czyli ten, który chciał ustawić. Nic się nie zdubluje.

Zostaje ostatni wiersz tabeli: człowiek. Po błędzie sieci użytkownik klika jeszcze raz, a aplikacja musi zadbać, żeby dla serwera była to ta sama operacja.

## 3. Klucz idempotencji

### Co robi serwer

Serwer zapamiętuje odpowiedź na każde zapytanie `POST` z nagłówkiem `Idempotency-Key` (moduł 6.3 backendu): przez 24 godziny, osobno dla każdego użytkownika. Na powtórkę z tym samym kluczem i tą samą treścią odpowiada zapamiętaną odpowiedzią, nie wykonując operacji drugi raz. Ten sam klucz z inną treścią to `422`. Sprawdź to na serwerze z modułu 2.3, z tokenem Ali w zmiennej `TOKEN` (np. z odpowiedzi `POST /api/auth/login`), na projekcie Praca:

```console
$ curl -i -X POST http://localhost:8080/api/projects/2/tasks -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' -H 'idempotency-key: kupic-baterie-1' -d '{"title":"Kupić baterie"}'
HTTP/1.1 201 Created
…
location: /api/tasks/6
{"id":6,"projectId":2,"title":"Kupić baterie","done":false,"due":null,"version":1,"updatedAt":"2026-12-14T13:45:33.951795Z"}
$ curl -i -X POST … -H 'idempotency-key: kupic-baterie-1' -d '{"title":"Kupić baterie"}'
HTTP/1.1 201 Created
…
location: /api/tasks/6
idempotent-replayed: true
{"id":6,"projectId":2,"title":"Kupić baterie","done":false,"due":null,"version":1,"updatedAt":"2026-12-14T13:45:33.951795Z"}
$ curl -i -X POST … -H 'idempotency-key: kupic-baterie-1' -d '{"title":"Kupić baterie AA"}'
HTTP/1.1 422 Status 422
…
{"type":"validation","title":"Niepoprawne dane","status":422,"errors":[{"field":"Idempotency-Key","message":"Klucz użyty już z innym żądaniem; użyj nowego klucza"}],"requestId":"cef6b85126a98bd3b7fee4b8e10591af"}
```

Druga odpowiedź ma to samo `id` i nagłówek `idempotent-replayed: true`: zadanie powstało raz. Nagłówka nie zobaczysz w aplikacji webowej, bo serwer nie wystawia go przez CORS (`Access-Control-Expose-Headers`), ale aplikacji nie jest potrzebny: odpowiedź jest taka sama jak za pierwszym razem.

### Czego nie załatwia `TaskboardApi`

`TaskboardApi.createTask` bez podanego klucza losuje nowy (`newIdempotencyKey`) przy każdym wywołaniu. To chroni ponowienia wewnątrz jednego wywołania: gdy odpowiedź zginie, druga i trzecia próba idą z tym samym kluczem. Nie chroni przed drugim wywołaniem. Jeśli wszystkie trzy odpowiedzi zginą, użytkownik zobaczy błąd, a zadanie i tak będzie na serwerze. Kliknie „Dodaj” jeszcze raz i dostanie drugie zadanie, bo to nowe wywołanie z nowym kluczem (ćwiczenie 1).

Klucz musi więc należeć do **operacji użytkownika**, a nie do wywołania metody. Operacja to „dodaj zadanie o tym tytule”: trwa od pierwszego kliknięcia „Dodaj” do sukcesu i kończy się wcześniej tylko wtedy, gdy użytkownik zmieni tytuł. Najlepiej wie o tym formularz, więc to on przechowuje klucz.

### Klucz przez warstwy

Domena dostaje funkcję `nowyKluczOperacji()`, a `RepozytoriumZadan.dodaj` opcjonalny parametr `klucz`. Interfejs repozytorium nie wspomina o HTTP: mówi tylko, że ten sam klucz przy powtórzeniu nie utworzy drugiego zadania. Domena może korzystać z pakietu wspólnego (moduł 2.1), więc funkcja używa `newIdempotencyKey`, a reszta aplikacji nie musi o nim wiedzieć. W tym samym pliku jest wyjątek `NiepoprawneDane` z sekcji 4. Zmień `lib/domena/repozytoria.dart`:

```diff
+import 'package:taskboard_shared/taskboard_shared.dart' show newIdempotencyKey;
+
 import 'model.dart';
 
 /// Projekty zalogowanego użytkownika.
 …
 
   Future<Task> pobierzZadanie(int id);
 
-  Future<Task> dodaj(int projektId, String tytul);
+  /// Nowe zadanie. Ten sam [klucz] przy powtórzeniu (np. po błędzie sieci)
+  /// nie utworzy drugiego zadania. Rzuca [NiepoprawneDane].
+  Future<Task> dodaj(int projektId, String tytul, {String? klucz});
 
   /// Zmiana z wersją, którą widział użytkownik. Rzuca [KonfliktWersji],
   /// gdy ktoś zmienił zadanie w międzyczasie.
   Future<Task> ustawZrobione(Task zadanie, {required bool zrobione});
 
+  /// Usuwa zadanie. Zadanie, którego już nie ma, to też sukces.
   Future<void> usun(int id);
 }
+
+/// Klucz jednej operacji użytkownika: powtórzenia tej operacji
+/// wysyłają ten sam klucz.
+String nowyKluczOperacji() => newIdempotencyKey();
 
 /// Zadanie zmieniło się na serwerze, odkąd je pobrano.
 class KonfliktWersji implements Exception {
 …
   @override
   String toString() => 'KonfliktWersji: zadanie $zadanieId zmieniło się';
 }
+
+/// Serwer odrzucił dane (422). [pola] to nazwy pól z błędami, np. `title`.
+class NiepoprawneDane implements Exception {
+  const NiepoprawneDane(this.pola);
+
+  final Set<String> pola;
+
+  @override
+  String toString() => 'NiepoprawneDane: $pola';
+}
```

<details><summary>Pełny plik po zmianach: <code>lib/domena/repozytoria.dart</code> (55 linii)</summary>

```dart
// plik: lib/domena/repozytoria.dart
import 'package:taskboard_shared/taskboard_shared.dart' show newIdempotencyKey;

import 'model.dart';

/// Projekty zalogowanego użytkownika.
abstract interface class RepozytoriumProjektow {
  Future<List<Project>> pobierzProjekty();
}

/// Strona listy zadań. [nastepna] to kursor kolejnej strony; null oznacza
/// koniec listy.
typedef StronaZadan = ({List<Task> zadania, String? nastepna});

/// Zadania w projektach.
abstract interface class RepozytoriumZadan {
  /// Pierwsza strona albo, z [kursor], strona po nim.
  Future<StronaZadan> pobierzStrone(int projektId, {String? kursor});

  Future<Task> pobierzZadanie(int id);

  /// Nowe zadanie. Ten sam [klucz] przy powtórzeniu (np. po błędzie sieci)
  /// nie utworzy drugiego zadania. Rzuca [NiepoprawneDane].
  Future<Task> dodaj(int projektId, String tytul, {String? klucz});

  /// Zmiana z wersją, którą widział użytkownik. Rzuca [KonfliktWersji],
  /// gdy ktoś zmienił zadanie w międzyczasie.
  Future<Task> ustawZrobione(Task zadanie, {required bool zrobione});

  /// Usuwa zadanie. Zadanie, którego już nie ma, to też sukces.
  Future<void> usun(int id);
}

/// Klucz jednej operacji użytkownika: powtórzenia tej operacji
/// wysyłają ten sam klucz.
String nowyKluczOperacji() => newIdempotencyKey();

/// Zadanie zmieniło się na serwerze, odkąd je pobrano.
class KonfliktWersji implements Exception {
  const KonfliktWersji(this.zadanieId);

  final int zadanieId;

  @override
  String toString() => 'KonfliktWersji: zadanie $zadanieId zmieniło się';
}

/// Serwer odrzucił dane (422). [pola] to nazwy pól z błędami, np. `title`.
class NiepoprawneDane implements Exception {
  const NiepoprawneDane(this.pola);

  final Set<String> pola;

  @override
  String toString() => 'NiepoprawneDane: $pola';
}
```

</details>

Repozytorium przekazuje klucz do `createTask`, a notifier `ZadaniaProjektu` z repozytorium do metody `dodaj`. Zmiany w repozytorium są w pliku `lib/dane/repozytoria_api.dart` (sekcje 4 i 7), w notifierze w `lib/ui/zadania/zadania_projektu.dart`:

```diff
     ));
   }
 
-  Future<void> dodaj(String tytul) async {
-    final nowe = await _repozytorium.dodaj(projektId, tytul);
+  /// [klucz]: ten sam przy ponowieniu tej samej operacji (moduł 2.4).
+  Future<void> dodaj(String tytul, {String? klucz}) async {
+    final nowe = await _repozytorium.dodaj(projektId, tytul, klucz: klucz);
     if (!ref.mounted) return;
     _wstaw(nowe);
   }
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/zadania/zadania_projektu.dart</code> (85 linii)</summary>

```dart
// plik: lib/ui/zadania/zadania_projektu.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/repozytoria_api.dart';
import '../../domena/model.dart';
import '../../domena/repozytoria.dart';

part 'zadania_projektu.g.dart';

/// Zadania jednego projektu: wczytane dotąd strony i kursor następnej.
@riverpod
class ZadaniaProjektu extends _$ZadaniaProjektu {
  @override
  Future<StronaZadan> build(int projektId) {
    return ref.watch(repozytoriumZadanProvider).pobierzStrone(projektId);
  }

  RepozytoriumZadan get _repozytorium => ref.read(repozytoriumZadanProvider);

  /// Dokleja następną stronę. Na ostatniej stronie nic nie robi.
  Future<void> wczytajWiecej() async {
    final kursor = state.requireValue.nastepna;
    if (kursor == null) return;
    final strona = await _repozytorium.pobierzStrone(projektId, kursor: kursor);
    if (!ref.mounted) return;
    final teraz = state.requireValue;
    state = AsyncData((
      zadania: scal(teraz.zadania, strona.zadania),
      nastepna: strona.nastepna,
    ));
  }

  /// [klucz]: ten sam przy ponowieniu tej samej operacji (moduł 2.4).
  Future<void> dodaj(String tytul, {String? klucz}) async {
    final nowe = await _repozytorium.dodaj(projektId, tytul, klucz: klucz);
    if (!ref.mounted) return;
    _wstaw(nowe);
  }

  Future<void> przelacz(Task zadanie) async {
    try {
      final zmienione = await _repozytorium.ustawZrobione(
        zadanie,
        zrobione: !zadanie.done,
      );
      if (!ref.mounted) return;
      _wstaw(zmienione);
    } on KonfliktWersji {
      // Ktoś zmienił zadanie przed nami: pokaż jego aktualny stan,
      // a błąd przekaż dalej, żeby ekran o tym powiedział.
      final aktualne = await _repozytorium.pobierzZadanie(zadanie.id);
      if (ref.mounted) _wstaw(aktualne);
      rethrow;
    }
  }

  Future<void> usun(Task zadanie) async {
    await _repozytorium.usun(zadanie.id);
    if (!ref.mounted) return;
    final teraz = state.requireValue;
    state = AsyncData((
      zadania: [
        for (final z in teraz.zadania)
          if (z.id != zadanie.id) z,
      ],
      nastepna: teraz.nastepna,
    ));
  }

  void _wstaw(Task zadanie) {
    final teraz = state.requireValue;
    state = AsyncData((
      zadania: scal(teraz.zadania, [zadanie]),
      nastepna: teraz.nastepna,
    ));
  }
}

/// Łączy listy zadań: to samo id tylko raz (wygrywa nowsze), kolejność
/// po id, jak na serwerze.
List<Task> scal(List<Task> stare, List<Task> nowe) {
  final poId = {
    for (final z in [...stare, ...nowe]) z.id: z,
  };
  return poId.values.toList()..sort((a, b) => a.id.compareTo(b.id));
}
```

</details>

### Formularz pamięta klucz

`_PoleNowegoZadaniaState` ma pole `_klucz`. Przy „Dodaj” bierze istniejący klucz albo tworzy nowy (`??=`), po sukcesie go zapomina, a przy każdej zmianie tekstu też, bo inny tytuł to inna operacja, a ten sam klucz z inną treścią serwer odrzuci (ćwiczenie 2):

```dart nocheck
  void _zmienionyTytul(String _) {
    _klucz = null; // inna treść to inna operacja: ten sam klucz dałby 422
    if (_tytulOdrzucony) setState(() => _tytulOdrzucony = false);
  }
```

```dart nocheck
    final klucz = _klucz ??= nowyKluczOperacji();
```

Klucz to stan lokalny widgetu, jak flaga `_trwa`: dotyczy jednego pola na jednym ekranie i nie musi przeżyć zamknięcia ekranu. Flaga `_trwa` nadal blokuje przycisk na czas zapisu. To ważne także dla klucza: dwa równoczesne zapytania z tym samym kluczem serwer rozstrzyga kodem `409` („Żądanie z tym kluczem jest w trakcie”), a nie zapamiętaną odpowiedzią. Wyjątki metoda łapie teraz sama, bez `zapisz`: `NiepoprawneDane` trafia do pola (sekcja 4), a reszta do `pokazBlad`. Zmień `lib/ui/zadania/ekran_zadan.dart`:

```diff
 class _PoleNowegoZadaniaState extends ConsumerState<PoleNowegoZadania> {
   final _kontroler = TextEditingController();
   var _trwa = false;
+  var _tytulOdrzucony = false;
+
+  /// Klucz bieżącej próby dodania. Zostaje, dopóki zadanie nie powstanie
+  /// albo tytuł się nie zmieni: ponowne „Dodaj” po błędzie sieci wysyła
+  /// ten sam klucz, więc serwer nie utworzy drugiego zadania.
+  String? _klucz;
 
   @override
   void dispose() {
 …
     super.dispose();
   }
 
+  void _zmienionyTytul(String _) {
+    _klucz = null; // inna treść to inna operacja: ten sam klucz dałby 422
+    if (_tytulOdrzucony) setState(() => _tytulOdrzucony = false);
+  }
+
   Future<void> _dodaj() async {
     final tytul = _kontroler.text.trim();
     if (tytul.isEmpty || _trwa) return;
+    final klucz = _klucz ??= nowyKluczOperacji();
     setState(() => _trwa = true);
-    await zapisz(context, () async {
+    try {
       await ref
           .read(zadaniaProjektuProvider(widget.projektId).notifier)
-          .dodaj(tytul);
+          .dodaj(tytul, klucz: klucz);
+      _klucz = null;
       if (mounted) _kontroler.clear();
-    });
-    if (mounted) setState(() => _trwa = false);
+    } on NiepoprawneDane catch (blad) {
+      if (mounted && blad.pola.contains('title')) {
+        setState(() => _tytulOdrzucony = true);
+      }
+    } on Exception catch (blad) {
+      if (mounted) pokazBlad(context, blad);
+    } finally {
+      if (mounted) setState(() => _trwa = false);
+    }
   }
 
   @override
   Widget build(BuildContext context) {
     return Row(
+      crossAxisAlignment: CrossAxisAlignment.start,
       children: [
         Expanded(
           child: TextField(
             controller: _kontroler,
-            decoration: InputDecoration(labelText: context.l10n.zadaniaNowe),
+            decoration: InputDecoration(
+              labelText: context.l10n.zadaniaNowe,
+              // Błąd 422 przy polu, którego dotyczy, a nie w SnackBarze.
+              errorText: _tytulOdrzucony
+                  ? context.l10n.zadaniaTytulNiepoprawny(maxTaskTitleLength)
+                  : null,
+            ),
+            onChanged: _zmienionyTytul,
             onSubmitted: (_) => _dodaj(),
           ),
         ),
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/zadania/ekran_zadan.dart</code> (286 linii)</summary>

```dart
// plik: lib/ui/zadania/ekran_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../domena/repozytoria.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import '../projekty/projekty.dart';
import 'zadania_projektu.dart';

class EkranZadan extends ConsumerWidget {
  const EkranZadan({super.key, required this.projektId});

  final int projektId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Adres niesie tylko id: nazwę i rolę bierzemy z listy projektów.
    return switch (ref.watch(projektProvider(projektId))) {
      AsyncValue(:final value, hasValue: true) when value != null => WidokZadan(
        projekt: value,
      ),
      AsyncValue(hasValue: true) => Scaffold(
        appBar: AppBar(),
        body: Center(child: Text(context.l10n.zadaniaBrakProjektu)),
      ),
      AsyncError(:final error, isLoading: false) => Scaffold(
        appBar: AppBar(),
        body: WidokBledu(
          tytul: context.l10n.projektyBlad,
          blad: error,
          onPonow: () => ref.invalidate(projektyProvider),
        ),
      ),
      _ => Scaffold(
        appBar: AppBar(),
        body: const Center(child: CircularProgressIndicator()),
      ),
    };
  }
}

/// Zadania projektu, gdy projekt jest już znany.
class WidokZadan extends ConsumerWidget {
  const WidokZadan({super.key, required this.projekt});

  final Project projekt;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final provider = zadaniaProjektuProvider(projekt.id);
    final zadania = ref.watch(provider);
    final mozeEdytowac = projekt.role.includes(ProjectRole.editor);
    return Scaffold(
      appBar: AppBar(
        title: Text(projekt.name),
        actions: [
          IconButton(
            tooltip: context.l10n.odswiez,
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(provider),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: Column(
            children: [
              if (mozeEdytowac)
                Padding(
                  padding: const EdgeInsets.all(16),
                  child: PoleNowegoZadania(projektId: projekt.id),
                ),
              if (zadania.isLoading && zadania.hasValue)
                const LinearProgressIndicator(),
              Expanded(
                child: switch (zadania) {
                  AsyncValue(:final value?) => ListaZadan(
                    projektId: projekt.id,
                    strona: value,
                    mozeEdytowac: mozeEdytowac,
                  ),
                  AsyncError(:final error, isLoading: false) => WidokBledu(
                    tytul: context.l10n.zadaniaBlad,
                    blad: error,
                    onPonow: () => ref.invalidate(provider),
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

class ListaZadan extends StatelessWidget {
  const ListaZadan({
    super.key,
    required this.projektId,
    required this.strona,
    required this.mozeEdytowac,
  });

  final int projektId;
  final StronaZadan strona;
  final bool mozeEdytowac;

  @override
  Widget build(BuildContext context) {
    if (strona.zadania.isEmpty) {
      return Center(child: Text(context.l10n.zadaniaPusto));
    }
    return ListView(
      children: [
        for (final zadanie in strona.zadania)
          WierszZadania(
            key: ValueKey(zadanie.id),
            projektId: projektId,
            zadanie: zadanie,
            mozeEdytowac: mozeEdytowac,
          ),
        if (strona.nastepna != null) PrzyciskWiecej(projektId: projektId),
      ],
    );
  }
}

class WierszZadania extends ConsumerWidget {
  const WierszZadania({
    super.key,
    required this.projektId,
    required this.zadanie,
    required this.mozeEdytowac,
  });

  final int projektId;
  final Task zadanie;
  final bool mozeEdytowac;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    ZadaniaProjektu notifier() =>
        ref.read(zadaniaProjektuProvider(projektId).notifier);
    return CheckboxListTile(
      controlAffinity: ListTileControlAffinity.leading,
      value: zadanie.done,
      title: Text(zadanie.title),
      // Bez prawa edycji: pole wyłączone (null), przycisku usuwania brak.
      onChanged: mozeEdytowac
          ? (_) => zapisz(context, () => notifier().przelacz(zadanie))
          : null,
      secondary: mozeEdytowac
          ? IconButton(
              tooltip: context.l10n.zadaniaUsun,
              icon: const Icon(Icons.delete_outline),
              onPressed: () => zapisz(context, () => notifier().usun(zadanie)),
            )
          : null,
    );
  }
}

/// Następna strona listy. Na czas pobierania przycisk jest wyłączony.
class PrzyciskWiecej extends ConsumerStatefulWidget {
  const PrzyciskWiecej({super.key, required this.projektId});

  final int projektId;

  @override
  ConsumerState<PrzyciskWiecej> createState() => _PrzyciskWiecejState();
}

class _PrzyciskWiecejState extends ConsumerState<PrzyciskWiecej> {
  var _trwa = false;

  Future<void> _wczytaj() async {
    setState(() => _trwa = true);
    await zapisz(
      context,
      () => ref
          .read(zadaniaProjektuProvider(widget.projektId).notifier)
          .wczytajWiecej(),
    );
    if (mounted) setState(() => _trwa = false);
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Center(
        child: OutlinedButton(
          onPressed: _trwa ? null : _wczytaj,
          child: Text(context.l10n.zadaniaWiecej),
        ),
      ),
    );
  }
}

/// Pole nowego zadania. Na czas zapisu przycisk jest wyłączony.
class PoleNowegoZadania extends ConsumerStatefulWidget {
  const PoleNowegoZadania({super.key, required this.projektId});

  final int projektId;

  @override
  ConsumerState<PoleNowegoZadania> createState() => _PoleNowegoZadaniaState();
}

class _PoleNowegoZadaniaState extends ConsumerState<PoleNowegoZadania> {
  final _kontroler = TextEditingController();
  var _trwa = false;
  var _tytulOdrzucony = false;

  /// Klucz bieżącej próby dodania. Zostaje, dopóki zadanie nie powstanie
  /// albo tytuł się nie zmieni: ponowne „Dodaj” po błędzie sieci wysyła
  /// ten sam klucz, więc serwer nie utworzy drugiego zadania.
  String? _klucz;

  @override
  void dispose() {
    _kontroler.dispose();
    super.dispose();
  }

  void _zmienionyTytul(String _) {
    _klucz = null; // inna treść to inna operacja: ten sam klucz dałby 422
    if (_tytulOdrzucony) setState(() => _tytulOdrzucony = false);
  }

  Future<void> _dodaj() async {
    final tytul = _kontroler.text.trim();
    if (tytul.isEmpty || _trwa) return;
    final klucz = _klucz ??= nowyKluczOperacji();
    setState(() => _trwa = true);
    try {
      await ref
          .read(zadaniaProjektuProvider(widget.projektId).notifier)
          .dodaj(tytul, klucz: klucz);
      _klucz = null;
      if (mounted) _kontroler.clear();
    } on NiepoprawneDane catch (blad) {
      if (mounted && blad.pola.contains('title')) {
        setState(() => _tytulOdrzucony = true);
      }
    } on Exception catch (blad) {
      if (mounted) pokazBlad(context, blad);
    } finally {
      if (mounted) setState(() => _trwa = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Expanded(
          child: TextField(
            controller: _kontroler,
            decoration: InputDecoration(
              labelText: context.l10n.zadaniaNowe,
              // Błąd 422 przy polu, którego dotyczy, a nie w SnackBarze.
              errorText: _tytulOdrzucony
                  ? context.l10n.zadaniaTytulNiepoprawny(maxTaskTitleLength)
                  : null,
            ),
            onChanged: _zmienionyTytul,
            onSubmitted: (_) => _dodaj(),
          ),
        ),
        const SizedBox(width: 8),
        FilledButton.icon(
          onPressed: _trwa ? null : _dodaj,
          icon: const Icon(Icons.add),
          label: Text(context.l10n.zadaniaDodaj),
        ),
      ],
    );
  }
}
```

</details>

### Na prawdziwym serwerze

Serwer deweloperski z modułu 6.3 backendu umie udawać zawodną sieć. `CHAOS=drop=1` każe mu wykonać każde zapytanie, a potem zamknąć połączenie bez odpowiedzi. Zaloguj się w aplikacji jako Ala, otwórz Dom i dodaj jedno zadanie, np. „Kupić mleko”. To pierwsze zadanie jest potrzebne w przeglądarce: zapytanie wstępne CORS (`OPTIONS`) też zginęłoby w chaosie, a tak przeglądarka zapamięta jego wynik na 10 minut (`access-control-max-age: 600`) i nie będzie go powtarzać. Teraz zatrzymaj serwer i uruchom go ponownie z chaosem, w katalogu `packages/taskboard_server`:

```console
$ CORS_ORIGINS=http://localhost:5000 CHAOS=drop=1 dart run --enable-vm-service tool/dev.dart
…
CHAOS: drop=1
Serwer (dev) na http://127.0.0.1:8080
```

Wpisz „Wynieść śmieci” i naciśnij Enter. Po chwili:

![Ekran „Dom” z tekstem „Wynieść śmieci” nadal w polu nowego zadania, na liście sześć zadań bez „Wynieść śmieci”, na dole komunikat „Nie udało się połączyć z serwerem”](img/m2_4_zgubiona_odpowiedz.png)

Z punktu widzenia aplikacji zadanie nie powstało. Log serwera mówi co innego:

```
… request method=POST path=/api/projects/1/tasks status=201 ms=26.516 …
… request method=POST path=/api/projects/1/tasks status=201 ms=4.58 …
… request method=POST path=/api/projects/1/tasks status=201 ms=3.152 …
```

Trzy próby `TaskboardApi`, w odstępach około 200 i 270 ms, każda z odpowiedzią `201`, która nie dotarła. Pierwsza utworzyła zadanie, dwie kolejne dostały odpowiedź zapamiętaną (dlatego trwały kilka milisekund). Zatrzymaj serwer, uruchom go bez `CHAOS` i kliknij „Dodaj” jeszcze raz, bez zmiany tytułu. „Wynieść śmieci” pojawia się na liście, a w terminalu Ali:

```console
[ala] $ dart run taskboard_client tasks 1
1	[x] Mleko  v2
2	[x] Chleb  v2
3	[ ] Umyć okna  v1
4	[x] Zapłacić rachunki  v2
5	[ ] Odebrać paczkę  v1
7	[ ] Kupić mleko  v1
8	[ ] Wynieść śmieci  v1
```

Jedno zadanie po czterech zapytaniach `POST`. Czwarte, po kliknięciu, poszło z kluczem zapamiętanym w formularzu i dostało od serwera zapamiętaną odpowiedź z zadaniem nr 8.

## 4. Walidacja: `422` przy polu

Serwer sprawdza dane tymi samymi funkcjami co klient (`validateNewTask` w pakiecie wspólnym): tytuł zadania musi mieć od 1 do 200 znaków. Za długi tytuł kończy się odpowiedzią `422` z typem `validation` i listą `errors`, w której każdy błąd ma nazwę pola (`title`).

Komunikat o błędzie pola powinien stać przy tym polu, a nie w SnackBarze, który za chwilę zniknie. Ekran nie powinien przy tym znać kodu `422`: repozytorium zamienia go na wyjątek domeny `NiepoprawneDane` z nazwami pól, tak jak `409` zamienia na `KonfliktWersji`. Zmiany w `lib/dane/repozytoria_api.dart` (razem z sekcją 7):

```diff
   Future<Task> pobierzZadanie(int id) => _api.getTask(id);
 
   @override
-  Future<Task> dodaj(int projektId, String tytul) =>
-      _api.createTask(projektId, NewTask(title: tytul));
+  Future<Task> dodaj(int projektId, String tytul, {String? klucz}) async {
+    try {
+      return await _api.createTask(
+        projektId,
+        NewTask(title: tytul),
+        idempotencyKey: klucz,
+      );
+    } on ApiException catch (e) {
+      if (e.status == 422) {
+        throw NiepoprawneDane({
+          for (final blad in e.problem.errors) blad.field,
+        });
+      }
+      rethrow;
+    }
+  }
 
   @override
   Future<Task> ustawZrobione(Task zadanie, {required bool zrobione}) async {
 …
   }
 
   @override
-  Future<void> usun(int id) => _api.deleteTask(id);
+  Future<void> usun(int id) async {
+    try {
+      await _api.deleteTask(id);
+    } on ApiException catch (e) {
+      // Zadania już nie ma (ktoś je usunął): cel osiągnięty.
+      if (e.status != 404) rethrow;
+    }
+  }
 }
 
 @Riverpod(keepAlive: true)
```

<details><summary>Pełny plik po zmianach: <code>lib/dane/repozytoria_api.dart</code> (82 linie)</summary>

```dart
// plik: lib/dane/repozytoria_api.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../domena/repozytoria.dart';
import 'api.dart';

part 'repozytoria_api.g.dart';

/// Projekty przez REST.
class RepozytoriumProjektowApi implements RepozytoriumProjektow {
  RepozytoriumProjektowApi(this._api);

  final TaskboardApi _api;

  @override
  Future<List<Project>> pobierzProjekty() => _api.listProjects();
}

/// Zadania przez REST. Tłumaczy odpowiedzi HTTP na język domeny.
class RepozytoriumZadanApi implements RepozytoriumZadan {
  RepozytoriumZadanApi(this._api);

  final TaskboardApi _api;

  @override
  Future<StronaZadan> pobierzStrone(int projektId, {String? kursor}) async {
    final strona = await _api.listTasks(projektId, cursor: kursor);
    return (zadania: strona.items, nastepna: strona.nextCursor);
  }

  @override
  Future<Task> pobierzZadanie(int id) => _api.getTask(id);

  @override
  Future<Task> dodaj(int projektId, String tytul, {String? klucz}) async {
    try {
      return await _api.createTask(
        projektId,
        NewTask(title: tytul),
        idempotencyKey: klucz,
      );
    } on ApiException catch (e) {
      if (e.status == 422) {
        throw NiepoprawneDane({
          for (final blad in e.problem.errors) blad.field,
        });
      }
      rethrow;
    }
  }

  @override
  Future<Task> ustawZrobione(Task zadanie, {required bool zrobione}) async {
    try {
      return await _api.updateTask(
        zadanie.id,
        TaskPatch(done: zrobione, version: zadanie.version),
      );
    } on ApiException catch (e) {
      if (e.status == 409) throw KonfliktWersji(zadanie.id);
      rethrow;
    }
  }

  @override
  Future<void> usun(int id) async {
    try {
      await _api.deleteTask(id);
    } on ApiException catch (e) {
      // Zadania już nie ma (ktoś je usunął): cel osiągnięty.
      if (e.status != 404) rethrow;
    }
  }
}

@Riverpod(keepAlive: true)
RepozytoriumProjektow repozytoriumProjektow(Ref ref) =>
    RepozytoriumProjektowApi(ref.watch(apiProvider));

@Riverpod(keepAlive: true)
RepozytoriumZadan repozytoriumZadan(Ref ref) =>
    RepozytoriumZadanApi(ref.watch(apiProvider));
```

</details>

Formularz łapie `NiepoprawneDane` i, gdy na liście pól jest `title`, ustawia `_tytulOdrzucony`. Pole pokazuje wtedy `errorText` z ARB, z limitem ze stałej `maxTaskTitleLength` pakietu wspólnego, a nie z komunikatu serwera. Stałą udostępnia `domena/model.dart`. Zmień `lib/domena/model.dart`:

```diff
 library;
 
 export 'package:taskboard_shared/taskboard_shared.dart'
-    show ApiException, Problem, Project, ProjectRole, Task;
+    show ApiException, Problem, Project, ProjectRole, Task, maxTaskTitleLength;
```

<details><summary>Pełny plik po zmianach: <code>lib/domena/model.dart</code> (7 linii)</summary>

```dart
// plik: lib/domena/model.dart
/// Modele wspólne z serwerem. Reszta aplikacji bierze je stąd, a nie wprost
/// z taskboard_shared: ten plik decyduje, co z pakietu wspólnego widać.
/// Bez `Page`, bo Flutter ma własną klasę o tej nazwie.
library;

export 'package:taskboard_shared/taskboard_shared.dart'
    show ApiException, Problem, Project, ProjectRole, Task, maxTaskTitleLength;
```

</details>

Komunikat znika przy pierwszej zmianie tekstu (`_zmienionyTytul`). Na prawdziwym serwerze, z tytułem złożonym z siedmiu powtórzeń „Zadanie z bardzo długim tytułem.” (231 znaków):

![Ekran „Dom”: pole nowego zadania z długim tytułem, etykieta i linia w kolorze błędu, pod polem „Tytuł musi mieć od 1 do 200 znaków”](img/m2_4_tytul_422.png)

Czy aplikacja nie powinna sprawdzić długości sama, zanim cokolwiek wyśle? Może, i `validateNewTask` z pakietu wspólnego by to umiała. Ale serwer i tak musi sprawdzać (aplikacja mogła być starsza niż jego reguły), więc obsługa `422` przy polu jest potrzebna w każdym przypadku. Sprawdzanie po stronie klienta to wygoda, która może dojść później, a nie zamiennik.

## 5. Za stara wersja: `426` w jednym miejscu

Serwer z ustawionym `MIN_APP_VERSION` odrzuca zapytania od starszych aplikacji: każde zapytanie z nagłówkiem `x-app-version` niższym od minimum dostaje `426` z typem `upgrade-required` (moduł 6.1 backendu). Wyjątkiem są `/health` i `/api/info`, które odpowiadają zawsze, a `info` podaje wtedy `minAppVersion`.

Ta sytuacja różni się od pozostałych tym, że nie dotyczy jednego ekranu ani jednej akcji. Nic w aplikacji już nie zadziała, a pomóc może tylko instalacja nowej wersji. Zamiast pilnować `426` w każdym miejscu, które pokazuje błędy, aplikacja wykrywa go tam, gdzie przechodzi każde zapytanie: w kliencie HTTP.

`KlientSprawdzajacyWersje` dziedziczy po `http.BaseClient` i przekazuje każde zapytanie do prawdziwego klienta. Gdy odpowiedź ma status `426`, woła funkcję `przyOdrzuceniu`, a odpowiedź oddaje bez zmian, więc `TaskboardApi` dalej rzuca `ApiException`. Notifier `WymaganaAktualizacja` to jedna flaga, która raz ustawiona już się nie zmienia. Utwórz `lib/dane/wersja.dart`:

```dart
// plik: lib/dane/wersja.dart
import 'package:http/http.dart' as http;
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'wersja.g.dart';

/// Czy serwer odrzucił tę wersję aplikacji (426). Raz ustawione zostaje
/// do końca działania: pomoże tylko nowsza wersja.
@Riverpod(keepAlive: true)
class WymaganaAktualizacja extends _$WymaganaAktualizacja {
  @override
  bool build() => false;

  void zglos() => state = true;
}

/// Klient HTTP, który przepuszcza wszystko bez zmian, ale zauważa
/// odpowiedź 426, z któregokolwiek ekranu by przyszła.
class KlientSprawdzajacyWersje extends http.BaseClient {
  KlientSprawdzajacyWersje(this._wewnetrzny, {required this.przyOdrzuceniu});

  final http.Client _wewnetrzny;
  final void Function() przyOdrzuceniu;

  @override
  Future<http.StreamedResponse> send(http.BaseRequest zapytanie) async {
    final odpowiedz = await _wewnetrzny.send(zapytanie);
    if (odpowiedz.statusCode == 426) przyOdrzuceniu();
    return odpowiedz;
  }
}
```

`apiProvider` owija klienta z połączenia. Funkcja `przyOdrzuceniu` czyta notifier przez `ref.read` w chwili wywołania, czyli przy odpowiedzi, a nie przy budowaniu providera. `InfoSerwera` dostaje pole `minimalnaWersja`. Zmień `lib/dane/api.dart`:

```diff
 import 'konfiguracja.dart';
 import 'polaczenie.dart';
 import 'tokeny.dart';
+import 'wersja.dart';
 
 part 'api.g.dart';
 
 …
   final konfiguracja = ref.watch(konfiguracjaProvider);
   return TaskboardApi(
     konfiguracja.adresSerwera,
-    client: ref.watch(polaczenieProvider).klient,
+    client: KlientSprawdzajacyWersje(
+      ref.watch(polaczenieProvider).klient,
+      przyOdrzuceniu: () =>
+          ref.read(wymaganaAktualizacjaProvider.notifier).zglos(),
+    ),
     appVersion: konfiguracja.wersjaAplikacji,
     tokens: ref.watch(magazynTokenowProvider),
   );
 …
 Duration? bezPonawiania(int proba, Object blad) => null;
 
 /// Odpowiedź GET /api/info.
-typedef InfoSerwera = ({int wersjaApi, DateTime czasSerwera});
+typedef InfoSerwera = ({
+  int wersjaApi,
+  DateTime czasSerwera,
+  String? minimalnaWersja,
+});
 
 /// Dowód połączenia: publiczny endpoint, działa bez logowania.
 @riverpod
 …
   return (
     wersjaApi: info['apiVersion'] as int,
     czasSerwera: dateFromJson(info['serverTime']),
+    // Tylko gdy serwer ma ustawione MIN_APP_VERSION.
+    minimalnaWersja: info['minAppVersion'] as String?,
   );
 }
```

<details><summary>Pełny plik po zmianach: <code>lib/dane/api.dart</code> (50 linii)</summary>

```dart
// plik: lib/dane/api.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'konfiguracja.dart';
import 'polaczenie.dart';
import 'tokeny.dart';
import 'wersja.dart';

part 'api.g.dart';

/// Klient API z pakietu wspólnego. Odświeża tokeny po 401 i ponawia
/// żądania, które bezpiecznie powtórzyć. Tokeny trzyma w magazynie
/// trwałym (moduł 2.3).
@Riverpod(keepAlive: true)
TaskboardApi api(Ref ref) {
  final konfiguracja = ref.watch(konfiguracjaProvider);
  return TaskboardApi(
    konfiguracja.adresSerwera,
    client: KlientSprawdzajacyWersje(
      ref.watch(polaczenieProvider).klient,
      przyOdrzuceniu: () =>
          ref.read(wymaganaAktualizacjaProvider.notifier).zglos(),
    ),
    appVersion: konfiguracja.wersjaAplikacji,
    tokens: ref.watch(magazynTokenowProvider),
  );
}

/// Strategia ponawiania dla ProviderScope: Riverpod nie ponawia niczego.
/// Błędy sieci ponawia już TaskboardApi, a błędów 4xx ponawiać nie warto.
Duration? bezPonawiania(int proba, Object blad) => null;

/// Odpowiedź GET /api/info.
typedef InfoSerwera = ({
  int wersjaApi,
  DateTime czasSerwera,
  String? minimalnaWersja,
});

/// Dowód połączenia: publiczny endpoint, działa bez logowania.
@riverpod
Future<InfoSerwera> infoSerwera(Ref ref) async {
  final info = await ref.watch(apiProvider).info();
  return (
    wersjaApi: info['apiVersion'] as int,
    czasSerwera: dateFromJson(info['serverTime']),
    // Tylko gdy serwer ma ustawione MIN_APP_VERSION.
    minimalnaWersja: info['minAppVersion'] as String?,
  );
}
```

</details>

Router dostaje drugie źródło zmian. Most jest taki sam jak dla sesji: `ValueNotifier` i `ref.listen`, a `Listenable.merge` łączy oba w jeden `refreshListenable`. `przekierowanie` przyjmuje nowy parametr `wymaganaAktualizacja`, który wygrywa ze wszystkim: każdy adres prowadzi wtedy na `/aktualizacja`, także logowanie, bo i ono dostałoby `426`. Parametr ma wartość domyślną, więc testy z modułu 2.3 działają bez zmian. Zmień `lib/ui/nawigacja/trasy.dart`:

```diff
 import 'package:go_router/go_router.dart';
 import 'package:riverpod_annotation/riverpod_annotation.dart';
 
+import '../../dane/wersja.dart';
 import '../../sesja/sesja.dart';
 import '../logowanie/ekran_logowania.dart';
 import '../projekty/ekran_projektow.dart';
 …
     (_, stan) => sesja.value = stan,
     fireImmediately: true,
   );
+  // Tak samo dla odrzuconej wersji aplikacji (moduł 2.4).
+  final aktualizacja = ValueNotifier(false);
+  ref.listen(
+    wymaganaAktualizacjaProvider,
+    (_, wymagana) => aktualizacja.value = wymagana,
+    fireImmediately: true,
+  );
   final router = GoRouter(
-    refreshListenable: sesja,
-    redirect: (context, state) => przekierowanie(sesja.value, state.uri),
+    refreshListenable: Listenable.merge([sesja, aktualizacja]),
+    redirect: (context, state) => przekierowanie(
+      sesja.value,
+      state.uri,
+      wymaganaAktualizacja: aktualizacja.value,
+    ),
     routes: [
       GoRoute(path: '/', redirect: (_, _) => '/projekty'),
       GoRoute(path: '/start', builder: (_, _) => const EkranStartu()),
+      GoRoute(
+        path: '/aktualizacja',
+        builder: (_, _) => const EkranAktualizacji(),
+      ),
       GoRoute(
         path: '/logowanie',
         builder: (_, _) => const EkranLogowania(),
 …
   ref.onDispose(() {
     router.dispose();
     sesja.dispose();
+    aktualizacja.dispose();
   });
   return router;
 }
 
 /// Dokąd przekierować przy danym stanie sesji; null: zostań pod [adres].
-String? przekierowanie(AsyncValue<StanSesji> sesja, Uri adres) {
+/// Odrzucona wersja aplikacji ([wymaganaAktualizacja]) wygrywa ze wszystkim.
+String? przekierowanie(
+  AsyncValue<StanSesji> sesja,
+  Uri adres, {
+  bool wymaganaAktualizacja = false,
+}) {
   final sciezka = adres.path;
+  if (wymaganaAktualizacja) {
+    return sciezka == '/aktualizacja' ? null : '/aktualizacja';
+  }
   final wejscie = sciezka == '/start' || sciezka.startsWith('/logowanie');
   // Dokąd użytkownik chciał trafić: zapamiętane w ?dalej= albo tutaj.
   final dalej = adres.queryParameters['dalej'] ?? (wejscie ? null : '$adres');
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/nawigacja/trasy.dart</code> (110 linii)</summary>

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

`EkranAktualizacji` pokazuje wersję aplikacji z konfiguracji i, jeśli serwer ją podał, wymaganą wersję z `infoSerweraProvider`. Nie ma paska z przyciskiem powrotu, bo nie ma dokąd wracać. Zmień `lib/ui/nawigacja/ekrany.dart`:

```diff
+import 'package:flutter_riverpod/flutter_riverpod.dart';
 import 'package:go_router/go_router.dart';
 import 'package:material_ui/material_ui.dart';
 
+import '../../dane/api.dart';
+import '../../dane/konfiguracja.dart';
 import '../../wspolne/rama.dart';
 
 /// Pierwszy ekran, dopóki sesja wczytuje się z magazynu.
 …
     );
   }
 }
+
+/// Serwer odrzucił tę wersję aplikacji (426). Wyjścia nie ma: tylko
+/// nowsza wersja. Wymaganą wersję podaje publiczny GET /api/info.
+class EkranAktualizacji extends ConsumerWidget {
+  const EkranAktualizacji({super.key});
+
+  @override
+  Widget build(BuildContext context, WidgetRef ref) {
+    final motyw = Theme.of(context);
+    final twoja = ref.watch(konfiguracjaProvider).wersjaAplikacji;
+    final wymagana = ref.watch(infoSerweraProvider).value?.minimalnaWersja;
+    return Scaffold(
+      body: Center(
+        child: ConstrainedBox(
+          constraints: const BoxConstraints(maxWidth: 480),
+          child: Column(
+            mainAxisSize: MainAxisSize.min,
+            children: [
+              Icon(
+                Icons.system_update,
+                size: 48,
+                color: motyw.colorScheme.error,
+              ),
+              const SizedBox(height: 16),
+              Text(
+                context.l10n.aktualizacjaTytul,
+                style: motyw.textTheme.titleLarge,
+              ),
+              const SizedBox(height: 8),
+              Text(context.l10n.aktualizacjaTresc, textAlign: TextAlign.center),
+              const SizedBox(height: 16),
+              Text(context.l10n.aktualizacjaTwojaWersja(twoja)),
+              if (wymagana != null)
+                Text(context.l10n.aktualizacjaWymaganaWersja(wymagana)),
+            ],
+          ),
+        ),
+      ),
+    );
+  }
+}
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/nawigacja/ekrany.dart</code> (85 linii)</summary>

```dart
// plik: lib/ui/nawigacja/ekrany.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../../dane/api.dart';
import '../../dane/konfiguracja.dart';
import '../../wspolne/rama.dart';

/// Pierwszy ekran, dopóki sesja wczytuje się z magazynu.
class EkranStartu extends StatelessWidget {
  const EkranStartu({super.key});

  @override
  Widget build(BuildContext context) {
    return const Scaffold(body: Center(child: CircularProgressIndicator()));
  }
}

/// Adres, który nie pasuje do żadnej trasy (errorBuilder routera).
class EkranNieZnaleziono extends StatelessWidget {
  const EkranNieZnaleziono({super.key, required this.adres});

  final Uri adres;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.nawigacjaNieZnalezionoTytul)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(context.l10n.nawigacjaNieZnalezionoTresc('$adres')),
            const SizedBox(height: 16),
            FilledButton.tonal(
              onPressed: () => context.go('/projekty'),
              child: Text(context.l10n.nawigacjaDoProjektow),
            ),
          ],
        ),
      ),
    );
  }
}

/// Serwer odrzucił tę wersję aplikacji (426). Wyjścia nie ma: tylko
/// nowsza wersja. Wymaganą wersję podaje publiczny GET /api/info.
class EkranAktualizacji extends ConsumerWidget {
  const EkranAktualizacji({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final motyw = Theme.of(context);
    final twoja = ref.watch(konfiguracjaProvider).wersjaAplikacji;
    final wymagana = ref.watch(infoSerweraProvider).value?.minimalnaWersja;
    return Scaffold(
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 480),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(
                Icons.system_update,
                size: 48,
                color: motyw.colorScheme.error,
              ),
              const SizedBox(height: 16),
              Text(
                context.l10n.aktualizacjaTytul,
                style: motyw.textTheme.titleLarge,
              ),
              const SizedBox(height: 8),
              Text(context.l10n.aktualizacjaTresc, textAlign: TextAlign.center),
              const SizedBox(height: 16),
              Text(context.l10n.aktualizacjaTwojaWersja(twoja)),
              if (wymagana != null)
                Text(context.l10n.aktualizacjaWymaganaWersja(wymagana)),
            ],
          ),
        ),
      ),
    );
  }
}
```

</details>

Uruchom serwer z `MIN_APP_VERSION=0.2.0` (aplikacja ma wersję `0.1.0`) i kliknij „Odśwież” na ekranie zadań:

![Ekran bez paska: ikona aktualizacji, „Potrzebna nowsza wersja”, „Serwer nie obsługuje już tej wersji aplikacji. Zainstaluj nowszą, żeby dalej pracować.”, „Twoja wersja: 0.1.0”, „Wymagana co najmniej: 0.2.0”](img/m2_4_aktualizacja.png)

> **Na desktopie:** ekran mógłby mieć przycisk prowadzący do strony z nową wersją. W przeglądarce wystarczy zwykle przeładować stronę, bo serwer plików oddaje najnowszą wersję aplikacji (o ile przeglądarka nie trzyma starej w pamięci podręcznej).

## 6. `429`: za dużo prób

Serwer ogranicza liczbę zapytań z jednego adresu IP (`RATE_LIMIT`, domyślnie 300 na minutę) i liczbę nieudanych logowań: po pięciu kolejne wymagają odczekania 1 s, 2 s, 4 s i tak dalej (moduł 4.2 backendu). Sześć złych haseł pod rząd:

```console
$ curl -i -X POST http://localhost:8080/api/auth/login -H 'content-type: application/json' -d '{"email":"ala@example.com","password":"złe hasło 12345"}'
HTTP/1.1 401 Unauthorized
…
(jeszcze cztery razy to samo)
…
HTTP/1.1 429 Status 429
retry-after: 1
…
{"type":"about:blank","title":"Too Many Requests","status":429,"detail":"Za dużo nieudanych prób logowania","requestId":"7337370eb44848cb3da98ee60be88f9c"}
```

Ekran logowania sam obsługuje tylko `401`, resztę oddaje `opisBledu`, więc po szóstej próbie pokaże „Za dużo prób. Odczekaj chwilę i spróbuj ponownie.” (test `429 przy logowaniu`). `429` nie jest ponawiany automatycznie: `TaskboardApi` ponawia tylko `503`, a natychmiastowe ponowienie i tak dostałoby kolejne `429`.

Nagłówek `retry-after` mówi, ile sekund czekać, i serwer wystawia go nawet przez CORS. Aplikacja go jednak nie zobaczy: `ApiException` niesie tylko treść odpowiedzi (`Problem`), bez nagłówków. Dlatego komunikat mówi „chwilę”, a nie „1 s”. Gdyby to było ważne, `KlientSprawdzajacyWersje` z sekcji 5 pokazuje drogę: klient HTTP widzi każdą odpowiedź razem z nagłówkami.

## 7. `404` przy usuwaniu to sukces

[Moduł 2.2](02-klient-rest.md) zostawił w ćwiczeniu 3 zadanie usunięte na innym urządzeniu: kosz przy nim kończył się komunikatem z kodem `404`, a zadanie zostawało na liście. Celem usuwania jest „tego zadania ma nie być” i ten cel jest osiągnięty, niezależnie od tego, kto go osiągnął. To samo dotyczy ponowienia: `TaskboardApi` ponawia `DELETE` po błędzie sieci, a gdy pierwsza próba usunęła zadanie, a odpowiedź zginęła, druga dostanie `404`.

Repozytorium łapie więc `ApiException` ze statusem `404` w `usun` i kończy się normalnie, a notifier usuwa zadanie ze stanu (zmiana jest w diffie `repozytoria_api.dart` w sekcji 4). Decyzja należy do repozytorium, bo tylko warstwa danych wie, że „nie ma” to w HTTP `404`. Test z ćwiczenia 3 modułu 2.2 w `test/ui/cwiczenia_test.dart` sprawdza teraz nowe zachowanie:

```dart nocheck
    // Od modułu 2.4: 404 przy usuwaniu to sukces, zadanie znika z listy.
    expect(find.byType(SnackBar), findsNothing);
    expect(find.text('Mleko'), findsNothing);
```

## 8. Teksty

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "bladNiepoprawneDane": "Serwer odrzucił wpisane dane",
  "@bladNiepoprawneDane": {"description": "Błąd 422 bez pola formularza, przy którym można go pokazać (moduł 2.4)"},
  "bladZaStaraWersja": "Ta wersja aplikacji nie jest już obsługiwana",
  "@bladZaStaraWersja": {"description": "Błąd 426 (moduł 2.4)"},
  "bladBrakUprawnien": "Nie masz uprawnień do tej operacji",
  "@bladBrakUprawnien": {"description": "Błąd 403 (moduł 2.4)"},
  "bladNieZnaleziono": "Tego już nie ma na serwerze",
  "@bladNieZnaleziono": {"description": "Błąd 404 (moduł 2.4)"},
  "bladZaDuzoZapytan": "Za dużo prób. Odczekaj chwilę i spróbuj ponownie.",
  "@bladZaDuzoZapytan": {"description": "Błąd 429 (moduł 2.4)"},
  "bladSerwera": "Serwer ma kłopoty. Spróbuj ponownie później.",
  "@bladSerwera": {"description": "Błąd 5xx (moduł 2.4)"},
  "zadaniaTytulNiepoprawny": "Tytuł musi mieć od 1 do {max} znaków",
  "@zadaniaTytulNiepoprawny": {"description": "Serwer odrzucił tytuł zadania (422, moduł 2.4)", "placeholders": {"max": {"type": "int"}}},
  "aktualizacjaTytul": "Potrzebna nowsza wersja",
  "@aktualizacjaTytul": {"description": "Tytuł ekranu po odpowiedzi 426 (moduł 2.4)"},
  "aktualizacjaTresc": "Serwer nie obsługuje już tej wersji aplikacji. Zainstaluj nowszą, żeby dalej pracować.",
  "@aktualizacjaTresc": {"description": "Treść ekranu po odpowiedzi 426 (moduł 2.4)"},
  "aktualizacjaTwojaWersja": "Twoja wersja: {wersja}",
  "@aktualizacjaTwojaWersja": {"description": "Wersja tej aplikacji (moduł 2.4)", "placeholders": {"wersja": {"type": "String"}}},
  "aktualizacjaWymaganaWersja": "Wymagana co najmniej: {wersja}",
  "@aktualizacjaWymaganaWersja": {"description": "MIN_APP_VERSION serwera z GET /api/info (moduł 2.4)", "placeholders": {"wersja": {"type": "String"}}}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "bladNiepoprawneDane": "The server rejected the data you entered",
  "bladZaStaraWersja": "This version of the app is no longer supported",
  "bladBrakUprawnien": "You are not allowed to do this",
  "bladNieZnaleziono": "This no longer exists on the server",
  "bladZaDuzoZapytan": "Too many attempts. Wait a moment and try again.",
  "bladSerwera": "The server is having trouble. Try again later.",
  "zadaniaTytulNiepoprawny": "The title must be 1 to {max} characters long",
  "aktualizacjaTytul": "A newer version is required",
  "aktualizacjaTresc": "The server no longer supports this version of the app. Install a newer one to keep working.",
  "aktualizacjaTwojaWersja": "Your version: {wersja}",
  "aktualizacjaWymaganaWersja": "Required at least: {wersja}"
```

Po zapisaniu: `flutter gen-l10n` i `dart run build_runner build` (nowy provider `wymaganaAktualizacjaProvider`).

## 9. Testy

Atrapa serwera uczy się nowych zachowań. `odpowiedzProblem` z `test/pomocnicze.dart` dostaje typ i błędy pól, tak jak prawdziwe odpowiedzi `422` i `426`:

```diff
   headers: {'content-type': 'application/json; charset=utf-8'},
 );
 
-/// Błąd w formacie Problem Details, jak z prawdziwego serwera.
-http.Response odpowiedzProblem(int status, String tytul) => http.Response(
-  jsonEncode({'type': 'about:blank', 'title': tytul, 'status': status}),
+/// Błąd w formacie Problem Details, jak z prawdziwego serwera. [bledy]:
+/// pola z błędami walidacji (422), np. `{'title': 'nie może być puste'}`.
+http.Response odpowiedzProblem(
+  int status,
+  String tytul, {
+  String typ = 'about:blank',
+  Map<String, String> bledy = const {},
+}) => http.Response(
+  jsonEncode({
+    'type': typ,
+    'title': tytul,
+    'status': status,
+    'errors': [
+      for (final MapEntry(:key, :value) in bledy.entries)
+        {'field': key, 'message': value},
+    ],
+  }),
   status,
   headers: {'content-type': 'application/problem+json; charset=utf-8'},
 );
```

<details><summary>Pełny plik po zmianach: <code>test/pomocnicze.dart</code> (53 linie)</summary>

```dart
// plik: test/pomocnicze.dart
import 'dart:convert';

import 'package:flutter_riverpod/misc.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/polaczenie.dart';
import 'package:tablica/l10n/app_localizations.dart';
import 'package:tablica/wspolne/motyw.dart';

/// Nadpisanie połączenia: zamiast sieci MockClient z funkcją [obsluga].
Override polaczenieTestowe(MockClientHandler obsluga) =>
    polaczenieProvider.overrideWithValue((
      klient: MockClient(obsluga),
      otworzKanal: (_) => throw UnimplementedError('kanał na żywo: 2.6'),
    ));

/// Odpowiedź JSON jak z prawdziwego serwera: z charset, bo bez niego
/// http.Response koduje treść jako Latin-1 (moduł 9.2 backendu).
http.Response odpowiedzJson(Object? tresc, [int status = 200]) => http.Response(
  jsonEncode(tresc),
  status,
  headers: {'content-type': 'application/json; charset=utf-8'},
);

/// Błąd w formacie Problem Details, jak z prawdziwego serwera. [bledy]:
/// pola z błędami walidacji (422), np. `{'title': 'nie może być puste'}`.
http.Response odpowiedzProblem(
  int status,
  String tytul, {
  String typ = 'about:blank',
  Map<String, String> bledy = const {},
}) => http.Response(
  jsonEncode({
    'type': typ,
    'title': tytul,
    'status': status,
    'errors': [
      for (final MapEntry(:key, :value) in bledy.entries)
        {'field': key, 'message': value},
    ],
  }),
  status,
  headers: {'content-type': 'application/problem+json; charset=utf-8'},
);

/// Pojedynczy ekran w MaterialApp z tłumaczeniami i motywem aplikacji.
Widget ramaTestu(Widget ekran) => MaterialApp(
  theme: motyw(Brightness.light),
  localizationsDelegates: AppLocalizations.localizationsDelegates,
  supportedLocales: AppLocalizations.supportedLocales,
  home: ekran,
);
```

</details>

W atrapie dochodzą cztery przełączniki i obsługa kluczy:

- `gubOdpowiedzi`: ile kolejnych odpowiedzi na utworzenie zadania ma zginąć. Atrapa wykonuje wtedy operację, ale zamiast odpowiedzi rzuca `http.ClientException`, tak jak klient HTTP przy zerwanym połączeniu. `MockClient` przekazuje ten wyjątek do `TaskboardApi`, który ponawia zapytanie.
- `_idempotentnie`: ten sam klucz i ta sama treść to zapamiętana odpowiedź, inna treść to `422`, jak na serwerze.
- `odrzucWersje`: `426` na wszystko poza `GET /api/info`, które podaje `minAppVersion`.
- `ograniczLogowanie`: `429` przy logowaniu.

Tytuł dłuższy niż `maxTaskTitleLength` kończy się `422` z błędem pola `title`. Zmień `test/atrapa_serwera.dart`:

```diff
   /// Sesję zakończono na innym urządzeniu: odświeżenie też się nie uda.
   void zakonczSesje() => _token = _odswiezajacy = null;
 
+  /// Ile kolejnych odpowiedzi na utworzenie zadania „zginie w sieci”:
+  /// serwer wykonuje operację, a klient dostaje błąd połączenia.
+  var gubOdpowiedzi = 0;
+
+  /// Serwer z MIN_APP_VERSION wyższym niż wersja aplikacji: 426.
+  var odrzucWersje = false;
+
+  /// Za dużo nieudanych prób logowania: 429.
+  var ograniczLogowanie = false;
+
+  /// Klucz idempotencji → treść żądania i zapamiętana odpowiedź.
+  final _klucze = <String, (String, http.Response)>{};
+
   void dodajZadanie(String tytul, {bool zrobione = false}) {
     final id = _noweId++;
     zadania[id] = _zadanie(id, tytul, zrobione, 1);
 …
     final metoda = zapytanie.method;
     final sciezka = zapytanie.url.pathSegments;
     zapytania.add('$metoda ${zapytanie.url.path}');
+    if ((metoda, sciezka) case ('GET', ['api', 'info'])) {
+      return odpowiedzJson({
+        'apiVersion': 1,
+        'serverTime': '2026-12-14T12:00:00.000Z',
+        if (odrzucWersje) 'minAppVersion': '0.2.0',
+      });
+    }
+    if (odrzucWersje) {
+      return odpowiedzProblem(426, 'Upgrade Required', typ: 'upgrade-required');
+    }
     if ((metoda, sciezka) case ('POST', ['api', 'auth', 'login'])) {
+      if (ograniczLogowanie) return odpowiedzProblem(429, 'Too Many Requests');
       final dane = jsonDecode(zapytanie.body) as Map;
       return dane['password'] == haslo
           ? _noweTokeny()
 …
       ('GET', ['api', 'projects', '1', 'tasks']) => _strona(
         int.tryParse(zapytanie.url.queryParameters['cursor'] ?? '') ?? 0,
       ),
-      ('POST', ['api', 'projects', '1', 'tasks']) => _utworz(zapytanie),
+      ('POST', ['api', 'projects', '1', 'tasks']) => _idempotentnie(zapytanie),
       ('GET', ['api', 'tasks', final id]) => odpowiedzJson(
         zadania[int.parse(id)]!.toJson(),
       ),
 …
     });
   }
 
+  /// Jak prawdziwy serwer: ten sam klucz i ta sama treść to zapamiętana
+  /// odpowiedź, bez ponownego wykonania; inna treść to 422.
+  http.Response _idempotentnie(http.Request zapytanie) {
+    final klucz = zapytanie.headers['idempotency-key'];
+    final zapamietane = klucz == null ? null : _klucze[klucz];
+    final http.Response odpowiedz;
+    if (zapamietane case (final tresc, final stara)) {
+      if (tresc != zapytanie.body) {
+        return odpowiedzProblem(
+          422,
+          'Unprocessable Content',
+          typ: 'validation',
+          bledy: {'Idempotency-Key': 'Klucz użyty już z innym żądaniem'},
+        );
+      }
+      odpowiedz = stara;
+    } else {
+      odpowiedz = _utworz(zapytanie);
+      if (klucz != null) _klucze[klucz] = (zapytanie.body, odpowiedz);
+    }
+    if (gubOdpowiedzi > 0) {
+      gubOdpowiedzi--;
+      throw http.ClientException('Połączenie zerwane, odpowiedź zginęła');
+    }
+    return odpowiedz;
+  }
+
   http.Response _utworz(http.Request zapytanie) {
     final dane = jsonDecode(zapytanie.body) as Map;
+    final tytul = (dane['title'] as String).trim();
+    if (tytul.isEmpty || tytul.length > maxTaskTitleLength) {
+      return odpowiedzProblem(
+        422,
+        'Unprocessable Content',
+        typ: 'validation',
+        bledy: {'title': 'może mieć najwyżej $maxTaskTitleLength znaków'},
+      );
+    }
     dodajZadanie(dane['title'] as String);
     return odpowiedzJson(zadania[_noweId - 1]!.toJson(), 201);
   }
```

<details><summary>Pełny plik po zmianach: <code>test/atrapa_serwera.dart</code> (207 linii)</summary>

```dart
// plik: test/atrapa_serwera.dart
import 'dart:convert';

import 'package:http/http.dart' as http;
import 'package:tablica/domena/model.dart';

import 'pomocnicze.dart';

/// Serwer tablicy w pamięci. Umie tylko to, czego używa aplikacja:
/// logowanie, projekt nr 1 i jego zadania, po dwa na stronie, z wersjami.
class AtrapaSerwera {
  AtrapaSerwera({this.rola = ProjectRole.owner});

  /// Rola zalogowanego użytkownika w projekcie.
  final ProjectRole rola;

  static const haslo = 'dobre hasło 123';
  static const rozmiarStrony = 2;

  final zadania = <int, Task>{};
  var _noweId = 1;

  /// Metoda i ścieżka każdego zapytania, np. `GET /api/projects`.
  final zapytania = <String>[];

  /// Ważne tokeny; null: brak ważnego (wygasł albo sesja się skończyła).
  String? _token;
  String? _odswiezajacy;
  var _numerTokenu = 0;

  /// Minęło 15 minut: token dostępu wygasł, ale odświeżenie się uda.
  void wygasToken() => _token = null;

  /// Sesję zakończono na innym urządzeniu: odświeżenie też się nie uda.
  void zakonczSesje() => _token = _odswiezajacy = null;

  /// Ile kolejnych odpowiedzi na utworzenie zadania „zginie w sieci”:
  /// serwer wykonuje operację, a klient dostaje błąd połączenia.
  var gubOdpowiedzi = 0;

  /// Serwer z MIN_APP_VERSION wyższym niż wersja aplikacji: 426.
  var odrzucWersje = false;

  /// Za dużo nieudanych prób logowania: 429.
  var ograniczLogowanie = false;

  /// Klucz idempotencji → treść żądania i zapamiętana odpowiedź.
  final _klucze = <String, (String, http.Response)>{};

  void dodajZadanie(String tytul, {bool zrobione = false}) {
    final id = _noweId++;
    zadania[id] = _zadanie(id, tytul, zrobione, 1);
  }

  /// Ktoś inny zmienia zadanie: na serwerze powstaje nowa wersja.
  void zmienZadanie(int id, {required bool zrobione}) {
    final z = zadania[id]!;
    zadania[id] = _zadanie(id, z.title, zrobione, z.version + 1);
  }

  Future<http.Response> obsluz(http.Request zapytanie) async {
    final metoda = zapytanie.method;
    final sciezka = zapytanie.url.pathSegments;
    zapytania.add('$metoda ${zapytanie.url.path}');
    if ((metoda, sciezka) case ('GET', ['api', 'info'])) {
      return odpowiedzJson({
        'apiVersion': 1,
        'serverTime': '2026-12-14T12:00:00.000Z',
        if (odrzucWersje) 'minAppVersion': '0.2.0',
      });
    }
    if (odrzucWersje) {
      return odpowiedzProblem(426, 'Upgrade Required', typ: 'upgrade-required');
    }
    if ((metoda, sciezka) case ('POST', ['api', 'auth', 'login'])) {
      if (ograniczLogowanie) return odpowiedzProblem(429, 'Too Many Requests');
      final dane = jsonDecode(zapytanie.body) as Map;
      return dane['password'] == haslo
          ? _noweTokeny()
          : odpowiedzProblem(401, 'Zły e-mail lub hasło');
    }
    if ((metoda, sciezka) case ('POST', ['api', 'auth', 'refresh'])) {
      // Rotacja: każde odświeżenie unieważnia poprzedni token odświeżający.
      final dane = jsonDecode(zapytanie.body) as Map;
      return _odswiezajacy != null && dane['refreshToken'] == _odswiezajacy
          ? _noweTokeny()
          : odpowiedzProblem(401, 'Sesja wygasła');
    }
    if (_token == null ||
        zapytanie.headers['authorization'] != 'Bearer $_token') {
      return odpowiedzProblem(401, 'Unauthorized');
    }
    return switch ((metoda, sciezka)) {
      ('POST', ['api', 'auth', 'logout']) => http.Response('', 204),
      ('GET', ['api', 'projects']) => odpowiedzJson([
        {
          'id': 1,
          'name': 'Dom',
          'createdAt': '2026-12-14T10:00:00.000Z',
          'role': rola.name,
        },
      ]),
      ('GET', ['api', 'projects', '1', 'tasks']) => _strona(
        int.tryParse(zapytanie.url.queryParameters['cursor'] ?? '') ?? 0,
      ),
      ('POST', ['api', 'projects', '1', 'tasks']) => _idempotentnie(zapytanie),
      ('GET', ['api', 'tasks', final id]) => odpowiedzJson(
        zadania[int.parse(id)]!.toJson(),
      ),
      ('PATCH', ['api', 'tasks', final id]) => _zmien(int.parse(id), zapytanie),
      ('DELETE', ['api', 'tasks', final id]) =>
        zadania.remove(int.parse(id)) == null
            ? odpowiedzProblem(404, 'Nie ma zadania')
            : http.Response('', 204),
      _ => odpowiedzProblem(404, 'Nie ma'),
    };
  }

  http.Response _noweTokeny() {
    _numerTokenu++;
    _token = 'token$_numerTokenu';
    _odswiezajacy = 'odswiezajacy$_numerTokenu';
    return odpowiedzJson({
      'tokenType': 'Bearer',
      'accessToken': _token,
      'refreshToken': _odswiezajacy,
      'expiresIn': 900,
    });
  }

  /// Kursor to po prostu id ostatniego zadania poprzedniej strony.
  http.Response _strona(int poId) {
    final dalsze = zadania.values.where((z) => z.id > poId).toList();
    final strona = dalsze.take(rozmiarStrony).toList();
    return odpowiedzJson({
      'items': [for (final z in strona) z.toJson()],
      'nextCursor': dalsze.length > rozmiarStrony ? '${strona.last.id}' : null,
    });
  }

  /// Jak prawdziwy serwer: ten sam klucz i ta sama treść to zapamiętana
  /// odpowiedź, bez ponownego wykonania; inna treść to 422.
  http.Response _idempotentnie(http.Request zapytanie) {
    final klucz = zapytanie.headers['idempotency-key'];
    final zapamietane = klucz == null ? null : _klucze[klucz];
    final http.Response odpowiedz;
    if (zapamietane case (final tresc, final stara)) {
      if (tresc != zapytanie.body) {
        return odpowiedzProblem(
          422,
          'Unprocessable Content',
          typ: 'validation',
          bledy: {'Idempotency-Key': 'Klucz użyty już z innym żądaniem'},
        );
      }
      odpowiedz = stara;
    } else {
      odpowiedz = _utworz(zapytanie);
      if (klucz != null) _klucze[klucz] = (zapytanie.body, odpowiedz);
    }
    if (gubOdpowiedzi > 0) {
      gubOdpowiedzi--;
      throw http.ClientException('Połączenie zerwane, odpowiedź zginęła');
    }
    return odpowiedz;
  }

  http.Response _utworz(http.Request zapytanie) {
    final dane = jsonDecode(zapytanie.body) as Map;
    final tytul = (dane['title'] as String).trim();
    if (tytul.isEmpty || tytul.length > maxTaskTitleLength) {
      return odpowiedzProblem(
        422,
        'Unprocessable Content',
        typ: 'validation',
        bledy: {'title': 'może mieć najwyżej $maxTaskTitleLength znaków'},
      );
    }
    dodajZadanie(dane['title'] as String);
    return odpowiedzJson(zadania[_noweId - 1]!.toJson(), 201);
  }

  http.Response _zmien(int id, http.Request zapytanie) {
    final dane = jsonDecode(zapytanie.body) as Map;
    final z = zadania[id]!;
    if (dane['version'] != z.version) {
      return odpowiedzProblem(409, 'Konflikt wersji');
    }
    final zmienione = _zadanie(
      id,
      z.title,
      dane['done'] as bool,
      z.version + 1,
    );
    zadania[id] = zmienione;
    return odpowiedzJson(zmienione.toJson());
  }

  Task _zadanie(int id, String tytul, bool zrobione, int wersja) => Task(
    id: id,
    projectId: 1,
    title: tytul,
    done: zrobione,
    due: null,
    version: wersja,
    updatedAt: DateTime.utc(2026, 12, 14),
  );
}
```

</details>

`test/ui/bledy_test.dart` sprawdza scenariusze z sekcji 3–6. `TaskboardApi` czeka między próbami przez `Future.delayed`, a w teście widgetu czas płynie tylko wtedy, gdy test go przesuwa. `pumpAndSettle` czeka na koniec animacji, ale nie na same timery, więc funkcja `przeczekajPonowienia` przesuwa zegar kilka razy o 300 ms:

```dart nocheck
/// TaskboardApi czeka między próbami (200 ms, 400 ms): przesuń zegar testu.
Future<void> przeczekajPonowienia(WidgetTester tester) async {
  for (var i = 0; i < 5; i++) {
    await tester.pump(const Duration(milliseconds: 300));
  }
  await tester.pumpAndSettle();
}
```

Najważniejszy test odtwarza scenariusz z serwerem z chaosem: trzy zgubione odpowiedzi, komunikat, drugie kliknięcie i jedno zadanie po czterech zapytaniach. Ostatni test sprawdza, że `opisBledu` daje zdania z ARB, a nie tytuł od serwera:

<details><summary>Pełny plik: <code>test/ui/bledy_test.dart</code> (158 linii)</summary>

```dart
// plik: test/ui/bledy_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/domena/model.dart';
import 'package:tablica/domena/repozytoria.dart';
import 'package:tablica/ui/aplikacja.dart';
import 'package:tablica/ui/komunikaty.dart';

import '../atrapa_serwera.dart';
import '../pomocnicze.dart';

Future<void> uruchom(WidgetTester tester, AtrapaSerwera serwer) async {
  tester.platformDispatcher.localesTestValue = [const Locale('pl')];
  addTearDown(tester.platformDispatcher.clearLocalesTestValue);
  await tester.pumpWidget(
    ProviderScope(
      retry: bezPonawiania,
      overrides: [polaczenieTestowe(serwer.obsluz)],
      child: const AplikacjaTablicy(),
    ),
  );
  await tester.pumpAndSettle();
}

Future<void> zaloguj(WidgetTester tester) async {
  await tester.enterText(find.byType(TextField).at(0), 'ala@example.com');
  await tester.enterText(find.byType(TextField).at(1), AtrapaSerwera.haslo);
  await tester.tap(find.text('Zaloguj'));
  await tester.pumpAndSettle();
}

Future<void> otworzDom(WidgetTester tester) async {
  await zaloguj(tester);
  await tester.tap(find.text('Dom'));
  await tester.pumpAndSettle();
}

/// TaskboardApi czeka między próbami (200 ms, 400 ms): przesuń zegar testu.
Future<void> przeczekajPonowienia(WidgetTester tester) async {
  for (var i = 0; i < 5; i++) {
    await tester.pump(const Duration(milliseconds: 300));
  }
  await tester.pumpAndSettle();
}

int ile(AtrapaSerwera serwer, String tytul) =>
    serwer.zadania.values.where((z) => z.title == tytul).length;

void main() {
  testWidgets('zgubione odpowiedzi: ponowne „Dodaj” nie dubluje zadania', (
    tester,
  ) async {
    final serwer = AtrapaSerwera();
    await uruchom(tester, serwer);
    await otworzDom(tester);

    // Wszystkie trzy próby TaskboardApi dochodzą, ale odpowiedzi giną.
    serwer.gubOdpowiedzi = 3;
    await tester.enterText(find.byType(TextField), 'Jajka');
    await tester.tap(find.text('Dodaj'));
    await przeczekajPonowienia(tester);
    expect(find.text('Nie udało się połączyć z serwerem'), findsOneWidget);
    expect(ile(serwer, 'Jajka'), 1); // trzy próby, jedno zadanie

    // Użytkownik klika jeszcze raz: ten sam klucz, zapamiętana odpowiedź.
    await tester.tap(find.text('Dodaj'));
    await przeczekajPonowienia(tester);
    expect(find.widgetWithText(CheckboxListTile, 'Jajka'), findsOneWidget);
    expect(ile(serwer, 'Jajka'), 1);
    expect(
      serwer.zapytania.where((z) => z == 'POST /api/projects/1/tasks'),
      hasLength(4),
    );
  });

  testWidgets('422: komunikat przy polu, zmiana tytułu go usuwa', (
    tester,
  ) async {
    await uruchom(tester, AtrapaSerwera());
    await otworzDom(tester);

    await tester.enterText(find.byType(TextField), 'x' * 201);
    await tester.tap(find.text('Dodaj'));
    await tester.pumpAndSettle();
    expect(find.text('Tytuł musi mieć od 1 do 200 znaków'), findsOneWidget);
    expect(find.byType(SnackBar), findsNothing);

    await tester.enterText(find.byType(TextField), 'Jajka');
    await tester.pump();
    expect(find.text('Tytuł musi mieć od 1 do 200 znaków'), findsNothing);
  });

  testWidgets('426: ekran aktualizacji, z którego nie da się wyjść', (
    tester,
  ) async {
    final serwer = AtrapaSerwera();
    await uruchom(tester, serwer);
    await otworzDom(tester);

    serwer.odrzucWersje = true;
    await tester.tap(find.byTooltip('Odśwież'));
    await tester.pumpAndSettle();
    expect(find.text('Potrzebna nowsza wersja'), findsOneWidget);
    expect(find.text('Twoja wersja: 0.1.0'), findsOneWidget);
    expect(find.text('Wymagana co najmniej: 0.2.0'), findsOneWidget);
    expect(find.byType(BackButton), findsNothing);
  });

  testWidgets('429 przy logowaniu', (tester) async {
    await uruchom(tester, AtrapaSerwera()..ograniczLogowanie = true);
    await zaloguj(tester);
    expect(
      find.text('Za dużo prób. Odczekaj chwilę i spróbuj ponownie.'),
      findsOneWidget,
    );
  });

  testWidgets('opisBledu: zdania z ARB, nie z serwera', (tester) async {
    tester.platformDispatcher.localesTestValue = [const Locale('pl')];
    addTearDown(tester.platformDispatcher.clearLocalesTestValue);
    ApiException blad(int status, [String typ = 'about:blank']) => ApiException(
      Problem(type: typ, title: 'tekst serwera', status: status),
    );
    final bledy = [
      blad(403),
      blad(404),
      blad(426, 'upgrade-required'),
      blad(429),
      blad(503),
      blad(418),
      const NiepoprawneDane({'title'}),
    ];
    await tester.pumpWidget(
      ramaTestu(
        Builder(
          builder: (context) => Scaffold(
            body: ListView(
              children: [for (final b in bledy) Text(opisBledu(context, b))],
            ),
          ),
        ),
      ),
    );
    expect(
      [for (final t in tester.widgetList<Text>(find.byType(Text))) t.data],
      [
        'Nie masz uprawnień do tej operacji',
        'Tego już nie ma na serwerze',
        'Ta wersja aplikacji nie jest już obsługiwana',
        'Za dużo prób. Odczekaj chwilę i spróbuj ponownie.',
        'Serwer ma kłopoty. Spróbuj ponownie później.',
        'Serwer odpowiedział błędem 418',
        'Serwer odrzucił wpisane dane',
      ],
    );
  });
}
```

</details>

Całość:

```console
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 8.5s)
$ flutter test
…
00:07 +36: All tests passed!
```

Układ `lib/` po tym module:

```
lib/
├── dane/
│   ├── api.dart                 apiProvider z KlientSprawdzajacyWersje
│   ├── repozytoria_api.dart     422 → NiepoprawneDane, 404 przy usuwaniu
│   ├── wersja.dart              wymaganaAktualizacjaProvider, KlientSprawdzajacyWersje (nowy)
│   └── …
├── domena/
│   ├── model.dart               + maxTaskTitleLength
│   └── repozytoria.dart         + NiepoprawneDane, nowyKluczOperacji, dodaj(…, klucz:)
├── ui/
│   ├── nawigacja/               + /aktualizacja, EkranAktualizacji
│   ├── zadania/                 klucz i błąd pola w PoleNowegoZadania
│   ├── komunikaty.dart          opisBledu (pełna lista), pokazBlad, zapisz
│   └── …
└── …
```

## Ćwiczenia

### Ćwiczenie 1: Klucz z każdego wywołania (Przewidź wynik)

Ktoś usuwa z formularza pole `_klucz` i woła `dodaj(tytul)` bez klucza. Przecież `TaskboardApi` i tak dokłada `Idempotency-Key` do każdego `createTask`. Powtórz scenariusz z sekcji 3: trzy zgubione odpowiedzi, komunikat o błędzie, drugie kliknięcie „Dodaj”. Ile zadań „Wynieść śmieci” będzie na serwerze?

<details>
<summary>Odpowiedź</summary>

Dwa. Pierwsze wywołanie `createTask` losuje klucz A i wysyła go trzy razy: serwer tworzy zadanie raz, a dwie powtórki dostają zapamiętaną odpowiedź. Wszystkie trzy odpowiedzi giną, więc wywołanie kończy się błędem. Drugie kliknięcie to nowe wywołanie `createTask`, które losuje klucz B. Dla serwera to nowa operacja, więc tworzy drugie zadanie. Klucz z `TaskboardApi` chroni tylko ponowienia wewnątrz jednego wywołania.

Test `moduł 2.4, ćwiczenie 1: bez klucza formularza dwa zadania` w `test/ui/cwiczenia_test.dart` odtwarza to na kontenerze, bez widgetów: wywołuje `dodaj('Jajka')` dwa razy bez klucza przy trzech zgubionych odpowiedziach i sprawdza, że atrapa ma dwa zadania „Jajka”. Ten sam scenariusz z kluczem formularza sprawdza test `zgubione odpowiedzi: ponowne „Dodaj” nie dubluje zadania` w `test/ui/bledy_test.dart`.

</details>

### Ćwiczenie 2: Klucz po zmianie tytułu (Pytanie)

Formularz zapomina klucz przy każdej zmianie tekstu (`_zmienionyTytul`). Co by się stało bez tego, gdy użytkownik po błędzie sieci poprawi literówkę w tytule i kliknie „Dodaj”? Co zobaczyłby na ekranie?

<details>
<summary>Odpowiedź</summary>

Formularz wysłałby nowy tytuł ze starym kluczem. Jeśli pierwsza próba dotarła do serwera, serwer zna już ten klucz z inną treścią i odpowiada `422` z błędem pola `Idempotency-Key` (odpowiedź z `curl` w sekcji 3). Repozytorium zamienia to na `NiepoprawneDane({'Idempotency-Key'})`, a formularz pokazuje komunikat tylko dla pola `title`. Użytkownik nie zobaczyłby **nic**: przycisk odblokowuje się, tekst zostaje w polu, zadania nie ma. Każde kolejne kliknięcie kończyłoby się tak samo, aż do zmiany ekranu.

Jeśli pierwsza próba nie dotarła do serwera, wszystko by zadziałało, co czyni ten błąd jeszcze trudniejszym do wychwycenia. Inna treść to inna operacja i potrzebuje nowego klucza.

</details>

### Ćwiczenie 3: Gałąź na końcu (Przewidź wynik)

Ktoś dopisuje do `opisBledu` obsługę za starej wersji, ale na końcu, tuż przed `_`:

```diff
   ApiException(:final status) => context.l10n.serwerBladOdpowiedzi(status),
+  ApiException(upgradeRequired: true) => context.l10n.bladZaStaraWersja,
   _ => context.l10n.serwerBrakPolaczenia,
```

Co powie `flutter analyze`? Co zobaczy użytkownik, gdy serwer odpowie `426`?

<details>
<summary>Odpowiedź</summary>

Analizator ostrzeże:

```
warning • This case is covered by the previous cases. Try removing the case clause, or restructuring the preceding patterns • lib/ui/komunikaty.dart:18:39 • unreachable_switch_case
```

`ApiException(:final status)` pasuje do każdego `ApiException`, więc gałąź za nim nigdy się nie wykona. SnackBar pokazałby „Serwer odpowiedział błędem 426” zamiast zdania o wersji. Użytkownik i tak trafi jednak na ekran aktualizacji: `426` wykrywa `KlientSprawdzajacyWersje` w kliencie HTTP, zanim wyjątek w ogóle powstanie, a router przekierowuje niezależnie od `opisBledu`. To dobry przykład, dlaczego sprawę całej aplikacji warto załatwić w jednym miejscu, a nie w każdym, które wyświetla błędy.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `opisBledu(context, blad)` | wyjątek → zdanie z ARB | każdy komunikat o błędzie |
| `debugPrint('API: $problem')` | tekst serwera i `requestId` do logu | diagnostyka, zgłoszenia |
| `ApiException(upgradeRequired: true)` | wzorzec na `426` | gałąź `switch` |
| `ApiException(:final status) when status >= 500` | jedna gałąź na błędy serwera | `5xx` |
| `Idempotency-Key` | powtórka nie wykonuje operacji drugi raz | `POST`, który użytkownik może ponowić |
| klucz w stanie formularza (`_klucz ??=`) | ten sam klucz dla całej operacji użytkownika | ponowne „Dodaj” po błędzie |
| klucz zerowany przy zmianie treści | inna treść, nowa operacja | inaczej `422` |
| `NiepoprawneDane(pola)` | `422` jako wyjątek domeny | błąd przy polu formularza |
| `InputDecoration(errorText: …)` | komunikat pod polem | walidacja |
| `http.BaseClient` z `send` | podgląd każdej odpowiedzi | sprawy całej aplikacji (`426`) |
| `Listenable.merge([a, b])` | jeden `refreshListenable` z wielu źródeł | router zależny od kilku providerów |
| `404` przy `DELETE` → sukces | cel osiągnięty | usuwanie, także ponowione |
| `CHAOS=drop=1` (serwer dev) | odpowiedzi giną po wykonaniu | sprawdzanie idempotencji |

## Podsumowanie

1. Komunikaty o błędach pochodzą z ARB, wybierane po statusie, typie i wyjątku domeny. Tekst serwera i `requestId` trafiają do logu.
2. Ponawia tylko `TaskboardApi` (sieć, czas, `503`, bezpieczne metody). Riverpod nie ponawia wcale, notifiery też nie. Resztę ponawia użytkownik.
3. Klucz idempotencji należy do operacji użytkownika: formularz trzyma go do sukcesu albo zmiany treści. Klucz losowany w każdym wywołaniu nie chroni przed drugim kliknięciem.
4. Na serwerze z `CHAOS=drop=1` trzy zgubione odpowiedzi i ponowne kliknięcie dały jedno zadanie po czterech zapytaniach.
5. `422` z repozytorium to `NiepoprawneDane` z nazwami pól, a formularz pokazuje komunikat pod polem, z limitem ze wspólnej stałej.
6. `426` wykrywa klient HTTP w jednym miejscu, a router przenosi na ekran aktualizacji z każdego adresu.
7. `429` dostaje własny komunikat i nie jest ponawiany automatycznie. `404` przy usuwaniu to sukces.
