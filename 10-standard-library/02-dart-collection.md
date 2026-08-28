---
id: "10.2"
title: "dart:collection"
difficulty: "intermediate"
section: "10-standard-library"
prerequisites:
  - "Kolekcje: List, Set, Map i Iterable"
  - "Dziedziczenie, interfejsy i równość obiektów"
  - "Klasy generyczne"
---

# 10.2 dart:collection

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Kolekcje: List, Set, Map i Iterable](../01-basics/05-collections.md), [Dziedziczenie, interfejsy i równość obiektów](../05-oop/02-inheritance.md), [Klasy generyczne](../06-generics/01-generic-classes.md)
- **Cele nauki:**
  1. Wiedzieć, jaką implementację dają literały `[]`, `{}` i `<T>{}` i jakie gwarancje kolejności z tego wynikają.
  2. Dobierać `HashMap`, `LinkedHashMap`, `SplayTreeMap`, `Queue` i `LinkedList` do wzorca dostępu, znając ich rzeczywistą złożoność.
  3. Unikać pułapek równości kluczy: listy jako klucze, komparator „sklejający” elementy, mapy z własną równością.
  4. Udostępniać kolekcje tylko do odczytu i wiedzieć, czego `dart:collection` nie ma (kolejka priorytetowa).

---

## W pigułce

| Potrzeba | W Dart | Na co uważać |
|----------|--------|--------------|
| mapa | `{}` → `LinkedHashMap` | **kolejność wstawiania** jest gwarantowana |
| zbiór | `<K>{}` → `LinkedHashSet` | pusty `{}` bez typu to mapa, nie zbiór |
| mapa bez gwarancji kolejności | `HashMap` | można podać własną równość kluczy |
| posortowana mapa | `SplayTreeMap` | każdy odczyt przebudowuje drzewo; komparator zwracający 0 skleja klucze |
| kolejka / deque | `Queue` (bufor cykliczny) | `List.removeAt(0)` to O(n) |
| lista dwukierunkowa | `LinkedList` (intruzywna) | element dziedziczy po `LinkedListEntry`, jedna lista naraz |
| kopiec, kolejka priorytetowa | **brak** — `PriorityQueue` z `package:collection` | |
| klucze mapy | dowolny obiekt; równość wg `==`/`hashCode` | `List` jako klucz porównuje się przez tożsamość |

Dwie rzeczy są najważniejsze. Po pierwsze, w Darcie **możesz polegać na kolejności** iteracji po zwykłej mapie i zbiorze. Po drugie, kluczem może być wszystko, łącznie z `List`. Lista ma jednak równość tożsamościową (identity), więc taki klucz zwykle nie działa tak, jak oczekujesz.

Klasy z tego modułu (poza literałami) wymagają `import 'dart:collection';`.

---

## 1. Co naprawdę tworzą literały

`List`, `Map` i `Set` z `dart:core` (moduł [1.5](../01-basics/05-collections.md)) to interfejsy. Literały i konstruktory zwracają domyślne implementacje:

- `[]`, `List()` → lista na tablicy rosnącej (dynamic array),
- `{'a': 1}`, `<K, V>{}`, `Map()` → `LinkedHashMap`, czyli tablica haszująca plus zapamiętana kolejność wstawiania,
- `{1, 2}`, `<T>{}`, `Set()` → `LinkedHashSet`.

```dart
import 'dart:collection';

void main() {
  final Object pusty = {}; // to MAPA, nie zbiór!
  print(pusty is Map);
  print(pusty is Set);
  print({'a': 1} is LinkedHashMap);

  final m = {'b': 1, 'a': 2};
  m['b'] = 3; // nadpisanie NIE zmienia pozycji klucza
  print(m);
  m.remove('b');
  m['b'] = 4; // usunięcie i ponowne wstawienie przenosi klucz na koniec
  print(m);
}
// Oczekiwane wyjście:
// true
// false
// true
// {b: 3, a: 2}
// {a: 2, b: 4}
```

