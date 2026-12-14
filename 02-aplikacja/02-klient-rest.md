---
id: "2.2"
title: "Klient REST: logowanie, projekty i zadania"
difficulty: "intermediate"
section: "02-aplikacja"
prerequisites:
  - "Warstwy aplikacji i providery infrastruktury"
---

# 2.2 Klient REST: logowanie, projekty i zadania

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Warstwy aplikacji i providery infrastruktury](01-warstwy.md); [Rodziny i cykl życia](../01-podstawy/04-rodziny-cykl-zycia.md); z tutorialu backendu [Optimistic locking](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/03-sqlite/04-optimistic-locking.md)
- **Cele nauki:**
  1. Założyć konta i dane testowe klientem CLI serwera
  2. Trzymać zalogowanego użytkownika w providerze sesji i przełączać ekrany na podstawie jego stanu
  3. Pobierać projekty i zadania z serwera, z rodziną po identyfikatorze projektu i stronicowaniem przez kursor
  4. Dodawać, przełączać i usuwać zadania przez notifier, z obsługą konfliktu wersji
  5. Testować całą aplikację na atrapie serwera zbudowanej na `MockClient`

---

Po [module 2.1](01-warstwy.md) aplikacja umie zapytać serwer o wersję API. Na tym kończą się endpointy, które działają bez logowania: projekty i zadania wymagają tokenu, a token daje tylko logowanie. Dlatego ten moduł zaczyna od kont na serwerze i minimalnej sesji, a dopiero potem buduje ekrany, dla których powstała cała aplikacja.

Zbudujesz trzy ekrany: logowanie, listę projektów i zadania projektu. Lista zadań przychodzi stronami, a każda zmiana zadania wysyła na serwer wersję, którą widział użytkownik. Gdy ktoś zmienił zadanie w międzyczasie, serwer odpowiada `409`, a aplikacja pokazuje komunikat i aktualny stan zadania. Sesja jest celowo najprostsza z możliwych: tokeny żyją w pamięci, więc odświeżenie strony wylogowuje. Trwałą sesję, jej wygasanie i router zbudujesz w [module 2.3](03-sesja.md).

## 1. Konta i dane na serwerze

Serwer nie ma danych startowych: konta zakłada się przez API. Najwygodniej robi to klient wiersza poleceń z tutorialu backendu (moduł [4.2](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/04-security/02-hasla-konta.md) i [4.3](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/04-security/03-tokeny.md)). Domyślnie łączy się z `http://localhost:8080`, czyli z serwerem do ćwiczeń z modułu 2.1. Tokeny zapisuje w pliku wskazanym przez zmienną `TASKBOARD_SESSION`, więc dwa terminale z różnymi plikami to dwaj zalogowani użytkownicy, Ala i Olek. Polecenia uruchamiasz w katalogu głównym workspace (`taskboard`). Prefiks `[ala]` oznacza terminal z `export TASKBOARD_SESSION=/tmp/ala.json`, a `[olek]` terminal z `/tmp/olek.json`.

Jeśli konta Ali i Olka zostały ci z tutorialu backendu, pomiń rejestrację i zaloguj się ich hasłami. Ponowna rejestracja zajętego adresu kończy się tym samym komunikatem co nowa, ale konto się nie zmienia (moduł 4.2 backendu).

Rejestracja Ali. Hasło idzie przez `echo` tylko dla czytelności przykładu:

```console
[ala] $ echo 'długie hasło ali' | dart run taskboard_client register ala@example.com
Sprawdź skrzynkę e-mail, żeby dokończyć rejestrację.
```

Serwer do ćwiczeń nie wysyła poczty, tylko zapisuje wiadomości w katalogu `packages/taskboard_server/data/outbox/`. Najnowszy plik zawiera link z tokenem:

```
To: ala@example.com
Subject: Potwierdź adres e-mail

Kliknij: http://localhost:8080/verify-email?token=dUadcPyXqnluLnZ-xHrIjfXoAV5AFpD5KEylU2sjK2o
Link jest ważny 24 godziny.
```

Potwierdzenie adresu, logowanie, dwa projekty i pięć zadań, z których dwa są zrobione:

```console
[ala] $ dart run taskboard_client verify-email dUadcPyXqnluLnZ-xHrIjfXoAV5AFpD5KEylU2sjK2o
Adres e-mail potwierdzony
[ala] $ echo 'długie hasło ali' | dart run taskboard_client login ala@example.com --device=terminal
Zalogowano jako ala@example.com
[ala] $ dart run taskboard_client project-add Dom
Utworzono projekt 1: Dom
[ala] $ dart run taskboard_client project-add Praca
Utworzono projekt 2: Praca
[ala] $ dart run taskboard_client task-add 1 Mleko
1	[ ] Mleko  v1
[ala] $ dart run taskboard_client task-add 1 Chleb
2	[ ] Chleb  v1
[ala] $ dart run taskboard_client task-add 1 'Umyć okna'
3	[ ] Umyć okna  v1
[ala] $ dart run taskboard_client task-add 1 'Zapłacić rachunki'
4	[ ] Zapłacić rachunki  v1
[ala] $ dart run taskboard_client task-add 1 'Odebrać paczkę'
5	[ ] Odebrać paczkę  v1
[ala] $ dart run taskboard_client task-done 2
2	[x] Chleb  v2
[ala] $ dart run taskboard_client task-done 4
4	[x] Zapłacić rachunki  v2
```

Olek dostaje w projekcie Dom rolę `viewer`, czyli tylko odczyt. Przyda się do sprawdzenia, jak aplikacja traktuje role:

```console
[olek] $ echo 'długie hasło olka' | dart run taskboard_client register olek@example.com
Sprawdź skrzynkę e-mail, żeby dokończyć rejestrację.
[ala] $ dart run taskboard_client member-add 1 olek@example.com viewer
olek@example.com ma teraz rolę viewer
```

Potwierdź też adres Olka, tak jak Ali, tokenem z jego wiadomości w `outbox`.

## 2. Sesja w pamięci

Kto jest zalogowany, musi wiedzieć cała aplikacja: korzeń wybiera na tej podstawie pierwszy ekran, a lista projektów zależy od użytkownika. To stan globalny, więc trafia do providera, a nie do stanu ekranu logowania.

Sesja w tym module wie tylko jedno: e-mail zalogowanego użytkownika albo `null`. Tokeny trzyma `TaskboardApi`: `login` zapisuje je w swoim `TokenStore`, a potem sam dokłada token do żądań. Notifier `Sesja` nie musi więc trzymać niczego poza tym, co pokazuje interfejs.

