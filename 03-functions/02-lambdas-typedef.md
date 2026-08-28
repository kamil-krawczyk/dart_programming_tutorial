---
id: "3.2"
title: "Funkcje anonimowe, typy funkcyjne i typedef"
difficulty: "intermediate"
section: "03-functions"
prerequisites:
  - "Deklaracje funkcji i parametry"
---

# 3.2 Funkcje anonimowe, typy funkcyjne i typedef

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Deklaracje funkcji i parametry](01-declarations-params.md)
- **Cele nauki:**
  1. Pisać funkcje anonimowe (blokowe i strzałkowe) i rozumieć, skąd biorą typy parametrów i wyniku
  2. Zapisywać typy funkcyjne (`int Function(int)`) i przekazywać funkcje jako wartości
  3. Używać tear-offów — funkcji, metod i konstruktorów jako wartości — i odróżniać je od wywołania
  4. Rozumieć, że `typedef` to przezroczysty alias, a nie nowy typ
  5. Wiedzieć, dlaczego unikać ogólnego typu `Function`

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Funkcja anonimowa | `(int x) => x * 2` albo `(x) => x * 2` | Typy parametrów często wynikają z kontekstu, typ wyniku z ciała |
| Typ funkcyjny | `int Function(int)` | Typ wyniku przed słowem `Function` |
| Alias typu | `typedef F = int Function(int);` | Tylko alias — nie tworzy nowego typu; nowy typ daje extension type (moduł 9.2) |
| Tear-off | `obiekt.metoda`, `int.parse`, `Klasa.new` | Metoda instancji wiąże odbiorcę w chwili oderwania |
| Równość funkcji | tear-offy można porównywać `==` | Dwie identyczne lambdy nie są równe |
| Podtypy funkcji | parametry kontrawariantne, wynik kowariantny | `int Function(num)` pasuje tam, gdzie `num Function(int)` |
| Typ `Function` | nadtyp wszystkich funkcji | Wywołanie przez niego omija kontrolę typów |

Największe pułapki:

- **`typedef` nie tworzy nowego typu.** Dwa typedefy o tej samej sygnaturze są tym samym typem i nie można do nich dodawać metod.
- **`zapisz` to nie to samo co `zapisz()`** — w callbackach przekazujesz funkcję, a nie wynik jej wywołania (we Flutterze `onPressed: zapisz`).
- **`=> {`** nie otwiera bloku, tylko tworzy literał zbioru (`Set`) albo mapy.

---

## Funkcje anonimowe

Funkcja anonimowa (anonymous function, lambda, literał funkcji) to funkcja bez nazwy. Ma dwie formy: blokową `(parametry) { ... }` i strzałkową `(parametry) => wyrazenie`.

Najczęściej przekazujesz ją od razu jako argument:

```dart
void main() {
  final liczby = [5, 2, 8, 1, 9, 3];

  // Forma blokowa — kilka instrukcji
  liczby.sort((a, b) {
    final wynik = b.compareTo(a); // malejąco
    return wynik;
  });
  print(liczby);

  // Forma strzałkowa — jedno wyrażenie
  final duze = liczby.where((n) => n > 4).toList();
  print(duze);
}
// Oczekiwane wyjście:
// [9, 8, 5, 3, 2, 1]
// [9, 8, 5]
```

### Skąd się biorą typy?

W `liczby.sort((a, b) { ... })` nie napisaliśmy żadnego typu, a mimo to `a` i `b` mają typ `int`. Kompilator bierze typy parametrów z **kontekstu**: `List<int>.sort` oczekuje `int Function(int, int)`, więc parametry lambdy są typu `int`.

Typ wyniku funkcji anonimowej jest **wnioskowany z ciała** — inaczej niż w deklaracji funkcji, gdzie brak typu oznacza `dynamic` (moduł 3.1).

Gdy kontekstu brak, parametry bez typu dostają `dynamic`. Dlatego lambdę przypisaną do zmiennej bez typu zawsze opisuj typami parametrów: `(int x) => x * 2`.

### Funkcja lokalna zamiast zmiennej z lambdą

