---
id: "5.1"
title: "Klasy i konstruktory"
difficulty: "intermediate"
section: "05-oop"
prerequisites:
  - "Null safety"
  - "Deklaracje funkcji i parametry"
  - "Wyjątki i obsługa błędów"
---

# 5.1 Klasy i konstruktory

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Null safety](../01-basics/03-null-safety.md), [Deklaracje funkcji i parametry](../03-functions/01-declarations-params.md), [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md)
- **Cele nauki:**
  1. Rozumieć model obiektów w Darcie — zwłaszcza semantykę referencji i brak wartości zerowych
  2. Stosować wszystkie rodzaje konstruktorów: generatywne z `this.pole`, listę inicjalizatorów, konstruktory nazwane, przekierowujące, `const`, `factory` oraz konstruktory główne (primary constructors, Dart 3.13)
  3. Projektować API klasy idiomatycznie: pola zamiast getterów „na zapas”, gettery i settery tam, gdzie potrzebna jest logika, funkcje najwyższego poziomu zamiast klas z samymi składowymi statycznymi
  4. Wiedzieć, że `_` oznacza prywatność w obrębie biblioteki (pliku), a nie klasy

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| klasa | `class Produkt { pola; metody }` | metody deklarujesz **wewnątrz** klasy; `this` jest niejawny |
| `var b = a;` | kopiuje **referencję** | obiekt nie jest kopiowany ani przy przypisaniu, ani przy przekazaniu do funkcji |
| pola nienullowalne | brak wartości zerowych (domyślnych) | każde pole musi zostać zainicjalizowane, inaczej kod się nie skompiluje |
| warianty tworzenia | konstruktor `Produkt(...)`, nazwany `Produkt.zJson(...)`, `factory` | brak przeciążania — warianty mają różne nazwy |
| prywatność | `_nazwa` | zasięg: **biblioteka (plik)**, nie klasa |
| pole a getter/setter | `p.cena` / `p.cena = x` | dla wywołującego wyglądają tak samo — nie pisz getterów na zapas |
| funkcje najwyższego poziomu | dozwolone | nie potrzebujesz klasy, żeby mieć funkcję |
| `a == b` | porównuje **tożsamość** | szczegóły i nadpisywanie `==` w module 5.2 |

Najważniejsze pułapki: przypisanie obiektu go nie kopiuje, a `==` na dwóch „takich samych” obiektach zwraca `false`.

---

## Pierwsza klasa

Klasa łączy w jednej deklaracji pola (stan) oraz metody (zachowanie). Obiekt tworzysz, wywołując konstruktor — bez słowa `new` (jest dozwolone, ale od Dart 2 zbędne).

```dart
class Produkt {
  // Pola instancji
  String nazwa;
  double cena;
  int stanMagazynowy;

  // Konstruktor: this.pole przypisuje argument wprost do pola
  Produkt(this.nazwa, this.cena, this.stanMagazynowy);

  // Metoda instancji — odbiorca jest niejawny (this.stanMagazynowy)
  bool czyDostepny() => stanMagazynowy > 0;

  void sprzedaj(int sztuk) {
    stanMagazynowy -= sztuk; // modyfikuje ten obiekt, nie kopię
  }
}

void main() {
  var laptop = Produkt('Laptop', 3500, 2);
  laptop.sprzedaj(2);
  print('${laptop.nazwa}: dostępny = ${laptop.czyDostepny()}');
}
// Oczekiwane wyjście:
// Laptop: dostępny = false
```

Metoda `sprzedaj` zmienia oryginalny obiekt. W Darcie nie ma metod działających na kopii — każda metoda działa na oryginale, bo obiekty są zawsze dostępne przez referencję.

### Obiekty to referencje

Moduł 1.1 pokazał to na listach; dla własnych klas obowiązuje ta sama zasada. Przypisanie i przekazanie do funkcji kopiuje referencję, a nie obiekt:

```dart
class Punkt {
  int x;
  int y;
  Punkt(this.x, this.y);
}

void przesun(Punkt p) {
  p.x += 10; // zmienia obiekt wywołującego
  p = Punkt(0, 0); // zmienia tylko lokalną zmienną p
}

void main() {
  var a = Punkt(1, 2);
  var b = a; // nie kopia, tylko druga nazwa tego samego obiektu
  b.y = 99;
  przesun(a);
  print('a = (${a.x}, ${a.y})');
}
// Oczekiwane wyjście:
// a = (11, 99)
```

> **Pułapka:** odruch „przekazuję obiekt przez wartość, więc funkcja go nie zepsuje” w Darcie nie działa. Jeśli obiekt ma nie zmieniać się pod twoimi rękami, zrób go niezmiennym (pola `final`, najlepiej konstruktor `const`) albo jawnie twórz kopie, np. metodą `kopiujZ(...)`.

---

## Pola i brak wartości zerowych

W Darcie nie ma wartości zerowych (domyślnych) dla typów nienullowalnych, więc kompilator wymaga, żeby każde pole `int`, `String` itd. dostało wartość, zanim ktokolwiek zobaczy obiekt:

```dart
// ❌ BŁĄD KOMPILACJI — pole nienullowalne bez wartości
class Licznik {
  int wartosc;
  // Błąd: Non-nullable instance field 'wartosc' must be initialized.
  // Try adding an initializer expression, or a generative constructor that
  // initializes it, or mark it 'late'.
}
```

Masz cztery wyjścia — wybierz to, które mówi prawdę o danych:

```dart
class Ustawienia {
  int wersja = 1; // 1. wartość przy deklaracji (wspólna dla wszystkich obiektów)
  final String plik; // 2. wartość z konstruktora
  String? komentarz; // 3. typ nullowalny — brak wartości jest dozwolony
  late final String naglowek; // 4. late — obiecujesz przypisać przed odczytem

  Ustawienia(this.plik) {
    naglowek = '# $plik v$wersja';
  }
}

void main() {
  var u = Ustawienia('app.conf');
  print(u.naglowek);
  print(u.komentarz);
}
// Oczekiwane wyjście:
// # app.conf v1
// null
```

`late` przenosi sprawdzenie z kompilacji do czasu wykonania: odczyt przed przypisaniem rzuca `LateInitializationError`. Używaj go oszczędnie — zwykle lepsza jest wartość z konstruktora.

Pole zainicjalizowane przy deklaracji (`final pozycje = <String>[]`) dostaje **nowy** obiekt dla każdej instancji — nie jest to wartość współdzielona przez wszystkie obiekty klasy.

### Pola nullowalne i promocja typu

Moduł 1.3 pokazał, że po `if (x != null)` zmienna lokalna jest promowana do typu nienullowalnego. Dla pól klasy to **nie działa**, jeśli pole jest publiczne lub modyfikowalne: między sprawdzeniem a użyciem wartość mogłaby się zmienić (inny kod przypisze `null`, podklasa nadpisze pole getterem zwracającym za każdym razem co innego). Kompilator nie może tego wykluczyć, więc odmawia:

```dart
// ❌ BŁĄD KOMPILACJI — publiczne pole modyfikowalne nie jest promowane
class Profil {
  String? opis;
  Profil(this.opis);

  int dlugosc() {
    if (opis != null) {
      return opis.length;
      // Błąd: The property 'length' can't be unconditionally accessed because
      // the receiver can be 'null'. Try making the access conditional (using
      // '?.') or adding a null check to the target ('!').
    }
    return 0;
  }
}
```

Od Dart 3.2 promowane są tylko **prywatne pola `final`** (bez nadpisującego gettera) — tylko one gwarantują tę samą wartość przy każdym odczycie. W pozostałych przypadkach skopiuj pole do zmiennej lokalnej albo użyj wzorca z modułu 7.1:

```dart
class Profil {
  String? opis; // publiczne, modyfikowalne
  final String? _pseudonim; // prywatne final — promowane

  Profil(this.opis, this._pseudonim);

  int dlugoscOpisu() {
    var o = opis; // kopia lokalna: od teraz nic jej nie zmieni
    if (o != null) return o.length;
    return 0;
  }

  int dlugoscOpisuWzorcem() {
    if (opis case final o?) return o.length; // to samo, krócej (moduł 7.1)
    return 0;
  }

  String pseudonim() => _pseudonim != null ? _pseudonim.toUpperCase() : '-';
}

void main() {
  var p = Profil('lubi wspinaczkę', 'kozica');
  print('${p.dlugoscOpisu()} ${p.dlugoscOpisuWzorcem()} ${p.pseudonim()}');
}
// Oczekiwane wyjście:
// 15 15 KOZICA
```

---

## Konstruktory generatywne

### `this.pole` i parametry nazwane

Formalny parametr inicjalizujący `this.pole` to skrót od „weź argument i przypisz do pola”. Działa także z parametrami nazwanymi (moduł 3.1), co przy kilku polach tego samego typu jest dużo czytelniejsze niż kolejność pozycyjna:

```dart
class Przycisk {
  final String etykieta;
  final bool wlaczony;
  final String? ikona;

  Przycisk({required this.etykieta, this.wlaczony = true, this.ikona});

  String opis() {
    var ikonaOpis = ikona == null ? '' : ' [$ikona]';
    return '"$etykieta"$ikonaOpis ${wlaczony ? 'aktywny' : 'nieaktywny'}';
  }
}

void main() {
  print(Przycisk(etykieta: 'Zapisz', ikona: 'dysk').opis());
  print(Przycisk(etykieta: 'Anuluj', wlaczony: false).opis());
}
// Oczekiwane wyjście:
// "Zapisz" [dysk] aktywny
// "Anuluj" nieaktywny
```

> **We Flutterze:** niemal każdy widżet ma konstruktor z parametrami nazwanymi i `required` (`Text('…', style: …)`, `Padding(padding: …, child: …)`). To dokładnie ten mechanizm.

Jeśli klasa nie deklaruje żadnego konstruktora, Dart dodaje niejawny konstruktor bezargumentowy `Klasa()`.

### Lista inicjalizatorów — dlaczego istnieje

Ciało konstruktora `{ ... }` wykonuje się, gdy obiekt **już istnieje** — można w nim użyć `this`, wywołać metody, przekazać obiekt dalej. Dlatego Dart wymaga, by pola `final` i nienullowalne były ustawione **wcześniej**: w parametrach (`this.pole`), przy deklaracji albo w liście inicjalizatorów po dwukropku. Gwarantuje to, że nikt nigdy nie zobaczy pola „przed inicjalizacją”.

```dart
// ❌ BŁĄD KOMPILACJI — przypisanie do pola final w ciele konstruktora
class Konto {
  final double saldo;

  // Błąd: All final variables must be initialized, but 'saldo' isn't.
  Konto(double poczatkowe) {
    saldo = poczatkowe;
    // Błąd: 'saldo' can't be used as a setter because it's final.
    // Try finding a different setter, or making 'saldo' non-final.
  }
}
```

