---
id: "6.1"
title: "Klasy generyczne"
difficulty: "intermediate"
section: "06-generics"
prerequisites:
  - "Klasy i konstruktory"
  - "Dziedziczenie, interfejsy i równość obiektów"
---

# 6.1 Klasy generyczne

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Klasy i konstruktory](../05-oop/01-classes-constructors.md), [Dziedziczenie, interfejsy i równość obiektów](../05-oop/02-inheritance.md)
- **Cele nauki:**
  1. Deklarować klasy generyczne z jednym i wieloma parametrami typu
  2. Wiedzieć, kiedy Dart wywnioskuje argument typu, a kiedy po cichu wstawi `dynamic`
  3. Rozumieć reifikację: argumenty typu istnieją w czasie wykonania (`is Stos<int>`, `'$T'`)
  4. Unikać pułapki `List<dynamic>` przy danych z JSON-a (`cast`, `List.from`)

---

## W pigułce

| Konstrukcja | W Darcie | Na co uważać |
|-------------|----------|--------------|
| Deklaracja | `class Stos<T> { ... }`, użycie `Stos<int>()` | Parametry typu w nawiasach ostrych |
| Domyślne ograniczenie | `Object?` | `T` może być typem nullable |
| Brak argumentu typu, którego nie da się wywnioskować | **po cichu `dynamic`** | Największa pułapka — brak błędu kompilacji |
| `T` w czasie wykonania | `x is T`, `x as T`, `T == int`, `'$T'` | Argumenty typu są reifikowane — zapisane w obiekcie |
| Podtypowanie instancji | `List<Kot>` **jest** `List<Zwierze>` | Kowariancja — moduł 6.2 |
| Metody generyczne | Metody mogą mieć własne parametry typu | Moduł 6.2 |

Dart zapisuje argumenty typu w każdym obiekcie i ta wiedza przydaje się często: istnieje podtypowanie między instancjami (`List<int>` jest `List<num>`), a sprawdzenia `is`/`as` są na porządku dziennym — np. przy danych z JSON-a.

---

## Pierwsza klasa generyczna

W Dart parametr typu zapisujesz w nawiasach ostrych po nazwie klasy i używasz go w polach, parametrach i typach zwracanych:

```dart
class Stos<T> {
  final _elementy = <T>[]; // lista z argumentem typu T

  bool get pusty => _elementy.isEmpty;
  int get rozmiar => _elementy.length;

  void wstaw(T x) => _elementy.add(x);

  // Jak List.removeLast: na pustym stosie rzuca StateError
  T zdejmij() {
    if (pusty) throw StateError('Stos jest pusty');
    return _elementy.removeLast();
  }

  @override
  String toString() => 'Stos<$T>$_elementy';
}

void main() {
  final liczby = Stos<int>();
  liczby.wstaw(1);
  liczby.wstaw(2);
  print(liczby);
  print(liczby.zdejmij() + 10); // kompilator wie, że wynik to int

  final slowa = Stos<String>()..wstaw('dart');
  print(slowa.zdejmij().toUpperCase());
  print(slowa.pusty);
}
// Oczekiwane wyjście:
// Stos<int>[1, 2]
// 12
// DART
// true
```

Zauważ, czego tu nie ma: pary „wynik + flaga powodzenia” ani „wartości zerowej” zwracanej przy pustym stosie. W Dart nie ma wartości zerowych, więc operacja niemożliwa do wykonania rzuca wyjątek (jak `removeLast()` w bibliotece standardowej), a wywołujący sprawdza wcześniej `pusty`. Alternatywą byłoby zwracanie `T?` — ale gdy `T` samo jest nullable (`Stos<int?>`), `null` stałby się niejednoznaczny. Jak temu zapobiec ograniczeniem `T extends Object`, pokazuje moduł 6.2.

---

## Wnioskowanie argumentów typu — i ciche `dynamic`

