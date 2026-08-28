---
id: "3.3"
title: "Domknięcia i funkcje wyższego rzędu"
difficulty: "intermediate"
section: "03-functions"
prerequisites:
  - "Funkcje anonimowe, typy funkcyjne i typedef"
---

# 3.3 Domknięcia i funkcje wyższego rzędu

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Funkcje anonimowe, typy funkcyjne i typedef](02-lambdas-typedef.md)
- **Cele nauki:**
  1. Rozumieć, co przechwytuje domknięcie i jak długo żyje przechwycona zmienna
  2. Przewidywać zachowanie domknięć w pętlach — i wiedzieć, gdzie nadal czai się klasyczna pułapka
  3. Używać funkcji lokalnych, także rekurencyjnych
  4. Pisać i komponować funkcje wyższego rzędu: fabryki funkcji, dekoratory, memoizację
  5. Pamiętać, że `map`/`where` są leniwe

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| domknięcie | przechwytuje **zmienną**, nie kopię wartości; zmienna żyje tak długo jak domknięcie (zarządza GC) | zmiany po utworzeniu domknięcia są widoczne w obie strony |
| `for (var i ...)`, `for-in` z domknięciem | nowa zmienna w każdej iteracji | zmienna zadeklarowana **przed** pętlą jest jedna dla wszystkich iteracji |
| nazwana funkcja wewnątrz funkcji | dozwolona, także rekurencyjna | jest domknięciem — widzi zmienne funkcji otaczającej |
| `map`, `where`, `fold`... | podstawowe narzędzie zamiast ręcznych pętli | `map`/`where` są **leniwe** |
| typ zwracanej funkcji | `int Function()` | samo `Function` wyłącza sprawdzanie typów |

Pułapki:

- Klasyczny błąd „wszystkie domknięcia widzą ostatnią wartość” wciąż jest możliwy — gdy zmienna pętli jest zadeklarowana **przed** pętlą.
- `lista.map(f)` nie wykonuje `f` od razu. Funkcja z efektem ubocznym wewnątrz `map` wykona się dopiero przy iteracji — i przy każdej kolejnej iteracji od nowa.

---

## Domknięcie przechwytuje zmienną

Domknięcie (closure) to funkcja, która korzysta ze zmiennych z otaczającego zakresu. Te zmienne żyją tak długo, jak długo żyje domknięcie — także po powrocie z funkcji, która je utworzyła.

```dart
// Funkcja zwraca domknięcie. Typ wyniku: int Function()
int Function() stworzLicznik(int start) {
  var wartosc = start; // przechwycona zmienna — przeżyje powrót z funkcji
  return () => ++wartosc;
}

void main() {
  final a = stworzLicznik(0);
  final b = stworzLicznik(100);
  print(a());
  print(a());
  print(b()); // każde wywołanie stworzLicznik tworzy NOWĄ zmienną wartosc
  print(a());
}
// Oczekiwane wyjście:
// 1
// 2
// 101
// 3
```

Zwróć uwagę na typ zwracany `int Function()`. Można by napisać `Function`, ale wtedy każde wywołanie `a()` byłoby dynamiczne i kompilator nie wiedziałby, że wynik to `int` (moduł 3.2). Zawsze podawaj pełny typ funkcyjny.

Domknięcie przechwytuje **zmienną**, a nie jej wartość z chwili utworzenia. Zmiany po utworzeniu domknięcia są widoczne w obie strony:

```dart
void main() {
  var prefiks = 'INFO';
  String formatuj(String w) => '[$prefiks] $w'; // funkcja lokalna = domknięcie

  print(formatuj('start'));
  prefiks = 'DEBUG'; // zmiana zmiennej po utworzeniu domknięcia
  print(formatuj('krok 1'));

  var licznik = 0;
  void zwieksz() => licznik++;
  zwieksz();
  zwieksz();
  print(licznik); // domknięcie zmieniło zmienną z zewnątrz
}
// Oczekiwane wyjście:
// [INFO] start
// [DEBUG] krok 1
// 2
```

---

## Domknięcia w pętlach

### `for (var i ...)` — nowa zmienna w każdej iteracji

