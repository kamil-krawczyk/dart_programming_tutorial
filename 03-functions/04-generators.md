---
id: "3.4"
title: "Generatory synchroniczne (sync*)"
difficulty: "intermediate"
section: "03-functions"
prerequisites:
  - "Domknięcia i funkcje wyższego rzędu"
  - "Kolekcje: List, Set, Map i Iterable"
---

# 3.4 Generatory synchroniczne (sync*)

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Domknięcia i funkcje wyższego rzędu](03-closures-hof.md), [Kolekcje: List, Set, Map i Iterable](../01-basics/05-collections.md)
- **Cele nauki:**
  1. Pisać generatory `sync*` z `yield` i `yield*` i rozumieć, kiedy wykonuje się ich kod
  2. Rozumieć model „pull”: kto steruje iteracją i co z tego wynika, gdy konsument przerwie pętlę
  3. Rozpoznawać dwie pułapki: ponowne wykonanie przy każdej iteracji i brak sprzątania przy przerwaniu
  4. Wybierać między generatorem, metodami `Iterable` a zwykłą listą

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| `sync*` + `yield` | funkcja zwraca leniwy `Iterable<T>` | wywołanie nie wykonuje ani jednej linii ciała |
| sterowanie | **pull**: konsument woła `moveNext()`, generator wznawia się do następnego `yield` | generator nie dowiaduje się, że konsument przestał czytać |
| przerwanie (`break`, `take`, `first`) | generator zostaje porzucony w miejscu `yield` | **`finally` się nie wykona** — nie trzymaj w nim zasobów |
| ponowna iteracja | ciało generatora wykonuje się od nowa | także `length`, `first`, `isEmpty`, `print` |
| `yield*` | oddaje wszystkie elementy innego `Iterable` | wygodne do rekurencji i składania generatorów |
| typ wyniku | `Iterable<int>` — od razu ma `map`, `where`, `take`... | nie może to być `List<T>` |

Asynchroniczny odpowiednik (`async*`, generator produkujący strumień zdarzeń) omawia moduł 8.2.

---

## Problem: sekwencja bez listy

Chcesz przetwarzać kolejne liczby Fibonacciego, wiersze pliku albo węzły drzewa — ale nie chcesz budować całej listy w pamięci, a czasem sekwencja jest nieskończona.

W Dart oznaczasz funkcję modyfikatorem `sync*`, deklarujesz typ zwracany `Iterable<T>` i emitujesz wartości instrukcją `yield`:

```dart
Iterable<int> fibonacci() sync* {
  var (a, b) = (0, 1);
  while (true) {
    yield a; // oddaj wartość i zatrzymaj się do następnego żądania
    (a, b) = (b, a + b);
  }
}

void main() {
  print(fibonacci().take(10).toList());
  print(fibonacci().where((n) => n.isEven).take(5).toList());
  for (final f in fibonacci()) {
    if (f > 50) break;
    print(f);
  }
}
// Oczekiwane wyjście:
// [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
// [0, 2, 8, 34, 144]
// 0
// 1
// 1
// 2
// 3
// 5
// 8
// 13
// 21
// 34
```

Pętla `while (true)` nie zawiesza programu, bo generator wykonuje się tylko wtedy, gdy ktoś prosi o kolejny element. Generator nie musi też sprawdzać, czy konsument wciąż czyta — gdy ten przestanie, generator po prostu nie zostanie wznowiony.

Linia `var (a, b) = (0, 1);` używa rekordu z modułu 3.1; `(a, b) = (b, a + b)` przypisuje obie zmienne naraz, bez zmiennej tymczasowej.

---

## Kiedy wykonuje się kod generatora?

Wywołanie funkcji `sync*` **nie wykonuje** ani jednej linii jej ciała. Zwraca obiekt `Iterable`, a ciało rusza dopiero przy iteracji i zatrzymuje się na każdym `yield`. Najlepiej widać to, gdy generator i konsument piszą na zmianę:

```dart
Iterable<int> liczby() sync* {
  print('  generator: start');
  for (var i = 1; i <= 3; i++) {
    print('  generator: oddaję $i');
    yield i;
  }
  print('  generator: koniec');
}

void main() {
  final it = liczby();
  print('wywołano liczby()');
  for (final n in it) {
    print('konsument: dostałem $n');
  }
}
// Oczekiwane wyjście:
// wywołano liczby()
//   generator: start
//   generator: oddaję 1
// konsument: dostałem 1
//   generator: oddaję 2
// konsument: dostałem 2
//   generator: oddaję 3
// konsument: dostałem 3
//   generator: koniec
```

