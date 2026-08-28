---
id: "2.2"
title: "Switch i dopasowywanie wzorców"
difficulty: "beginner"
section: "02-control-flow"
prerequisites:
  - "Operatory"
  - "Kolekcje: List, Set, Map i Iterable"
  - "Instrukcje warunkowe i pętle"
---

# 2.2 Switch i dopasowywanie wzorców

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Operatory](../01-basics/02-operators.md), [Kolekcje: List, Set, Map i Iterable](../01-basics/05-collections.md), [Instrukcje warunkowe i pętle](01-conditionals-loops.md)
- **Cele nauki:**
  1. Pisać instrukcję `switch` bez nawyków z innych języków i bez typowych pułapek (pusty `case`, wartości niestałe w `case`)
  2. Używać wyrażenia `switch`, które zwraca wartość, zamiast przypisywania zmiennej w każdej gałęzi
  3. Stosować wzorce stałe, relacyjne (`>= 400 && < 500`), logiczne (`||`, `&&`), wildcard `_`, wzorce typów (zamiast rzutowań) i proste wzorce list
  4. Dodawać warunki `when` i wiedzieć, kiedy są lepsze od wzorca relacyjnego
  5. Rozumieć, kiedy kompilator wymaga obsłużenia wszystkich przypadków (wyczerpywalność) i czym zastąpić `switch` bez wyrażenia

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Instrukcja | `switch (x) { case 1: ... }` | Nawiasy obowiązkowe; niepusty `case` nie przechodzi dalej, `break` zbędny |
| Pusty `case 1:` | **przechodzi** do następnego `case` | Nie znaczy „nic nie rób” — największa pułapka |
| Kilka wartości w gałęzi | `case 200 \|\| 201 \|\| 204:` | Przecinek w `case` to błąd składni |
| Wartość w `case` | tylko **stałe** i wzorce | Wartości z czasu działania sprawdzasz w `when` |
| Wyrażenie `switch` | `var x = switch (v) { 1 => 'a', _ => 'b' };` | Zwraca wartość; musi być wyczerpujące |
| Rozpoznawanie typu | `case int n:` | Wzorzec typu od razu wiąże zmienną właściwego typu |
| Kompletność | sprawdzana dla `bool`, `enum`, typów `sealed` i każdego wyrażenia `switch` | `_` przy `enum` wyłącza pomoc kompilatora |
| `switch` bez wyrażenia | nie istnieje | Użyj `if`/`else if` albo `switch` na rekordzie |

W skrócie: podstawowy `switch` wygląda znajomo, a Dart dokłada **wzorce** (patterns) — małe opisy kształtu wartości, które `case` sprawdza i z których potrafi wyciągnąć zmienne.

## Instrukcja `switch`

Podstawowa postać: wartość porównywana jest z kolejnymi `case` od góry, wykonuje się pierwsza pasująca gałąź, a `default` łapie resztę. Niepusty `case` **nie przechodzi** do następnego, więc `break` na końcu gałęzi jest zbędny i w idiomatycznym kodzie się go nie pisze (wykrywa go lint `unnecessary_breaks`, spoza zestawu `recommended`).

```dart
void main() {
  var polecenie = 'stop';

  switch (polecenie) {
    case 'start':
      print('Uruchamiam');
    case 'stop':
      print('Zatrzymuję'); // brak break — następny case się nie wykona
    case 'restart':
      print('Restartuję');
    default:
      print('Nieznane polecenie: $polecenie');
  }
}
// Oczekiwane wyjście:
// Zatrzymuję
```

Każdy `case` ma własny zakres (scope), więc w dwóch gałęziach możesz zadeklarować zmienną o tej samej nazwie.

### Pusty `case` przechodzi dalej

Tu łatwo się pomylić: `case` bez instrukcji nie oznacza „nic nie rób”, tylko **przechodzi** do następnego — to sposób grupowania wartości odziedziczony po C.

```dart
void main() {
  var dzien = 'sobota';

  switch (dzien) {
    case 'sobota': // pusty — przechodzi do 'niedziela'
    case 'niedziela':
      print('Weekend');
    default:
      print('Dzień roboczy');
  }
}
// Oczekiwane wyjście:
// Weekend
```