W wielu językach tworzenie domknięć w pętli z licznikiem to klasyczny błąd: wszystkie domknięcia współdzielą jedną zmienną `i` i po pętli wypisują jej końcową wartość (`3 3 3`). W Darcie **każda iteracja ma własną zmienną** — w pętli `for (var i = ...)`, w `for-in` i oczywiście w callbackach (`forEach`, `map`), gdzie każde wywołanie ma własny parametr.

```dart
void main() {
  final fs = <void Function()>[];

  for (var i = 0; i < 3; i++) {
    fs.add(() => print('for i=$i'));
  }
  for (final x in ['a', 'b']) {
    fs.add(() => print('for-in x=$x'));
  }
  // Każde wywołanie callbacku (map, forEach...) ma własny parametr y
  void Function() utworz(int y) =>
      () => print('callback y=$y');
  fs.addAll([7, 8].map(utworz));

  for (final f in fs) {
    f();
  }
}
// Oczekiwane wyjście:
// for i=0
// for i=1
// for i=2
// for-in x=a
// for-in x=b
// callback y=7
// callback y=8
```

Szczegół: nowa zmienna dostaje wartość poprzedniej **na końcu iteracji**, przed wykonaniem `i++`. Jeśli więc zmienisz `i` w ciele pętli po utworzeniu domknięcia, domknięcie zobaczy zmianę.

### Gdzie pułapka nadal istnieje

Jest tylko jedna zmienna, gdy **deklarujesz ją przed pętlą** — wtedy wszystkie domknięcia ją współdzielą. Dotyczy to zarówno `for` bez `var`, jak i pętli `while`:

```dart
void main() {
  final fs = <void Function()>[];

  int i; // zadeklarowana PRZED pętlą — jedna zmienna dla wszystkich iteracji
  for (i = 0; i < 3; i++) {
    fs.add(() => print('wspólne i=$i'));
  }

  var j = 0;
  while (j < 2) {
    final kopia = j; // zmienna w ciele pętli — nowa w każdej iteracji
    fs.add(() => print('kopia=$kopia, j=$j'));
    j++;
  }

  for (final f in fs) {
    f();
  }
}
// Oczekiwane wyjście:
// wspólne i=3
// wspólne i=3
// wspólne i=3
// kopia=0, j=2
// kopia=1, j=2
```

Rozwiązanie: deklaracja zmiennej wewnątrz ciała pętli, jak `kopia` powyżej. A najlepiej — deklarowanie zmiennej pętli w samym `for (var i ...)`.

---

## Funkcje lokalne i rekurencja

W Dart funkcja lokalna jest pełnoprawną deklaracją: ma nazwę, typy i może wywoływać samą siebie. Nie trzeba przypisywać literału funkcji do wcześniej zadeklarowanej zmiennej, żeby wywołać go rekurencyjnie. Funkcja lokalna jest też domknięciem — widzi zmienne funkcji otaczającej.

```dart
List<String> sciezki(Map<String, Object> drzewo) {
  final wynik = <String>[]; // przechwycona przez funkcję lokalną

  void odwiedz(Map<String, Object> wezel, String prefiks) {
    for (final MapEntry(:key, :value) in wezel.entries) {
      final sciezka = '$prefiks/$key';
      if (value is Map<String, Object>) {
        odwiedz(value, sciezka); // rekurencja bez żadnych sztuczek
      } else {
        wynik.add(sciezka);
      }
    }
  }

  odwiedz(drzewo, '');
  return wynik;
}

void main() {
  final drzewo = <String, Object>{
    'src': <String, Object>{
      'main.dart': 1,
      'util': <String, Object>{'io.dart': 2},
    },
    'README.md': 3,
  };
  sciezki(drzewo).forEach(print);
}
// Oczekiwane wyjście:
// /src/main.dart
// /src/util/io.dart
// /README.md
```

Wzorzec `for (final MapEntry(:key, :value) in ...)` rozpakowuje wpis mapy; wzorce omawia moduł 7.1 — tu wystarczy wiedzieć, że daje zmienne `key` i `value`.

---