```dart
// ✅ POPRAWNIE — lista inicjalizatorów oblicza pola przed ciałem konstruktora
class Prostokat {
  final double szerokosc;
  final double wysokosc;
  final double pole;

  Prostokat(this.szerokosc, this.wysokosc)
    : assert(szerokosc > 0 && wysokosc > 0, 'Wymiary muszą być dodatnie'),
      pole = szerokosc * wysokosc;

  @override
  String toString() => 'Prostokat(${szerokosc}x$wysokosc, pole: $pole)';
}

void main() {
  print(Prostokat(4, 3));
}
// Oczekiwane wyjście:
// Prostokat(4.0x3.0, pole: 12.0)
```

W liście inicjalizatorów nie ma jeszcze `this` — możesz używać parametrów, ale nie metod instancji. `assert` (moduł 4.2) działa tylko w trybie deweloperskim; walidacji danych z zewnątrz dokonuj wyjątkiem, np. w konstruktorze `factory` (niżej).

### Konstruktory nazwane

Dart nie ma przeciążania funkcji, więc różne sposoby tworzenia obiektu dostają różne nazwy. Zamiast osobnych funkcji-fabryk (`nowyKolor`, `nowyKolorSzary`) piszesz konstruktory nazwane `Klasa.nazwa(...)`:

```dart
class Kolor {
  final int r, g, b;

  Kolor(this.r, this.g, this.b);

  Kolor.szary(int poziom) : r = poziom, g = poziom, b = poziom;

  Kolor.zHex(String hex)
    : r = int.parse(hex.substring(1, 3), radix: 16),
      g = int.parse(hex.substring(3, 5), radix: 16),
      b = int.parse(hex.substring(5, 7), radix: 16);

  @override
  String toString() => 'rgb($r, $g, $b)';
}

void main() {
  print(Kolor(255, 0, 0));
  print(Kolor.szary(128));
  print(Kolor.zHex('#2196F3'));
}
// Oczekiwane wyjście:
// rgb(255, 0, 0)
// rgb(128, 128, 128)
// rgb(33, 150, 243)
```

Konstruktor można też przekazać jako funkcję (tear-off, moduł 3.2): konstruktor nienazwany ma nazwę `Klasa.new`, a nazwany — `Klasa.nazwa`. Zamiast `poziomy.map((p) => Kolor.szary(p))` piszesz po prostu `poziomy.map(Kolor.szary)`, a listę obiektów z listy argumentów tworzysz przez `.map(Klasa.new)`.

### Konstruktory przekierowujące

Konstruktor przekierowujący deleguje całą pracę do innego konstruktora tej samej klasy przez `: this(...)`. **Nie ma ciała** — kończy się średnikiem — i nie może sam inicjalizować pól:

```dart
class Zamowienie {
  final String id;
  final int liczbaSztuk;
  final bool ekspresowe;

  Zamowienie(this.id, this.liczbaSztuk, {this.ekspresowe = false});

  Zamowienie.pojedyncze(String id) : this(id, 1);

  Zamowienie.ekspres(String id, int liczba) : this(id, liczba, ekspresowe: true);

  @override
  String toString() => 'Zamowienie($id, $liczbaSztuk szt., ekspres: $ekspresowe)';
}

void main() {
  print(Zamowienie.pojedyncze('Z-1'));
  print(Zamowienie.ekspres('Z-2', 5));
}
// Oczekiwane wyjście:
// Zamowienie(Z-1, 1 szt., ekspres: false)
// Zamowienie(Z-2, 5 szt., ekspres: true)
```

```dart
// ❌ BŁĄD KOMPILACJI — konstruktor przekierowujący z ciałem
class Punkt {
  final int x, y;
  Punkt(this.x, this.y);

  Punkt.zero() : this(0, 0) {}
  // Błąd: Redirecting constructors can't have a body.
  // Try removing the body, or not making this a redirecting constructor.
}
```

---

## Konstruktory `const`

Konstruktor `const` pozwala tworzyć obiekty jako stałe czasu kompilacji. Warunek: wszystkie pola klasy są `final`. Stałe o tych samych wartościach są **kanonizowane** — kompilator tworzy jeden obiekt i wszędzie używa tego samego:

```dart
class Wymiar {
  final double szerokosc;
  final double wysokosc;

  const Wymiar(this.szerokosc, this.wysokosc);
  const Wymiar.kwadrat(double bok) : szerokosc = bok, wysokosc = bok;
}

void main() {
  const a = Wymiar(100, 50);
  const b = Wymiar(100, 50);
  var c = Wymiar(100, 50); // ten sam konstruktor, ale wywołany bez const

  print(identical(a, b)); // jeden obiekt
  print(identical(a, c)); // c to nowy obiekt w czasie wykonania
  print(a == c); // domyślne == porównuje tożsamość — szczegóły w 5.2
  print(identical(const Wymiar.kwadrat(8), const Wymiar(8, 8)));
}
// Oczekiwane wyjście:
// true
// false
// false
// true
```

Słowo `const` przy konstruktorze to **możliwość**, nie przymus: o tym, czy powstaje stała, decyduje miejsce wywołania (`const Wymiar(...)` albo kontekst stały, np. inicjalizacja zmiennej `const`).

```dart
// ❌ BŁĄD KOMPILACJI — konstruktor const w klasie z polem modyfikowalnym
class BlednyPunkt {
  int x;
  final int y;

  const BlednyPunkt(this.x, this.y);
  // Błąd: Can't define a const constructor for a class with non-final fields.
  // Try making all of the fields final, or removing the keyword 'const' from
  // the constructor.
}
```

> **We Flutterze:** `const` przed konstruktorem widżetu (`const Text('OK')`, `const SizedBox(height: 8)`) pozwala frameworkowi pominąć przebudowę tej części drzewa — identyczny obiekt oznacza „nic się nie zmieniło”. Lint w projektach Fluttera podpowiada `const` wszędzie, gdzie to możliwe; dlatego warto od razu projektować klasy-wartości z konstruktorem `const`.

