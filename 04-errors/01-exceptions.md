---
id: "4.1"
title: "Wyjątki i obsługa błędów"
difficulty: "intermediate"
section: "04-errors"
prerequisites:
  - "Deklaracje funkcji i parametry"
  - "Null safety"
---

# 4.1 Wyjątki i obsługa błędów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Deklaracje funkcji i parametry](../03-functions/01-declarations-params.md), [Null safety](../01-basics/03-null-safety.md)
- **Cele nauki:**
  1. Rozumieć, czym wyjątek (exception) różni się od zwracania błędu jako wartości i dlaczego w Darcie przepływ błędów jest niewidoczny w sygnaturze funkcji
  2. Zgłaszać i przechwytywać błędy: `throw`, `try`/`catch`, `on`, `finally`, `rethrow`, `StackTrace`
  3. Odróżniać `Exception` (spodziewana porażka) od `Error` (błąd programisty) i nie łapać tych drugich jako zwykłego sterowania
  4. Tworzyć własne typy wyjątków i opakowywać przyczynę — dodawać kontekst bez gubienia oryginalnego błędu
  5. Wiedzieć, kiedy w ogóle nie używać wyjątków: `tryParse`, wartości nullable i typ wyniku

---

## W pigułce

Błąd w Darcie jest **rzucany** (thrown) i leci w górę stosu wywołań, aż ktoś go przechwyci. Jeśli nikt go nie przechwyci, program się kończy. Jeśli przywykłeś do zwracania błędu jako wartości obok wyniku, największa zmiana nawyków jest taka: **sygnatura funkcji nie mówi, czy funkcja rzuca**. `int.parse(String)` zwraca po prostu `int`, a o tym, że rzuca `FormatException`, dowiesz się z dokumentacji („Throws a FormatException if...”). Ani kompilator, ani analizator nie zmuszą cię do obsłużenia wyjątku — nieobsłużony po prostu leci dalej.

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| zgłoszenie błędu | `throw FormatException(...)` | `throw` jest wyrażeniem; w wyniku funkcji nie ma osobnego pola „błąd” |
| obsługa | `try { ... } on FormatException catch (e) { ... }` | jeden `try` obejmuje wiele wywołań; dopasowanie po typie (także podtypach) |
| `catch (e)` bez `on` | łapie wszystko | także błędy programisty — zostaw to na najwyższy poziom programu |
| `Exception` / `Error` | spodziewana porażka / błąd w kodzie | oba rzuca się i łapie tak samo, granicy pilnujesz sam |
| kontekst błędu | własny wyjątek z polem `przyczyna` | nie ma standardowego łańcucha przyczyn |
| sprzątanie | `try { ... } finally { f.close(); }` | `finally` dotyczy bloku, nie całej funkcji |
| spodziewany brak wartości | `int.tryParse`, `m[k]` zwraca `V?` | to `null`, nie wyjątek |

---

## `throw`, `try` i `catch`

Najprostszy przypadek: biblioteka standardowa rzuca wyjątek, a ty go łapiesz. Blok `try` obejmuje kod, który może zawieść, `on Typ catch (e)` przechwytuje wyjątki danego typu i jego podtypów.

```dart
int portZTekstu(String tekst) {
  // int.parse rzuca FormatException dla niepoprawnego tekstu
  final port = int.parse(tekst);
  if (port < 1 || port > 65535) {
    throw FormatException('Port poza zakresem 1–65535', tekst);
  }
  return port;
}

void main() {
  for (final wejscie in ['8080', '12x', '70000']) {
    try {
      print('port: ${portZTekstu(wejscie)}');
    } on FormatException catch (e) {
      print('zły port "${e.source}": ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// port: 8080
// zły port "12x": Invalid radix-10 number
// zły port "70000": Port poza zakresem 1–65535
```

Zwróć uwagę na trzy rzeczy:

- `throw` jest **wyrażeniem**, więc działa też w funkcjach strzałkowych: `int f() => throw StateError('...')`.
- Po `throw` wykonanie bieżącej funkcji się kończy — nie trzeba pisać `return`, a analiza przepływu o tym wie.
- Jeden `try` może objąć wiele wywołań. Zamiast sprawdzać wynik po każdym z nich, obsługujesz błędy w jednym bloku `catch`.