To jest model **pull**: konsument „ciągnie” kolejne elementy. Pętla `for-in` robi pod spodem dokładnie to, co poniżej — pobiera iterator i woła `moveNext()`:

```dart
Iterable<String> kolory() sync* {
  yield 'czerwony';
  yield 'zielony';
  yield 'niebieski';
}

void main() {
  final iterator = kolory().iterator;
  while (iterator.moveNext()) {
    print(iterator.current);
  }
}
// Oczekiwane wyjście:
// czerwony
// zielony
// niebieski
```

Ręczne `moveNext()` przydaje się, gdy czytasz dwie sekwencje naraz (np. scalanie posortowanych ciągów). Każdy `Iterable` daje taki iterator od ręki — bez dodatkowych narzędzi.

---

## Pułapka 1: każda iteracja wykonuje generator od nowa

`Iterable` zwrócony przez `sync*` nie zapamiętuje wyników. Każde przejście — `for-in`, `toList()`, `length`, `first`, a nawet `print()` (bo `toString()` iteruje) — uruchamia ciało generatora **od początku**:

```dart
Iterable<int> kosztowne() sync* {
  print('  [obliczam od początku]');
  yield 1;
  yield 2;
  yield 3;
}

void main() {
  final seq = kosztowne();
  print(seq); // toString() iteruje!
  print(seq.length); // drugie przejście
  print(seq.last); // trzecie przejście

  final lista = seq.toList(); // jedno przejście, wynik zapamiętany
  print('${lista.length} ${lista.last}');
}
// Oczekiwane wyjście:
//   [obliczam od początku]
// (1, 2, 3)
//   [obliczam od początku]
// 3
//   [obliczam od początku]
// 3
//   [obliczam od początku]
// 3 3
```

Łatwo to przeoczyć, bo `Iterable` wygląda jak kolekcja: ma `length`, `first`, `isEmpty`. Każda z tych właściwości może uruchomić cały generator. Jeśli generator jest kosztowny albo ma efekty uboczne (odczyt, logowanie, licznik), a wynik używasz więcej niż raz — zrób z niego listę `toList()`.

---

## Pułapka 2: przerwanie nie uruchamia `finally`

Blok `try { ... } finally { ... }` służy do sprzątania — kod w `finally` wykonuje się przy wyjściu z bloku (szczegóły w module 4.1). W generatorze `sync*` jest jednak wyjątek: gdy konsument **przestanie iterować** (`break`, `take`, `first`, `any`...), generator zostaje porzucony w miejscu ostatniego `yield` i jego `finally` **nigdy się nie wykona**. Dart nie ma mechanizmu powiadamiania generatora o przerwaniu — po prostu nikt już nie zawoła `moveNext()`.

```dart
Iterable<int> zSprzataniem() sync* {
  print('  otwieram zasób');
  try {
    for (var i = 0; i < 5; i++) {
      yield i;
    }
  } finally {
    print('  zamykam zasób'); // tylko gdy generator dojdzie do końca
  }
}

void main() {
  print('pełna iteracja:');
  print(zSprzataniem().toList());

  print('przerwana iteracja:');
  print(zSprzataniem().take(2).toList());
  print('koniec programu');
}
// Oczekiwane wyjście:
// pełna iteracja:
//   otwieram zasób
//   zamykam zasób
// [0, 1, 2, 3, 4]
// przerwana iteracja:
//   otwieram zasób
// [0, 1]
// koniec programu
```

Wniosek: nie otwieraj w generatorze `sync*` zasobów wymagających zamknięcia (plików, połączeń). Otwórz zasób na zewnątrz, w kodzie konsumenta, i tam go zamknij. Strumienie `async*` (moduł 8.2) zachowują się inaczej — tam anulowanie subskrypcji uruchamia `finally`.

---

## `yield*` — delegowanie

`yield*` oddaje po kolei wszystkie elementy innego `Iterable` — to skrót od `for (final x in inny) yield x;`. Pozwala składać generatory i pisać generatory rekurencyjne:

```dart
Iterable<int> zakres(int od, int doWlacznie) sync* {
  for (var i = od; i <= doWlacznie; i++) {
    yield i;
  }
}

// Spłaszcza dowolnie zagnieżdżone listy liczb
Iterable<int> splaszcz(List<Object> elementy) sync* {
  for (final e in elementy) {
    if (e is int) {
      yield e;
    } else if (e is List<Object>) {
      yield* splaszcz(e); // rekurencja: oddaj wszystko z podlisty
    }
  }
}

void main() {
  Iterable<int> polaczone() sync* {
    yield* zakres(1, 3);
    yield 100;
    yield* [7, 8]; // każdy Iterable, także lista
  }

  print(polaczone().toList());
  print(
    splaszcz([
      1,
      [
        2,
        [3],
      ],
      <Object>[],
      4,
    ]).toList(),
  );
}
// Oczekiwane wyjście:
// [1, 2, 3, 100, 7, 8]
// [1, 2, 3, 4]
```

Generator może być też funkcją lokalną, jak `polaczone` powyżej.

### Zasady składni

- Typ zwracany musi być `Iterable<T>` (albo jego nadtypem). Nie może to być `List<T>`.
- `return;` kończy generator. `return wartosc;` jest błędem — wartości oddaje się tylko przez `yield`.
- Ciało generatora nie może być strzałkowe (`=>`).

```dart
// ❌ BŁĄD KOMPILACJI — return z wartością w generatorze
Iterable<int> zle() sync* {
  yield 1;
  return 5;
  // Can't return a value from a generator function that uses the 'async*' or 'sync*' modifier.
}

void main() {}
```

---

## Generator, metody `Iterable` czy lista?

Leniwość nie wymaga generatora. Metody `Iterable` (`map`, `where`, `take`, `skip`, `expand`, `takeWhile`) też są leniwe (moduł 1.5), a `Iterable.generate` tworzy leniwą sekwencję z funkcji indeksu. Porównaj trzy sposoby na „pierwsze 5 kwadratów liczb podzielnych przez 3”:

```dart
// 1. Generator — pełna kontrola nad stanem i logiką
Iterable<int> kwadratyPodzielnychPrzez3() sync* {
  for (var i = 0; ; i++) {
    if (i % 3 == 0) yield i * i;
  }
}

void main() {
  print(kwadratyPodzielnychPrzez3().take(5).toList());

  // 2. Łańcuch leniwych metod — bez generatora, też nic zbędnego się nie liczy
  final leniwie = Iterable<int>.generate(1000000)
      .where((i) => i % 3 == 0)
      .map((i) => i * i)
      .take(5);
  print(leniwie.toList());

  // 3. Lista — wszystko liczone od razu (tu: milion elementów, potem filtr)
  final wszystkie = List<int>.generate(1000000, (i) => i); // milion od razu
  final gorliwie = wszystkie.where((i) => i % 3 == 0).map((i) => i * i);
  print(gorliwie.take(5).toList());
}
// Oczekiwane wyjście:
// [0, 9, 36, 81, 144]
// [0, 9, 36, 81, 144]
// [0, 9, 36, 81, 144]
```

Wersje 1 i 2 obliczają tylko 13 elementów źródła. Wersja 3 najpierw alokuje listę miliona liczb — dopiero potem leniwe `where`/`map`/`take` biorą z niej, co trzeba.

Kiedy co wybrać:

- **Łańcuch metod `Iterable`** — gdy przekształcenie da się wyrazić jako filtr/mapę/przycięcie istniejącej sekwencji. Najkrótszy kod.
- **Generator `sync*`** — gdy logika ma stan między elementami (Fibonacci, okna przesuwne), rekurencję (drzewa) albo nieregularny przepływ sterowania (różne `yield` w różnych gałęziach).
- **Lista** — gdy wynik jest mały, używasz go wielokrotnie albo potrzebujesz dostępu po indeksie.

> **We Flutterze:** generatory `sync*` pojawiają się rzadko, ale wygodnie budują listy dzieci widżetu (`children: [...budujWiersze()]`). Częściej zobaczysz ich asynchronicznego kuzyna `async*` — w strumieniach stanu (moduł 8.2).

---

## Podsumowanie

