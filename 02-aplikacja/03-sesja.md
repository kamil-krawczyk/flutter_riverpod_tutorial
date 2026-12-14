---
id: "2.3"
title: "Sesja: trwałe tokeny, wygasanie i router"
difficulty: "intermediate"
section: "02-aplikacja"
prerequisites:
  - "Klient REST: logowanie, projekty i zadania"
---

# 2.3 Sesja: trwałe tokeny, wygasanie i router

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Klient REST: logowanie, projekty i zadania](02-klient-rest.md); z tutorialu podstaw [Nawigacja z adresami: go_router](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/02-go-router.md); z tutorialu backendu [Tokeny dostępu i odświeżania](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/04-security/03-tokeny.md)
- **Cele nauki:**
  1. Wybrać miejsce na tokeny na desktopie i w przeglądarce, znając cenę każdej opcji
  2. Podać `TaskboardApi` własny `TokenStore`, który zapisuje tokeny trwale i zgłasza ich usunięcie
  3. Opisać sesję jako asynchroniczny provider z trzema stanami: brak sesji, zalogowany, sesja wygasła
  4. Zastąpić `BramkaSesji` routerem `go_router` z przekierowaniem zależnym od sesji, łącząc Riverpoda z `refreshListenable`
  5. Testować sesję, odświeżanie tokenów i przekierowania bez serwera

---

Sesja z [modułu 2.2](02-klient-rest.md) ma dwie wady, które użytkownik zauważy od razu. Tokeny żyją w pamięci, więc odświeżenie strony albo ponowne uruchomienie aplikacji wylogowuje. A gdy serwer zakończy sesję (wylogowanie na innym urządzeniu, upływ 30 dni), aplikacja się o tym nie dowie: każde zapytanie kończy się komunikatem „Sesja wygasła”, ale użytkownik zostaje na ekranie, na którym nic już nie działa.

W tym module tokeny trafią do trwałego magazynu, sesja dostanie trzeci stan „wygasła”, a ekrany będzie wybierał router z adresami. Router zrobi to, czego nie umiała bramka: z dowolnego miejsca aplikacji przeniesie na ekran logowania, gdy sesja się skończy, a po ponownym zalogowaniu wróci tam, gdzie użytkownik był.

## 1. Gdzie trzymać tokeny

`TaskboardApi` przechowuje parę tokenów w obiekcie, który implementuje interfejs `TokenStore` z pakietu wspólnego: dwie metody, `read` i `write`, a zapis `null` usuwa tokeny ([moduł 4.3 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/04-security/03-tokeny.md)). Domyślny `MemoryTokenStore` trzyma je w polu obiektu. Klient CLI ma `FileTokenStore` z plikiem JSON o uprawnieniach `600`. Aplikacja potrzebuje własnej implementacji, a pierwsze pytanie brzmi: gdzie fizycznie zapisać tokeny.

Stawka jest wysoka głównie przez token odświeżający. Token dostępu żyje 15 minut, ale odświeżający pozwala przez 30 dni wydawać nowe. Kto go skopiuje, ten może działać jako użytkownik. Moduł 4.3 backendu wspomina, że we Flutterze tokeny trzyma się w `flutter_secure_storage`, czyli w bezpiecznym magazynie systemu, a nie w `SharedPreferences`, które są zwykłym plikiem. Na telefonach to oczywisty wybór. Sprawdźmy, jak wygląda na platformach tej serii.

### macOS: pęk kluczy wymaga podpisu

`flutter_secure_storage` (wersja 11.2.0) zapisuje na macOS w pęku kluczy. Aplikacja próbna z trzema wariantami zapisu, zbudowana `flutter build macos --debug` i uruchomiona bez żadnych zmian w uprawnieniach, wypisała:

```
flutter: EKSP secure domyślny zapis: BŁĄD PlatformException: PlatformException(Unexpected security result code, Code: -34018, Message: A required entitlement is not present., -34018, null)
flutter: EKSP secure bez DP zapis: OK tajne-2
flutter: EKSP prefs zapis: OK jawne-3
```

Domyślnie pakiet używa nowego pęku kluczy (*data protection keychain*), a ten wymaga uprawnienia `keychain-access-groups`. README pakietu wyjaśnia, że to uprawnienie wymaga profilu z konta deweloperskiego Apple. Bez konta płatnego program da się zbudować tylko z profilem przypisanym do jednego komputera. `flutter build` bez zespołu deweloperskiego podpisuje aplikację tylko lokalnie (*ad hoc*; `codesign -dv` pokazuje `Signature=adhoc` i brak `TeamIdentifier`), więc uprawnienia nie ma i zapis kończy się błędem `-34018`.

README podaje też obejście: `MacOsOptions(usesDataProtectionKeychain: false)` zapisuje w starym pęku kluczy, który uprawnienia nie wymaga. Drugi wiersz wyniku pokazuje, że to działa. Ale tylko w tej samej kompilacji: po przebudowaniu aplikacji odczyt tego samego klucza nie zakończył się w ciągu 10 sekund, a kolejne uruchomienie tej samej kompilacji odczytało wartość bez kłopotu. Stary pęk kluczy zapamiętuje przy elemencie, która aplikacja może go czytać, rozpoznając ją po podpisie, a aplikacja podpisana lokalnie ma po każdej zmianie kodu inny podpis. Najpewniej system wstrzymał więc odczyt do czasu zgody użytkownika w oknie pęku kluczy. Przy pracy nad aplikacją, którą przebudowujesz co kilka minut, to nie do przyjęcia, a program, którego nikt nie obsługuje (np. test na serwerze CI), po prostu czeka.

### Przeglądarka i Linux

W przeglądarce `flutter_secure_storage_web` szyfruje wartości kluczem AES-GCM z WebCrypto, ale ten klucz zapisuje (`exportKey('raw', …)`) w tym samym `localStorage`, obok zaszyfrowanych wartości. README nazywa tę implementację eksperymentalną. Kod, który może czytać `localStorage` strony (np. wstrzyknięty przez lukę XSS), może też wywołać to samo odszyfrowanie. Szyfrowanie utrudnia przeglądanie danych, ale nie zmienia tego, kto ma do nich dostęp. W przeglądarce nie istnieje miejsce, do którego ma dostęp twój kod, a nie ma kod obcy wstrzyknięty na tę samą stronę.

Na Linuksie pakiet korzysta z `libsecret` (usługa Secret Service, np. GNOME Keyring albo KWallet). Według README i pliku `linux/CMakeLists.txt` pakietu (`pkg_check_modules(LIBSECRET REQUIRED … libsecret-1>=0.18.4)`) do zbudowania potrzebna jest biblioteka deweloperska `libsecret-1-dev`, a do działania biblioteka `libsecret-1-0` i usługa, która przechowa sekrety. W środowisku graficznym zwykle jest; w minimalnej instalacji albo na serwerze bez sesji graficznej jej nie ma.

### Decyzja

| Magazyn | macOS bez konta deweloperskiego | Przeglądarka | Linux | Tokeny w spoczynku |
|---|---|---|---|---|
| `flutter_secure_storage` (domyślnie) | błąd `-34018` | `localStorage` z kluczem obok | `libsecret` przy budowaniu i usługa Secret Service w systemie | zaszyfrowane przez system (poza przeglądarką) |
| `flutter_secure_storage` bez *data protection* | działa, po przebudowaniu system pyta o zgodę | jak wyżej | jak wyżej | jak wyżej |
| `shared_preferences` | działa (plik plist w kontenerze aplikacji) | `localStorage` | plik JSON w katalogu danych użytkownika | jawnym tekstem |

Aplikacja w tym tutorialu zapisuje tokeny przez **`shared_preferences`**. Działa tak samo na wszystkich trzech platformach, bez konta deweloperskiego i bez bibliotek systemowych. W przeglądarce nie ustępuje `flutter_secure_storage` niczym, co ma znaczenie. Na desktopie jest wyraźnie słabsza: tokeny leżą w pliku jawnym tekstem. Tak wygląda plik preferencji aplikacji `tablica` na macOS po zalogowaniu (sekcja 3 opisuje, skąd te wpisy; wartości tokenów skrócone):

```console
$ plutil -p ~/Library/Containers/pl.tutorial.tablica/Data/Library/Preferences/pl.tutorial.tablica.plist
{
  "email" => "ala@example.com"
  "tokeny" => "{"tokenType":"Bearer","accessToken":"…","refreshToken":"…","expiresIn":900}"
}
```

To zwykły plik w katalogu domowym użytkownika: kto ma dostęp do jego konta albo do kopii zapasowej dysku, przeczyta tokeny. Ryzyko ogranicza serwer:

- token odświeżający jest jednorazowy (rotacja): każde odświeżenie daje nowy, a ponowne użycie starego serwer uznaje za kradzież i kończy całą sesję (moduł 4.3 backendu);
- użytkownik może zakończyć sesję zdalnie: `taskboard_client logout-all` albo `session-rm` na liście sesji, a wtedy także ważny jeszcze token dostępu przestaje działać od razu, bo serwer przy każdym zapytaniu sprawdza, czy sesja jest aktywna.

Aplikacja wydawana użytkownikom, podpisana kontem deweloperskim, powinna na macOS trzymać tokeny w pęku kluczy, a na Linuksie w Secret Service. Wystarczy wtedy zmienić jedną klasę, `MagazynTokenow` z sekcji 3: reszta aplikacji widzi tylko `TokenStore`.

> **Na webie:** token w `localStorage` jest celem ataku XSS niezależnie od pakietu. Obroną jest brak XSS (Flutter nie wstawia tekstów jako HTML) i nagłówki bezpieczeństwa serwera, który hostuje aplikację, np. `Content-Security-Policy`. Bezpieczniejszy wariant, token odświeżający w ciasteczku `HttpOnly`, wymagałby zmian w API serwera.

