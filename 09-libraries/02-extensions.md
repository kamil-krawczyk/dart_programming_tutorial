---
id: "9.2"
title: "Rozszerzenia: extension methods i extension types"
difficulty: "advanced"
section: "09-libraries"
prerequisites:
  - "Klasy i konstruktory"
  - "Klasy generyczne"
  - "Biblioteki, pakiety i widoczność"
---

# 9.2 Rozszerzenia: extension methods i extension types

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Klasy i konstruktory](../05-oop/01-classes-constructors.md), [Klasy generyczne](../06-generics/01-generic-classes.md), [Biblioteki, pakiety i widoczność](01-libraries-packages.md)
- **Cele nauki:**
  1. Dodawać metody, gettery i operatory do cudzych typów (`String`, `int`, `List<T>`, rekordów) za pomocą metod rozszerzających (extension methods)
  2. Rozumieć, że rozszerzenie to funkcja rozstrzygana statycznie: kiedy działa, kiedy przegrywa z metodą instancji, dlaczego nie działa przez `dynamic` i nie spełnia interfejsu
  3. Tworzyć typy rozszerzające (extension types) — osobne typy nad `int`/`String` bez kosztu w czasie działania
  4. Znać cenę extension types: typ znika w czasie działania, więc `is`, `as` i `switch` go nie widzą
  5. Wybierać między metodą rozszerzającą, typem rozszerzającym i zwykłą klasą

## W pigułce

Do cudzego typu (np. `String`) nie dopiszesz metody w jego klasie. Zostają funkcje pomocnicze albo nowy typ-opakowanie, który trzeba konwertować w tę i z powrotem. Dart ma na oba przypadki osobny mechanizm:

| Konstrukcja | W Darcie | Na co uważać |
|-------------|----------|--------------|
| Metoda rozszerzająca | `extension on String { String krzycz() => ... }` + `s.krzycz()` | To **nadal** funkcja — wybierana po statycznym typie, nie działa przez `dynamic` |
| Konflikt z metodą instancji | Metoda instancji zawsze wygrywa | Bez ostrzeżenia |
| Interfejsy | Rozszerzenie **nigdy** nie sprawia, że typ implementuje interfejs | Interfejsy w Darcie są nominalne (moduł 5.2) |
| Typ rozszerzający | `extension type UzytkownikId(int wartosc) {}`, tworzenie `UzytkownikId(42)`, odpakowanie `id.wartosc` | Osobny typ dla kompilatora, zero narzutu |
| API reprezentacji | Operatory i metody `int` są **ukryte** | Odsłania je `implements int` |
| Czas działania | `UzytkownikId` **to** `int` — `is`/`as`/`switch` go nie odróżnią | Największa pułapka |

## Metody rozszerzające

Deklaracja `extension Nazwa on Typ { ... }` dodaje do `Typ` składowe: metody, gettery, settery i operatory. Wewnątrz `this` to wartość, na której wywołano metodę; jak w zwykłej klasie można go pomijać.

```dart
extension Tekst on String {
  String zWielkiejLitery() =>
      isEmpty ? this : this[0].toUpperCase() + substring(1);

  bool get czyPalindrom {
    var znaki = toLowerCase().replaceAll(' ', '');
    return znaki == znaki.split('').reversed.join();
  }
}

extension Czas on int {
  Duration get sekundy => Duration(seconds: this);
  Duration get minuty => Duration(minutes: this);
}

void main() {
  print('dart'.zWielkiejLitery());
  print('Kobyła ma mały bok'.czyPalindrom);
  print(2.minuty + 30.sekundy);
}
// Oczekiwane wyjście:
// Dart
// true
// 0:02:30.000000
```

Zapis `2.minuty` czyta się jak DSL, a jest zwykłym getterem na `int`. Metoda `czyPalindrom` operuje na jednostkach kodu UTF-16, co dla polskich liter wystarcza; o pułapkach Unicode przy odwracaniu napisów mówi moduł [Napisy i Unicode](../01-basics/04-strings.md).

### Rozszerzenia, których już używasz