Argument typu można pominąć, gdy kompilator ma skąd go wziąć: z argumentów konstruktora albo z typu, którego oczekuje kontekst.

```dart
class Para<A, B>(final A pierwszy, final B drugi) {
  Para<B, A> odwroc() => Para(drugi, pierwszy);

  @override
  String toString() => '($pierwszy, $drugi)';
}

void main() {
  final p = Para('wiek', 30); // z argumentów: Para<String, int>
  print(p.runtimeType);
  print(p.odwroc().runtimeType);

  final Para<num, Object> q = Para(1, 'x'); // z kontekstu: Para<num, Object>
  print(q.runtimeType);
}
// Oczekiwane wyjście:
// Para<String, int>
// Para<int, String>
// Para<num, Object>
```

`Para` używa konstruktora głównego (primary constructor) z modułu 5.1. Do zwracania dwóch wartości zwykle lepszy jest rekord `(String, int)` (moduł 7.1) — własna klasa `Para` ma sens, gdy potrzebujesz metod lub nazwanego typu w API.

Gdy kompilator **nie ma** skąd wziąć argumentu typu, nie zgłasza błędu — wstawia `dynamic` i milczy:

```dart
class Stos<T> {
  final _elementy = <T>[];
  void wstaw(T x) => _elementy.add(x);

  @override
  String toString() => 'Stos<$T>$_elementy';
}

void main() {
  final s = Stos(); // brak argumentu i brak kontekstu → Stos<dynamic>
  s.wstaw(1);
  s.wstaw('dwa'); // kompiluje się — żadnej kontroli typów
  print(s);

  final Stos<int> t = Stos(); // kontekst wystarcza: Stos<int>
  t.wstaw(1);
  print(t);
}
// Oczekiwane wyjście:
// Stos<dynamic>[1, dwa]
// Stos<int>[1]
```

> **Pułapka:** brak `<int>` przy `Stos()` nie jest błędem — dostajesz kolekcję bez kontroli typów. Pisz argument typu jawnie albo deklaruj typ zmiennej. W projekcie możesz to wymusić w `analysis_options.yaml`: opcje `strict-inference: true` (ostrzeżenie `The type argument(s) of the constructor 'Stos' can't be inferred.`) i `strict-raw-types: true` (ostrzeżenie dla typu `Stos` bez argumentów w deklaracjach).

---

## Reifikacja: `T` istnieje w czasie wykonania

Każdy obiekt klasy generycznej pamięta swoje argumenty typu. Wewnątrz klasy `T` jest zwykłą wartością typu `Type`: możesz go wypisać, porównać, użyć w `is`/`as` i w literałach kolekcji.

```dart
class Pudelko<T> {
  final List<T> _zawartosc = [];

  // Przyjmuje cokolwiek, ale zatrzymuje tylko elementy typu T
  void wlozJesliPasuje(Object? x) {
    if (x is T) _zawartosc.add(x); // test typu względem parametru typu
  }

  String opis() =>
      'Pudelko<$T> z ${_zawartosc.length} el., T == int: ${T == int}';
}

void main() {
  final p = Pudelko<int>();
  for (final x in [1, 'a', 2.5, 3, null]) {
    p.wlozJesliPasuje(x);
  }
  print(p.opis());

  final Object obiekt = p;
  print(obiekt is Pudelko<int>); // argument typu sprawdzany w czasie wykonania
  print(obiekt is Pudelko<String>);
  print(obiekt is Pudelko<num>); // kowariancja: Pudelko<int> jest Pudelko<num>
}
// Oczekiwane wyjście:
// Pudelko<int> z 2 el., T == int: true
// true
// false
// true
```

W wielu językach argumenty typu znikają po kompilacji (wymazywanie typów) i takie sprawdzenie jest niemożliwe. W Dart jest codziennością: typy generyczne są podtypami siebie nawzajem (ostatnia linia — moduł 6.2), a pobieranie obiektów „po typie” (`whereType<T>()`, we Flutterze `context.read<T>()`) jest codziennym wzorcem.