Lambdę możesz przypisać do zmiennej (`var kwadrat = (int n) => n * n;`), ale idiomatyczne — i zalecane przez lint `prefer_function_declarations_over_variables` — jest zadeklarowanie **funkcji lokalnej**, czyli zwykłej nazwanej funkcji wewnątrz innej funkcji.

```dart
void main() {
  // Funkcja lokalna — zamiast: var kwadrat = (int n) => n * n;
  int kwadrat(int n) => n * n;

  String powitaj(String imie) {
    final wielkie = imie.toUpperCase();
    return 'Cześć, $wielkie!';
  }

  print(kwadrat(5));
  print(powitaj('Anna'));
}
// Oczekiwane wyjście:
// 25
// Cześć, ANNA!
```

Zmienną z lambdą stosuj wtedy, gdy zmienna naprawdę się zmienia (raz jedna funkcja, raz inna) albo gdy funkcja trafia do kolekcji.

### Nieużywane parametry: `_`

Callback musi przyjąć tyle parametrów, ile przewiduje jego typ, nawet jeśli części nie używasz. Od Dart 3.7 nazwa `_` jest prawdziwym symbolem wieloznacznym (wildcard) i można jej użyć wielokrotnie:

```dart
void main() {
  final ceny = {'chleb': 5, 'mleko': 4};

  // Klucz nieużywany — tylko wartości
  var suma = 0;
  ceny.forEach((_, cena) => suma += cena);
  print(suma);

  // Oba parametry nieużywane: (_, _) jest poprawne od Dart 3.7
  final kopia = [3, 1, 2]..sort((_, _) => 0);
  print(kopia);
}
// Oczekiwane wyjście:
// 9
// [3, 1, 2]
```

Parametru `_` nie da się odczytać — `print(_)` w ciele to błąd. To zmiana względem starszego Darta, w którym `_` był zwykłą nazwą.

### Pułapka: `=> {`

Programiści z innych języków piszą czasem `(x) => { ... }`, myśląc o bloku. W Dart po `=>` stoi wyrażenie, a `{ x * 2 }` to **literał zbioru** z jednym elementem:

```dart
void main() {
  final podwojone = [1, 2].map((x) => {x * 2}).toList();
  print(podwojone); // lista zbiorów, nie liczb!
  print(podwojone.runtimeType);
}
// Oczekiwane wyjście:
// [{2}, {4}]
// List<Set<int>>
```

Poprawnie: `(x) => x * 2` albo `(x) { return x * 2; }`. Jeśli w klamrach jest `return`, dostaniesz błąd składni — to jeszcze dobry przypadek, bo widać go od razu.

---

## Typy funkcyjne

Typ funkcji zapisujesz tak: typ wyniku, słowo `Function`, typy parametrów w nawiasach.

| Funkcja… | Typ w Dart |
|----------|------------|
| przyjmująca `int`, zwracająca `int` | `int Function(int)` |
| przyjmująca `String` i `int`, zwracająca `String` | `String Function(String, int)` |
| bez parametrów i wyniku | `void Function()` |
| z wymaganym parametrem nazwanym `x` | `void Function({required int x})` |
| z opcjonalnym drugim parametrem pozycyjnym | `int Function(int, [int])` |

Typ funkcyjny może zawierać parametry nazwane i opcjonalne — sygnatura obejmuje je wszystkie. Nazwy parametrów pozycyjnych w typie (np. `int Function(int ile)`) są tylko dokumentacją; nazwy parametrów nazwanych są częścią typu.

```dart
// Funkcja przyjmująca funkcję
int zastosuj(int Function(int) f, int x) => f(x);

// Funkcja zwracająca funkcję
int Function(int) mnoznik(int przez) =>
    (x) => x * przez;

// Parametr typu funkcyjnego z parametrem nazwanym
String formatuj(int n, String Function(int, {bool znak}) f) => f(n, znak: true);

void main() {
  print(zastosuj((x) => x + 1, 10));
  final razyTrzy = mnoznik(3);
  print(razyTrzy(7));
  print(formatuj(5, (n, {znak = false}) => znak ? '+$n' : '$n'));
}
// Oczekiwane wyjście:
// 11
// 21
// +5
```