Część API z `dart:core` jest zbudowana z rozszerzeń: `.indexed`, `.nonNulls`, `.firstOrNull` na `Iterable` to składowe rozszerzeń `IterableExtensions` i `NullableIterableExtensions`. Dlatego nie widać ich w dokumentacji samej klasy `Iterable`, tylko w osobnej sekcji „Extensions”.

### Rozszerzenia generyczne, na typach nullable i na rekordach

Rozszerzyć można dowolny typ: generyczny, nullable, a nawet typ rekordu — rekordy same metod mieć nie mogą, ale rozszerzenie może im je dodać.

```dart
extension Grupowanie<T> on Iterable<T> {
  Map<K, List<T>> grupujWg<K>(K Function(T) klucz) {
    var wynik = <K, List<T>>{};
    for (var e in this) {
      wynik.putIfAbsent(klucz(e), () => []).add(e);
    }
    return wynik;
  }
}

extension PustyNapis on String? {
  // this może być null — rozszerzenie na typie nullable da się wywołać na null
  bool get pustyLubNull => switch (this) {
    null || '' => true,
    _ => false,
  };
}

extension Wektor on (double, double) {
  (double, double) operator +((double, double) inny) =>
      ($1 + inny.$1, $2 + inny.$2);
}

void main() {
  var slowa = ['kot', 'pies', 'koń', 'mysz', 'kura'];
  print(slowa.grupujWg((s) => s[0]));

  String? brak = int.tryParse('x')?.toString();
  print(brak.pustyLubNull); // bez ?. — rozszerzenie obsługuje null
  print('abc'.pustyLubNull);

  print((1.0, 2.0) + (0.5, 0.5));
}
// Oczekiwane wyjście:
// {k: [kot, koń, kura], p: [pies], m: [mysz]}
// true
// false
// (1.5, 2.5)
```

## Rozszerzenie to funkcja w przebraniu

Najważniejsza rzecz do zrozumienia: kompilator zamienia `x.metoda()` na wywołanie funkcji `metoda` z rozszerzenia, wybranej na podstawie **statycznego** typu `x`. W czasie działania typ `String` nie ma żadnej nowej metody. Ta zamiana jest dostępna wprost — to tzw. jawne zastosowanie rozszerzenia (extension override): `NazwaRozszerzenia(x).metoda()`.

Konsekwencje widać w jednym programie:

```dart
extension OpisObiektu on Object {
  String opis() => 'jakiś obiekt';
}

extension OpisNapisu on String {
  String opis() => 'napis "$this"';
}

void main() {
  var napis = 'abc';
  Object teSamDane = napis;

  print(napis.opis()); // typ String → bardziej szczegółowe rozszerzenie
  print(teSamDane.opis()); // typ Object → rozszerzenie na Object
  print(OpisNapisu(napis).opis()); // jawne zastosowanie

  dynamic dyn = napis;
  try {
    print(dyn.opis()); // dynamic: wywołanie szukane w czasie działania
  } on NoSuchMethodError {
    print('dynamic nie widzi rozszerzeń');
  }
}
// Oczekiwane wyjście:
// napis "abc"
// jakiś obiekt
// napis "abc"
// dynamic nie widzi rozszerzeń
```

Ta sama wartość daje różne wyniki zależnie od tego, jak zadeklarowano zmienną. To zachowanie funkcji, nie metod wirtualnych: rozszerzenia nie są polimorficzne i nie da się ich nadpisać w podklasie.

### Metoda instancji zawsze wygrywa

Jeśli typ ma już składową o tej nazwie, rozszerzenie jest ignorowane — bez ostrzeżenia:

```dart
extension ZlaDlugosc on String {
  int get length => 0; // nigdy nie zostanie wywołane przez 'abc'.length
}

void main() {
  print('abc'.length);
  print(ZlaDlugosc('abc').length); // tylko jawne zastosowanie
}
// Oczekiwane wyjście:
// 3
// 0
```

> **Pułapka:** dodajesz `extension on Uzytkownik { String get pelneImie => ... }`, a pół roku później autor biblioteki dodaje do klasy własne `pelneImie` o innym znaczeniu. Twój kod kompiluje się dalej, ale po cichu wywołuje nową metodę. Dla typów z cudzych pakietów wybieraj nazwy, których autor raczej nie użyje.

