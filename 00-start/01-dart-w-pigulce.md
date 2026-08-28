---
id: "0.1"
title: "Dart w pigułce"
difficulty: "beginner"
section: "00-start"
prerequisites: []
---

# 0.1 Dart w pigułce

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** brak (zakładam, że programowałeś już w innym języku)
- **Cele nauki:**
  1. Zbudować mapę Darta w głowie: model wykonania, model pamięci, system typów, błędy, współbieżność i organizację kodu
  2. Zrozumieć cechy, które najczęściej zaskakują doświadczonego programistę: referencje zamiast kopii, brak wartości zerowych, `/` zwracające `double`, długość napisu w jednostkach UTF-16, wyjątki niewidoczne w sygnaturze
  3. Zrozumieć model współbieżności Darta (pętla zdarzeń, `async`/`await`, isolate'y) i wiedzieć, dlaczego `async` nie tworzy wątku
  4. Wiedzieć, w którym module samouczka szukać szczegółów każdego tematu i jak uruchamiać przykłady

## W pigułce

| Cecha | W Darcie | Na co uważać |
|-------|----------|--------------|
| Wykonanie | JIT na maszynie wirtualnej (rozwój), AOT do natywnej binarki (produkcja), JS/Wasm (web) | `int` na webie ma tylko 53 bity precyzji |
| Pamięć | wszystko jest obiektem, zmienne trzymają referencje, GC | `b = a` dla listy lub obiektu to alias, nie kopia; `==` domyślnie porównuje tożsamość |
| Inicjalizacja | brak wartości zerowych; kompilator sprawdza przypisanie przed odczytem | brakujący klucz mapy daje `null`, nie `0` |
| Typy | statyczne, z inferencją; sound null safety (`String` vs `String?`) | generyki są reifikowane i kowariantne |
| Liczby i napisy | `int` 64-bitowy, `double`, napisy w UTF-16 | `/` zawsze daje `double`; `length` liczy jednostki UTF-16 |
| Błędy | wyjątki: `Exception` (do obsłużenia) i `Error` (błąd programisty) | sygnatura nie mówi, co funkcja rzuca |
| OOP | klasy, pojedyncze dziedziczenie, mixiny, interfejsy nominalne, `sealed` | typ spełnia interfejs tylko po jawnym `implements` |
| Współbieżność | jeden wątek na isolate, pętla zdarzeń, `async`/`await`, isolate'y do równoległości | `async` nie tworzy wątku; ciężka pętla blokuje wszystko |
| Organizacja kodu | biblioteka = plik, `_nazwa` = prywatne w pliku, pakiety z pub.dev | prywatność obejmuje plik, nie katalog |

Czego w Darcie **nie ma**: wskaźników i struktur wartościowych, wartości zerowych, typów bez znaku i mniejszych typów całkowitych jako typów skalarnych, `goto`, deklarowania rzucanych wyjątków w sygnaturze.

## Jak korzystać z tego samouczka

Każdy blok kodu ```` ```dart ```` w samouczku to kompletny program, sprawdzony na **Dart 3.14**. Zapisz go do pliku i uruchom:

```bash
dart run przyklad.dart                   # kompiluje w locie i uruchamia
dart run --enable-asserts przyklad.dart  # włącza `assert` (domyślnie wyłączone!)
```

Konwencje, które zobaczysz w blokach kodu:

- `// Oczekiwane wyjście:` — pod spodem dokładnie to, co program wypisze. Gdy wynik zależy od czasu lub maszyny, zobaczysz `// Przykładowe wyjście`.
- `// ❌ BŁĄD KOMPILACJI — ...` w pierwszej linii — kod celowo niepoprawny, z prawdziwym komunikatem analizatora. Zwykle zaraz pod nim jest wersja `// ✅ POPRAWNIE`.
- `// Plik: lib/src/...` — fragment wieloplikowego projektu (moduły 0.2, 9.1, 11.1, 12.1). Tego nie uruchomisz jako pojedynczego pliku; zbuduj projekt według opisu w module.

Zamiast lokalnego SDK możesz użyć [DartPad](https://dartpad.dev) w przeglądarce. Pamiętaj jednak, że DartPad kompiluje do JavaScriptu: nie ma tam `dart:io` (pliki, procesy) ani isolate'ów. Przykłady z modułów 8.4 i 10.4 uruchamiaj lokalnie. Instalację SDK i narzędzia opisuje [następny moduł](02-narzedzia-i-projekt.md).

## Model wykonania: JIT, AOT i wiele platform

Dart ma kilka trybów kompilacji i wszystkie są w codziennym użyciu:

| Tryb | Polecenie | Do czego |
|------|-----------|----------|
| **JIT** (kompilacja w locie na maszynie wirtualnej Dart VM) | `dart run plik.dart` | rozwój: szybki start, hot reload we Flutterze, debugger |
| **AOT** (kompilacja z wyprzedzeniem do kodu maszynowego) | `dart compile exe bin/app.dart` | produkcja: jedna natywna binarka, szybki start, brak VM |
| **JavaScript / WebAssembly** | `dart compile js`, `dart compile wasm` | przeglądarka (Flutter Web, aplikacje webowe) |

`dart compile exe` daje samodzielny plik wykonywalny z wbudowanym runtime'em i GC. Warto wiedzieć, że:

- binarka nie jest w pełni statyczna — linkuje się dynamicznie z libc systemu,
- kompilacja skrośna istnieje, ale tylko do Linuksa (`--target-os=linux --target-arch=x64|arm64|...`); binarki dla Windows czy macOS budujesz na tych systemach,
- binarka „hello world” waży kilka MB, bo zawiera runtime.

> **We Flutterze:** ten podział jest odczuwalny na co dzień. W trybie debug aplikacja działa na JIT, co umożliwia hot reload (podmianę kodu bez restartu, w ułamku sekundy). Wersja release (`flutter build apk/ipa`) jest kompilowana AOT do kodu maszynowego ARM — dlatego aplikacje Fluttera startują szybko, mimo że w trakcie pracy korzystasz z maszyny wirtualnej.

## Model pamięci: wszystko jest obiektem, zmienne trzymają referencje

To fundament, od którego zależy większość innych zachowań:

- **wszystko jest obiektem** — także `int`, `double`, `bool`, funkcje i `null`,
- zmienna przechowuje **referencję** do obiektu; nie ma struktur wartościowych ani wskaźników (`*`, `&`),
- przypisanie i przekazanie do funkcji kopiują referencję, nigdy obiekt,
- pamięcią zarządza GC (pokoleniowy, z bardzo krótkimi pauzami — projektowany pod 60/120 klatek na sekundę we Flutterze).

```dart
class Konto {
  int saldo;
  Konto(this.saldo);
}

void doladuj(Konto k) {
  k.saldo += 10; // zmienia obiekt wywołującego
  k = Konto(0); // zmienia tylko lokalną zmienną k
}

void main() {
  final a = Konto(100);
  final b = a; // kopia REFERENCJI — a i b to ten sam obiekt
  b.saldo += 50;
  print(a.saldo);

  doladuj(a);
  print(a.saldo);

  final lista1 = [1, 2, 3];
  final lista2 = lista1; // ta sama lista
  final kopia = [...lista1]; // nowa lista (płytka kopia)
  lista2.add(4);
  print('$lista1 $kopia');
}
// Oczekiwane wyjście:
// 150
// 160
// [1, 2, 3, 4] [1, 2, 3]
```

Każda zmienna typu klasowego zachowuje się jak wskaźnik, tylko bez specjalnej składni. Funkcja, która dostała obiekt, może go zmienić i wywołujący to zobaczy. Przypisanie nowego obiektu do parametru (`k = Konto(0)`) nie zmienia niczego poza funkcją.

Skoro `int` też jest obiektem, czy `var x = 1; var y = x; y++;` zmieni `x`? Nie. Liczby, napisy, `bool` i `null` są **niezmienne** (immutable). `y++` nie modyfikuje obiektu `1`, tylko przypisuje do `y` nowy obiekt `2`. Aliasowanie ma znaczenie wyłącznie dla obiektów zmiennych: list, map, zbiorów i instancji twoich klas.

> **Pułapka:** zwrócenie wewnętrznej listy (`List<int> get elementy => _elementy;`) oddaje do niej **referencję** — każdy może ją zmodyfikować i obejść logikę twojej klasy. Zwracaj kopię (`List.of(_elementy)`) albo widok tylko do odczytu (`List.unmodifiable(_elementy)`). Szczegóły: [Kolekcje: List, Set, Map i Iterable](../01-basics/05-collections.md) i [dart:collection](../10-standard-library/02-dart-collection.md).

Jeśli potrzebujesz czegoś, co zachowuje się jak wartość, użyj **rekordów** (`(x: 1, y: 2)`): są niezmienne i porównywane po polach. Omawia je [moduł 7.1](../07-records-patterns/01-records-patterns.md).

### `==` porównuje tożsamość, nie pola

Domyślne `==` dla instancji klasy sprawdza, czy to **ten sam obiekt**:

```dart
class Punkt {
  final int x;
  final int y;
  Punkt(this.x, this.y);
}

void main() {
  final a = Punkt(1, 2);
  final b = Punkt(1, 2);
  print(a == b); // dwa różne obiekty
  print((1, 2) == (1, 2)); // rekordy porównują pola
  print([1, 2] == [1, 2]); // listy też porównują tożsamość!
}
// Oczekiwane wyjście:
// false
// true
// false
```

Porównanie „po wartości” dla klasy definiujesz sam, nadpisując `==` i `hashCode` — [Dziedziczenie, interfejsy i równość obiektów](../05-oop/02-inheritance.md). Ma to znaczenie także dla kluczy map: obiekt bez własnego `==`/`hashCode` jako klucz `Map` jest rozpoznawany po tożsamości, więc drugi obiekt z tymi samymi polami nie znajdzie wpisu.

## Brak wartości zerowych

W wielu językach niezainicjalizowana zmienna dostaje wartość domyślną (`0`, `""`, `false`). Dart **nie ma wartości zerowych**. Zmienną bez inicjalizatora możesz zadeklarować, ale kompilator sprawdzi (definite assignment), że na każdej ścieżce coś do niej przypiszesz przed odczytem:

```dart
// ❌ BŁĄD KOMPILACJI — odczyt zmiennej bez przypisanej wartości
void main() {
  int licznik;
  print(licznik);
  // error: The non-nullable local variable 'licznik' must be assigned before
  // it can be used.
}
```

```dart
// ✅ POPRAWNIE
void main() {
  final oceny = {'Ala': 5};

  final ocena = oceny['Ola']; // typ int? — brak klucza to null, nie 0
  print(ocena);
  print(ocena ?? 0); // wartość domyślna podawana jawnie

  int suma; // deklaracja bez wartości jest OK...
  if (oceny.isNotEmpty) {
    suma = oceny.values.first;
  } else {
    suma = 0;
  }
  print(suma); // ...bo każda ścieżka przypisuje wartość
}
// Oczekiwane wyjście:
// null
// 0
// 5
```

To samo dotyczy pól klas: każde pole nie-nullable musi zostać zainicjalizowane w konstruktorze albo w deklaracji. Nie da się utworzyć obiektu z polami „wypełnionymi zerami”. Szczegóły: [Zmienne i typy danych](../01-basics/01-variables-types.md) (`var`, `final`, `const`, `late`) i [Klasy i konstruktory](../05-oop/01-classes-constructors.md).

> **Pułapka:** `licznik[slowo]++` nie skompiluje się, bo `licznik[slowo]` ma typ `int?` (klucz może nie istnieć). Piszesz `licznik[slowo] = (licznik[slowo] ?? 0) + 1;` albo `licznik.update(slowo, (n) => n + 1, ifAbsent: () => 1);`. Patrz ćwiczenie 2.

## Typy liczbowe

| Typ | Opis |
|-----|------|
| `int` | liczba całkowita, 64 bity ze znakiem na VM i w AOT; przepełnienie zawija się bez wyjątku |
| `double` | liczba zmiennoprzecinkowa IEEE 754, 64 bity |
| `num` | wspólny nadtyp `int` i `double` |
| mniejsze typy i typy bez znaku | brak jako typów skalarnych; do danych binarnych służą `Uint8List`, `Int32List`, `Float32List` itd. ([dart:math i dart:typed_data](../10-standard-library/06-dart-math-typed.md)) |
| znak | brak osobnego typu; punkt kodowy Unicode to `int` (patrz napisy niżej) |

```dart
void main() {
  print(7 / 2); // `/` ZAWSZE daje double
  print(7 ~/ 2); // dzielenie całkowite to osobny operator
  print(-7 ~/ 2); // obcina w stronę zera
  print(9223372036854775807 + 1); // przepełnienie zawija się

  double d = 3; // literał całkowity może być double
  final i = 3;
  final wynik = d + i; // int + double daje double
  print(wynik);
  print(i.toDouble() / 2);
}
// Oczekiwane wyjście:
// 3.5
// 3
// -3
// -9223372036854775808
// 6.0
// 1.5
```

> **Pułapka:** w wielu językach dzielenie dwóch liczb całkowitych daje liczbę całkowitą. W Darcie `suma / n` daje `double` i próba przypisania wyniku do `int` kończy się błędem kompilacji. Do dzielenia całkowitego używaj `~/`. Niejawnej konwersji `int`→`double` nie ma dla zmiennych (`double b = i;` to błąd), tylko dla literałów.

Na platformie web (`dart compile js`, Flutter Web) `int` jest liczbą JavaScriptu i precyzyjnie reprezentuje tylko 53 bity. Kod mobilny i serwerowy tego nie dotyczy. Więcej: [Zmienne i typy danych](../01-basics/01-variables-types.md) i [Operatory](../01-basics/02-operators.md).

## Napisy: UTF-16

`String` w Darcie jest niezmienny i wewnętrznie jest ciągiem **jednostek kodowych UTF-16**. `length` liczy właśnie je — ani bajty, ani znaki widoczne dla człowieka.

```dart
import 'dart:convert';

void main() {
  const miasto = 'Łódź';
  print(miasto.length); // jednostki UTF-16
  print(utf8.encode(miasto).length); // bajty UTF-8 (np. rozmiar w pliku)

  const kciuk = '👍';
  print(kciuk.length); // emoji spoza BMP to DWIE jednostki UTF-16
  print(kciuk.runes.length); // punkty kodowe Unicode

  final imie = 'Ala';
  // interpolacja napisów:
  print('Witaj, $imie! Długość: ${imie.length}');
}
// Oczekiwane wyjście:
// 4
// 7
// 2
// 1
// Witaj, Ala! Długość: 3
```

Punkty kodowe (jako `int`) daje `s.runes`, bajty — `utf8.encode` (przydaje się przy plikach i sieci). Napisy składane w pętli budujesz w `StringBuffer`. Pełny opis: [Napisy i Unicode](../01-basics/04-strings.md).

## Sound null safety

`null` to w wielu językach najczęstsze źródło błędów w działaniu programu: kompilator nie odróżnia „referencji, która na pewno coś wskazuje” od „referencji, która może być pusta”. Dart to rozróżnia w systemie typów:

- typ `String` **nigdy** nie zawiera `null`; typ `String?` może go zawierać,
- kompilator nie pozwoli wywołać metody na `String?` bez sprawdzenia, a po `if (x != null)` sam „awansuje” (promotes) typ zmiennej do `String`,
- operatory `?.`, `??`, `??=` i `!` skracają typowe sprawdzenia,
- gwarancja jest „sound” — jeśli typ mówi `String`, w runtime nie pojawi się tam `null`.

Cena: tam, gdzie wartość może nie istnieć, musisz to jawnie zapisać w typie i obsłużyć. Szczegóły: [Null safety](../01-basics/03-null-safety.md).

## Błędy: wyjątki

Dart zgłasza błędy **wyjątkami** (exceptions): funkcja rzuca błąd przez `throw`, a wywołujący łapie go w `try`/`catch` — albo pozwala mu przelecieć wyżej. Wyniku nie trzeba opakowywać w parę „(wartość, błąd)”.

```dart
int parsujPort(String s) {
  final port = int.tryParse(s);
  if (port == null || port < 1 || port > 65535) {
    throw FormatException('niepoprawny port', s);
  }
  return port; // „szczęśliwa ścieżka” zwraca samą wartość
}

void main() {
  for (final s in ['8080', 'abc']) {
    try {
      print('port: ${parsujPort(s)}');
    } on FormatException catch (e) {
      print('błąd: ${e.message} (${e.source})');
    } finally {
      print('sprawdzono "$s"'); // wykonuje się zawsze, także po wyjątku
    }
  }
}
// Oczekiwane wyjście:
// port: 8080
// sprawdzono "8080"
// błąd: niepoprawny port (abc)
// sprawdzono "abc"
```

| Sytuacja | W Darcie |
|----------|----------|
| spodziewany problem (zły format, brak pliku, brak sieci) | `Exception` (`FormatException`, `IOException`...) — łap i obsługuj |
| błąd programisty (indeks poza zakresem, zły stan, zły argument) | `Error` (`RangeError`, `StateError`, `ArgumentError`, `TypeError`...) — nie łap, popraw kod |
| sprzątanie zasobów | `finally` (działa na końcu bloku `try`) |
| obsługa tylko wybranego rodzaju błędu | `on TypWyjatku catch (e)` |
| opakowanie błędu z niższej warstwy | własna klasa wyjątku z polem `cause` albo `Error.throwWithStackTrace` |

> **Pułapka:** sygnatura funkcji **nie mówi**, czy funkcja rzuca wyjątek — Dart nie ma deklaracji rzucanych wyjątków. Musisz to wyczytać z dokumentacji. Jeśli chcesz błędy jako wartości widoczne w typie, możesz zbudować typ `Wynik` z klasy `sealed` — pokazuje to moduł 4.1.

Szczegóły: [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md), [Asercje](../04-errors/02-assert.md) i — dla kodu asynchronicznego — [Błędy w kodzie asynchronicznym](../08-async/03-async-errors.md).

## Klasy, mixiny i interfejsy

Dart jest językiem obiektowym z klasami:

| Konstrukcja | W Darcie |
|-------------|----------|
| typ z danymi i zachowaniem | `class Konto { ...pola...; void wplac(...) {...} }` — metody wewnątrz klasy |
| tworzenie obiektów | konstruktory: zwykły, nazwane (`Konto.puste()`), `factory`, `const` |
| dziedziczenie | `extends` — jedna klasa bazowa, metody wirtualne, `@override` |
| współdzielenie zachowania | mixiny `with` — klasa może mieć ich kilka |
| interfejsy | `implements` — każda klasa jest też interfejsem |
| prywatność | `_pole` — prywatne w bibliotece (pliku) |
| właściwości | gettery/settery (`int get saldo => _saldo;`) wyglądające jak pola |
| operatory | przeciążanie (`operator +`, `operator ==`) |
| stałe obiekty | `const` — głęboko niezmienne obiekty tworzone w czasie kompilacji |

Mixiny „wklejają” pola i metody do klasy bez budowania hierarchii. Dziedziczenie (`extends`) daje polimorfizm: wywołanie przez typ bazowy trafia do wersji z podklasy. Moduły: [Klasy i konstruktory](../05-oop/01-classes-constructors.md), [Dziedziczenie, interfejsy i równość obiektów](../05-oop/02-inheritance.md), [Mixiny](../05-oop/03-mixins.md), [Typy wyliczeniowe (enum)](../05-oop/04-enums.md), [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md).

### Interfejsy są nominalne

Typ implementuje interfejs **tylko wtedy, gdy to zadeklaruje** słowem `implements` (typowanie nominalne). Samo posiadanie metod o pasujących nazwach i typach nie wystarcza — inaczej niż w językach, gdzie interfejs spełnia się niejawnie.

```dart
// ❌ BŁĄD KOMPILACJI — Dart nie ma interfejsów strukturalnych
abstract interface class Opisywalny {
  String opis();
}

class Kot {
  String opis() => 'kot'; // ma metodę, ale nie deklaruje interfejsu
}

void pokaz(Opisywalny o) => print(o.opis());

void main() {
  pokaz(Kot());
  // error: The argument type 'Kot' can't be assigned to the parameter type
  // 'Opisywalny'.
}
```

```dart
// ✅ POPRAWNIE
abstract interface class Opisywalny {
  String opis();
}

class Kot implements Opisywalny {
  @override
  String opis() => 'kot';
}

void pokaz(Opisywalny o) => print(o.opis());

void main() {
  pokaz(Kot());
}
// Oczekiwane wyjście:
// kot
```

Konsekwencja praktyczna: obcy typ z biblioteki nie zacznie implementować twojego interfejsu. Trzeba go opakować (adapter). [Rozszerzenie](../09-libraries/02-extensions.md) doda do niego metody, ale nie sprawi, że typ zacznie implementować interfejs.

### `sealed` i wyczerpujący `switch`

Klasa `sealed` to typ sumowy: kompilator zna wszystkie podtypy i sprawdza, czy `switch` obsłużył każdy z nich. Zapomniana gałąź to błąd kompilacji, nie cichy `default`. To jedno z najczęściej używanych narzędzi w nowoczesnym Darcie i we Flutterze (stany ekranu, zdarzenia). Moduły: [Switch i dopasowywanie wzorców](../02-control-flow/02-switch-patterns.md), [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md), [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md).

## Generyki

```dart
class Pudelko<T> {
  final T wartosc;
  Pudelko(this.wartosc);

  // metoda z WŁASNYM parametrem typu
  Pudelko<R> mapuj<R>(R Function(T) f) => Pudelko(f(wartosc));
}

void main() {
  final p = Pudelko(21).mapuj((x) => 'wynik: ${x * 2}');
  print(p.wartosc);

  // generyki są reifikowane: typ argumentu istnieje w runtime
  final liczby = <int>[1, 2];
  final Object cos = liczby;
  print(cos is List<String>); // sprawdzenie z pełnym typem argumentu
  print(liczby.runtimeType);

  // kowariancja: List<int> jest podtypem List<Object>...
  final List<Object> obiekty = liczby;
  try {
    obiekty.add('trzy'); // ...więc ta pomyłka wychodzi dopiero w runtime
  } on TypeError {
    print('TypeError: nie można dodać String do List<int>');
  }
}
// Oczekiwane wyjście:
// wynik: 42
// false
// List<int>
// TypeError: nie można dodać String do List<int>
```

| Cecha | W Darcie | Uwagi |
|-------|----------|-------|
| Metody generyczne | tak, także w klasach (`mapuj<R>`) | |
| Typ argumentu w runtime | jest (`is List<int>`) | generyki są reifikowane, typ nie jest wymazywany |
| Wariancja | klasy generyczne są kowariantne | błędne `add` wykrywa sprawdzenie w runtime, nie kompilator |
| Ograniczenia | górne ograniczenie `T extends Comparable<T>` | brak unii typów |

Moduły: [Klasy generyczne](../06-generics/01-generic-classes.md), [Metody generyczne, ograniczenia i wariancja](../06-generics/02-methods-constraints.md).

## Współbieżność: pętla zdarzeń, async/await i isolate'y

To obszar, w którym intuicje z innych języków zawodzą najczęściej.

**Kod Darta w obrębie jednego isolate'u wykonuje się w jednym wątku.** Nie ma współdzielonej pamięci między wątkami, więc nie ma wyścigów danych (data races) ani muteksów. Operacje wejścia-wyjścia (pliki, sieć, timery) są nieblokujące: zlecasz je i dostajesz `Future` (obietnicę wyniku). Kiedy wynik jest gotowy, pętla zdarzeń (event loop) wywołuje dalszą część twojego kodu.

`async`/`await` to składnia do pisania takiego kodu „po kolei”. **`async` nie tworzy wątku**: wywołanie funkcji `async` wykonuje ją synchronicznie aż do pierwszego `await`, a dopiero tam funkcja oddaje sterowanie.

```dart
Future<void> pracuj(String nazwa) async {
  print('$nazwa: start'); // wykonuje się od razu, synchronicznie
  await Future<void>.delayed(Duration.zero); // tu oddajemy sterowanie
  print('$nazwa: koniec');
}

Future<void> main() async {
  final a = pracuj('A'); // brak await = „odpal i idź dalej”
  final b = pracuj('B');
  print('main: obie wywołane');
  await Future.wait([a, b]); // czekamy na obie
  print('main: koniec');
}
// Oczekiwane wyjście:
// A: start
// B: start
// main: obie wywołane
// A: koniec
// B: koniec
// main: koniec
```

Konsekwencja: **ciężkie obliczenia blokują wszystko**. Pętla licząca przez sekundę zatrzyma timery, obsługę sieci i — we Flutterze — rysowanie interfejsu.

```dart
import 'dart:async';

void main() {
  Timer(Duration.zero, () => print('timer')); // gotowy „od razu”...
  var suma = 0;
  for (var i = 0; i < 50000000; i++) {
    suma += i;
  }
  print('pętla skończona: $suma'); // ...ale musi poczekać na koniec pętli
}
// Oczekiwane wyjście:
// pętla skończona: 1249999975000000
// timer
```

Do prawdziwej równoległości służą **isolate'y**: osobne wątki z **osobnymi stertami**, które komunikują się wyłącznie przez przesyłanie wiadomości (kopiowanych). Isolate jest ciężki (osobna sterta, osobny GC), więc tworzysz ich kilka, nie tysiące.

```dart
import 'dart:isolate';

int fib(int n) => n < 2 ? n : fib(n - 1) + fib(n - 2);

Future<void> main() async {
  // dwa obliczenia równolegle, na dwóch rdzeniach
  final wyniki = await Future.wait([
    Isolate.run(() => fib(30)),
    Isolate.run(() => fib(31)),
  ]);
  print(wyniki);
}
// Oczekiwane wyjście:
// [832040, 1346269]
```

`Stream<T>` to asynchroniczna sekwencja wartości: zdarzenia, kolejne porcje danych, komunikaty. Najprościej utworzyć go generatorem `async*`:

```dart
Stream<int> licz(int n) async* {
  for (var i = 1; i <= n; i++) {
    yield i; // wyślij wartość do słuchacza
  } // koniec funkcji zamyka strumień
}

Future<void> main() async {
  await for (final x in licz(3)) {
    print(x); // pętla czeka na kolejne wartości
  }
}
// Oczekiwane wyjście:
// 1
// 2
// 3
```

| Potrzeba | W Darcie |
|----------|----------|
| czekanie na I/O bez blokowania | `async`/`await`, `Future` |
| kilka operacji I/O naraz | wywołania bez `await` + `Future.wait([...])` |
| obliczenia CPU równolegle | `Isolate.run(f)` |
| sekwencja wartości w czasie | `Stream<T>` + `await for` |
| ręczne wysyłanie wartości do strumienia | `StreamController<T>`, `controller.add(v)` |
| czekanie na pierwszy z wielu wyników | `Future.any`, łączenie strumieni, `StreamSubscription` |
| anulowanie | `subscription.cancel()`, flagi anulowania, `Completer` |
| opóźnienie, zadanie cykliczne | `Future.delayed`, `Timer`, `Timer.periodic` |
| muteks | zbędny w jednym isolacie (brak współdzielonej pamięci) |

Moduły: [Event loop, Future i async/await](../08-async/01-async-await.md), [Strumienie (Stream) i async*](../08-async/02-streams.md), [Błędy w kodzie asynchronicznym](../08-async/03-async-errors.md), [Isolate'y — prawdziwa równoległość](../08-async/04-isolates.md), [dart:async — Timer, Zone i kontrola przepływu](../10-standard-library/03-dart-async.md).

> **We Flutterze:** cały interfejs działa w głównym isolacie. Każde `await` na sieci jest w porządku (UI dalej się rysuje), ale parsowanie 10 MB JSON-a w głównym isolacie zamrozi ekran. Wtedy używasz `Isolate.run` (we Flutterze także `compute`).

## Biblioteki, pakiety i prywatność

| Pojęcie | W Darcie |
|---------|----------|
| jednostka kodu i prywatności | **biblioteka = plik** `.dart` |
| pakiet | katalog z manifestem `pubspec.yaml` |
| zablokowane wersje zależności | `pubspec.lock` (patrz moduł 0.2) |
| rejestr pakietów | [pub.dev](https://pub.dev) |
| widoczność | **`_nazwa` = prywatne w bibliotece (pliku)**, reszta publiczna |
| import z pakietu | `import 'package:y/y.dart';` |
| alias i filtrowanie importu | `import '...' as z;` oraz `show`/`hide` |
| kod wewnętrzny pakietu | konwencja `lib/src/` (technicznie dostępne, ale „nie importuj”) |
| program wykonywalny | `bin/app.dart` z funkcją `main` |
| inicjalizacja zmiennych globalnych | leniwa, przy pierwszym użyciu; nie ma kodu inicjalizującego bibliotekę przy starcie |

> **Pułapka:** prywatność jest na poziomie **pliku**, nie katalogu. Dwie klasy w różnych plikach tego samego katalogu nie widzą nawzajem swoich pól `_`. Kod, który ma współdzielić prywatne szczegóły, musi leżeć w jednym pliku (albo w częściach jednej biblioteki — `part`).

Moduły: [Narzędzia i struktura projektu](02-narzedzia-i-projekt.md), [Biblioteki, pakiety i widoczność](../09-libraries/01-libraries-packages.md).

## Narzędzia

Całe SDK obsługujesz jednym poleceniem `dart` z podkomendami: `run` (uruchamianie), `compile` (binarki, JS, Wasm), `analyze` (kompilator i linter), `format` (jeden obowiązujący styl, bez opcji do dyskusji), `fix` (automatyczne poprawki), `test` (testy z `package:test`) i `pub` (zależności). Do profilowania służy DevTools. Wszystko to opisuje [moduł 0.2](02-narzedzia-i-projekt.md).

## Ściągawka: gdzie czego szukać

| Zadanie / pojęcie | W Darcie | Moduł |
|-------------------|----------|-------|
| zmienna z inferencją typu | `var x = 1;` / `int x = 1;` | [1.1](../01-basics/01-variables-types.md) |
| stała | `const pi = 3.14;` (czas kompilacji), `final` (wartość z runtime'u) | [1.1](../01-basics/01-variables-types.md) |
| zmienna bez wartości początkowej | inicjalizacja obowiązkowa przed odczytem, `late` | [1.1](../01-basics/01-variables-types.md) |
| wartość, której może nie być | `T?`, `?.`, `??`, `!` | [1.3](../01-basics/03-null-safety.md) |
| formatowanie napisów | interpolacja `'$s ma $n'`, `${wyrażenie}` | [1.4](../01-basics/04-strings.md) |
| lista dynamiczna | `[1, 2]`, `lista.add(3)` | [1.5](../01-basics/05-collections.md) |
| mapa | `<String, int>{}` | [1.5](../01-basics/05-collections.md) |
| odczyt klucza, którego może nie być | `final v = m[k]; if (v != null) ...` lub `m.containsKey(k)` | [1.5](../01-basics/05-collections.md) |
| zbiór | `Set<T>`, `{1, 2}` | [1.5](../01-basics/05-collections.md) |
| iteracja z indeksem | `for (final (i, v) in s.indexed)` | [1.5](../01-basics/05-collections.md) |
| pętla po elementach | `for (final v in s)` | [2.1](../02-control-flow/01-conditionals-loops.md) |
| rozgałęzienie po wielu przypadkach | `switch` (instrukcja i wyrażenie) + wzorce | [2.2](../02-control-flow/02-switch-patterns.md) |
| deklaracja funkcji | `int f(int a, String b)` | [3.1](../03-functions/01-declarations-params.md) |
| wiele opcjonalnych ustawień | parametry nazwane `{required int a, int b = 0}` | [3.1](../03-functions/01-declarations-params.md) |
| zwrócenie kilku wartości | rekord `(int, int)` | [3.1](../03-functions/01-declarations-params.md), [7.1](../07-records-patterns/01-records-patterns.md) |
| funkcja, która może się nie udać | wyjątek (`throw`) albo typ `sealed` w stylu `Wynik` — **nie** rekord `(int, String?)` | [4.1](../04-errors/01-exceptions.md), [5.5](../05-oop/05-class-modifiers.md) |
| funkcja anonimowa | `(int x) => ...` / `(x) { ... }` | [3.2](../03-functions/02-lambdas-typedef.md) |
| nazwany typ funkcji | `typedef Handler = void Function(int);` | [3.2](../03-functions/02-lambdas-typedef.md) |
| leniwa sekwencja | `Iterable` + `sync*`/`yield` | [3.4](../03-functions/04-generators.md) |
| zgłoszenie błędu | `throw Exception` / `throw Error` | [4.1](../04-errors/01-exceptions.md) |
| sprzątanie zasobów | `try`/`finally` | [4.1](../04-errors/01-exceptions.md) |
| własny typ z metodami | `class T { ... }` | [5.1](../05-oop/01-classes-constructors.md) |
| ponowne użycie zachowania | `extends` / `with` (mixin) | [5.2](../05-oop/02-inheritance.md), [5.3](../05-oop/03-mixins.md) |
| kontrakt (interfejs) | `implements` (nominalny) | [5.2](../05-oop/02-inheritance.md) |
| skończony zbiór wartości | `enum` (z polami i metodami) | [5.4](../05-oop/04-enums.md) |
| typ sumowy | `sealed class` | [5.5](../05-oop/05-class-modifiers.md) |
| funkcja generyczna | `R mapuj<T, R>(...)`, także w metodach | [6.2](../06-generics/02-methods-constraints.md) |
| lekka struktura danych bez klasy | rekord `(x: 1, y: 2)` | [7.1](../07-records-patterns/01-records-patterns.md) |
| rozgałęzienie po typie i kształcie danych | `switch (x) { case int n: ... case Kot(): ... }` | [2.2](../02-control-flow/02-switch-patterns.md) (wzorce typów), [7.1](../07-records-patterns/01-records-patterns.md) (wzorce obiektowe) |
| operacje I/O bez blokowania | `async`/`await`, `Future` | [8.1](../08-async/01-async-await.md) |
| sekwencja zdarzeń w czasie | `Stream<T>` | [8.2](../08-async/02-streams.md) |
| równoległe obliczenia CPU | `Isolate.run` | [8.4](../08-async/04-isolates.md) |
| widoczność | `publiczne` / `_prywatne` | [9.1](../09-libraries/01-libraries-packages.md) |
| nowe metody dla cudzego typu | rozszerzenia `extension` | [9.2](../09-libraries/02-extensions.md) |
| data i czas | `DateTime`, `Duration` | [10.1](../10-standard-library/01-dart-core.md) |
| pliki, procesy, HTTP | `dart:io` | [10.4](../10-standard-library/04-dart-io.md) |
| JSON | `dart:convert` + ręczne `fromJson`/`toJson` | [10.5](../10-standard-library/05-dart-convert.md) |
| testy | `dart test`, `package:test` | [11.1](../11-testing/01-testing.md) |

Konstrukcje, które zobaczysz wcześnie, a które mogą być nowe: kaskady (`obiekt..a = 1..b = 2`), `collection if`/`for` wewnątrz literałów list, gettery/settery, `late`, `const` konstruktory, przeciążanie operatorów.

## Mapa samouczka

Samouczek jest ułożony tak, żeby każdy moduł korzystał tylko z rzeczy już omówionych:

1. **Start (0.x)** — ten moduł i [narzędzia](02-narzedzia-i-projekt.md).
2. **Podstawy (1.x)** — zmienne, operatory, null safety, napisy, kolekcje. Przeczytaj uważnie 1.3 (null safety) i 1.5 (kolekcje i `Iterable` — leniwość `Iterable` potrafi zaskoczyć).
3. **Przepływ sterowania (2.x)** — pętle krótko (składnia z rodziny C), `switch` i wzorce dokładniej.
4. **Funkcje (3.x)** — parametry nazwane i opcjonalne, lambdy, domknięcia, generatory.
5. **Błędy (4.x)** — wyjątki, asercje.
6. **OOP (5.x)** — klasy, dziedziczenie, mixiny, enumy, `sealed`. Najobszerniejsza część samouczka.
7. **Generyki (6.x)** i **rekordy/wzorce (7.x)**.
8. **Asynchroniczność (8.x)** — kluczowa przed Flutterem.
9. **Biblioteki i rozszerzenia (9.x)**, **biblioteka standardowa (10.x)**.
10. **Testy (11.1)**, **projekt końcowy (12.1)**, **przejście do Fluttera (13.1)**.

Jeśli masz mało czasu i celujesz we Fluttera, minimum to: 1.1–1.5, 3.1–3.3, 4.1, 5.1–5.5, 7.1, 8.1–8.2, a potem [13.1](../13-next/01-dart-to-flutter.md).

## Podsumowanie

- Dart działa w kilku trybach: JIT (`dart run`, hot reload), AOT (`dart compile exe` — natywna binarka) oraz kompilacja do JS i WebAssembly.
- Wszystko jest obiektem, a zmienne trzymają referencje: `b = a` dla listy lub obiektu klasy to alias, nie kopia. Nie ma struktur wartościowych ani wskaźników; najbliżej wartości są rekordy. Pamięcią zarządza GC.
- `==` na obiektach domyślnie porównuje tożsamość, nie pola.
- Nie ma wartości zerowych: zmienne i pola muszą być zainicjalizowane, a brakujący klucz mapy daje `null`.
- `int` jest 64-bitowy i bez wariantu bez znaku, `/` zawsze daje `double`, `~/` dzieli całkowicie. `String.length` liczy jednostki UTF-16.
- Null safety jest „sound”: `String` nigdy nie zawiera `null`, `String?` trzeba sprawdzić.
- Błędy to wyjątki: `Exception` obsługujesz, `Error` oznacza błąd w kodzie; `finally` sprząta. Sygnatura nie mówi, co funkcja rzuca.
- Klasy z pojedynczym dziedziczeniem, mixiny, interfejsy nominalne (`implements`) i `sealed` z wyczerpującym `switch`. Generyki są reifikowane i kowariantne, metody mogą mieć parametry typu.
- Kod w isolacie jest jednowątkowy; `async` nie tworzy wątku. I/O jest nieblokujące, obliczenia CPU przenosisz do `Isolate.run`, sekwencje zdarzeń to `Stream`.
- Biblioteka = plik, `_` = prywatne w pliku, zależności w `pubspec.yaml`, narzędzia w jednym poleceniu `dart`.

## Ćwiczenia

### Ćwiczenie 1: Kopia czy alias? (Przewidź wynik)

Co wypisze ten program? Zastanów się nad każdą linią, zanim spojrzysz na odpowiedź.

```dart
void dodajBonus(List<int> punkty, int bonus) {
  punkty.add(bonus);
  bonus = 0;
}

void main() {
  final a = [10, 20];
  final b = a;
  var bonus = 5;
  dodajBonus(b, bonus);
  print('$a $bonus');
  print(7 / 2 == 3);
  print([1] == [1]);
}
// Oczekiwane wyjście:
// [10, 20, 5] 5
// false
// false
```

<details>
<summary>Odpowiedź</summary>

- `b = a` kopiuje referencję, więc `a` i `b` to ta sama lista. Funkcja dostaje kolejną referencję do niej i `add` zmienia tę jedyną listę: `[10, 20, 5]`. Zmiana jest widoczna u wywołującego zawsze, niezależnie od rozmiaru czy pojemności listy.
- `bonus = 0` wewnątrz funkcji zmienia tylko lokalny parametr; `bonus` w `main` dalej wynosi `5`.
- `7 / 2` to `3.5` (typ `double`), więc porównanie z `3` daje `false`. Dzielenie całkowite to `7 ~/ 2`.
- `[1] == [1]` to dwie różne listy, a `==` dla list porównuje tożsamość — `false`. Do porównania zawartości służy np. `listEquals` z Fluttera albo `ListEquality` z `package:collection`; w testach `expect` porównuje głęboko (moduł 11.1).

</details>

### Ćwiczenie 2: Licznik słów (Znajdź błąd)

Ktoś przyzwyczajony do języków z wartościami domyślnymi napisał licznik słów. Kod się nie kompiluje. Dlaczego i jak go poprawić?

```dart
// ❌ BŁĄD KOMPILACJI — znajdź przyczynę
void main() {
  final licznik = <String, int>{};
  for (final slowo in 'ala ma kota a kot ma ale'.split(' ')) {
    licznik[slowo]++;
  }
  print(licznik);
}
```

<details>
<summary>Odpowiedź</summary>

W językach, w których brakujący klucz zwraca wartość domyślną `0`, `m[k]++` działa. W Darcie `licznik[slowo]` ma typ `int?` — dla brakującego klucza to `null`, a na `null` nie można wykonać `+ 1`. Analizator zgłasza: `The method '+' can't be unconditionally invoked because the receiver can be 'null'.`

Wartość domyślną trzeba podać jawnie:

```dart
void main() {
  final licznik = <String, int>{};
  for (final slowo in 'ala ma kota a kot ma ale'.split(' ')) {
    licznik[slowo] = (licznik[slowo] ?? 0) + 1;
    // albo: licznik.update(slowo, (n) => n + 1, ifAbsent: () => 1);
  }
  print(licznik);
}
// Oczekiwane wyjście:
// {ala: 1, ma: 2, kota: 1, a: 1, kot: 1, ale: 1}
```

Zwróć uwagę na jeszcze jedną cechę: mapa literałowa w Darcie (`LinkedHashMap`) **zachowuje kolejność wstawiania**, więc wynik jest deterministyczny. W wielu językach kolejność iteracji po mapie haszującej jest nieokreślona.

</details>

### Ćwiczenie 3: Kto pierwszy? (Przewidź wynik)

Łatwo przeczytać `pobierz('X')` bez `await` jako „uruchom w osobnym wątku”. W jakiej kolejności pojawią się linie?

```dart
Future<String> pobierz(String co) async {
  print('pobieram $co');
  await Future<void>.delayed(Duration(milliseconds: co == 'A' ? 20 : 10));
  print('mam $co');
  return co;
}

Future<void> main() async {
  print('start');
  final a = pobierz('A');
  final b = await pobierz('B');
  print('b = $b');
  print('a = ${await a}');
}
// Oczekiwane wyjście:
// start
// pobieram A
// pobieram B
// mam B
// b = B
// mam A
// a = A
```

<details>
<summary>Odpowiedź</summary>

1. `start` — zwykły kod synchroniczny.
2. `pobierz('A')` wykonuje się **synchronicznie** aż do pierwszego `await`, więc `pobieram A` pojawia się od razu. Dopiero na `await` funkcja oddaje sterowanie i zwraca niezakończony `Future`.
3. `pobierz('B')` — tak samo: `pobieram B`, potem `main` czeka (`await`) na wynik B.
4. Timer B (10 ms) kończy się pierwszy: `mam B`, `b = B`.
5. `await a` czeka na A, którego timer (20 ms) biegł przez cały ten czas: `mam A`, `a = A`.

Oba „pobierania” trwały równolegle w czasie, mimo że działa jeden wątek — czekanie na timer czy sieć nie zajmuje wątku. Gdyby zamiast `Future.delayed` w środku była ciężka pętla obliczeniowa, nic nie działałoby równolegle.

</details>

### Ćwiczenie 4: Średnia z walidacją (Przepisz idiomatycznie)

Poniższy kod działa, ale nie jest idiomatyczny: zwraca rekord „(wynik, błąd)” zamiast rzucać wyjątek, ręcznie konwertuje liczby na `double` i iteruje po indeksach. Przepisz go: rzuć wyjątek dla pustej listy i obsłuż go w `main`, usuń zbędne konwersje, użyj `for-in`.

```dart
(double, String?) srednia(List<int> liczby) {
  if (liczby.isEmpty) {
    return (0, 'pusta lista');
  }
  int suma = 0;
  for (int i = 0; i < liczby.length; i++) {
    suma = suma + liczby[i];
  }
  return (suma.toDouble() / liczby.length.toDouble(), null);
}

void main() {
  final List<List<int>> zbiory = [
    [1, 2, 4],
    [],
  ];
  for (int i = 0; i < zbiory.length; i++) {
    final (wynik, blad) = srednia(zbiory[i]);
    if (blad != null) {
      print('błąd: $blad');
      continue;
    }
    print(wynik.toStringAsFixed(2));
  }
}
// Oczekiwane wyjście:
// 2.33
// błąd: pusta lista
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
double srednia(List<int> liczby) {
  if (liczby.isEmpty) {
    throw ArgumentError('pusta lista');
  }
  var suma = 0;
  for (final n in liczby) {
    suma += n;
  }
  return suma / liczby.length; // `/` daje double — bez konwersji
}

void main() {
  for (final dane in [
    [1, 2, 4],
    <int>[],
  ]) {
    try {
      print(srednia(dane).toStringAsFixed(2));
    } on ArgumentError catch (e) {
      print('błąd: ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// 2.33
// błąd: pusta lista
```

Uwagi:

- `suma / liczby.length` daje `double` bez wywoływania `toDouble()`.
- Rekord `(double, String?)` zmusza każdego wywołującego do ręcznego sprawdzania błędu, a nic nie przeszkadza w użyciu „wyniku” `0` bez sprawdzenia. Wyjątek przerywa ścieżkę wykonania sam.
- Wybrałem `ArgumentError`, bo pusta lista to tu błąd wywołującego. Jeśli pusta lista jest spodziewanym przypadkiem w danych, lepiej rzucić własny `Exception` — albo w ogóle zwrócić `double?` i obsłużyć `null`. Łapanie `Error` w `main` jest tu dydaktyczne; w prawdziwym kodzie `Error` zwykle się nie łapie.
- Pusta lista wymaga tu typu (`<int>[]`). Samo `[]` ma typ `List<dynamic>`, więc cała lista zewnętrzna stałaby się `List<List<dynamic>>` i wywołanie `srednia(dane)` nie skompilowałoby się: `The argument type 'List<dynamic>' can't be assigned to the parameter type 'List<int>'.` (W wersji wyjściowej problem nie występował, bo typ zmiennej `zbiory` był podany jawnie.)
- Zamiast pętli możesz napisać `liczby.reduce((a, b) => a + b)` lub `liczby.fold(0, (a, b) => a + b)` — patrz moduł 1.5.

</details>

---

**Następny moduł:** [Narzędzia i struktura projektu](02-narzedzia-i-projekt.md)