## 2. Pakiety

Dodaj router i `shared_preferences`, a do testów pakiet z implementacją `shared_preferences` w pamięci:

```console
$ flutter pub add go_router shared_preferences dev:shared_preferences_platform_interface
…
+ go_router 18.2.0
…
+ shared_preferences 2.5.6
…
```

`go_router` w wersji co najmniej 18, bo starsze nie rozpoznają `MaterialApp` z `material_ui` (pułapka z [modułu 4.2 podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/02-go-router.md)). Zmiany w `pubspec.yaml`:

```diff
   flutter:
     sdk: flutter
   flutter_riverpod: ^3.5.0
+  go_router: ^18.2.0
   http: ^1.7.0
   intl: ^0.20.3
   material_ui: ^1.1.0
   riverpod_annotation: ^4.0.8
+  shared_preferences: ^2.5.6
   taskboard_shared: ^0.1.0
   web_socket_channel: ^3.0.3
 
 …
   flutter_lints: ^6.0.0
   build_runner: ^2.17.1
   riverpod_generator: ^4.0.10
+  shared_preferences_platform_interface: ^2.4.2
 
 flutter:
   uses-material-design: true
```

## 3. Magazyn tokenów

`shared_preferences` ma trzy interfejsy. Ten tutorial używa `SharedPreferencesAsync`: każde wywołanie idzie wprost do magazynu platformy, bez wspólnej pamięci podręcznej, którą trzeba wcześniej wczytać. Obiekt tworzy provider `keepAlive`, żeby testy mogły go podmienić, a [moduł 2.7](07-ustawienia.md) skorzysta z niego dla ustawień. Utwórz `lib/dane/preferencje.dart`:

```dart
// plik: lib/dane/preferencje.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:shared_preferences/shared_preferences.dart';

part 'preferencje.g.dart';

/// Trwały zapis małych wartości (shared_preferences): na macOS plik plist
/// w kontenerze aplikacji, na Linuksie plik JSON w katalogu danych
/// użytkownika, w przeglądarce localStorage. Bez szyfrowania.
@Riverpod(keepAlive: true)
SharedPreferencesAsync preferencje(Ref ref) => SharedPreferencesAsync();
```

`MagazynTokenow` implementuje `TokenStore` i robi trzy rzeczy.

**Trzyma tokeny w pamięci.** `TaskboardApi` czyta tokeny przed każdym zapytaniem, więc magazyn czyta preferencje tylko raz, przy pierwszym `read`, a dalej oddaje pole `_tokeny`. Zapis zmienia pole od razu i dopiero potem czeka na preferencje. Jeden szczegół: między rozpoczęciem pierwszego odczytu a jego końcem może przyjść zapis (np. logowanie). Wtedy wynik odczytu jest starszy niż to, co już jest w polu, i nie może go nadpisać:

```dart nocheck
    final json = await _preferencje.getString(klucz);
    // W czasie odczytu mógł przyjść zapis: on jest nowszy.
    if (!_wczytane) {
      _tokeny = _zJsona(json);
      _wczytane = true;
    }
```

**Znosi uszkodzony zapis.** Plik preferencji może zawierać cokolwiek: zapis przerwany w połowie, format ze starszej wersji aplikacji. `_zJsona` traktuje każdy nieczytelny zapis jak brak tokenów (ćwiczenie 3 pokazuje, co by się stało bez tego).

**Mówi, kiedy tokeny zniknęły.** `TaskboardApi` usuwa tokeny w dwóch sytuacjach: przy wylogowaniu i wtedy, gdy serwer odrzuci odświeżenie. Ta druga to koniec sesji, o którym aplikacja musi się dowiedzieć, a jedyny ślad, jaki zostawia `TaskboardApi`, to `write(null)`. Dlatego magazyn ma strumień `usuniete`, w którym każde usunięcie tokenów jest zdarzeniem. To `StreamController.broadcast`, bo słuchaczy może być kilku albo żadnego.

Utwórz `lib/dane/tokeny.dart`:

<details><summary>Pełny plik: <code>lib/dane/tokeny.dart</code> (73 linie)</summary>

```dart
// plik: lib/dane/tokeny.dart
import 'dart:async';
import 'dart:convert';

import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'preferencje.dart';

part 'tokeny.g.dart';

/// TokenStore dla TaskboardApi: tokeny w pamięci i w preferencjach,
/// więc sesja przetrwa ponowne uruchomienie aplikacji.
class MagazynTokenow implements TokenStore {
  MagazynTokenow(this._preferencje);

  static const klucz = 'tokeny';

  final SharedPreferencesAsync _preferencje;
  final _usuniete = StreamController<void>.broadcast();
  TokenPair? _tokeny;
  var _wczytane = false;

  /// Zdarzenie przy każdym usunięciu tokenów: po wylogowaniu albo gdy
  /// TaskboardApi nie zdołał ich odświeżyć (sesja się skończyła).
  Stream<void> get usuniete => _usuniete.stream;

  @override
  Future<TokenPair?> read() async {
    if (_wczytane) return _tokeny;
    final json = await _preferencje.getString(klucz);
    // W czasie odczytu mógł przyjść zapis: on jest nowszy.
    if (!_wczytane) {
      _tokeny = _zJsona(json);
      _wczytane = true;
    }
    return _tokeny;
  }

  /// Uszkodzony albo nieznany zapis traktujemy jak brak tokenów.
  static TokenPair? _zJsona(String? json) {
    if (json == null) return null;
    try {
      return switch (jsonDecode(json)) {
        final Map<String, Object?> mapa => TokenPair.fromJson(mapa),
        _ => null,
      };
    } on FormatException {
      return null;
    }
  }

  @override
  Future<void> write(TokenPair? tokeny) async {
    _tokeny = tokeny;
    _wczytane = true;
    if (tokeny == null) {
      await _preferencje.remove(klucz);
      _usuniete.add(null);
    } else {
      await _preferencje.setString(klucz, jsonEncode(tokeny.toJson()));
    }
  }

  void zamknij() => _usuniete.close();
}

@Riverpod(keepAlive: true)
MagazynTokenow magazynTokenow(Ref ref) {
  final magazyn = MagazynTokenow(ref.watch(preferencjeProvider));
  ref.onDispose(magazyn.zamknij);
  return magazyn;
}
```

</details>

Provider zamyka strumień w `onDispose`, tak jak `polaczenieProvider` zamyka klienta HTTP. Zostaje podać magazyn klientowi API. Zmień `lib/dane/api.dart`:

```diff
 
 import 'konfiguracja.dart';
 import 'polaczenie.dart';
+import 'tokeny.dart';
 
 part 'api.g.dart';
 
-/// Klient API z pakietu wspólnego. Trzyma tokeny, odświeża je po 401
-/// i ponawia żądania, które bezpiecznie powtórzyć.
+/// Klient API z pakietu wspólnego. Odświeża tokeny po 401 i ponawia
+/// żądania, które bezpiecznie powtórzyć. Tokeny trzyma w magazynie
+/// trwałym (moduł 2.3).
 @Riverpod(keepAlive: true)
 TaskboardApi api(Ref ref) {
   final konfiguracja = ref.watch(konfiguracjaProvider);
 …
     konfiguracja.adresSerwera,
     client: ref.watch(polaczenieProvider).klient,
     appVersion: konfiguracja.wersjaAplikacji,
+    tokens: ref.watch(magazynTokenowProvider),
   );
 }
 
```

<details><summary>Pełny plik po zmianach: <code>lib/dane/api.dart</code> (39 linii)</summary>

```dart
// plik: lib/dane/api.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'konfiguracja.dart';
import 'polaczenie.dart';
import 'tokeny.dart';

part 'api.g.dart';

/// Klient API z pakietu wspólnego. Odświeża tokeny po 401 i ponawia
/// żądania, które bezpiecznie powtórzyć. Tokeny trzyma w magazynie
/// trwałym (moduł 2.3).
@Riverpod(keepAlive: true)
TaskboardApi api(Ref ref) {
  final konfiguracja = ref.watch(konfiguracjaProvider);
  return TaskboardApi(
    konfiguracja.adresSerwera,
    client: ref.watch(polaczenieProvider).klient,
    appVersion: konfiguracja.wersjaAplikacji,
    tokens: ref.watch(magazynTokenowProvider),
  );
}

/// Strategia ponawiania dla ProviderScope: Riverpod nie ponawia niczego.
/// Błędy sieci ponawia już TaskboardApi, a błędów 4xx ponawiać nie warto.
Duration? bezPonawiania(int proba, Object blad) => null;

/// Odpowiedź GET /api/info.
typedef InfoSerwera = ({int wersjaApi, DateTime czasSerwera});

/// Dowód połączenia: publiczny endpoint, działa bez logowania.
@riverpod
Future<InfoSerwera> infoSerwera(Ref ref) async {
  final info = await ref.watch(apiProvider).info();
  return (
    wersjaApi: info['apiVersion'] as int,
    czasSerwera: dateFromJson(info['serverTime']),
  );
}
```

</details>

Wszystkie trzy providery łańcucha (`preferencjeProvider`, `magazynTokenowProvider`, `apiProvider`) mają `keepAlive`. Gdyby magazyn tokenów był `autoDispose`, `riverpod_lint` zgłosiłby jego obserwowanie w `apiProvider` jako błąd `only_use_keep_alive_inside_keep_alive` (pułapka z modułu 2.1).

## 4. Sesja z trzema stanami