### Konflikty dwóch rozszerzeń

Rozszerzenie jest widoczne tam, gdzie zaimportowano bibliotekę, w której je zadeklarowano. Gdy dwa widoczne rozszerzenia dają tę samą składową dla tego samego typu, wywołanie jest niejednoznaczne:

```dart
// ❌ BŁĄD KOMPILACJI — dwa rozszerzenia z tą samą metodą
extension Krzyk on String {
  String krzycz() => toUpperCase();
}

extension Wykrzyknik on String {
  String krzycz() => '$this!';
}

void main() {
  // error: A member named 'krzycz' is defined in 'extension Krzyk on String' and
  // 'extension Wykrzyknik on String', and neither is more specific. Try using an
  // extension override to specify the extension you want to be chosen.
  print('hej'.krzycz());
}
```

Rozwiązania: jawne zastosowanie (`Krzyk('hej').krzycz()`) albo ukrycie jednego rozszerzenia przy imporcie: `import 'tekst.dart' hide Wykrzyknik;`. Działa to, bo `show`/`hide` przyjmują nazwy rozszerzeń (moduł [Biblioteki, pakiety i widoczność](01-libraries-packages.md)). Z tego powodu rozszerzenia w bibliotekach **nazywaj** — rozszerzenie bez nazwy (`extension on String`) jest widoczne tylko w pliku, w którym je zadeklarowano.

### Rozszerzenie nie spełnia interfejsu

Inaczej niż w językach, gdzie interfejs spełnia się niejawnie (wystarczy mieć metody), w Darcie typ implementuje interfejs tylko wtedy, gdy deklaruje to w `implements` (moduł [Dziedziczenie, interfejsy i równość obiektów](../05-oop/02-inheritance.md)), a rozszerzenie niczego w typie nie zmienia:

```dart
// ❌ BŁĄD KOMPILACJI — String nie staje się Krzyczacy
abstract interface class Krzyczacy {
  String krzycz();
}

extension Krzyk on String {
  String krzycz() => toUpperCase();
}

void ogloszenie(Krzyczacy k) => print(k.krzycz());

void main() {
  // error: The argument type 'String' can't be assigned to the parameter type
  // 'Krzyczacy'.
  ogloszenie('uwaga');
}
```

Jeśli potrzebujesz polimorfizmu, opakuj wartość w klasę implementującą interfejs (adapter) albo przyjmij funkcję zamiast interfejsu (`void ogloszenie(String Function() krzyk)`).

> **We Flutterze:** rozszerzenia są wszędzie. Najczęstsze to rozszerzenie na `BuildContext`, np. getter `motyw`, który zwraca `Theme.of(this)`, albo `rozmiarEkranu` zwracający `MediaQuery.sizeOf(this)` — skraca to kod metod `build`. Popularne pakiety dodają też liczbom gettery w stylu `300.ms` czy `16.px`, dokładnie jak `2.minuty` wyżej.

## Typy rozszerzające (extension types)

### Problem: pomylone identyfikatory

Funkcja `zablokuj(int uzytkownikId)` przyjmie każdy `int` — także identyfikator zamówienia. Zwykła klasa-opakowanie (`class UzytkownikId(final int wartosc);`) działa, ale każda wartość to osobny obiekt na stercie. **Typ rozszerzający** daje osobny typ dla kompilatora i zero narzutu w czasie działania:

```dart
extension type UzytkownikId(int wartosc) {}

extension type ZamowienieId(int wartosc) {}

void zablokuj(UzytkownikId id) => print('Blokuję użytkownika ${id.wartosc}');

void main() {
  var u = UzytkownikId(42);
  var z = ZamowienieId(42);

  zablokuj(u);
  print(u == UzytkownikId(42)); // == pochodzi z int
  print(z.wartosc + 1); // żeby liczyć, trzeba „odpakować”
}
// Oczekiwane wyjście:
// Blokuję użytkownika 42
// true
// 43
```