### Callback opcjonalny: nullable typ funkcyjny

Callback, którego może nie być, ma typ nullable: `void Function()?`. Wywołujesz go przez `?.call()`. To bardzo częsty wzorzec we Flutterze.

```dart
String wykonaj(String nazwa, {void Function(String)? poZakonczeniu}) {
  final wynik = 'wykonano $nazwa';
  poZakonczeniu?.call(wynik); // wywoła tylko, jeśli callback podano
  return wynik;
}

void main() {
  wykonaj('zadanie A');
  wykonaj('zadanie B', poZakonczeniu: (w) => print('callback: $w'));
}
// Oczekiwane wyjście:
// callback: wykonano zadanie B
```

> **We Flutterze:** `onPressed` przycisku ma typ `VoidCallback?` (alias `void Function()?`). Przekazanie `null` wyłącza przycisk. Zapis `onPressed: zapisz` przekazuje funkcję; `onPressed: zapisz()` wywołałby ją natychmiast przy budowaniu widżetu i przekazał jej wynik — klasyczny błąd początkujących.

### Podtypy typów funkcyjnych

Typy funkcji nie muszą być identyczne: funkcja może zastąpić inną, jeśli **przyjmuje szerszy** typ parametru i **zwraca węższy** typ wyniku (parametry są kontrawariantne, wynik kowariantny). To bezpieczne: funkcja, która umie obsłużyć dowolny `num`, poradzi sobie z `int`, a zwrócony `int` jest poprawnym `num`. Sprawdza to kompilator, w czasie kompilacji.

```dart
int zaokraglij(num x) => x.round();

void main() {
  // Oczekiwany typ: num Function(int). Podajemy int Function(num) — pasuje.
  final List<num Function(int)> konwersje = [zaokraglij, (int x) => x / 2];
  for (final f in konwersje) {
    print(f(7));
  }
}
// Oczekiwane wyjście:
// 7
// 3.5
```

W drugą stronę (funkcja wymagająca `int` tam, gdzie przyjdzie dowolny `num`) kompilator odmówi. Wariancję typów generycznych, która **nie** jest tak bezpieczna, omawia moduł 6.2.

---

## Tear-offy: funkcje, metody i konstruktory jako wartości

Gdy piszesz nazwę funkcji bez nawiasów, dostajesz obiekt funkcji — w Dart nazywa się to **tear-off** („oderwanie”). Działa to dla:

- funkcji najwyższego poziomu i lokalnych (`print`, `zaokraglij`),
- metod statycznych (`int.parse`),
- **metod instancji** (`lista.add`) — odbiorca zostaje związany w chwili oderwania,
- **konstruktorów** (`StringBuffer.new`, `List<int>.filled`),
- funkcji generycznych z ustalonym typem (`max` z `dart:math` jako `int Function(int, int)`).

```dart
import 'dart:math';

void main() {
  // Metoda statyczna jako wartość
  print(['1', '22', '333'].map(int.parse).toList());

  // Metoda instancji — odbiorca 'wynik' jest związany
  final wynik = <String>[];
  final dodaj = wynik.add;
  ['a', 'b'].forEach(dodaj);
  print(wynik);

  // Konstruktor nazwany jako wartość
  final wypelnij = List<int>.filled;
  print(wypelnij(3, 7));

  // Funkcja generyczna z ustalonym argumentem typu
  final int Function(int, int) wiekszy = max;
  print(wiekszy(4, 9));

  // Funkcja top-level przekazana wprost — zamiast (x) => print(x)
  [1, 2].forEach(print);
}
// Oczekiwane wyjście:
// [1, 22, 333]
// [a, b]
// [7, 7, 7]
// 9
// 1
// 2
```

Konstruktory własnych klas odrywa się tak samo: `Punkt.new`, `Punkt.zero` (moduł 5.1). Zamiast `(s) => Uzytkownik(s)` piszesz `Uzytkownik.new`.