Sesja z modułu 2.2 była napisem albo `null`. Teraz ma do opisania trzy sytuacje, które prowadzą do różnych reakcji interfejsu, a w jednej z nich jest dodatkowa informacja (e-mail). To klasyczne zastosowanie klasy `sealed`: kompilator wie, że podklas jest dokładnie tyle, ile w tym pliku, więc `switch` po stanie sesji musi obsłużyć wszystkie, a zapomniana gałąź to błąd kompilacji.

```dart nocheck
/// Stan sesji: każdy przypadek prowadzi do innego ekranu albo komunikatu.
sealed class StanSesji {
  const StanSesji();
}
```

Podklasy to `BrakSesji`, `Zalogowany(email)` i `SesjaWygasla`. To zwykłe klasy Darta, bez `freezed`: pól jest jedno, a `==` nie jest potrzebne, bo stan zmienia się tylko przy logowaniu, wylogowaniu i wygaśnięciu.

### Wczytanie na starcie

Po uruchomieniu aplikacji sesja nie jest znana od razu: e-mail i tokeny trzeba odczytać z magazynu, a to operacja asynchroniczna. Dlatego `Sesja` staje się `AsyncNotifier`: `build` zwraca `Future<StanSesji>`, a do czasu odczytu stan to `AsyncLoading`. E-mail, którego nie ma w tokenie (serwer zapisuje w nim tylko numer użytkownika i sesji), leży w preferencjach pod kluczem `email`. Sesja jest zalogowana, gdy w magazynie są oba. Aplikacja nie pyta przy tym serwera, czy tokeny są nadal ważne: dowie się przy pierwszym zapytaniu, a wtedy zadziała mechanizm wygasania.

### Wygaśnięcie

`build` zapisuje się na strumień `usuniete` magazynu tokenów. Gdy tokeny znikną, a sesja jest zalogowana, nikt się nie wylogował, więc to koniec sesji na serwerze:

```dart nocheck
    // Tokeny zniknęły, a nikt się nie wylogował: koniec sesji na serwerze.
    final wygasniecie = tokeny.usuniete.listen((_) {
      if (state.value is Zalogowany) state = const AsyncData(SesjaWygasla());
    });
    ref.onDispose(wygasniecie.cancel);
```

Dlatego kolejność w `wyloguj` ma znaczenie: najpierw stan `BrakSesji`, potem `api.logout()`, które usunie tokeny. Gdy zdarzenie ze strumienia dotrze do słuchacza, sesja nie jest już zalogowana i warunek nie przepuści go dalej. Przy okazji użytkownik od razu widzi ekran logowania, zamiast czekać na odpowiedź serwera.

```mermaid
sequenceDiagram
    participant Z as ZadaniaProjektu
    participant A as TaskboardApi
    participant M as MagazynTokenow
    participant S as Sesja
    participant R as router
    Z->>A: listTasks(1)
    A->>A: GET /api/projects/1/tasks → 401
    A->>A: POST /api/auth/refresh → 401
    A->>M: write(null)
    M-->>S: usuniete
    S->>S: state = SesjaWygasla()
    S-->>R: refreshListenable
    R->>R: przekierowanie(…) → /logowanie?dalej=%2Fprojekty%2F1
    Note over R: ekran logowania<br/>„Sesja wygasła. Zaloguj się ponownie.”
```

Zwykłe wygaśnięcie tokenu dostępu po 15 minutach nie kończy sesji. `TaskboardApi` dostaje `401`, sam odświeża tokeny, zapisuje nową parę przez `write` i ponawia zapytanie. Sesja niczego nie zauważa, bo strumień `usuniete` milczy.

Zmień `lib/sesja/sesja.dart`:

```diff
 import 'package:taskboard_shared/taskboard_shared.dart';
 
 import '../dane/api.dart';
+import '../dane/preferencje.dart';
+import '../dane/tokeny.dart';
 
 part 'sesja.g.dart';
 
-/// Kto jest zalogowany: e-mail albo null. Tokeny trzyma TaskboardApi,
-/// na razie tylko w pamięci (moduł 2.3 to zmieni).
+/// Stan sesji: każdy przypadek prowadzi do innego ekranu albo komunikatu.
+sealed class StanSesji {
+  const StanSesji();
+}
+
+/// Nikt się nie zalogował albo użytkownik się wylogował.
+final class BrakSesji extends StanSesji {
+  const BrakSesji();
+}
+
+final class Zalogowany extends StanSesji {
+  const Zalogowany(this.email);
+
+  final String email;
+}
+
+/// Serwer zakończył sesję: odświeżenie tokenów się nie udało.
+final class SesjaWygasla extends StanSesji {
+  const SesjaWygasla();
+}
+
+/// Sesja całej aplikacji. Na starcie wczytuje się z magazynu, dlatego
+/// jest asynchroniczna.
 @Riverpod(keepAlive: true)
 class Sesja extends _$Sesja {
+  static const kluczEmail = 'email';
+
   @override
-  String? build() => null;
+  Future<StanSesji> build() async {
+    final tokeny = ref.watch(magazynTokenowProvider);
+    final preferencje = ref.watch(preferencjeProvider);
+    // Tokeny zniknęły, a nikt się nie wylogował: koniec sesji na serwerze.
+    final wygasniecie = tokeny.usuniete.listen((_) {
+      if (state.value is Zalogowany) state = const AsyncData(SesjaWygasla());
+    });
+    ref.onDispose(wygasniecie.cancel);
+    final email = await preferencje.getString(kluczEmail);
+    final para = await tokeny.read();
+    return email != null && para != null
+        ? Zalogowany(email)
+        : const BrakSesji();
+  }
 
   Future<void> zaloguj(String email, String haslo) async {
     await ref
 …
             device: nazwaUrzadzenia(),
           ),
         );
+    final adres = normalizeEmail(email);
+    await ref.read(preferencjeProvider).setString(kluczEmail, adres);
     if (!ref.mounted) return;
-    state = normalizeEmail(email);
+    state = AsyncData(Zalogowany(adres));
   }
 
   Future<void> wyloguj() async {
+    // Najpierw stan: router od razu pokaże logowanie, a usunięcie tokenów
+    // poniżej nie zostanie wzięte za wygaśnięcie sesji.
+    state = const AsyncData(BrakSesji());
+    await ref.read(preferencjeProvider).remove(kluczEmail);
     try {
       await ref.read(apiProvider).logout();
     } on Exception {
       // Serwer nie odpowiedział, ale TaskboardApi i tak usunął tokeny.
     }
-    if (!ref.mounted) return;
-    state = null;
   }
 }
 
```

<details><summary>Pełny plik po zmianach: <code>lib/sesja/sesja.dart</code> (84 linie)</summary>

```dart
// plik: lib/sesja/sesja.dart
import 'package:flutter/foundation.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../dane/api.dart';
import '../dane/preferencje.dart';
import '../dane/tokeny.dart';

part 'sesja.g.dart';

/// Stan sesji: każdy przypadek prowadzi do innego ekranu albo komunikatu.
sealed class StanSesji {
  const StanSesji();
}

/// Nikt się nie zalogował albo użytkownik się wylogował.
final class BrakSesji extends StanSesji {
  const BrakSesji();
}

final class Zalogowany extends StanSesji {
  const Zalogowany(this.email);

  final String email;
}

/// Serwer zakończył sesję: odświeżenie tokenów się nie udało.
final class SesjaWygasla extends StanSesji {
  const SesjaWygasla();
}

/// Sesja całej aplikacji. Na starcie wczytuje się z magazynu, dlatego
/// jest asynchroniczna.
@Riverpod(keepAlive: true)
class Sesja extends _$Sesja {
  static const kluczEmail = 'email';

  @override
  Future<StanSesji> build() async {
    final tokeny = ref.watch(magazynTokenowProvider);
    final preferencje = ref.watch(preferencjeProvider);
    // Tokeny zniknęły, a nikt się nie wylogował: koniec sesji na serwerze.
    final wygasniecie = tokeny.usuniete.listen((_) {
      if (state.value is Zalogowany) state = const AsyncData(SesjaWygasla());
    });
    ref.onDispose(wygasniecie.cancel);
    final email = await preferencje.getString(kluczEmail);
    final para = await tokeny.read();
    return email != null && para != null
        ? Zalogowany(email)
        : const BrakSesji();
  }

  Future<void> zaloguj(String email, String haslo) async {
    await ref
        .read(apiProvider)
        .login(
          LoginRequest(
            Credentials(email: email, password: haslo),
            device: nazwaUrzadzenia(),
          ),
        );
    final adres = normalizeEmail(email);
    await ref.read(preferencjeProvider).setString(kluczEmail, adres);
    if (!ref.mounted) return;
    state = AsyncData(Zalogowany(adres));
  }

  Future<void> wyloguj() async {
    // Najpierw stan: router od razu pokaże logowanie, a usunięcie tokenów
    // poniżej nie zostanie wzięte za wygaśnięcie sesji.
    state = const AsyncData(BrakSesji());
    await ref.read(preferencjeProvider).remove(kluczEmail);
    try {
      await ref.read(apiProvider).logout();
    } on Exception {
      // Serwer nie odpowiedział, ale TaskboardApi i tak usunął tokeny.
    }
  }
}

/// Nazwa na liście sesji użytkownika (taskboard_client sessions).
String nazwaUrzadzenia() =>
    'Tablica (${kIsWeb ? 'web' : defaultTargetPlatform.name})';
```

</details>

`zaloguj` zapisuje e-mail w preferencjach, zanim zmieni stan. Tokeny zapisał już `api.login` przez magazyn tokenów.

## 5. Router zamiast bramki