## Funkcje wyższego rzędu na kolekcjach

Funkcja wyższego rzędu (higher-order function) to funkcja przyjmująca albo zwracająca funkcję. Zamiast ręcznej pętli z akumulatorem w Darcie sięgasz najpierw po metody kolekcji — to podstawowe narzędzie, a krótka składnia lambd sprawia, że łańcuchy wywołań są czytelne:

```dart
void main() {
  final liczby = [1, 2, 3, 4, 5, 6];

  print(liczby.where((n) => n.isEven).toList()); // filtr
  print(liczby.map((n) => n * n).toList()); // przekształcenie
  // fold — redukcja z wartością początkową
  final suma = liczby.fold(0, (s, n) => s + n);
  print(suma);
  print(liczby.any((n) => n > 5)); // czy któryś spełnia
  print(liczby.every((n) => n > 0)); // czy wszystkie spełniają
  print(liczby.expand((n) => [n, -n]).take(4).toList()); // jeden → wiele
}
// Oczekiwane wyjście:
// [2, 4, 6]
// [1, 4, 9, 16, 25, 36]
// 21
// true
// true
// [1, -1, 2, -2]
```

`reduce` działa jak `fold` bez wartości początkowej i rzuca wyjątek dla pustej kolekcji. `fold` jest bezpieczniejszy.

Dlaczego wynik `fold` trafia najpierw do zmiennej? Typ wyniku `fold<T>` jest wnioskowany także z kontekstu. W `print(liczby.fold(0, (s, n) => s + n))` kontekstem jest parametr `print` typu `Object?`, więc `T` staje się `Object?` i `s + n` się nie kompiluje. Przypisanie do zmiennej (albo jawne `fold<int>(...)`) rozwiązuje problem.

### `map` i `where` są leniwe

`map`, `where`, `expand`, `take`, `skip` nie tworzą nowej listy. Zwracają **leniwy** (lazy) `Iterable`, który oblicza elementy dopiero przy iteracji — **i oblicza je od nowa przy każdej iteracji**. Dlatego w przykładach jest `.toList()`: materializuje wynik raz. Szczegóły o `Iterable` są w module 1.5; tutaj ważna jest konsekwencja dla funkcji z efektami ubocznymi:

```dart
void main() {
  var wywolania = 0;
  final kwadraty = [1, 2, 3].map((n) {
    wywolania++; // efekt uboczny w funkcji przekazanej do map
    return n * n;
  });

  print('po map: $wywolania'); // nic się jeszcze nie wykonało
  print(kwadraty.toList());
  print(kwadraty.first);
  print('po dwóch użyciach: $wywolania'); // 3 + 1, a nie 3

  final lista = kwadraty.toList(); // jedna materializacja
  print('${lista.length} ${lista.first}, wywołania: $wywolania');
}
// Oczekiwane wyjście:
// po map: 0
// [1, 4, 9]
// 1
// po dwóch użyciach: 4
// 3 1, wywołania: 7
```

Zasada: funkcje przekazywane do `map`/`where` niech będą czyste (bez efektów ubocznych). Jeśli wynik będzie użyty więcej niż raz, zrób z niego listę.

---

## Własne funkcje wyższego rzędu

### Fabryki funkcji

Funkcja może zwracać wyspecjalizowaną funkcję zbudowaną z parametrów — jak `stworzLicznik` wyżej. Kolejny przykład łączy kilka predykatów w jeden:

```dart
typedef Predykat<T> = bool Function(T);

// Zwraca predykat spełniony, gdy spełnione są wszystkie podane
Predykat<T> wszystkie<T>(List<Predykat<T>> warunki) =>
    (x) => warunki.every((w) => w(x));

Predykat<int> podzielnePrzez(int d) =>
    (n) => n % d == 0;

void main() {
  final filtr = wszystkie<int>([
    podzielnePrzez(2),
    podzielnePrzez(3),
    (n) => n > 100,
  ]);
  final wynik = List.generate(1000, (i) => i).where(filtr).take(5).toList();
  print(wynik);
}
// Oczekiwane wyjście:
// [102, 108, 114, 120, 126]
```

