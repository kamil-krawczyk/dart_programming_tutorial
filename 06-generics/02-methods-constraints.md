---
id: "6.2"
title: "Metody generyczne, ograniczenia i wariancja"
difficulty: "intermediate"
section: "06-generics"
prerequisites:
  - "Klasy generyczne"
---

# 6.2 Metody generyczne, ograniczenia i wariancja

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Klasy generyczne](01-generic-classes.md)
- **Cele nauki:**
  1. Pisać funkcje i **metody** z własnymi parametrami typu — także w klasach generycznych
  2. Ograniczać parametry typu przez `extends` i rozumieć, co ograniczenie daje (a czego nie daje)
  3. Poprawnie ograniczać typy porównywalne (`Comparable`) i nie-nullowe (`extends Object`)
  4. Rozumieć kowariancję typów generycznych w Dart: dlaczego jest niebezpieczna, kiedy rzuca `TypeError` i jak jej unikać

---

## W pigułce

| Konstrukcja | W Darcie | Na co uważać |
|-------------|----------|--------------|
| Funkcja generyczna | `T pierwszy<T>(List<T> l)` | Argumenty typu wnioskowane z argumentów **i kontekstu** |
| Metoda z własnym parametrem typu | Dozwolona: `List<R> mapuj<R>(R Function(T) f)` | Także w klasie generycznej — stąd `map<R>`, `fold<R>` |
| Ograniczenie | Jeden nadtyp: `T extends num` | Brak unii typów (`int \| String`) i zbiorów typów |
| Operatory na `T` | Tylko składowe nadtypu z **jego** sygnaturami | `a + b` dla `T extends num` ma typ `num`, nie `T` |
| Porządek | `==` ma każdy obiekt; `<` przez `Comparable` | `int` implementuje `Comparable<num>`, nie `Comparable<int>` |
| `List<Kot>` → `List<Zwierze>` | Dozwolone (kowariancja) | Zapis sprawdzany w czasie wykonania — możliwy `TypeError` |
| Typy funkcji | Parametry kontrawariantne, wynik kowariantny (moduł 3.2) | Sprawdzane w czasie kompilacji |

---

## Funkcje i metody generyczne

Funkcja generyczna deklaruje parametry typu po nazwie. Argumenty typu zwykle są wnioskowane z argumentów wywołania.

```dart
T ostatni<T>(List<T> lista) => lista.last;

// Dwa parametry typu; W wywnioskowane z typu wyniku funkcji przekazanej
List<W> mapuj<T, W>(List<T> zrodlo, W Function(T) f) => [
  for (final e in zrodlo) f(e),
];

void main() {
  final x = ostatni([1, 2, 3]); // T = int
  print(x.isOdd);

  final opisy = mapuj([1, 22, 333], (n) => 'liczba $n'); // T = int, W = String
  print(opisy);

  print(ostatni<num>([1, 2.5])); // jawny argument typu
}
// Oczekiwane wyjście:
// true
// [liczba 1, liczba 22, liczba 333]
// 2.5
```

Wnioskowanie bierze pod uwagę także **kontekst**, w jakim stoi wywołanie. Jeśli napiszesz `print(mapuj(...))`, kontekstem jest parametr `print` typu `Object?` i kompilator może przyjąć `W = Object?`, przez co parametry lambdy też dostaną typ `Object?`. Przy błędach typu wewnątrz lambdy przekazanej do funkcji generycznej najpierw przypisz wynik do zmiennej albo podaj argumenty typu jawnie.

### Metody z własnymi parametrami typu

Nie każdy język z generykami na to pozwala, ale w Dart metoda może deklarować własne parametry typu, niezależne od parametrów klasy. Dlatego `List<T>` ma metody `map<R>`, `fold<R>`, `expand<R>`, `whereType<R>`, a ty możesz pisać płynne (fluent) API:

```dart
class Kolekcja<T> {
  final List<T> _elementy;
  Kolekcja(this._elementy);

  // R należy do metody, T do klasy
  Kolekcja<R> mapuj<R>(R Function(T) f) =>
      Kolekcja([for (final e in _elementy) f(e)]);

  Kolekcja<T> filtruj(bool Function(T) warunek) => Kolekcja([
    for (final e in _elementy)
      if (warunek(e)) e,
  ]);

  @override
  String toString() => 'Kolekcja<$T>$_elementy';
}

void main() {
  final wynik = Kolekcja([1, 2, 3, 4, 5])
      .filtruj((n) => n.isOdd)
      .mapuj((n) => n * 1.5) // Kolekcja<double>
      .mapuj((x) => 'x=$x'); // Kolekcja<String>
  print(wynik);
}
// Oczekiwane wyjście:
// Kolekcja<String>[x=1.5, x=4.5, x=7.5]
```

Metoda generyczna może też należeć do zwykłej, niegenerycznej klasy, a nawet być nadpisywana w podklasach.

---

## Ograniczenia: `T extends Typ`

Bez ograniczenia `T` może być dowolnym typem (`Object?`), więc na wartości `T` wolno wywołać tylko to, co ma każdy obiekt: `toString()`, `==`, `hashCode`. Ograniczenie `T extends Typ` mówi: „`T` musi być podtypem `Typ`” i udostępnia składowe tego typu.

Ograniczenie ma przewagę nad zwykłym parametrem typu bazowego: **zachowuje konkretny typ**. Funkcja przyjmująca `List<Ksztalt>` zwróciłaby `Ksztalt`; generyczna zwraca dokładnie ten typ, który dostała:

```dart
import 'dart:math';

abstract class Ksztalt {
  double get pole;
}

class Kolo(final double promien) extends Ksztalt {
  @override
  double get pole => pi * promien * promien;
}

class Kwadrat(final double bok) extends Ksztalt {
  @override
  double get pole => bok * bok;
}

// T extends Ksztalt — wolno użyć .pole; wynik ma typ T, a nie Ksztalt
T najwiekszy<T extends Ksztalt>(List<T> ksztalty) =>
    ksztalty.reduce((a, b) => a.pole >= b.pole ? a : b);

void main() {
  final kola = [Kolo(1), Kolo(3), Kolo(2)];
  final max = najwiekszy(kola); // T = Kolo
  print(max.promien); // .promien istnieje tylko w Kolo — typ zachowany
  print(najwiekszy<Ksztalt>([Kolo(1), Kwadrat(3)]).pole);
}
// Oczekiwane wyjście:
// 3.0
// 9.0
```

Naruszenie ograniczenia to błąd kompilacji:

```dart
// ❌ BŁĄD KOMPILACJI — String nie jest podtypem num
class Akumulator<T extends num> {
  T suma;
  Akumulator(this.suma);
}

void main() {
  Akumulator<String>('tekst');
  // 'String' doesn't conform to the bound 'num' of the type parameter 'T'.
}
```

### Ograniczenie daje sygnatury nadtypu — nie więcej

Jeśli znasz języki, w których ograniczenie może być **zbiorem typów** (np. „`int` lub `double`”) i operator `+` na `T` zwraca `T`, tu czeka cię niespodzianka.

W Dart `T extends num` daje dostęp do składowych klasy `num` **z ich własnymi sygnaturami**. `num.operator +` zwraca `num`, więc `a + b` ma typ `num`, nie `T`:

```dart
// ❌ BŁĄD KOMPILACJI — num + num daje num, nie T
T suma<T extends num>(T a, T b) => a + b;
// A value of type 'num' can't be returned from the function 'suma' because it has a return type of 'T'.

void main() {}
```

Stąd w kodzie generycznym na liczbach biorą się rzutowania `as T`. Są bezpieczne dla `int` i `double` (`int + int` daje `int`), ale to ty, a nie kompilator, za to odpowiadasz:

```dart
class Akumulator<T extends num> {
  T suma;
  Akumulator(this.suma);

  // num + num to num — rzutujemy z powrotem na T
  void dodaj(T x) => suma = (suma + x) as T;
}

void main() {
  // Akumulator<int>
  final a = Akumulator(0)
    ..dodaj(5)
    ..dodaj(3);
  final b = Akumulator(1.5)..dodaj(0.5); // Akumulator<double>
  print('${a.suma} ${b.suma}');
}
// Oczekiwane wyjście:
// 8 2.0
```

W praktyce liczbowe funkcje generyczne pisze się w Dart rzadko: często wystarczy zwykły parametr `num` albo dwie funkcje.

### Brak unii typów

