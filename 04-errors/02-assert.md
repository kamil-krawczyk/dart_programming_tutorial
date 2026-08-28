---
id: "4.2"
title: "Asercje"
difficulty: "beginner"
section: "04-errors"
prerequisites:
  - "Wyjątki i obsługa błędów"
---

# 4.2 Asercje

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Wyjątki i obsługa błędów](01-exceptions.md)
- **Cele nauki:**
  1. Używać `assert` do sprawdzania wewnętrznych założeń kodu
  2. Wiedzieć, kiedy asercje działają (`--enable-asserts`, tryb debug Fluttera), a kiedy znikają z programu
  3. Odróżniać asercję od walidacji argumentów i danych wejściowych
  4. Unikać efektów ubocznych w asercjach

---

## W pigułce

- `assert(warunek, komunikat)` sprawdza wewnętrzne założenie kodu. To narzędzie deweloperskie, nie mechanizm walidacji.
- Jeśli przywykłeś do asercji, które działają domyślnie, uważaj: w Darcie `assert` jest **domyślnie wyłączony** przy `dart run` i w `dart compile exe`; włącza go flaga `--enable-asserts`. We Flutterze tryb debug (`flutter run`) ma asercje włączone, a tryb release — wyłączone.
- Wyłączona asercja nie jest nawet wyliczana — może zawierać kosztowne sprawdzenia, ale nie może mieć efektów ubocznych.
- Nieudana asercja rzuca `AssertionError`, czyli `Error` — sygnał błędu programisty (patrz [4.1](01-exceptions.md)). Nie łapie się go.
- Wszystko, co musi być sprawdzone zawsze (dane z zewnątrz, kontrakt publicznej funkcji), sprawdzasz przez `if` + `throw`.

| Środowisko | Asercje |
|------------|---------|
| `dart run plik.dart` | wyłączone |
| `dart run --enable-asserts plik.dart` | włączone |
| `dart compile exe plik.dart` | wyłączone (`dart compile exe --enable-asserts` je włącza) |
| `flutter run` (debug) | włączone |
| `flutter run --release` | wyłączone |

---

## Składnia

`assert(warunek)` albo `assert(warunek, komunikat)`. Gdy asercje są włączone, a warunek jest fałszywy, leci `AssertionError` z komunikatem. Gdy są wyłączone, **całe wyrażenie nie jest nawet wyliczane** — kosztuje zero.

```dart
double srednia(List<double> oceny) {
  assert(oceny.isNotEmpty, 'srednia() wymaga niepustej listy');
  return oceny.fold(0.0, (a, b) => a + b) / oceny.length;
}

void main() {
  print(srednia([4.5, 3.0, 5.0]).toStringAsFixed(2));

  // Sprawdzenie, czy asercje są włączone: przypisanie wewnątrz assert
  // wykona się tylko wtedy, gdy assert w ogóle jest wyliczany.
  var asercjeWlaczone = false;
  assert(asercjeWlaczone = true);
  print('asercje włączone: $asercjeWlaczone');

  print(srednia([]));
}
// Oczekiwane wyjście:
// 4.17
// asercje włączone: false
// NaN
```

Przy zwykłym `dart run` asercje są wyłączone, więc `srednia([])` po cichu zwraca `NaN` (`0.0 / 0`). Ten sam program uruchomiony z `dart run --enable-asserts` kończy się tak:

```text
4.17
asercje włączone: true
Unhandled exception:
'file:///.../srednia.dart': Failed assertion: line 2 pos 10: 'oceny.isNotEmpty': srednia() wymaga niepustej listy
```

Komunikat zawiera plik, linię i tekst warunku — dlatego zwykle wystarczy krótki opis „co jest nie tak”.

> **Pułapka:** łatwo potraktować `assert` jako „bezpiecznik”, który zatrzyma program przy złych danych. Nie jest nim: w wersji produkcyjnej asercja **nie istnieje**. Wszystko, co musi być sprawdzone zawsze, sprawdzaj przez `if` + `throw`.

---

## Asercja, walidacja czy wyjątek?

Trzy różne sytuacje i trzy różne narzędzia:

| Sytuacja | Przykład | Narzędzie |
|----------|----------|-----------|
| Dane z zewnątrz mogą być złe | tekst od użytkownika, plik, sieć | `Exception` (np. `FormatException`) albo `null`/`tryParse` |
| Wywołujący złamał kontrakt publicznej funkcji | ujemny rozmiar, indeks poza zakresem | `ArgumentError`, `RangeError.checkValueInInterval`, `RangeError.checkNotNegative` — działają zawsze |
| Twój własny kod wewnętrznie się „rozjechał” | wynik nie jest posortowany, licznik ujemny | `assert` — tani w produkcji, głośny w trakcie pracy |