### Kilka klauzul i kolejność

Klauzule sprawdzane są **od góry**: pierwsza pasująca wygrywa. Dlatego bardziej szczegółowy typ musi stać przed ogólniejszym. Drugi parametr `catch` to ślad stosu (`StackTrace`) z miejsca rzucenia.

```dart
import 'dart:io';

String wczytaj(String sciezka) {
  try {
    return File(sciezka).readAsStringSync();
  } on PathNotFoundException catch (e) {
    // PathNotFoundException jest podtypem FileSystemException,
    // więc musi stać PRZED ogólniejszą klauzulą
    return 'brak pliku: ${e.path}';
  } on FileSystemException catch (e, stos) {
    // np. brak uprawnień; stos wskazuje miejsce rzucenia
    return 'błąd systemu plików: ${e.message}\n$stos';
  }
}

void main() {
  print(wczytaj('nie_ma_takiego_pliku.txt'));
}
// Oczekiwane wyjście:
// brak pliku: nie_ma_takiego_pliku.txt
```

Klasę `File` z `dart:io` omawia moduł 10.4; tutaj ważne jest tylko, że jej metody rzucają wyjątki z hierarchii `FileSystemException`.

> **Pułapka:** `catch (e)` bez `on` łapie **wszystko** — także błędy programisty (`RangeError`, `TypeError`, `StateError`). Kod, który miał obsłużyć złe dane, po cichu ukrywa wtedy również bugi. Pisz `on KonkretnyTyp catch (e)`, a ogólne `catch (e)` zostaw dla najwyższego poziomu programu (logowanie, komunikat dla użytkownika).

---

## `Exception` kontra `Error` — porażka kontra bug

Dart ma dwie rodziny obiektów do rzucania. Rzuca się je i łapie tak samo, ale znaczą coś zupełnie innego:

| | `Exception` | `Error` |
|---|---|---|
| Znaczenie | spodziewana porażka: złe dane, brak pliku, sieć | błąd w kodzie: zły indeks, zły stan, zły argument |
| Co robić | przechwycić i obsłużyć | **naprawić kod**, nie łapać |
| Przykłady | `FormatException`, `IOException`, `TimeoutException` | `RangeError`, `StateError`, `ArgumentError`, `TypeError`, `UnsupportedError`, `UnimplementedError` |
| Ślad stosu | dostajesz go w `catch (e, s)` | dodatkowo pole `error.stackTrace` |

Reguła praktyczna: jeśli wywołujący **może sensownie zareagować** (zapytać ponownie, użyć wartości domyślnej, pokazać komunikat), rzucaj podtyp `Exception`. Jeśli to złamanie kontraktu przez programistę (ujemny rozmiar bufora, `pop()` z pustego stosu), rzucaj `Error` — a w kodzie wywołującym go nie łap.

Jedyny wyjątek od tej czystej granicy to `IntegerDivisionByZeroException` (rzucany przez `~/ 0` i `% 0`, patrz moduł 1.2): z powodów historycznych jest jednocześnie `Error` i `Exception`. Traktuj go jak błąd programisty — sprawdzaj dzielnik przed dzieleniem, zamiast łapać wyjątek.

```dart
/// Zwraca n-tą linię; n liczone od 1. Złe n to błąd programisty.
String linia(List<String> linie, int n) {
  // RangeError.checkValueInInterval rzuca RangeError dla złego n
  RangeError.checkValueInInterval(n, 1, linie.length, 'n');
  return linie[n - 1];
}

void main() {
  final linie = ['alfa', 'beta', 'gamma'];
  print(linia(linie, 2));

  // Poprawnie: sprawdzamy warunek ZANIM wywołamy funkcję,
  // zamiast łapać RangeError jak zwykły wynik.
  const zadana = 7;
  if (zadana <= linie.length) {
    print(linia(linie, zadana));
  } else {
    print('plik ma tylko ${linie.length} linie');
  }
}
// Oczekiwane wyjście:
// beta
// plik ma tylko 3 linie
```

Gdybyś zamiast `if` napisał `try { linia(linie, 7); } on RangeError { ... }`, program działałby tak samo — ale ukryłbyś każdy przyszły błąd indeksowania w tej funkcji, także prawdziwe bugi. Przechwytywanie błędów programisty nie jest sposobem na walidację danych.