> **Pułapka:** jeśli napiszesz `case 'sobota':` bez ciała, żeby celowo zignorować sobotę, sobota wykona kod z następnej gałęzi. Gdy naprawdę chcesz „nic nie rób”, wpisz w ciele samo `break;` z komentarzem (`case 'sobota': break; // celowo nic`) — to jedyne miejsce, gdzie `break` w `switch` ma sens. W nowym kodzie zamiast pustych `case` grupuj wartości wzorcem `||` (niżej).

Jawne przejście do innej gałęzi zapisuje się jako `continue etykieta;` skaczące do oznaczonego `case`. Działa, ale w praktyce prawie się go nie używa — zwykle czytelniej jest wydzielić wspólny kod.

### Grupowanie wartości: `||`

Kilku wartości w jednym `case` nie wymienia się po przecinku — w Darcie przecinek jest tu błędem składni. Tę rolę pełni **wzorzec logiczny „lub”** `||`:

```dart
void main() {
  for (var kod in [201, 302, 418]) {
    switch (kod) {
      case 200 || 201 || 204:
        print('$kod: Sukces');
      case 301 || 302:
        print('$kod: Przekierowanie');
      default:
        print('$kod: Inny kod');
    }
  }
}
// Oczekiwane wyjście:
// 201: Sukces
// 302: Przekierowanie
// 418: Inny kod
```

`200 || 201` w `case` to nie jest wyrażenie logiczne na liczbach (takie by się nie skompilowało), tylko wzorzec: „pasuje, jeśli pasuje którykolwiek z wzorców”. Wzorce mają własną mini-gramatykę, którą poznasz w tym module.

### `case` przyjmuje tylko stałe

Jeśli przywykłeś do `case` z dowolnym wyrażeniem, np. zmienną, uważaj: w Darcie `case` to wzorzec, a wartość porównywana w nim musi być **stałą czasu kompilacji** (literał, `const`, wartość enuma):

```dart
// ❌ BŁĄD KOMPILACJI — wartość w case musi być stałą
void main() {
  var limit = 100;
  var wartosc = int.parse('100');

  switch (wartosc) {
    // error: The expression of a constant pattern must be a valid constant.
    case limit:
      print('Osiągnięto limit');
  }
}
```

Masz trzy wyjścia: zadeklarować `limit` jako `const`, porównać zwykłym `if`, albo użyć warunku `when` (opisany niżej):

```dart
void main() {
  var limit = int.parse('100'); // wartość znana dopiero w czasie działania
  var wartosc = 100;

  switch (wartosc) {
    case _ when wartosc == limit:
      print('Osiągnięto limit');
    case _ when wartosc > limit:
      print('Przekroczono limit');
    default:
      print('W normie');
  }
}
// Oczekiwane wyjście:
// Osiągnięto limit
```

Takie `switch` z samymi `when` działa, ale jest tylko dłuższym zapisem łańcucha `if`/`else if` — w prawdziwym kodzie wybierz `if`.

## Wyrażenie `switch`

Częsty schemat w instrukcji `switch` to zadeklarowanie zmiennej przed nim i przypisywanie jej wartości w każdej gałęzi. Łatwo wtedy o gałąź, która zapomni przypisania. Dart ma zamiast tego **wyrażenie** `switch` (switch expression), które samo zwraca wartość:

```dart
void main() {
  var ocena = 4;

  var opis = switch (ocena) {
    6 => 'celujący',
    5 => 'bardzo dobry',
    4 => 'dobry',
    3 => 'dostateczny',
    2 => 'dopuszczający',
    1 => 'niedostateczny',
    _ => 'nieznana ocena',
  };

  print('Ocena $ocena: $opis');
}
// Oczekiwane wyjście:
// Ocena 4: dobry
```

Różnice względem instrukcji:

- gałąź ma postać `wzorzec => wyrażenie`, gałęzie oddziela przecinek, nie ma słowa `case`;
- zamiast `default` piszesz `_` — **wildcard**, wzorzec pasujący do wszystkiego;
- po `=>` stoi jedno wyrażenie, nie blok instrukcji — do efektów ubocznych (kilka `print`, pętle) używaj instrukcji `switch`;
- wyrażenie musi być **wyczerpujące** (exhaustive): dla każdej możliwej wartości jakaś gałąź musi pasować, inaczej kod się nie skompiluje. Dla `int` czy `String` oznacza to praktycznie zawsze `_` na końcu.

