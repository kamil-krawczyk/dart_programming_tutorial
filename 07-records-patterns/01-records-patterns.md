---
id: "7.1"
title: "Rekordy i dopasowywanie wzorców"
difficulty: "intermediate"
section: "07-records-patterns"
prerequisites:
  - "Switch i dopasowywanie wzorców"
  - "Klasy i konstruktory"
  - "Modyfikatory klas i klasy zapieczętowane"
---

# 7.1 Rekordy i dopasowywanie wzorców

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Switch i dopasowywanie wzorców](../02-control-flow/02-switch-patterns.md), [Klasy i konstruktory](../05-oop/01-classes-constructors.md), [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Tworzyć rekordy pozycyjne i nazwane, zapisywać ich typy i wiedzieć, kiedy rekord jest lepszy od klasy (a kiedy nie)
  2. Rozumieć równość rekordów — strukturalną, ale płytką
  3. Rozbierać wartości wzorcami w deklaracjach, przypisaniach, pętlach `for-in`, `if-case` i `switch`
  4. Znać wszystkie rodzaje wzorców: stałe, relacyjne, logiczne, zmienne z typem, `as`, `?`, `!`, listy, mapy, rekordy i obiekty
  5. Zastępować sprawdzanie „wartość + flaga obecności” i łańcuchy testów typu wzorcami, a z klasami `sealed` uzyskiwać sprawdzanie wyczerpywalności — i wiedzieć, czego kompilator nie jest w stanie udowodnić

## W pigułce

| Konstrukcja | W Darcie | Na co uważać |
|-------------|----------|--------------|
| Wiele wartości zwracanych | `(int, int) f()` + `var (a, b) = f();` | Rekord to zwykła wartość: zmienna, element listy, klucz mapy, `Future<(int, int)>` |
| Struktura „na chwilę” | Rekord nazwany `(x: 1, y: 2)` | Brak metod, walidacji i dokumentacji pól — do API pisz klasę |
| Równość | `==` na rekordach zawsze się kompiluje | Listy w środku porównywane po tożsamości: `([1], 2) == ([1], 2)` to `false` |
| „Jest albo nie ma” | `if (m[k] case var v?) { ... }`, `if (int.tryParse(s) case var n?)` | Zmienna istnieje tylko w gałęzi „pasuje” |
| Rozpoznawanie typu | `switch (x) { int n => ..., String s => ... }` + rozbiór pól | Jeden wzorzec sprawdza typ **i** zagląda do środka |
| Zamknięty zbiór wariantów | Klasa `sealed` — kompilator sprawdza, że obsłużono wszystkie podtypy | `_` w takim `switch` wyłącza tę kontrolę |
| Wzorzec listy w deklaracji | `var [a, b] = lista;` | Kompiluje się zawsze, przy złej długości rzuca wyjątek |

Nie modeluj błędów rekordem `(T?, String?)`. Błędy w Darcie to wyjątki ([Wyjątki i obsługa błędów](../04-errors/01-exceptions.md)) albo typ wyniku `sealed` (przykład niżej).

## Rekordy

Rekord (record) to anonimowa, niezmienna paczka kilku wartości. Pola mogą być **pozycyjne** (dostęp `$1`, `$2`, …) albo **nazwane**:

```dart
void main() {
  var para = ('Ala', 30); // pozycyjny: (String, int)
  print('${para.$1} ma ${para.$2} lat');

  var osoba = (imie: 'Bartek', wiek: 25); // nazwany: ({String imie, int wiek})
  print('${osoba.imie}, ${osoba.wiek}');

  var punkt = (1.5, 2.5, etykieta: 'A'); // mieszany
  print(punkt);

  var jeden = (42,); // rekord jednoelementowy wymaga przecinka
  print(jeden.$1);
}
// Oczekiwane wyjście:
// Ala ma 30 lat
// Bartek, 25
// (1.5, 2.5, etykieta: A)
// 42
```

Typ rekordu zapisuje się tak jak wartość, tylko z typami: `(String, int)`, `({String imie, int wiek})`, `(double, double, {String etykieta})`. Kilka zasad:

- Pól nie da się zmienić (`osoba.wiek = 26` nie kompiluje się). Nowy stan = nowy rekord.
- Kolejność pól **nazwanych** nie ma znaczenia: `(a: 1, b: 2)` i `(b: 2, a: 1)` to ten sam typ i równe wartości.
- W typie można nazwać pola pozycyjne: `(int szer, int wys)`. To tylko dokumentacja — dostęp nadal przez `$1`, `$2`.
- Długie typy rekordów nazywaj aliasem: `typedef Punkt = ({int x, int y});` (o `typedef` w module [Funkcje anonimowe, typy funkcyjne i typedef](../03-functions/02-lambdas-typedef.md)).

### Wiele wartości zwracanych — ale jako wartość

Rekord pozwala zwrócić kilka wartości naraz, a wynik jest pełnoprawną wartością:

```dart
typedef Statystyki = ({int min, int max, double srednia});

Statystyki statystyki(List<int> dane) {
  var min = dane.first, max = dane.first, suma = 0;
  for (var x in dane) {
    if (x < min) min = x;
    if (x > max) max = x;
    suma += x;
  }
  return (min: min, max: max, srednia: suma / dane.length);
}

void main() {
  // Rozbiór wyniku na zmienne
  var (:min, :max, srednia: _) = statystyki([4, 8, 15, 16, 23, 42]);
  print('min=$min max=$max');

  // Ale wynik można też przechować i przekazać dalej
  var wyniki = {
    'A': statystyki([1, 2, 3]),
    'B': statystyki([10, 20]),
  };
  print(wyniki['B']);

  // Rekord jako klucz mapy — złożony klucz bez pisania klasy
  var plansza = <(int, int), String>{(0, 0): 'start', (2, 3): 'skarb'};
  print(plansza[(2, 3)]);
}
// Oczekiwane wyjście:
// min=4 max=42
// (max: 20, min: 10, srednia: 15.0)
// skarb
```

`(:min, :max)` to skrót od `(min: min, max: max)` — zmienna dostaje nazwę pola. `srednia: _` pomija pole (wildcard), ale musi zostać wymienione, bo wzorzec rekordu musi pasować do całego kształtu. Zwróć uwagę, że `toString` rekordu wypisuje pola nazwane alfabetycznie.

> **Pułapka:** nie zwracaj pary „wynik albo błąd” w postaci `(int?, String?) parsuj(...)`. Typ nie gwarantuje, że dokładnie jedno pole jest `null`, a wywołujący może po cichu zignorować błąd. Dla sytuacji wyjątkowych rzucaj wyjątek, dla „braku wartości” zwracaj `int?`, a gdy wywołujący **musi** obsłużyć oba przypadki — użyj typu `sealed` (sekcja o wyczerpywalności niżej).

### Rekord czy klasa?

Rekord nie ma metod, nie implementuje interfejsów, nie ma konstruktora z walidacją ani dokumentacji pól, a jego `toString` jest stały. Dobre zastosowania: wynik prywatnej funkcji pomocniczej, para klucz–wartość w lokalnym przetwarzaniu, klucz złożony w mapie, kombinacja wartości do `switch`. Gdy typ trafia do publicznego API, ma niezmienniki albo zachowanie — napisz klasę (z konstruktorem głównym to jedna linia: `class Punkt(final int x, final int y);`).

## Równość rekordów: strukturalna, ale płytka

Rekordy są równe, gdy mają ten sam kształt i ich pola są równe według `==`. `hashCode` jest liczony tak samo, więc rekordy działają jako klucze map i elementy zbiorów. Ale „równe według `==`” oznacza: tak, jak `==` zdefiniował typ pola. A `List` (podobnie jak `Map` i `Set`) porównuje się **po tożsamości**:

```dart
void main() {
  print((1, 2) == (1, 2)); // true
  // Kolejność pól nazwanych nie ma znaczenia:
  print((a: 1, b: 2) == (b: 2, a: 1)); // true
  print((1, 2) == (2, 1)); // false — pozycja ma znaczenie

  print(([1], 2) == ([1], 2)); // false! dwie różne listy

  var lista = [1];
  print((lista, 2) == (lista, 2)); // true — ta sama lista

  var odwiedzone = {(1, 2), (3, 4)};
  print(odwiedzone.add((1, 2))); // false — równy rekord już jest w zbiorze
  print(odwiedzone.length);
}
// Oczekiwane wyjście:
// true
// true
// false
// false
// true
// false
// 2
```

Kompilator nie ostrzega, że porównanie zawiera listę — po prostu zwraca `false`, co łatwo przeoczyć. Jeśli potrzebujesz porównania głębokiego, napisz klasę z własnym `==` (moduł [Dziedziczenie, interfejsy i równość obiektów](../05-oop/02-inheritance.md)) albo trzymaj w rekordzie wartości niezmienne i porównywalne (liczby, napisy, inne rekordy, enumy).

## Gdzie można użyć wzorców

Wzorce z modułu 2.2 działają nie tylko w `switch`. Rozróżnia się dwa rodzaje kontekstów:

| Kontekst | Przykład | Co jeśli nie pasuje? |
|----------|----------|----------------------|
| deklaracja | `var (a, b) = para;` | błąd kompilacji, a gdy kompilator nie może tego sprawdzić — wyjątek |
| przypisanie | `(a, b) = (b, a);` | jw. |
| pętla `for-in` | `for (var (i, x) in lista.indexed)` | jw. |
| `switch` (instrukcja i wyrażenie) | `case [var x, ...]:` | próbuje następnej gałęzi |
| `if-case` | `if (v case var n?)` | wykonuje `else` |

W deklaracjach i przypisaniach wzorzec ma tylko **rozebrać** wartość, więc nie można tam używać wzorców, które mogą „nie pasować” (stałych, relacyjnych, `?`). W `switch` i `if-case` wzorzec **sprawdza** i rozbiera jednocześnie.

### Destrukturyzacja w deklaracjach, przypisaniach i pętlach

```dart
void main() {
  // Deklaracja: rekordy, także zagnieżdżone
  var (imie, (miasto: m, kod: k)) = ('Ola', (miasto: 'Kraków', kod: '30-001'));
  print('$imie, $k $m');

  // Przypisanie do istniejących zmiennych — zamiana bez zmiennej tymczasowej
  var a = 1, b = 2;
  (a, b) = (b, a);
  print('a=$a b=$b');

  // for-in z indeksem: .indexed daje rekordy (indeks, element)
  for (final (i, owoc) in ['jabłko', 'gruszka'].indexed) {
    print('$i: $owoc');
  }

  // for-in po mapie: wzorzec obiektu na MapEntry (klucz i wartość naraz)
  var ceny = {'chleb': 5, 'masło': 9};
  for (final MapEntry(:key, :value) in ceny.entries) {
    print('$key kosztuje $value zł');
  }
}
// Oczekiwane wyjście:
// Ola, 30-001 Kraków
// a=2 b=1
// 0: jabłko
// 1: gruszka
// chleb kosztuje 5 zł
// masło kosztuje 9 zł
```

Zamiast `var` możesz napisać `final` — wtedy wszystkie zmienne ze wzorca są niezmienne (`final (i, owoc)`, `final MapEntry(:key, :value)`). Kod pocztowy to `String`, nie `int`: ma myślnik, zero na początku jest znaczące i nikt na nim nie liczy.

### Pułapka: wzorzec listy w deklaracji

Kompilator zna długość rekordu, ale nie listy. Deklaracja `var [a, b] = lista;` kompiluje się zawsze, a przy innej liczbie elementów rzuca wyjątek — tak samo jak sięgnięcie po `czesci[1]` bez sprawdzenia długości:

```dart
void main() {
  for (var linia in ['host=localhost', 'zepsuta', 'url=a=b']) {
    try {
      var [klucz, wartosc] = linia.split('=');
      print('$klucz -> $wartosc');
    } on StateError catch (e) {
      print('"$linia": ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// host -> localhost
// "zepsuta": Pattern matching error
// "url=a=b": Pattern matching error
```

Dla danych z zewnątrz używaj wzorca listy w `if-case` lub `switch`, gdzie „nie pasuje” jest normalnym wynikiem, a nie wyjątkiem (składnię `if-case` omawia następna sekcja):

```dart
void main() {
  for (var linia in ['host=localhost', 'zepsuta', 'url=a=b']) {
    if (linia.split('=') case [final klucz, final wartosc]) {
      print('$klucz -> $wartosc');
    } else {
      print('"$linia": oczekiwano dokładnie jednego "="');
    }
  }
}
// Oczekiwane wyjście:
// host -> localhost
// "zepsuta": oczekiwano dokładnie jednego "="
// "url=a=b": oczekiwano dokładnie jednego "="
```

## `if-case`: „jest albo go nie ma”

Często operacja może nie dać wyniku: klucza nie ma w mapie, tekst nie jest liczbą. Takie funkcje w Darcie zwracają typ nullable (`mapa[klucz]` to `V?`, `int.tryParse` zwraca `int?`), a `if-case` z **wzorcem null-check** `var x?` jednocześnie sprawdza `!= null` i wiąże nienullowalną zmienną:

```dart
void main() {
  var konfig = {'port': '8080', 'host': 'localhost', 'timeout': 'dużo'};

  if (konfig['port'] case var port?) {
    print('port: $port'); // port ma typ String, nie String?
  }

  if (konfig['debug'] case var debug?) {
    print('debug: $debug');
  } else {
    print('brak klucza debug');
  }

  for (var klucz in ['port', 'timeout']) {
    // Dwa poziomy sprawdzeń: klucz istnieje, a potem wartość jest liczbą
    if (konfig[klucz] case var tekst?) {
      if (int.tryParse(tekst) case var n?) {
        print('$klucz = $n');
      } else {
        print('$klucz: "$tekst" to nie liczba');
      }
    }
  }

  // Najkrócej: wzorzec bezpośrednio na wyniku tryParse
  if (int.tryParse(konfig['port'] ?? '') case var n? && > 1024) {
    print('port nieuprzywilejowany: $n');
  }
}
// Oczekiwane wyjście:
// port: 8080
// brak klucza debug
// port = 8080
// timeout: "dużo" to nie liczba
// port nieuprzywilejowany: 8080
```

Zmienne związane we wzorcu istnieją tylko w gałęzi „pasuje”. `case var n? && > 1024` łączy wzorce: wartość nie jest `null` **i** jest większa niż 1024. Zamiast `var` możesz pisać `final` (`case final port?`), a zamiast null-checku — typ: `case int n when n > 0` sprawdza, że wartość jest `int` (więc nie `null`), i dokłada warunek.

To samo działa z funkcją, która zwraca **rekord nullable** — zamiast trójki „wiersz, kolumna, czy znaleziono” zwracasz `(int, int)?`:

```dart
(int, int)? znajdz(List<List<int>> siatka, int szukana) {
  for (final (w, wiersz) in siatka.indexed) {
    for (final (k, wartosc) in wiersz.indexed) {
      if (wartosc == szukana) return (w, k);
    }
  }
  return null;
}

void main() {
  var siatka = [
    [1, 2, 3],
    [4, 5, 6],
  ];
  for (var x in [5, 9]) {
    if (znajdz(siatka, x) case (final w, final k)) {
      print('$x: wiersz $w, kolumna $k');
    } else {
      print('$x: brak');
    }
  }

  Object? odczyt = siatka[1][2]; // np. wartość z JSON-a
  if (odczyt case int n when n > 5) {
    print('duża liczba: $n');
  }
}
// Oczekiwane wyjście:
// 5: wiersz 1, kolumna 1
// 9: brak
// duża liczba: 6
```

Wzorzec rekordu `(final w, final k)` nie pasuje do `null`, więc działa tu jak null-check i rozbiór naraz.

> **Uwaga:** jeśli mapa ma typ wartości nullable (`Map<String, int?>`), to `mapa[k] == null` nie odróżnia braku klucza od wartości `null`. Wtedy użyj `mapa.containsKey(k)` albo wzorca mapy (niżej), który sprawdza obecność klucza.

## Wzorce: pełny katalog

| Wzorzec | Przykład | Pasuje, gdy… |
|---------|----------|--------------|
| stały | `0`, `'stop'`, `null`, `.czerwony` | wartość `==` stała |
| relacyjny | `>= 400`, `!= 0` | porównanie ze stałą prawdziwe |
| logiczny | `p1 \|\| p2`, `p1 && p2` | pasuje któryś / oba |
| nawias | `(p)` | grupowanie |
| zmienna | `var x`, `final x`, `int x` | zawsze / gdy wartość jest typu `int` |
| wildcard | `_`, `int _` | zawsze / gdy wartość jest typu `int` |
| rzutowanie | `p as int` | zawsze; **rzuca wyjątek**, jeśli typ się nie zgadza |
| null-check | `p?` | wartość nie jest `null` |
| null-assert | `p!` | zawsze; **rzuca wyjątek**, jeśli wartość to `null` |
| lista | `[a, b]`, `[a, ...]`, `[..., z]` | lista o pasującej długości i elementach |
| mapa | `{'klucz': p}` | mapa zawiera klucz i wartość pasuje do `p` |
| rekord | `(a, b)`, `(x: p, :y)` | rekord o tym kształcie i pasujących polach |
| obiekt | `Kolo(:var promien)`, `DateTime(year: 2024)` | wartość jest danego typu, a jej gettery pasują |

Zasada praktyczna: `?` i typ (`int x`) **sprawdzają** — używaj ich w `switch`/`if-case`. `!` i `as` **zakładają** — używaj ich w deklaracjach, gdy wiesz więcej niż kompilator, i licz się z wyjątkiem.

### Wzorce typów

Zamiast łańcucha `if (x is int) ... else if (x is String) ...` piszesz jeden `switch`, w którym każda gałąź sprawdza typ i od razu wiąże zmienną:

```dart
String opisz(Object? x) => switch (x) {
  null => 'null',
  int n when n < 0 => 'ujemny int $n',
  int n => 'int $n',
  String(isEmpty: true) => 'pusty napis',
  String s => 'napis "$s"',
  List<int>(length: 0) => 'pusta lista liczb',
  [int pierwszy, ...] => 'lista zaczynająca się od $pierwszy',
  _ => 'coś innego',
};

void main() {
  for (var x in [
    null,
    -3,
    7,
    '',
    'dart',
    <int>[],
    [5, 6],
    2.5,
  ]) {
    print(opisz(x));
  }
}
// Oczekiwane wyjście:
// null
// ujemny int -3
// int 7
// pusty napis
// napis "dart"
// pusta lista liczb
// lista zaczynająca się od 5
// coś innego
```

Przewaga nad samymi testami `is`: w jednym wzorcu sprawdzasz typ **i** zaglądasz do środka (`String(isEmpty: true)`, `[int pierwszy, ...]`), a zmienna od razu ma właściwy typ.

### Wzorce obiektów

Wzorzec obiektu `Typ(getter: wzorzec, ...)` sprawdza typ, a potem woła **gettery** i dopasowuje ich wyniki. Działa z każdą klasą — własną i z SDK — nie tylko z polami:

```dart
class Kolo(final double promien);

class Prostokat(final double a, final double b) {
  bool get kwadrat => a == b;
}

String opisz(Object figura) => switch (figura) {
  Kolo(promien: 0) => 'punkt',
  Kolo(:var promien) when promien > 10 => 'duże koło',
  Kolo() => 'koło',
  Prostokat(kwadrat: true, :var a) => 'kwadrat o boku $a',
  Prostokat(:var a, :var b) => 'prostokąt $a×$b',
  Duration(inMinutes: < 1) => 'chwilka',
  DateTime(year: 2024, :var month) => 'miesiąc $month roku 2024',
  _ => 'nie wiem',
};

void main() {
  var rzeczy = <Object>[
    Kolo(0),
    Kolo(12),
    Kolo(1),
    Prostokat(2, 2),
    Prostokat(2, 3),
    Duration(seconds: 30),
    DateTime(2024, 5, 1),
    'tekst',
  ];
  for (var r in rzeczy) {
    print(opisz(r));
  }
}
// Oczekiwane wyjście:
// punkt
// duże koło
// koło
// kwadrat o boku 2.0
// prostokąt 2.0×3.0
// chwilka
// miesiąc 5 roku 2024
// nie wiem
```

`Kolo()` z pustymi nawiasami to po prostu test typu. `:var promien` to skrót od `promien: var promien`. Wzorzec `Prostokat(kwadrat: true)` korzysta z gettera wyliczanego, a nie z pola — wzorce nie łamią hermetyzacji, bo widzą tylko publiczny interfejs.

Wzorce obiektów można zagnieżdżać, a zamiast `var` używać `final` (`:final koniec` to skrót od `koniec: final koniec`):

```dart
class Punkt(final int x, final int y);

class Odcinek(final Punkt poczatek, final Punkt koniec);

String opisz(Odcinek o) => switch (o) {
  Odcinek(poczatek: Punkt(x: 0, y: 0), :final koniec) =>
    'od początku układu do (${koniec.x}, ${koniec.y})',
  Odcinek(poczatek: Punkt(:final x), koniec: Punkt(x: final x2)) when x == x2 =>
    'pionowy, x = $x',
  Odcinek() => 'inny',
};

void main() {
  print(opisz(Odcinek(Punkt(0, 0), Punkt(3, 4))));
  print(opisz(Odcinek(Punkt(2, 1), Punkt(2, 9))));
  print(opisz(Odcinek(Punkt(1, 1), Punkt(2, 2))));
}
// Oczekiwane wyjście:
// od początku układu do (3, 4)
// pionowy, x = 2
// inny
```

Bez wzorców te same warunki wymagałyby serii `if (o.poczatek.x == 0 && o.poczatek.y == 0)`; tutaj kształt danych i warunek są zapisane razem.

### Wzorce map: walidacja JSON

`jsonDecode` (z `dart:convert`, szczegóły w module [dart:convert — JSON i kodowania](../10-standard-library/05-dart-convert.md)) zwraca `dynamic`: mapy, listy, napisy, liczby. Wzorzec mapy jednocześnie sprawdza obecność kluczy, typy wartości i rozbiera wynik:

```dart
import 'dart:convert';

String przetworz(String json) {
  return switch (jsonDecode(json)) {
    {'typ': 'uzytkownik', 'imie': String imie, 'wiek': int wiek}
        when wiek >= 0 =>
      'Użytkownik $imie, $wiek lat',
    {
      'typ': 'grupa',
      'nazwa': String nazwa,
      'czlonkowie': [_, ...] && var lista,
    } =>
      'Grupa $nazwa (${lista.length} os.)',
    {'typ': 'grupa', 'nazwa': String nazwa} => 'Pusta lub błędna grupa $nazwa',
    {'typ': String typ} => 'Nieznany typ: $typ',
    _ => 'Niepoprawny dokument',
  };
}

void main() {
  var dokumenty = [
    '{"typ": "uzytkownik", "imie": "Ala", "wiek": 30, "extra": true}',
    '{"typ": "uzytkownik", "imie": "Ola", "wiek": "trzydzieści"}',
    '{"typ": "grupa", "nazwa": "admini", "czlonkowie": ["ala", "ola"]}',
    '{"typ": "grupa", "nazwa": "pusta", "czlonkowie": []}',
    '[1, 2, 3]',
  ];
  for (var d in dokumenty) {
    print(przetworz(d));
  }
}
// Oczekiwane wyjście:
// Użytkownik Ala, 30 lat
// Nieznany typ: uzytkownik
// Grupa admini (2 os.)
// Pusta lub błędna grupa pusta
// Niepoprawny dokument
```

Co warto zauważyć:

- Wzorzec mapy ignoruje **nadmiarowe** klucze (`"extra"`), ale wymaga obecności wymienionych. Brak klucza = brak dopasowania, nie wyjątek.
- `'wiek': int wiek` odrzuca `"trzydzieści"` — walidacja typu za darmo. Dokument spadł do gałęzi `{'typ': String typ}`, bo kolejność ma znaczenie.
- `[_, ...] && var lista` — „lista z co najmniej jednym elementem” i zapisz ją w `lista`.

> **Pułapka:** `'czlonkowie': List<String> lista` **nie dopasuje** listy z `jsonDecode`, bo jej typ w czasie działania to `List<dynamic>`, nawet jeśli w środku są same napisy. Sprawdzaj elementy wzorcem (`[String a, String b]`) albo dopasuj `List lista` i zrób `lista.cast<String>()` / `whereType<String>()`.

> **We Flutterze:** tak wygląda ręcznie pisany `fromJson` dla odpowiedzi z API — jeden `switch` z wzorcami map zamiast kaskady `if (json['x'] is String)`. W większych projektach i tak użyjesz generatora kodu (`json_serializable`), ale wzorce świetnie sprawdzają się przy małych i nieregularnych dokumentach.

## Wyczerpywalność i klasy `sealed`

Moduł [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md) wprowadził `sealed`: wszystkie podtypy muszą być w tej samej bibliotece, więc kompilator zna ich pełną listę. Dzięki temu `switch` z wzorcami obiektów nie potrzebuje `_` — a pominięcie podtypu jest błędem kompilacji.

Oto zapowiadana alternatywa dla pary „wynik albo błąd” — typ wyniku, którego nie da się „zapomnieć” obsłużyć:

```dart
sealed class Wynik<T> {}

class Ok<T>(final T wartosc) extends Wynik<T>;

class Blad<T>(final String komunikat) extends Wynik<T>;

Wynik<int> parsujWiek(String tekst) => switch (int.tryParse(tekst)) {
  null => Blad('"$tekst" to nie liczba'),
  int n && (< 0 || > 150) => Blad('$n poza zakresem'),
  int n => Ok(n),
};

void main() {
  for (var t in ['42', 'abc', '200']) {
    var opis = switch (parsujWiek(t)) {
      Ok(:var wartosc) => 'wiek: $wartosc',
      Blad(:var komunikat) => 'błąd: $komunikat',
    };
    print(opis);
  }
}
// Oczekiwane wyjście:
// wiek: 42
// błąd: "abc" to nie liczba
// błąd: 200 poza zakresem
```

W `parsujWiek` gałąź `int n && (< 0 || > 150)` wiąże wartość z `n` **i** sprawdza zakres. Kilka szczegółów:

- Dopasowywana wartość ma typ `int?`. Wzorzec `int n` (a nie `var n`) zawęża ją do `int` — bez tego `< 0` się nie skompiluje, bo na `int?` nie ma operatora `<`. Wcześniejsza gałąź `null` niczego tu nie promuje.
- Nawias jest potrzebny, bo `&&` wiąże silniej niż `||`.
- Zmienną trzeba związać poza alternatywą: obie strony `||` muszą wiązać te same zmienne (`< 0 || > 150 && var n` to błąd *Variable pattern 'n' is missing in this branch of the logical-or pattern*).
- `null` + `int n` pokrywa cały typ `int?`, więc `_` nie jest potrzebne.

### Co kompilator potrafi udowodnić

Kompilator traktuje typ jak zbiór możliwych „kształtów” i sprawdza, czy gałęzie pokrywają je wszystkie. Potrafi rozumować o:

- `bool` (`true`, `false`), wartościach `enum`, podtypach klasy `sealed`, `null` vs nie-`null`;
- kombinacjach powyższych w rekordach i polach obiektów (`(true, Ok())`, `Kolo(kolor: .czerwony)`);
- długościach list (`[]`, `[_]`, `[_, _, ...]`).

Nie potrafi:

- rozumować o wartościach `int`, `double`, `String` — `< 0`, `0`, `> 0` nie są dla niego pełnym pokryciem;
- brać pod uwagę gałęzi z `when` — warunek może być fałszywy, więc gałąź nie „pokrywa” niczego;
- zajrzeć do otwartych hierarchii (zwykła klasa `abstract` może mieć podtypy w innych bibliotekach).

```dart
// ❌ BŁĄD KOMPILACJI — gałąź z when nie pokrywa podtypu
sealed class Ksztalt {}

class Kolo(final double promien) extends Ksztalt;

class Kwadrat(final double bok) extends Ksztalt;

// error: The type 'Ksztalt' isn't exhaustively matched by the switch cases since
// it doesn't match the pattern 'Kolo()'. Try adding a wildcard pattern or cases
// that match 'Kolo()'.
double pole(Ksztalt k) => switch (k) {
  Kolo(:var promien) when promien >= 0 => 3.14 * promien * promien,
  Kwadrat(:var bok) => bok * bok,
};

void main() {
  print(pole(Kwadrat(2)));
}
```

Poprawka: usuń `when` (walidacja należy do konstruktora, nie do `switch`) albo dodaj gałąź `Kolo()` dla pozostałych przypadków. Nie dopisuj `_` — przy typie `sealed` wyłączyłoby to sprawdzanie, a dodanie nowego podtypu przeszłoby niezauważone.

### Rekord stanów: maszyna stanów

Wyczerpywalność działa także dla kombinacji. Przejścia maszyny stanów to `switch` na rekordzie `(stan, zdarzenie)`:

```dart
enum Drzwi { zamkniete, otwarte, zablokowane }

sealed class Akcja {}

class Otworz() extends Akcja;

class Zamknij() extends Akcja;

class Zablokuj() extends Akcja;

class Odblokuj(final String kod) extends Akcja;

Drzwi przejscie(Drzwi stan, Akcja akcja) => switch ((stan, akcja)) {
  (.zamkniete, Otworz()) => .otwarte,
  (.otwarte, Zamknij()) => .zamkniete,
  (.zamkniete, Zablokuj()) => .zablokowane,
  (.zablokowane, Odblokuj(kod: '1234')) => .zamkniete,
  (_, _) => stan, // każda inna kombinacja: bez zmian
};

void main() {
  var stan = Drzwi.zamkniete;
  var akcje = [
    Zablokuj(),
    Otworz(),
    Odblokuj('0000'),
    Odblokuj('1234'),
    Otworz(),
  ];
  for (var a in akcje) {
    stan = przejscie(stan, a);
    print('${a.runtimeType} → ${stan.name}');
  }
}
// Oczekiwane wyjście:
// Zablokuj → zablokowane
// Otworz → zablokowane
// Odblokuj → zablokowane
// Odblokuj → zamkniete
// Otworz → otwarte
```

Tu `(_, _)` jest świadomą decyzją („pozostałe przejścia ignoruj”). Gdybyś chciał, żeby kompilator pilnował każdej kombinacji, wypisz je wszystkie — przy 3 stanach i 4 akcjach to 12 gałęzi, które można grupować `||`. (`runtimeType` używamy tu tylko do wypisania nazwy klasy w przykładzie; w prawdziwym kodzie nie opieraj na nim logiki.)

> **We Flutterze:** stan ekranu modeluje się jako `sealed class` (`Ladowanie`, `Dane(lista)`, `Blad(komunikat)`), a `build` zwraca `switch` z wzorcami obiektów. Dodanie nowego stanu (np. `Pusto`) od razu wskazuje wszystkie ekrany, które trzeba uzupełnić — tego łańcuch testów `is` nie zapewni.

## Podsumowanie

- Rekord to anonimowa, niezmienna paczka wartości: `(1, 2)`, `(x: 1, y: 2)`. Pozwala zwrócić kilka wartości, a przy tym jest pełnoprawną wartością — można go przechować, przekazać, użyć jako klucza.
- Równość rekordów jest strukturalna i **płytka**: listy w środku porównywane są po tożsamości.
- Rekord nadaje się do lokalnych, krótkotrwałych danych; publiczne API z zachowaniem i walidacją to klasa.
- Wzorce działają w deklaracjach, przypisaniach, `for-in`, `switch` i `if-case`. Wzorzec listy w deklaracji rzuca wyjątek przy złej długości — dla danych z zewnątrz używaj `if-case`/`switch`.
- `if (x case var v?)` sprawdza `null` i wiąże zmienną naraz; typy we wzorcach (`int n`) zastępują łańcuchy testów `is` i od razu pozwalają zajrzeć do środka.
- `?` i `int x` sprawdzają, `!` i `as` zakładają i rzucają wyjątek.
- Wzorce map walidują JSON: wymagane klucze, typy wartości, nadmiarowe klucze ignorowane; `List<String>` nie pasuje do listy z `jsonDecode`.
- Przy `sealed`, `enum` i `bool` kompilator sprawdza wyczerpywalność także dla kombinacji w rekordach. Nie rozumie zakresów liczb ani warunków `when`.

## Ćwiczenia

### Ćwiczenie 1: Równość rekordów (Przewidź wynik)

Co wypisze program?

```dart
void main() {
  var tagi = ['nowy'];
  var a = (id: 1, tagi: tagi);
  var b = (tagi: tagi, id: 1);
  var c = (id: 1, tagi: ['nowy']);
  var d = (id: 1, tagi: c.tagi);

  print(a == b);
  print(a == c);
  print({a, b, c}.length);
  print(c == d);
  tagi.add('pilny');
  print(a == b);
  print(b.tagi);
}
```

<details>
<summary>Odpowiedź</summary>

```
true
false
2
true
true
[nowy, pilny]
```

- `a == b`: kolejność pól nazwanych nie ma znaczenia, a `tagi` to ta sama lista.
- `a == c`: `c.tagi` to inna lista o tej samej zawartości — porównanie list jest po tożsamości.
- Zbiór ma 2 elementy: `a` i `b` to duplikaty, `c` jest „inne”.
- `c == d`: `d` to nowy rekord, ale jego pole `tagi` wskazuje na **tę samą** listę co `c.tagi`, więc wszystkie pola są równe.
- Rekord jest niezmienny, ale **płytko**: nie można podmienić pola `tagi`, za to zawartość wskazywanej listy można zmienić. `a` i `b` widzą tę samą zmianę.

</details>

### Ćwiczenie 2: Konfiguracja i testy typów (Przepisz idiomatycznie)

Poniższy kod działa, ale sprawdza obecność klucza przez `containsKey` + `!`, a typ wartości — łańcuchem `if`/`else if` z `is`. Przepisz go: `if-case` z null-checkiem zamiast `containsKey`, `switch` z wzorcami typów zamiast łańcucha `is`. Konfiguracja to `Map<String, Object>`.

```dart
String opisz(Map<String, Object> konfig, String klucz) {
  if (!konfig.containsKey(klucz)) {
    return '$klucz: brak';
  }
  final v = konfig[klucz]!;
  if (v is int) {
    if (v < 0) {
      return '$klucz: ujemna liczba $v';
    }
    return '$klucz: liczba $v';
  } else if (v is String) {
    return '$klucz: napis "$v"';
  } else if (v is List<String>) {
    return '$klucz: lista ${v.length} elementów';
  } else {
    return '$klucz: nieobsługiwany typ';
  }
}

void main() {
  var konfig = <String, Object>{
    'port': 8080,
    'offset': -2,
    'host': 'localhost',
    'hosty': ['a', 'b', 'c'],
    'ratio': 0.5,
  };
  for (var k in ['port', 'offset', 'host', 'hosty', 'ratio', 'debug']) {
    print(opisz(konfig, k));
  }
}
// Oczekiwane wyjście:
// port: liczba 8080
// offset: ujemna liczba -2
// host: napis "localhost"
// hosty: lista 3 elementów
// ratio: nieobsługiwany typ
// debug: brak
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
String opisz(Map<String, Object> konfig, String klucz) {
  if (konfig[klucz] case var v?) {
    return switch (v) {
      int x when x < 0 => '$klucz: ujemna liczba $x',
      int x => '$klucz: liczba $x',
      String s => '$klucz: napis "$s"',
      List<String>(:var length) => '$klucz: lista $length elementów',
      _ => '$klucz: nieobsługiwany typ',
    };
  }
  return '$klucz: brak';
}

void main() {
  var konfig = <String, Object>{
    'port': 8080,
    'offset': -2,
    'host': 'localhost',
    'hosty': ['a', 'b', 'c'],
    'ratio': 0.5,
  };
  for (var k in ['port', 'offset', 'host', 'hosty', 'ratio', 'debug']) {
    print(opisz(konfig, k));
  }
}
// Oczekiwane wyjście:
// port: liczba 8080
// offset: ujemna liczba -2
// host: napis "localhost"
// hosty: lista 3 elementów
// ratio: nieobsługiwany typ
// debug: brak
```

Ponieważ wartości mapy są nienullowalne (`Object`), `konfig[klucz] == null` oznacza dokładnie brak klucza, więc `case var v?` zastępuje `containsKey` i `!` jednym sprawdzeniem — bez drugiego odczytu mapy i bez operatora `!`. Wzorzec `List<String>(:var length)` sprawdza typ i od razu wyciąga długość.

</details>

### Ćwiczenie 3: Saldo konta (Zadanie)

Napisz funkcję `double saldo(List<({String typ, double kwota})> transakcje)`. Wpłaty (`'wplata'`) dodają kwotę, wypłaty (`'wyplata'`) ją odejmują. Transakcje z innym typem albo z kwotą `<= 0` są ignorowane.

Wymaganie: zmianę salda dla jednej transakcji oblicz **wyrażeniem `switch` bez `when`** — kwotę sprawdź wzorcem relacyjnym połączonym ze zmienną, np. `(typ: 'wplata', kwota: var k && > 0)`.

| Wejście | Wynik |
|---------|-------|
| wpłata 100, wypłata 30 | `70.0` |
| wpłata 50, nieznany 20 | `50.0` |
| wpłata 200, wypłata -5 | `200.0` |

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
double saldo(List<({String typ, double kwota})> transakcje) {
  var suma = 0.0;
  for (var t in transakcje) {
    suma += switch (t) {
      (typ: 'wplata', kwota: var k && > 0) => k,
      (typ: 'wyplata', kwota: var k && > 0) => -k,
      _ => 0.0,
    };
  }
  return suma;
}

void main() {
  print(saldo([(typ: 'wplata', kwota: 100), (typ: 'wyplata', kwota: 30)]));
  print(saldo([(typ: 'wplata', kwota: 50), (typ: 'nieznany', kwota: 20)]));
  print(saldo([(typ: 'wplata', kwota: 200), (typ: 'wyplata', kwota: -5)]));
}
// Oczekiwane wyjście:
// 70.0
// 50.0
// 200.0
```

`var k && > 0` znaczy: zwiąż wartość z `k` **i** sprawdź, że jest dodatnia. Wzorzec relacyjny ze stałą jest lepszy od `when k > 0`, bo jest częścią wzorca — opisuje kształt danych w jednym miejscu.

</details>

### Ćwiczenie 4: Położenie punktu (Zadanie)

Napisz `String polozenie((int, int) p)` zwracającą: `początek` dla `(0, 0)`, `oś X` / `oś Y` dla punktów na osiach, `ćwiartka I`–`ćwiartka IV` dla pozostałych. Użyj jednego wyrażenia `switch` z wzorcami rekordów i wzorcami relacyjnymi — bez `when` i bez `_` na najwyższym poziomie (kompilator nie udowodni wyczerpywalności dla `int`, więc ostatnia gałąź będzie musiała łapać „resztę” — zastanów się, którą ćwiartkę może bezpiecznie przejąć).

Dla `(0, 0), (5, 0), (0, -7), (3, 4), (-3, 4), (-3, -4), (3, -4)` wynik to kolejno: `początek, oś X, oś Y, ćwiartka I, ćwiartka II, ćwiartka III, ćwiartka IV`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
String polozenie((int, int) p) => switch (p) {
  (0, 0) => 'początek',
  (_, 0) => 'oś X',
  (0, _) => 'oś Y',
  (> 0, > 0) => 'ćwiartka I',
  (< 0, > 0) => 'ćwiartka II',
  (< 0, < 0) => 'ćwiartka III',
  (_, _) => 'ćwiartka IV', // zostało tylko x > 0, y < 0
};

void main() {
  for (var p in [(0, 0), (5, 0), (0, -7), (3, 4), (-3, 4), (-3, -4), (3, -4)]) {
    print('$p → ${polozenie(p)}');
  }
}
// Oczekiwane wyjście:
// (0, 0) → początek
// (5, 0) → oś X
// (0, -7) → oś Y
// (3, 4) → ćwiartka I
// (-3, 4) → ćwiartka II
// (-3, -4) → ćwiartka III
// (3, -4) → ćwiartka IV
```

Gdyby ostatnia gałąź brzmiała `(> 0, < 0)`, kod by się nie skompilował: kompilator nie wie, że po wcześniejszych gałęziach nic innego nie zostało. Wzorzec `(_, _)` jest wyczerpujący, a kolejność gałęzi gwarantuje, że łapie tylko czwartą ćwiartkę. Komentarz dokumentuje to założenie.

</details>

### Ćwiczenie 5: Polecenia z JSON (Zadanie)

Serwer przysyła listę poleceń w JSON. Zamodeluj je jako hierarchię `sealed class Polecenie` z podklasami `Dodaj(String nazwa, int ilosc)`, `Usun(String nazwa)` i `Wyczysc()` (użyj konstruktorów głównych). Napisz:

1. `Polecenie? zJson(Object? json)` — jedno wyrażenie `switch` z wzorcami map. `Dodaj` wymaga `"nazwa"` (napis) i `"ilosc"` (liczba całkowita **dodatnia**); błędne dokumenty dają `null`.
2. `void wykonaj(Map<String, int> koszyk, Polecenie p)` — `switch` **bez** `_`/`default`, aby kompilator pilnował nowych poleceń. `Dodaj` zwiększa ilość, `Usun` usuwa pozycję, `Wyczysc` czyści koszyk.
3. `main`, który dekoduje poniższy JSON (`jsonDecode` z `dart:convert`), pomija błędne polecenia (wypisując `pominięto: <dokument>`) i na końcu wypisuje koszyk.

```
[{"op": "dodaj", "nazwa": "jabłko", "ilosc": 3},
 {"op": "dodaj", "nazwa": "gruszka", "ilosc": 0},
 {"op": "dodaj", "nazwa": "śliwka", "ilosc": 2},
 {"op": "usun", "nazwa": "śliwka"},
 {"op": "dodaj", "nazwa": "jabłko", "ilosc": 2},
 {"op": "kup"}]
```

Oczekiwany wynik:

```
pominięto: {op: dodaj, nazwa: gruszka, ilosc: 0}
pominięto: {op: kup}
{jabłko: 5}
```

Wskazówka: dokument główny to lista — rozbierz go wzorcem `if (jsonDecode(tekst) case List dokumenty)`. Do sumowania w mapie przyda się `koszyk.update(nazwa, (v) => v + ilosc, ifAbsent: () => ilosc)`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';

sealed class Polecenie {}

class Dodaj(final String nazwa, final int ilosc) extends Polecenie;

class Usun(final String nazwa) extends Polecenie;

class Wyczysc() extends Polecenie;

Polecenie? zJson(Object? json) => switch (json) {
  {'op': 'dodaj', 'nazwa': String s, 'ilosc': int n && > 0} => Dodaj(s, n),
  {'op': 'usun', 'nazwa': String nazwa} => Usun(nazwa),
  {'op': 'wyczysc'} => Wyczysc(),
  _ => null,
};

void wykonaj(Map<String, int> koszyk, Polecenie p) {
  switch (p) {
    case Dodaj(:var nazwa, :var ilosc):
      koszyk.update(nazwa, (v) => v + ilosc, ifAbsent: () => ilosc);
    case Usun(:var nazwa):
      koszyk.remove(nazwa);
    case Wyczysc():
      koszyk.clear();
  }
}

void main() {
  const tekst = '''
[{"op": "dodaj", "nazwa": "jabłko", "ilosc": 3},
 {"op": "dodaj", "nazwa": "gruszka", "ilosc": 0},
 {"op": "dodaj", "nazwa": "śliwka", "ilosc": 2},
 {"op": "usun", "nazwa": "śliwka"},
 {"op": "dodaj", "nazwa": "jabłko", "ilosc": 2},
 {"op": "kup"}]
''';

  var koszyk = <String, int>{};
  if (jsonDecode(tekst) case List dokumenty) {
    for (var d in dokumenty) {
      if (zJson(d) case var polecenie?) {
        wykonaj(koszyk, polecenie);
      } else {
        print('pominięto: $d');
      }
    }
  }
  print(koszyk);
}
// Oczekiwane wyjście:
// pominięto: {op: dodaj, nazwa: gruszka, ilosc: 0}
// pominięto: {op: kup}
// {jabłko: 5}
```

- Walidacja (`int n && > 0`) mieszka w jednym miejscu — w parserze. Funkcja `wykonaj` dostaje już poprawne `Polecenie` i nie musi niczego sprawdzać.
- Dodaj do hierarchii np. `class Zmien(final String nazwa, final int ilosc) extends Polecenie;` — `wykonaj` przestanie się kompilować, dopóki nie obsłużysz nowego przypadku. `zJson` się skompiluje (ma `_`), ale tam to w porządku: nieznany dokument to normalna sytuacja.

</details>

---

**Następny moduł:** [Event loop, Future i async/await](../08-async/01-async-await.md)