Nie da się natomiast oderwać metody instancji od samej klasy — tak, by odbiorca stał się pierwszym parametrem (`String.toUpperCase` się nie skompiluje). Wtedy piszesz lambdę `(s) => s.toUpperCase()`.

### Równość funkcji

Funkcje to obiekty z równością: dwa tear-offy tej samej funkcji (albo tej samej metody na tym samym obiekcie) są równe. Dwie lambdy o identycznym kodzie — nie, bo to dwa różne obiekty.

```dart
bool dodatnia(int x) => x > 0;

void main() {
  print(dodatnia == dodatnia);

  final lista = <int>[];
  print(lista.add == lista.add); // ten sam odbiorca, ta sama metoda

  final List<bool Function(int)> lambdy = [(x) => x > 0, (x) => x > 0];
  print(lambdy[0] == lambdy[1]);
}
// Oczekiwane wyjście:
// true
// true
// false
```

Ma to znaczenie przy wyrejestrowywaniu callbacków (np. `removeListener(f)` we Flutterze): usuniesz tylko ten sam obiekt funkcji, który wcześniej zarejestrowałeś. Lambda napisana drugi raz „taka sama” nie zadziała — zapamiętaj ją w zmiennej albo użyj tear-offu metody.

---

## `typedef` — nazwa dla typu

Długie typy funkcyjne powtarzane w wielu miejscach warto nazwać. Służy do tego `typedef`:

```dart
typedef Predykat = bool Function(int);
typedef Komparator<T> = int Function(T a, T b); // typedef może być generyczny

List<int> filtruj(List<int> liczby, Predykat warunek) => [
  for (final n in liczby)
    if (warunek(n)) n,
];

void sortuj<T>(List<T> lista, Komparator<T> porownaj) => lista.sort(porownaj);

void main() {
  print(filtruj([-2, 5, 0, 7], (n) => n > 0));

  final slowa = ['ccc', 'a', 'bb'];
  sortuj<String>(slowa, (a, b) => a.length.compareTo(b.length));
  print(slowa);
}
// Oczekiwane wyjście:
// [5, 7]
// [a, bb, ccc]
```

`dart:core` ma już gotowy `Comparator<T>` o tej samej postaci co nasz `Komparator<T>`.

Od Dart 2.13 `typedef` działa dla dowolnego typu, nie tylko funkcji: `typedef Json = Map<String, Object?>;`. W starszym kodzie zobaczysz też dawną składnię `typedef bool Predykat(int x);` — znaczy to samo.

### Alias, a nie nowy typ

W niektórych językach deklaracja typu może utworzyć **nowy** typ o tej samej reprezentacji — nieprzypisywalny bez konwersji i z własnymi metodami — albo tylko alias, czyli drugą nazwę istniejącego typu. **Dart `typedef` to zawsze alias.** Nazwa jest tylko skrótem: `Predykat`, `Filtr` i `bool Function(int)` to ten sam typ, wzajemnie przypisywalny i nierozróżnialny w czasie wykonania.

```dart
typedef Predykat = bool Function(int);
typedef Filtr = bool Function(int);

bool dodatnia(int x) => x > 0;

void main() {
  Predykat p = dodatnia;
  Filtr f = p; // bez konwersji — to ten sam typ
  print(f(3));
  print(Predykat == Filtr);
}
// Oczekiwane wyjście:
// true
// true
```

Konsekwencje:

- Do typedefu nie dodasz metod (np. `neguj()` dla `Predykat`).
- `typedef Id = int;` nie uchroni cię przed pomyleniem `Id` z wiekiem — kompilator widzi wszędzie zwykły `int`.

Jeśli potrzebujesz odrębnego typu o tej samej reprezentacji (np. `IdUzytkownika`, którego kompilator nie pozwoli pomylić ze zwykłym `int`), w Dart służy do tego **extension type** — omawiany w module 9.2.

---

## Typ `Function` — unikaj

`Function` (bez sygnatury) to nadtyp wszystkich funkcji. Pułapka: wartość typu `Function` **można wywołać bezpośrednio** — kompilator na to pozwala i niczego nie sprawdza.