### Kompozycja

```dart
// (f ∘ g)(x) = f(g(x)); typy A → B → C są wnioskowane przy wywołaniu
C Function(A) zloz<A, B, C>(C Function(B) f, B Function(A) g) =>
    (x) => f(g(x));

int podwoj(int n) => n * 2;
String opisz(int n) => 'wynik: $n';

void main() {
  final podwojIOpisz = zloz(opisz, podwoj);
  print(podwojIOpisz(21));
}
// Oczekiwane wyjście:
// wynik: 42
```

### Dekoratory

Dekorator (w serwerach HTTP zwykle nazywany middleware) to funkcja, która przyjmuje funkcję i zwraca nową, dodającą zachowanie przed i po wywołaniu. Ponieważ wejście i wyjście mają ten sam typ (`Handler`), dekoratory można dowolnie nakładać na siebie:

```dart
typedef Handler = String Function(String zadanie);

Handler zLogowaniem(Handler nastepny) => (zadanie) {
  print('[LOG] $zadanie');
  final odpowiedz = nastepny(zadanie);
  print('[LOG] -> $odpowiedz');
  return odpowiedz;
};

Handler zWalidacja(Handler nastepny) =>
    (zadanie) => zadanie.isEmpty ? 'BŁĄD: puste żądanie' : nastepny(zadanie);

String obsluz(String zadanie) => 'OK: $zadanie';

void main() {
  final handler = zLogowaniem(zWalidacja(obsluz));
  handler('GET /users');
  handler('');
}
// Oczekiwane wyjście:
// [LOG] GET /users
// [LOG] -> OK: GET /users
// [LOG]
// [LOG] -> BŁĄD: puste żądanie
```

### Memoizacja — i jej typowy błąd

Domknięcie może trzymać pamięć podręczną (cache) między wywołaniami:

```dart
R Function(T) memoizuj<T, R>(R Function(T) f) {
  final cache = <T, R>{}; // przechwycona przez zwracaną funkcję
  return (x) => cache.putIfAbsent(x, () => f(x));
}

void main() {
  var obliczenia = 0;
  int fib(int n) {
    obliczenia++;
    return n < 2 ? n : fib(n - 1) + fib(n - 2);
  }

  final szybkiFib = memoizuj(fib);
  print(szybkiFib(20));
  print('obliczenia: $obliczenia');
  print(szybkiFib(20)); // z cache
  print('obliczenia: $obliczenia');
  // NIE z cache — rekurencja wewnątrz fib omija memoizację
  print(szybkiFib(19));
  print('obliczenia: $obliczenia');
}
// Oczekiwane wyjście:
// 6765
// obliczenia: 21891
// 6765
// obliczenia: 21891
// 4181
// obliczenia: 35420
```

Memoizowane jest tylko wywołanie z zewnątrz. `fib` wywołuje rekurencyjnie samą siebie, a nie `szybkiFib`, więc wartości pośrednie nie trafiają do cache — stąd 21 891 wywołań dla `fib(20)`. Aby zmemoizować rekurencję, rekurencyjne wywołanie musi przechodzić przez cache — to treść ćwiczenia 4.

---

## Domknięcie czy obiekt?

Domknięcie ze stanem (`stworzLicznik`) to w gruncie rzeczy obiekt z jedną metodą. Gdy operacji na wspólnym stanie jest kilka (dodaj, pobierz, wyczyść), czytelniejsza jest klasa (moduł 5.1) z kilkoma metodami niż kilka domknięć dzielących zmienne.

> **We Flutterze:** callbacki przekazywane do widżetów (`onPressed: () => ...`) to domknięcia przechwytujące zmienne i pola widżetu. Działa to tak samo jak tutaj: callback widzi aktualną wartość pola w chwili wywołania, a nie w chwili utworzenia — ale tylko wtedy, gdy przechwytuje pole lub zmienną, a nie jej skopiowaną wcześniej wartość.

---

## Podsumowanie