1. Funkcja `sync*` zwraca `Iterable<T>`; wartości oddaje przez `yield`, a całe sekwencje przez `yield*`.
2. Wywołanie generatora niczego nie wykonuje; ciało rusza przy iteracji i zatrzymuje się na każdym `yield` (model pull: tempo wyznacza konsument).
3. Każda iteracja — także `length`, `first`, `print` — wykonuje generator od początku. Wynik używany wielokrotnie zamień w listę.
4. Gdy konsument przerwie iterację, generator zostaje porzucony i `finally` się nie wykona — nie trzymaj w `sync*` zasobów do zamknięcia.
5. `return;` kończy generator, `return wartosc;` jest błędem; ciało nie może być strzałkowe.
6. Leniwość dają też metody `Iterable`; generator wybieraj, gdy potrzebujesz stanu, rekurencji lub złożonego sterowania.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność wydruków (przewidź wynik)

```dart
Iterable<String> litery() sync* {
  print('A');
  yield 'x';
  print('B');
  yield 'y';
  print('C');
}

void main() {
  final seq = litery();
  print('1');
  print(seq.first);
  print('2');
  print(seq.isEmpty);
  print('3');
}
// Oczekiwane wyjście:
// 1
// A
// x
// 2
// A
// false
// 3
```

<details><summary>Odpowiedź</summary>

Utworzenie `seq` niczego nie wypisuje. `first` uruchamia generator od początku (`A`) i zatrzymuje się po pierwszym `yield` — `B` się nie pojawia. `isEmpty` to kolejna iteracja od nowa: znowu `A`, a po pierwszym elemencie wiadomo, że sekwencja nie jest pusta. Linia `C` nie wykona się nigdy, bo nikt nie przeszedł sekwencji do końca.

</details>

### Ćwiczenie 2: Logi, które się nie zamykają (znajdź błąd)

Programista napisał generator, który „otwiera” plik, oddaje wiersze, a po zakończeniu „zamyka” plik w `finally` — z nawykiem z języków, w których przerwana iteracja zawsze uruchamia sprzątanie. W teście przegląda tylko pierwsze dwa wiersze. Licznik otwartych plików powinien wrócić do zera, ale nie wraca. Dlaczego? Popraw kod tak, by po każdym użyciu licznik wynosił 0.

```dart
var otwarte = 0;

Iterable<String> wiersze(List<String> plik) sync* {
  otwarte++; // "otwórz plik"
  try {
    for (final w in plik) {
      yield w;
    }
  } finally {
    otwarte--; // "zamknij plik"
  }
}

void main() {
  final plik = ['nagłówek', 'wiersz 1', 'wiersz 2', 'wiersz 3'];
  print(wiersze(plik).take(2).toList());
  print('otwarte pliki: $otwarte');
}
// Oczekiwane wyjście:
// [nagłówek, wiersz 1]
// otwarte pliki: 1
```

<details><summary>Odpowiedź</summary>

`take(2)` przestaje iterować po dwóch elementach. Generator `sync*` zostaje porzucony na `yield` i jego `finally` nigdy się nie wykona. Zasób musi otwierać i zamykać konsument, a generator ma tylko przetwarzać dane:

```dart
var otwarte = 0;

// Generator nie zarządza zasobem — tylko przetwarza wiersze
Iterable<String> niepuste(List<String> wiersze) sync* {
  for (final w in wiersze) {
    if (w.isNotEmpty) yield w;
  }
}

List<String> czytajPoczatek(List<String> plik, int ile) {
  otwarte++; // otwórz
  try {
    return niepuste(plik).take(ile).toList();
  } finally {
    otwarte--; // zamknij — wykona się zawsze
  }
}

void main() {
  final plik = ['nagłówek', '', 'wiersz 1', 'wiersz 2'];
  print(czytajPoczatek(plik, 2));
  print('otwarte pliki: $otwarte');
}
// Oczekiwane wyjście:
// [nagłówek, wiersz 1]
// otwarte pliki: 0
```

</details>

### Ćwiczenie 3: Sekwencja z callbackiem (przepisz idiomatycznie)

Poniższy kod realizuje nieskończoną sekwencję w stylu „push”: sekwencja sama wywołuje callback `oddaj`, a ten zwraca `false`, gdy chce przerwać. Działa i jest leniwy, ale każdy etap musi ręcznie przekazywać sygnał przerwania, a wynik nie jest `Iterable` — nie ma `where`, `take` ani `for-in`. Przepisz go idiomatycznie na generatory `sync*`. Zachowaj leniwość: `parzyste(naturalne())` nie może budować listy.

