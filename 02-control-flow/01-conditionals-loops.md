---
id: "2.1"
title: "Instrukcje warunkowe i pętle"
difficulty: "beginner"
section: "02-control-flow"
prerequisites:
  - "Operatory"
  - "Kolekcje: List, Set, Map i Iterable"
---

# 2.1 Instrukcje warunkowe i pętle

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Operatory](../01-basics/02-operators.md), [Kolekcje: List, Set, Map i Iterable](../01-basics/05-collections.md)
- **Cele nauki:**
  1. Dobierać właściwą z czterech pętli Darta: `for`, `for-in`, `while`, `do-while`
  2. Iterować z indeksem, po mapach i po napisach — wiedząc, że `Map` i `String` nie są `Iterable`
  3. Rozumieć zasięg zmiennej pętli w domknięciach i brak instrukcji `if` z inicjalizacją
  4. Sterować pętlami przez `break`, `continue` i etykiety

---

## W pigułce

Składnia sterowania przepływem pochodzi w Dart z rodziny C: nawiasy wokół warunku są **obowiązkowe**, klamry formalnie opcjonalne (ale konwencja i lint wymagają ich w pętlach i wieloliniowych `if`).

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Warunek | `if (x > 0) { … } else if … else …` | Warunek musi być typu `bool` — brak „prawdziwości” liczb czy `null` |
| Zmienna widoczna tylko w `if` | `if (v case int x when x > 0) { … }` | Brak `if` z instrukcją inicjalizującą |
| Pętla z licznikiem | `for (var i = 0; i < n; i++) { … }` | Każda iteracja ma **własną** zmienną `i` (ważne dla domknięć) |
| Pętla po elementach | `for (final v in kolekcja) { … }` | `Map` i `String` nie są `Iterable` |
| Indeks + element | `for (final (i, v) in lista.indexed) { … }` | `indexed` daje rekordy |
| Po mapie | `for (final MapEntry(:key, :value) in m.entries) { … }` | Kolejność = kolejność wstawiania |
| Pętla warunkowa | `while (w) { … }`, `do { … } while (w);` | `do-while` wykona ciało co najmniej raz |
| Sterowanie | `break`, `continue`, etykiety | `goto` nie istnieje |

`switch` ma osobny moduł ([2.2](02-switch-patterns.md)), a operator warunkowy `?:` opisuje [1.2](../01-basics/02-operators.md).

---

## `if` / `else`

```dart
String ocenTemperature(int t) {
  if (t > 30) {
    return 'gorąco';
  } else if (t > 15) {
    return 'przyjemnie';
  } else {
    return 'zimno';
  }
}

void main() {
  print(ocenTemperature(32));
  print(ocenTemperature(20));
  if (ocenTemperature(5) == 'zimno') print('weź kurtkę'); // jedna linia — bez klamr OK
}
// Oczekiwane wyjście:
// gorąco
// przyjemnie
// weź kurtkę
```

Krótki `if` w jednej linii bez klamr jest akceptowany przez linty; jeśli instrukcja zajmuje więcej linii albo ma `else`, używaj klamr — chroni to przed klasycznym błędem „dopisałem drugą linię, a nie jest w bloku”.

### Brak `if` z inicjalizacją

Jeśli przywykłeś do deklarowania zmiennej w samym nagłówku `if` (tak, by żyła tylko w tej instrukcji), w Dart takiej składni nie ma. Masz dwie opcje: zadeklarować zmienną wcześniej (jej zasięg będzie szerszy) albo użyć **`if-case`** — dopasowania wzorca w warunku, które deklaruje zmienną widoczną tylko w gałęzi:

```dart
void main() {
  Map<String, Object?> dane = {'wiek': 20, 'imie': 'Ola'};

  // Wartość jest int i wynosi co najmniej 18 → zmienna wiek tylko w tej gałęzi
  if (dane['wiek'] case int wiek when wiek >= 18) {
    print('pełnoletni: $wiek');
  }

  // Wartość jest String (więc nie null) → zmienna email; inaczej gałąź else
  if (dane['email'] case String email) {
    print('email: $email');
  } else {
    print('brak adresu email');
  }
}
// Oczekiwane wyjście:
// pełnoletni: 20
// brak adresu email
```

