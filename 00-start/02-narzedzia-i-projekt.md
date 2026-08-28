---
id: "0.2"
title: "Narzędzia i struktura projektu"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Dart w pigułce"
---

# 0.2 Narzędzia i struktura projektu

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Dart w pigułce](01-dart-w-pigulce.md)
- **Cele nauki:**
  1. Zainstalować Dart SDK (albo wiedzieć, że masz go już z Flutterem) i skonfigurować edytor
  2. Utworzyć projekt poleceniem `dart create` i rozumieć każdy wygenerowany plik
  3. Posługiwać się poleceniami `dart run`, `compile`, `analyze`, `format`, `fix`, `migrate`, `test` i `pub`
  4. Rozumieć `pubspec.yaml`, `pubspec.lock`, ograniczenia wersji i to, jak ograniczenie SDK wybiera wersję języka

## W pigułce

Narzędzia Darta to **jedno polecenie `dart` z podkomendami**: formatter bez opcji do dyskusji, analizator łączący kompilator z linterem, wbudowany runner testów i menedżer pakietów `pub`.

| Polecenie | Do czego |
|-----------|----------|
| `dart create -t console nazwa` | tworzy szkielet projektu: manifest, katalogi, przykładowy kod i test |
| `dart run` / `dart run plik.dart` | uruchamia program w trybie JIT, bez zapisywania binarki |
| `dart compile exe bin/app.dart` | kompiluje natywną binarkę (AOT) |
| `dart compile exe --target-os=linux --target-arch=x64 ...` | kompilacja skrośna — tylko do Linuksa |
| `dart analyze` | kompilator + linter w jednym, konfiguracja w `analysis_options.yaml` |
| `dart format .` / `dart format --set-exit-if-changed .` | formatuje kod / sprawdza formatowanie w CI |
| `dart fix --apply` | stosuje automatyczne poprawki zgłoszeń analizatora |
| `dart migrate` (Dart 3.14) | migruje pakiet do nowszej wersji języka |
| `dart test` | uruchamia testy — szczegóły w [module 11.1](../11-testing/01-testing.md) |
| `dart test -n Nazwa` | uruchamia tylko testy pasujące do nazwy |
| `dart test --coverage-path=coverage/lcov.info` | testy z raportem pokrycia kodu |
| `dart pub add pakiet` | dodaje zależność do `pubspec.yaml` i ją pobiera |
| `dart pub get` | pobiera zależności w wersjach z `pubspec.lock` |
| `dart pub upgrade` | aktualizuje zależności do najnowszych dozwolonych wersji |
| `dart pub outdated` | pokazuje, co można zaktualizować |
| `dart pub deps` | wypisuje drzewo zależności |
| `dart install pakiet` (albo starsze `dart pub global activate`) | instaluje narzędzie CLI z pub.dev |
| `dart --version`, `dart info` | wersja SDK i informacje o środowisku |
| `dart devtools` | DevTools: profilowanie, pamięć, timeline |