Ograniczeniem w Dart jest **jeden** typ. Nie da się napisać `T extends int | String`. Gdy funkcja ma obsłużyć kilka niezwiązanych typów, w Dart masz do wyboru:

- wspólny nadtyp lub interfejs, który te typy implementują (np. interfejs z potrzebnymi metodami),
- zapieczętowaną hierarchię (`sealed class`, moduł 5.5) i `switch` po typach,
- parametr `Object` i `switch` z wzorcami typów (moduł 2.2) — kosztem kontroli w czasie kompilacji,
- osobne funkcje o różnych nazwach.

### `Comparable` — porównywanie

W Dart typy uporządkowane implementują `Comparable<T>` z metodą `compareTo` (wynik ujemny, zero lub dodatni). Haczyk: `int` i `double` implementują `Comparable<num>`, a nie `Comparable<int>`. Naturalne w zapisie ograniczenie `T extends Comparable<T>` nie przyjmie więc jawnego `int`:

```dart
// ❌ BŁĄD KOMPILACJI — int implementuje Comparable<num>, nie Comparable<int>
T najmniejszy<T extends Comparable<T>>(List<T> l) => l.first;

void main() {
  najmniejszy<int>([3, 1, 2]);
  // 'int' doesn't conform to the bound 'Comparable<int>' of the type parameter 'T'.
}
```

Bez jawnego `<int>` wywołanie się skompiluje, ale od Dart 3.7 kompilator wywnioskuje wtedy `T = num` (pierwszy typ, który spełnia ograniczenie) — i wynik będzie typu `num`, a nie `int`. Prostsze ograniczenie `T extends Comparable<Object?>` przyjmuje `int`, `double`, `String`, `DateTime` i zachowuje dokładny typ:

```dart
T najmniejszy<T extends Comparable<Object?>>(List<T> elementy) {
  var min = elementy.first;
  for (final e in elementy) {
    if (e.compareTo(min) < 0) min = e;
  }
  return min;
}

// Alternatywa: porządek przekazany jako funkcja
T najmniejszyWg<T>(List<T> elementy, int Function(T, T) porownaj) =>
    elementy.reduce((a, b) => porownaj(a, b) <= 0 ? a : b);

void main() {
  final n = najmniejszy([5, 3, 8]); // T = int
  print(n.isOdd);
  print(najmniejszy(['banan', 'arbuz', 'jabłko']));
  print(najmniejszy([DateTime(2025, 3), DateTime(2024, 12)]).year);

  final slowa = ['ccc', 'a', 'bb'];
  final najkrotsze = najmniejszyWg(slowa, (a, b) => a.length - b.length);
  print(najkrotsze);
}
// Oczekiwane wyjście:
// true
// arbuz
// 2024
// a
```

Wersja z funkcją porównującą jest elastyczniejsza (sortowanie po dowolnym kluczu, typy bez `Comparable`) i tak samo idiomatyczna — `List.sort` przyjmuje właśnie taką funkcję.

### `T extends Object` — wartości nie-nullowe

Domyślne ograniczenie `Object?` dopuszcza typy nullable. Jeśli metoda zwraca `T?`, a `T` może być `int?`, to `null` ma dwa znaczenia: „brak” i „przechowywany null”. Ograniczenie `T extends Object` wyklucza typy nullable i przywraca jednoznaczność — patrz ćwiczenie 4.

---

## Wariancja: `List<Kot>` jest `List<Zwierze>`

W wielu językach `List<Kot>` i `List<Zwierze>` są niezgodne (inwariancja): żeby przekazać koty do funkcji przyjmującej listę zwierząt, kopiujesz je do nowej listy. To ostrożność uzasadniona — funkcja mogłaby dopisać do listy psa.

Dart pozwala na to przypisanie: typy generyczne są **kowariantne** — jeśli `Kot` jest podtypem `Zwierze`, to `List<Kot>` jest podtypem `List<Zwierze>`. Odczyt jest bezpieczny, bo każdy kot jest zwierzęciem:

```dart
class Zwierze(final String imie) {
  @override
  String toString() => imie;
}

class Kot(super.imie) extends Zwierze;

class Pies(super.imie) extends Zwierze;

void przedstaw(List<Zwierze> zwierzeta) {
  for (final z in zwierzeta) {
    print('Zwierzę: $z');
  }
}

void main() {
  final koty = [Kot('Mruczek'), Kot('Filemon')];
  przedstaw(koty); // List<Kot> tam, gdzie oczekiwano List<Zwierze>
}
// Oczekiwane wyjście:
// Zwierzę: Mruczek
// Zwierzę: Filemon
```

Ale problem, przed którym chroni inwariancja, nie znika. Funkcja widzi `List<Zwierze>`, więc kompilator pozwala jej dodać psa. Obiekt nadal jest jednak `List<Kot>` (reifikacja, moduł 6.1) i **sam sprawdza** typ przy zapisie — w czasie wykonania:

```dart
class Zwierze(final String imie);

class Kot(super.imie) extends Zwierze;

class Pies(super.imie) extends Zwierze;

void dodajPsa(List<Zwierze> zwierzeta) {
  zwierzeta.add(Pies('Burek')); // kompiluje się
}

void main() {
  final koty = [Kot('Mruczek')];
  try {
    dodajPsa(koty);
  } on TypeError catch (e) {
    print('TypeError: $e');
  }
  print('kotów: ${koty.length}');
}
// Oczekiwane wyjście:
// TypeError: type 'Pies' is not a subtype of type 'Kot' of 'value'
// kotów: 1
```

Lista kotów jest bezpieczna — pies do niej nie trafił — ale błąd ujawnia się dopiero w czasie działania programu. System typów Darta jest tu celowo **niezdrowy** (unsound) w czasie kompilacji i łata to sprawdzeniami w czasie wykonania.

### Dokładna reguła: nie tylko `add`

Łatwo zapamiętać „zapis niebezpieczny, odczyt bezpieczny”, ale to uproszczenie. Sprawdzana w czasie wykonania jest **każda metoda, której parametr używa typu elementu** w pozycji „wejściowej”. Dotyczy to też metod, które tylko czytają:

```dart
class Zwierze(final String imie);

class Kot(super.imie) extends Zwierze;

void main() {
  // <Kot>[...] — bez tego literał w kontekście List<Zwierze> byłby List<Zwierze>
  final List<Zwierze> zwierzeta = <Kot>[Kot('Mruczek'), Kot('Filemon')];

  print(zwierzeta.first.imie); // odczyt elementu — bezpieczny
  print(zwierzeta.where((z) => z.imie.startsWith('F')).length); // bezpieczne

  try {
    // reduce przyjmuje funkcję (E, E) → E; lista oczekuje (Kot, Kot) → Kot
    zwierzeta.reduce((a, b) => a);
  } on TypeError {
    print('reduce: TypeError');
  }
  try {
    // orElse ma zwrócić E, czyli w rzeczywistości Kot
    zwierzeta.firstWhere(
      (z) => z.imie == 'Reksio',
      orElse: () => Zwierze('brak'),
    );
  } on TypeError {
    print('firstWhere z orElse: TypeError');
  }
}
// Oczekiwane wyjście:
// Mruczek
// 1
// reduce: TypeError
// firstWhere z orElse: TypeError
```

Bezpieczne są: odczyt (`[]`, `first`, `for-in`), `where`, `map`, `fold`, `forEach`, `any`, `contains`, `sort` z komparatorem. Sprawdzane (i mogące rzucić): `add`, `addAll`, `[]=`, `insert`, `reduce`, `firstWhere(orElse:)`.

Zwróć uwagę na `<Kot>` przy literale w tym przykładzie. Literał listy dostaje typ z kontekstu: `final List<Zwierze> x = [Kot('A')];` utworzy `List<Zwierze>` i żadnego problemu nie będzie. Kłopot pojawia się, gdy lista powstała gdzie indziej jako `List<Kot>` i dopiero potem trafiła do zmiennej lub parametru typu `List<Zwierze>` — jak w funkcji `dodajPsa` wyżej.

### Dlaczego Dart tak robi?

Bo najczęstszy przypadek — przekazanie `List<Kot>` do funkcji, która tylko czyta `List<Zwierze>` — działa wtedy bez kopiowania i bez dodatkowej składni. Języki ze zdrowym systemem typów płacą za to składnią wariancji (`out T`/`in T`, `? extends T`) albo inwariancją i kopiowaniem. Dart wybrał prostotę, a koszt to sprawdzenie typu przy wywołaniach takich metod jak `add` i rzadkie błędy w czasie wykonania.