> **Pułapka:** `Exception` i `Error` są rzucane tą samą instrukcją `throw` i łapane tym samym `catch`, więc granica łatwo się zaciera — zwłaszcza jeśli przywykłeś do języka, w którym spodziewane porażki i awaryjne przerwanie programu mają osobne mechanizmy. Pilnuj jej sam: dane od użytkownika i ze świata zewnętrznego → `Exception`; złamany kontrakt → `Error`.

Dart pozwala rzucić **dowolny** obiekt różny od `null` (np. `throw 'tekst'`), ale nie rób tego: takiego obiektu nie da się sensownie dopasować klauzulą `on`. Lint `only_throw_errors` (warto go dopisać do `analysis_options.yaml`) zgłasza rzucanie czegokolwiek poza `Exception` i `Error`.

---

## Kiedy nie rzucać wcale

Wyjątek to mechanizm na sytuacje, w których bieżąca funkcja nie może dokończyć pracy. Gdy „brak wyniku” jest **zwykłym, spodziewanym** przypadkiem, Dart ma lepsze narzędzia, w których brak wyniku jest widoczny w typie:

- **Wartość nullable** zamiast osobnej flagi „czy się udało”: `int.tryParse`, `double.tryParse`, `map[klucz]`, `lista.firstOrNull`, `lista.elementAtOrNull(i)`.
- **Rekord** z wynikiem i opisem, gdy potrzebujesz kilku wartości (rekordy omawia moduł 7.1).
- **Typ wyniku** (`Wynik` z wariantami `Ok` i `Blad`) zbudowany z klasy zapieczętowanej — kompilator wymusi wtedy obsłużenie obu przypadków. Ten wzorzec poznasz w module [5.5](../05-oop/05-class-modifiers.md).

```dart
void main() {
  final wejscia = ['42', 'abc', '7'];

  // tryParse zwraca null zamiast rzucać
  final liczby = [for (final w in wejscia) int.tryParse(w)];
  print(liczby);
  print('suma poprawnych: ${liczby.nonNulls.fold(0, (a, b) => a + b)}');

  final konfiguracja = {'port': '8080'};
  // Brak klucza to nie wyjątek, tylko null — wartość domyślna przez ??
  final timeout = int.tryParse(konfiguracja['timeout'] ?? '') ?? 30;
  print('timeout: $timeout');
}
// Oczekiwane wyjście:
// [42, null, 7]
// suma poprawnych: 49
// timeout: 30
```

Wyjątki są też **kosztowniejsze** niż zwykły powrót z funkcji (trzeba zebrać ślad stosu), więc nie używaj ich do sterowania pętlą na gorącej ścieżce.

---

## `finally` — sprzątanie

Blok `finally` wykonuje się **zawsze**: po normalnym zakończeniu `try`, po `return` wewnątrz `try` i po rzuceniu wyjątku (złapanego lub nie). Służy do sprzątania: zamknięcia pliku, zwolnienia zasobu, przywrócenia stanu.

Warto zapamiętać:

- `finally` dotyczy jednego **bloku** `try`, a nie całej funkcji. Kilka zasobów to kilka zagnieżdżonych `try`/`finally` (albo jeden blok sprzątający je w odwrotnej kolejności niż je otwarto).
- Nie wykonuj `return` ani `throw` w samym `finally`: zastąpiłby on wynik lub wyjątek z `try` i zgubił oryginalny błąd. Lint `control_flow_in_finally` to wyłapuje.

```dart
List<String> dziennik = [];

String przetworz(String nazwa, {required bool zawiedz}) {
  dziennik.add('otwarto $nazwa');
  try {
    if (zawiedz) {
      throw FormatException('uszkodzony nagłówek', nazwa);
    }
    return 'treść $nazwa';
  } finally {
    // wykona się po return i po throw
    dziennik.add('zamknięto $nazwa');
  }
}

void main() {
  print(przetworz('a.txt', zawiedz: false));
  try {
    przetworz('b.txt', zawiedz: true);
  } on FormatException catch (e) {
    print('błąd: ${e.message} (${e.source})');
  }
  print(dziennik);
}
// Oczekiwane wyjście:
// treść a.txt
// błąd: uszkodzony nagłówek (b.txt)
// [otwarto a.txt, zamknięto a.txt, otwarto b.txt, zamknięto b.txt]
```