1. Domknięcie przechwytuje zmienną (nie kopię wartości) i przedłuża jej życie.
2. `for (var i ...)`, `for-in` i `forEach` tworzą nową zmienną w każdej iteracji.
3. Pułapka „wszystkie widzą ostatnią wartość” pojawia się, gdy zmienna pętli jest zadeklarowana przed pętlą; poprawka: zmienna w ciele pętli.
4. Funkcje lokalne mają nazwy, mogą być rekurencyjne i są domknięciami — bez deklarowania zmiennej przed literałem funkcji.
5. Zwracaj precyzyjne typy funkcyjne (`int Function()`), nie `Function`.
6. `map`/`where` są leniwe i przeliczają się przy każdej iteracji; przekazuj do nich czyste funkcje, a wynik używany wielokrotnie zamieniaj w listę.
7. Fabryki funkcji, dekoratory (middleware) i memoizacja to typowe zastosowania domknięć; memoizacja rekurencji wymaga, by rekurencja przechodziła przez cache.

---

## Ćwiczenia

### Ćwiczenie 1: Która wartość? (przewidź wynik)

```dart
void main() {
  final fs = <int Function()>[];

  for (var i = 0; i < 3; i++) {
    fs.add(() => i);
    i++;
  }

  var k = 0;
  for (; k < 2; k++) {
    fs.add(() => k * 10);
  }

  print(fs.map((f) => f()).toList());
}
// Oczekiwane wyjście:
// [1, 3, 20, 20]
```

<details><summary>Odpowiedź</summary>

W pierwszej pętli każda iteracja ma własne `i`, ale `i++` w ciele zmienia **tę samą** zmienną, którą przechwyciło domknięcie — po nim jest to 1, a potem 3. Do następnej iteracji przechodzi wartość 1, którą `i++` w nagłówku zwiększa do 2; trzecia iteracja się nie wykona, bo po drugiej `i` osiąga 4. Domknięcia zwracają więc `1` i `3`.

W drugiej pętli `k` jest zadeklarowane przed pętlą, więc oba domknięcia współdzielą jedną zmienną, która na końcu ma wartość 2: oba zwracają `20`.

</details>

### Ćwiczenie 2: Licznik, który liczy za dużo (znajdź błąd)

Programista chciał policzyć, ile produktów jest drogich, i przy okazji przygotować ich nazwy wielkimi literami. Licznik pokazuje 6 zamiast 2. Dlaczego? Popraw kod tak, aby wypisał 2, nie zmieniając logiki filtrowania.

```dart
void main() {
  final ceny = {'chleb': 5, 'laptop': 4000, 'telefon': 2500};
  var drogie = 0;

  final nazwy = ceny.entries
      .where((e) {
        if (e.value > 1000) drogie++;
        return e.value > 1000;
      })
      .map((e) => e.key.toUpperCase());

  print(nazwy.toList());
  print(nazwy.length);
  print(nazwy.join(', '));
  print('drogich: $drogie');
}
// Oczekiwane wyjście:
// [LAPTOP, TELEFON]
// 2
// LAPTOP, TELEFON
// drogich: 6
```

<details><summary>Odpowiedź</summary>

`where` i `map` są leniwe: `nazwy` nie jest listą, tylko przepisem na obliczenie. Każde użycie (`toList`, `length`, `join`) przechodzi cały łańcuch od nowa i ponownie wykonuje efekt uboczny `drogie++` — 3 przejścia × 2 drogie produkty = 6. Jeśli przywykłeś do tego, że `map`/`filter` od razu zwracają gotową kolekcję, łatwo to przeoczyć.

Poprawka: materializuj wynik raz i nie licz w predykacie — licznik to po prostu długość listy.

```dart
void main() {
  final ceny = {'chleb': 5, 'laptop': 4000, 'telefon': 2500};

  final nazwy = ceny.entries
      .where((e) => e.value > 1000)
      .map((e) => e.key.toUpperCase())
      .toList(); // jedno przejście

  print(nazwy);
  print(nazwy.length);
  print(nazwy.join(', '));
  print('drogich: ${nazwy.length}');
}
// Oczekiwane wyjście:
// [LAPTOP, TELEFON]
// 2
// LAPTOP, TELEFON
// drogich: 2
```

</details>