### Jak pisać bezpiecznie

- **Przyjmuj `Iterable<Zwierze>`**, gdy funkcja tylko czyta. Typ sam mówi, że nic nie zostanie dopisane — `Iterable` nie ma `add`.
- **Użyj metody generycznej**, gdy funkcja musi dopisywać: `void dodaj<T extends Zwierze>(List<T> lista, T nowy)`. Kompilator nie pozwoli wtedy dodać psa do listy kotów.
- **Skopiuj**, gdy naprawdę chcesz listę zwierząt: `List<Zwierze>.of(koty)` — jawna kopia, jak przy inwariancji.

```dart
class Zwierze(final String imie);

class Kot(super.imie) extends Zwierze;

// Tylko odczyt — Iterable dokumentuje to w typie
int policzImiona(Iterable<Zwierze> zwierzeta, String litera) =>
    zwierzeta.where((z) => z.imie.startsWith(litera)).length;

// Zapis — typ elementu i nowego obiektu są powiązane przez T
void dodaj<T extends Zwierze>(List<T> lista, T nowy) => lista.add(nowy);

void main() {
  final koty = [Kot('Mruczek')];
  dodaj(koty, Kot('Filemon')); // T = Kot
  // dodaj(koty, Zwierze('x')); — teraz to BŁĄD KOMPILACJI zamiast TypeError
  print(policzImiona(koty, 'M'));

  final zwierzeta = List<Zwierze>.of(koty)..add(Zwierze('Burek')); // kopia
  print('${koty.length} ${zwierzeta.length}');
}
// Oczekiwane wyjście:
// 1
// 2 3
```

Typy funkcyjne są pod tym względem inne: ich parametry są **kontrawariantne** i sprawdzane w czasie kompilacji (moduł 3.2) — tam niezdrowości nie ma.

> **We Flutterze:** kowariancja pojawia się np. przy `List<Widget>`: lista `List<Text>` przekazana jako `children` działa, ale późniejsze dopisanie do niej innego widżetu rzuci `TypeError`. Dlatego listy dzieci buduj od razu jako `<Widget>[...]`.

---

## Podsumowanie

1. Funkcje **i metody** mogą mieć własne parametry typu; metoda generyczna w klasie generycznej (`mapuj<R>`) jest w pełni dozwolona.
2. Wnioskowanie argumentów typu korzysta z kontekstu — w `print(...)` kontekstem jest `Object?`. Przy dziwnych błędach przypisz wynik do zmiennej.
3. `T extends Typ` udostępnia składowe `Typ` z ich sygnaturami: `T extends num` daje `a + b` typu `num`, stąd rzutowania `as T`. Nie ma unii typów ani zbiorów typów.
4. Ograniczenie zachowuje dokładny typ (`najwiekszy<Kolo>` zwraca `Kolo`).
5. Do porównywania używaj `T extends Comparable<Object?>` albo przekazuj funkcję porównującą; `Comparable<T>` nie przyjmie jawnego `int`.
6. `T extends Object` wyklucza typy nullable i czyni `T?` jednoznacznym.
7. Typy generyczne są kowariantne: `List<Kot>` jest `List<Zwierze>`. Metody z typem elementu w parametrze (`add`, `reduce`, `orElse`) są sprawdzane w czasie wykonania i mogą rzucić `TypeError`.
8. Bezpiecznie: `Iterable<T>` do odczytu, metoda generyczna `<T extends X>(List<T>, T)` do zapisu, kopia `List<X>.of(...)`.

---

## Ćwiczenia

### Ćwiczenie 1: Kowariancja w praktyce (przewidź wynik)

Które wywołania skończą się `TypeError`?

```dart
class Zwierze(final String imie);

class Kot(super.imie) extends Zwierze;

String sprawdz(void Function() akcja) {
  try {
    akcja();
    return 'OK';
  } on TypeError {
    return 'TypeError';
  }
}

void main() {
  final List<Zwierze> lista = <Kot>[Kot('A')];
  print(sprawdz(() => lista.add(Kot('B'))));
  print(sprawdz(() => lista.add(Zwierze('C'))));
  print(sprawdz(() => lista.map((z) => z.imie).toList()));
  print(sprawdz(() => lista.sort((a, b) => a.imie.compareTo(b.imie))));
  print(sprawdz(() => lista.reduce((a, b) => b)));
  print(lista.length);
}
// Oczekiwane wyjście:
// OK
// TypeError
// OK
// OK
// TypeError
// 2
```