Wyrażenia `switch` można używać wszędzie, gdzie wolno użyć wyrażenia: w inicjalizacji zmiennej, w `return`, jako argument, w interpolacji.

> **We Flutterze:** wyrażenie `switch` to codzienność w metodzie `build`: „dla tego stanu pokaż ten widżet”. Ponieważ jest wyrażeniem, można je wstawić bezpośrednio jako argument konstruktora widżetu, bez pomocniczej zmiennej.

## Wzorce w `case`

Każdy `case` (i każda gałąź wyrażenia `switch`) zawiera wzorzec. Na tym etapie potrzebujesz siedmiu rodzajów:

| Wzorzec | Przykład | Pasuje, gdy… |
|---------|----------|--------------|
| stały | `404`, `'stop'`, `null` | wartość `==` stała |
| relacyjny | `>= 400`, `< 0`, `!= 0` | porównanie ze stałą jest prawdziwe |
| logiczny „lub” | `'a' \|\| 'b'` | pasuje którykolwiek podwzorzec |
| logiczny „i” | `>= 400 && < 500` | pasują oba podwzorce |
| wildcard | `_` | zawsze |
| zmienna | `var n` | zawsze; wiąże wartość ze zmienną `n` |
| zmienna z typem | `int n`, `String s` | wartość jest danego typu; wiąże ją ze zmienną tego typu |

Wzorce relacyjne i logiczne pozwalają wyrazić zakresy bez żadnych dodatkowych warunków:

```dart
void main() {
  for (var kod in [102, 200, 307, 404, 503, 999]) {
    var kategoria = switch (kod) {
      >= 100 && < 200 => 'Informacja',
      >= 200 && < 300 => 'Sukces',
      >= 300 && < 400 => 'Przekierowanie',
      >= 400 && < 500 => 'Błąd klienta',
      >= 500 && < 600 => 'Błąd serwera',
      _ => 'Niepoprawny kod',
    };
    print('$kod → $kategoria');
  }
}
// Oczekiwane wyjście:
// 102 → Informacja
// 200 → Sukces
// 307 → Przekierowanie
// 404 → Błąd klienta
// 503 → Błąd serwera
// 999 → Niepoprawny kod
```

Kilka szczegółów:

- W `>= 400 && < 500` po lewej stronie operatora nie ma nic — porównywana jest zawsze wartość, na którą patrzy `switch`. To nie jest wyrażenie `kod >= 400 && kod < 500`.
- `&&` wiąże silniej niż `||`, jak w wyrażeniach. Nawiasy też działają: `(1 || 2) && != 3`.
- Gałęzie sprawdzane są **od góry**; pierwsza pasująca wygrywa. Kompilator ostrzega o gałęzi, której nie da się osiągnąć, tylko w prostych przypadkach (np. powtórzona stała). Nakładających się zakresów nie wykrywa — `>= 0` przed `>= 100` po cichu „zjada” duże liczby.

### Zmienna we wzorcu

Wzorzec `var n` pasuje zawsze i zapisuje dopasowaną wartość w nowej zmiennej. Sam w sobie przydaje się rzadko (masz przecież wartość, na której robisz `switch`), ale staje się niezbędny w połączeniu z listami i z `when`.

> **Pułapka:** w `case` gołe `limit` oznacza „porównaj ze stałą `limit`”, a `var limit` — „pasuje zawsze, zapisz wartość w nowej zmiennej `limit`”. Dopisanie `var`, żeby pozbyć się błędu „must be a valid constant”, nie naprawi kodu, tylko zmieni znaczenie `case` na „zawsze”.

## Warunek `when`

Po wzorcu możesz dopisać `when` z dowolnym wyrażeniem logicznym (guard). Gałąź pasuje, gdy pasuje wzorzec **i** warunek jest prawdziwy. Warunek widzi zmienne związane przez wzorzec:

```dart
void main() {
  var progPremium = int.parse('500'); // np. z konfiguracji

  for (var kwota in [-20, 0, 120, 800]) {
    var opis = switch (kwota) {
      < 0 => 'zwrot',
      0 => 'darmowe',
      var k when k >= progPremium => 'premium ($k zł)',
      var k when k.isEven => 'zwykłe, parzysta kwota ($k zł)',
      _ => 'zwykłe',
    };
    print(opis);
  }
}
// Oczekiwane wyjście:
// zwrot
// darmowe
// zwykłe, parzysta kwota (120 zł)
// premium (800 zł)
```

Kiedy co wybrać:

- porównanie ze **stałą** → wzorzec relacyjny (`>= 500`); jest krótszy i kompilator może go analizować;
- porównanie z wartością znaną dopiero w czasie działania (`progPremium`), wywołanie metody (`k.isEven`) albo zależność między kilkoma zmiennymi → `when`.

Gałąź z `when` nigdy nie liczy się do wyczerpywalności — kompilator nie wie, czy warunek kiedykolwiek będzie prawdziwy. Dlatego powyżej potrzebne jest końcowe `_`.

## Wzorce typów

Gdy masz wartość dowolnego typu (w Darcie „cokolwiek, także null” to `Object?`) i chcesz postąpić zależnie od tego, czym faktycznie jest, nie potrzebujesz osobnej konstrukcji ani rzutowań. Rozpoznawanie typu to zwykły `switch` ze **wzorcem zmiennej z typem**: `int n` pasuje, gdy wartość jest typu `int`, i od razu wiąże ją ze zmienną `n` typu `int`. Można go łączyć z `when`, a w wyrażeniu `switch` — zwracać wartość:

```dart
void main() {
  var wartosci = <Object?>[
    42,
    -1,
    'dart',
    '',
    [1, 2],
    3.14,
    null,
  ];

  for (var w in wartosci) {
    var opis = switch (w) {
      int n when n < 0 => 'ujemny int $n',
      int n => 'int, następny to ${n + 1}',
      String s when s.isEmpty => 'pusty napis',
      String s => 'napis "$s" (${s.length} znaki)',
      List lista => 'lista, ${lista.length} elementy',
      null => 'null',
      _ => 'inny typ: $w',
    };
    print(opis);
  }
}
// Oczekiwane wyjście:
// int, następny to 43
// ujemny int -1
// napis "dart" (4 znaki)
// pusty napis
// lista, 2 elementy
// inny typ: 3.14
// null
```

Gałąź domyślna (`_`) jest potrzebna, bo typ `Object?` może mieć nieskończenie wiele podtypów. Każda gałąź ma własną zmienną dokładnego typu, więc nie trzeba niczego rzutować. Wzorce typów potrafią też zaglądać do wnętrza obiektów i współpracują z klasami `sealed` — to temat modułu [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md).

## Proste wzorce list

Wzorzec listy `[...]` sprawdza długość listy i dopasowuje jej elementy do podwzorców. W połączeniu ze zmiennymi świetnie nadaje się do rozbioru prostych poleceń tekstowych — zamiast serii `if (slowa.length == ...)` i odczytów po indeksach:

```dart
void main() {
  var linie = ['idz 10 20', 'powiedz ala ma kota', 'stop', '', 'skacz'];

  for (var linia in linie) {
    var slowa = linia.split(' ');
    var wynik = switch (slowa) {
      ['stop'] => 'Koniec',
      ['idz', var x, var y] => 'Ruch do ($x, $y)',
      ['powiedz', ...var reszta] => 'Mówię: ${reszta.join(' ')}',
      [''] => 'Pusta linia',
      [var nieznane, ...] => 'Nieznane polecenie: $nieznane',
      [] => 'Brak słów',
    };
    print(wynik);
  }
}
// Oczekiwane wyjście:
// Ruch do (10, 20)
// Mówię: ala ma kota
// Koniec
// Pusta linia
// Nieznane polecenie: skacz
```

- `['stop']` pasuje tylko do listy o długości dokładnie 1 z elementem `'stop'`.
- `['idz', var x, var y]` wymaga dokładnie trzech elementów; drugi i trzeci trafiają do `x` i `y`.
- `...` (rest) pasuje do dowolnej liczby pozostałych elementów; `...var reszta` zapisuje je jako listę.
- `''.split(' ')` zwraca `['']`, nie pustą listę — stąd osobna gałąź.
- Ostatnie dwie gałęzie razem pokrywają każdą listę, więc `_` nie jest potrzebne — kompilator to sprawdził.