---

## `rethrow` i ślad stosu

Czasem chcesz zareagować na błąd częściowo (zalogować, policzyć) i przekazać go dalej. Służy do tego `rethrow`: rzuca **ten sam** obiekt z **oryginalnym** śladem stosu. Gdybyś napisał `throw e`, ślad stosu zaczynałby się w bloku `catch`, a nie tam, gdzie błąd powstał (lint `use_rethrow_when_possible` podpowie zamianę).

```dart
var nieudane = 0;

int parsujLiczbe(String tekst) {
  try {
    return int.parse(tekst);
  } on FormatException {
    nieudane++; // częściowa reakcja
    rethrow; // ten sam wyjątek, ten sam ślad stosu
  }
}

void main() {
  for (final t in ['1', 'x', 'y']) {
    try {
      print(parsujLiczbe(t));
    } on FormatException catch (e, stos) {
      // ślad prowadzi aż do wnętrza int.parse, a nie kończy się na rethrow
      print('nie liczba: ${e.source}; '
          'ślad sięga int.parse: ${stos.toString().contains('int.parse')}');
    }
  }
  print('nieudanych prób: $nieudane');
}
// Oczekiwane wyjście:
// 1
// nie liczba: x; ślad sięga int.parse: true
// nie liczba: y; ślad sięga int.parse: true
// nieudanych prób: 2
```

Ślad stosu masz zawsze, także dla zwykłych, spodziewanych wyjątków: każdy `catch (e, s)` dostaje pełny `StackTrace`, bez żadnej dodatkowej konfiguracji. Wypisanie go (`print(s)`) pokazuje plik i linię każdej ramki — to pierwsza rzecz, której szukasz przy debugowaniu.

---

## Własne wyjątki i opakowywanie przyczyny

Wbudowane typy (`FormatException`, `IOException`, …) pokrywają ogólne przypadki. Gdy wywołujący ma rozróżniać błędy **twojej** domeny, zdefiniuj własny typ. Wystarczy klasa implementująca `Exception`:

```dart
class BladKonfiguracji implements Exception {
  final String klucz;
  final String powod;
  BladKonfiguracji(this.klucz, this.powod);

  @override
  String toString() => 'BladKonfiguracji($klucz): $powod';
}

int portZKonfiguracji(Map<String, String> konf) {
  final surowy = konf['port'];
  if (surowy == null) {
    throw BladKonfiguracji('port', 'brak wartości');
  }
  return int.tryParse(surowy) ??
      (throw BladKonfiguracji('port', '"$surowy" to nie liczba'));
}

void main() {
  for (final konf in [
    {'port': '80'},
    <String, String>{},
    {'port': 'http'},
  ]) {
    try {
      print('port ${portZKonfiguracji(konf)}');
    } on BladKonfiguracji catch (e) {
      print('$e — używam 8080');
    }
  }
}
// Oczekiwane wyjście:
// port 80
// BladKonfiguracji(port): brak wartości — używam 8080
// BladKonfiguracji(port): "http" to nie liczba — używam 8080
```

Składnię klas (`this.klucz` w konstruktorze, `final` pola, `@override`) omawia dokładnie moduł [5.1](../05-oop/01-classes-constructors.md); tutaj wystarczy ten wzorzec. `implements Exception` nie dodaje żadnych metod — to znacznik mówiący „to spodziewany, obsługiwalny błąd”. Zwróć też uwagę na `?? (throw ...)`: `throw` jest wyrażeniem, więc da się go użyć po prawej stronie `??`.

### Opakowywanie: kontekst i przyczyna

Warstwa wyższa często chce dokleić kontekst („nie wczytano limit.txt: …”), nie gubiąc oryginalnego błędu, a wywołujący — sprawdzić, co było przyczyną. W Darcie nie ma standardowego łańcucha przyczyn — przechowujesz przyczynę i jej ślad stosu w polach własnego wyjątku:

```dart
class BladWczytywania implements Exception {
  final String plik;
  final Object przyczyna;
  final StackTrace stosPrzyczyny;
  BladWczytywania(this.plik, this.przyczyna, this.stosPrzyczyny);

  @override
  String toString() => 'nie wczytano $plik: $przyczyna';
}

int wczytajLimit(String plik, String tresc) {
  try {
    return int.parse(tresc.trim());
  } on FormatException catch (e, s) {
    // kontekst (nazwa pliku) + oryginalny błąd i jego ślad stosu
    throw BladWczytywania(plik, e, s);
  }
}

void main() {
  try {
    wczytajLimit('limit.txt', ' 12a ');
  } on BladWczytywania catch (e) {
    print(e);
    // sprawdzamy typ przyczyny wzorcem
    if (e.przyczyna case FormatException(:final source)) {
      print('źródło przyczyny: "$source"');
    }
  }
}
// Oczekiwane wyjście:
// nie wczytano limit.txt: FormatException: Invalid radix-10 number (at character 1)
// 12a
// ^
//
// źródło przyczyny: "12a"
```

Zauważ, że `toString()` wbudowanego `FormatException` jest wieloliniowy (pokazuje pozycję błędu) — przy logowaniu często lepiej wybrać konkretne pola (`message`, `source`). Wzorzec `case FormatException(:final source)` to dopasowanie z modułu 2.2.

Jeśli chcesz przekazać dalej **ten sam** obiekt błędu, ale z zapamiętanym wcześniej śladem stosu (np. złapanym w innym miejscu), użyj `Error.throwWithStackTrace(blad, stos)`.

> **We Flutterze:** wyjątek rzucony w callbacku (np. obsłudze przycisku) nie zabija aplikacji — framework go zgłasza (w trybie debug zobaczysz czerwony ekran lub log w konsoli) i działa dalej. To wygodne, ale łatwo przeoczyć błąd. Zasady z tego modułu obowiązują bez zmian: łap konkretne `Exception` tam, gdzie umiesz zareagować, a `Error` naprawiaj w kodzie.

---

## Gdzie łapać

Typowy układ w programie:

1. **Nisko** (funkcje parsujące, dostęp do plików) — rzucaj, nie łap. Ewentualnie opakuj w wyjątek swojej domeny.
2. **Na granicy decyzji** (tam, gdzie wiadomo, co zrobić: wartość domyślna, ponowienie, komunikat) — `on KonkretnyTyp catch`.
3. **Na samej górze** (`main`, pętla obsługi żądań) — jedno ogólne `catch (e, s)`, które loguje i kończy pracę w kontrolowany sposób.

Nigdy nie zostawiaj pustego `catch {}` — to po cichu zignorowany błąd (lint `empty_catches` to zgłasza).

---

## Podsumowanie

- Błąd w Darcie jest **rzucany** i leci w górę stosu; sygnatura funkcji tego nie pokazuje — czytaj dokumentację („Throws…”).
- `on Typ catch (e, s)` dopasowuje po typie (także podtypach); klauzule sprawdzane są od góry; `catch` bez `on` łapie wszystko, także błędy programisty.
- `Exception` to spodziewana porażka (obsłuż), `Error` to błąd programisty (napraw kod). Nie łap `RangeError`/`StateError`/`ArgumentError` jako zwykłego wyniku — sprawdź warunek wcześniej.
- Spodziewany brak wartości wyrażaj przez `null` (`tryParse`, `firstOrNull`), a nie wyjątek; typ wyniku z klasą zapieczętowaną poznasz w 5.5.
- `finally` sprząta zawsze, ale dotyczy jednego bloku; nie rób `return`/`throw` w `finally`.
- `rethrow` zachowuje ślad stosu; przy opakowywaniu przechowuj przyczynę i jej `StackTrace` w polach własnego wyjątku.
- Własny wyjątek: `class X implements Exception` z polami kontekstowymi i `toString()`.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność wykonania (Przewidź wynik)

Co wypisze program?

```dart
String krok(List<String> log, String nazwa, {bool rzuc = false}) {
  try {
    log.add('try $nazwa');
    if (rzuc) throw FormatException(nazwa);
    return 'wynik $nazwa';
  } finally {
    log.add('finally $nazwa');
  }
}

void main() {
  final log = <String>[];
  try {
    log.add(krok(log, 'A'));
    log.add(krok(log, 'B', rzuc: true));
    log.add(krok(log, 'C'));
  } on FormatException catch (e) {
    log.add('catch ${e.message}');
  } finally {
    log.add('koniec');
  }
  print(log.join(' | '));
}
```