`BramkaSesji` z modułu 2.2 wybierała ekran w `home`, ale nie miała wpływu na ekrany położone na nim przez `Navigator.push`. Router z [modułu 4.2 podstaw](https://github.com/kamil-krawczyk/flutter_basics_tutorial/blob/main/04-nawigacja/02-go-router.md) opisuje cały stos ekranów adresem, a funkcja `redirect` decyduje przed każdą nawigacją, czy adres jest dozwolony. Jeśli ta funkcja zależy od sesji, jedno miejsce w kodzie pilnuje, żeby bez sesji nikt nie oglądał projektów, niezależnie od tego, jak głęboko jest w aplikacji.

### Trasy

| Adres | Ekran | Bez sesji |
|---|---|---|
| `/` | przekierowanie na `/projekty` | |
| `/start` | `EkranStartu` (kółko, sesja się wczytuje) | |
| `/logowanie` | `EkranLogowania` | dostępny |
| `/logowanie/serwer` | `EkranSerwera` | dostępny |
| `/projekty` | `EkranProjektow` | logowanie |
| `/projekty/:id` | `EkranZadan` projektu `id` | logowanie |

Ekran serwera jest trasą podrzędną logowania: ma strzałkę powrotu do logowania i jest dostępny bez sesji, bo pomaga ustalić, czemu logowanie nie działa.

### Most między Riverpodem a `go_router`

Router tworzy się raz (moduł 4.2 podstaw), a w tej aplikacji jedno miejsce na obiekty żyjące przez cały czas działania to provider `keepAlive`. Kłopot w tym, że `go_router` nie zna Riverpoda. Wie tylko, że `redirect` trzeba wywołać przy każdej nawigacji, oraz wtedy, gdy powiadomi go obiekt `Listenable` podany jako `refreshListenable`.

Most to `ValueNotifier` z bieżącym stanem sesji. `ref.listen` z `fireImmediately: true` wpisuje do niego stan od razu i przy każdej zmianie. Router słucha tego notifiera, więc po zmianie sesji sam wywołuje `redirect`, a `redirect` czyta stan z notifiera, a nie z `ref`:

```dart nocheck
  final sesja = ValueNotifier<AsyncValue<StanSesji>>(const AsyncLoading());
  ref.listen(
    sesjaProvider,
    (_, stan) => sesja.value = stan,
    fireImmediately: true,
  );
  final router = GoRouter(
    refreshListenable: sesja,
    redirect: (context, state) => przekierowanie(sesja.value, state.uri),
```

Dlaczego `ref.listen`, a nie `ref.watch`? `ref.watch(sesjaProvider)` w tym providerze przeliczałby go po każdej zmianie sesji, czyli tworzył nowy router od adresu startowego. Użytkownik po zalogowaniu wylądowałby na liście projektów zamiast tam, dokąd szedł (ćwiczenie 1 pokazuje ten sam błąd w innej postaci). `ref.listen` reaguje na zmianę, nie przeliczając providera, w którym jest wywołane.

### Przekierowania

Cała logika przekierowań to funkcja `przekierowanie` ze stanem sesji i adresem na wejściu. Nie korzysta z `BuildContext` ani z routera, więc testuje się ją jak zwykłą funkcję (sekcja 8). Zwraca nowy adres albo `null`, czyli „zostań”:

```dart nocheck
  return switch (stan) {
    // Sesja jeszcze się wczytuje z magazynu.
    null => sciezka == '/start' ? null : _zCelem('/start', dalej),
    Zalogowany() => wejscie ? _wewnetrzny(dalej) ?? '/projekty' : null,
    BrakSesji() || SesjaWygasla() =>
      sciezka.startsWith('/logowanie') ? null : _zCelem('/logowanie', dalej),
  };
```

- **Sesja się wczytuje** (`sesja.value` to `null`): ekran startu. Błąd wczytania (`sesja.hasError`) funkcja traktuje jak brak sesji, żeby aplikacja nie utknęła na kółku.
- **Zalogowany**: zostaje, gdzie jest, chyba że jest na ekranie startu albo logowania. Wtedy idzie do celu albo do listy projektów.
- **Brak sesji albo sesja wygasła**: wszystko poza logowaniem i ekranem serwera prowadzi do logowania.

Cel to parametr `dalej`. Gdy użytkownik bez sesji otwiera `/projekty/1` (np. link w przeglądarce albo wygaśnięcie sesji na ekranie zadań), funkcja przekierowuje na `/logowanie?dalej=%2Fprojekty%2F1`, a po zalogowaniu na `/projekty/1`. Ten sam parametr przechodzi przez ekran startu. `_wewnetrzny` przepuszcza tylko adresy w aplikacji: `?dalej=https://…` albo `?dalej=//…` daje listę projektów, żeby link spreparowany przez kogoś obcego nie wyprowadził użytkownika po zalogowaniu z aplikacji.

Strona dla nieznanego adresu (`errorBuilder`) jest obowiązkowa z tego samego powodu co w module 4.2 podstaw: domyślna ma teksty na sztywno po angielsku. Utwórz `lib/ui/nawigacja/trasy.dart`:

<details><summary>Pełny plik: <code>lib/ui/nawigacja/trasy.dart</code> (85 linii)</summary>

```dart
// plik: lib/ui/nawigacja/trasy.dart
import 'package:flutter/foundation.dart';
import 'package:go_router/go_router.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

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
  final router = GoRouter(
    refreshListenable: sesja,
    redirect: (context, state) => przekierowanie(sesja.value, state.uri),
    routes: [
      GoRoute(path: '/', redirect: (_, _) => '/projekty'),
      GoRoute(path: '/start', builder: (_, _) => const EkranStartu()),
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
  });
  return router;
}

/// Dokąd przekierować przy danym stanie sesji; null: zostań pod [adres].
String? przekierowanie(AsyncValue<StanSesji> sesja, Uri adres) {
  final sciezka = adres.path;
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

Dwa proste ekrany, startu i nieznanego adresu, trafiają do `lib/ui/nawigacja/ekrany.dart`:

```dart
// plik: lib/ui/nawigacja/ekrany.dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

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
```

Korzeń aplikacji używa teraz `MaterialApp.router` z routerem z providera, więc staje się `ConsumerWidget`. `BramkaSesji` znika. Zmień `lib/ui/aplikacja.dart`:

```diff
 import 'package:material_ui/material_ui.dart';
 
 import '../l10n/app_localizations.dart';
-import '../sesja/sesja.dart';
 import '../wspolne/motyw.dart';
 import '../wspolne/rama.dart';
-import 'logowanie/ekran_logowania.dart';
-import 'projekty/ekran_projektow.dart';
+import 'nawigacja/trasy.dart';
 
-/// Korzeń aplikacji: motywy, języki i pierwszy ekran.
-class AplikacjaTablicy extends StatelessWidget {
+/// Korzeń aplikacji: motywy, języki i router.
+class AplikacjaTablicy extends ConsumerWidget {
   const AplikacjaTablicy({super.key});
 
   @override
-  Widget build(BuildContext context) {
-    return MaterialApp(
+  Widget build(BuildContext context, WidgetRef ref) {
+    return MaterialApp.router(
+      routerConfig: ref.watch(routerProvider),
       onGenerateTitle: (context) => context.l10n.tytulAplikacji,
       theme: motyw(Brightness.light),
       darkTheme: motyw(Brightness.dark),
 …
       supportedLocales: AppLocalizations.supportedLocales,
       locale: jezykUruchomienia(),
       debugShowCheckedModeBanner: false,
-      home: const BramkaSesji(),
     );
   }
 }
-
-/// Bez sesji logowanie, z sesją projekty. Moduł 2.3 zastąpi to routerem.
-class BramkaSesji extends ConsumerWidget {
-  const BramkaSesji({super.key});
-
-  @override
-  Widget build(BuildContext context, WidgetRef ref) {
-    final zalogowany = ref.watch(sesjaProvider) != null;
-    return zalogowany ? const EkranProjektow() : const EkranLogowania();
-  }
-}
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/aplikacja.dart</code> (27 linii)</summary>

```dart
// plik: lib/ui/aplikacja.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import '../wspolne/motyw.dart';
import '../wspolne/rama.dart';
import 'nawigacja/trasy.dart';

/// Korzeń aplikacji: motywy, języki i router.
class AplikacjaTablicy extends ConsumerWidget {
  const AplikacjaTablicy({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return MaterialApp.router(
      routerConfig: ref.watch(routerProvider),
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: trybMotywuUruchomienia(),
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: jezykUruchomienia(),
      debugShowCheckedModeBanner: false,
    );
  }
}
```

</details>

## 6. Ekrany po zmianie

**Logowanie.** Przycisk ekranu serwera przechodzi pod adres `context.go('/logowanie/serwer')`. Gdy sesja wygasła, nad polami pojawia się komunikat w kolorze błędu z motywu. To ten sam tekst `bladSesjaWygasla`, który `opisBledu` pokazywał w module 2.2 przy `401`. Zmień `lib/ui/logowanie/ekran_logowania.dart`:

```diff
 import 'package:flutter_riverpod/flutter_riverpod.dart';
+import 'package:go_router/go_router.dart';
 import 'package:material_ui/material_ui.dart';
 
 import '../../domena/model.dart';
 import '../../sesja/sesja.dart';
 import '../../wspolne/rama.dart';
 import '../komunikaty.dart';
-import '../serwer/ekran_serwera.dart';
 
 class EkranLogowania extends ConsumerStatefulWidget {
   const EkranLogowania({super.key});
 …
       await ref
           .read(sesjaProvider.notifier)
           .zaloguj(_email.text.trim(), _haslo.text);
-      // Po udanym logowaniu BramkaSesji pokaże projekty, a ten ekran
+      // Po udanym logowaniu router przekieruje do projektów, a ten ekran
       // zniknie z drzewa: dalej sprawdzamy mounted.
     } on Exception catch (blad) {
       if (!mounted) return;
 …
 
   @override
   Widget build(BuildContext context) {
+    final motyw = Theme.of(context);
+    final wygasla = ref.watch(sesjaProvider).value is SesjaWygasla;
     return Scaffold(
       appBar: AppBar(
         title: Text(context.l10n.logowanieTytul),
 …
           IconButton(
             tooltip: context.l10n.serwerTytul,
             icon: const Icon(Icons.dns_outlined),
-            onPressed: () => Navigator.of(context).push(
-              MaterialPageRoute<void>(builder: (_) => const EkranSerwera()),
-            ),
+            onPressed: () => context.go('/logowanie/serwer'),
           ),
         ],
       ),
 …
           child: Column(
             mainAxisSize: MainAxisSize.min,
             children: [
+              if (wygasla) ...[
+                Text(
+                  context.l10n.bladSesjaWygasla,
+                  style: motyw.textTheme.bodyLarge?.copyWith(
+                    color: motyw.colorScheme.error,
+                  ),
+                ),
+                const SizedBox(height: 16),
+              ],
               TextField(
                 controller: _email,
                 decoration: InputDecoration(
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/logowanie/ekran_logowania.dart</code> (110 linii)</summary>

```dart
// plik: lib/ui/logowanie/ekran_logowania.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../sesja/sesja.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';

class EkranLogowania extends ConsumerStatefulWidget {
  const EkranLogowania({super.key});

  @override
  ConsumerState<EkranLogowania> createState() => _EkranLogowaniaState();
}

class _EkranLogowaniaState extends ConsumerState<EkranLogowania> {
  final _email = TextEditingController();
  final _haslo = TextEditingController();
  var _trwa = false;

  @override
  void dispose() {
    _email.dispose();
    _haslo.dispose();
    super.dispose();
  }

  Future<void> _zaloguj() async {
    if (_trwa) return;
    setState(() => _trwa = true);
    try {
      await ref
          .read(sesjaProvider.notifier)
          .zaloguj(_email.text.trim(), _haslo.text);
      // Po udanym logowaniu router przekieruje do projektów, a ten ekran
      // zniknie z drzewa: dalej sprawdzamy mounted.
    } on Exception catch (blad) {
      if (!mounted) return;
      // 401 przy logowaniu to złe dane, a nie wygasła sesja.
      final komunikat = switch (blad) {
        ApiException(status: 401) => context.l10n.logowanieZleDane,
        _ => opisBledu(context, blad),
      };
      ScaffoldMessenger.of(context)
          .showSnackBar(SnackBar(content: Text(komunikat)));
    } finally {
      if (mounted) setState(() => _trwa = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    final motyw = Theme.of(context);
    final wygasla = ref.watch(sesjaProvider).value is SesjaWygasla;
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.logowanieTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.serwerTytul,
            icon: const Icon(Icons.dns_outlined),
            onPressed: () => context.go('/logowanie/serwer'),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 360),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              if (wygasla) ...[
                Text(
                  context.l10n.bladSesjaWygasla,
                  style: motyw.textTheme.bodyLarge?.copyWith(
                    color: motyw.colorScheme.error,
                  ),
                ),
                const SizedBox(height: 16),
              ],
              TextField(
                controller: _email,
                decoration: InputDecoration(
                  labelText: context.l10n.logowanieEmail,
                ),
                keyboardType: TextInputType.emailAddress,
                autofocus: true,
              ),
              const SizedBox(height: 8),
              TextField(
                controller: _haslo,
                decoration: InputDecoration(
                  labelText: context.l10n.logowanieHaslo,
                ),
                obscureText: true,
                onSubmitted: (_) => _zaloguj(),
              ),
              const SizedBox(height: 24),
              FilledButton(
                onPressed: _trwa ? null : _zaloguj,
                child: Text(context.l10n.logowanieZaloguj),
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

**Projekty.** E-mail wynika teraz ze stanu sesji wzorcem `Zalogowany(:final email)`, a kliknięcie projektu to `context.go('/projekty/${projekt.id}')`. Zmień `lib/ui/projekty/ekran_projektow.dart`:

```diff
 import 'package:flutter_riverpod/flutter_riverpod.dart';
+import 'package:go_router/go_router.dart';
 import 'package:material_ui/material_ui.dart';
 
 import '../../sesja/sesja.dart';
 import '../../wspolne/rama.dart';
 import '../komunikaty.dart';
-import '../zadania/ekran_zadan.dart';
 import 'projekty.dart';
 
 class EkranProjektow extends ConsumerWidget {
 …
   @override
   Widget build(BuildContext context, WidgetRef ref) {
     final projekty = ref.watch(projektyProvider);
-    final email = ref.watch(sesjaProvider) ?? '';
+    final email = switch (ref.watch(sesjaProvider).value) {
+      Zalogowany(:final email) => email,
+      _ => '',
+    };
     return Scaffold(
       appBar: AppBar(
         title: Text(context.l10n.projektyTytul),
 …
                             context.l10n.projektyRola(projekt.role.name),
                           ),
                           trailing: const Icon(Icons.chevron_right),
-                          onTap: () => Navigator.of(context).push(
-                            MaterialPageRoute<void>(
-                              builder: (_) => EkranZadan(projekt: projekt),
-                            ),
-                          ),
+                          onTap: () => context.go('/projekty/${projekt.id}'),
                         ),
                     ],
                   ),
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/projekty/ekran_projektow.dart</code> (78 linii)</summary>

```dart
// plik: lib/ui/projekty/ekran_projektow.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

import '../../sesja/sesja.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import 'projekty.dart';

class EkranProjektow extends ConsumerWidget {
  const EkranProjektow({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final projekty = ref.watch(projektyProvider);
    final email = switch (ref.watch(sesjaProvider).value) {
      Zalogowany(:final email) => email,
      _ => '',
    };
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.projektyTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.odswiez,
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(projektyProvider),
          ),
          IconButton(
            tooltip: context.l10n.projektyWyloguj,
            icon: const Icon(Icons.logout),
            onPressed: () => ref.read(sesjaProvider.notifier).wyloguj(),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 600),
          child: Column(
            children: [
              ListTile(title: Text(context.l10n.projektyZalogowanoJako(email))),
              if (projekty.isLoading && projekty.hasValue)
                const LinearProgressIndicator(),
              Expanded(
                child: switch (projekty) {
                  AsyncValue(:final value?) when value.isEmpty => Center(
                    child: Text(context.l10n.projektyPusto),
                  ),
                  AsyncValue(:final value?) => ListView(
                    children: [
                      for (final projekt in value)
                        ListTile(
                          key: ValueKey(projekt.id),
                          leading: const Icon(Icons.folder_outlined),
                          title: Text(projekt.name),
                          subtitle: Text(
                            context.l10n.projektyRola(projekt.role.name),
                          ),
                          trailing: const Icon(Icons.chevron_right),
                          onTap: () => context.go('/projekty/${projekt.id}'),
                        ),
                    ],
                  ),
                  AsyncError(:final error, isLoading: false) => WidokBledu(
                    tytul: context.l10n.projektyBlad,
                    blad: error,
                    onPonow: () => ref.invalidate(projektyProvider),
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
```

</details>

**Zadania.** Adres niesie tylko identyfikator projektu, a ekran zadań potrzebuje też nazwy (do paska) i roli (do decyzji o edycji). Bierze je z listy projektów przez nowy provider rodziny `projektProvider(id)`, który czeka na `projektyProvider.future` i szuka projektu po id. `null` oznacza, że takiego projektu nie ma na liście użytkownika, np. po wpisaniu cudzego adresu. Zmień `lib/ui/projekty/projekty.dart`:

```diff
   ref.watch(sesjaProvider);
   return ref.watch(repozytoriumProjektowProvider).pobierzProjekty();
 }
+
+/// Jeden projekt z listy albo null, gdy go nie ma (lub nie masz dostępu).
+@riverpod
+Future<Project?> projekt(Ref ref, int id) async {
+  final projekty = await ref.watch(projektyProvider.future);
+  return projekty.where((p) => p.id == id).firstOrNull;
+}
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/projekty/projekty.dart</code> (22 linie)</summary>

```dart
// plik: lib/ui/projekty/projekty.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

import '../../dane/repozytoria_api.dart';
import '../../domena/model.dart';
import '../../sesja/sesja.dart';

part 'projekty.g.dart';

/// Projekty zalogowanego użytkownika.
@riverpod
Future<List<Project>> projekty(Ref ref) {
  // Inny użytkownik ma inne projekty: zmiana sesji przelicza listę.
  ref.watch(sesjaProvider);
  return ref.watch(repozytoriumProjektowProvider).pobierzProjekty();
}

/// Jeden projekt z listy albo null, gdy go nie ma (lub nie masz dostępu).
@riverpod
Future<Project?> projekt(Ref ref, int id) async {
  final projekty = await ref.watch(projektyProvider.future);
  return projekty.where((p) => p.id == id).firstOrNull;
}
```

</details>

Dotychczasowy `EkranZadan` zmienia nazwę na `WidokZadan` i dostaje gotowy `Project`. Nowy `EkranZadan` przyjmuje `projektId` i wybiera między widokiem zadań, komunikatem o braku projektu, błędem i kółkiem:

```dart nocheck
      AsyncValue(:final value, hasValue: true) when value != null => WidokZadan(
        projekt: value,
      ),
      AsyncValue(hasValue: true) => Scaffold(
```

> **Pułapka:** pierwsza wersja miała tu znany z modułu 2.2 wzorzec `AsyncValue(:final value?)`, a `flutter analyze` odpowiedział: `warning • Using AsyncValue(:final value?) on possibly nullable value is unsafe. Use AsyncValue(:final value, hasValue: true) instead • lib/ui/zadania/ekran_zadan.dart:20:19 • async_value_nullable_pattern`. Reguła z `riverpod_lint` ma rację: gdy sama wartość może być `null`, wzorzec `value?` nie odróżnia „brak danych” (ładowanie) od „dane to `null`” (brak projektu). `hasValue: true` mówi, że dane są, a warunek `when value != null` wybiera projekt, który istnieje.

Zmień `lib/ui/zadania/ekran_zadan.dart`:

```diff
 import '../../domena/repozytoria.dart';
 import '../../wspolne/rama.dart';
 import '../komunikaty.dart';
+import '../projekty/projekty.dart';
 import 'zadania_projektu.dart';
 
 class EkranZadan extends ConsumerWidget {
-  const EkranZadan({super.key, required this.projekt});
+  const EkranZadan({super.key, required this.projektId});
+
+  final int projektId;
+
+  @override
+  Widget build(BuildContext context, WidgetRef ref) {
+    // Adres niesie tylko id: nazwę i rolę bierzemy z listy projektów.
+    return switch (ref.watch(projektProvider(projektId))) {
+      AsyncValue(:final value, hasValue: true) when value != null => WidokZadan(
+        projekt: value,
+      ),
+      AsyncValue(hasValue: true) => Scaffold(
+        appBar: AppBar(),
+        body: Center(child: Text(context.l10n.zadaniaBrakProjektu)),
+      ),
+      AsyncError(:final error, isLoading: false) => Scaffold(
+        appBar: AppBar(),
+        body: WidokBledu(
+          tytul: context.l10n.projektyBlad,
+          blad: error,
+          onPonow: () => ref.invalidate(projektyProvider),
+        ),
+      ),
+      _ => Scaffold(
+        appBar: AppBar(),
+        body: const Center(child: CircularProgressIndicator()),
+      ),
+    };
+  }
+}
+
+/// Zadania projektu, gdy projekt jest już znany.
+class WidokZadan extends ConsumerWidget {
+  const WidokZadan({super.key, required this.projekt});
 
   final Project projekt;
 
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/zadania/ekran_zadan.dart</code> (258 linii)</summary>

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

  @override
  void dispose() {
    _kontroler.dispose();
    super.dispose();
  }

  Future<void> _dodaj() async {
    final tytul = _kontroler.text.trim();
    if (tytul.isEmpty || _trwa) return;
    setState(() => _trwa = true);
    await zapisz(context, () async {
      await ref
          .read(zadaniaProjektuProvider(widget.projektId).notifier)
          .dodaj(tytul);
      if (mounted) _kontroler.clear();
    });
    if (mounted) setState(() => _trwa = false);
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Expanded(
          child: TextField(
            controller: _kontroler,
            decoration: InputDecoration(labelText: context.l10n.zadaniaNowe),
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

## 7. Teksty

Dopisz do `lib/l10n/app_pl.arb`:

```json
  "zadaniaBrakProjektu": "Nie ma takiego projektu albo nie masz do niego dostępu",
  "@zadaniaBrakProjektu": {"description": "Adres /projekty/{id} wskazuje projekt spoza listy (moduł 2.3)"},
  "nawigacjaNieZnalezionoTytul": "Nie ma takiej strony",
  "@nawigacjaNieZnalezionoTytul": {"description": "Tytuł strony dla nieznanego adresu (moduł 2.3)"},
  "nawigacjaNieZnalezionoTresc": "Adres {adres} nie prowadzi do żadnego ekranu.",
  "@nawigacjaNieZnalezionoTresc": {"description": "Treść strony dla nieznanego adresu (moduł 2.3)", "placeholders": {"adres": {"type": "String"}}},
  "nawigacjaDoProjektow": "Przejdź do projektów",
  "@nawigacjaDoProjektow": {"description": "Przycisk na stronie nieznanego adresu (moduł 2.3)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "zadaniaBrakProjektu": "This project does not exist or you do not have access to it",
  "nawigacjaNieZnalezionoTytul": "Page not found",
  "nawigacjaNieZnalezionoTresc": "The address {adres} does not lead to any screen.",
  "nawigacjaDoProjektow": "Go to projects"
```

Po zapisaniu: `flutter gen-l10n`, a po zmianach w providerach `dart run build_runner build`.

## 8. Uruchomienie z serwerem

Uruchom serwer i aplikację w przeglądarce, tak jak w module 2.2, i zaloguj się jako Ala. Otwórz projekt Dom: pasek adresu pokazuje `http://localhost:5000/#/projekty/1`. Odśwież stronę klawiszem F5. Przez chwilę widać ekran startu, a potem znowu zadania projektu Dom, bez logowania: tokeny i e-mail przetrwały w `localStorage`. Na desktopie leżą w pliku preferencji (sekcja 1), więc przetrwają też zamknięcie aplikacji.

Teraz zakończ sesję z innego urządzenia. W terminalu Ali:

```console
[ala] $ dart run taskboard_client logout-all
Wylogowano ze wszystkich urządzeń
```

Aplikacja jeszcze o niczym nie wie. Kliknij „Odśwież” na ekranie zadań. Log serwera pokazuje, co się dzieje:

```
… request method=GET path=/api/projects/1/tasks status=401 …
… request method=POST path=/api/auth/refresh status=401 …
… request method=GET path=/api/projects/1/tasks status=401 …
… request method=GET path=/api/projects status=401 …
```

Zadania: `401`. `TaskboardApi` próbuje odświeżyć tokeny: też `401`, bo sesja jest unieważniona. Tokeny znikają, a `TaskboardApi` ponawia zapytanie już bez nich (gdyby było publiczne, by się udało). Zmiana sesji przelicza jeszcze `projektyProvider`, który zależy od niej przez `ref.watch(sesjaProvider)`, stąd ostatnie zapytanie. Aplikacja jest już wtedy pod adresem `#/logowanie?dalej=%2Fprojekty%2F1`:

![Ekran „Logowanie” z czerwonym komunikatem „Sesja wygasła. Zaloguj się ponownie.” nad pustymi polami e-maila i hasła](img/m2_3_sesja_wygasla.png)

Zaloguj się ponownie: aplikacja wraca do zadań projektu Dom (`#/projekty/1`). Wpisz w pasku adresu `#/projekty/abc`: zobaczysz stronę „Nie ma takiej strony”, a pod `#/projekty/99` komunikat „Nie ma takiego projektu albo nie masz do niego dostępu”. Po `logout-all` klient CLI też jest wylogowany: zaloguj go ponownie poleceniem `login` z modułu 2.2.

## 9. Testy

### Preferencje w testach

`SharedPreferencesAsync()` w teście bez przygotowania rzuca `StateError` z komunikatem `The SharedPreferencesAsyncPlatform instance must be set.`: w testach nie ma wtyczki platformy, która zapisuje na dysk. Pakiet `shared_preferences_platform_interface` ma implementację w pamięci, `InMemorySharedPreferencesAsync`, którą ustawia się jako instancję platformy.

Trzeba to zrobić przed każdym testem, który dotyka API, czyli prawie przed każdym. Zamiast dopisywać to w każdym pliku, użyj pliku `test/flutter_test_config.dart`: `flutter test` wywołuje jego funkcję `testExecutable` zamiast `main` każdego pliku testów w katalogu `test/` i poniżej, a ona sama woła `main`. `setUp` zarejestrowane w niej obowiązuje we wszystkich testach. Każdy test dostaje pusty magazyn, więc sesja z jednego testu nie przecieka do drugiego. Utwórz `test/flutter_test_config.dart`:

```dart
// plik: test/flutter_test_config.dart
import 'dart:async';

import 'package:flutter_test/flutter_test.dart';
import 'package:shared_preferences_platform_interface/in_memory_shared_preferences_async.dart';
import 'package:shared_preferences_platform_interface/shared_preferences_async_platform_interface.dart';

/// Wspólne dla wszystkich testów: shared_preferences w pamięci, puste
/// przed każdym testem. Bez tego SharedPreferencesAsync() rzuca StateError.
Future<void> testExecutable(FutureOr<void> Function() testMain) async {
  setUp(() {
    SharedPreferencesAsyncPlatform.instance =
        InMemorySharedPreferencesAsync.empty();
  });
  await testMain();
}
```

Druga zmiana dotyczy wszystkich testów, które pompują cały korzeń aplikacji. Zaraz po `pumpWidget` widać ekran startu, bo sesja wczytuje się z magazynu. Pole e-maila pojawi się dopiero po `pumpAndSettle`. W `test/ui/aplikacja_test.dart` (w funkcji `uruchom` i w teście `po angielsku`) oraz w `test/ui/cwiczenia_test.dart` zaraz po `pumpWidget` dochodzi:

```dart nocheck
    // Najpierw ekran startu: sesja wczytuje się z magazynu.
    await tester.pumpAndSettle();
```

### Atrapa z odświeżaniem tokenów

Atrapa serwera z modułu 2.2 przyjmowała zawsze ten sam token. Teraz wydaje przy każdym logowaniu i odświeżeniu nową parę (`token1`, `odswiezajacy1`, potem `token2`…), odpowiada na `POST /api/auth/refresh` i ma dwie metody do symulowania czasu i innych urządzeń: `wygasToken()` (token dostępu przestaje działać, odświeżenie się uda) i `zakonczSesje()` (nie działa ani token dostępu, ani odświeżający). Zmień `test/atrapa_serwera.dart`:

```diff
   /// Metoda i ścieżka każdego zapytania, np. `GET /api/projects`.
   final zapytania = <String>[];
 
+  /// Ważne tokeny; null: brak ważnego (wygasł albo sesja się skończyła).
+  String? _token;
+  String? _odswiezajacy;
+  var _numerTokenu = 0;
+
+  /// Minęło 15 minut: token dostępu wygasł, ale odświeżenie się uda.
+  void wygasToken() => _token = null;
+
+  /// Sesję zakończono na innym urządzeniu: odświeżenie też się nie uda.
+  void zakonczSesje() => _token = _odswiezajacy = null;
+
   void dodajZadanie(String tytul, {bool zrobione = false}) {
     final id = _noweId++;
     zadania[id] = _zadanie(id, tytul, zrobione, 1);
 …
     if ((metoda, sciezka) case ('POST', ['api', 'auth', 'login'])) {
       final dane = jsonDecode(zapytanie.body) as Map;
       return dane['password'] == haslo
-          ? odpowiedzJson({
-              'tokenType': 'Bearer',
-              'accessToken': 'token',
-              'refreshToken': 'odswiezajacy',
-              'expiresIn': 900,
-            })
+          ? _noweTokeny()
           : odpowiedzProblem(401, 'Zły e-mail lub hasło');
     }
-    if (zapytanie.headers['authorization'] != 'Bearer token') {
+    if ((metoda, sciezka) case ('POST', ['api', 'auth', 'refresh'])) {
+      // Rotacja: każde odświeżenie unieważnia poprzedni token odświeżający.
+      final dane = jsonDecode(zapytanie.body) as Map;
+      return _odswiezajacy != null && dane['refreshToken'] == _odswiezajacy
+          ? _noweTokeny()
+          : odpowiedzProblem(401, 'Sesja wygasła');
+    }
+    if (_token == null ||
+        zapytanie.headers['authorization'] != 'Bearer $_token') {
       return odpowiedzProblem(401, 'Unauthorized');
     }
     return switch ((metoda, sciezka)) {
 …
             : http.Response('', 204),
       _ => odpowiedzProblem(404, 'Nie ma'),
     };
+  }
+
+  http.Response _noweTokeny() {
+    _numerTokenu++;
+    _token = 'token$_numerTokenu';
+    _odswiezajacy = 'odswiezajacy$_numerTokenu';
+    return odpowiedzJson({
+      'tokenType': 'Bearer',
+      'accessToken': _token,
+      'refreshToken': _odswiezajacy,
+      'expiresIn': 900,
+    });
   }
 
   /// Kursor to po prostu id ostatniego zadania poprzedniej strony.
```

<details><summary>Pełny plik po zmianach: <code>test/atrapa_serwera.dart</code> (147 linii)</summary>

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
    if ((metoda, sciezka) case ('POST', ['api', 'auth', 'login'])) {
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
      ('POST', ['api', 'projects', '1', 'tasks']) => _utworz(zapytanie),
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

  http.Response _utworz(http.Request zapytanie) {
    final dane = jsonDecode(zapytanie.body) as Map;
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

### Testy sesji i przekierowań

`test/ui/sesja_test.dart` sprawdza scenariusze z sekcji 8 na atrapie. Ponowne uruchomienie aplikacji to w teście zamiana drzewa na `SizedBox` (cały `ProviderScope` znika razem z pamięcią) i ponowne `pumpWidget`. Zostaje tylko magazyn w pamięci z `flutter_test_config.dart`, jak plik na dysku. Funkcja `idz` sięga po router przez kontener z `ProviderScope.containerOf`, żeby przejść pod dowolny adres, jak użytkownik, który wpisuje go w przeglądarce:

<details><summary>Pełny plik: <code>test/ui/sesja_test.dart</code> (128 linii)</summary>

```dart
// plik: test/ui/sesja_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/ui/aplikacja.dart';
import 'package:tablica/ui/nawigacja/trasy.dart';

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

/// Router z kontenera, w którym działa aplikacja.
void idz(WidgetTester tester, String adres) =>
    ProviderScope.containerOf(tester.element(find.byType(AplikacjaTablicy)))
        .read(routerProvider)
        .go(adres);

void main() {
  testWidgets('sesja przetrwa ponowne uruchomienie', (tester) async {
    final serwer = AtrapaSerwera();
    await uruchom(tester, serwer);
    await zaloguj(tester);
    expect(find.text('Zalogowano jako ala@example.com'), findsOneWidget);

    // Zamknięcie aplikacji: znika cały ProviderScope razem z pamięcią.
    await tester.pumpWidget(const SizedBox());
    await uruchom(tester, serwer);
    expect(find.text('Zalogowano jako ala@example.com'), findsOneWidget);
    expect(serwer.zapytania.where((z) => z == 'POST /api/auth/login'), [
      'POST /api/auth/login',
    ]);
  });

  testWidgets('wygasły token: odświeżenie w tle, bez wylogowania', (
    tester,
  ) async {
    final serwer = AtrapaSerwera();
    await uruchom(tester, serwer);
    await zaloguj(tester);

    serwer.wygasToken();
    await tester.tap(find.byTooltip('Odśwież'));
    await tester.pumpAndSettle();
    expect(find.text('Dom'), findsOneWidget);
    expect(serwer.zapytania, contains('POST /api/auth/refresh'));
  });

  testWidgets('koniec sesji: logowanie z komunikatem i powrót na miejsce', (
    tester,
  ) async {
    final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    await uruchom(tester, serwer);
    await zaloguj(tester);
    await tester.tap(find.text('Dom'));
    await tester.pumpAndSettle();

    serwer.zakonczSesje(); // np. „wyloguj wszędzie” na innym urządzeniu
    await tester.tap(find.byTooltip('Odśwież'));
    await tester.pumpAndSettle();
    expect(find.text('Sesja wygasła. Zaloguj się ponownie.'), findsOneWidget);
    expect(find.text('Mleko'), findsNothing);

    await zaloguj(tester);
    expect(find.text('Mleko'), findsOneWidget); // z powrotem w projekcie Dom
  });

  testWidgets('wylogowanie to nie wygaśnięcie', (tester) async {
    await uruchom(tester, AtrapaSerwera());
    await zaloguj(tester);
    await tester.tap(find.byTooltip('Wyloguj'));
    await tester.pumpAndSettle();
    expect(find.text('Logowanie'), findsOneWidget);
    expect(find.text('Sesja wygasła. Zaloguj się ponownie.'), findsNothing);
  });

  testWidgets('nieznany adres i nieznany projekt', (tester) async {
    await uruchom(tester, AtrapaSerwera());
    await zaloguj(tester);

    idz(tester, '/projekty/abc');
    await tester.pumpAndSettle();
    expect(find.text('Nie ma takiej strony'), findsOneWidget);
    expect(
      find.text('Adres /projekty/abc nie prowadzi do żadnego ekranu.'),
      findsOneWidget,
    );

    idz(tester, '/projekty/99');
    await tester.pumpAndSettle();
    expect(
      find.text('Nie ma takiego projektu albo nie masz do niego dostępu'),
      findsOneWidget,
    );

    await tester.tap(find.byType(BackButton));
    await tester.pumpAndSettle();
    expect(find.text('Projekty'), findsOneWidget);
  });

  testWidgets('bez sesji każdy adres prowadzi do logowania', (tester) async {
    await uruchom(tester, AtrapaSerwera()..dodajZadanie('Mleko'));
    idz(tester, '/projekty/1');
    await tester.pumpAndSettle();
    expect(find.text('Logowanie'), findsOneWidget);

    await zaloguj(tester);
    expect(find.text('Mleko'), findsOneWidget);
  });
}
```

</details>

Funkcję `przekierowanie` sprawdza osobny plik, bez widgetów. Stany sesji to stałe `AsyncData`, `AsyncLoading` i `AsyncError`:

```dart
// plik: test/ui/trasy_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:tablica/sesja/sesja.dart';
import 'package:tablica/ui/nawigacja/trasy.dart';

String? dokad(AsyncValue<StanSesji> sesja, String adres) =>
    przekierowanie(sesja, Uri.parse(adres));

void main() {
  const ala = AsyncData<StanSesji>(Zalogowany('ala@example.com'));
  const brak = AsyncData<StanSesji>(BrakSesji());
  const wygasla = AsyncData<StanSesji>(SesjaWygasla());
  const wczytywanie = AsyncLoading<StanSesji>();

  test('sesja się wczytuje: ekran startu, cel zapamiętany', () {
    expect(dokad(wczytywanie, '/projekty/1'), '/start?dalej=%2Fprojekty%2F1');
    expect(dokad(wczytywanie, '/start?dalej=%2Fprojekty%2F1'), isNull);
  });

  test('bez sesji: logowanie, z celem', () {
    expect(dokad(brak, '/projekty/1'), '/logowanie?dalej=%2Fprojekty%2F1');
    expect(dokad(wygasla, '/projekty'), '/logowanie?dalej=%2Fprojekty');
    expect(
      dokad(brak, '/start?dalej=%2Fprojekty%2F1'),
      '/logowanie?dalej=%2Fprojekty%2F1',
    );
    expect(dokad(brak, '/logowanie'), isNull);
    expect(dokad(brak, '/logowanie/serwer'), isNull);
  });

  test('zalogowany: z logowania do celu, inne adresy bez zmian', () {
    expect(dokad(ala, '/logowanie?dalej=%2Fprojekty%2F1'), '/projekty/1');
    expect(dokad(ala, '/logowanie'), '/projekty');
    expect(dokad(ala, '/start'), '/projekty');
    expect(dokad(ala, '/projekty/1'), isNull);
    // Cel spoza aplikacji jest ignorowany.
    expect(dokad(ala, '/logowanie?dalej=https://zly.example'), '/projekty');
    expect(dokad(ala, '/logowanie?dalej=//zly.example'), '/projekty');
  });

  test('błąd wczytywania sesji: jak bez sesji', () {
    final blad = AsyncError<StanSesji>(Exception('magazyn'), StackTrace.empty);
    expect(dokad(blad, '/projekty'), '/logowanie?dalej=%2Fprojekty');
  });
}
```

W projekcie jest jeszcze `test/dane/tokeny_test.dart`: tokeny zapisane w jednym kontenerze są widoczne w nowym, a `write(null)` wysyła zdarzenie do `usuniete`. Całość:

```console
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 8.3s)
$ flutter test
…
00:05 +30: All tests passed!
```

Układ `lib/` po tym module:

```
lib/
├── dane/
│   ├── preferencje.dart         preferencjeProvider (nowy)
│   ├── tokeny.dart              MagazynTokenow, magazynTokenowProvider (nowy)
│   └── …                        api.dart: tokens: magazyn tokenów
├── domena/                      bez zmian
├── l10n/
├── sesja/
│   └── sesja.dart               StanSesji, sesjaProvider (AsyncNotifier)
├── ui/
│   ├── nawigacja/
│   │   ├── ekrany.dart          EkranStartu, EkranNieZnaleziono
│   │   └── trasy.dart           routerProvider, przekierowanie
│   ├── projekty/
│   │   └── projekty.dart        projektyProvider, projektProvider(id)
│   ├── zadania/
│   │   └── ekran_zadan.dart     EkranZadan(projektId), WidokZadan, …
│   ├── aplikacja.dart           AplikacjaTablicy (MaterialApp.router)
│   └── …
├── wspolne/
└── main.dart
```

## Ćwiczenia

### Ćwiczenie 1: Router w `build` (Znajdź błąd)

Ktoś uznał, że provider routera to przesada, i zbudował router w korzeniu aplikacji:

```dart nocheck
  Widget build(BuildContext context, WidgetRef ref) {
    final sesja = ref.watch(sesjaProvider);
    return MaterialApp.router(
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      routerConfig: GoRouter(
        redirect: (context, state) => przekierowanie(sesja, state.uri),
```

Trasy są takie same jak w `routerProvider`. Przekierowania działają: bez sesji widać logowanie, po zalogowaniu projekty. Użytkownik bez sesji otwiera jednak link do `/projekty/1`. Gdzie wyląduje po zalogowaniu i dlaczego?

<details>
<summary>Odpowiedź</summary>

Na liście projektów, a nie w projekcie Dom. Logowanie zmienia sesję, `ref.watch` przebudowuje korzeń, a `build` tworzy **nowy** `GoRouter`. Nowy router nic nie wie o adresie `/logowanie?dalej=%2Fprojekty%2F1`, pod którym był stary: zaczyna od adresu startowego `/`, który prowadzi na `/projekty`. Cel z `dalej` przepada razem ze starym routerem, a stary router nie zostaje nawet zwolniony (`dispose`). Test `moduł 2.3, ćwiczenie 1: router w build gubi cel` w `test/ui/cwiczenia_test.dart` odtwarza ten scenariusz.

`routerProvider` tworzy router raz, a zmianę sesji przekazuje mu przez `refreshListenable`. Router zostaje ten sam, więc pamięta adres i parametr `dalej`.

</details>

### Ćwiczenie 2: Zgubiony laptop (Pytanie)

Ala zgubiła laptopa z zalogowaną aplikacją `tablica` na macOS. Tokeny leżą w pliku preferencji jawnym tekstem. Co może zrobić Ala z innego komputera? Co się stanie, jeśli znalazca skopiuje token odświeżający i użyje go, zanim Ala zareaguje, a potem aplikacja na laptopie spróbuje odświeżyć tokeny tym samym tokenem?

<details>
<summary>Odpowiedź</summary>

Ala loguje się na innym urządzeniu i kończy sesję laptopa: `taskboard_client sessions` pokazuje listę sesji z nazwami urządzeń (stąd `nazwaUrzadzenia()` z modułu 2.2), a `session-rm <id>` kończy wybraną. `logout-all` kończy wszystkie. Serwer sprawdza aktywność sesji przy każdym zapytaniu, więc nawet ważny jeszcze token dostępu przestaje działać od razu, a token odświeżający nie da nowej pary.

Gdy znalazca użyje tokenu odświeżającego pierwszy, dostanie nową parę, a stary token stanie się zużyty. Kiedy aplikacja na laptopie spróbuje odświeżyć tokeny tym starym tokenem, serwer rozpozna ponowne użycie i unieważni całą sesję, także parę znalazcy (moduł 4.3 backendu). Aplikacja zobaczy `401` przy odświeżeniu i przejdzie w stan `SesjaWygasla`. Rotacja nie chroni przed samym skopiowaniem, ale ogranicza czas, przez który skradziony token jest użyteczny.

</details>

### Ćwiczenie 3: Uszkodzony zapis (Znajdź błąd)

Pierwsza wersja `MagazynTokenow.read` nie miała `_zJsona`:

```diff
     if (!_wczytane) {
-      _tokeny = _zJsona(json);
+      _tokeny = json == null
+          ? null
+          : TokenPair.fromJson(jsonDecode(json) as Map<String, Object?>);
       _wczytane = true;
     }
```

W preferencjach jest e-mail i ucięty zapis tokenów `{"accessToken": "a"`. Co zobaczy użytkownik po uruchomieniu i co, gdy spróbuje się zalogować? Napisz test (po angielsku), który to sprawdza.

<details>
<summary>Rozwiązanie referencyjne</summary>

Po uruchomieniu ekran logowania: `jsonDecode` rzuca `FormatException`, `build` sesji kończy się błędem, a `przekierowanie` traktuje `sesja.hasError` jak brak sesji. Do tego miejsca wszystko wygląda dobrze. Logowanie jednak nigdy się nie uda: `TaskboardApi` czyta tokeny przed **każdym** zapytaniem, także przed `POST /api/auth/login`, a `read` rzuca ten sam wyjątek. Ekran logowania łapie go jako `Exception` i pokazuje „Could not connect to the server”, choć serwer działa. Użytkownik nie ma jak wyjść z tej sytuacji, bo uszkodzony zapis zostaje w preferencjach. Z `_zJsona` odczyt daje `null`, a logowanie nadpisuje zapis.

```dart nocheck
    final preferencje = SharedPreferencesAsync();
    await preferencje.setString('email', 'ala@example.com');
    await preferencje.setString('tokeny', '{"accessToken": "a"');
```

Pełny test `moduł 2.3, ćwiczenie 3: uszkodzony zapis sesji` jest w `test/ui/cwiczenia_test.dart`: zapisuje dane jak wyżej (magazyn w pamięci z `flutter_test_config.dart`), uruchamia aplikację, sprawdza przycisk „Log in”, loguje się i sprawdza „Logged in as ala@example.com”. Z wersją bez `_zJsona` ostatnie sprawdzenie zawodzi, a na ekranie jest „Could not connect to the server”.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `TokenStore` (`read`, `write`) | gdzie `TaskboardApi` trzyma tokeny | własny magazyn: trwały, ze zdarzeniami |
| `SharedPreferencesAsync` | trwały zapis klucz–wartość, bez pamięci podręcznej | małe dane; jawnym tekstem |
| `flutter_secure_storage` | pęk kluczy / Secret Service | aplikacja podpisana kontem deweloperskim |
| `StreamController<void>.broadcast()` | zdarzenie bez danych dla wielu słuchaczy | „tokeny zniknęły” |
| `sealed class StanSesji` | zamknięty zbiór stanów, `switch` bez `default` | stany z różnymi danymi |
| `AsyncNotifier` z `build` czytającym magazyn | stan wczytywany na starcie | sesja, ustawienia |
| `ValueNotifier` + `ref.listen(…, fireImmediately: true)` | most z providera do `Listenable` | `refreshListenable` routera |
| `GoRouter(redirect: …)` | adres dozwolony albo inny | sesja, uprawnienia |
| `?dalej=` | cel zapamiętany na czas logowania | linki i wygaśnięcie sesji |
| `errorBuilder:` | własna, przetłumaczona strona nieznanego adresu | zawsze |
| `AsyncValue(:final value, hasValue: true)` | dane obecne, także `null` | wartość typu `T?` |
| `test/flutter_test_config.dart` | wspólne przygotowanie wszystkich testów | magazyn w pamięci |
| `InMemorySharedPreferencesAsync.empty()` | `shared_preferences` w pamięci | testy |

## Podsumowanie

1. Tokeny trafiają do `shared_preferences`, bo działają bez konta deweloperskiego na macOS, w przeglądarce i na Linuksie. Na desktopie leżą jawnym tekstem; ryzyko ogranicza rotacja tokenu odświeżającego i zdalne kończenie sesji. Aplikacja podpisana kontem deweloperskim powinna używać pęku kluczy, co zmienia jedną klasę.
2. `MagazynTokenow` implementuje `TokenStore`: trzyma tokeny w pamięci i w preferencjach, znosi uszkodzony zapis i zgłasza usunięcie tokenów w strumieniu `usuniete`.
3. Sesja to `AsyncNotifier` ze stanem `sealed`: `BrakSesji`, `Zalogowany(email)`, `SesjaWygasla`. Wczytuje się z magazynu na starcie.
4. Usunięcie tokenów, gdy nikt się nie wylogował, oznacza koniec sesji na serwerze. `wyloguj` zmienia stan przed usunięciem tokenów, żeby te dwie sytuacje się nie myliły.
5. Router żyje w providerze `keepAlive`. Zmiany sesji docierają do niego przez `ValueNotifier` i `refreshListenable`, a nie przez `ref.watch`, które tworzyłoby nowy router.
6. `przekierowanie` to czysta funkcja stanu sesji i adresu: łatwa do przetestowania, z celem w parametrze `dalej`, przepuszczająca tylko adresy wewnątrz aplikacji.
7. Testy dostają magazyn w pamięci z `flutter_test_config.dart`, a atrapa serwera wydaje, odświeża i unieważnia tokeny.