### Pułapka: `List<dynamic>` to nie `List<int>`

Skoro argument typu jest częścią obiektu, dwie listy o tej samej zawartości mogą mieć różne typy. Lista utworzona jako `List<dynamic>` pozostaje `List<dynamic>`, nawet jeśli zawiera same liczby. Najczęściej trafisz na to przy JSON-ie: `jsonDecode` (moduł 10.5) nie wie, jakiego typu oczekujesz, więc zwraca `List<dynamic>` i `Map<String, dynamic>`.

```dart
import 'dart:convert';

void main() {
  final Object dane = jsonDecode('[1, 2, 3]');
  print(dane.runtimeType);
  print(dane is List<int>); // zawartość to liczby, ale typ listy — nie

  // dane as List<int> rzuciłoby TypeError:
  // type 'List<dynamic>' is not a subtype of type 'List<int>' in type cast

  final lista = dane as List; // List<dynamic>
  // cast: leniwy widok, sprawdza element dopiero przy odczycie
  final widok = lista.cast<int>();
  // List.from: nowa List<int>, sprawdza wszystkie elementy od razu
  final kopia = List<int>.from(lista);
  print('${widok[0] + kopia[2]} ${kopia.runtimeType}');
}
// Oczekiwane wyjście:
// List<dynamic>
// false
// 4 List<int>
```

Jeśli przywykłeś do dekoderów, które deserializują od razu do docelowego typu, zauważ różnicę: w Dart najpierw dostajesz dynamiczne struktury i sam je konwertujesz: `List<int>.from(...)`, `.cast<int>()` albo — najczytelniej — literałem `[for (final e in lista) e as int]`. `cast` nie kopiuje danych, więc błędny element wykryje dopiero przy odczycie; `List.from` sprawdza wszystko od razu.

---

## Czego parametr typu nie może

- **Składowe statyczne nie widzą `T`.** Pole lub metoda `static` należy do klasy, a nie do instancji `Stos<int>` czy `Stos<String>`, więc nie ma dla niej żadnego `T`:

```dart
// ❌ BŁĄD KOMPILACJI — static i parametr typu klasy
class Rejestr<T> {
  static T? ostatni;
  // Static members can't reference type parameters of the class.
}

void main() {}
```

- **Konstruktor nie ma własnych parametrów typu** — należą do klasy. Generyczną fabrykę piszesz jako funkcję lub metodę statyczną z własnym `<R>` (moduł 6.2).
- **Nie utworzysz obiektu typu `T`** (`T()` nie istnieje), bo `T` może być dowolnym typem, także abstrakcyjnym. Gdy potrzebujesz tworzyć elementy, przyjmij fabrykę jako parametr: `T Function() utworz`.

### Generyczne aliasy

`typedef` (moduł 3.2) też może mieć parametry typu, np. `typedef Katalog<T> = Map<String, List<T>>;` — i nadal jest tylko aliasem.

> **We Flutterze:** argumenty typu są wszędzie: `State<LicznikWidget>`, `ValueNotifier<int>`, `FutureBuilder<Uzytkownik>`, `List<Widget>`. Biblioteki zarządzania stanem (np. `provider`) wyszukują obiekty po typie (`context.watch<Koszyk>()`) — działa to właśnie dzięki reifikacji.

---

## Podsumowanie

1. Klasa generyczna to `class Nazwa<T>`; `T` możesz używać w polach, parametrach i typach zwracanych. Domyślnym ograniczeniem jest `Object?`, więc `T` może być nullable.
2. Argument typu jest wnioskowany z argumentów konstruktora lub z kontekstu. Gdy nie ma skąd go wziąć, Dart po cichu używa `dynamic` — bez błędu ani ostrzeżenia. Włącz `strict-inference` i `strict-raw-types`.
3. W Dart nie ma wartości zerowych: zamiast pary „wynik + flaga” rzuca się wyjątek albo zwraca `T?` (z zastrzeżeniem dla nullable `T`).
4. Argumenty typu istnieją w czasie wykonania: `x is T`, `T == int`, `'$T'`, `obiekt is Stos<int>`.
5. `List<dynamic>` z liczbami to nie `List<int>`. Dane z `jsonDecode` konwertuj przez `List<int>.from`, `.cast<int>()` lub literał z `as`.
6. Składowe statyczne nie widzą `T`, konstruktory nie mają własnych parametrów typu, `T()` nie istnieje.