```dart
// ❌ BŁĄD KOMPILACJI — typy rozszerzające nie mieszają się ze sobą ani z int
extension type UzytkownikId(int wartosc) {}

extension type ZamowienieId(int wartosc) {}

void zablokuj(UzytkownikId id) => print('Blokuję użytkownika ${id.wartosc}');

void main() {
  // error: The argument type 'ZamowienieId' can't be assigned to the parameter
  // type 'UzytkownikId'.
  zablokuj(ZamowienieId(7));
  // error: The argument type 'int' can't be assigned to the parameter type
  // 'UzytkownikId'.
  zablokuj(7);
  // error: The operator '+' isn't defined for the type 'UzytkownikId'.
  print(UzytkownikId(1) + 1);
}
```

Nagłówek `extension type UzytkownikId(int wartosc)` to ta sama idea co konstruktor główny klasy (moduł [Klasy i konstruktory](../05-oop/01-classes-constructors.md)): deklaruje jedyne pole — **reprezentację** (representation) — i konstruktor, który je ustawia. Tworzysz wartość przez `UzytkownikId(42)`, a odpakowujesz przez `id.wartosc`.

### Własne API zamiast API reprezentacji

Nowy typ, który dziedziczy wszystkie operatory liczby, pozwala też na bezsensowne działania (`c * c` dla temperatury). Typ rozszerzający domyślnie **ukrywa** całe API reprezentacji — udostępniasz tylko to, co zadeklarujesz. Jeśli chcesz zachować API typu bazowego, dopisz `implements`:

```dart
extension type Celsjusz(double stopnie) {
  Celsjusz operator +(Celsjusz roznica) => Celsjusz(stopnie + roznica.stopnie);
  bool operator <(Celsjusz inna) => stopnie < inna.stopnie;
  double get naFahrenheit => stopnie * 9 / 5 + 32;
}

// implements double: wszystkie metody double są dostępne, a Metry są double
extension type Metry(double wartosc) implements double {}

void main() {
  var t = Celsjusz(20) + Celsjusz(1.5);
  print(t.stopnie);
  print(t.naFahrenheit);
  print(Celsjusz(-5) < t);

  var odcinek = Metry(2.5);
  double zwykla = odcinek; // dozwolone dzięki implements
  var suma = odcinek + Metry(1); // + z double zwraca double, nie Metry
  print('$zwykla ${suma.runtimeType} ${suma.toStringAsFixed(1)}');
}
// Oczekiwane wyjście:
// 21.5
// 70.7
// true
// 2.5 double 3.5
```

Zwróć uwagę na `Metry + Metry`: operator pochodzi z `double`, więc wynik to `double` — typ domenowy „wycieka”. Jeśli to przeszkadza, nie używaj `implements` i zdefiniuj operatory sam, jak w `Celsjusz`.

### Konstruktor z walidacją

Typ rozszerzający może mieć dodatkowe konstruktory, także fabryczne (`factory`). Typowy układ: prywatny konstruktor w nagłówku i publiczna fabryka, która sprawdza wartość:

```dart
extension type Wiek._(int lata) {
  factory Wiek(int lata) {
    if (lata < 0 || lata > 150) {
      throw ArgumentError.value(lata, 'lata', 'poza zakresem 0–150');
    }
    return Wiek._(lata);
  }

  // Konstruktor generatywny nie może przekierować do fabryki, więc to też fabryka
  factory Wiek.zRokuUrodzenia(int rok, {required int biezacyRok}) =>
      Wiek(biezacyRok - rok);

  bool get pelnoletni => lata >= 18;
}

void main() {
  print(Wiek(30).pelnoletni);
  print(Wiek.zRokuUrodzenia(2010, biezacyRok: 2026).lata);
  try {
    Wiek(-1);
  } on ArgumentError catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// true
// 16
// poza zakresem 0–150
```