```dart
/// Publiczna funkcja: kontrakt sprawdzamy ZAWSZE.
/// Wewnętrzny niezmiennik („wynik ma n elementów”) — asercją.
List<int> pierwszeParzyste(int n) {
  RangeError.checkNotNegative(n, 'n');
  final wynik = [for (var i = 0; i < n; i++) i * 2];
  assert(wynik.length == n, 'wewnętrzny błąd: ${wynik.length} != $n');
  return wynik;
}

void main() {
  print(pierwszeParzyste(4));

  // Złamany kontrakt to błąd programisty — tu tylko pokazujemy komunikat,
  // w prawdziwym kodzie poprawilibyśmy wywołanie.
  final n = int.parse('-1');
  if (n >= 0) {
    print(pierwszeParzyste(n));
  } else {
    print('n musi być nieujemne, dostałem $n');
  }
}
// Oczekiwane wyjście:
// [0, 2, 4, 6]
// n musi być nieujemne, dostałem -1
```

---

## Kod tylko na czas debugowania

Asercja może wywołać funkcję. Natychmiast wywołane domknięcie pozwala zmieścić w niej dłuższy, kosztowny test — np. sprawdzenie, czy lista jest posortowana (O(n)) przed wyszukiwaniem binarnym (O(log n)). W produkcji ten kod znika, więc nie płacisz za niego.

```dart
int szukajBinarnie(List<int> posortowana, int x) {
  assert(() {
    for (var i = 1; i < posortowana.length; i++) {
      if (posortowana[i - 1] > posortowana[i]) return false;
    }
    return true;
  }(), 'szukajBinarnie wymaga posortowanej listy');

  var lo = 0, hi = posortowana.length - 1;
  while (lo <= hi) {
    final mid = (lo + hi) ~/ 2;
    if (posortowana[mid] == x) return mid;
    if (posortowana[mid] < x) {
      lo = mid + 1;
    } else {
      hi = mid - 1;
    }
  }
  return -1;
}

void main() {
  print(szukajBinarnie([1, 3, 5, 7, 9], 7));
  print(szukajBinarnie([1, 3, 5, 7, 9], 4));
}
// Oczekiwane wyjście:
// 3
// -1
```

> **We Flutterze:** frameworki Fluttera intensywnie używają asercji — w konstruktorach widżetów (`assert` na liście inicjalizacyjnej, patrz moduł 5.1) i w kodzie układania ekranu. Dlatego w trybie debug zobaczysz czytelne komunikaty o błędnym użyciu widżetu, których w wersji release nie ma. Testuj aplikację w trybie debug, zanim zbudujesz release.

---

## Efekty uboczne w asercji

Skoro w produkcji wyrażenie w `assert` nie jest wyliczane, **nie wolno** umieszczać w nim nic, co zmienia stan programu. Program będzie działał inaczej z asercjami i bez nich — to klasyczny błąd, znany z wielu języków z asercjami. (Wyjątkiem jest celowy trik z przypisaniem flagi pokazany wyżej, który właśnie z tej różnicy korzysta.)

---

## Podsumowanie

- `assert(warunek, komunikat)` rzuca `AssertionError` (rodzina `Error`, czyli błąd programisty), ale tylko gdy asercje są włączone.
- `dart run` i `dart compile exe` domyślnie je wyłączają; `--enable-asserts` włącza; Flutter debug — włączone, release — wyłączone.
- Wyłączona asercja nie jest wyliczana — kosztuje zero i może zawierać drogie sprawdzenia.
- Dane z zewnątrz → `Exception`/`tryParse`; złamany kontrakt publicznej funkcji → `ArgumentError`/`RangeError.check...`; wewnętrzny niezmiennik → `assert`.
- Żadnych efektów ubocznych w asercji.

---

## Ćwiczenia

### Ćwiczenie 1: Dwa tryby (Przewidź wynik)

Co wypisze program przy `dart run`, a co przy `dart run --enable-asserts`?

```dart
int licznik = 0;

bool zalicz() {
  licznik++;
  return true;
}

void main() {
  assert(zalicz());
  assert(zalicz(), 'nie powinno się zdarzyć');
  print('licznik = $licznik');
}
```

<details><summary>Odpowiedź</summary>

- `dart run`: `licznik = 0` — wyłączone asercje nie wyliczają wyrażeń, więc `zalicz()` nie jest wołane ani razu.
- `dart run --enable-asserts`: `licznik = 2` — obie asercje się wykonują, obie przechodzą.

To dokładnie powód, dla którego w asercjach nie umieszcza się efektów ubocznych: wynik programu zależy od flagi uruchomienia.

</details>

### Ćwiczenie 2: Zniknięta walidacja (Znajdź błąd)

Programista chciał, żeby program zatrzymywał się, gdy użytkownik poda pustą nazwę. Na serwerze produkcyjnym (skompilowanym przez `dart compile exe`) puste nazwy jednak trafiają do bazy. Co jest nie tak? Popraw kod.