```dart
void main() {
  Function dowolna = (int x) => x * 2;
  // Wywołanie dynamiczne — kompilator nie sprawdza argumentów
  print(dowolna(5));
  dowolna = (String a, String b) => '$a $b'; // zupełnie inna sygnatura — też OK
  print(dowolna('Hello', 'World'));
  // dowolna(5) skompiluje się i teraz, ale w czasie wykonania rzuci błąd.

  // Lepiej: precyzyjny typ — błędny argument to błąd kompilacji
  int Function(int) podwoj = (x) => x * 2;
  print(podwoj(5));
  podwoj = (x) => x * 3; // zmienna naprawdę się zmienia
  print(podwoj(5));
}
// Oczekiwane wyjście:
// 10
// Hello World
// 10
// 15
```

Funkcje mają też typ widoczny w czasie wykonania i można go sprawdzić operatorem `is`:

```dart
void main() {
  final List<Object> rzeczy = [
    (int x) => x * x,
    'tekst',
    (String s) => s.length,
  ];
  for (final r in rzeczy) {
    if (r is int Function(int)) {
      print('funkcja int→int: ${r(4)}');
    } else if (r is Function) {
      print('inna funkcja: ${r.runtimeType}');
    } else {
      print('nie funkcja: $r');
    }
  }
}
// Oczekiwane wyjście:
// funkcja int→int: 16
// nie funkcja: tekst
// inna funkcja: (String) => int
```

Zasada: `Function` tylko tam, gdzie API naprawdę przyjmuje „dowolną funkcję” (rzadkie). Wszędzie indziej pełna sygnatura albo typedef.

---

## Podsumowanie

1. Funkcja anonimowa ma formę blokową `(x) { ... }` albo strzałkową `(x) => ...`; typy parametrów zwykle wynikają z kontekstu, a typ wyniku z ciała.
2. Zamiast przypisywać lambdę do zmiennej, deklaruj funkcję lokalną (funkcje można zagnieżdżać).
3. `_` to wildcard: `(_, wartosc) => ...`, a nawet `(_, _) => 0`.
4. Typ funkcyjny zapisujesz `Wynik Function(Parametry)`; może zawierać parametry nazwane i opcjonalne. Callback opcjonalny to `void Function()?` wywoływany przez `?.call()`.
5. Tear-off (`int.parse`, `lista.add`, `List<int>.filled`, `Klasa.new`) to funkcja, metoda lub konstruktor jako wartość; metoda instancji wiąże odbiorcę w chwili oderwania. Tear-offy można porównywać `==`, lambdy — nie.
6. Typy funkcyjne mają kontrawariantne parametry i kowariantny wynik — sprawdzane w czasie kompilacji.
7. `typedef` to przezroczysty alias, nie nowy typ; odrębny typ daje extension type (9.2).
8. Unikaj `Function`: wywołanie przez nie omija kontrolę typów.

---

## Ćwiczenia

### Ćwiczenie 1: Związany odbiorca (przewidź wynik)

Co wypisze program? Zastanów się, do której listy trafi `3`.

```dart
void main() {
  var lista = [1];
  final dodaj = lista.add;
  lista = [2];
  dodaj(3);
  print(lista);

  int Function(int) f = (x) => x + 1;
  final g = f;
  f = (x) => x * 10;
  print('${f(2)} ${g(2)}');
}
// Oczekiwane wyjście:
// [2]
// 20 3
```

<details><summary>Odpowiedź</summary>

`lista.add` wiąże odbiorcę w chwili oderwania — zapamiętuje obiekt, na który wskazywała zmienna `lista` w tym momencie, a nie samą zmienną. `dodaj` dodaje więc do pierwszej listy `[1]`, która jest już nieosiągalna przez zmienną `lista`. Wypisana zostaje nowa lista `[2]`, nietknięta.

`g = f` kopiuje referencję do obiektu funkcji `(x) => x + 1`. Późniejsze przypisanie innej funkcji do `f` nie zmienia `g`: `f(2)` daje `20`, `g(2)` daje `3`.