<details><summary>Odpowiedź</summary>

Lista jest w rzeczywistości `List<Kot>` — dzięki jawnemu `<Kot>` przy literale. Gdyby napisać `final List<Zwierze> lista = [Kot('A')];`, literał dostałby typ z kontekstu i powstałaby `List<Zwierze>`: wszystkie wywołania byłyby `OK`. Dodanie kota przechodzi, dodanie `Zwierze` — nie. `map` przyjmuje funkcję `R Function(E)` — funkcja przyjmująca `Zwierze` jest poprawną funkcją przyjmującą `Kot` (kontrawariancja parametrów), więc wszystko działa. Tak samo `sort` z komparatorem `(Zwierze, Zwierze) → int`. `reduce` wymaga funkcji zwracającej `E` (`Kot`), a lambda ma typ zwracany `Zwierze` — `TypeError`, choć zwrócony obiekt to akurat kot. Na końcu lista ma 2 elementy: `A` i `B`.

</details>

### Ćwiczenie 2: Generyczna suma (znajdź błąd)

Programista napisał funkcję z ograniczeniem do liczb, zakładając, że `+` na `T` zwróci `T`. Kod się nie kompiluje. Wyjaśnij dlaczego i zaproponuj dwie poprawki: z rzutowaniem i bez generyków.

```dart
// ❌ BŁĄD KOMPILACJI — znajdź przyczynę
T sumuj<T extends num>(List<T> liczby) {
  var wynik = liczby.first;
  for (final x in liczby.skip(1)) {
    wynik = wynik + x;
  }
  return wynik;
}

void main() {
  print(sumuj([1, 2, 3]));
}
```

<details><summary>Odpowiedź</summary>

`wynik` ma typ `T`, a `wynik + x` — typ `num`, bo ograniczenie daje sygnaturę `num.operator +`. Przypisanie `num` do zmiennej typu `T` jest błędem (`A value of type 'num' can't be assigned to a variable of type 'T'.`).

```dart
// Poprawka 1: rzutowanie — bezpieczne dla int i double
T sumuj<T extends num>(List<T> liczby) {
  var wynik = liczby.first;
  for (final x in liczby.skip(1)) {
    wynik = (wynik + x) as T;
  }
  return wynik;
}

// Poprawka 2: bez generyków — fold z wartością początkową typu num
num sumujNum(List<num> liczby) => liczby.fold<num>(0, (a, b) => a + b);

void main() {
  print(sumuj([1, 2, 3]));
  print(sumuj([0.5, 0.25]));
  print(sumujNum([1, 2.5]));
}
// Oczekiwane wyjście:
// 6
// 0.75
// 3.5
```

</details>

### Ćwiczenie 3: Jedna funkcja zamiast dwóch (przepisz idiomatycznie)

Poniższy kod działa, ale `maksInt` i `maksString` to ta sama logika napisana dwa razy, a mapowanie jest funkcją zewnętrzną, choć logicznie należy do `Lista`. Przepisz go: jedna generyczna funkcja `maks` z odpowiednim ograniczeniem oraz **metoda** generyczna `mapuj<R>` w klasie `Lista<T>`.

```dart
class Lista<T> {
  final List<T> e;
  Lista(this.e);
}

int maksInt(List<int> s) {
  var m = s[0];
  for (var i = 1; i < s.length; i++) {
    if (s[i] > m) m = s[i];
  }
  return m;
}

String maksString(List<String> s) {
  var m = s[0];
  for (var i = 1; i < s.length; i++) {
    if (s[i].compareTo(m) > 0) m = s[i];
  }
  return m;
}

Lista<R> mapujListe<T, R>(Lista<T> l, R Function(T) f) {
  final wynik = <R>[];
  for (var i = 0; i < l.e.length; i++) {
    wynik.add(f(l.e[i]));
  }
  return Lista(wynik);
}

void main() {
  print('${maksInt([3, 9, 2])} ${maksString(['b', 'c', 'a'])}');
  final l = mapujListe(Lista([1, 2]), (x) => '*' * x);
  print(l.e);
}
// Oczekiwane wyjście:
// 9 c
// [*, **]
```