```dart
String normalizujNazwe(String nazwa) {
  assert(nazwa.trim().isNotEmpty, 'nazwa nie może być pusta');
  return nazwa.trim().toLowerCase();
}

void main() {
  print('"${normalizujNazwe('  Ala ')}"');
  print('"${normalizujNazwe('   ')}"');
}
// Oczekiwane wyjście:
// "ala"
// ""
```

<details><summary>Odpowiedź</summary>

`dart compile exe` (podobnie jak `dart run`) domyślnie wyłącza asercje, więc sprawdzenie nie istnieje. Nazwa pochodzi od użytkownika — to spodziewana porażka, więc potrzebny jest wyjątek z rodziny `Exception`, rzucany zawsze, i obsługa po stronie wywołującego:

```dart
String normalizujNazwe(String nazwa) {
  final t = nazwa.trim();
  if (t.isEmpty) {
    throw FormatException('nazwa nie może być pusta', nazwa);
  }
  return t.toLowerCase();
}

void main() {
  for (final wejscie in ['  Ala ', '   ']) {
    try {
      print('"${normalizujNazwe(wejscie)}"');
    } on FormatException catch (e) {
      print('odrzucono: ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// "ala"
// odrzucono: nazwa nie może być pusta
```

</details>

### Ćwiczenie 3: Bufor cykliczny na liście (Zadanie)

Bufor cykliczny o pojemności `n` przechowujesz jako `List<int?>` długości `n` oraz dwie liczby: `poczatek` (indeks najstarszego elementu) i `rozmiar`. Napisz funkcje:

- `int dodaj(List<int?> bufor, int poczatek, int rozmiar, int x)` — wstawia `x` za ostatnim elementem; jeśli bufor jest pełny, nadpisuje najstarszy i przesuwa początek. Zwraca nowy `poczatek`.
- `List<int> zawartosc(List<int?> bufor, int poczatek, int rozmiar)` — elementy od najstarszego.

Wymagania: publiczny kontrakt (`rozmiar` w zakresie `0..bufor.length`, `poczatek` w zakresie indeksów) sprawdź przez `RangeError.checkValueInInterval`, a wewnętrzny niezmiennik (w `zawartosc` każdy z `rozmiar` kolejnych slotów jest niepusty) — asercją.

| Operacje (pojemność 3) | `zawartosc` |
|------------------------|-------------|
| dodaj 1, 2 | `[1, 2]` |
| dodaj 1, 2, 3, 4 | `[2, 3, 4]` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
int dodaj(List<int?> bufor, int poczatek, int rozmiar, int x) {
  RangeError.checkValueInInterval(poczatek, 0, bufor.length - 1, 'poczatek');
  RangeError.checkValueInInterval(rozmiar, 0, bufor.length, 'rozmiar');
  bufor[(poczatek + rozmiar) % bufor.length] = x;
  // pełny bufor: nadpisaliśmy najstarszy, więc początek przesuwa się o 1
  return rozmiar == bufor.length ? (poczatek + 1) % bufor.length : poczatek;
}

List<int> zawartosc(List<int?> bufor, int poczatek, int rozmiar) {
  RangeError.checkValueInInterval(rozmiar, 0, bufor.length, 'rozmiar');
  final wynik = [
    for (var i = 0; i < rozmiar; i++) bufor[(poczatek + i) % bufor.length],
  ];
  assert(!wynik.contains(null), 'wewnętrzny błąd: pusty slot w zawartości');
  return wynik.nonNulls.toList();
}

void main() {
  final bufor = List<int?>.filled(3, null);
  var poczatek = 0, rozmiar = 0;
  for (final x in [1, 2, 3, 4]) {
    poczatek = dodaj(bufor, poczatek, rozmiar, x);
    if (rozmiar < bufor.length) rozmiar++;
    print('po dodaniu $x: ${zawartosc(bufor, poczatek, rozmiar)}');
  }
}
// Oczekiwane wyjście:
// po dodaniu 1: [1]
// po dodaniu 2: [1, 2]
// po dodaniu 3: [1, 2, 3]
// po dodaniu 4: [2, 3, 4]
```

Kontrakt sprawdzany przez `RangeError` działa zawsze, bo zły argument od wywołującego może się zdarzyć w każdym trybie. Asercja pilnuje rzeczy, która przy poprawnej implementacji **nie może** się zdarzyć — gdybyś pomylił arytmetykę modulo, zobaczysz to od razu w trybie `--enable-asserts`, a produkcja nie zapłaci za dodatkowy przebieg po liście. Bufor cykliczny jako klasę z prywatnym stanem napiszesz po module 5.1.

</details>

---

**Następny moduł:** [Klasy i konstruktory](../05-oop/01-classes-constructors.md)