> **Pułapka:** pusty literał `{}` bez typu to `Map<dynamic, dynamic>`, nie zbiór. Pusty zbiór zapisujesz jako `<String>{}` albo `final s = <String>{};`. W drugą stronę: jeśli przywykłeś do map o losowej kolejności iteracji i sortujesz klucze przed wypisaniem „na wszelki wypadek”, w Darcie jest to zbędne. Kolejność wstawiania jest gwarantowana.

> **We Flutterze:** stała kolejność iteracji po mapie oznacza, że lista zbudowana z `map.entries` wyświetli się w kolejności wstawiania. Nie zmienia się między uruchomieniami.

---

## 2. Mapy i zbiory haszujące: `HashMap`, `LinkedHashMap`, `HashSet`

`HashMap` i `HashSet` nie gwarantują żadnej kolejności. Mają taką samą złożoność jak wersje `Linked*` i w praktyce podobną szybkość. Wybierz je świadomie, gdy kolejność nic nie znaczy i chcesz to zaznaczyć w kodzie. Złożoność:

- wyszukiwanie, wstawianie, usuwanie: **średnio O(1)**. Pesymistycznie O(n), gdy wiele kluczy ma ten sam `hashCode`. Wstawianie jest dodatkowo *amortyzowane*: czasem tablica rośnie i trzeba przehaszować wszystkie elementy.
- iteracja: O(n).

Najciekawsza możliwość to **własna definicja równości kluczy** — zamiast `==` i `hashCode` samego klucza podajesz własne funkcje.

```dart
import 'dart:collection';

void main() {
  // Klucze bez rozróżniania wielkości liter.
  final naglowki = LinkedHashMap<String, String>(
    equals: (a, b) => a.toLowerCase() == b.toLowerCase(),
    hashCode: (k) => k.toLowerCase().hashCode,
  );
  naglowki['Content-Type'] = 'text/plain';
  naglowki['content-type'] = 'application/json'; // ten sam klucz!
  print(naglowki);

  // Mapa tożsamościowa — klucze porównywane przez identical(), jak wskaźniki.
  final odwiedzone = HashMap<List<int>, String>.identity();
  final a = [1, 2];
  odwiedzone[a] = 'lista a';
  print('${odwiedzone[a]} / ${odwiedzone[[1, 2]]}');
}
// Oczekiwane wyjście:
// {Content-Type: application/json}
// lista a / null
```

Zauważ, że mapa zachowała **pierwszą** pisownię klucza i nową wartość.

### Pułapka: lista jako klucz

W Darcie `List` może być kluczem mapy, ale `==` na listach porównuje **tożsamość**, a nie zawartość (moduł [5.2](../05-oop/02-inheritance.md)). Kompilator nie ostrzeże.

```dart
void main() {
  final odleglosci = <List<int>, int>{};
  odleglosci[[0, 0]] = 0;
  print(odleglosci[[0, 0]]); // nowa lista, inna tożsamość → null

  // Rozwiązanie: rekord jako klucz. Rekordy mają równość strukturalną (po wartościach pól).
  final poprawnie = <(int, int), int>{};
  poprawnie[(0, 0)] = 0;
  print(poprawnie[(0, 0)]);
}
// Oczekiwane wyjście:
// null
// 0
```

Jako kluczy używaj `String`, `int`, `enum`, rekordów albo własnych klas z poprawnie nadpisanymi `==` i `hashCode`. Klucz nie może zmieniać się po wstawieniu. Gdy zmienisz pole, od którego zależy `hashCode`, element „zgubi się” w mapie.

---

## 3. `SplayTreeMap` i `SplayTreeSet` — zawsze posortowane

`SplayTreeMap` trzyma klucze posortowane (według `Comparable.compareTo` albo podanego komparatora). Daje też nawigację, której nie ma mapa haszująca: `firstKey`, `lastKey`, `firstKeyAfter`, `lastKeyBefore`.

Drzewo splay jest samoorganizujące się: **każdy dostęp, także odczyt**, przenosi znaleziony węzeł do korzenia. Konsekwencje:

- złożoność to **O(log n) amortyzowane**. Pojedyncza operacja może kosztować O(n), ale ciąg m operacji kosztuje O(m log n),
- ostatnio używane klucze są tanie w ponownym dostępie, co dobrze działa na danych z „gorącymi” kluczami,
- iteracja w kolejności kluczy: O(n).