---

## Konstruktory `factory`

Fabryka w postaci zwykłej funkcji może zwrócić obiekt z cache, obiekt podtypu albo zgłosić błąd. Konstruktor `factory` daje to samo, ale wywołuje się go **jak zwykły konstruktor**. Dzięki temu możesz zamienić konstruktor generatywny na fabryczny bez zmiany ani jednej linii u wywołujących — czego nie da się zrobić, gdy zaczniesz od metody statycznej `Klasa.utworz()`.

Konstruktor `factory`:
- nie tworzy obiektu automatycznie — musi go zwrócić przez `return`,
- nie ma dostępu do `this` (obiektu jeszcze nie ma),
- może zwrócić istniejącą instancję albo obiekt podklasy, ale nigdy `null`.

```dart
class Uzytkownik {
  final String id;
  final String nazwa;

  static final _cache = <String, Uzytkownik>{};

  // Prywatny konstruktor generatywny — tworzy obiekt naprawdę
  Uzytkownik._(this.id, this.nazwa);

  // Publiczny konstruktor fabryczny — decyduje, czy tworzyć
  factory Uzytkownik(String id, String nazwa) {
    if (id.isEmpty) throw ArgumentError.value(id, 'id', 'nie może być puste');
    return _cache.putIfAbsent(id, () => Uzytkownik._(id, nazwa));
  }

  factory Uzytkownik.zMapy(Map<String, Object?> dane) {
    var id = dane['id'];
    var nazwa = dane['nazwa'];
    if (id is! String || nazwa is! String) {
      throw FormatException('Niepoprawne dane użytkownika: $dane');
    }
    return Uzytkownik(id, nazwa);
  }
}

void main() {
  var u1 = Uzytkownik('u1', 'Anna');
  var u2 = Uzytkownik.zMapy({'id': 'u1', 'nazwa': 'Anna'});
  print(identical(u1, u2));

  try {
    Uzytkownik.zMapy({'id': 7});
  } on FormatException catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// true
// Niepoprawne dane użytkownika: {id: 7}
```

Wzorzec „prywatny konstruktor `_` + publiczna fabryka” spotkasz bardzo często: konstruktor generatywny gwarantuje spójność pól, a fabryka zajmuje się walidacją, parsowaniem i cache.

---

## Konstruktory główne (primary constructors) — Dart 3.13

W praktyce większość klas ma jeden konstruktor, który tylko przepisuje argumenty do pól. Od Dart 3.13 taki przypadek zapisuje się bezpośrednio w nagłówku klasy jako **konstruktor główny** (ang. *primary constructor*). Parametr poprzedzony `final` lub `var` jest **parametrem deklarującym**: tworzy pole o tej samej nazwie i od razu je inicjalizuje. To najbliższy odpowiednik jednolinijkowej deklaracji `type Punkt struct{ X, Y int }`.

```dart
// Jedna linia zamiast: dwa pola final + konstruktor Punkt(this.x, this.y)
class Punkt(final int x, final int y);

// var tworzy pole modyfikowalne; parametry nazwane i wartości domyślne działają jak zwykle
class Licznik(final String nazwa, {var int wartosc = 0}) {
  void zwieksz() => wartosc++;
}

void main() {
  var p = Punkt(3, 4);
  print('(${p.x}, ${p.y})');

  var klikniecia = Licznik('klik')
    ..zwieksz()
    ..zwieksz();
  print('${klikniecia.nazwa}: ${klikniecia.wartosc}');
}
// Oczekiwane wyjście:
// (3, 4)
// klik: 2
```

Zasady, które warto zapamiętać:

- `final typ nazwa` tworzy pole `final`, `var typ nazwa` — pole modyfikowalne.
- Parametr **bez** `final`/`var` nie tworzy pola — to zwykły parametr, którego można użyć w inicjalizatorach pól.
- Jeśli klasa nie ma ciała, deklarację kończy średnik zamiast `{}`.
- Lista inicjalizatorów (np. `assert`) i ciało konstruktora głównego trafiają do ciała klasy, po słowie `this`.
- Konstruktor główny może być stały: `class const Nazwa(...)`.

```dart
// Parametr bez final/var nie tworzy pola — służy tylko do inicjalizacji
class Temperatura(double celsius) {
  final double kelwin = celsius + 273.15;
}

// Lista inicjalizatorów i ciało konstruktora głównego trafiają do ciała klasy, po słowie this
class Konto(final String wlasciciel, var double saldo) {
  this : assert(saldo >= 0, 'Saldo nie może być ujemne') {
    print('Otwarto konto: $wlasciciel');
  }
}

// Konstruktor główny może być stały
class const Kolor(final int r, final int g, final int b);

void main() {
  print(Temperatura(20).kelwin);
  var konto = Konto('Anna', 100);
  print(konto.saldo);
  print(identical(const Kolor(0, 0, 0), const Kolor(0, 0, 0)));
}
// Oczekiwane wyjście:
// 293.15
// Otwarto konto: Anna
// 100.0
// true
```

Klasa z konstruktorem głównym może mieć dodatkowe konstruktory, ale każdy dodatkowy konstruktor **generatywny** musi przekierować do konstruktora głównego — dzięki temu pola są zawsze inicjalizowane w jednym miejscu. Konstruktory fabryczne działają bez zmian:

```dart
class Wektor(final double x, final double y) {
  // Dodatkowy konstruktor generatywny musi przekierować do konstruktora głównego...
  Wektor.zero() : this(0, 0);

  // ...albo być konstruktorem fabrycznym
  factory Wektor.zTekstu(String tekst) {
    var czesci = tekst.split(',');
    return Wektor(double.parse(czesci[0]), double.parse(czesci[1]));
  }

  @override
  String toString() => 'Wektor($x, $y)';
}

void main() {
  print(Wektor(1, 2));
  print(Wektor.zero());
  print(Wektor.zTekstu('3.5,-1'));
}
// Oczekiwane wyjście:
// Wektor(1.0, 2.0)
// Wektor(0.0, 0.0)
// Wektor(3.5, -1.0)
```

W cudzym kodzie spotkasz też skrócony zapis konstruktorów w ciele klasy, bez powtarzania jej nazwy: `new zero() : this(0, 0);` oraz `factory zTekstu(String tekst) => ...` znaczą to samo co `Wektor.zero()` i `factory Wektor.zTekstu(...)`.

```dart
// ❌ BŁĄD KOMPILACJI — dodatkowy konstruktor generatywny sam inicjalizuje pola
class BlednyWektor(final double x, final double y) {
  BlednyWektor.zero() : x = 0, y = 0;
  // Błąd: Classes with primary constructors can't have non-redirecting
  // generative constructors.
}
```

Poprawka: `BlednyWektor.zero() : this(0, 0);` — tak jak w klasie `Wektor` powyżej.

### Prywatne parametry nazwane (Dart 3.12)

Do Dart 3.12 parametr nazwany nie mógł zaczynać się od podkreślenia, więc prywatne pole inicjalizowane argumentem nazwanym trzeba było przepisywać ręcznie: `Sesja({required String token}) : _token = token;`. Teraz wystarczy `this._token`. Wywołujący podaje nazwę **bez** podkreślenia — podkreślenie oznacza prywatność w obrębie biblioteki i nie ma sensu w nazwie argumentu:

```dart
class Sesja {
  final String _token;

  // Od Dart 3.12: prywatne pole inicjalizowane parametrem nazwanym.
  // Wywołujący widzi parametr "token" — bez podkreślenia.
  Sesja({required this._token});

  String get skrot => '${_token.substring(0, 4)}…';
}

// To samo działa w konstruktorze głównym
class Portfel({required var double _saldo}) {
  double get saldo => _saldo;
  void wplac(double kwota) => _saldo += kwota;
}

void main() {
  var s = Sesja(token: 'abcd1234');
  print(s.skrot);
  var p = Portfel(saldo: 50)..wplac(25);
  print(p.saldo);
}
// Oczekiwane wyjście:
// abcd…
// 75.0
```

### Kiedy który zapis?

| Sytuacja | Zapis |
|----------|-------|
| Klasa-wartość: pola + jeden konstruktor przepisujący argumenty | konstruktor główny |
| Kilka konstruktorów generatywnych z różną logiką inicjalizacji pól | klasyczne konstruktory z listą inicjalizatorów |
| Kontrola tworzenia obiektu (cache, walidacja, zwracanie podtypu) | `factory` — w obu stylach |
| Kod, który musi się kompilować na Dart < 3.13 | klasyczne konstruktory |

Konstruktory główne wymagają wersji języka 3.13 — w `pubspec.yaml` ograniczenie SDK musi mieć postać co najmniej `sdk: ^3.13.0`. W dalszych modułach używamy ich wszędzie tam, gdzie klasa tylko przechowuje dane; w istniejącym kodzie (i w większości pakietów Fluttera) długo jeszcze będziesz czytać klasyczny zapis, więc znaj oba.

---

## Metody i operatory

Metody piszesz w ciele klasy; `this` jest dostępne niejawnie, a w razie konfliktu nazw (parametr o tej samej nazwie co pole) jawnie: `this.nazwa`. Ponieważ nie ma przeciążania, metoda o danej nazwie istnieje w klasie tylko raz — warianty rozróżniasz nazwą albo parametrami opcjonalnymi.

Operatory (`+`, `-`, `[]`, `<` itd.) to po prostu metody o specjalnych nazwach deklarowane słowem `operator`. Używaj ich tylko tam, gdzie znaczenie jest oczywiste (wektory, pieniądze, macierze).

```dart
class Wektor(final double x, final double y) {
  // Operator dodawania — metoda o nazwie "+"
  Wektor operator +(Wektor inny) => Wektor(x + inny.x, y + inny.y);

  // Mnożenie przez skalar
  Wektor operator *(double k) => Wektor(x * k, y * k);

  // Zwykła metoda
  double dlugoscKwadrat() => x * x + y * y;

  // Nadpisanie metody z Object — używana przez print i interpolację
  @override
  String toString() => 'Wektor($x, $y)';
}

void main() {
  var w = Wektor(1, 2) + Wektor(3, 4) * 2;
  print(w);
  print(w.dlugoscKwadrat());
}
// Oczekiwane wyjście:
// Wektor(7.0, 10.0)
// 149.0
```

Adnotacja `@override` oznacza nadpisanie metody z nadklasy — tu `toString()` z `Object`. Nadpisywaniem `==` i `hashCode` zajmuje się moduł 5.2.

### Kaskady przy konfigurowaniu obiektów

Operator kaskady `..` (moduł 1.2) wywołuje kolejne metody lub ustawia pola **na tym samym obiekcie** i jako wartość zwraca ten obiekt. To idiomatyczny sposób na skonfigurowanie świeżo utworzonego obiektu bez powtarzania nazwy zmiennej — zamiast kilku osobnych linii `z.adres = ...`, `z.limit = ...`:

```dart
class Zapytanie {
  String adres = '/';
  final naglowki = <String, String>{};
  int limit = 10;

  void dodajNaglowek(String klucz, String wartosc) => naglowki[klucz] = wartosc;

  @override
  String toString() => 'GET $adres?limit=$limit $naglowki';
}

void main() {
  var z = Zapytanie()
    ..adres = '/produkty'
    ..limit = 50
    ..dodajNaglowek('Accept', 'application/json')
    ..dodajNaglowek('X-Klient', 'cli');
  print(z);
}
// Oczekiwane wyjście:
// GET /produkty?limit=50 {Accept: application/json, X-Klient: cli}
```

Kaskada nie zastępuje dobrego konstruktora: wartości wymagane do poprawnego obiektu przekazuj w konstruktorze, a `..` zostaw dla opcjonalnej konfiguracji.

---

## Gettery i settery

Getter (`get`) i setter (`set`) to metody wywoływane składnią pola. Najważniejsza konsekwencja: **pole publiczne i para getter/setter wyglądają dla wywołującego identycznie** (`p.cena`, `p.cena = 10`). Możesz więc zacząć od zwykłego pola, a getter z logiką dodać później — bez zmieniania kodu, który z klasy korzysta.

Dlatego w Darcie nie pisze się getterów i setterów „na zapas” (`getCena()`, `setCena()`). Gettery i settery mają sens, gdy:
- wartość jest **obliczana** (`cenaBrutto`),
- zapis wymaga **walidacji** lub efektu ubocznego,
- pole ma być **tylko do odczytu** z zewnątrz (prywatne pole + publiczny getter).

```dart
class Produkt {
  final String nazwa;
  double _cenaNetto; // prywatne pole „pod spodem”
  int _zmianyCeny = 0;

  Produkt(this.nazwa, this._cenaNetto);

  // Getter obliczany
  double get cenaBrutto => _cenaNetto * 1.23;

  // Para getter/setter z walidacją — z zewnątrz wygląda jak pole
  double get cenaNetto => _cenaNetto;
  set cenaNetto(double wartosc) {
    if (wartosc < 0) throw ArgumentError.value(wartosc, 'cenaNetto');
    _cenaNetto = wartosc;
    _zmianyCeny++;
  }

  // Tylko getter — z zewnątrz pole jest do odczytu
  int get zmianyCeny => _zmianyCeny;
}

void main() {
  var p = Produkt('Klawiatura', 200);
  p.cenaNetto = 250; // wywołuje setter
  print('${p.cenaNetto} netto, ${p.cenaBrutto} brutto, zmian: ${p.zmianyCeny}');

  try {
    p.cenaNetto = -1;
  } on ArgumentError catch (e) {
    print(e.message ?? e.invalidValue);
  }
}
// Oczekiwane wyjście:
// 250.0 netto, 307.5 brutto, zmian: 1
// -1.0
```

Pole `final` ma tylko getter, więc nie da się do niego przypisać — także we własnym setterze. Jeśli wartość ma być zmienna, ale kontrolowana, użyj prywatnego pola i settera jak wyżej.

---

## Prywatność: biblioteka, nie klasa

**Biblioteka** (library) w Darcie to w uproszczeniu **jeden plik `.dart`** (dokładniej: plik razem z dołączonymi do niego plikami `part`). Identyfikator zaczynający się od `_` jest widoczny w całej swojej bibliotece i niewidoczny poza nią. Nie ma `private`/`protected` na poziomie klasy.

W praktyce: dwie klasy w tym samym pliku widzą nawzajem swoje „prywatne” składowe:

```dart
class Sejf {
  final String _szyfr;
  Sejf(this._szyfr);
}

class Wlamywacz {
  // Ten sam plik = ta sama biblioteka, więc _szyfr jest dostępny
  String otworz(Sejf s) => 'Szyfr: ${s._szyfr}';
}

void main() {
  print(Wlamywacz().otworz(Sejf('1234')));
}
// Oczekiwane wyjście:
// Szyfr: 1234
```

Wniosek praktyczny: kod, który ma być naprawdę ukryty, trzymaj w osobnym pliku. Importy, pliki `part`, `export` i organizację pakietu omawia moduł [9.1 Biblioteki, pakiety i widoczność](../09-libraries/01-libraries-packages.md). Granica biblioteki wróci w module 5.5 — od niej zależy działanie modyfikatorów `base`, `interface`, `final` i `sealed`.

---

## Składowe statyczne i funkcje najwyższego poziomu

Pole lub metoda `static` należy do klasy, a nie do obiektu: istnieje w jednym egzemplarzu i wywołujesz ją przez nazwę klasy. Metoda statyczna nie ma `this`.

```dart
class Faktura(final double kwotaNetto) {
  static int _licznik = 0; // wspólny dla wszystkich faktur
  static const stawkaVat = 0.23;

  final int numer = ++_licznik; // inicjalizator pola może czytać pola statyczne

  static int get liczbaFaktur => _licznik;

  double get kwotaBrutto => kwotaNetto * (1 + stawkaVat);
}

void main() {
  var f1 = Faktura(1000);
  var f2 = Faktura(2000);
  print('#${f1.numer}: ${f1.kwotaBrutto}');
  print('#${f2.numer}: ${f2.kwotaBrutto}');
  print('Łącznie: ${Faktura.liczbaFaktur}');
}
// Oczekiwane wyjście:
// #1: 1230.0
// #2: 2460.0
// Łącznie: 2
```

```dart
// ❌ BŁĄD KOMPILACJI — metoda statyczna nie ma dostępu do pól instancji
class Licznik {
  int wartosc = 0;

  static int podwoj() => wartosc * 2;
  // Błąd: Instance members can't be accessed from a static method.
  // Try removing the reference to the instance member, or removing the keyword
  // 'static' from the method.
}
```