`case int wiek` sprawdza, czy wartość jest typu `int`, i jeśli tak — wiąże ją ze zmienną `wiek`. `when` dodaje warunek. To tylko zapowiedź: wzorce w pełni omawiają moduły [2.2](02-switch-patterns.md) i [7.1](../07-records-patterns/01-records-patterns.md).

---

## Pętla `for`

Klasyczna pętla ma trzy części w nawiasach, oddzielone średnikami. Można w niej zadeklarować kilka zmiennych i wykonać kilka wyrażeń w kroku pętli (oddzielonych przecinkami):

```dart
void main() {
  var znaki = ['a', 'b', 'c', 'd', 'e'];
  for (var i = 0, j = znaki.length - 1; i < j; i++, j--) {
    final tmp = znaki[i];
    znaki[i] = znaki[j];
    znaki[j] = tmp;
  }
  print(znaki);
}
// Oczekiwane wyjście:
// [e, d, c, b, a]
```

### Zmienna pętli a domknięcia

W wielu językach domknięcie utworzone w pętli widzi jedną wspólną zmienną pętli — po zakończeniu pętli wszystkie domknięcia zwracają jej ostatnią wartość, co jest klasycznym błędem. W Dart każda iteracja pętli `for` ma **świeżą** zmienną, więc domknięcie zapamiętuje wartość z „swojej” iteracji.

```dart
void main() {
  var funkcje = <int Function()>[];
  for (var i = 0; i < 3; i++) {
    funkcje.add(() => i); // każde domknięcie widzi inne i
  }
  for (final f in funkcje) {
    print(f());
  }
}
// Oczekiwane wyjście:
// 0
// 1
// 2
```

(Typ `int Function()` oznacza „funkcję bez argumentów zwracającą `int`” Więcej w [3.2](../03-functions/02-lambdas-typedef.md).)

### Powtórz N razy

Dart nie ma skróconej pętli „powtórz N razy” ani pętli po zakresie liczb. Używasz klasycznej pętli, a jeśli potrzebujesz listy wyników — `List.generate`:

```dart
void main() {
  var kwadraty = List.generate(5, (i) => i * i);
  print(kwadraty);
  for (var i = 0; i < 3; i++) {
    print('próba ${i + 1}');
  }
}
// Oczekiwane wyjście:
// [0, 1, 4, 9, 16]
// próba 1
// próba 2
// próba 3
```

---

## Pętla `for-in`

`for (final x in kolekcja)` przechodzi po elementach dowolnego `Iterable` — list, zbiorów, `map.keys`, `map.values`, `map.entries`, wyników `where`/`map` ([1.5](../01-basics/05-collections.md)). Konwencja: `final`, jeśli nie zmieniasz zmiennej w ciele pętli.

### Z indeksem

Gdy potrzebujesz indeksu i wartości, masz trzy możliwości:

```dart
void main() {
  var jezyki = ['Dart', 'Rust', 'Swift'];

  for (final (i, jezyk) in jezyki.indexed) {
    print('$i: $jezyk'); // indeks i element naraz
  }

  for (var i = 0; i < jezyki.length; i++) {
    print('${i + 1}. ${jezyki[i]}'); // klasycznie, gdy indeks jest kluczowy
  }

  for (final jezyk in jezyki) {
    print(jezyk.toUpperCase()); // gdy indeks niepotrzebny
  }
}
// Oczekiwane wyjście:
// 0: Dart
// 1: Rust
// 2: Swift
// 1. Dart
// 2. Rust
// 3. Swift
// DART
// RUST
// SWIFT
```

`indexed` zwraca pary `(indeks, wartość)` jako rekordy, a `final (i, jezyk)` je rozpakowuje (szczegóły w [7.1](../07-records-patterns/01-records-patterns.md)).

### Po mapie

**Mapa nie jest `Iterable`** — nie przejdziesz po niej bezpośrednio pętlą `for-in`:

```dart
// ❌ BŁĄD KOMPILACJI — pętla for-in bezpośrednio po mapie
void main() {
  var ceny = {'chleb': 5, 'mleko': 4};
  for (final wpis in ceny) {
    print(wpis);
  }
  // error: The type 'Map<String, int>' used in the 'for' loop must implement 'Iterable'.
}
```

```dart
// ✅ POPRAWNIE — iteracja po entries, keys lub values
void main() {
  var ceny = {'chleb': 5, 'mleko': 4};

  for (final MapEntry(:key, :value) in ceny.entries) {
    print('$key: $value'); // klucz i wartość naraz
  }

  var suma = 0;
  for (final cena in ceny.values) {
    suma += cena;
  }
  print('razem: $suma');
}
// Oczekiwane wyjście:
// chleb: 5
// mleko: 4
// razem: 9
```

