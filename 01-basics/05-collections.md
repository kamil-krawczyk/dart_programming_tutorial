---
id: "1.5"
title: "Kolekcje: List, Set, Map i Iterable"
difficulty: "beginner"
section: "01-basics"
prerequisites:
  - "Null safety"
  - "Napisy i Unicode"
---

# 1.5 Kolekcje: List, Set, Map i Iterable

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Null safety](03-null-safety.md), [Napisy i Unicode](04-strings.md)
- **Cele nauki:**
  1. Używać `List`, `Set` i `Map` ze świadomością ich semantyki (referencje, kolejność iteracji, `null` dla brakującego klucza)
  2. Rozumieć leniwość `Iterable`: kiedy `map`/`where` się wykonują i ile razy
  3. Budować kolekcje deklaratywnie: collection `if`/`for`, spread, elementy null-aware
  4. Sortować poprawnie (kontrakt comparatora, stabilność) i unikać modyfikacji kolekcji podczas iteracji

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Lista | `[1, 2]` (`List<int>`), `lista.add(x)` | Rośnie w miejscu; przekazywana przez referencję |
| Lista o stałym rozmiarze | `List.filled(3, 0)` | `add` rzuca wyjątek; ta sama wartość we wszystkich pozycjach |
| Fragment listy | `lista.sublist(1, 3)` | To **kopia**; leniwy widok daje `getRange` |
| Mapa | `Map<String, int>` | Iteracja w kolejności wstawiania |
| Odczyt brakującego klucza | `m[k]` → `int?` | `null`, nie wartość domyślna typu |
| Zbiór | `Set<T>`, `<int>{}` | `{}` to pusta **mapa**, nie zbiór |
| Usuwanie w trakcie `for-in` | `ConcurrentModificationError` | Użyj `removeWhere` |
| Sortowanie | `lista.sort(compare)` | Comparator zwraca `int`, nie `bool`; brak gwarancji stabilności |
| `map`, `where`, `skip`, `take` | Leniwy `Iterable<T>` | Liczone przy każdym przejściu; `toList()` materializuje |

Dwie zasady, które wyjaśniają większość zachowań:

1. **Kolekcje to obiekty przekazywane przez referencję** ([1.1](01-variables-types.md#wszystko-jest-obiektem-zmienne-to-referencje)). Nie ma tablic kopiowanych przy przypisaniu ani wycinków, które raz współdzielą pamięć z oryginałem, a raz nie.
2. **Domyślne `Map` i `Set` pamiętają kolejność wstawiania.** Iteracja jest deterministyczna i zgodna z kolejnością dodawania — inaczej niż w językach, w których kolejność przechodzenia po tablicy haszującej jest nieokreślona albo celowo losowa.

Funkcje anonimowe w tym module (`(x) => x * 2`) to krótki zapis funkcji przyjmującej `x` i zwracającej `x * 2` — szczegółowo omawia je moduł [3.2](../03-functions/02-lambdas-typedef.md).

---

## `List` — lista dynamiczna

```dart
void main() {
  var owoce = ['jabłko', 'banan']; // List<String>
  owoce.add('wiśnia'); // dodanie na końcu
  owoce.insert(0, 'arbuz'); // wstawienie na pozycję (O(n))
  owoce.addAll(['kiwi', 'mango']);
  print(owoce);
  print('${owoce.length} ${owoce.first} ${owoce.last} ${owoce[1]}');
  print(owoce.indexOf('banan')); // -1, gdy brak
  owoce.remove('kiwi'); // usuwa pierwsze wystąpienie wartości
  owoce.removeAt(0); // usuwa po indeksie
  print(owoce.removeLast()); // zwraca usunięty element
  print(owoce);
}
// Oczekiwane wyjście:
// [arbuz, jabłko, banan, wiśnia, kiwi, mango]
// 6 arbuz mango jabłko
// 2
// mango
// [jabłko, banan, wiśnia]
```

Indeks spoza zakresu rzuca `RangeError`, a `first`/`last` na pustej liście rzucają `StateError`. Gdy lista może być pusta, użyj `firstOrNull`/`lastOrNull` — zwracają `null` ([1.3](03-null-safety.md)).

### Referencje i kopie

```dart
List<int> dodajZero(List<int> lista) {
  lista.add(0); // modyfikuje obiekt wywołującego!
  return lista;
}

void main() {
  var a = [1, 2];
  var b = a; // ta sama lista
  dodajZero(b);
  print(a);

  var kopia1 = [...a]; // spread — nowa lista
  var kopia2 = List.of(a); // to samo przez konstruktor
  var kopia3 = a.toList(); // i przez metodę
  kopia1.add(9);
  print('$a $kopia1 ${kopia2.length} ${kopia3.length}');
}
// Oczekiwane wyjście:
// [1, 2, 0]
// [1, 2, 0] [1, 2, 0, 9] 3 3
```

Reguła jest jedna: funkcja dostaje ten sam obiekt, a nie jego kopię, więc każda zmiana — także zmiana długości — jest widoczna u wywołującego. Kopie są **płytkie** — jeśli elementami są listy, kopiujesz referencje do nich.

### `sublist` kopiuje, `getRange` jest widokiem

Dart nie ma składni wycinków (`s[1:3]`); są dwie metody o różnej semantyce:

```dart
void main() {
  var liczby = [10, 20, 30, 40, 50];
  var kopia = liczby.sublist(1, 3); // nowa List<int>
  var widok = liczby.getRange(1, 3); // leniwy Iterable nad oryginałem
  liczby[1] = 99;
  print(kopia); // kopia nie widzi zmiany
  print(widok.toList()); // widok widzi
  print(liczby.skip(3).toList()); // od indeksu 3 do końca
  print(liczby.take(2).toList()); // pierwsze dwa elementy
}
// Oczekiwane wyjście:
// [20, 30]
// [99, 30]
// [40, 50]
// [10, 99]
```

### Listy o stałej długości i dwie pułapki `List.filled`

```dart
void main() {
  var zera = List.filled(3, 0); // stała długość!
  zera[0] = 7; // zmiana elementu — OK
  print(zera);

  var rosnaca = List.filled(3, 0, growable: true);
  rosnaca.add(1); // OK
  print(rosnaca);

  var siatka = List.filled(2, <int>[]); // JEDNA lista wstawiona dwa razy
  siatka[0].add(1);
  print(siatka);

  var poprawna = List.generate(2, (_) => <int>[]); // nowa lista dla każdego wiersza
  poprawna[0].add(1);
  print(poprawna);
}
// Oczekiwane wyjście:
// [7, 0, 0]
// [0, 0, 0, 1]
// [[1], [1]]
// [[1], []]
```

Dwie pułapki:

1. `List.filled(n, x)` tworzy listę o **stałej długości** (fixed-length) — `add` rzuci `Unsupported operation: Cannot add to a fixed-length list`. Łatwo na to trafić, gdy prealokujesz listę o rozmiarze `n`, a potem chcesz do niej dopisywać. Użyj `growable: true` albo literału.
2. Wartość początkowa jest wstawiana **ta sama** we wszystkie pozycje. Dla liczb to bez znaczenia, dla list czy obiektów oznacza współdzielenie. `List.generate` wywołuje funkcję osobno dla każdego indeksu (`_` to parametr, którego nie używamy).

---

## `Set` — zbiór

Nie trzeba emulować zbioru mapą z pustymi wartościami — Dart ma prawdziwy typ zbioru z operacjami mnogościowymi:

```dart
void main() {
  var a = {1, 2, 3, 4};
  var b = <int>{3, 4, 5};
  print(a.contains(2)); // O(1)
  print(a.union(b));
  print(a.intersection(b));
  print(a.difference(b));
  print(a.add(4)); // false — element już był
  var zDuplikatami = [3, 1, 3, 2, 1];
  print(zDuplikatami.toSet().toList()); // deduplikacja z zachowaniem kolejności
}
// Oczekiwane wyjście:
// true
// {1, 2, 3, 4, 5}
// {3, 4}
// {1, 2}
// false
// [3, 1, 2]
```

> **Pułapka:** `{}` to pusta **mapa**, nie zbiór. Pusty zbiór to `<int>{}` albo `Set<int>()`. `var s = {};` daje `Map<dynamic, dynamic>` i dziwne błędy dalej w kodzie.

---

## `Map` — mapa

```dart
void main() {
  var ceny = {'chleb': 5, 'mleko': 4}; // Map<String, int>
  ceny['ser'] = 20; // wstawienie
  ceny['chleb'] = 6; // nadpisanie — kolejność się NIE zmienia
  print(ceny);

  int? cena = ceny['kawa']; // brak klucza → null
  print(cena ?? 'brak');
  print(ceny.containsKey('ser'));

  ceny.putIfAbsent('kawa', () => 30); // dodaj, jeśli brak
  ceny.update('mleko', (v) => v + 1); // zmień istniejącą wartość
  ceny.remove('ser');
  print(ceny);

  for (final wpis in ceny.entries) {
    print('${wpis.key} → ${wpis.value}');
  }
  print(ceny.keys.toList());
}
// Oczekiwane wyjście:
// {chleb: 6, mleko: 4, ser: 20}
// brak
// true
// {chleb: 6, mleko: 5, kawa: 30}
// chleb → 6
// mleko → 5
// kawa → 30
// [chleb, mleko, kawa]
```

Na co uważać:

- **Odczyt brakującego klucza daje `null`, nie wartość domyślną typu.** Dlatego `m['x']++` się nie skompiluje: `m['x']` ma typ `int?`, więc trzeba podać wartość domyślną: `m['x'] = (m['x'] ?? 0) + 1` albo `m.update('x', (v) => v + 1, ifAbsent: () => 1)`.
- **Kolejność iteracji = kolejność wstawiania.** Nadpisanie wartości nie zmienia pozycji klucza; usunięcie i ponowne dodanie przenosi go na koniec. Wyniki programów są powtarzalne — można (ostrożnie) na tym polegać, np. przy generowaniu JSON-a.
- **Klucze porównywane są przez `==` i `hashCode`.** Liczby i napisy porównują się po wartości. Ale obiekty zwykłych klas porównują się domyślnie **przez tożsamość** — dwa obiekty o tych samych polach to dwa różne klucze. Rozwiązania: rekordy jako klucze (`{(1, 2): 'a'}`, [7.1](../07-records-patterns/01-records-patterns.md)) albo nadpisanie `==` i `hashCode` w klasie ([5.2](../05-oop/02-inheritance.md)).

Inne implementacje map i zbiorów (posortowane `SplayTreeMap`, `HashMap` bez gwarancji kolejności, widoki tylko do odczytu) opisuje moduł [10.2 dart:collection](../10-standard-library/02-dart-collection.md).

---

## `Iterable` i leniwość

`List`, `Set`, `map.keys`, `map.values` i `map.entries` są typu `Iterable` — sekwencji, po której można przejść pętlą `for-in`. Metody `map`, `where`, `skip`, `take`, `expand` **nie tworzą nowej kolekcji**: zwracają leniwy `Iterable`, który wykona pracę dopiero przy przechodzeniu — i wykona ją **przy każdym przejściu od nowa**.

```dart
void main() {
  var wywolania = 0;
  var podwojone = [1, 2, 3].map((x) {
    wywolania++;
    return x * 2;
  });
  print('Po map: $wywolania'); // jeszcze nic się nie wykonało

  print(podwojone.toList());
  print(podwojone.toList()); // drugie przejście liczy od nowa
  print('Po dwóch toList: $wywolania');

  var raz = podwojone.toList(); // materializacja — od teraz zwykła lista
  print('${raz.length} ${raz.first}');
  print(podwojone); // Iterable wypisuje się w nawiasach okrągłych
}
// Oczekiwane wyjście:
// Po map: 0
// [2, 4, 6]
// [2, 4, 6]
// Po dwóch toList: 6
// 3 2
// (2, 4, 6)
```

Konsekwencje:

- Wynik `map` bez konsumpcji **nic nie robi** — jeśli funkcja miała efekt uboczny (zapis, log), nie wykona się.
- Wielokrotne użycie leniwego `Iterable` powtarza obliczenia. Jeśli wynik użyjesz więcej niż raz, wywołaj `toList()`.
- Leniwość pozwala przerwać wcześnie: `where(...).first` zatrzyma się na pierwszym pasującym elemencie.
- `List` zmieniona po utworzeniu `map` jest widziana przez leniwy wynik (jak `getRange` wyżej).

Te operacje są wbudowane w każdą kolekcję — nie trzeba pisać własnych iteratorów, żeby dostać leniwy potok przetwarzania.

### Najczęstsze operacje

```dart
void main() {
  var liczby = [5, 3, 8, 1, 9, 2];
  print(liczby.where((x) => x.isEven).toList()); // filtr
  print(liczby.map((x) => x * 10).toList()); // transformacja
  print(liczby.any((x) => x > 8)); // czy istnieje
  print(liczby.every((x) => x > 0)); // czy wszystkie
  print(liczby.firstWhere((x) => x > 5)); // pierwszy pasujący (StateError, gdy brak)
  print(liczby.where((x) => x > 100).firstOrNull); // bezpieczna wersja
  var suma = liczby.fold(0, (acc, x) => acc + x); // redukcja z wartością początkową
  print(suma);
  print([
    [1, 2],
    [3],
  ].expand((l) => l).toList()); // spłaszczenie
  for (final (i, x) in ['a', 'b'].indexed) {
    print('$i: $x'); // indeks + wartość
  }
}
// Oczekiwane wyjście:
// [8, 2]
// [50, 30, 80, 10, 90, 20]
// true
// true
// 8
// null
// 28
// [1, 2, 3]
// 0: a
// 1: b
```

`for (final (i, x) in lista.indexed)` używa rekordu i jego rozpakowania (destrukturyzacji) — szczegóły w [7.1](../07-records-patterns/01-records-patterns.md); na razie traktuj to jak pętlę, która w każdym kroku daje indeks i element.

> **Pułapka:** wynik `fold` zapisuj do zmiennej (jak wyżej) albo podaj typ jawnie: `fold<int>(0, …)`. Zapis `print(liczby.fold(0, (acc, x) => acc + x))` się nie skompiluje — `print` przyjmuje `Object?`, więc kompilator wnioskuje typ akumulatora jako `Object?` i `acc + x` przestaje mieć sens.

---

## Kolekcje budowane warunkowo: if, for, spread

Literały kolekcji mogą zawierać instrukcje sterujące. To zastępuje wiele pętli, które tylko dopisują elementy do listy:

```dart
List<String> argumenty({required bool szczegoly, String? plik, List<String>? dodatkowe}) => [
  'build',
  if (szczegoly) '--verbose', // collection if
  ?plik, // element null-aware (Dart 3.8): dodany, gdy nie jest null
  ...?dodatkowe, // spread null-aware: rozwija listę, jeśli nie jest null
  for (final cel in ['linux', 'web']) '--target=$cel', // collection for
];

void main() {
  print(argumenty(szczegoly: true, plik: 'main.dart', dodatkowe: ['-O2']));
  print(argumenty(szczegoly: false));

  var domyslne = {'motyw': 'jasny', 'jezyk': 'pl'};
  var uzytkownika = {'motyw': 'ciemny'};
  print({...domyslne, ...uzytkownika}); // późniejsze klucze nadpisują wcześniejsze

  String? token = int.tryParse('x') == null ? null : 'abc';
  print({'Accept': 'json', 'Authorization': ?token}); // null-aware wartość w mapie
}
// Oczekiwane wyjście:
// [build, --verbose, main.dart, -O2, --target=linux, --target=web]
// [build, --target=linux, --target=web]
// {motyw: ciemny, jezyk: pl}
// {Accept: json}
```

Funkcja `argumenty` ma parametry nazwane w klamrach (`{required bool szczegoly, …}`) — omawia je moduł [3.1](../03-functions/01-declarations-params.md).

- `if (warunek) element` (z opcjonalnym `else`) — element dodany warunkowo.
- `for (… in …) element` — elementy generowane w pętli.
- `...kolekcja` — wstawia wszystkie elementy innej kolekcji, `...?` dopuszcza null.
- `?wyrażenie` — wstawia wartość tylko, gdy nie jest null. W mapie `?` może stać przed kluczem lub wartością. Przed Dart 3.8 pisało się `if (x != null) x`.

> **We Flutterze:** collection `if` i `for` to podstawowy sposób budowania list widżetów w metodzie `build`: `children: [Naglowek(), if (zalogowany) Profil(), for (final p in produkty) Kafelek(p)]`. Zamiast budować listę imperatywnie, opisujesz ją jednym wyrażeniem.

---

## Sortowanie

`sort` sortuje listę **w miejscu** i zwraca `void`. Bez argumentu używa naturalnego porządku (`compareTo`); z argumentem przyjmuje comparator, który zwraca liczbę ujemną, zero lub dodatnią — a nie `bool` „czy `a` jest mniejsze”, jak w niektórych bibliotekach.

```dart
void main() {
  var slowa = ['gruszka', 'kiwi', 'banan', 'fig'];
  slowa.sort(); // naturalny porządek (UTF-16, patrz 1.4)
  print(slowa);

  slowa.sort((a, b) => a.length.compareTo(b.length)); // po długości
  print(slowa);

  // Po długości malejąco, przy remisie alfabetycznie — jawny klucz rozstrzygający
  slowa.sort((a, b) {
    final wg = b.length.compareTo(a.length);
    return wg != 0 ? wg : a.compareTo(b);
  });
  print(slowa);

  var oryginal = [3, 1, 2];
  var posortowana = [...oryginal]..sort(); // kopia + sort; oryginał bez zmian
  print('$oryginal $posortowana');
}
// Oczekiwane wyjście:
// [banan, fig, gruszka, kiwi]
// [fig, kiwi, banan, gruszka]
// [gruszka, banan, kiwi, fig]
// [3, 1, 2] [1, 2, 3]
```

Dwie zasady:

- **Comparator musi zwracać 0 dla równych** elementów i być spójny (jeśli `a < b`, to `b > a`). Wersja `(a, b) => a > b ? 1 : -1` łamie kontrakt.
- **`sort` nie jest gwarantowanie stabilny** — dokumentacja wprost tego nie obiecuje. Jeżeli kolejność elementów równych ma znaczenie, dodaj klucz rozstrzygający, jak w trzecim przykładzie. Stabilne sortowanie (`mergeSort`) oferuje pakiet `collection`.

---

## Modyfikacja podczas iteracji

Zmiana długości kolekcji w trakcie `for-in` kończy się błędem `ConcurrentModificationError` (to `Error`, czyli błąd programisty):

```dart
void main() {
  var stany = {'a': 0, 'b': 3, 'c': 0};
  // for (final k in stany.keys) { if (stany[k] == 0) stany.remove(k); } // ConcurrentModificationError
  stany.removeWhere((klucz, wartosc) => wartosc == 0); // poprawny sposób
  print(stany);

  var liczby = [1, 2, 3, 4, 5, 6];
  liczby.removeWhere((x) => x.isEven);
  print(liczby);

  var doUsuniecia = [for (final x in liczby) if (x > 2) x]; // najpierw zbierz…
  for (final x in doUsuniecia) {
    liczby.remove(x); // …potem modyfikuj
  }
  print(liczby);
}
// Oczekiwane wyjście:
// {b: 3}
// [1, 3, 5]
// [1]
```

Zmiana **wartości** pod istniejącym kluczem czy indeksem (`lista[i] = …`) podczas iteracji jest dozwolona — błąd dotyczy zmian struktury (dodawania i usuwania).

---

## Kolekcje niezmienne

```dart
void main() {
  const stale = [1, 2, 3]; // stała kompilacji
  final niezmienna = List.unmodifiable([4, 5]); // kopia tylko do odczytu, w runtime
  final zwykla = [6, 7];
  print('${stale.length} ${niezmienna.length} ${zwykla.length}');
  // stale.add(4) i niezmienna.add(6) skompilują się, ale rzucą UnsupportedError
}
// Oczekiwane wyjście:
// 3 2 2
```

Typ statyczny jest wciąż `List<int>`, więc kompilator nie ostrzeże przed `add` — błąd pojawi się w czasie działania. Widoki tylko do odczytu bez kopiowania (`UnmodifiableListView`) opisuje [10.2](../10-standard-library/02-dart-collection.md).

> **We Flutterze:** popularne biblioteki zarządzania stanem porównują stary i nowy stan, żeby zdecydować o przebudowie ekranu. Zmiana listy w miejscu (`stan.produkty.add(p)`) zostawia ten sam obiekt, więc zmiana bywa „niewidoczna”. Idiom to tworzenie nowej kolekcji: `produkty = [...produkty, p]`.

---

## Podsumowanie

- `List` to lista dynamiczna przekazywana przez referencję. Kopie robisz jawnie: `[...l]`, `List.of`, `toList()` — płytko.
- `sublist` kopiuje, `getRange`/`skip`/`take` dają leniwe widoki. `List.filled` ma stałą długość i jedną wspólną wartość we wszystkich pozycjach.
- `Map` i `Set` iterują w kolejności wstawiania. Brakujący klucz daje `null` (typ `V?`), nie wartość domyślną. `{}` to mapa.
- Klucze porównywane są przez `==`/`hashCode` — obiekty zwykłych klas domyślnie przez tożsamość.
- `map`/`where` są leniwe i liczone przy każdym przejściu; `toList()` materializuje wynik.
- Literały kolekcji obsługują `if`, `for`, `...`, `...?` i `?element`.
- `sort` działa w miejscu, comparator zwraca `int` i musi dawać 0 dla równych; stabilność nie jest gwarantowana.
- Nie dodawaj ani nie usuwaj elementów w trakcie `for-in` — używaj `removeWhere` albo zbierz zmiany wcześniej.

---

## Ćwiczenia

### Ćwiczenie 1: Referencje w kolekcjach (przewidź wynik)

```dart
void main() {
  var wiersz = [0, 0];
  var macierz = [wiersz, wiersz];
  macierz[0][0] = 1;
  var kopia = [...macierz];
  kopia[1][1] = 2;
  kopia.add([9]);
  print(macierz);
  print(kopia.length);

  var m = {'b': 1, 'a': 2};
  m['b'] = 3;
  m.remove('a');
  m['a'] = 4;
  print(m);
}
```

<details><summary>Odpowiedź</summary>

```
[[1, 2], [1, 2]]
3
{b: 3, a: 4}
```

Obie pozycje `macierz` wskazują na ten sam obiekt `wiersz`, więc zmiana `macierz[0][0]` jest widoczna w obu wierszach. `[...macierz]` kopiuje tylko zewnętrzną listę (płytka kopia): `kopia[1]` to wciąż `wiersz`, więc `kopia[1][1] = 2` zmienia też `macierz`. Za to `kopia.add([9])` dotyczy tylko nowej listy zewnętrznej — `kopia` ma 3 elementy, `macierz` nadal 2. W mapie nadpisanie `b` nie zmienia jego pozycji, a `a` po usunięciu i ponownym dodaniu trafia na koniec.

</details>

### Ćwiczenie 2: Czyszczenie mapy (znajdź błąd)

Kod ma usunąć z koszyka produkty z ilością 0 — to typowy nawyk z języków, które pozwalają usuwać klucze w trakcie przechodzenia po mapie. Kompiluje się bez ostrzeżeń — co się stanie po wywołaniu `wyczysc({'chleb': 1, 'masło': 0, 'ser': 2})` i jak to poprawić?

```dart
void wyczysc(Map<String, int> koszyk) {
  for (final produkt in koszyk.keys) {
    if (koszyk[produkt] == 0) {
      koszyk.remove(produkt);
    }
  }
}
```

<details><summary>Odpowiedź</summary>

Usunięcie klucza podczas iteracji po `koszyk.keys` rzuca `ConcurrentModificationError` (`Concurrent modification during iteration`) i program kończy się błędem. Dart nie pozwala zmieniać struktury kolekcji w trakcie iteracji po niej. Poprawka:

```dart
void wyczysc(Map<String, int> koszyk) {
  koszyk.removeWhere((_, ilosc) => ilosc == 0);
}

void main() {
  var koszyk = {'chleb': 1, 'masło': 0, 'ser': 2};
  wyczysc(koszyk);
  print(koszyk);
}
// Oczekiwane wyjście:
// {chleb: 1, ser: 2}
```

`_` oznacza parametr, którego nie używamy (wildcard, Dart 3.7).

</details>

### Ćwiczenie 3: Liczenie słów (przepisz idiomatycznie)

Poniższy kod działa, ale jest napisany „ręcznie”: pętle z indeksami, sprawdzanie `containsKey` przed każdym odczytem, kopiowanie kluczy do osobnej listy tylko po to, żeby je posortować.

```dart
void main() {
  var tekst = 'kot pies kot ryba pies kot';
  var licznik = <String, int>{};
  var slowa = tekst.split(' ');
  for (var i = 0; i < slowa.length; i++) {
    var s = slowa[i];
    if (licznik.containsKey(s)) {
      licznik[s] = licznik[s]! + 1;
    } else {
      licznik[s] = 1;
    }
  }
  var klucze = <String>[];
  for (var k in licznik.keys) {
    klucze.add(k);
  }
  klucze.sort();
  for (var i = 0; i < klucze.length; i++) {
    print('${klucze[i]} ${licznik[klucze[i]]}');
  }
}
// Oczekiwane wyjście:
// kot 3
// pies 2
// ryba 1
```

Przepisz go idiomatycznie (`for-in`, `??`, `entries`, sortowanie z comparatorem), tak by wynik był posortowany malejąco po liczbie wystąpień, a przy remisie alfabetycznie.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
void main() {
  const tekst = 'kot pies kot ryba pies kot';
  var licznik = <String, int>{};
  for (final s in tekst.split(' ')) {
    licznik[s] = (licznik[s] ?? 0) + 1; // licznik[s]++ się nie skompiluje: typ int?
  }
  var wpisy = licznik.entries.toList()
    ..sort((a, b) {
      final wg = b.value.compareTo(a.value);
      return wg != 0 ? wg : a.key.compareTo(b.key);
    });
  for (final w in wpisy) {
    print('${w.key} ${w.value}');
  }
}
// Oczekiwane wyjście:
// kot 3
// pies 2
// ryba 1
```

Mapa ma deterministyczną kolejność (wstawiania), więc sortujemy tylko dlatego, że chcemy innej kolejności — nie trzeba do tego osobnej listy kluczy, wystarczy posortować `entries`. Odczyt `licznik[s] ?? 0` zastępuje parę `containsKey` + `!`.

</details>

### Ćwiczenie 4: Leniwe obliczenia (przewidź wynik)

```dart
void main() {
  var log = <String>[];
  var zrodlo = [1, 2, 3, 4];
  var wynik = zrodlo.where((x) {
    log.add('w$x');
    return x.isEven;
  }).map((x) {
    log.add('m$x');
    return x * 10;
  });
  zrodlo.add(6);
  print(wynik.first);
  print(log);
  print(wynik.length);
}
```

<details><summary>Odpowiedź</summary>

```
20
[w1, w2, m2]
3
```

Do wywołania `first` nic się nie wykonuje — dlatego `zrodlo.add(6)` zdąży jeszcze zmienić dane, które `where` zobaczy. `first` przetwarza elementy po kolei, każdy przez cały łańcuch (`w1` odrzucone, `w2` przechodzi do `m2`), i zatrzymuje się na pierwszym wyniku. `length` przechodzi od nowa cały łańcuch po liście `[1, 2, 3, 4, 6]` — parzyste są trzy.

</details>

### Ćwiczenie 5: Ranking z grupowaniem (zadanie)

Mając listę wyników w postaci napisów `'imie:punkty'`, napisz funkcję `Map<int, List<String>> grupujWyniki(List<String> wpisy)`, która grupuje imiona według punktów. Klucze mapy mają być uporządkowane malejąco po punktach, a imiona w grupie — alfabetycznie. Wpisy niepoprawne (brak `:` albo punkty niebędące liczbą) pomiń.

| Wejście | Wyjście |
|---------|---------|
| `['ola:90', 'jan:75', 'ewa:90', 'zle', 'adam:x', 'iza:75', 'bob:60']` | `{90: [ewa, ola], 75: [iza, jan], 60: [bob]}` |

Wskazówki:

1. Najpierw zbierz grupy w zwykłej mapie (`putIfAbsent(punkty, () => [])` zwraca listę, do której możesz dodać imię), potem zbuduj nową mapę we właściwej kolejności — domyślna mapa zapamięta kolejność wstawiania.
2. `split(':')` i `int.tryParse` z [1.3](03-null-safety.md) obsłużą niepoprawne wpisy.
3. Do zbudowania mapy wynikowej przyda się collection `for` w literale mapy: `{for (final k in klucze) k: …}`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
Map<int, List<String>> grupujWyniki(List<String> wpisy) {
  var grupy = <int, List<String>>{};
  for (final wpis in wpisy) {
    final czesci = wpis.split(':');
    if (czesci.length != 2) {
      continue;
    }
    final punkty = int.tryParse(czesci[1]);
    if (punkty == null) {
      continue;
    }
    grupy.putIfAbsent(punkty, () => []).add(czesci[0]);
  }
  final klucze = grupy.keys.toList()..sort((a, b) => b.compareTo(a));
  return {for (final k in klucze) k: grupy[k]!..sort()};
}

void main() {
  print(grupujWyniki(['ola:90', 'jan:75', 'ewa:90', 'zle', 'adam:x', 'iza:75', 'bob:60']));
}
// Oczekiwane wyjście:
// {90: [ewa, ola], 75: [iza, jan], 60: [bob]}
```

`grupy[k]!` jest tu bezpieczne: `k` pochodzi z `grupy.keys`, więc klucz na pewno istnieje — to przykład uzasadnionego `!` z [1.3](03-null-safety.md). `continue` przechodzi do następnej iteracji pętli ([2.1](../02-control-flow/01-conditionals-loops.md)).

</details>

---

**Następny moduł:** [Instrukcje warunkowe i pętle](../02-control-flow/01-conditionals-loops.md)