Dart ma **funkcje i zmienne najwyższego poziomu**. Nie twórz więc klas złożonych wyłącznie ze składowych statycznych (`class Kalkulator { static int podwoj(...) }`) — Effective Dart wprost to odradza. Funkcja w pliku wystarczy:

```dart
// Zamiast klasy-narzędzia: zwykłe funkcje i stałe najwyższego poziomu
const stawkaVat = 0.23;

double brutto(double netto) => netto * (1 + stawkaVat);

void main() {
  print(brutto(100));
}
// Oczekiwane wyjście:
// 123.0
```

Statyczne składowe mają sens, gdy są naprawdę związane z klasą: licznik instancji, cache fabryki, stałe opisujące typ (`Duration.zero`). W tych ostatnich przypadkach od Dart 3.10 możesz pisać skrótowo `.zero` tam, gdzie typ wynika z kontekstu (`Duration d = .zero;`) — więcej o tym przy typach wyliczeniowych w module 5.4.

---

## Podsumowanie

1. Klasa = pola + metody w jednej deklaracji; odbiorca `this` jest niejawny, a metody zawsze działają na oryginale, bo zmienne typów klasowych przechowują **referencje**.
2. Nie ma wartości zerowych: pole nienullowalne musi dostać wartość przy deklaracji, z konstruktora lub w liście inicjalizatorów; `late` to ostateczność.
3. Lista inicjalizatorów istnieje, bo ciało konstruktora działa na już istniejącym obiekcie — pola `final` trzeba ustawić wcześniej.
4. Konstruktory nazwane zastępują przeciążanie i osobne funkcje-fabryki; przekierowujące nie mają ciała; `factory` wywołuje się jak zwykły konstruktor, więc może przejąć cache i walidację bez zmian u wywołujących.
5. Konstruktor `const` pozwala tworzyć kanonizowane stałe — kluczowe dla wydajności we Flutterze.
6. Konstruktory główne (`class Punkt(final int x, final int y);`, Dart 3.13) to domyślny wybór dla klas przechowujących dane.
7. Pole publiczne i getter/setter są nierozróżnialne dla wywołującego — zaczynaj od pól, gettery dodawaj, gdy pojawi się logika.
8. `_` oznacza prywatność w obrębie biblioteki (pliku), nie klasy; zamiast klas ze składowymi statycznymi używaj funkcji najwyższego poziomu.

---

## Ćwiczenia

### Ćwiczenie 1: Referencje i stałe (Przewidź wynik)

Co wypisze program?

```dart
class Pudelko {
  int wartosc;
  Pudelko(this.wartosc);
}

class const Para(final int a, final int b) {
  const Para.zera() : this(0, 0);
}

void zeruj(Pudelko p) {
  p.wartosc = 0;
  p = Pudelko(42);
}

void main() {
  var x = Pudelko(5);
  var y = x;
  y.wartosc++;
  zeruj(x);
  print(x.wartosc);

  print(Pudelko(1) == Pudelko(1));
  print(identical(const Para.zera(), const Para(0, 0)));
  print(identical(Para(1, 1), Para(1, 1)));
}
```

<details>
<summary>Odpowiedź</summary>

- `0` — `y` i `x` to ten sam obiekt, więc `y.wartosc++` daje 6; `zeruj` zmienia ten obiekt na 0, a przypisanie `p = Pudelko(42)` zmienia już tylko lokalny parametr.
- `false` — domyślne `==` porównuje tożsamość, a to dwa różne obiekty.
- `true` — oba wyrażenia `const` dają kanonizowany obiekt `Para(0, 0)`; konstruktor przekierowujący `const Para.zera()` prowadzi do tych samych wartości.
- `false` — bez `const` każde wywołanie tworzy nowy obiekt, nawet jeśli konstruktor jest stały (`class const`).

Wynik: `0`, `false`, `true`, `false`.
</details>

### Ćwiczenie 2: Klasa z cudzymi nawykami (Znajdź błąd)

Programista przeniósł do Darta nawyki z innych języków i napisał:

```dart
// ❌ BŁĄD KOMPILACJI — pola bez wartości początkowych
class Konfiguracja {
  String host;
  int port;
  // Błąd: Non-nullable instance field 'host' must be initialized.
  // Try adding an initializer expression, or a generative constructor that
  // initializes it, or mark it 'late'.

  static Konfiguracja newKonfiguracja(String host) {
    var k = Konfiguracja();
    k.host = host;
    k.port = 8080;
    return k;
  }

  String getAdres() => '$host:$port';
}
```

Co jest nie tak (poza samym błędem kompilacji) i jak wyglądałaby wersja idiomatyczna?

<details>
<summary>Odpowiedź</summary>

1. Pola nienullowalne nie mają wartości zerowych — trzeba je zainicjalizować w konstruktorze (stąd błąd).
2. Statyczna metoda `newKonfiguracja` to funkcja-fabryka w miejscu konstruktora. W Darcie służy do tego konstruktor (z wartością domyślną parametru), a gdyby potrzebna była logika — konstruktor `factory`.
3. `getAdres()` to getter udający metodę; idiomatycznie: `String get adres`.
4. Konfiguracja nie powinna się zmieniać po utworzeniu — pola `final` i konstruktor `const`.

```dart
class Konfiguracja {
  final String host;
  final int port;

  const Konfiguracja(this.host, {this.port = 8080});

  String get adres => '$host:$port';
}

void main() {
  print(const Konfiguracja('localhost').adres);
  print(const Konfiguracja('example.com', port: 443).adres);
}
// Oczekiwane wyjście:
// localhost:8080
// example.com:443
```
</details>

### Ćwiczenie 3: Konto z walidacją (Przepisz idiomatycznie)