---

## Ćwiczenia

### Ćwiczenie 1: Typy w czasie wykonania (przewidź wynik)

```dart
class Pudelko<T> {
  final T wartosc;
  Pudelko(this.wartosc);
}

void main() {
  final Object a = Pudelko(1);
  final Object b = Pudelko<num>(1);
  final Object c = <Object>[1, 2];
  final Object d = [1, 2];

  print(a is Pudelko<int>);
  print(b is Pudelko<int>);
  print(a is Pudelko<num>);
  print(c is List<int>);
  print(d is List<int>);
}
// Oczekiwane wyjście:
// true
// false
// true
// false
// true
```

<details><summary>Odpowiedź</summary>

`Pudelko(1)` wnioskuje `Pudelko<int>`, więc `a is Pudelko<int>` i (dzięki kowariancji) `a is Pudelko<num>`. `b` utworzono jawnie jako `Pudelko<num>` — że w środku jest `int`, nie ma znaczenia, liczy się argument typu obiektu. Tak samo listy: `<Object>[1, 2]` to `List<Object>`, a nie `List<int>`, choć zawartość jest identyczna jak w `d`, dla którego wywnioskowano `List<int>`.

</details>

### Ćwiczenie 2: Konfiguracja z JSON-a (znajdź błąd)

Program przeczytał listę portów z JSON-a i chce je zsumować. Kompiluje się, ale kończy błędem w czasie wykonania na linii z `as`. Wyjaśnij przyczynę i popraw kod bez zmiany danych wejściowych.

```dart
import 'dart:convert';

void main() {
  final konfiguracja =
      jsonDecode('{"porty": [8080, 8081, 9000]}') as Map<String, dynamic>;
  try {
    final porty = konfiguracja['porty'] as List<int>;
    print(porty.reduce((a, b) => a + b));
  } on TypeError catch (e) {
    print('błąd: $e');
  }
}
// Oczekiwane wyjście:
// błąd: type 'List<dynamic>' is not a subtype of type 'List<int>' in type cast
```

<details><summary>Odpowiedź</summary>

`jsonDecode` tworzy `List<dynamic>`. Liczby w środku nie zmieniają typu listy, a rzutowanie `as List<int>` sprawdza właśnie argument typu obiektu — więc się nie udaje. Konwersję musisz zrobić sam:

```dart
import 'dart:convert';

void main() {
  final konfiguracja =
      jsonDecode('{"porty": [8080, 8081, 9000]}') as Map<String, dynamic>;
  final porty = List<int>.from(konfiguracja['porty'] as List);
  print(porty.reduce((a, b) => a + b));
}
// Oczekiwane wyjście:
// 25161
```

</details>

### Ćwiczenie 3: Kolejka FIFO (przepisz idiomatycznie)

Poniższa kolejka zwraca z `usun()` parę „element + flaga powodzenia”, a pętla w `main` sprawdza flagę. Przepisz ją idiomatycznie. Zastanów się, czym zastąpić `(T?, bool)` — i dlaczego ta para jest niejednoznaczna dla `Kolejka<String?>`.

```dart
class Kolejka<T> {
  final _elementy = <T>[];

  void dodaj(T x) => _elementy.add(x);

  (T?, bool) usun() {
    if (_elementy.isEmpty) return (null, false);
    return (_elementy.removeAt(0), true);
  }
}

void main() {
  final k = Kolejka<String>()
    ..dodaj('a')
    ..dodaj('b');
  while (true) {
    final (x, ok) = k.usun();
    if (!ok) break;
    print(x);
  }
}
// Oczekiwane wyjście:
// a
// b
```