```dart
import 'dart:collection';

void main() {
  final cennik = SplayTreeMap<int, String>.from({
    100: 'mała',
    500: 'średnia',
    2000: 'duża',
  });

  // „Jaki próg obowiązuje dla kwoty 750?” — największy klucz <= 750.
  int? prog(int kwota) =>
      cennik.containsKey(kwota) ? kwota : cennik.lastKeyBefore(kwota);

  print(cennik.keys.toList());
  print('750 → ${cennik[prog(750)]}');
  print('2000 → ${cennik[prog(2000)]}');
  print('50 → ${prog(50)}');
  print('pierwszy powyżej 500: ${cennik.firstKeyAfter(500)}');
}
// Oczekiwane wyjście:
// [100, 500, 2000]
// 750 → średnia
// 2000 → duża
// 50 → null
// pierwszy powyżej 500: 2000
```

### Pułapka: komparator decyduje o równości

W `SplayTreeMap`/`SplayTreeSet` dwa klucze są „tym samym kluczem”, gdy komparator zwraca `0`. Operator `==` nie ma tu znaczenia. Komparator porównujący tylko część danych **skleja** różne elementy.

```dart
import 'dart:collection';

void main() {
  // Chcemy słowa posortowane po długości...
  final slowa = SplayTreeSet<String>((a, b) => a.length.compareTo(b.length));
  slowa.addAll(['kot', 'pies', 'mysz', 'osa']);
  print(slowa); // 'mysz' i 'osa' zniknęły — ta sama długość co 'pies' i 'kot'

  // ...więc przy remisie porównujemy dalej, aż elementy będą rozróżnialne.
  final poprawnie = SplayTreeSet<String>((a, b) {
    final d = a.length.compareTo(b.length);
    return d != 0 ? d : a.compareTo(b);
  });
  poprawnie.addAll(['kot', 'pies', 'mysz', 'osa']);
  print(poprawnie);
}
// Oczekiwane wyjście:
// {kot, pies}
// {kot, osa, mysz, pies}
```

---

## 4. `Queue` — kolejka dwustronna

`Queue` (domyślnie `ListQueue` na buforze cyklicznym) daje O(1) na obu końcach: `addLast`, `addFirst`, `removeFirst`, `removeLast`. Dostęp do środka kosztuje O(n), a `Queue` nie ma operatora `[]`.

Odruchowa kolejka na liście to pułapka: `list.removeAt(0)` przesuwa wszystkie elementy, czyli kosztuje O(n). Kolejka FIFO na `List` jest więc kwadratowa. Używaj `Queue`.

```dart
import 'dart:collection';

// BFS: najkrótsza liczba kroków w grafie zapisanym jako listy sąsiedztwa.
Map<String, int> odleglosci(Map<String, List<String>> graf, String start) {
  final dystans = {start: 0};
  final kolejka = Queue.of([start]);
  while (kolejka.isNotEmpty) {
    final w = kolejka.removeFirst(); // O(1)
    for (final s in graf[w] ?? const <String>[]) {
      if (!dystans.containsKey(s)) {
        dystans[s] = dystans[w]! + 1;
        kolejka.addLast(s);
      }
    }
  }
  return dystans;
}

void main() {
  final graf = {
    'A': ['B', 'C'],
    'B': ['D'],
    'C': ['D', 'E'],
    'D': ['F'],
  };
  print(odleglosci(graf, 'A'));

  // Jako stos (LIFO): addLast + removeLast.
  final stos = Queue<int>()
    ..addLast(1)
    ..addLast(2)
    ..addLast(3);
  print('${stos.removeLast()} ${stos.removeLast()}');
}
// Oczekiwane wyjście:
// {A: 0, B: 1, C: 1, D: 2, E: 2, F: 3}
// 3 2
```

Jako zwykłego stosu możesz też używać `List` (`add` i `removeLast` są O(1)). `Queue` jest potrzebna tylko przy zdejmowaniu z początku.

---

## 5. `LinkedList` — lista intruzywna