### Ćwiczenie 3: Limit wywołań (przepisz idiomatycznie)

Funkcja `zLimitem` zwraca akcję, którą można wywołać najwyżej `max` razy. Kod działa, ale trzyma licznik w zmiennej globalnej (drugi limiter nadpisałby licznik pierwszego) i używa gołego typu `Function`, więc każde wywołanie jest dynamiczne. Przepisz go idiomatycznie: każdy limiter ma mieć własny stan, a typy funkcyjne mają być precyzyjne.

```dart
var pozostalo = 0; // stan wspólny dla wszystkich limiterów

Function zLimitem(int max, Function akcja) {
  pozostalo = max;
  return () {
    if (pozostalo == 0) return false;
    pozostalo--;
    akcja();
    return true;
  };
}

void main() {
  final f = zLimitem(2, () => print('akcja!'));
  for (var i = 0; i < 3; i++) {
    print(f());
  }
}
// Oczekiwane wyjście:
// akcja!
// true
// akcja!
// true
// false
```

<details><summary>Odpowiedź</summary>

Zmienna `pozostalo` przeniesiona do wnętrza `zLimitem` staje się zmienną przechwyconą przez domknięcie — każde wywołanie `zLimitem` tworzy własny licznik, który żyje tak długo jak zwrócona funkcja. Typy `bool Function()` i `void Function()` zamiast `Function` przywracają statyczne sprawdzanie: kompilator wie, że `f()` zwraca `bool`, i nie pozwoli przekazać jako akcji funkcji z parametrami.

```dart
bool Function() zLimitem(int max, void Function() akcja) {
  var pozostalo = max;
  return () {
    if (pozostalo == 0) return false;
    pozostalo--;
    akcja();
    return true;
  };
}

void main() {
  final f = zLimitem(2, () => print('akcja!'));
  for (var i = 0; i < 3; i++) {
    print(f());
  }
}
// Oczekiwane wyjście:
// akcja!
// true
// akcja!
// true
// false
```

</details>

### Ćwiczenie 4: Memoizacja rekurencji (zadanie)

Napisz funkcję `memoFib()`, która zwraca funkcję `int Function(int)` liczącą n-tą liczbę Fibonacciego z memoizacją **także wywołań rekurencyjnych**. Zwracana funkcja ma przechowywać cache między wywołaniami. Dodatkowo policz, ile razy naprawdę wykonano obliczenie (a nie odczyt z cache), i zwróć ten licznik razem z funkcją jako rekord `(int Function(int), int Function())` — druga funkcja zwraca bieżącą wartość licznika.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `fib(50)` | `12586269025`, obliczeń: `51` |
| następnie `fib(60)` | `1548008755920`, obliczeń: `61` |

Wskazówki:

1. Funkcja lokalna `int fib(int n)` wewnątrz `memoFib` widzi mapę `cache` i może wywołać samą siebie.
2. Nie używaj `putIfAbsent` z rekurencją w środku — modyfikacja mapy w trakcie `putIfAbsent` rzuca wyjątek. Sprawdź `cache[n]` i zapisz wynik po obliczeniu.
3. Rekord zwracasz jako `(fib, () => obliczenia)` i rozpakowujesz przez `var (fib, licznik) = memoFib();`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
(int Function(int), int Function()) memoFib() {
  final cache = <int, int>{};
  var obliczenia = 0;

  int fib(int n) {
    final zapamietane = cache[n];
    if (zapamietane != null) return zapamietane;
    obliczenia++;
    final wynik = n < 2 ? n : fib(n - 1) + fib(n - 2); // rekurencja przez cache
    cache[n] = wynik;
    return wynik;
  }

  return (fib, () => obliczenia);
}

void main() {
  var (fib, licznik) = memoFib();
  print('${fib(50)}, obliczeń: ${licznik()}');
  print('${fib(60)}, obliczeń: ${licznik()}');
}
// Oczekiwane wyjście:
// 12586269025, obliczeń: 51
// 1548008755920, obliczeń: 61
```

</details>

---

**Następny moduł:** [Generatory synchroniczne (sync*)](04-generators.md)