<details><summary>Odpowiedź</summary>

Idiomatycznie: getter `pusta` plus metoda `usun()` rzucająca `StateError` na pustej kolejce — tak działa `Queue.removeFirst()` z `dart:collection` (moduł 10.2), której w prawdziwym kodzie należy użyć, bo `removeAt(0)` na liście kosztuje O(n). Pętla `while (true) { ... if (!ok) break; }` zamienia się w `while (!k.pusta)`.

```dart
class Kolejka<T> {
  final _elementy = <T>[];

  bool get pusta => _elementy.isEmpty;

  void dodaj(T x) => _elementy.add(x);

  T usun() {
    if (pusta) throw StateError('Kolejka jest pusta');
    return _elementy.removeAt(0); // O(n) — w praktyce użyj Queue
  }
}

void main() {
  final k = Kolejka<String>()
    ..dodaj('a')
    ..dodaj('b');
  while (!k.pusta) {
    print(k.usun());
  }
}
// Oczekiwane wyjście:
// a
// b
```

</details>

### Ćwiczenie 4: Bufor cykliczny (zadanie)

Zaimplementuj `BuforCykliczny<T>` o stałej pojemności podanej w konstruktorze. Metoda `dodaj(T x)` dopisuje element; gdy bufor jest pełny, nadpisuje najstarszy. Getter `elementy` zwraca listę `List<T>` od najstarszego do najnowszego. Bufor ma działać także dla typów nullable, np. `BuforCykliczny<int?>`, w którym `null` jest pełnoprawnym elementem.

| Operacje | `elementy` |
|----------|------------|
| pojemność 3; dodaj 1, 2 | `[1, 2]` |
| dodaj 3, 4, 5 | `[3, 4, 5]` |
| `BuforCykliczny<int?>(2)`; dodaj `null`, 7 | `[null, 7]` |

Wskazówki:

1. Przechowuj dane w `List<T?>.filled(pojemnosc, null)` oraz indeks początku i liczbę elementów.
2. Przy odczycie zamieniaj `T?` na `T` przez `as T`, a **nie** `!` — gdy `T` jest nullable, `null` jest poprawną wartością i `!` rzuciłby wyjątek.
3. Indeks `i`-tego elementu od najstarszego: `(poczatek + i) % pojemnosc`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
class BuforCykliczny<T> {
  final List<T?> _dane;
  int _poczatek = 0;
  int _ile = 0;

  BuforCykliczny(int pojemnosc) : _dane = List<T?>.filled(pojemnosc, null);

  int get pojemnosc => _dane.length;

  void dodaj(T x) {
    if (_ile < pojemnosc) {
      _dane[(_poczatek + _ile) % pojemnosc] = x;
      _ile++;
    } else {
      _dane[_poczatek] = x; // nadpisz najstarszy
      _poczatek = (_poczatek + 1) % pojemnosc;
    }
  }

  // as T, a nie ! — dla BuforCykliczny<int?> null jest poprawnym elementem
  List<T> get elementy => [
    for (var i = 0; i < _ile; i++) _dane[(_poczatek + i) % pojemnosc] as T,
  ];
}

void main() {
  final b = BuforCykliczny<int>(3);
  b
    ..dodaj(1)
    ..dodaj(2);
  print(b.elementy);
  b
    ..dodaj(3)
    ..dodaj(4)
    ..dodaj(5);
  print(b.elementy);

  final n = BuforCykliczny<int?>(2)
    ..dodaj(null)
    ..dodaj(7);
  print(n.elementy);
}
// Oczekiwane wyjście:
// [1, 2]
// [3, 4, 5]
// [null, 7]
```

</details>

---

**Następny moduł:** [Metody generyczne, ograniczenia i wariancja](02-methods-constraints.md)