Wzorce list mają więcej możliwości (zagnieżdżanie, użycie poza `switch`, pułapki przy deklaracjach) — wszystko to jest w module [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md).

## Wyczerpywalność

Kompilator Darta sprawdza, czy `switch` obsługuje wszystkie możliwe wartości. Zasady na start:

- **wyrażenie** `switch` musi być wyczerpujące zawsze;
- **instrukcja** `switch` musi być wyczerpująca, gdy typ ma skończony, znany zbiór wartości: `bool`, `enum`, typ `sealed` (moduł 5.5). Instrukcja na `int` czy `String` może pominąć część wartości — wtedy po prostu nic się nie wykona.

Kompilator nie rozumie arytmetyki: nie wie, że `< 0`, `0` i `> 0` razem pokrywają każdą liczbę całkowitą. Dla `int` czy `String` dopisz `_`:

```dart
// ❌ BŁĄD KOMPILACJI — kompilator nie wie, że te zakresy pokrywają wszystkie int
void main() {
  var n = int.parse('7');
  // error: The type 'int' isn't exhaustively matched by the switch cases since it
  // doesn't match the pattern 'int()'. Try adding a wildcard pattern or cases that
  // match 'int()'.
  var znak = switch (n) {
    < 0 => 'ujemna',
    0 => 'zero',
    > 0 => 'dodatnia',
  };
  print(znak);
}
```

```dart
// ✅ POPRAWNIE — ostatnia gałąź jako _
void main() {
  var n = int.parse('7');
  var znak = switch (n) {
    < 0 => 'ujemna',
    0 => 'zero',
    _ => 'dodatnia',
  };
  print(znak);
}
// Oczekiwane wyjście:
// dodatnia
```

Dla `bool` wystarczą `true` i `false`, bez `_`.

### Zapowiedź: `switch` na enumie

Prawdziwą wartość wyczerpywalności widać przy typach wyliczeniowych (enum, szczegóły w module [Typy wyliczeniowe (enum)](../05-oop/04-enums.md)). Jeśli nie użyjesz `_`, dodanie nowej wartości do enuma sprawi, że **każdy** `switch`, który jej nie obsługuje, przestanie się kompilować — kompilator wskaże wszystkie miejsca do poprawienia. W językach, w których wyliczenia to zwykłe stałe liczbowe, takiej kontroli nie ma.

```dart
enum Swiatlo { czerwone, zolte, zielone }

void main() {
  Swiatlo s = .zolte; // dot shorthand: typ jest znany, więc wystarczy .zolte

  var akcja = switch (s) {
    .czerwone => 'stój',
    .zolte => 'przygotuj się',
    .zielone => 'jedź',
  };
  print(akcja);
}
// Oczekiwane wyjście:
// przygotuj się
```

Zapis `.zolte` zamiast `Swiatlo.zolte` to *dot shorthand* (Dart 3.10): gdy kompilator zna oczekiwany typ, nazwę typu można pominąć. Gdybyś dopisał do enuma `migajace` i nie dodał gałęzi, dostałbyś błąd `The type 'Swiatlo' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'Swiatlo.migajace'`.

> **Rada:** przy `enum` i typach `sealed` **nie dopisuj** `_` ani `default`, jeśli nie musisz. Wildcard wyłącza pomoc kompilatora przy dodawaniu nowych wariantów.

## Zamiast `switch {}` bez wyrażenia

W niektórych językach popularny jest `switch` bez wyrażenia (tagless switch), w którym każdy `case` to dowolny warunek logiczny — czytelniejszy zapis łańcucha `if`. Dart nie ma tej formy. Zależnie od sytuacji:

1. **Warunki dotyczą różnych zmiennych** → zwykły łańcuch `if`/`else if`. To idiomatyczny odpowiednik.
2. **Wszystkie warunki porównują tę samą wartość ze stałymi** → `switch` na tej wartości ze wzorcami relacyjnymi (jak przy kodach HTTP wyżej).
3. **Potrzebujesz wartości i chcesz, żeby kompilator sprawdził, że rozważyłeś wszystkie kombinacje kilku warunków** → wyrażenie `switch` na krotce wartości logicznych. Zapis `(a, b)` tworzy **rekord** — parę wartości (szczegóły w module [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md)):

```dart
void main() {
  var temp = int.parse('-3');
  var wiatr = int.parse('60');

  // Kompilator sprawdza, że obsłużono wszystkie 4 kombinacje
  var komunikat = switch ((temp < 0, wiatr > 50)) {
    (true, true) => 'mróz i wichura',
    (true, false) => 'mróz',
    (false, true) => 'wichura',
    (false, false) => 'spokojnie',
  };
  print(komunikat);
}
// Oczekiwane wyjście:
// mróz i wichura
```

Spotkasz też zapis `switch (true) { case _ when temp < 0: ... }`. Kompiluje się, ale to tylko przebrany łańcuch `if` — nie używaj go.

## Podsumowanie

- Niepusty `case` nie przechodzi dalej, `break` jest zbędny. **Pusty** `case` przechodzi do następnego — nie znaczy „nic nie rób”.
- Wartości grupujesz wzorcem `||` (`case 200 || 201:`), nie przecinkiem.
- W `case` stoi wzorzec ze stałymi; wartości znane w czasie działania sprawdzasz w `when` albo w `if`.
- Wyrażenie `switch` (`wzorzec => wartość`, `_` jako domyślna gałąź) zastępuje schemat „zmienna + przypisanie w każdym `case`”.
- Wzorce relacyjne i logiczne (`>= 400 && < 500`) wyrażają zakresy bez warunków; `when` służy do warunków niestałych i zależności między zmiennymi.
- Wzorzec typu (`int n`, `String s`) rozpoznaje typ wartości i od razu daje zmienną właściwego typu.
- Wzorce list (`['idz', var x, var y]`, `...var reszta`) sprawdzają długość i rozbierają listę.
- Wyrażenie `switch` musi być wyczerpujące; dla `int`/`String` potrzebne jest `_`, a przy `enum` lepiej go nie używać, żeby kompilator pilnował nowych wartości.
- Zamiast `switch` bez wyrażenia używaj `if`/`else if`, `switch` z wzorcami relacyjnymi albo `switch` na rekordzie wartości logicznych.

## Ćwiczenia

### Ćwiczenie 1: Pusty case i kolejność gałęzi (Przewidź wynik)

Co wypisze program?

```dart
void main() {
  for (var n in [0, 1, 7, 150]) {
    switch (n) {
      case 0:
      case 1:
        print('$n: mało');
      case >= 0:
        print('$n: nieujemna');
      case >= 100:
        print('$n: dużo');
    }
  }
}
```

<details>
<summary>Odpowiedź</summary>

```
0: mało
1: mało
7: nieujemna
150: nieujemna
```

- `case 0:` jest pusty, więc dla `0` wykonanie przechodzi do `case 1:` — pusty `case` nie znaczy „nic nie rób”.
- Po wykonaniu gałęzi `case 1:` nie ma przejścia do `case >= 0` (niepusty `case` nie przechodzi dalej).
- Dla `150` pierwsza pasująca gałąź to `>= 0`; `>= 100` nigdy się nie wykona. Kompilator tego nie zgłasza, bo nie analizuje nakładania się zakresów. Poprawka: zamień kolejność gałęzi (najpierw węższy zakres).
- `switch` jest instrukcją na `int`, więc nie musi być wyczerpujący — liczba ujemna po prostu nic by nie wypisała.

</details>

### Ćwiczenie 2: Opłata parkingowa (Znajdź błąd)

Ktoś z nawykami z innych języków napisał funkcję liczącą opłatę za parkowanie w złotych. Kod się nie kompiluje, a po „naprawieniu” przez dopisanie `var` daje złe wyniki. Znajdź oba problemy i popraw.