- `zaloguj` woła `api.login` z nazwą urządzenia, czeka na serwer, a dopiero potem ustawia stan. Gdy serwer odrzuci dane, `login` rzuca `ApiException`, stan zostaje `null`, a błąd trafia do ekranu logowania. To ten sam wzorzec co w metodach `AsyncNotifier` z [modułu 1.3](../01-podstawy/03-async-notifier.md#5-asyncnotifier-dane-z-serwera-które-użytkownik-zmienia): najpierw serwer, potem stan, a błąd leci do wywołującego.
- `wyloguj` woła `api.logout`, który usuwa tokeny lokalnie nawet wtedy, gdy serwer nie odpowiada. Wyjątek z tego wywołania nie ma znaczenia dla użytkownika, więc notifier go połyka i zawsze ustawia `null`.
- `normalizeEmail` z pakietu wspólnego zapisuje adres tak, jak robi to serwer: bez spacji i małymi literami.

Stan to zwykły `String?`, a nie `AsyncValue`. Logowanie trwa, ale to „trwa” jest stanem jednego przycisku, nie całej aplikacji, i zostaje w ekranie logowania. Sesja ma `keepAlive: true`, bo żyje przez cały czas działania aplikacji, także wtedy, gdy nikt jej chwilowo nie obserwuje. Utwórz `lib/sesja/sesja.dart`:

```dart
// plik: lib/sesja/sesja.dart
import 'package:flutter/foundation.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../dane/api.dart';

part 'sesja.g.dart';

/// Kto jest zalogowany: e-mail albo null. Tokeny trzyma TaskboardApi,
/// na razie tylko w pamięci (moduł 2.3 to zmieni).
@Riverpod(keepAlive: true)
class Sesja extends _$Sesja {
  @override
  String? build() => null;

  Future<void> zaloguj(String email, String haslo) async {
    await ref
        .read(apiProvider)
        .login(
          LoginRequest(
            Credentials(email: email, password: haslo),
            device: nazwaUrzadzenia(),
          ),
        );
    if (!ref.mounted) return;
    state = normalizeEmail(email);
  }

  Future<void> wyloguj() async {
    try {
      await ref.read(apiProvider).logout();
    } on Exception {
      // Serwer nie odpowiedział, ale TaskboardApi i tak usunął tokeny.
    }
    if (!ref.mounted) return;
    state = null;
  }
}

/// Nazwa na liście sesji użytkownika (taskboard_client sessions).
String nazwaUrzadzenia() =>
    'Tablica (${kIsWeb ? 'web' : defaultTargetPlatform.name})';
```

Nazwa urządzenia pojawia się na liście sesji konta, z platformą odczytaną przez `kIsWeb` i `defaultTargetPlatform`. Po zalogowaniu się z przeglądarki klient CLI pokaże:

```console
[ala] $ dart run taskboard_client sessions
* 1	terminal	ostatnio: 2026-12-14T13:16:24.618178Z
  3	Tablica (web)	ostatnio: 2026-12-14T12:59:34.017055Z
```

## 3. Bramka sesji

Który ekran pokazać na starcie, zależy od sesji: bez niej logowanie, z nią projekty. Aplikacja z modułu 9.2 backendu przechodziła między nimi przez `Navigator.pushReplacement` po udanym logowaniu i z powrotem po wylogowaniu. Każde miejsce, które kończy sesję, musiało pamiętać o nawigacji.

Z providerem sesji wystarczy jeden widget, który ją obserwuje i zwraca właściwy ekran. `BramkaSesji` stoi w `home` korzenia aplikacji. Logowanie zmienia stan sesji, bramka się przebudowuje i zamiast `EkranLogowania` zwraca `EkranProjektow`. Nikt nie woła `Navigator`, a ekran logowania nie musi wiedzieć, dokąd prowadzi. Wylogowanie działa tak samo w drugą stronę. Ekran serwera z modułu 2.1 przestaje być pierwszym ekranem, ale zostaje dostępny z paska ekranu logowania.

Zmień `lib/ui/aplikacja.dart`:

```diff
+import 'package:flutter_riverpod/flutter_riverpod.dart';
 import 'package:material_ui/material_ui.dart';
 
 import '../l10n/app_localizations.dart';
+import '../sesja/sesja.dart';
 import '../wspolne/motyw.dart';
 import '../wspolne/rama.dart';
-import 'serwer/ekran_serwera.dart';
+import 'logowanie/ekran_logowania.dart';
+import 'projekty/ekran_projektow.dart';
 
 /// Korzeń aplikacji: motywy, języki i pierwszy ekran.
 class AplikacjaTablicy extends StatelessWidget {
 …
       supportedLocales: AppLocalizations.supportedLocales,
       locale: jezykUruchomienia(),
       debugShowCheckedModeBanner: false,
-      home: const EkranSerwera(),
+      home: const BramkaSesji(),
     );
   }
 }
+
+/// Bez sesji logowanie, z sesją projekty. Moduł 2.3 zastąpi to routerem.
+class BramkaSesji extends ConsumerWidget {
+  const BramkaSesji({super.key});
+
+  @override
+  Widget build(BuildContext context, WidgetRef ref) {
+    final zalogowany = ref.watch(sesjaProvider) != null;
+    return zalogowany ? const EkranProjektow() : const EkranLogowania();
+  }
+}
```

<details><summary>Pełny plik po zmianach: <code>lib/ui/aplikacja.dart</code> (40 linii)</summary>

```dart
// plik: lib/ui/aplikacja.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../l10n/app_localizations.dart';
import '../sesja/sesja.dart';
import '../wspolne/motyw.dart';
import '../wspolne/rama.dart';
import 'logowanie/ekran_logowania.dart';
import 'projekty/ekran_projektow.dart';

/// Korzeń aplikacji: motywy, języki i pierwszy ekran.
class AplikacjaTablicy extends StatelessWidget {
  const AplikacjaTablicy({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      onGenerateTitle: (context) => context.l10n.tytulAplikacji,
      theme: motyw(Brightness.light),
      darkTheme: motyw(Brightness.dark),
      themeMode: trybMotywuUruchomienia(),
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      locale: jezykUruchomienia(),
      debugShowCheckedModeBanner: false,
      home: const BramkaSesji(),
    );
  }
}

/// Bez sesji logowanie, z sesją projekty. Moduł 2.3 zastąpi to routerem.
class BramkaSesji extends ConsumerWidget {
  const BramkaSesji({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final zalogowany = ref.watch(sesjaProvider) != null;
    return zalogowany ? const EkranProjektow() : const EkranLogowania();
  }
}
```

</details>

Bramka obsługuje tylko ekran w `home`. Ekrany otwarte na nim przez `Navigator.push` (np. zadania projektu) zostałyby na stosie po zmianie sesji, dlatego w tym module wylogować się można tylko z listy projektów. Ogólne rozwiązanie, router z przekierowaniem zależnym od sesji, przyniesie [moduł 2.3](03-sesja.md).

## 4. Ekran logowania i komunikaty o błędach

Teksty błędów będą potrzebne na każdym ekranie, więc trafiają do wspólnego pliku `lib/ui/komunikaty.dart`. Funkcja `opisBledu` zamienia wyjątek na zdanie z ARB:

```dart nocheck
String opisBledu(BuildContext context, Object blad) => switch (blad) {
  KonfliktWersji() => context.l10n.zadaniaKonflikt,
  ApiException(status: 401) => context.l10n.bladSesjaWygasla,
  ApiException(:final status) => context.l10n.serwerBladOdpowiedzi(status),
  _ => context.l10n.serwerBrakPolaczenia,
};
```

Komunikat pochodzi z ARB, a nie z pola `detail` odpowiedzi serwera, bo serwer mówi tylko po polsku, a aplikacja w dwóch językach. Czy i kiedy pokazywać tekst serwera, rozstrzygnie [moduł 2.4](04-bledy.md); na razie wystarcza status. Kolejność gałęzi ma znaczenie: wzorzec `ApiException(status: 401)` jest bardziej szczegółowy niż `ApiException(:final status)`, więc musi stać przed nim.

Funkcja `zapisz` to znany z modułu 1.3 sposób na błędy akcji użytkownika: czeka na akcję, a gdy ta rzuci wyjątek, pokazuje SnackBar. Łapie `Exception`, a nie wszystko: błąd programisty (`Error`, np. `StateError`) ma się ujawnić, a nie zamienić w komunikat „brak połączenia”. `WidokBledu` to ikona, tytuł, opis błędu i przycisk ponowienia, dla błędów ładowania list. Utwórz `lib/ui/komunikaty.dart`:

```dart
// plik: lib/ui/komunikaty.dart
import 'package:material_ui/material_ui.dart';

import '../domena/model.dart';
import '../domena/repozytoria.dart';
import '../wspolne/rama.dart';

/// Błąd jako zdanie dla użytkownika. Moduł 2.4 rozbuduje tę listę.
String opisBledu(BuildContext context, Object blad) => switch (blad) {
  KonfliktWersji() => context.l10n.zadaniaKonflikt,
  ApiException(status: 401) => context.l10n.bladSesjaWygasla,
  ApiException(:final status) => context.l10n.serwerBladOdpowiedzi(status),
  _ => context.l10n.serwerBrakPolaczenia,
};

/// Wykonuje akcję; gdy się nie uda, pokazuje SnackBar z opisem błędu.
Future<void> zapisz(BuildContext context, Future<void> Function() akcja) async {
  try {
    await akcja();
  } on Exception catch (blad) {
    if (!context.mounted) return;
    ScaffoldMessenger.of(context)
        .showSnackBar(SnackBar(content: Text(opisBledu(context, blad))));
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

Ekran logowania to `ConsumerStatefulWidget`: kontrolery pól i flaga `_trwa`, która wyłącza przycisk na czas logowania, są stanem lokalnym widgetu, a do sesji sięga przez `ref`. Jedno miejsce wymaga uwagi. `401` przy logowaniu oznacza złe dane, a nie wygasłą sesję, więc ekran sprawdza ten przypadek sam, a resztę oddaje `opisBledu`:

```dart nocheck
    } on Exception catch (blad) {
      if (!mounted) return;
      // 401 przy logowaniu to złe dane, a nie wygasła sesja.
      final komunikat = switch (blad) {
        ApiException(status: 401) => context.l10n.logowanieZleDane,
        _ => opisBledu(context, blad),
      };
```

Po udanym logowaniu metoda nie robi nic: bramka zamienia ekran na listę projektów, a ten widget znika z drzewa. Dlatego blok `finally` sprawdza `mounted`, zanim zawoła `setState`. Utwórz `lib/ui/logowanie/ekran_logowania.dart`:

<details><summary>Pełny plik: <code>lib/ui/logowanie/ekran_logowania.dart</code> (101 linii)</summary>

```dart
// plik: lib/ui/logowanie/ekran_logowania.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../sesja/sesja.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import '../serwer/ekran_serwera.dart';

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
      // Po udanym logowaniu BramkaSesji pokaże projekty, a ten ekran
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
    return Scaffold(
      appBar: AppBar(
        title: Text(context.l10n.logowanieTytul),
        actions: [
          IconButton(
            tooltip: context.l10n.serwerTytul,
            icon: const Icon(Icons.dns_outlined),
            onPressed: () => Navigator.of(context).push(
              MaterialPageRoute<void>(builder: (_) => const EkranSerwera()),
            ),
          ),
        ],
      ),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 360),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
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

Dopisz teksty całego modułu do `lib/l10n/app_pl.arb`:

```json
  "odswiez": "Odśwież",
  "@odswiez": {"description": "Podpowiedź przycisku odświeżania listy"},
  "sprobujPonownie": "Spróbuj ponownie",
  "@sprobujPonownie": {"description": "Przycisk ponowienia po błędzie ładowania"},
  "bladSesjaWygasla": "Sesja wygasła. Zaloguj się ponownie.",
  "@bladSesjaWygasla": {"description": "Serwer odrzucił token (401) poza logowaniem (moduł 2.2)"},
  "logowanieTytul": "Logowanie",
  "@logowanieTytul": {"description": "Tytuł ekranu logowania (moduł 2.2)"},
  "logowanieEmail": "E-mail",
  "@logowanieEmail": {"description": "Pole adresu e-mail (moduł 2.2)"},
  "logowanieHaslo": "Hasło",
  "@logowanieHaslo": {"description": "Pole hasła (moduł 2.2)"},
  "logowanieZaloguj": "Zaloguj",
  "@logowanieZaloguj": {"description": "Przycisk logowania (moduł 2.2)"},
  "logowanieZleDane": "Zły e-mail lub hasło",
  "@logowanieZleDane": {"description": "Serwer odrzucił dane logowania (moduł 2.2)"},
  "projektyTytul": "Projekty",
  "@projektyTytul": {"description": "Tytuł ekranu listy projektów (moduł 2.2)"},
  "projektyWyloguj": "Wyloguj",
  "@projektyWyloguj": {"description": "Podpowiedź przycisku wylogowania (moduł 2.2)"},
  "projektyZalogowanoJako": "Zalogowano jako {email}",
  "@projektyZalogowanoJako": {"description": "Nad listą projektów (moduł 2.2)", "placeholders": {"email": {"type": "String"}}},
  "projektyPusto": "Nie masz jeszcze żadnego projektu",
  "@projektyPusto": {"description": "Pusta lista projektów (moduł 2.2)"},
  "projektyRola": "{rola, select, owner{właściciel} editor{edytor} viewer{tylko odczyt} other{{rola}}}",
  "@projektyRola": {"description": "Rola użytkownika w projekcie (moduł 2.2)", "placeholders": {"rola": {"type": "String"}}},
  "projektyBlad": "Nie udało się pobrać projektów",
  "@projektyBlad": {"description": "Błąd ładowania listy projektów (moduł 2.2)"},
  "zadaniaNowe": "Nowe zadanie",
  "@zadaniaNowe": {"description": "Pole tytułu nowego zadania (moduł 2.2)"},
  "zadaniaDodaj": "Dodaj",
  "@zadaniaDodaj": {"description": "Przycisk dodania zadania (moduł 2.2)"},
  "zadaniaUsun": "Usuń",
  "@zadaniaUsun": {"description": "Podpowiedź przycisku usuwania zadania (moduł 2.2)"},
  "zadaniaWiecej": "Pokaż więcej",
  "@zadaniaWiecej": {"description": "Przycisk następnej strony zadań (moduł 2.2)"},
  "zadaniaPusto": "Brak zadań w tym projekcie",
  "@zadaniaPusto": {"description": "Pusta lista zadań (moduł 2.2)"},
  "zadaniaBlad": "Nie udało się pobrać zadań",
  "@zadaniaBlad": {"description": "Błąd ładowania zadań projektu (moduł 2.2)"},
  "zadaniaKonflikt": "Ktoś właśnie zmienił to zadanie. Widzisz jego aktualny stan.",
  "@zadaniaKonflikt": {"description": "Konflikt wersji przy zmianie zadania (moduł 2.2)"}
```

Dopisz do `lib/l10n/app_en.arb`:

```json
  "odswiez": "Refresh",
  "sprobujPonownie": "Try again",
  "bladSesjaWygasla": "Your session has expired. Please log in again.",
  "logowanieTytul": "Log in",
  "logowanieEmail": "Email",
  "logowanieHaslo": "Password",
  "logowanieZaloguj": "Log in",
  "logowanieZleDane": "Wrong email or password",
  "projektyTytul": "Projects",
  "projektyWyloguj": "Log out",
  "projektyZalogowanoJako": "Logged in as {email}",
  "projektyPusto": "You have no projects yet",
  "projektyRola": "{rola, select, owner{owner} editor{editor} viewer{read only} other{{rola}}}",
  "projektyBlad": "Could not load projects",
  "zadaniaNowe": "New task",
  "zadaniaDodaj": "Add",
  "zadaniaUsun": "Delete",
  "zadaniaWiecej": "Show more",
  "zadaniaPusto": "No tasks in this project",
  "zadaniaBlad": "Could not load tasks",
  "zadaniaKonflikt": "Someone has just changed this task. You are seeing its current state."
```

Po zapisaniu: `flutter gen-l10n`. Klucz `projektyRola` używa formatu `select`: wybiera tekst według wartości napisu, tak jak `plural` według liczby. Rola przychodzi z serwera jako `owner`, `editor` albo `viewer` (`projekt.role.name`), a gałąź `other` jest obowiązkowa i pokazuje nieznaną wartość bez tłumaczenia.

## 5. Projekty

Lista projektów to provider z funkcji: pobiera listę z repozytorium i nie ma metod. Jedna linia jest nowa:

```dart nocheck
  // Inny użytkownik ma inne projekty: zmiana sesji przelicza listę.
  ref.watch(sesjaProvider);
```

Wyniku `ref.watch` nikt tu nie używa. Liczy się sama zależność: gdy zmieni się sesja, provider projektów przeliczy się i pobierze listę od nowa, już z tokenem nowego użytkownika. Ćwiczenie 1 pyta, czy w tej aplikacji ta linia jest w ogóle potrzebna. Provider jest `autoDispose` (`@riverpod`): lista żyje tak długo jak ekran projektów. Utwórz `lib/ui/projekty/projekty.dart`:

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
```

Ekran projektów używa wzorca z [modułu 1.3](../01-podstawy/03-async-notifier.md#7-ekran-zadań-z-serwera): pierwsza gałąź `switch` pokazuje dane, także stare podczas odświeżania, nad nimi pasek postępu, a widok błędu tylko wtedy, gdy danych nie ma i nic się nie ładuje. Przed nią stoi gałąź pustej listy, z warunkiem `when`. Kliknięcie projektu otwiera ekran zadań przez `Navigator.push` i przekazuje cały obiekt `Project`: ekran zadań potrzebuje nazwy do paska i roli do decyzji o edycji. Utwórz `lib/ui/projekty/ekran_projektow.dart`:

<details><summary>Pełny plik: <code>lib/ui/projekty/ekran_projektow.dart</code> (79 linii)</summary>

```dart
// plik: lib/ui/projekty/ekran_projektow.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../sesja/sesja.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import '../zadania/ekran_zadan.dart';
import 'projekty.dart';

class EkranProjektow extends ConsumerWidget {
  const EkranProjektow({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final projekty = ref.watch(projektyProvider);
    final email = ref.watch(sesjaProvider) ?? '';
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
                          onTap: () => Navigator.of(context).push(
                            MaterialPageRoute<void>(
                              builder: (_) => EkranZadan(projekt: projekt),
                            ),
                          ),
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

Uruchom aplikację tak jak w module 2.1 (`flutter run -d chrome --web-port 5000` przy działającym serwerze) i zaloguj się jako Ala:

![Ekran „Projekty”: „Zalogowano jako ala@example.com”, projekty „Dom” i „Praca” z rolą „właściciel”, w pasku przyciski odświeżania i wylogowania](img/m2_2_projekty.png)

## 6. Zadania projektu: rodzina, strony i zmiany

Zadania należą do projektu, więc provider jest rodziną: osobny stan dla każdego projektu. Argumentem jest `int projektId`, a nie `Project`. Z [modułu 2.1](01-warstwy.md#modele-z-pakietu-wspólnego) wiesz, że modele z pakietu wspólnego nie mają `==`: po odświeżeniu listy projektów ten sam projekt byłby nowym obiektem, a więc i nowym providerem. Identyfikator nie ma tego problemu.

Notifier `ZadaniaProjektu` z generatora dostaje `projektId` jako parametr `build` i ma go potem w polu o tej samej nazwie ([moduł 1.5](../01-podstawy/05-generator.md#4-rodziny-i-dane-asynchroniczne)). Jest `autoDispose`: po wyjściu z ekranu zadań stan znika, a powrót pobiera listę od nowa.

### Stan: wczytane strony

Serwer oddaje zadania stronami po 20 (moduł 2.1 backendu): odpowiedź ma listę `items` i `nextCursor`, kursor następnej strony albo `null` na końcu. Kursor to dla klienta nieprzezroczysty napis: aplikacja go tylko odsyła. Stan notifiera to rekord `StronaZadan` z domeny, tylko z innym znaczeniem: `zadania` to wszystkie zadania wczytane do tej pory, a `nastepna` to kursor strony, której jeszcze nie ma. `build` pobiera pierwszą stronę. `wczytajWiecej` dokleja kolejną:

```dart nocheck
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
```

Dwie rzeczy są tu celowe. Stan do zmiany (`teraz`) jest odczytywany **po** `await`, a nie przed. W czasie, gdy strona jedzie z serwera, użytkownik mógł dodać albo przełączyć zadanie, i ta zmiana jest już w `state`. Gdyby metoda zbudowała nowy stan z listy sprzed `await`, nadpisałaby ją (ćwiczenie 2). Druga rzecz to funkcja `scal` zamiast prostego doklejenia listy.

### `scal`: jedno zadanie, jedno miejsce

Dodane zadanie trafia do stanu od razu, ale na serwerze stoi na końcu listy, bo serwer sortuje po id. Jeśli wczytana jest dopiero pierwsza strona, nowe zadanie przyjdzie drugi raz z ostatnią stroną. `scal` łączy listy po id: każde zadanie występuje raz, nowsza wersja zastępuje starszą, a wynik jest posortowany tak jak na serwerze. Tej samej funkcji używają `wczytajWiecej`, `dodaj` i `przelacz`:

```dart nocheck
List<Task> scal(List<Task> stare, List<Task> nowe) {
  final poId = {
    for (final z in [...stare, ...nowe]) z.id: z,
  };
  return poId.values.toList()..sort((a, b) => a.id.compareTo(b.id));
}
```

Literał mapy z pętlą `for` wstawia elementy po kolei, a późniejszy wpis z tym samym kluczem zastępuje wcześniejszy. Dlatego `nowe` stoją za `stare`. Test `nowe zadanie i następna strona: bez powtórzeń, po id` w `test/ui/zadania_projektu_test.dart` sprawdza ten scenariusz: po dodaniu zadania 4 i wczytaniu strony z zadaniami 3 i 4 stan zawiera `[1, 2, 3, 4]`.

### Przełączanie i konflikt wersji

`przelacz` wysyła przez repozytorium nowy stan zadania razem z wersją, którą widział użytkownik. Gdy ktoś zmienił zadanie w międzyczasie, serwer odrzuca zmianę (`409`, [moduł 3.4 backendu](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/03-sqlite/04-optimistic-locking.md)), a repozytorium zamienia to na `KonfliktWersji` (moduł 2.1). Notifier robi wtedy dwie rzeczy: pobiera aktualną wersję zadania i wstawia ją do stanu, a potem rzuca błąd dalej, żeby ekran mógł o nim powiedzieć:

```dart nocheck
    } on KonfliktWersji {
      // Ktoś zmienił zadanie przed nami: pokaż jego aktualny stan,
      // a błąd przekaż dalej, żeby ekran o tym powiedział.
      final aktualne = await _repozytorium.pobierzZadanie(zadanie.id);
      if (ref.mounted) _wstaw(aktualne);
      rethrow;
    }
```

Dlaczego nie ponowić zmiany od razu, z nową wersją? Bo użytkownik decydował na podstawie stanu, który już nie istnieje. Olek mógł w tym czasie zmienić tytuł albo sam oznaczyć zadanie jako zrobione. Aplikacja pokazuje, co jest teraz na serwerze, i zostawia decyzję człowiekowi. Tak samo robiła aplikacja z modułu 9.2, tylko odświeżała całą listę. Tu wystarczy jedno zadanie, a reszta wczytanych stron zostaje.

```mermaid
sequenceDiagram
    participant W as WierszZadania
    participant N as ZadaniaProjektu
    participant R as RepozytoriumZadanApi
    participant S as serwer
    W->>N: zapisz(() => przelacz(Mleko v1))
    N->>R: ustawZrobione(Mleko v1)
    R->>S: PATCH /api/tasks/1 {done, version: 1}
    S-->>R: 409 (aktualna wersja to 2)
    R-->>N: throw KonfliktWersji
    N->>R: pobierzZadanie(1)
    R->>S: GET /api/tasks/1
    S-->>R: Mleko v2
    N->>N: state z Mleko v2
    N-->>W: rethrow KonfliktWersji
    Note over W: zapisz: SnackBar<br/>„Ktoś właśnie zmienił to zadanie…”
```

`dodaj` i `usun` działają jak w module 1.3: najpierw serwer, potem `ref.mounted`, potem nowy stan. Żadna metoda nie ustawia `AsyncLoading` na czas zapisu ani nie zamienia błędu zapisu na `AsyncError`, z tych samych powodów co tam: lista ma zostać na ekranie. Repozytorium jest czytane przez `ref.read` w prywatnym getterze `_repozytorium`, bo metody potrzebują go tylko w chwili wywołania. `build` obserwuje je przez `ref.watch`. Utwórz `lib/ui/zadania/zadania_projektu.dart`:

<details><summary>Pełny plik: <code>lib/ui/zadania/zadania_projektu.dart</code> (84 linie)</summary>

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

  Future<void> dodaj(String tytul) async {
    final nowe = await _repozytorium.dodaj(projektId, tytul);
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

## 7. Ekran zadań

Ekran zadań składa się z pięciu widgetów w jednym pliku:

- **`EkranZadan`**: pasek z nazwą projektu i przyciskiem odświeżania, pole nowego zadania i lista, ze `switch` jak na ekranie projektów;
- **`ListaZadan`**: wiersze i, gdy jest następna strona, przycisk „Pokaż więcej”;
- **`WierszZadania`**: `CheckboxListTile` z przyciskiem usuwania;
- **`PrzyciskWiecej`** i **`PoleNowegoZadania`**: widgety ze stanem lokalnym `_trwa`, który wyłącza przycisk na czas zapytania, jak pole nowego zadania w module 1.3.

Uprawnienia wynikają z roli w projekcie. `ProjectRole.includes` z pakietu wspólnego mówi, czy rola ma co najmniej uprawnienia innej, więc `projekt.role.includes(ProjectRole.editor)` jest prawdą dla edytora i właściciela. Bez tego uprawnienia ekran nie pokazuje pola nowego zadania ani przycisku usuwania, a `onChanged: null` wyłącza pole wyboru. To tylko wygoda: o uprawnieniach decyduje serwer, który odrzuci zmianę od przeglądającego kodem `403` (moduł 4.5 backendu).

Wiersz woła metody notifiera w obsłudze zdarzeń. Lokalna funkcja `notifier()` skraca zapis, a `ref.read` wykonuje się dopiero w chwili kliknięcia, nie w `build` (błąd z [modułu 1.1](../01-podstawy/01-provider-i-ref.md#7-trzy-typowe-błędy)):

```dart nocheck
    ZadaniaProjektu notifier() =>
        ref.read(zadaniaProjektuProvider(projektId).notifier);
```

```dart nocheck
      onChanged: mozeEdytowac
          ? (_) => zapisz(context, () => notifier().przelacz(zadanie))
          : null,
```

`zapisz` z `komunikaty.dart` łapie `KonfliktWersji` rzucony z `przelacz` i pokazuje SnackBar z tekstem z `opisBledu`. W chwili, gdy SnackBar się pojawia, wiersz pokazuje już aktualny stan zadania, bo notifier wstawił go przed `rethrow`. Utwórz `lib/ui/zadania/ekran_zadan.dart`:

<details><summary>Pełny plik: <code>lib/ui/zadania/ekran_zadan.dart</code> (224 linie)</summary>

```dart
// plik: lib/ui/zadania/ekran_zadan.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

import '../../domena/model.dart';
import '../../domena/repozytoria.dart';
import '../../wspolne/rama.dart';
import '../komunikaty.dart';
import 'zadania_projektu.dart';

class EkranZadan extends ConsumerWidget {
  const EkranZadan({super.key, required this.projekt});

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

Kliknij projekt „Dom”. Ala jest właścicielką, więc widzi pole nowego zadania i przyciski usuwania:

![Ekran „Dom”: pole „Nowe zadanie” z przyciskiem „Dodaj”, pięć zadań z polami wyboru, „Chleb” i „Zapłacić rachunki” zaznaczone, przy każdym ikona kosza](img/m2_2_zadania.png)

Wyloguj się i zaloguj jako Olek. Ten sam projekt w roli `viewer`, po angielsku i w ciemnym motywie (`--dart-define=JEZYK=en --dart-define=MOTYW=ciemny`): pola wyboru są wyszarzone, a pola nowego zadania i koszy nie ma:

![Ten sam projekt „Dom” po angielsku w ciemnym motywie: pięć zadań z wyłączonymi polami wyboru, bez pola nowego zadania i bez ikon kosza](img/m2_2_zadania_odczyt_en_ciemny.png)

Konflikt wersji zobaczysz z dwoma klientami naraz. Otwórz projekt Dom w aplikacji jako Ala, a potem w terminalu oznacz Mleko jako zrobione, z jej konta: `dart run taskboard_client task-done 1`. Lista w aplikacji nadal pokazuje Mleko jako niezrobione w wersji 1. Kliknij je: serwer odpowie `409`, wiersz pokaże zaznaczenie z wersji 2, a na dole pojawi się „Ktoś właśnie zmienił to zadanie. Widzisz jego aktualny stan.” [Moduł 2.6](06-na-zywo.md) sprawi, że zmiana z terminala pojawi się w aplikacji sama, zanim użytkownik zdąży kliknąć.

Stronicowania nie zobaczysz przy pięciu zadaniach, bo strona ma ich 20. Sprawdzają je testy w następnej sekcji, na atrapie serwera ze stronami po dwa.

## 8. Testy na atrapie serwera

Testy z modułu 2.1 odpowiadały na jedno zapytanie. Teraz test przechodzi przez logowanie, listę projektów, strony zadań i zmiany, więc potrzebuje atrapy, która pamięta stan: zadania z wersjami, kolejne id, kursor. `AtrapaSerwera` to klasa, której metoda `obsluz` ma sygnaturę funkcji dla `MockClient`, więc trafia do `polaczenieTestowe(serwer.obsluz)` z modułu 2.1. Odpowiada tak jak prawdziwy serwer na te endpointy, których używa aplikacja: logowanie (z jednym poprawnym hasłem), `401` bez tokenu, projekt nr 1 z zadaniami po dwa na stronie, `PATCH` z kontrolą wersji i `DELETE`. Metoda `zmienZadanie` symuluje innego użytkownika, który zmienia zadanie na serwerze. Kursor jest tu po prostu id ostatniego zadania strony; aplikacji to nie przeszkadza, bo traktuje kursor jako nieprzezroczysty napis.

Rozpoznawanie ścieżek korzysta z wzorców na rekordzie (metoda, segmenty ścieżki):

```dart nocheck
    return switch ((metoda, sciezka)) {
      ('POST', ['api', 'auth', 'logout']) => http.Response('', 204),
```

> **Pułapka:** pierwsza wersja atrapy sprawdzała logowanie przez `==`: `if ((metoda, sciezka) == ('POST', ['api', 'auth', 'login']))`. Warunek nigdy nie był spełniony, a test z poprawnym hasłem kończył się komunikatem „Zły e-mail lub hasło”: żądanie wpadało do sprawdzenia tokenu i dostawało `401`. Rekordy porównują pola przez `==`, a listy porównują tożsamość, nie zawartość (jak argumenty rodzin w [module 1.4](../01-podstawy/04-rodziny-cykl-zycia.md#3-równość-argumentów)). Wzorzec listy w `case` sprawdza elementy po kolei, dlatego atrapa używa `if ((metoda, sciezka) case ('POST', ['api', 'auth', 'login']))`.

Utwórz `test/atrapa_serwera.dart`:

<details><summary>Pełny plik: <code>test/atrapa_serwera.dart</code> (121 linii)</summary>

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
          ? odpowiedzJson({
              'tokenType': 'Bearer',
              'accessToken': 'token',
              'refreshToken': 'odswiezajacy',
              'expiresIn': 900,
            })
          : odpowiedzProblem(401, 'Zły e-mail lub hasło');
    }
    if (zapytanie.headers['authorization'] != 'Bearer token') {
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

Testy pompują cały korzeń aplikacji, od ekranu logowania. Funkcje pomocnicze `uruchom`, `zaloguj` i `otworzDom` skracają powtarzające się kroki; `uruchom` sama woła `tester.pumpWidget(ProviderScope(…))`, więc `riverpod_lint` nie zgłasza `scoped_providers_should_specify_dependencies` ([moduł 1.5](../01-podstawy/05-generator.md#7-riverpod_lint)). Test konfliktu wersji wygląda tak:

```dart nocheck
    // Olek odznacza Mleko na innym urządzeniu: lista Ali jest nieaktualna.
    serwer.zmienZadanie(1, zrobione: true);
    await tester.tap(find.text('Mleko')); // Ala też chce je odznaczyć
    await tester.pumpAndSettle();
```

Po kliknięciu test sprawdza trzy rzeczy: SnackBar z komunikatem o konflikcie, zaznaczone pole (stan z serwera) i to, że aplikacja zapytała serwer o aktualne zadanie (`GET /api/tasks/1` na liście zapytań atrapy). Utwórz `test/ui/aplikacja_test.dart`:

<details><summary>Pełny plik: <code>test/ui/aplikacja_test.dart</code> (146 linii)</summary>

```dart
// plik: test/ui/aplikacja_test.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:tablica/dane/api.dart';
import 'package:tablica/domena/model.dart';
import 'package:tablica/ui/aplikacja.dart';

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
}

Future<void> zaloguj(WidgetTester tester, String haslo) async {
  await tester.enterText(find.byType(TextField).at(0), 'ala@example.com');
  await tester.enterText(find.byType(TextField).at(1), haslo);
  await tester.tap(find.text('Zaloguj'));
  await tester.pumpAndSettle();
}

Future<void> otworzDom(WidgetTester tester) async {
  await zaloguj(tester, AtrapaSerwera.haslo);
  await tester.tap(find.text('Dom'));
  await tester.pumpAndSettle();
}

bool zrobione(WidgetTester tester, String tytul) => tester
    .widget<CheckboxListTile>(find.widgetWithText(CheckboxListTile, tytul))
    .value!;

void main() {
  testWidgets('złe hasło, dobre hasło, projekty, wylogowanie', (tester) async {
    await uruchom(tester, AtrapaSerwera());

    await zaloguj(tester, 'złe hasło 123');
    expect(find.text('Zły e-mail lub hasło'), findsOneWidget);

    await zaloguj(tester, AtrapaSerwera.haslo);
    expect(find.text('Zalogowano jako ala@example.com'), findsOneWidget);
    expect(find.text('Dom'), findsOneWidget);
    expect(find.text('właściciel'), findsOneWidget);

    await tester.tap(find.byTooltip('Wyloguj'));
    await tester.pumpAndSettle();
    expect(find.text('Logowanie'), findsOneWidget);
  });

  testWidgets('strony, dodawanie, przełączanie i usuwanie', (tester) async {
    final serwer = AtrapaSerwera()
      ..dodajZadanie('Mleko')
      ..dodajZadanie('Chleb', zrobione: true)
      ..dodajZadanie('Masło');
    await uruchom(tester, serwer);
    await otworzDom(tester);

    // Pierwsza strona: dwa zadania i przycisk następnej.
    expect(find.text('Mleko'), findsOneWidget);
    expect(find.text('Masło'), findsNothing);
    await tester.tap(find.text('Pokaż więcej'));
    await tester.pumpAndSettle();
    expect(find.text('Masło'), findsOneWidget);
    expect(find.text('Pokaż więcej'), findsNothing);

    await tester.enterText(find.byType(TextField), 'Jajka');
    await tester.tap(find.text('Dodaj'));
    await tester.pumpAndSettle();
    expect(find.text('Jajka'), findsOneWidget);
    expect(serwer.zadania[4]!.title, 'Jajka');

    await tester.tap(find.text('Mleko'));
    await tester.pumpAndSettle();
    expect(zrobione(tester, 'Mleko'), isTrue);
    expect(serwer.zadania[1]!.version, 2);

    await tester.tap(find.byTooltip('Usuń').first);
    await tester.pumpAndSettle();
    expect(find.text('Mleko'), findsNothing);
    expect(serwer.zadania.containsKey(1), isFalse);
  });

  testWidgets('konflikt wersji: komunikat i aktualny stan', (tester) async {
    final serwer = AtrapaSerwera()..dodajZadanie('Mleko');
    await uruchom(tester, serwer);
    await otworzDom(tester);

    // Olek odznacza Mleko na innym urządzeniu: lista Ali jest nieaktualna.
    serwer.zmienZadanie(1, zrobione: true);
    await tester.tap(find.text('Mleko')); // Ala też chce je odznaczyć
    await tester.pumpAndSettle();

    expect(
      find.text('Ktoś właśnie zmienił to zadanie. Widzisz jego aktualny stan.'),
      findsOneWidget,
    );
    expect(zrobione(tester, 'Mleko'), isTrue); // stan z serwera, wersja 2
    expect(serwer.zapytania, contains('GET /api/tasks/1'));
  });

  testWidgets('tylko do odczytu: bez pola, bez usuwania', (tester) async {
    final serwer = AtrapaSerwera(rola: ProjectRole.viewer)
      ..dodajZadanie('Mleko');
    await uruchom(tester, serwer);
    await zaloguj(tester, AtrapaSerwera.haslo);
    expect(find.text('tylko odczyt'), findsOneWidget);

    await tester.tap(find.text('Dom'));
    await tester.pumpAndSettle();
    expect(find.text('Mleko'), findsOneWidget);
    expect(find.byType(TextField), findsNothing);
    expect(find.byTooltip('Usuń'), findsNothing);

    await tester.tap(find.text('Mleko'));
    await tester.pumpAndSettle();
    expect(serwer.zapytania.where((z) => z.startsWith('PATCH')), isEmpty);
  });

  testWidgets('po angielsku', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        retry: bezPonawiania,
        overrides: [polaczenieTestowe(AtrapaSerwera().obsluz)],
        child: const AplikacjaTablicy(),
      ),
    );
    await tester.enterText(find.byType(TextField).at(0), 'ala@example.com');
    await tester.enterText(find.byType(TextField).at(1), 'złe hasło 123');
    await tester.tap(find.widgetWithText(FilledButton, 'Log in'));
    await tester.pumpAndSettle();
    expect(find.text('Wrong email or password'), findsOneWidget);

    await tester.enterText(find.byType(TextField).at(1), AtrapaSerwera.haslo);
    await tester.tap(find.widgetWithText(FilledButton, 'Log in'));
    await tester.pumpAndSettle();
    expect(find.text('Logged in as ala@example.com'), findsOneWidget);
    expect(find.text('owner'), findsOneWidget);
  });
}
```

</details>

```console
$ flutter test test/ui/aplikacja_test.dart
00:00 +0: loading /…/tablica/test/ui/aplikacja_test.dart
00:00 +0: złe hasło, dobre hasło, projekty, wylogowanie
00:00 +1: strony, dodawanie, przełączanie i usuwanie
00:01 +2: konflikt wersji: komunikat i aktualny stan
00:01 +3: tylko do odczytu: bez pola, bez usuwania
00:01 +4: po angielsku
00:01 +5: All tests passed!
```

W projekcie jest jeszcze `test/ui/zadania_projektu_test.dart` z testem `scal` na samym kontenerze (sekcja 6) i `test/ui/cwiczenia_test.dart` z rozwiązaniami ćwiczeń. Cała aplikacja:

```console
$ flutter analyze
Analyzing tablica...
No issues found! (ran in 10.1s)
$ flutter test
…
00:04 +16: All tests passed!
```

Układ `lib/` po tym module:

```
lib/
├── dane/                        bez zmian
├── domena/                      bez zmian
├── l10n/
├── sesja/
│   └── sesja.dart               sesjaProvider
├── ui/
│   ├── logowanie/
│   │   └── ekran_logowania.dart
│   ├── projekty/
│   │   ├── ekran_projektow.dart
│   │   └── projekty.dart        projektyProvider
│   ├── serwer/
│   │   └── ekran_serwera.dart
│   ├── zadania/
│   │   ├── ekran_zadan.dart
│   │   └── zadania_projektu.dart  zadaniaProjektuProvider(projektId)
│   ├── aplikacja.dart           AplikacjaTablicy, BramkaSesji
│   └── komunikaty.dart          opisBledu, zapisz, WidokBledu
├── wspolne/
└── main.dart
```

Providery stanu ekranów leżą obok ekranów, w `ui/<ekran>/`, a providery infrastruktury w `dane/`.

## Ćwiczenia

### Ćwiczenie 1: Czy sesja jest potrzebna? (Przewidź wynik)

Usuwasz z `projektyProvider` linię `ref.watch(sesjaProvider);`. Ala loguje się, widzi swoje projekty, wylogowuje się, a potem loguje się Olek. Czy Olek zobaczy projekty Ali? Dlaczego? Po co w takim razie ta linia?

<details>
<summary>Odpowiedź</summary>

Nie zobaczy, aplikacja zadziała poprawnie. Wylogowanie zmienia sesję, `BramkaSesji` zamienia `EkranProjektow` na ekran logowania, a razem z nim znika jedyny słuchacz `projektyProvider`. Provider jest `autoDispose`, więc chwilę później zostaje usunięty razem z listą Ali. Po zalogowaniu Olka nowy `EkranProjektow` tworzy provider od nowa i pobiera listę z tokenem Olka. Test `ćwiczenie 1: inny użytkownik, inne projekty` w `test/ui/cwiczenia_test.dart` przechodzi z tą linią i bez niej.

Linia chroni przed zmianą, która nie ma nic wspólnego z projektami. Gdyby lista projektów miała `keepAlive` (np. żeby nie pobierać jej przy każdym powrocie), albo gdyby inny ekran obserwował ją podczas zmiany użytkownika, bez zależności od sesji Olek zobaczyłby projekty Ali. Poprawność nie powinna zależeć od tego, który ekran akurat jest w drzewie. Zależność zapisana w providerze mówi wprost: „ta lista należy do użytkownika”.

</details>

### Ćwiczenie 2: Zgubione zadanie (Znajdź błąd)

Ktoś uznaje, że `dodaj` nie potrzebuje `_wstaw` ani `scal`, i zmienia metodę w `ZadaniaProjektu`:

```diff
   Future<void> dodaj(String tytul) async {
+    final teraz = state.requireValue;
     final nowe = await _repozytorium.dodaj(projektId, tytul);
     if (!ref.mounted) return;
-    _wstaw(nowe);
+    state = AsyncData((
+      zadania: [...teraz.zadania, nowe],
+      nastepna: teraz.nastepna,
+    ));
   }
```

Wskaż dwa problemy. Kiedy użytkownik je zobaczy?

<details>
<summary>Odpowiedź</summary>

1. **Stan sprzed `await`.** `teraz` jest odczytany, zanim serwer odpowie. Jeśli w tym czasie zakończy się inna operacja (użytkownik kliknął „Pokaż więcej” i strona dotarła, albo przełączył inne zadanie), jej wynik jest już w `state`, a `dodaj` nadpisze go listą sprzed. Użytkownik zobaczy, że wczytana strona albo zaznaczenie zniknęły, choć serwer je ma. W oryginale stan jest odczytywany po `await`, w `_wstaw`.
2. **Doklejenie zamiast `scal`.** Nowe zadanie trafia na koniec wczytanej części listy. Gdy są jeszcze kolejne strony, przyjdzie drugi raz z ostatnią z nich: na liście pojawi się dwa razy, a do tego przed zadaniami z wcześniejszych stron, czyli w złej kolejności. Przy dwóch wierszach z tym samym `ValueKey` Flutter zgłosi błąd zduplikowanych kluczy.

Oba błędy ujawniają się dopiero przy kilku operacjach w krótkim czasie albo przy długiej liście, więc łatwo ich nie zauważyć przy ręcznym sprawdzaniu.

</details>

### Ćwiczenie 3: Usunięte gdzie indziej (Zadanie)

Olek usuwa zadanie na innym urządzeniu, zanim Ala kliknie przy nim kosz. Napisz w `test/ui/cwiczenia_test.dart` test (po angielsku), który to odtwarza na `AtrapaSerwera` i sprawdza, co widzi Ala. Co powinno się zmienić w aplikacji, żeby zachowanie było lepsze?

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart nocheck
    serwer.zadania.remove(1); // Olek usunął je na innym urządzeniu
    await tester.tap(find.byTooltip('Delete'));
    await tester.pumpAndSettle();

    expect(find.text('The server responded with error 404'), findsOneWidget);
    expect(find.text('Mleko'), findsOneWidget);
```

Pełny test `ćwiczenie 3: usunięcie zadania, którego już nie ma` jest w `test/ui/cwiczenia_test.dart`; logowanie i otwarcie projektu wyglądają jak w `aplikacja_test.dart`. Atrapa odpowiada na `DELETE` nieistniejącego zadania `404`, `usun` rzuca `ApiException`, stan się nie zmienia, a `zapisz` pokazuje komunikat ze statusem. Zadanie zostaje na liście, choć na serwerze go nie ma, i każde kolejne kliknięcie daje ten sam błąd. Lepiej byłoby potraktować `404` przy usuwaniu jak sukces (celem było, żeby zadania nie było, i go nie ma) i usunąć je ze stanu. Taka decyzja należy do repozytorium albo notifiera; wróci w [module 2.4](04-bledy.md) razem z resztą obsługi błędów.

</details>

## Ściągawka

| Pojęcie / API | Co robi | Kiedy |
|---|---|---|
| `TASKBOARD_SESSION=… dart run taskboard_client …` | klient CLI jako wskazany użytkownik | konta i dane testowe |
| `@Riverpod(keepAlive: true) class Sesja` | stan zalogowania dla całej aplikacji | e-mail albo `null`; tokeny w `TaskboardApi` |
| `BramkaSesji`: `ref.watch(sesjaProvider)` → ekran | ekran startowy wynika ze stanu | zamiast `pushReplacement` po logowaniu |
| `ref.watch(p);` bez użycia wyniku | sama zależność: przelicz, gdy `p` się zmieni | dane zależne od użytkownika |
| `{rola, select, owner{…} … other{…}}` | tekst według wartości napisu | wartości wyliczeniowe z serwera |
| rodzina z `int projektId` | osobny stan na projekt | modele bez `==` nie nadają się na argument |
| stan `({List<Task> zadania, String? nastepna})` | wczytane strony i kursor | stronicowanie kursorem |
| `state` czytany po `await` | nie gubi zmian z innych operacji | każda metoda asynchroniczna notifiera |
| `scal(stare, nowe)` | łączenie po id, bez powtórzeń, z sortowaniem | strony i pojedyncze zmiany |
| `on KonfliktWersji { … pobierzZadanie …; rethrow; }` | aktualny stan i komunikat | `409` przy zmianie |
| `zapisz(context, () => …)` | akcja z SnackBarem przy wyjątku | przyciski i pola wyboru |
| `role.includes(ProjectRole.editor)` | czy pokazać edycję | interfejs według roli |
| `AtrapaSerwera().obsluz` | serwer w pamięci dla `MockClient` | testy całej aplikacji |

## Podsumowanie

1. Konta i dane testowe zakłada klient CLI serwera, z osobnym plikiem tokenów (`TASKBOARD_SESSION`) dla każdego użytkownika.
2. Sesja to provider `keepAlive` z e-mailem zalogowanego użytkownika. Tokeny trzyma `TaskboardApi`, a notifier zmienia stan dopiero po odpowiedzi serwera.
3. `BramkaSesji` wybiera ekran startowy na podstawie sesji. Logowanie i wylogowanie nie wymagają nawigacji.
4. Komunikaty o błędach pochodzą z ARB. `opisBledu` zamienia wyjątki na zdania, `zapisz` pokazuje je przy akcjach, `WidokBledu` przy ładowaniu.
5. Lista projektów zależy od sesji przez `ref.watch(sesjaProvider)`, nawet jeśli wynik nie jest używany.
6. Zadania projektu to rodzina notifierów po `int`, ze stanem z wczytanymi stronami i kursorem. Metody czytają stan po `await` i łączą listy funkcją `scal`.
7. Zmiana zadania wysyła wersję. Konflikt kończy się pobraniem aktualnego zadania i komunikatem, a decyzja wraca do użytkownika.
8. Atrapa serwera na `MockClient` pozwala testować całą aplikację, od logowania po konflikt wersji, bez sieci.