</details>

### Ćwiczenie 2: Callback, który nie działa (znajdź błąd)

Program miał zarejestrować dwa callbacki i wywołać je przy zdarzeniu, a potem wyrejestrować `loguj`. Kompiluje się (z jednym ostrzeżeniem analizatora), ale wypisuje coś innego, niż autor oczekiwał. Znajdź oba problemy.

```dart
void loguj(String zdarzenie) {
  print('log: $zdarzenie');
}

void main() {
  final sluchacze = <void Function(String)>[];
  sluchacze.add(loguj);
  sluchacze.add((z) => {print('UI: $z')}); // celowo: ostrzeżenie analizatora

  for (final s in sluchacze) {
    s('start');
  }

  sluchacze.remove((String z) => loguj(z)); // miało usunąć loguj
  print('pozostało: ${sluchacze.length}');
}
// Oczekiwane wyjście:
// log: start
// UI: start
// pozostało: 2
```

<details><summary>Odpowiedź</summary>

1. `(z) => {print('UI: $z')}` to lambda zwracająca **zbiór** `{null}`, a nie blok. Tu akurat działa, bo wynik jest ignorowany, ale w funkcji zwracającej wartość to prawdziwy błąd. Analizator ostrzega: `Braces unnecessarily wrap this expression in a set literal.` Pisz `(z) => print('UI: $z')`.
2. `remove((String z) => loguj(z))` tworzy **nowy** obiekt funkcji, który nie jest równy zarejestrowanemu tear-offowi — nic nie zostaje usunięte. Poprawnie: `sluchacze.remove(loguj)`, bo tear-offy tej samej funkcji są równe.

```dart
void loguj(String zdarzenie) {
  print('log: $zdarzenie');
}

void main() {
  final sluchacze = <void Function(String)>[];
  sluchacze.add(loguj);
  sluchacze.add((z) => print('UI: $z'));

  for (final s in sluchacze) {
    s('start');
  }

  sluchacze.remove(loguj);
  print('pozostało: ${sluchacze.length}');
}
// Oczekiwane wyjście:
// log: start
// UI: start
// pozostało: 1
```

</details>

### Ćwiczenie 3: Typ handlera (przepisz idiomatycznie)

Poniższy kod działa, ale mapa tras ma typ wartości `Function`, więc kompilator nie sprawdza wywołań, a lambdy są niepotrzebnie rozwlekłe.

```dart
void main() {
  final Map<String, Function> trasy = {
    '/': (String s) {
      return 'strona główna';
    },
    '/echo': (String s) {
      return 'echo: $s';
    },
    '/upper': (String s) {
      return s.toUpperCase();
    },
  };
  for (final sciezka in ['/', '/echo', '/upper']) {
    print(trasy[sciezka]!('dart'));
  }
}
// Oczekiwane wyjście:
// strona główna
// echo: dart
// DART
```

Przepisz go idiomatycznie: wprowadź alias typu `Handler`, użyj formy strzałkowej i `_` dla nieużywanego parametru. Zastanów się też, czy do `Handler` dałoby się dodać metodę `opis()`.

<details><summary>Odpowiedź</summary>

Z precyzyjnym typem `Handler` błędne wywołanie, np. `trasy['/']!(42)`, jest błędem kompilacji — przy `Function` skompilowałoby się i rzuciło błąd dopiero w czasie działania. Dzięki znanemu typowi wartości mapy lambdy nie potrzebują typów parametrów. `typedef` daje tylko alias, więc metody `opis()` nie da się dodać do `Handler` — trzeba by użyć zwykłej funkcji albo extension type (moduł 9.2). Metody `toUpperCase` nie oderwiesz od klasy `String` jako funkcji top-level, więc zostaje lambda.

```dart
typedef Handler = String Function(String zapytanie);

void main() {
  final trasy = <String, Handler>{
    '/': (_) => 'strona główna',
    '/echo': (s) => 'echo: $s',
    '/upper': (s) => s.toUpperCase(),
  };
  for (final sciezka in ['/', '/echo', '/upper']) {
    print(trasy[sciezka]!('dart'));
  }
}
// Oczekiwane wyjście:
// strona główna
// echo: dart
// DART
```