```dart
// ❌ BŁĄD KOMPILACJI — znajdź przyczyny
int oplata(int minuty) {
  var darmowe = 15;
  var limitDobowy = 60;
  var stawka = 0;
  switch (minuty) {
    case darmowe:
      stawka = 0;
    case < 60:
      stawka = 5;
    case >= 60, < 180:
      stawka = 12;
    default:
      stawka = 30;
  }
  return stawka > limitDobowy ? limitDobowy : stawka;
}
```

Oczekiwane: do 15 minut włącznie — 0 zł, poniżej 60 — 5 zł, od 60 do 179 — 12 zł, dalej — 30 zł.

<details>
<summary>Odpowiedź</summary>

1. `case darmowe:` — `darmowe` to zmienna, a `case` wymaga stałej. Dopisanie `var` (`case var darmowe:`) kompiluje się, ale tworzy **nową** zmienną pasującą do każdej wartości, więc opłata zawsze wyniosłaby 0. Poza tym intencja to „do 15 minut”, czyli zakres, a nie równość.
2. `case >= 60, < 180:` — przecinek to nawyk z innych języków (i tam oznacza raczej „lub”); w Darcie „i” zapisuje się jako `&&`.
3. Zmienna `stawka` przypisywana w każdej gałęzi to zbędny schemat — w Darcie naturalne jest wyrażenie `switch`. Limit dobowy był martwym kodem (żadna stawka go nie przekracza), więc znika.

```dart
const darmoweMinuty = 15;

int oplata(int minuty) {
  return switch (minuty) {
    <= darmoweMinuty => 0,
    < 60 => 5,
    >= 60 && < 180 => 12,
    _ => 30,
  };
}

void main() {
  for (var m in [10, 15, 16, 59, 60, 179, 180]) {
    print('$m min → ${oplata(m)} zł');
  }
}
// Oczekiwane wyjście:
// 10 min → 0 zł
// 15 min → 0 zł
// 16 min → 5 zł
// 59 min → 5 zł
// 60 min → 12 zł
// 179 min → 12 zł
// 180 min → 30 zł
```

Stała `const` może stać we wzorcu relacyjnym. Zamiast `>= 60 && < 180` wystarczyłoby `< 180` (wartości poniżej 60 obsłużyła już wcześniejsza gałąź), ale jawny zakres jest odporny na zmianę kolejności gałęzi.

</details>

### Ćwiczenie 3: Klasyfikacja znaków (Przepisz idiomatycznie)

Poniższa funkcja działa, ale to długi łańcuch `if` z powtarzanymi porównaniami. Przepisz ją idiomatycznie, używając wyrażenia `switch` i wzorców (bez `when`):

```dart
String klasa(String znak) {
  final kod = znak.codeUnitAt(0);
  if (znak == 'a' || znak == 'e' || znak == 'i' || znak == 'o' || znak == 'u' || znak == 'y') {
    return 'samogłoska';
  } else if (kod >= 97 && kod <= 122) {
    return 'spółgłoska';
  } else if (kod >= 48 && kod <= 57) {
    return 'cyfra';
  } else if (znak == ' ' || znak == '\t' || znak == '\n') {
    return 'biały znak';
  } else {
    return 'inny';
  }
}

void main() {
  for (var z in ['e', 'k', '7', ' ', '\t', '!']) {
    print('${z.codeUnitAt(0)}: ${klasa(z)}');
  }
}
// Oczekiwane wyjście:
// 101: samogłoska
// 107: spółgłoska
// 55: cyfra
// 32: biały znak
// 9: biały znak
// 33: inny
```

Wskazówka: pojedynczy znak to w Darcie zwykły `String` o długości 1. Napisów nie da się porównywać operatorami `<`/`>` (jest tylko metoda `compareTo`), dlatego zakresy liter wyrażone są przez kody znaków: `znak.codeUnitAt(0)` zwraca `int`, a kody ASCII to: `'0'` = 48, `'9'` = 57, `'a'` = 97, `'z'` = 122. Kody `' '`, `'\t'`, `'\n'` to 32, 9 i 10.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
String klasa(String znak) {
  var samogloska = switch (znak) {
    'a' || 'e' || 'i' || 'o' || 'u' || 'y' => true,
    _ => false,
  };
  if (samogloska) return 'samogłoska';

  return switch (znak.codeUnitAt(0)) {
    >= 97 && <= 122 => 'spółgłoska', // 'a'..'z'
    >= 48 && <= 57 => 'cyfra', // '0'..'9'
    32 || 9 || 10 => 'biały znak', // spacja, \t, \n
    _ => 'inny',
  };
}