Typowa lista dwukierunkowa jest nieintruzywna: przechowuje dowolne wartości opakowane w węzły. `LinkedList` w Darcie jest **intruzywna** (jak `list_head` w jądrze Linuksa): elementem jest sam obiekt, który dziedziczy po `LinkedListEntry` i przechowuje wskaźniki `next`/`previous` oraz referencję do listy. Konsekwencje:

- `entry.unlink()`, `insertAfter` i `insertBefore` działają w O(1) bez szukania elementu i bez dodatkowych alokacji,
- obiekt może być naraz **tylko w jednej** liście (próba dodania do drugiej rzuca `StateError`),
- nie wrzucisz do niej `int` ani `String`, tylko własne klasy.

`LinkedListEntry` jest zadeklarowana jako `abstract base class`. Modyfikator `base` (moduł [5.5](../05-oop/05-class-modifiers.md)) wymaga, by podklasa też była `base`, `final` albo `sealed`.

```dart
// ❌ BŁĄD KOMPILACJI — klasa dziedzicząca po klasie `base` musi być base/final/sealed
// The type 'Zadanie' must be 'base', 'final' or 'sealed' because the supertype 'LinkedListEntry' is 'base'.
import 'dart:collection';

class Zadanie extends LinkedListEntry<Zadanie> {
  final String nazwa;
  Zadanie(this.nazwa);
}

void main() {
  print(LinkedList<Zadanie>()..add(Zadanie('A')));
}
```

```dart
// ✅ POPRAWNIE
import 'dart:collection';

final class Zadanie extends LinkedListEntry<Zadanie> {
  final String nazwa;
  Zadanie(this.nazwa);

  @override
  String toString() => nazwa;
}

void main() {
  final doZrobienia = LinkedList<Zadanie>();
  final zrobione = LinkedList<Zadanie>();
  final a = Zadanie('A'), b = Zadanie('B'), c = Zadanie('C');
  doZrobienia.addAll([a, b, c]);

  b.unlink(); // O(1) — obiekt sam wie, gdzie jest
  zrobione.add(b);
  print('do zrobienia: $doZrobienia, zrobione: $zrobione');
  print('po A: ${a.next}, lista B: ${identical(b.list, zrobione)}');

  try {
    doZrobienia.add(b); // b wciąż jest w liście `zrobione`
  } on StateError catch (e) {
    print('StateError: ${e.message}');
  }
}
// Oczekiwane wyjście:
// do zrobienia: (A, C), zrobione: (B)
// po A: C, lista B: true
// StateError: LinkedListEntry is already in a LinkedList
```

`LinkedList` przydaje się rzadko, np. w implementacjach cache'ów, schedulerów i edytorów. W większości kodu wystarczą `List`, `Queue` albo `LinkedHashMap` (zobacz ćwiczenie 4: LRU bez listy dwukierunkowej).

---

## 6. Widoki tylko do odczytu

Gdy oddajesz wywołującemu wewnętrzną listę, może ją zmienić bez twojej wiedzy. Dart ma dwa mechanizmy, które temu zapobiegają:

- `UnmodifiableListView(lista)`, `UnmodifiableMapView(mapa)`, `UnmodifiableSetView(zbior)` — **widoki**. Nie kopiują danych (O(1)), blokują modyfikacje przez widok, ale pokazują zmiany oryginału,
- `List.unmodifiable(x)`, `Map.unmodifiable(x)` — **kopie** (O(n)), których nikt już nie zmieni.

```dart
import 'dart:collection';

class Koszyk {
  final _pozycje = <String>[];

  // Wywołujący widzi aktualny stan, ale nie może go zmienić z zewnątrz.
  List<String> get pozycje => UnmodifiableListView(_pozycje);

  void dodaj(String p) => _pozycje.add(p);
}

void main() {
  final koszyk = Koszyk()..dodaj('chleb');
  final widok = koszyk.pozycje;
  final migawka = List<String>.unmodifiable(koszyk.pozycje);

  koszyk.dodaj('mleko');
  print('widok: $widok, migawka: $migawka');

  try {
    widok.add('wino');
  } on UnsupportedError catch (e) {
    print('UnsupportedError: ${e.message}');
  }
}
// Oczekiwane wyjście:
// widok: [chleb, mleko], migawka: [chleb]
// UnsupportedError: Cannot add to an unmodifiable list
```