Pliki projektu: `pubspec.yaml` (manifest i ograniczenia wersji), `pubspec.lock` (dokładne wybrane wersje i sumy kontrolne), `analysis_options.yaml` (reguły analizatora). Pakiety i ich dokumentację znajdziesz na [pub.dev](https://pub.dev). Najwięcej uwagi wymaga **rozwiązywanie wersji zależności** — omawiam je w sekcji o `pubspec.lock`.

## Instalacja SDK

Dart SDK to jeden katalog z poleceniem `dart`, maszyną wirtualną, kompilatorami, analizatorem, formatterem i biblioteką standardową.

```bash
# macOS (Homebrew)
brew tap dart-lang/dart
brew install dart

# Windows (Chocolatey)
choco install dart-sdk

# Linux (Debian/Ubuntu): repozytorium APT opisane na https://dart.dev/get-dart
sudo apt-get install dart

dart --version
# Dart SDK version: 3.14.0 (stable) ... on "macos_arm64"
```

**Jeśli instalujesz Fluttera, nie instaluj Darta osobno.** Flutter SDK zawiera Dart SDK w dokładnie tej wersji, z którą został przetestowany (`flutter/bin/dart`). Dwie instalacje na `PATH` to częste źródło zagadkowych błędów, gdy `dart` i `flutter` używają różnych wersji języka. Sprawdzisz to poleceniem `which dart` (Windows: `where dart`) — przy instalacji z Flutterem ścieżka powinna prowadzić do katalogu Fluttera.

Polecenie `dart` przy pierwszym uruchomieniu pyta o anonimową telemetrię; wyłączysz ją przez `dart --disable-analytics`.

### Edytor

- **VS Code** z rozszerzeniem **Dart** (identyfikator `Dart-Code.dart-code`; rozszerzenie Flutter instaluje je automatycznie): podpowiedzi i błędy na żywo z analizatora, formatowanie przy zapisie, uruchamianie i debugowanie (`F5`), panel testów, szybkie poprawki (`Ctrl+.` / `Cmd+.`) i refaktoryzacje.
- **IntelliJ IDEA / Android Studio** z wtyczką Dart (i Flutter).
- **DartPad** ([dartpad.dev](https://dartpad.dev)) — przeglądarka, bez instalacji. Dobry do przykładów z modułów 1–7. Kompiluje do JavaScriptu, więc nie ma `dart:io` ani isolate'ów, a `int` ma tam semantykę liczb JS.

## Pierwszy projekt: `dart create`

```bash
dart create -t console hello
```

```
Creating hello using template console...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  bin/hello.dart
  lib/hello.dart
  test/hello_test.dart

Running pub get...
  Resolving dependencies...
  Downloading packages...
  Changed 50 dependencies!

Created project hello in hello! In order to get started, run the following commands:

  cd hello
  dart run
```

Dostępne szablony (`-t`): `console` (domyślny), `cli` (z parsowaniem argumentów przez `package:args`), `package` (biblioteka do publikacji), `server-shelf` (serwer HTTP), `web`.

### Struktura katalogów

```
hello/
├── bin/
│   └── hello.dart          # punkt wejścia (main)
├── lib/
│   └── hello.dart          # kod biblioteki, importowany jako package:hello/hello.dart
├── test/
│   └── hello_test.dart     # testy; nazwy plików kończą się na _test.dart
├── analysis_options.yaml   # konfiguracja analizatora i lintów
├── pubspec.yaml            # manifest pakietu
├── pubspec.lock            # dokładne wersje zależności
├── CHANGELOG.md, README.md
├── .gitignore              # zawiera tylko .dart_tool/
└── .dart_tool/             # generowany: m.in. package_config.json (mapa pakietów)
```

Konwencje, które warto znać od początku:

- **`bin/`** — pliki z funkcją `main`, które można uruchomić. Każdy plik w `bin/` to osobny program.
- **`lib/`** — publiczne API pakietu. Inne pakiety (i twoje `bin/` oraz `test/`) importują je przez `package:hello/...`.
- **`lib/src/`** — implementacja. Konwencja mówi: nie importuj `package:inny/src/...` z cudzego pakietu. Pilnuje tego linter (`implementation_imports`), nie kompilator. Publiczne API wystawiasz z `lib/hello.dart` dyrektywą `export 'src/...';` — szczegóły w [module 9.1](../09-libraries/01-libraries-packages.md).
- **`test/`** — testy leżą w osobnym katalogu, nie obok kodu, i importują kod tak jak każdy inny klient: `package:hello/hello.dart`. Nie ma odpowiednika testów „wewnątrz pakietu” z dostępem do prywatnych `_nazw`.

Wygenerowany kod:

```dart nocheck
// Plik: bin/hello.dart
import 'package:hello/hello.dart' as hello;

void main(List<String> arguments) {
  print('Hello world: ${hello.calculate()}!');
}
```

```dart nocheck
// Plik: lib/hello.dart
int calculate() {
  return 6 * 7;
}
```

```dart nocheck
// Plik: test/hello_test.dart
import 'package:hello/hello.dart';
import 'package:test/test.dart';

void main() {
  test('calculate', () {
    expect(calculate(), 42);
  });
}
```

`main(List<String> arguments)` dostaje same argumenty, bez nazwy programu: `arguments[0]` to pierwszy argument podany przez użytkownika, a nie ścieżka do pliku wykonywalnego.

## `pubspec.yaml` — manifest pakietu

```yaml
name: hello
description: A sample command-line application.
version: 1.0.0
# repository: https://github.com/my_org/my_repo

environment:
  sdk: ^3.14.0

# Add regular dependencies here.
dependencies:
  path: ^1.9.0

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6
```

| Pole | Znaczenie |
|------|-----------|
| `name` | nazwa pakietu, używana w `package:hello/...`; małe litery i `_` |
| `version` | wersja twojego pakietu (semver) |
| `environment.sdk` | dozwolone wersje SDK **i wersja języka** (patrz niżej) |
| `dependencies` | zależności potrzebne w runtime |
| `dev_dependencies` | tylko do rozwoju: testy, lintery, generatory kodu |

Szablon dodaje zależność `path` (operacje na ścieżkach plików) i dwie deweloperskie: `lints` (zestaw reguł lintera) oraz `test` (framework testów). Framework testów nie należy do biblioteki standardowej — `package:test` to zwykła zależność z pub.dev.

### Ograniczenia wersji

| Zapis | Znaczenie |
|-------|-----------|
| `^1.9.0` | `>=1.9.0 <2.0.0` — „kompatybilne z 1.9.0” (najczęstszy zapis) |
| `^0.13.1` | `>=0.13.1 <0.14.0` — dla wersji `0.x` zmiana drugiej liczby oznacza zmiany łamiące |
| `'>=2.0.0 <4.0.0'` | zakres jawny (w cudzysłowie, bo YAML) |
| `1.9.3` | dokładnie ta wersja (unikaj w bibliotekach) |
| `any` | dowolna wersja (unikaj) |

**W całym programie jest dokładnie jedna wersja każdego pakietu** — dwie wersje główne tego samego pakietu nie mogą współistnieć. Jeśli dwie zależności wymagają niezgodnych wersji tego samego pakietu, `pub get` zakończy się błędem rozwiązywania wersji.

### `pubspec.lock` i rozwiązywanie wersji

Pub wybiera **najnowsze** wersje spełniające wszystkie ograniczenia i zapisuje wynik w `pubspec.lock` (wersje i sumy SHA-256). Dlatego:

- `dart pub get` — instaluje dokładnie to, co jest w `pubspec.lock` (a jeśli pliku nie ma lub nie pasuje do `pubspec.yaml`, rozwiązuje wersje na nowo),
- `dart pub upgrade` — ignoruje zapisane wersje i bierze najnowsze dozwolone; `--major-versions` dodatkowo podnosi ograniczenia w `pubspec.yaml`,
- **w aplikacjach commituj `pubspec.lock`** — inaczej dwa `pub get` w różnych dniach mogą dać różne wersje (szablon `dart create` celowo go nie ignoruje). W bibliotece publikowanej na pub.dev lockfile nie wpływa na użytkowników — dla nich liczą się tylko ograniczenia z `pubspec.yaml`.

Pobrane pakiety trafiają do globalnej pamięci podręcznej `~/.pub-cache`, a `.dart_tool/package_config.json` mówi kompilatorowi, gdzie leży każdy pakiet.

### Dodawanie zależności

```bash
dart pub add args            # do dependencies
dart pub add dev:test        # do dev_dependencies
dart pub remove args
dart pub outdated            # co można zaktualizować
dart pub deps                # drzewo zależności
```

```
$ dart pub add args
Resolving dependencies...
Downloading packages...
  args 2.7.0 (from transitive dependency to direct dependency)
Changed 1 dependency!
```

`pub add` dopisuje do `pubspec.yaml` ograniczenie w stylu `args: ^2.7.0` i od razu robi `pub get`. Na [pub.dev](https://pub.dev) przy każdym pakiecie widzisz punkty jakości (pub points), popularność, zgodność z platformami i informację o zweryfikowanym wydawcy — przydatne, bo jakość pakietów bywa nierówna.

## Uruchamianie i kompilacja

```bash
dart run                          # uruchamia bin/<nazwa_pakietu>.dart
dart run bin/hello.dart a b c     # konkretny plik z argumentami
dart run --enable-asserts         # włącza assert (domyślnie wyłączone)
dart run plik.dart                # pojedynczy plik poza projektem
```

`dart run` używa JIT: kompiluje w locie i od razu wykonuje. Do dystrybucji kompilujesz AOT:

```bash
mkdir -p build
dart compile exe bin/hello.dart -o build/hello
./build/hello
# Hello world: 42!
```

Bez `-o` binarka trafi obok źródła jako `bin/hello.exe` — z rozszerzeniem `.exe` także na macOS i Linuksie. Katalog podany w `-o` musi istnieć, inaczej dostaniesz `PathNotFoundException`.

Inne cele kompilacji:

| Polecenie | Wynik |
|-----------|-------|
| `dart compile exe` | samodzielna binarka natywna (~6 MB dla hello world) |
| `dart compile exe --target-os=linux --target-arch=arm64` | binarka dla Linuksa z macOS/Windows (inne systemy docelowe nie są wspierane) |
| `dart compile aot-snapshot` | snapshot AOT uruchamiany przez `dartaotruntime` (mniejszy, bez runtime'u) |
| `dart compile js` / `dart compile wasm` | kod dla przeglądarki |
| `dart build cli` | katalog `bundle/` z binarką i bibliotekami natywnymi — dla programów korzystających z kodu natywnego (code assets) |

## Analiza statyczna: `dart analyze`

`dart analyze` to kompilator w trybie „tylko sprawdź” połączony z linterem. Zgłoszenia mają trzy poziomy:

| Poziom | Przykład | Kod wyjścia |
|--------|----------|-------------|
| `error` | błąd typów — program się nie skompiluje | 3 |
| `warning` | nieużywana zmienna, martwy kod, zbędne sprawdzenie typu | 2 |
| `info` | lint, np. zbędne `this.` lub `new` | 0 (z `--fatal-infos`: 1) |

```
$ dart analyze
Analyzing hello...

   info - lib/stary.dart:4:5 - Unnecessary 'this.' qualifier. Try removing 'this.'. - unnecessary_this
   info - lib/stary.dart:8:19 - Unnecessary 'new' keyword. Try removing the 'new' keyword. - unnecessary_new
   info - lib/stary.dart:10:29 - Unnecessary 'new' keyword. Try removing the 'new' keyword. - unnecessary_new
   info - lib/stary.dart:10:29 - Unnecessary constructor invocation. Try using a collection literal. - prefer_collection_literals

4 issues found.
```

Ostatnie słowo w linii (`unnecessary_this`) to nazwa reguły — wpisz ją w wyszukiwarkę, a znajdziesz opis z przykładami. W CI używaj `dart analyze --fatal-infos`, żeby lint też blokował merge.

Konfiguracja w `analysis_options.yaml` (wygenerowany plik zawiera głównie komentarze):

```yaml
include: package:lints/recommended.yaml

analyzer:
  language:
    strict-casts: true        # zakaz niejawnych rzutowań z dynamic
    strict-raw-types: true    # zakaz List bez <T>
  exclude:
    - build/**

linter:
  rules:
    - prefer_single_quotes
    - unawaited_futures       # ostrzega przed Future bez await

formatter:
  page_width: 100             # domyślnie 80
```

`package:lints` ma dwa zestawy: `core.yaml` (krytyczne, używane do oceny pakietów na pub.dev) i `recommended.yaml` (core + styl). Flutter używa `package:flutter_lints`, który rozszerza `recommended`. Pojedyncze zgłoszenie wyciszysz komentarzem `// ignore: nazwa_reguly` w linii nad nim, cały plik — `// ignore_for_file: nazwa_reguly`.

> **Pułapka:** nieużywana zmienna lub import to w Darcie tylko `warning` — program się uruchomi. Nie ignoruj ostrzeżeń: ustaw edytor tak, żeby je pokazywał, a w CI uruchamiaj `dart analyze`.

## Formatowanie: `dart format`

Jeden styl, bez dyskusji — jedyne, co ustawiasz, to szerokość linii. Od Dart 3.7 formatter używa stylu „tall”: **sam dodaje i usuwa przecinki końcowe** (trailing commas) i łamie długie wywołania w pionie.

```dart nocheck
// Plik: lib/fmt.dart — przed formatowaniem
String powitanie(String imie,{int wiek=0,  bool formalnie=false}){if(formalnie){return 'Dzień dobry, $imie';}return 'Cześć $imie ($wiek)';}
void f() { print(powitanie('Ala', wiek: 30, formalnie: true, )); print(powitanie('Bartłomiej Kowalski-Nowak', wiek: 1234567, formalnie: false)); }
```

```dart nocheck
// Plik: lib/fmt.dart — po `dart format lib/fmt.dart`
String powitanie(String imie, {int wiek = 0, bool formalnie = false}) {
  if (formalnie) {
    return 'Dzień dobry, $imie';
  }
  return 'Cześć $imie ($wiek)';
}

void f() {
  print(powitanie('Ala', wiek: 30, formalnie: true));
  print(
    powitanie('Bartłomiej Kowalski-Nowak', wiek: 1234567, formalnie: false),
  );
}
```

Zwróć uwagę: przecinek po `formalnie: true,` zniknął, bo wywołanie zmieściło się w linii. W starszych poradnikach Fluttera przeczytasz, że przecinek końcowy „wymusza” łamanie linii — od wersji 3.7 to już nie działa, decyduje formatter. W CI: `dart format --output=none --set-exit-if-changed .` — kończy się błędem, jeśli któryś plik wymaga formatowania.

## Automatyczne poprawki: `dart fix`

Wiele zgłoszeń analizatora ma automatyczną poprawkę. `dart fix --dry-run` pokazuje, co zostanie zmienione, `dart fix --apply` to robi:

```
$ dart fix --dry-run
Computing fixes in hello (dry run)...

3 proposed fixes in 1 file.

lib/stary.dart
  prefer_collection_literals - 1 fix
  unnecessary_new - 1 fix
  unnecessary_this - 1 fix

To fix an individual diagnostic, run one of:
  dart fix --apply --code=prefer_collection_literals
  dart fix --apply --code=unnecessary_new
  dart fix --apply --code=unnecessary_this

To fix all diagnostics, run:
  dart fix --apply
```

`dart fix` przydaje się też przy aktualizacji zależności: autorzy pakietów (w tym Flutter) dołączają reguły przepisujące wycofane API na nowe.

## Wersja języka i `dart migrate`

Dolna granica ograniczenia `environment.sdk` wybiera **wersję języka** dla całego pakietu. Z `sdk: ^3.12.0` nawet na SDK 3.14 nie użyjesz funkcji wprowadzonych w 3.13 — na przykład konstruktorów głównych (primary constructors):

```dart nocheck
// Plik: lib/hello.dart (pubspec.yaml: sdk: ^3.12.0)
class Punkt(final int x, final int y);
```

```
$ dart analyze
  error - lib/hello.dart:1:12 - This requires the 'primary-constructors' language feature
  to be enabled. Try updating your pubspec.yaml to set the minimum SDK constraint to
  3.13.0 or higher, and running 'pub get'. - experiment_not_enabled
```

Dzięki temu stary pakiet działa na nowym SDK bez zmian, a nowe funkcje włączasz świadomie. Pojedyncze pliki uruchamiane przez `dart run plik.dart` poza projektem używają najnowszej wersji języka z SDK.

Ręczne podbicie liczby w `pubspec.yaml` czasem nie wystarcza — niektóre wersje języka zmieniają zachowanie istniejącego kodu. Od Dart 3.14 służy do tego `dart migrate`:

```bash
dart migrate --dry-run                    # podgląd: o jedną wersję w górę
dart migrate --apply                      # zastosuj
dart migrate --target-sdk 3.13.0 --apply  # kilka wersji naraz
dart migrate --step all --apply           # także opcjonalne porządki (cleanup)
```

```
$ dart migrate --dry-run        # pakiet z sdk: ^3.9.0
Migrating package hello (dry run)...
hello:
  3.9.0 -> 3.10.0:
    Preparatory changes:
      0 changes would be made in 0 files.

    SDK constraint:
      Would bump ^3.9.0 -> ^3.10.0

To apply the proposed changes, run:
  dart migrate --apply
```

Migracja idzie krokami (`prepare` — poprawki potrzebne przed zmianą wersji, `bump` — podbicie ograniczenia, opcjonalnie `cleanup` — przepisanie kodu na nowe funkcje języka). Bez `--target-sdk` podnosi wersję o jeden krok, więc możesz migrować i testować wersja po wersji.

## Testy: `dart test`

```
$ dart test
00:00 +0: loading test/hello_test.dart
00:00 +0: test/hello_test.dart: calculate
00:00 +1: All tests passed!
```

`+1` to liczba zaliczonych testów (niezaliczone pojawiają się jako `-1`). Pisanie testów, dopasowania (matchers), testy asynchroniczne, atrapy i testy tabelaryczne omawia [Testowanie z package:test](../11-testing/01-testing.md). Na razie wystarczy, że `dart test` uruchamia wszystkie pliki `*_test.dart` z katalogu `test/`, a `dart test -n fragment` — tylko testy, których nazwa pasuje do wzorca.

## Narzędzia globalne

Programy CLI z pub.dev instalujesz globalnie:

```bash
dart install pakiet            # instaluje pliki wykonywalne pakietu do PATH
dart installed                 # lista
dart uninstall pakiet
```

Starszy mechanizm `dart pub global activate pakiet` nadal działa i spotkasz go w wielu instrukcjach (np. `dart pub global activate flutterfire_cli`). Pamiętaj o dodaniu katalogu z binarkami do `PATH` — polecenie wypisze, którego.

## Podsumowanie

- Jedno polecenie `dart` z podkomendami: `run`, `compile`, `analyze`, `format`, `fix`, `migrate`, `test`, `pub`.
- Projekt z `dart create`: `bin/` (programy), `lib/` (biblioteka, `lib/src/` — implementacja), `test/` (testy w osobnym katalogu), `pubspec.yaml`, `analysis_options.yaml`.
- `pubspec.yaml` opisuje zależności i ich ograniczenia; pub wybiera **najnowsze** zgodne wersje i zapisuje je w `pubspec.lock` — w aplikacjach commituj ten plik. Jedna wersja pakietu na program.
- Dolna granica `sdk:` w `pubspec.yaml` to wersja języka; `dart migrate` pomaga ją bezpiecznie podnieść.
- `dart analyze` łączy kompilator i linter; ostrzeżenia nie blokują uruchomienia, więc pilnuj ich w CI. `dart format` od 3.7 sam zarządza przecinkami końcowymi.
- `dart compile exe` daje natywną binarkę; kompilacja skrośna tylko do Linuksa.
- Instalując Fluttera, dostajesz Darta w komplecie — nie instaluj go osobno.

## Ćwiczenia

### Ćwiczenie 1: Mediana z linii poleceń (Zadanie)

Przejdź przez cały cykl pracy z projektem:

1. Utwórz projekt `dart create -t console statystyki`.
2. W `lib/statystyki.dart` zastąp `calculate()` funkcją `double mediana(List<num> liczby)`. Dla pustej listy rzuć `ArgumentError`. Funkcja nie może zmieniać listy wejściowej.
3. W `bin/statystyki.dart` zamień argumenty programu na liczby (`num.tryParse`) i wypisz medianę. Gdy brak argumentów lub któryś nie jest liczbą, wypisz instrukcję użycia na `stderr` i zakończ z kodem 64.
4. Zastąp test w `test/statystyki_test.dart` czterema testami: nieparzysta i parzysta liczba elementów, niezmieniona lista wejściowa, pusta lista.
5. Uruchom `dart format .`, `dart analyze`, `dart test`, a na koniec skompiluj binarkę i uruchom ją.

Oczekiwane zachowanie:

```
$ dart run bin/statystyki.dart 5 1 4 2
mediana: 3.0
$ dart run bin/statystyki.dart 1 x
Użycie: statystyki <liczba> [<liczba> ...]
$ echo $?
64
```

Wskazówki: posortuj kopię (`[...liczby]..sort()`), `~/` daje indeks środka, `isOdd` sprawdza nieparzystość. Kod wyjścia ustawiasz przez `exitCode = 64;` z `dart:io` — to bezpieczniejsze niż `exit(64)`, które przerywa program natychmiast: pomija bloki `finally` i nie czeka na dokończenie operacji asynchronicznych (np. zapisu na `stdout`).

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart nocheck
// Plik: lib/statystyki.dart
/// Zwraca medianę [liczby]. Rzuca [ArgumentError] dla pustej listy.
double mediana(List<num> liczby) {
  if (liczby.isEmpty) {
    throw ArgumentError.value(liczby, 'liczby', 'lista nie może być pusta');
  }
  final posortowane = [...liczby]..sort(); // kopia — nie zmieniamy wejścia
  final srodek = posortowane.length ~/ 2;
  if (posortowane.length.isOdd) {
    return posortowane[srodek].toDouble();
  }
  return (posortowane[srodek - 1] + posortowane[srodek]) / 2;
}
```

```dart nocheck
// Plik: bin/statystyki.dart
import 'dart:io';

import 'package:statystyki/statystyki.dart';

void main(List<String> arguments) {
  final liczby = arguments.map(num.tryParse).toList();
  if (liczby.isEmpty || liczby.contains(null)) {
    stderr.writeln('Użycie: statystyki <liczba> [<liczba> ...]');
    exitCode = 64; // EX_USAGE
    return;
  }
  print('mediana: ${mediana(liczby.nonNulls.toList())}');
}
```

```dart nocheck
// Plik: test/statystyki_test.dart
import 'package:statystyki/statystyki.dart';
import 'package:test/test.dart';

void main() {
  test('nieparzysta liczba elementów', () {
    expect(mediana([3, 1, 2]), 2.0);
  });

  test('parzysta liczba elementów', () {
    expect(mediana([4, 1, 3, 2]), 2.5);
  });

  test('nie zmienia listy wejściowej', () {
    final dane = [3, 1, 2];
    mediana(dane);
    expect(dane, [3, 1, 2]);
  });

  test('pusta lista to błąd', () {
    expect(() => mediana([]), throwsArgumentError);
  });
}
```

```
$ dart test
00:00 +0: loading test/statystyki_test.dart
00:00 +0: test/statystyki_test.dart: nieparzysta liczba elementów
00:00 +1: test/statystyki_test.dart: parzysta liczba elementów
00:00 +2: test/statystyki_test.dart: nie zmienia listy wejściowej
00:00 +3: test/statystyki_test.dart: pusta lista to błąd
00:00 +4: All tests passed!
$ mkdir -p build && dart compile exe bin/statystyki.dart -o build/statystyki
$ ./build/statystyki 2.5 10 1
mediana: 2.5
```

Uwagi:

- `arguments.map(num.tryParse)` — tear-off funkcji (przekazanie funkcji bez wywołania); wynik ma typ `List<num?>`. `.nonNulls` odfiltrowuje `null` i zmienia typ na `Iterable<num>`.
- `[...liczby]..sort()` to rozwinięcie (spread) w nową listę i kaskada (`..`): wywołuje `sort()` na nowej liście, ale zwraca samą listę, nie wynik `sort()` (który jest `void`).
- Test „nie zmienia listy wejściowej” chroni przed klasycznym błędem: `liczby.sort()` posortowałoby listę wywołującego, bo dostaliśmy referencję, nie kopię (moduł 0.1).

</details>

### Ćwiczenie 2: Które wersje pasują? (Przewidź wynik)

Pakiet ma w `pubspec.yaml`:

```yaml
dependencies:
  a: ^1.9.0
  b: ^0.13.1
  c: '>=2.0.0 <4.0.0'
```

Na pub.dev są wersje: `a` — 1.8.5, 1.9.0, 1.12.3, 2.0.0; `b` — 0.13.0, 0.13.4, 0.14.0, 1.0.0; `c` — 1.9.9, 2.5.0, 3.9.1, 4.0.0. Którą wersję każdego pakietu wybierze `dart pub get` w nowym projekcie (bez `pubspec.lock`)?

<details>
<summary>Odpowiedź</summary>

- `a: ^1.9.0` = `>=1.9.0 <2.0.0` → pub wybiera **1.12.3** (najnowszą pasującą), a nie 1.9.0 — dolna granica to minimum, nie wybór.
- `b: ^0.13.1` = `>=0.13.1 <0.14.0` → **0.13.4**. Dla wersji `0.x` daszek blokuje zmianę drugiej liczby, bo w semver `0.13 → 0.14` może łamać API. 0.13.0 jest za stara.
- `c: '>=2.0.0 <4.0.0'` → **3.9.1**. 4.0.0 jest wykluczona przez `<4.0.0`.

Wybrane wersje zapisują się w `pubspec.lock`. Kolejne `dart pub get` (np. u kolegi albo w CI) użyje dokładnie ich, dopóki ktoś nie wywoła `dart pub upgrade`.

</details>

### Ćwiczenie 3: Projekt, który nie chce się zbudować (Znajdź błąd)

Kolega skopiował kod z nowego poradnika do swojego starego projektu i nic nie działa. Znajdź trzy problemy (jeden z nich nie powoduje żadnego błędu).

```yaml
name: Moja-Aplikacja
environment:
  sdk: ^3.9.0
dependencies:
  test: ^1.25.6
```

```dart nocheck
// Plik: lib/kolory.dart
enum Kolor { czerwony, zielony }

String nazwa(Kolor k) => switch (k) {
  .czerwony => 'stop', // dot shorthand (Dart 3.10)
  .zielony => 'jedź',
};
```

<details>
<summary>Odpowiedź</summary>

1. **Wersja języka.** `sdk: ^3.9.0` ustawia wersję języka 3.9, a skrócony zapis `.czerwony` (dot shorthands) pojawił się w 3.10. Analizator zgłosi: `This requires the 'dot-shorthands' language feature to be enabled. Try updating your pubspec.yaml to set the minimum SDK constraint to 3.10.0 or higher, and running 'pub get'.` Poprawka: `dart migrate --target-sdk 3.10.0 --apply` (albo ręcznie `sdk: ^3.10.0` i `dart pub get`).
2. **Nazwa pakietu.** `dart pub get` odrzuci taki pubspec: `"name" field must be a valid Dart identifier.` Nazwa staje się częścią importu `package:.../`, więc musi być poprawnym identyfikatorem (bez `-`). Konwencja to małe litery i `_`: `moja_aplikacja`.
3. **(Ten niezauważony) `test` w `dependencies`.** Framework testów jest potrzebny tylko podczas rozwoju, więc powinien być w `dev_dependencies` (`dart pub remove test && dart pub add dev:test`). Inaczej każdy, kto użyje tego pakietu, ściągnie `test` i jego kilkadziesiąt zależności przechodnich.

</details>

### Ćwiczenie 4: Skrypt CI (Przepisz idiomatycznie)

Poniższy skrypt CI źle spełnia swoją rolę: jeden krok się wywróci, a większość pozostałych przejdzie, nie pilnując tego, co powinna. Przepisz go tak, żeby: używał dokładnie tych wersji zależności, które są w repozytorium; sprawdzał formatowanie zamiast je poprawiać; blokował merge także przy zgłoszeniach poziomu `info`; zbierał pokrycie kodu testami; budował binarkę dla serwera z Linuksem na ARM64 do pliku `dist/app`.

```bash
dart pub upgrade
dart format .
dart analyze
dart test
dart compile exe bin/app.dart -o dist/app
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```bash
dart pub get
dart format --output=none --set-exit-if-changed .
dart analyze --fatal-infos
dart test --coverage-path=coverage/lcov.info
mkdir -p dist
dart compile exe --target-os=linux --target-arch=arm64 bin/app.dart -o dist/app
```

- `dart pub get` respektuje `pubspec.lock`, więc CI testuje te same wersje, które masz lokalnie. `dart pub upgrade` w CI sprawiłby, że dwa przebiegi na tym samym commicie mogą użyć różnych wersji zależności.
- `--output=none` sprawia, że formatter niczego nie zapisuje, a `--set-exit-if-changed` zwraca kod różny od zera, gdy jakiś plik wymaga formatowania.
- `--fatal-infos` robi z lintów błędy CI — bez tej flagi przepuszczasz zgłoszenia poziomu `info`.
- `dart compile exe` bez `--target-os`/`--target-arch` buduje binarkę dla systemu, na którym działa CI. `dart compile exe` wymaga też istniejącego katalogu docelowego, stąd `mkdir -p`.
- Jeśli w CI masz Fluttera, to samo robisz przez `flutter pub get`, `flutter analyze` i `flutter test`.

</details>

---

**Następny moduł:** [Zmienne i typy danych](../01-basics/01-variables-types.md)