<details><summary>Odpowiedź</summary>

Wspólnym mianownikiem `int` i `String` jest `Comparable`, więc ograniczenie to `Comparable<Object?>` (nie `Comparable<T>` — `int` by go nie spełnił). Mapowanie staje się metodą `mapuj<R>` — w Dart metoda może mieć własny parametr typu, niezależny od `T` klasy.

```dart
T maks<T extends Comparable<Object?>>(List<T> s) {
  var m = s.first;
  for (final v in s.skip(1)) {
    if (v.compareTo(m) > 0) m = v;
  }
  return m;
}

class Lista<T> {
  final List<T> e;
  Lista(this.e);

  Lista<R> mapuj<R>(R Function(T) f) => Lista([for (final v in e) f(v)]);
}

void main() {
  print('${maks([3, 9, 2])} ${maks(['b', 'c', 'a'])}');
  final l = Lista([1, 2]).mapuj((x) => '*' * x);
  print(l.e);
}
// Oczekiwane wyjście:
// 9 c
// [*, **]
```

</details>

### Ćwiczenie 4: Cache z czasem życia (zadanie)

Zaimplementuj `Cache<K, V extends Object>` z czasem życia wpisów (`ttl`, typ `Duration`). Metody: `put(K klucz, V wartosc)`, `V? get(K klucz)` (zwraca `null`, gdy brak wpisu lub wpis wygasł — i wtedy go usuwa), `bool containsKey(K klucz)`. Aby wynik był deterministyczny, cache **nie** woła `DateTime.now()` bezpośrednio — dostaje w konstruktorze funkcję-zegar `DateTime Function() zegar`. W `main` podaj sztuczny zegar oparty na zmiennej, którą przesuwasz ręcznie.

| Scenariusz (ttl = 100 ms) | Wynik |
|---------------------------|-------|
| `put('a', 1)` w t=0, `get('a')` w t=50 ms | `1` |
| `put('b', 2)` w t=0, `get('b')` w t=150 ms | `null` |
| `put('c', 3)` w t=150 ms, `containsKey('c')` w t=200 ms | `true` |

Wskazówki:

1. Dlaczego `V extends Object`? Gdyby `V` mogło być `int?`, `get` zwracające `null` nie odróżniałoby „brak wpisu” od „zapisano null”.
2. Wpisy przechowuj jako `Map<K, (V, DateTime)>` — rekord z wartością i czasem zapisu; pola odczytasz przez `.$1` i `.$2`.
3. Sztuczny zegar to domknięcie (moduł 3.3): `var teraz = DateTime(2025); ... zegar: () => teraz`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
class Cache<K, V extends Object> {
  final Duration ttl;
  final DateTime Function() zegar;
  final _wpisy = <K, (V, DateTime)>{};

  Cache({required this.ttl, required this.zegar});

  void put(K klucz, V wartosc) => _wpisy[klucz] = (wartosc, zegar());

  V? get(K klucz) {
    final wpis = _wpisy[klucz];
    if (wpis == null) return null;
    if (zegar().difference(wpis.$2) > ttl) {
      _wpisy.remove(klucz); // wygasł
      return null;
    }
    return wpis.$1;
  }

  // Jednoznaczne dzięki V extends Object
  bool containsKey(K klucz) => get(klucz) != null;
}

void main() {
  var teraz = DateTime(2025);
  final cache = Cache<String, int>(
    ttl: const Duration(milliseconds: 100),
    zegar: () => teraz, // domknięcie: widzi aktualną wartość zmiennej
  );

  cache.put('a', 1);
  cache.put('b', 2);

  teraz = teraz.add(const Duration(milliseconds: 50));
  print(cache.get('a'));

  teraz = teraz.add(const Duration(milliseconds: 100)); // t = 150 ms
  print(cache.get('b'));
  cache.put('c', 3);

  teraz = teraz.add(const Duration(milliseconds: 50)); // t = 200 ms
  print(cache.containsKey('c'));
}
// Oczekiwane wyjście:
// 1
// null
// true
```

</details>

---

**Następny moduł:** [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md)