Ochrona działa tylko w czasie wykonania. Statycznym typem nadal jest `List<String>` z metodą `add`. Pełną niezmienność na poziomie typów dają dopiero niezmienne klasy i pakiety w rodzaju `built_collection`.

> **We Flutterze:** obiekty stanu (np. w `ChangeNotifier`) często wystawiają listy przez `UnmodifiableListView`. Widżety mogą je czytać, ale zmiany muszą przejść przez metody stanu, które wywołają `notifyListeners()`.

---

## 7. Czego w `dart:collection` nie ma

- **Kolejki priorytetowej / kopca.** Dostarcza ją `PriorityQueue` z `package:collection`, oficjalnego pakietu zespołu Darta. Na szybko można też użyć `SplayTreeSet` z komparatorem, który rozstrzyga remisy (sekcja 3).
- **Porównania głębokiego** list i map (po zawartości, rekurencyjnie). W `package:collection` jest `ListEquality`, `DeepCollectionEquality`, a w Flutterze `listEquals`.
- **Multimapy, `groupBy`, `sortedBy`.** Część z tego daje `package:collection` (`groupBy`, `IterableExtension.sortedBy`, `minBy`), resztę napiszesz `Map<K, List<V>>` + `putIfAbsent`.

Pakiety omawia moduł [9.1](../09-libraries/01-libraries-packages.md). `package:collection` jest zależnością niemal każdego projektu Fluttera.

---

## Tabela porównawcza

| Kolekcja | Kolejność iteracji | Wyszukiwanie | Wstawianie | Usuwanie | Uwagi |
|----------|--------------------|--------------|------------|----------|-------|
| `List` (`[]`) | indeksy | O(1) po indeksie, O(n) po wartości | O(1) amort. na końcu | O(1) z końca, O(n) z początku | tablica rosnąca |
| `LinkedHashMap` (`{}`) | wstawiania | średnio O(1) | średnio O(1), amort. | średnio O(1) | domyślna mapa |
| `HashMap` | nieokreślona | średnio O(1) | średnio O(1), amort. | średnio O(1) | własna równość, `.identity()` |
| `LinkedHashSet` (`<T>{}`) | wstawiania | średnio O(1) | średnio O(1), amort. | średnio O(1) | domyślny zbiór |
| `HashSet` | nieokreślona | średnio O(1) | średnio O(1), amort. | średnio O(1) | |
| `SplayTreeMap`/`Set` | posortowana | O(log n) amort. | O(log n) amort. | O(log n) amort. | nawigacja; równość = komparator |
| `Queue` | wstawiania | O(n) | O(1) amort. na końcach | O(1) na końcach | BFS, FIFO |
| `LinkedList` | wstawiania | O(n) | O(1) | O(1) przez `unlink` | intruzywna, jedna lista na obiekt |
| `UnmodifiableListView` | jak oryginał | jak oryginał | — | — | widok bez kopiowania |

„Średnio O(1)” zakłada sensowny `hashCode`. Przy wielu kolizjach operacje degradują się do O(n).

---

## Podsumowanie

1. `{}` to `LinkedHashMap`, `<T>{}` to `LinkedHashSet`. Kolejność wstawiania jest gwarantowana, a pusty `{}` to mapa, nie zbiór.
2. Mapy haszujące mają średnio O(1) (wstawianie amortyzowane), a pesymistycznie O(n). `HashMap(equals:, hashCode:)` i `.identity()` pozwalają zdefiniować równość kluczy.
3. `List` jako klucz porównuje się przez tożsamość. Do kluczy złożonych używaj rekordów.
4. `SplayTreeMap`/`Set` trzymają porządek i dają nawigację (`lastKeyBefore`, `firstKeyAfter`) w O(log n) amortyzowanym. Każdy odczyt przebudowuje drzewo. Elementy, dla których komparator zwraca 0, są sklejane.
5. `Queue` zamiast `List.removeAt(0)` do FIFO.
6. `LinkedList` jest intruzywna: element dziedziczy po `base` klasie `LinkedListEntry`, siedzi w jednej liście naraz i odpina się w O(1).
7. `Unmodifiable*View` to tani widok, `List.unmodifiable` to kopia. Kolejka priorytetowa i głęboka równość są w `package:collection`.