void main() {
  for (var z in ['e', 'k', '7', ' ', '\t', '!']) {
    print('${z.codeUnitAt(0)}: ${klasa(z)}');
  }
}
// Oczekiwane wyjście:
// 101: samogłoska
// 107: spółgłoska
// 55: cyfra
// 32: biały znak
// 9: biały znak
// 33: inny
```

Łańcuch `if` rozpadł się na dwa wyrażenia `switch`, bo warunki dotyczą dwóch różnych wartości: samego napisu (samogłoski) i jego kodu (zakresy). Jedno wyrażenie z `when` też by zadziałało, ale wtedy każda gałąź byłaby tylko przebranym `if`. Kody znaków i Unicode omawia moduł [Napisy i Unicode](../01-basics/04-strings.md).

</details>

### Ćwiczenie 4: Kalkulator stosowy (Zadanie)

Napisz program, który wykonuje listę poleceń na stosie liczb całkowitych (`List<int>`). Polecenia to napisy:

| Polecenie | Działanie |
|-----------|-----------|
| `push N` | odłóż liczbę `N` na stos |
| `add` / `mul` | zdejmij dwie liczby, odłóż ich sumę / iloczyn |
| `dup` | zduplikuj liczbę ze szczytu |
| `print` | wypisz szczyt stosu |
| cokolwiek innego | wypisz `błąd: <polecenie>` i kontynuuj |

Dla poleceń: `push 3`, `push 4`, `add`, `dup`, `mul`, `print`, `pop`, `push`, `push x`, `print` program wypisuje:

```
49
błąd: pop
błąd: push
błąd: push x
49
```

Wymagania i wskazówki:

1. Użyj instrukcji `switch` na `linia.split(' ')` ze wzorcami list, np. `['push', var liczba]`.
2. `push x` jest błędem, bo `x` nie jest liczbą: `int.tryParse` zwraca wtedy `null`. Sprawdź to w `when` — gałąź z niespełnionym `when` jest pomijana i `switch` szuka dalej.
3. Na razie załóż, że `add`, `mul` i `dup` dostają wystarczająco dużo liczb na stosie. Ostatni element listy to `stos.last`, zdjęcie — `stos.removeLast()`.
4. Grupy poleceń o wspólnej obsłudze możesz połączyć wzorcem `||`, a wybór działania zrobić wyrażeniem `switch`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
void main() {
  var polecenia = 'push 3;push 4;add;dup;mul;print;pop;push;push x;print';
  var stos = <int>[];

  for (var linia in polecenia.split(';')) {
    switch (linia.split(' ')) {
      case ['push', var tekst] when int.tryParse(tekst) != null:
        stos.add(int.parse(tekst));
      case [var op && ('add' || 'mul')]:
        var b = stos.removeLast();
        var a = stos.removeLast();
        stos.add(switch (op) {
          'add' => a + b,
          _ => a * b,
        });
      case ['dup']:
        stos.add(stos.last);
      case ['print']:
        print(stos.last);
      default:
        print('błąd: $linia');
    }
  }
}
// Oczekiwane wyjście:
// 49
// błąd: pop
// błąd: push
// błąd: push x
// 49
```

- `['push', var tekst] when ...` — wzorzec sprawdza kształt (dwa słowa, pierwsze to `push`), a `when` treść (czy da się sparsować). Dla `push x` warunek jest fałszywy, więc dopasowanie przechodzi aż do `default`.
- `var op && ('add' || 'mul')` łączy wzorce: `||` sprawdza, czy to jedno z dwóch słów, a `var op` zapisuje, które. `&&` we wzorcu znaczy „oba podwzorce muszą pasować do tej samej wartości”.
- Liczba jest parsowana dwa razy (raz w `when`, raz w ciele). Da się tego uniknąć konstrukcją `if (int.tryParse(tekst) case var n?)`, którą poznasz w module [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md).

</details>

---

**Następny moduł:** [Deklaracje funkcji i parametry](../03-functions/01-declarations-params.md)