Typy rozszerzające nie mogą natomiast deklarować `toString`, `==` ani `hashCode` (błąd *Extension types can't declare members with the same name as a member declared by 'Object'*) — te metody wywoływane są dynamicznie na reprezentacji, więc i tak by nie zadziałały.

### Cena: typ znika w czasie działania

Typ rozszerzający istnieje tylko dla kompilatora. Po kompilacji `Wiek` to `int`, a `List<Wiek>` to `List<int>`. Wszystko, co sprawdza typy w czasie działania, widzi samą reprezentację:

```dart
extension type Wiek._(int lata) {
  factory Wiek(int lata) {
    if (lata < 0) throw ArgumentError.value(lata);
    return Wiek._(lata);
  }
}

extension type ZamowienieId(int wartosc) {}

void sprawdz(Object? x) {
  print('$x is Wiek: ${x is Wiek}');
}

void main() {
  sprawdz(42); // zwykły int przechodzi test „is Wiek”
  sprawdz(ZamowienieId(7)); // inny typ rozszerzający też

  var lista = [Wiek(1), Wiek(2)];
  print(lista is List<int>);

  var podejrzany = -5 as Wiek; // as niczego nie sprawdza — walidacja ominięta
  print(podejrzany.lata);

  try {
    (Wiek(3) as dynamic).lata; // dynamic widzi tylko int
  } on NoSuchMethodError {
    print('brak gettera lata na int');
  }
}
// Oczekiwane wyjście:
// 42 is Wiek: true
// 7 is Wiek: true
// true
// -5
// brak gettera lata na int
```

> **Pułapka:** typ rozszerzający wygląda jak osobny typ, ale **nie** przetrwa do czasu działania: `is`, `as`, wzorce w `switch` i `runtimeType` widzą tylko reprezentację. Typ rozszerzający chroni przed pomyłkami w kodzie, który pisze programista; nie chroni przed danymi przychodzącymi jako `Object`/`dynamic` (JSON, kanały między isolate'ami). Gdy potrzebujesz rozróżniać typy w czasie działania — użyj klasy.

Typy rozszerzające są też podstawą `dart:js_interop`: obiekty JavaScriptu opisuje się w Darcie typami rozszerzającymi nad `JSObject`, co daje typowane API bez kosztu opakowywania.

## Co wybrać?

| Potrzeba | Wybór |
|----------|-------|
| wygodne funkcje pomocnicze dla cudzego typu (`'x'.zWielkiejLitery()`, `2.minuty`) | metoda rozszerzająca |
| osobny typ dla kompilatora nad `int`/`String` bez narzutu (identyfikatory, jednostki) | typ rozszerzający |
| typ domenowy z ograniczonym API, ale bez wymogu rozróżniania w czasie działania | typ rozszerzający (bez `implements`) |
| różne zachowanie zależnie od typu w czasie działania, `toString`, `==`, implementowanie interfejsów | klasa |
| polimorfizm po typie wartości (metoda wirtualna) | klasa — rozszerzenia są rozstrzygane statycznie |

## Podsumowanie

- Metoda rozszerzająca to funkcja wywoływana składnią metody. Pozwala dodać metody, gettery i operatory do dowolnego typu — także `String`, `int`, typów generycznych, nullable i rekordów.
- Wybór rozszerzenia zależy od **statycznego** typu wyrażenia. Rozszerzenia nie są polimorficzne, nie działają przez `dynamic` i można je wywołać jawnie: `Nazwa(x).metoda()`.
- Składowa instancji zawsze wygrywa z rozszerzeniem, bez ostrzeżenia. Konflikt dwóch rozszerzeń rozwiązujesz jawnym zastosowaniem albo `hide`/`show` przy imporcie.
- Rozszerzenie nie sprawia, że typ implementuje interfejs.
- Typ rozszerzający (`extension type Wiek(int lata)`) to osobny typ dla kompilatora, bez kosztu w czasie działania. Domyślnie ukrywa API reprezentacji; `implements` je odsłania.
- Typ rozszerzający jest wymazywany: `is`, `as`, `switch` i `runtimeType` widzą reprezentację. `as` omija walidację z konstruktora. Do rozróżniania w czasie działania — klasa.

## Ćwiczenia

### Ćwiczenie 1: Która metoda? (Przewidź wynik)

Co wypisze program?

```dart
extension Rozmiar on List<int> {
  int get length => -1;
  int get suma => fold(0, (a, b) => a + b);
}

extension RozmiarIterable on Iterable<int> {
  int get suma => 100;
}

void main() {
  var lista = [1, 2, 3];
  Iterable<int> iter = lista;

  print(lista.length);
  print(lista.suma);
  print(iter.suma);
  print(Rozmiar(lista).length);
  print(RozmiarIterable(lista).suma);
}
```

<details>
<summary>Odpowiedź</summary>

```
3
6
100
-1
100
```

- `lista.length` — `List` ma własny getter `length`, a składowa instancji zawsze wygrywa z rozszerzeniem.
- `lista.suma` — pasują oba rozszerzenia (`List<int>` jest też `Iterable<int>`), ale `Rozmiar` jest bardziej szczegółowe, więc wygrywa.
- `iter.suma` — ta sama lista, ale statyczny typ to `Iterable<int>`, więc pasuje tylko `RozmiarIterable`. Typ w czasie działania nie ma znaczenia.
- Jawne zastosowanie wymusza konkretne rozszerzenie, także to „przegrywające” z metodą instancji.

</details>

### Ćwiczenie 2: Router zdarzeń (Znajdź błąd)

Programista użył typów rozszerzających jako osobnych typów identyfikatorów i rozpoznaje je testami `is`. Kod się kompiluje, ale każde zamówienie trafia do obsługi użytkowników. Dlaczego? Jak to naprawić tak, żeby rozróżnienie działało w czasie działania?

```dart
extension type UzytkownikId(int wartosc) {}

extension type ZamowienieId(int wartosc) {}

String obsluz(Object? id) {
  if (id is UzytkownikId) return 'użytkownik ${id.wartosc}';
  if (id is ZamowienieId) return 'zamówienie ${id.wartosc}';
  return 'nieznany';
}

void main() {
  var kolejka = <Object?>[UzytkownikId(1), ZamowienieId(500), 'x'];
  for (var id in kolejka) {
    print(obsluz(id));
  }
}
```

<details>
<summary>Odpowiedź</summary>

Wypisuje `użytkownik 1`, `użytkownik 500`, `nieznany`. Po wymazaniu oba typy to `int`, więc `id is UzytkownikId` znaczy w czasie działania `id is int` — prawdziwe dla każdej liczby. (Ten sam kod z `switch` i wzorcami `UzytkownikId()` / `ZamowienieId()` dostałby przynajmniej ostrzeżenie, że druga gałąź jest nieosiągalna.)

Gdy wartość przechodzi przez `Object?`, potrzebny jest typ, który istnieje w czasie działania — klasa. Skoro rodzaje są dwa i znane, najlepiej `sealed`:

```dart
sealed class Id {}

class UzytkownikId(final int wartosc) extends Id;

class ZamowienieId(final int wartosc) extends Id;

String obsluz(Id id) => switch (id) {
  UzytkownikId(:var wartosc) => 'użytkownik $wartosc',
  ZamowienieId(:var wartosc) => 'zamówienie $wartosc',
};

void main() {
  var kolejka = <Id>[UzytkownikId(1), ZamowienieId(500)];
  for (var id in kolejka) {
    print(obsluz(id));
  }
}
// Oczekiwane wyjście:
// użytkownik 1
// zamówienie 500
```

Bonus: kolejka ma teraz typ `List<Id>`, więc `'x'` w ogóle się do niej nie dostanie, a `switch` jest wyczerpujący bez `_`.

</details>

### Ćwiczenie 3: Celsjusz z czytelnym wypisywaniem (Przepisz idiomatycznie)

Poniższy kod trzyma temperatury jako gołe `double` i formatuje je funkcjami pomocniczymi. Przepisz go: wprowadź osobny typ `Celsjusz` (nie da się go pomylić z `double`) z getterem `naFahrenheit`, tak by `print(t)` i `print([t, ...])` same wypisywały `21.5°C`.

```dart
double fahrenheit(double celsjusz) => celsjusz * 9 / 5 + 32;

String formatujCelsjusz(double c) => '${c.toStringAsFixed(1)}°C';

void main() {
  var t = 21.5;
  print('${formatujCelsjusz(t)} ${fahrenheit(t)}');
  print('[${[t, -3.0].map(formatujCelsjusz).join(', ')}]');
}
// Oczekiwane wyjście:
// 21.5°C 70.7
// [21.5°C, -3.0°C]
```

Uwaga: pierwszy pomysł — typ rozszerzający z metodą `toString` — nie skompiluje się. Dlaczego? Co wybrać zamiast?

<details>
<summary>Rozwiązanie referencyjne</summary>

`print` i interpolacja wołają `toString()` na obiekcie w czasie działania — a typu rozszerzającego wtedy już nie ma, jest tylko `double`. Dlatego Dart zabrania deklarowania `toString` w typie rozszerzającym. Skoro reprezentacja tekstowa ma działać także wewnątrz listy, potrzebny jest prawdziwy typ w czasie działania, czyli klasa:

```dart
class const Celsjusz(final double stopnie) {
  double get naFahrenheit => stopnie * 9 / 5 + 32;

  @override
  String toString() => '${stopnie.toStringAsFixed(1)}°C';
}

void main() {
  var t = const Celsjusz(21.5);
  print('$t ${t.naFahrenheit}');
  print([t, const Celsjusz(-3)]);
}
// Oczekiwane wyjście:
// 21.5°C 70.7
// [21.5°C, -3.0°C]
```

Jeśli zależy ci na zerowym narzucie (np. milion odczytów w `List<Celsjusz>`), zostań przy typie rozszerzającym i dodaj zwykłą metodę `String opis()`, wywoływaną jawnie — ale wtedy `print([t])` wypisze gołe liczby. To typowy kompromis: typ rozszerzający jest za darmo, ale tylko do momentu, w którym czegoś potrzebujesz w czasie działania.

</details>

### Ćwiczenie 4: Rozszerzenie FormatCzasu (Zadanie)

Napisz dwa rozszerzenia:

1. `CzasLiczby` na `int` z getterami `sekundy`, `minuty` i `godziny` zwracającymi `Duration`.
2. `FormatCzasu` na `Duration` z getterem `hhmmss`, który formatuje czas jako `H:MM:SS` (godziny bez wiodącego zera i bez ograniczenia do 24, minuty i sekundy dwucyfrowe, ułamki sekund pomijane). Czas ujemny poprzedź minusem.

| Wyrażenie | Wynik |
|-----------|-------|
| `(1.godziny + 1.minuty + 1.sekundy).hhmmss` | `1:01:01` |
| `59.sekundy.hhmmss` | `0:00:59` |
| `(30.godziny + 5.sekundy).hhmmss` | `30:00:05` |
| `(-90).sekundy.hhmmss` | `-0:01:30` |

Wskazówki: `Duration` ma `inHours`, `inMinutes`, `inSeconds` (całkowite, liczone od zera), `isNegative` i `abs()`. Do dopełniania zerami służy `padLeft(2, '0')`. Zwróć uwagę na nawias w `(-90).sekundy` — bez niego minus dotyczyłby wyniku `90.sekundy.hhmmss`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
extension CzasLiczby on int {
  Duration get sekundy => Duration(seconds: this);
  Duration get minuty => Duration(minutes: this);
  Duration get godziny => Duration(hours: this);
}

extension FormatCzasu on Duration {
  String get hhmmss {
    var d = abs();
    var mm = (d.inMinutes % 60).toString().padLeft(2, '0');
    var ss = (d.inSeconds % 60).toString().padLeft(2, '0');
    return '${isNegative ? '-' : ''}${d.inHours}:$mm:$ss';
  }
}

void main() {
  print((1.godziny + 1.minuty + 1.sekundy).hhmmss);
  print(59.sekundy.hhmmss);
  print((30.godziny + 5.sekundy).hhmmss);
  print((-90).sekundy.hhmmss);
  print(const Duration(milliseconds: 1999).hhmmss); // ułamki są obcinane
}
// Oczekiwane wyjście:
// 1:01:01
// 0:00:59
// 30:00:05
// -0:01:30
// 0:00:01
```

Formatowanie na wartości bezwzględnej i dopisanie znaku na końcu jest prostsze niż pilnowanie, by `%` na liczbach ujemnych dawało dobre wyniki (w Darcie `-90 % 60` to `30`, a nie `-30`, jak w językach, w których reszta ma znak dzielnej — patrz moduł [Operatory](../01-basics/02-operators.md)).

</details>

---

**Następny moduł:** [dart:core — liczby, daty, Uri i wyrażenia regularne](../10-standard-library/01-dart-core.md)