---

## Ćwiczenia

### Ćwiczenie 1: Klucze i komparatory (Przewidź wynik)

```dart
import 'dart:collection';

void main() {
  final a = {};
  final b = <(String, int), String>{('x', 1): 'rekord'};
  final c = <List<String>, int>{['x']: 1};
  final d = SplayTreeMap<String, int>((p, q) => p[0].compareTo(q[0]))
    ..['kot'] = 1
    ..['koń'] = 2
    ..['mysz'] = 3;
  print('${a is Set} ${b[('x', 1)]} ${c[['x']]} $d');
}
```

<details><summary>Odpowiedź</summary>

```
false rekord null {kot: 2, mysz: 3}
```

- `{}` bez typów to mapa.
- Rekordy porównują się strukturalnie, więc klucz `('x', 1)` zostanie znaleziony.
- Listy porównują się tożsamościowo, więc nowa lista `['x']` to inny klucz.
- Komparator patrzy tylko na pierwszą literę, więc `'koń'` „równa się” `'kot'`. Wartość zostaje nadpisana, a klucz zachowuje pierwotną pisownię `kot`.

</details>

### Ćwiczenie 2: Zgubione zadania (Znajdź błąd)

Programista potrzebował kopca i zbudował kolejkę priorytetową na `SplayTreeSet`:

```dart
import 'dart:collection';

typedef Zadanie = ({String nazwa, int priorytet});

void main() {
  final kolejka = SplayTreeSet<Zadanie>(
    (a, b) => a.priorytet.compareTo(b.priorytet),
  );
  kolejka.addAll([
    (nazwa: 'backup', priorytet: 2),
    (nazwa: 'e-mail', priorytet: 1),
    (nazwa: 'raport', priorytet: 2),
    (nazwa: 'alert', priorytet: 0),
  ]);
  while (kolejka.isNotEmpty) {
    final z = kolejka.first;
    kolejka.remove(z);
    print(z.nazwa);
  }
}
```

Dlaczego `raport` nigdy się nie wykona? Popraw program tak, by zadania o tym samym priorytecie wykonywały się w kolejności dodania.

<details><summary>Odpowiedź</summary>

`backup` i `raport` mają priorytet 2, więc komparator zwraca dla nich 0, a zbiór uznaje je za ten sam element. `addAll` po cichu pomija `raport`. Remisy trzeba rozstrzygać dodatkowym kluczem. Numer kolejny wstawienia daje przy okazji stabilność (FIFO dla równych priorytetów).

```dart
import 'dart:collection';

typedef Zadanie = ({String nazwa, int priorytet, int nr});

void main() {
  var licznik = 0;
  final kolejka = SplayTreeSet<Zadanie>((a, b) {
    final p = a.priorytet.compareTo(b.priorytet);
    return p != 0 ? p : a.nr.compareTo(b.nr);
  });
  void dodaj(String nazwa, int priorytet) =>
      kolejka.add((nazwa: nazwa, priorytet: priorytet, nr: licznik++));

  dodaj('backup', 2);
  dodaj('e-mail', 1);
  dodaj('raport', 2);
  dodaj('alert', 0);

  while (kolejka.isNotEmpty) {
    final z = kolejka.first;
    kolejka.remove(z);
    print(z.nazwa);
  }
}
// Oczekiwane wyjście:
// alert
// e-mail
// backup
// raport
```

W prawdziwym projekcie sięgnij po `PriorityQueue` z `package:collection`. Kopiec binarny ma tę samą złożoność, a nie wymaga unikalności elementów.

</details>

### Ćwiczenie 3: Kolejka zadań (Przepisz idiomatycznie)

Poniższa funkcja działa, ale używa `List` jako kolejki: `removeAt(0)` i `insert(0, ...)` przesuwają wszystkie elementy, więc całość jest kwadratowa.