<details><summary>Odpowiedź</summary>

`try A | finally A | wynik A | try B | finally B | catch B | koniec`

- `finally A` trafia do listy **przed** `wynik A`: wartość do zwrócenia jest już wyliczona, ale `finally` wykonuje się, zanim funkcja faktycznie wróci, a dopiero potem `log.add(...)` w `main` dodaje wynik.
- Wywołanie `B` rzuca; jego `finally` wykona się przed zewnętrznym `catch`.
- `C` nigdy się nie wykona — wyjątek przerwał cały blok `try` w `main` (po wyjątku wykonanie nie wraca do kolejnej instrukcji w `try`).

</details>

### Ćwiczenie 2: Połknięty błąd (Znajdź błąd)

Programista chciał „na wszelki wypadek” zwracać 0 przy każdym błędzie. Funkcja ma sumować pierwsze `n` elementów listy, ale dla poprawnych danych zwraca 0. Dlaczego i jak to poprawić?

```dart
int sumaPierwszych(List<int> liczby, int n) {
  try {
    var suma = 0;
    for (var i = 0; i <= n; i++) {
      suma += liczby[i];
    }
    return suma;
  } catch (e) {
    return 0;
  }
}

void main() {
  print(sumaPierwszych([1, 2, 3], 3));
  print(sumaPierwszych([1, 2, 3, 4], 2));
}
// Oczekiwane wyjście:
// 0
// 6
```

<details><summary>Odpowiedź</summary>

Pętla ma błąd o jeden (`i <= n` zamiast `i < n`). Dla `n == 3` odwołuje się do `liczby[3]`, co rzuca `RangeError` — błąd programisty. Ogólne `catch (e)` złapało go i zamieniło na „0”, więc bug jest niewidoczny, a drugi wynik (`6` zamiast `3`) jest po prostu zły.

Poprawka: usuń `try`/`catch` (tu nie ma żadnej spodziewanej porażki), popraw warunek pętli, a kontrakt `n` sprawdź jawnie:

```dart
int sumaPierwszych(List<int> liczby, int n) {
  RangeError.checkValueInInterval(n, 0, liczby.length, 'n');
  var suma = 0;
  for (var i = 0; i < n; i++) {
    suma += liczby[i];
  }
  return suma;
}

void main() {
  print(sumaPierwszych([1, 2, 3], 3));
  print(sumaPierwszych([1, 2, 3, 4], 2));
}
// Oczekiwane wyjście:
// 6
// 3
```

</details>

### Ćwiczenie 3: Parsowanie wpisu (Przepisz idiomatycznie)

Poniższy kod działa, ale zgłasza błędy w stylu „kod błędu w wyniku”: funkcja zwraca rekord z polem `blad` i fikcyjnymi wartościami (`''`, `0`), gdy coś pójdzie nie tak. Opis błędu to zwykły tekst, więc wywołujący nie odróżni braku `=` od złej wartości inaczej niż porównując napisy. Przepisz go idiomatycznie: wyrzuć pole `blad` z wyniku, a błąd zgłaszaj własnym wyjątkiem, który zachowuje przyczynę.

```dart
(String, int, String?) parsuj(String linia) {
  final i = linia.indexOf('=');
  if (i < 0) {
    return ('', 0, "brak '='");
  }
  final n = int.tryParse(linia.substring(i + 1));
  if (n == null) {
    return ('', 0, 'to nie liczba');
  }
  return (linia.substring(0, i), n, null);
}

void main() {
  for (final l in ['a=1', 'b', 'c=x']) {
    final (k, n, blad) = parsuj(l);
    if (blad != null) {
      print('pomijam: $l');
      continue;
    }
    print('$k $n');
  }
}
// Oczekiwane wyjście:
// a 1
// pomijam: b
// pomijam: c=x
```

<details><summary>Rozwiązanie</summary>

Funkcja zwraca tylko to, co jest wynikiem — rekord `(String, int)` (składnia z modułu 3.1) — a błąd jest rzucany. Przyczyna to `FormatException` z opisem i (dla złej wartości) źródłem, a sprawdzanie pola `blad` zastępuje klauzula `on`. Wywołujący nie może już przypadkiem użyć fikcyjnych wartości `''` i `0`.