```dart
typedef Sekwencja = void Function(bool Function(int) oddaj);

void naturalne(bool Function(int) oddaj) {
  for (var i = 1; ; i++) {
    if (!oddaj(i)) return;
  }
}

// Nieparzyste przepuszcza dalej (true), parzyste oddaje konsumentowi
Sekwencja parzyste(Sekwencja seq) =>
    (oddaj) => seq((v) => v.isOdd || oddaj(v));

void main() {
  parzyste(naturalne)((v) {
    if (v > 8) return false;
    print(v);
    return true;
  });
}
// Oczekiwane wyjście:
// 2
// 4
// 6
// 8
```

<details><summary>Odpowiedź</summary>

Znikają wszystkie sprawdzenia wyniku callbacku — generator `sync*` nie musi reagować na przerwanie, po prostu nie zostanie wznowiony. Konsument pisze zwykłą pętlę `for-in` z `break`, a wynik ma wszystkie metody `Iterable`. `parzyste` można napisać jako generator albo jednym `where`.

```dart
Iterable<int> naturalne() sync* {
  for (var i = 1; ; i++) {
    yield i;
  }
}

Iterable<int> parzyste(Iterable<int> seq) sync* {
  for (final v in seq) {
    if (v.isEven) yield v;
  }
}

void main() {
  for (final v in parzyste(naturalne())) {
    if (v > 8) break;
    print(v);
  }
  // To samo bez własnego generatora:
  print(naturalne().where((v) => v.isEven).takeWhile((v) => v <= 8).toList());
}
// Oczekiwane wyjście:
// 2
// 4
// 6
// 8
// [2, 4, 6, 8]
```

</details>

### Ćwiczenie 4: Okna przesuwne (zadanie)

Napisz generator `okna(Iterable<int> zrodlo, int rozmiar)`, który oddaje kolejne okna przesuwne (sliding windows) jako listy: dla `[1, 2, 3, 4, 5]` i rozmiaru 3 — `[1, 2, 3]`, `[2, 3, 4]`, `[3, 4, 5]`. Generator musi działać dla nieskończonego źródła, więc nie wolno wywołać na nim `toList()` ani `length`. Następnie, korzystając z `okna`, wypisz średnie kroczące z 3 elementów dla pierwszych 4 okien sekwencji kwadratów `1, 4, 9, 16, ...`.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `okna([1, 2, 3, 4, 5], 3)` | `[[1, 2, 3], [2, 3, 4], [3, 4, 5]]` |
| `okna([1, 2], 3)` | `[]` |
| średnie kroczące kwadratów | `[4.67, 9.67, 16.67, 25.67]` |

Wskazówki:

1. Trzymaj bufor ostatnich elementów w liście: dodaj nowy element, a gdy bufor jest za długi, usuń pierwszy (`removeAt(0)`).
2. Oddawaj **kopię** bufora (`List.of(bufor)`), a nie sam bufor — inaczej wszystkie okna będą tą samą, zmieniającą się listą.
3. `Iterable.generate` wymaga podania długości, więc nieskończony ciąg kwadratów najprościej napisać jako krótki generator.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
Iterable<List<int>> okna(Iterable<int> zrodlo, int rozmiar) sync* {
  final bufor = <int>[];
  for (final x in zrodlo) {
    bufor.add(x);
    if (bufor.length > rozmiar) bufor.removeAt(0);
    if (bufor.length == rozmiar) yield List.of(bufor); // kopia, nie bufor
  }
}

Iterable<int> kwadraty() sync* {
  for (var i = 1; ; i++) {
    yield i * i;
  }
}

void main() {
  print(okna([1, 2, 3, 4, 5], 3).toList());
  print(okna([1, 2], 3).toList());

  final srednie = okna(kwadraty(), 3)
      .map((o) => o.reduce((a, b) => a + b) / o.length)
      .map((s) => double.parse(s.toStringAsFixed(2)))
      .take(4)
      .toList();
  print(srednie);
}
// Oczekiwane wyjście:
// [[1, 2, 3], [2, 3, 4], [3, 4, 5]]
// []
// [4.67, 9.67, 16.67, 25.67]
```

</details>

---

**Następny moduł:** [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md)