</details>

### Ćwiczenie 4: Walidatory (zadanie)

Zdefiniuj generyczny alias `Walidator<T>` — funkcję przyjmującą `T` i zwracającą `String?` (`null` = poprawne, napis = komunikat błędu). Napisz funkcję `waliduj<T>(T wartosc, List<Walidator<T>> walidatory)`, która zwraca listę komunikatów błędów. Napisz też fabrykę `minDlugosc(int n)` zwracającą `Walidator<String>`. Przetestuj na trzech napisach z walidatorami: niepusty, `minDlugosc(5)`, zawiera cyfrę.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `''` | `[Wartość nie może być pusta, Minimalna długość: 5, Musi zawierać cyfrę]` |
| `'abc'` | `[Minimalna długość: 5, Musi zawierać cyfrę]` |
| `'haslo123'` | `[]` |

Wskazówki:

1. Nazwy identyfikatorów muszą być w ASCII — `wartość` się nie skompiluje (`The non-ASCII character 'ś' (U+015B) can't be used in identifiers`).
2. Z listy `String?` niepuste wartości wybierzesz przez `.nonNulls` (bez `where` + `cast`).
3. Cyfrę sprawdzisz przez `RegExp(r'\d').hasMatch(s)`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
typedef Walidator<T> = String? Function(T wartosc);

List<String> waliduj<T>(T wartosc, List<Walidator<T>> walidatory) =>
    walidatory.map((w) => w(wartosc)).nonNulls.toList();

Walidator<String> minDlugosc(int n) =>
    (s) => s.length < n ? 'Minimalna długość: $n' : null;

String? niepusty(String s) => s.isEmpty ? 'Wartość nie może być pusta' : null;

void main() {
  final walidatory = <Walidator<String>>[
    niepusty, // tear-off funkcji top-level
    minDlugosc(5),
    (s) => RegExp(r'\d').hasMatch(s) ? null : 'Musi zawierać cyfrę',
  ];

  for (final tekst in ['', 'abc', 'haslo123']) {
    print(waliduj(tekst, walidatory));
  }
}
// Oczekiwane wyjście:
// [Wartość nie może być pusta, Minimalna długość: 5, Musi zawierać cyfrę]
// [Minimalna długość: 5, Musi zawierać cyfrę]
// []
```

</details>

### Ćwiczenie 5: Kalkulator operacji (zadanie)

Zdefiniuj `typedef OperacjaListy = int Function(List<int>)` i mapę operacji `suma`, `max`, `min`, `iloczyn`. Wypisz wynik każdej operacji dla `[3, 7, 2, 9, 4]`. Gdzie się da, użyj tear-offu zamiast lambdy.

Oczekiwane wyjście: `suma: 25`, `max: 9`, `min: 2`, `iloczyn: 1512` (każde w osobnej linii).

Wskazówki: `dart:core` nie ma `sum` ani `max` dla list — to rozszerzenia z pakietu `package:collection` (pakiety: moduł 9.1). Tu wystarczy `reduce`, a `max` i `min` z `dart:math` dadzą się przekazać do `reduce` jako tear-offy.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:math';

typedef OperacjaListy = int Function(List<int> liczby);

void main() {
  final operacje = <String, OperacjaListy>{
    'suma': (l) => l.reduce((a, b) => a + b),
    'max': (l) => l.reduce(max), // tear-off funkcji generycznej max<int>
    'min': (l) => l.reduce(min),
    'iloczyn': (l) => l.reduce((a, b) => a * b),
  };

  final dane = [3, 7, 2, 9, 4];
  operacje.forEach((nazwa, op) => print('$nazwa: ${op(dane)}'));
}
// Oczekiwane wyjście:
// suma: 25
// max: 9
// min: 2
// iloczyn: 1512
```

</details>

---

**Następny moduł:** [Domknięcia i funkcje wyższego rzędu](03-closures-hof.md)