```dart
List<String> przetworz(List<String> zadania) {
  final kolejka = [...zadania];
  final log = <String>[];
  while (kolejka.isNotEmpty) {
    final z = kolejka.removeAt(0);
    if (z.endsWith('!')) {
      // zadanie pilne generuje zadanie kontrolne na POCZĄTKU kolejki
      kolejka.insert(0, 'kontrola ${z.substring(0, z.length - 1)}');
    }
    log.add(z);
  }
  return log;
}

void main() {
  print(przetworz(['a', 'b!', 'c']));
}
// Oczekiwane wyjście:
// [a, b!, kontrola b, c]
```

Przepisz `przetworz` tak, żeby każda operacja na kolejce była O(1).

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:collection';

List<String> przetworz(List<String> zadania) {
  final kolejka = Queue.of(zadania);
  final log = <String>[];
  while (kolejka.isNotEmpty) {
    final z = kolejka.removeFirst(); // O(1); List.removeAt(0) byłoby O(n)
    if (z.endsWith('!')) {
      // O(1); List.insert(0, ...) przesuwa wszystkie elementy
      kolejka.addFirst('kontrola ${z.substring(0, z.length - 1)}');
    }
    log.add(z);
  }
  return log;
}

void main() {
  print(przetworz(['a', 'b!', 'c']));
}
// Oczekiwane wyjście:
// [a, b!, kontrola b, c]
```

</details>

### Ćwiczenie 4: Cache LRU na `LinkedHashMap` (Zadanie)

Zaimplementuj `class CacheLru<K, V>` o pojemności `pojemnosc` z metodami:

- `V? pobierz(K klucz)` — zwraca wartość i oznacza klucz jako ostatnio użyty,
- `void wstaw(K klucz, V wartosc)` — wstawia lub nadpisuje wartość (również oznacza klucz jako ostatnio użyty). Gdy rozmiar przekroczy pojemność, usuwa **najdawniej używany** wpis,
- `List<K> get klucze` — klucze od najdawniej do ostatnio użytego.

Wszystkie operacje mają działać w średnim O(1) i obywać się bez `LinkedList`.

| Operacje (pojemność 2) | `klucze` po operacjach |
|------------------------|------------------------|
| `wstaw(a,1)`, `wstaw(b,2)`, `pobierz(a)`, `wstaw(c,3)` | `[a, c]` (wyrzucone `b`) |

Wskazówki: w `LinkedHashMap` nadpisanie wartości nie zmienia pozycji klucza, ale usunięcie i ponowne wstawienie przenosi go na koniec. Najdawniej używany klucz to `keys.first`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
class CacheLru<K, V> {
  final int pojemnosc;
  final _wpisy = <K, V>{}; // LinkedHashMap: kolejność = kolejność użycia

  CacheLru(this.pojemnosc);

  V? pobierz(K klucz) {
    if (!_wpisy.containsKey(klucz)) return null;
    final wartosc = _wpisy.remove(klucz) as V; // remove + wstawienie = „na koniec”
    _wpisy[klucz] = wartosc;
    return wartosc;
  }

  void wstaw(K klucz, V wartosc) {
    _wpisy.remove(klucz);
    _wpisy[klucz] = wartosc;
    if (_wpisy.length > pojemnosc) {
      _wpisy.remove(_wpisy.keys.first); // najdawniej używany
    }
  }

  List<K> get klucze => _wpisy.keys.toList();
}

void main() {
  final cache = CacheLru<String, int>(2)
    ..wstaw('a', 1)
    ..wstaw('b', 2);
  print(cache.pobierz('a'));
  cache.wstaw('c', 3);
  print('${cache.klucze} b=${cache.pobierz('b')}');
  cache.wstaw('a', 10);
  cache.wstaw('d', 4);
  print('${cache.klucze} a=${cache.pobierz('a')}');
}
// Oczekiwane wyjście:
// 1
// [a, c] b=null
// [a, d] a=10
```

Rzutowanie `as V` jest potrzebne, bo `remove` zwraca `V?`. Wartością w mapie może być `null` (gdy `V` jest typem nullowalnym), dlatego obecność klucza sprawdzamy przez `containsKey`, a nie przez `!= null`.

</details>

---

**Następny moduł:** [dart:async — Timer, Zone i kontrola przepływu](03-dart-async.md)