`MapEntry(:key, :value)` to wzorzec obiektu, który wyciąga pola `key` i `value` do zmiennych o tych samych nazwach ([7.1](../07-records-patterns/01-records-patterns.md)). Prostsza wersja bez wzorców: `for (final wpis in ceny.entries) { print(wpis.key); }`.

Kolejność iteracji jest kolejnością wstawiania — powtarzalna przy każdym uruchomieniu.

### Po napisie

`String` też nie jest `Iterable`. Po punktach kodowych napisu iterujesz przez `for (final r in s.runes)` — dokładnie omawia to [1.4](../01-basics/04-strings.md#iterowanie-po-napisie).

> **Pułapka:** wewnątrz `for-in` nie dodawaj ani nie usuwaj elementów kolekcji, po której iterujesz — dostaniesz `ConcurrentModificationError`, także przy usuwaniu kluczy z mapy. Zamiast tego użyj `removeWhere` albo zbierz zmiany i wykonaj je po pętli ([1.5](../01-basics/05-collections.md#modyfikacja-podczas-iteracji)).

---

## Pętle `while` i `do-while`

`while (warunek)` sprawdza warunek przed każdym wykonaniem ciała. Pętla nieskończona to `while (true)`, przerywana przez `break` lub `return`.

```dart
void main() {
  var n = 27;
  var kroki = 0;
  while (n != 1) {
    n = n.isEven ? n ~/ 2 : 3 * n + 1; // ciąg Collatza
    kroki++;
  }
  print('kroki: $kroki');
}
// Oczekiwane wyjście:
// kroki: 111
```

`do { … } while (warunek);` sprawdza warunek **po** wykonaniu ciała, więc wykona je co najmniej raz — bez sztuczki z `while (true)` i `break` na końcu ciała.

```dart
void main() {
  var x = 10;
  while (x < 5) {
    print('while: nigdy');
  }
  do {
    print('do-while: raz, x=$x');
  } while (x < 5);
}
// Oczekiwane wyjście:
// do-while: raz, x=10
```

`do-while` przydaje się, gdy warunek zależy od wyniku pierwszego wykonania — np. „generuj, dopóki wynik jest niepoprawny”.

---

## `break`, `continue` i etykiety

`break` kończy najbliższą pętlę, `continue` przechodzi do następnej iteracji, a etykieta pozwala wskazać pętlę zewnętrzną.

```dart
void main() {
  var macierz = [
    [1, 2, 3],
    [4, -5, 6],
    [7, 8, 9],
  ];

  szukaj:
  for (final (w, wiersz) in macierz.indexed) {
    for (final (k, wartosc) in wiersz.indexed) {
      if (wartosc < 0) {
        print('ujemna wartość w ($w, $k)');
        break szukaj; // wyjście z obu pętli
      }
    }
  }

  wiersze:
  for (final wiersz in macierz) {
    for (final wartosc in wiersz) {
      if (wartosc.isEven) {
        print('pierwsza parzysta w wierszu: $wartosc');
        continue wiersze; // następny wiersz
      }
    }
  }
}
// Oczekiwane wyjście:
// ujemna wartość w (1, 1)
// pierwsza parzysta w wierszu: 2
// pierwsza parzysta w wierszu: 4
// pierwsza parzysta w wierszu: 8
```

Instrukcji `goto` w Dart nie ma. Często czytelniejszą alternatywą dla `break` z etykietą jest wydzielenie pętli do funkcji i `return`.

---

## Podsumowanie

- Warunki wymagają nawiasów i muszą być typu `bool`; klamry stosuj zawsze poza jednoliniowym `if`.
- Nie ma `if` z inicjalizacją: deklaruj zmienną przed `if` albo użyj `if (x case T v)` — zmienna żyje tylko w gałęzi.
- Cztery pętle: `for`, `for-in`, `while`, `do-while` (ta ostatnia wykonuje ciało co najmniej raz).
- Indeks + element: `for (final (i, v) in s.indexed)`; po mapie → `m.entries`; po napisie → `s.runes`. `Map` i `String` nie są `Iterable`.
- Każda iteracja `for` ma własną zmienną — domknięcia zapamiętują wartość ze swojej iteracji.
- Nie modyfikuj struktury kolekcji w `for-in`; `break`/`continue` działają też z etykietami, `goto` nie istnieje.

---

## Ćwiczenia

### Ćwiczenie 1: Domknięcia i etykiety (przewidź wynik)

```dart
void main() {
  var f = <int Function()>[];
  var licznik = 0;
  for (var i = 0; i < 3; i++) {
    f.add(() => i * 10 + licznik);
  }
  licznik = 1;
  print([for (final g in f) g()]);

  var wynik = <String>[];
  zew:
  for (var a = 1; a <= 3; a++) {
    for (var b = 1; b <= 3; b++) {
      if (b > a) continue zew;
      wynik.add('$a$b');
    }
  }
  print(wynik);
}
```

<details><summary>Odpowiedź</summary>

```
[1, 11, 21]
[11, 21, 22, 31, 32, 33]
```

Każde domknięcie ma własne `i` (0, 1, 2), ale `licznik` to **jedna** zmienna spoza pętli — domknięcie widzi jej bieżącą wartość w chwili wywołania, czyli 1. W drugiej części `continue zew` przerywa wewnętrzną pętlę, gdy `b > a`, więc zostają pary z `b <= a`.

</details>

### Ćwiczenie 2: Pętla po mapie i napisie (znajdź błąd)

Ten fragment — typowy nawyk z języków, w których po mapie i napisie iteruje się bezpośrednio — nie kompiluje się w dwóch miejscach. Popraw go tak, by wypisał pary klucz–wartość z mapy, a potem kolejne znaki napisu.

```dart
// ❌ BŁĄD KOMPILACJI — for-in bezpośrednio po Map i String
void main() {
  var oceny = {'Ola': 5, 'Jan': 4};
  for (final wpis in oceny) {
    print(wpis);
  }
  // error: The type 'Map<String, int>' used in the 'for' loop must implement 'Iterable'.
  for (final znak in 'ok') {
    print(znak);
  }
  // error: The type 'String' used in the 'for' loop must implement 'Iterable'.
}
```

<details><summary>Odpowiedź</summary>

Ani `Map`, ani `String` nie są `Iterable`. Po mapie iterujesz przez `entries` (albo `keys`/`values`), po napisie przez `runes` (punkty kodowe).

```dart
void main() {
  var oceny = {'Ola': 5, 'Jan': 4};
  for (final MapEntry(:key, :value) in oceny.entries) {
    print('$key $value');
  }
  for (final r in 'ok'.runes) {
    print(String.fromCharCode(r));
  }
}
// Oczekiwane wyjście:
// Ola 5
// Jan 4
// o
// k
```

</details>

### Ćwiczenie 3: Szukanie pary (przepisz idiomatycznie)

Poniższy kod szuka dwóch liczb o zadanej sumie. Działa, ale miesza wyszukiwanie z wypisywaniem i potrzebuje flagi `znaleziono` oraz `break` z etykietą.

```dart
void main() {
  var liczby = [3, 9, 14, 5, 11];
  var cel = 16;
  var znaleziono = false;
  zewnetrzna:
  for (var i = 0; i < liczby.length; i++) {
    for (var j = i + 1; j < liczby.length; j++) {
      if (liczby[i] + liczby[j] == cel) {
        print('${liczby[i]} + ${liczby[j]} = $cel');
        znaleziono = true;
        break zewnetrzna;
      }
    }
  }
  if (!znaleziono) {
    print('brak pary');
  }
}
// Oczekiwane wyjście:
// 5 + 11 = 16
```

Przepisz go bez flagi i bez etykiety: wydziel wyszukiwanie do funkcji, a wypisywanie zostaw w `main`. Sprawdź wynik dla `[3, 9, 14, 5, 11]` i `[1, 2]`.

<details><summary>Rozwiązanie referencyjne</summary>

Wyszukiwanie trafia do funkcji, która zwraca rekord albo `null` — `return` zastępuje zarówno `break` z etykietą, jak i flagę `znaleziono`.

```dart
(int, int)? znajdzPare(List<int> liczby, int cel) {
  for (var i = 0; i < liczby.length; i++) {
    for (var j = i + 1; j < liczby.length; j++) {
      if (liczby[i] + liczby[j] == cel) {
        return (liczby[i], liczby[j]);
      }
    }
  }
  return null;
}

void main() {
  const cel = 16;
  for (final liczby in [
    [3, 9, 14, 5, 11],
    [1, 2],
  ]) {
    if (znajdzPare(liczby, cel) case (final a, final b)) {
      print('$a + $b = $cel');
    } else {
      print('brak pary');
    }
  }
}
// Oczekiwane wyjście:
// 5 + 11 = 16
// brak pary
```

Typ `(int, int)?` to „rekord dwóch liczb albo null” — nie trzeba osobnej flagi „znaleziono”. Rekordy omawia [7.1](../07-records-patterns/01-records-patterns.md).

</details>

### Ćwiczenie 4: Suma do przekroczenia limitu (zadanie)

Sumuj kolejne liczby naturalne 1, 2, 3, … aż suma **przekroczy** podany limit (stanie się od niego ściśle większa). Wypisz ostatnią dodaną liczbę i sumę. Użyj `do-while`. Następnie odpowiedz: dlaczego `do-while`, a nie `while`, jest tu naturalny?

| Limit | Wynik |
|-------|-------|
| `20` | `ostatnia: 6, suma: 21` |
| `10` | `ostatnia: 5, suma: 15` |
| `0` | `ostatnia: 1, suma: 1` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
void podsumuj(int limit) {
  var suma = 0;
  var n = 0;
  do {
    n++;
    suma += n;
  } while (suma <= limit);
  print('ostatnia: $n, suma: $suma');
}

void main() {
  for (final limit in [20, 10, 0]) {
    podsumuj(limit);
  }
}
// Oczekiwane wyjście:
// ostatnia: 6, suma: 21
// ostatnia: 5, suma: 15
// ostatnia: 1, suma: 1
```

Warunek „przekroczy” to `suma > limit`, więc pętla trwa, dopóki `suma <= limit` — dla limitu 10 suma 10 jeszcze go nie przekracza i dodajemy 5. Co najmniej jedną liczbę trzeba dodać zawsze (nawet dla limitu 0 wynik to 1), więc sprawdzenie po wykonaniu ciała opisuje zadanie wprost.

</details>

### Ćwiczenie 5: Zgadywanie metodą bisekcji (zadanie)

Program „myśli” o liczbie z przedziału 1–100. Napisz funkcję `int zgadnij(int szukana)`, która odgaduje ją metodą bisekcji (wyszukiwania binarnego): w każdej próbie wybiera środek bieżącego przedziału i — w zależności od tego, czy szukana liczba jest większa czy mniejsza — zawęża przedział. Funkcja zwraca liczbę prób. Wypisz liczbę prób dla 50, 1, 100 i 37 oraz największą liczbę prób dla wszystkich liczb 1–100.

Oczekiwane wyjście:

```
50: 1 prób
1: 6 prób
100: 7 prób
37: 3 prób
maksymalnie: 7 prób
```

Wskazówki:

1. Pętla `while` z przedziałem `[od, do]`; środek to `(od + do) ~/ 2`.
2. Po trafieniu zakończ funkcję przez `return`.
3. Dlaczego maksimum to 7? Pomyśl o `2^7`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
int zgadnij(int szukana) {
  var od = 1;
  var doo = 100; // `do` to słowo kluczowe
  var proby = 0;
  while (od <= doo) {
    proby++;
    final srodek = (od + doo) ~/ 2;
    if (srodek == szukana) {
      return proby;
    } else if (srodek < szukana) {
      od = srodek + 1;
    } else {
      doo = srodek - 1;
    }
  }
  return -1; // nieosiągalne dla liczb z przedziału
}

void main() {
  for (final x in [50, 1, 100, 37]) {
    print('$x: ${zgadnij(x)} prób');
  }
  var maks = 0;
  for (var x = 1; x <= 100; x++) {
    final p = zgadnij(x);
    if (p > maks) {
      maks = p;
    }
  }
  print('maksymalnie: $maks prób');
}
// Oczekiwane wyjście:
// 50: 1 prób
// 1: 6 prób
// 100: 7 prób
// 37: 3 prób
// maksymalnie: 7 prób
```

Każda próba co najmniej połowi przedział, a `2^7 = 128 ≥ 100`, więc 7 prób zawsze wystarcza (`2^6 = 64` już nie).

</details>

---

**Następny moduł:** [Switch i dopasowywanie wzorców](02-switch-patterns.md)