Kod działa, ale jest napisany z nawykami z innych języków: tworzy obiekt z „pustymi” polami i uzupełnia je później, używa metody statycznej zamiast konstruktora, zwraca błąd jako drugi element rekordu, a saldo jest publiczne i do tego czytane przez `getSaldo()`. Przepisz go idiomatycznie: błąd zgłoś wyjątkiem (moduł 4.1), saldo ma być z zewnątrz tylko do odczytu, a tworzenie konta ma wyglądać jak zwykłe wywołanie konstruktora.

```dart
class Konto {
  String wlasciciel = '';
  double saldo = 0;

  static (Konto?, String?) noweKonto(String wlasciciel, double saldo) {
    if (saldo < 0) return (null, 'ujemne saldo: $saldo');
    final k = Konto();
    k.wlasciciel = wlasciciel;
    k.saldo = saldo;
    return (k, null);
  }

  void wplac(double kwota) {
    saldo += kwota;
  }

  double getSaldo() => saldo;
}

void main() {
  final (k, _) = Konto.noweKonto('Anna', 100);
  if (k != null) {
    k.wplac(50);
    print('${k.wlasciciel}: ${k.getSaldo()}');
  }

  final (_, blad) = Konto.noweKonto('Bartek', -5);
  if (blad != null) print('Błąd: $blad');
}
// Oczekiwane wyjście:
// Anna: 150.0
// Błąd: ujemne saldo: -5.0
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
class Konto {
  final String wlasciciel;
  double _saldo;

  // Prywatny konstruktor generatywny + publiczna fabryka z walidacją
  Konto._(this.wlasciciel, this._saldo);

  factory Konto(String wlasciciel, {double saldo = 0}) {
    if (saldo < 0) throw ArgumentError('ujemne saldo: $saldo');
    return Konto._(wlasciciel, saldo);
  }

  double get saldo => _saldo; // zamiast metody getSaldo()

  void wplac(double kwota) => _saldo += kwota;
}

void main() {
  var k = Konto('Anna', saldo: 100)..wplac(50);
  print('${k.wlasciciel}: ${k.saldo}');

  try {
    Konto('Bartek', saldo: -5);
  } on ArgumentError catch (e) {
    print('Błąd: ${e.message}');
  }
}
// Oczekiwane wyjście:
// Anna: 150.0
// Błąd: ujemne saldo: -5.0
```

`Konto(...)` wywołuje się jak zwykły konstruktor, choć jest fabryką — wywołujący nie wie i nie musi wiedzieć, że jest walidacja. Rekord `(Konto?, String?)` zastąpił wyjątek, więc wywołujący nie musi już sprawdzać dwóch nullowalnych pól. Wariant „błąd jako wartość”, w którym kompilator wymusza obsłużenie obu przypadków (typ wyniku przez klasy `sealed`), poznasz w module 5.5.
</details>

### Ćwiczenie 4: Temperatura (Zadanie)

Napisz klasę `Temperatura` przechowującą wartość w stopniach Celsjusza (`final double celsjusz`), z:

1. konstruktorem `const Temperatura(this.celsjusz)`,
2. stałym konstruktorem nazwanym `Temperatura.zFahrenheita(double f)` (przelicznik `(f - 32) * 5 / 9` w liście inicjalizatorów),
3. stałym konstruktorem przekierowującym `Temperatura.zamarzanie()` (0°C),
4. getterem `fahrenheit` (`celsjusz * 9 / 5 + 32`),
5. konstruktorem `factory Temperatura.zTekstu(String tekst)`, który przyjmuje np. `"21.5C"` albo `"70F"` i rzuca `FormatException` dla innych danych,
6. metodą `toString()` zwracającą np. `21.5°C`.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `Temperatura(100).fahrenheit` | `212.0` |
| `Temperatura.zTekstu('212F')` | `100.0°C` |
| `identical(const Temperatura.zamarzanie(), const Temperatura(0))` | `true` |
| `Temperatura.zTekstu('abc')` | `FormatException` |

**Wskazówki:** w fabryce sprawdź ostatni znak (`tekst.endsWith('C')`), a liczbę sparsuj przez `double.tryParse(tekst.substring(0, tekst.length - 1))`. W konstruktorze przekierowującym użyj `this(0)`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
class Temperatura {
  final double celsjusz;

  const Temperatura(this.celsjusz);

  const Temperatura.zFahrenheita(double f) : celsjusz = (f - 32) * 5 / 9;

  const Temperatura.zamarzanie() : this(0);

  factory Temperatura.zTekstu(String tekst) {
    var liczba = double.tryParse(tekst.substring(0, tekst.length - 1));
    if (liczba != null && tekst.endsWith('C')) return Temperatura(liczba);
    if (liczba != null && tekst.endsWith('F')) {
      return Temperatura.zFahrenheita(liczba);
    }
    throw FormatException('Niepoprawna temperatura', tekst);
  }

  double get fahrenheit => celsjusz * 9 / 5 + 32;

  @override
  String toString() => '$celsjusz°C';
}

void main() {
  print(Temperatura(100).fahrenheit);
  print(Temperatura.zTekstu('212F'));
  print(Temperatura.zTekstu('21.5C'));
  print(identical(const Temperatura.zamarzanie(), const Temperatura(0)));
  try {
    Temperatura.zTekstu('abc');
  } on FormatException catch (e) {
    print('${e.message}: ${e.source}');
  }
}
// Oczekiwane wyjście:
// 212.0
// 100.0°C
// 21.5°C
// true
// Niepoprawna temperatura: abc
```
</details>

---

**Następny moduł:** [Dziedziczenie, interfejsy i równość obiektów](02-inheritance.md)