```dart
class BladWpisu implements Exception {
  final String linia;
  final FormatException przyczyna;
  BladWpisu(this.linia, this.przyczyna);

  @override
  String toString() => 'zły wpis $linia: ${przyczyna.message}';
}

(String, int) parsuj(String linia) {
  final i = linia.indexOf('=');
  if (i < 0) {
    throw BladWpisu(linia, const FormatException("brak '='"));
  }
  final wartosc = linia.substring(i + 1);
  final n = int.tryParse(wartosc);
  if (n == null) {
    throw BladWpisu(linia, FormatException('to nie liczba', wartosc));
  }
  return (linia.substring(0, i), n);
}

void main() {
  for (final l in ['a=1', 'b', 'c=x']) {
    try {
      final (k, n) = parsuj(l);
      print('$k $n');
    } on BladWpisu catch (e) {
      print('pomijam: ${e.linia} (${e.przyczyna.message})');
    }
  }
}
// Oczekiwane wyjście:
// a 1
// pomijam: b (brak '=')
// pomijam: c=x (to nie liczba)
```

</details>

### Ćwiczenie 4: Wczytywanie konfiguracji z raportem (Zadanie)

Napisz funkcję `Map<String, int> wczytaj(List<String> linie, List<String> raport)`, która parsuje linie w formacie `klucz=liczba`:

- puste linie i linie zaczynające się od `#` pomija;
- dla linii bez `=` albo z wartością niebędącą liczbą rzuca własny wyjątek `BladLinii` (pola: numer linii liczony od 1, treść, opis) — **wewnątrz** funkcji pomocniczej `parsujLinie`;
- `wczytaj` łapie wyłącznie `BladLinii`, dopisuje `toString()` wyjątku do `raport` i kontynuuje;
- niezależnie od błędów, w bloku `finally` dopisuje do raportu linię `przetworzono N linii`.

| Wejście | Wynik / raport |
|---------|----------------|
| `['# serwer', 'port=80', 'host', 'limit=1k', 'retry=3']` | `{port: 80, retry: 3}`, raport: błąd linii 3, błąd linii 4, `przetworzono 5 linii` |

Wskazówki: `int.tryParse` + `throw` zamiast łapania `FormatException`; zastanów się, gdzie postawić `finally`, żeby wykonało się dokładnie raz.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
class BladLinii implements Exception {
  final int numer;
  final String tresc;
  final String opis;
  BladLinii(this.numer, this.tresc, this.opis);

  @override
  String toString() => 'linia $numer ("$tresc"): $opis';
}

(String, int)? parsujLinie(int numer, String linia) {
  final t = linia.trim();
  if (t.isEmpty || t.startsWith('#')) return null;
  final i = t.indexOf('=');
  if (i < 0) throw BladLinii(numer, t, "brak '='");
  final wartosc = int.tryParse(t.substring(i + 1));
  if (wartosc == null) throw BladLinii(numer, t, 'wartość nie jest liczbą');
  return (t.substring(0, i), wartosc);
}

Map<String, int> wczytaj(List<String> linie, List<String> raport) {
  final wynik = <String, int>{};
  try {
    for (var i = 0; i < linie.length; i++) {
      try {
        final wpis = parsujLinie(i + 1, linie[i]);
        if (wpis != null) wynik[wpis.$1] = wpis.$2;
      } on BladLinii catch (e) {
        raport.add(e.toString());
      }
    }
    return wynik;
  } finally {
    raport.add('przetworzono ${linie.length} linii');
  }
}

void main() {
  final raport = <String>[];
  final konf = wczytaj(
    ['# serwer', 'port=80', 'host', 'limit=1k', 'retry=3'],
    raport,
  );
  print(konf);
  raport.forEach(print);
}
// Oczekiwane wyjście:
// {port: 80, retry: 3}
// linia 3 ("host"): brak '='
// linia 4 ("limit=1k"): wartość nie jest liczbą
// przetworzono 5 linii
```

Wewnętrzny `try` obejmuje jedną linię, więc błąd nie przerywa pętli (błędna linia działa jak `continue`). Zewnętrzny `try`/`finally` gwarantuje jeden wpis podsumowania, nawet gdyby w pętli poleciał nieprzewidziany błąd.

</details>

---

**Następny moduł:** [Asercje](02-assert.md)
