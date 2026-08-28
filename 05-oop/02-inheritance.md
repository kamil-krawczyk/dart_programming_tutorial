---
id: "5.2"
title: "Dziedziczenie, interfejsy i równość obiektów"
difficulty: "intermediate"
section: "05-oop"
prerequisites:
  - "Klasy i konstruktory"
  - "Funkcje anonimowe, typy funkcyjne i typedef"
---

# 5.2 Dziedziczenie, interfejsy i równość obiektów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Klasy i konstruktory](01-classes-constructors.md), [Funkcje anonimowe, typy funkcyjne i typedef](../03-functions/02-lambdas-typedef.md)
- **Cele nauki:**
  1. Stosować `extends`, `@override`, `super` i super-parametry oraz rozumieć, że wszystkie metody są wirtualne
  2. Odróżniać dziedziczenie implementacji (`extends`) od implementowania interfejsu (`implements`) i wiedzieć, że interfejsy w Darcie są **nominalne**, a nie strukturalne
  3. Używać klas abstrakcyjnych, `abstract interface class` oraz typów funkcyjnych zamiast jednometodowych interfejsów
  4. Poprawnie definiować równość obiektów: `==`, `hashCode`, `identical`, a w razie potrzeby sięgać po rekordy

---

## W pigułce

- **`extends` daje dziedziczenie implementacji i podtypowanie**, a wszystkie metody są wirtualne: o tym, która implementacja się wykona, decyduje rzeczywisty typ obiektu. Nie ma `protected` ani metod niewirtualnych.
- **Interfejsy są nominalne.** Inaczej niż w językach, w których interfejs spełnia się niejawnie, klasa jest podtypem interfejsu tylko wtedy, gdy napisze `implements` (lub `extends`). Pasujące metody nie wystarczą.
- **Każda klasa Darta jest też interfejsem.** Możesz `implements` dowolną klasę — także konkretną, np. żeby napisać atrapę do testów.
- **Jednometodowy interfejs** w Darcie zwykle zastępuje **typ funkcyjny** — a typy funkcyjne są strukturalne.
- **Równość:** `==` domyślnie porównuje **tożsamość** obiektów. Równość po wartości musisz zdefiniować sam (`operator ==` + `hashCode`) albo użyć rekordów.
- **Sprawdzenie typu w czasie wykonania** to test `is` z automatyczną promocją typu (moduł 1.2) albo wzorzec typu w `switch` (moduł 2.2).

---

## Dziedziczenie z `extends`

Podklasa przejmuje pola i metody nadklasy, może dodać własne i **nadpisać** (override) odziedziczone. Klasa ma dokładnie jedną nadklasę; jeśli nie napiszesz `extends`, jest nią `Object`.

```dart
class Pracownik {
  final String imie;
  final double pensjaBazowa;

  Pracownik(this.imie, this.pensjaBazowa);

  double miesiecznaWyplata() => pensjaBazowa;

  String opis() => '$imie: ${miesiecznaWyplata()} zł';
}

class Menedzer extends Pracownik {
  final double premia;

  // super.imie przekazuje argument do konstruktora nadklasy
  Menedzer(super.imie, super.pensjaBazowa, this.premia);

  @override
  double miesiecznaWyplata() => super.miesiecznaWyplata() + premia;
}

void main() {
  Pracownik p = Pracownik('Anna', 5000);
  Pracownik m = Menedzer('Bartek', 8000, 2000); // podtyp tam, gdzie oczekiwany nadtyp
  print(p.opis());
  print(m.opis());
}
// Oczekiwane wyjście:
// Anna: 5000.0 zł
// Bartek: 10000.0 zł
```

Zwróć uwagę na drugą linię wyniku: metoda `opis()` jest zdefiniowana tylko w `Pracownik`, a mimo to dla menedżera wywołała **nadpisaną** wersję `miesiecznaWyplata()`. Wywołania metod w Darcie są wirtualne — o tym, która implementacja się wykona, decyduje rzeczywisty typ obiektu, a nie typ zmiennej. Dzięki temu nadklasa może zdefiniować ogólny algorytm (`opis()`), a podklasy podmieniają tylko jego kroki (`miesiecznaWyplata()`).

Kilka szczegółów składni:

- `super.metoda()` wywołuje wersję z nadklasy; `super.imie` w liście parametrów konstruktora (super-parametr, Dart 2.17) to skrót od `Menedzer(String imie, ...) : super(imie, ...)`. Starszy, dłuższy zapis zobaczysz w wielu bibliotekach; analizator z lintem `use_super_parameters` podpowie skrót.
- `@override` nie jest wymagane przez kompilator, ale lint `annotate_overrides` z zestawu zalecanego (`package:lints/recommended`) go oczekuje — i słusznie: chroni przed literówką, która zamiast nadpisania tworzy nową metodę.
- Nie ma `protected` ani metod niewirtualnych. Każdą publiczną metodę podklasa może nadpisać.

Super-parametry działają także w konstruktorach głównych (moduł 5.1) — hierarchia mieści się wtedy w nagłówkach:

```dart
class Pracownik(final String imie, final double pensjaBazowa) {
  double miesiecznaWyplata() => pensjaBazowa;
}

class Menedzer(super.imie, super.pensjaBazowa, final double premia)
    extends Pracownik {
  @override
  double miesiecznaWyplata() => super.miesiecznaWyplata() + premia;
}

void main() {
  print(Menedzer('Bartek', 8000, 2000).miesiecznaWyplata());
}
// Oczekiwane wyjście:
// 10000.0
```

Konstruktor podklasy zawsze wywołuje jakiś konstruktor nadklasy. Jeśli nie zrobisz tego jawnie, Dart doda `super()` — co się nie uda, gdy nadklasa wymaga argumentów:

```dart
// ❌ BŁĄD KOMPILACJI — brak wywołania konstruktora nadklasy
class Konto {
  final String numer;
  Konto(this.numer);
}

class KontoOszczednosciowe extends Konto {
  final double oprocentowanie;

  KontoOszczednosciowe(this.oprocentowanie);
  // Błąd: The implicitly invoked unnamed constructor from 'Konto' has required
  // parameters. Try adding an explicit super parameter with the required
  // arguments.
}
```

Poprawka: `KontoOszczednosciowe(super.numer, this.oprocentowanie);`.

### Sprawdzanie typu w czasie wykonania

Gdy masz zmienną typu nadklasy, a potrzebujesz zachowania podklasy, użyj `is` — po udanym teście zmienna jest automatycznie promowana do węższego typu. `as` to rzutowanie, które przy złym typie rzuca `TypeError` — używaj go tylko wtedy, gdy typ jest pewny.

```dart
class Pracownik(final String imie);

class Menedzer(super.imie, final double premia) extends Pracownik;

String premiaInfo(Pracownik p) {
  if (p is Menedzer) {
    return '${p.imie}: premia ${p.premia}'; // p ma tu typ Menedzer
  }
  return '${p.imie}: bez premii';
}

void main() {
  print(premiaInfo(Menedzer('Bartek', 2000)));
  print(premiaInfo(Pracownik('Anna')));
}
// Oczekiwane wyjście:
// Bartek: premia 2000.0
// Anna: bez premii
```

Jeśli takich `if (p is ...)` robi się dużo, to sygnał, że zachowanie powinno być metodą nadpisywaną w podklasach albo że hierarchia powinna być zamknięta (`sealed`, moduł 5.5) i obsługiwana wyczerpującym `switch`.

---

## Klasy abstrakcyjne

Klasa `abstract` nie może mieć instancji. Może deklarować metody **abstrakcyjne** (bez ciała — podklasa musi je dostarczyć) obok metod **konkretnych**, które z nich korzystają. To częsty wzorzec: wspólny algorytm w nadklasie, szczegóły w podklasach.

```dart
abstract class Raport {
  // Abstrakcyjne — każda podklasa musi dostarczyć
  String naglowek();
  List<String> wiersze();

  // Konkretna — wspólny szkielet dla wszystkich raportów
  String generuj() => [naglowek(), ...wiersze().map((w) => '- $w')].join('\n');
}

class RaportSprzedazy extends Raport {
  final Map<String, int> sprzedaz;
  RaportSprzedazy(this.sprzedaz);

  @override
  String naglowek() => 'Sprzedaż (${sprzedaz.length} produkty)';

  @override
  List<String> wiersze() => [
    for (var MapEntry(:key, :value) in sprzedaz.entries) '$key: $value szt.',
  ];
}

void main() {
  print(RaportSprzedazy({'kawa': 12, 'herbata': 5}).generuj());
}
// Oczekiwane wyjście:
// Sprzedaż (2 produkty)
// - kawa: 12 szt.
// - herbata: 5 szt.
```

```dart
// ❌ BŁĄD KOMPILACJI — instancja klasy abstrakcyjnej
abstract class Figura {
  double pole();
}

void main() {
  var f = Figura();
  // Błąd: Abstract classes can't be instantiated.
  // Try creating an instance of a concrete subtype.
  print(f);
}
```

---

## Interfejsy i `implements`

### Każda klasa jest interfejsem

Dart nie ma osobnego rodzaju deklaracji „interfejs”. Każda klasa **niejawnie definiuje interfejs** złożony ze wszystkich jej składowych instancji (pól — jako getterów/setterów — i metod). Klasa, która pisze `implements X`, zobowiązuje się dostarczyć **własną** implementację wszystkich tych składowych; nic nie dziedziczy.

| | `extends` | `implements` |
|---|---|---|
| Ile typów | jedna nadklasa | dowolnie wiele |
| Co przejmuje | implementację i typ | tylko typ (kontrakt) |
| `super` | wywołuje kod nadklasy | nie dotyczy interfejsu |
| Konstruktory nadtypu | trzeba wywołać | nieistotne |

Najczystszą deklaracją „samego interfejsu” jest `abstract interface class` — klasa bez implementacji, której nie da się utworzyć ani (poza jej biblioteką) rozszerzyć, tylko zaimplementować. Modyfikatory omawia moduł 5.5; tu wystarczy, że to deklaruje „sam kontrakt”.

```dart
abstract interface class Drukowalne {
  String drukuj();
}

abstract interface class Eksportowalne {
  Map<String, Object> eksportuj();
}

class Faktura implements Drukowalne, Eksportowalne {
  final int numer;
  final double kwota;
  Faktura(this.numer, this.kwota);

  @override
  String drukuj() => 'Faktura #$numer: $kwota zł';

  @override
  Map<String, Object> eksportuj() => {'numer': numer, 'kwota': kwota};
}

void wydrukujWszystko(List<Drukowalne> dokumenty) {
  for (var d in dokumenty) {
    print(d.drukuj());
  }
}

void main() {
  var f = Faktura(101, 250);
  wydrukujWszystko([f]);
  print(f.eksportuj());
}
// Oczekiwane wyjście:
// Faktura #101: 250.0 zł
// {numer: 101, kwota: 250.0}
```

### Pasujące metody nie wystarczą

To największa pułapka, jeśli przywykłeś do interfejsów spełnianych niejawnie:

```dart
// ❌ BŁĄD KOMPILACJI — klasa ma pasującą metodę, ale nie deklaruje implements
abstract interface class Loger {
  void loguj(String wiadomosc);
}

class KonsolaLoger {
  void loguj(String wiadomosc) => print('[konsola] $wiadomosc');
}

void main() {
  Loger l = KonsolaLoger();
  // Błąd: A value of type 'KonsolaLoger' can't be assigned to a variable of
  // type 'Loger'. Try changing the type of the variable, or casting the
  // right-hand type to 'Loger'.
  l.loguj('start');
}
```

Sama zgodność metod nie wystarczy — trzeba napisać `class KonsolaLoger implements Loger` i oznaczyć metodę `@override`. Konsekwencja projektowa: **konsument** nie może po fakcie zdefiniować interfejsu („potrzebuję czegoś z metodą X”), który cudze klasy spełnią same z siebie. Interfejs definiuje ten, kto go publikuje, a implementacje muszą go znać. Jeśli nie możesz zmienić cudzej klasy, napisz adapter (klasę implementującą twój interfejs i delegującą do cudzego obiektu) — albo użyj typu funkcyjnego.

### Typy funkcyjne zamiast jednometodowych interfejsów

Typy funkcyjne **są** strukturalne: każda funkcja, lambda czy metoda (tear-off, moduł 3.2) o pasującej sygnaturze ma ten typ. Dlatego zamiast interfejsu z jedną metodą (np. klasy `Walidator` z metodą `waliduj`) w Darcie zwykle wystarczy `typedef`:

```dart
typedef Walidator = String? Function(String wartosc);

String? niePuste(String w) => w.isEmpty ? 'pole wymagane' : null;

class DlugoscMax {
  final int max;
  DlugoscMax(this.max);
  String? sprawdz(String w) => w.length > max ? 'maks. $max znaków' : null;
}

List<String> waliduj(String wartosc, List<Walidator> walidatory) => [
  for (var walidator in walidatory) ?walidator(wartosc),
];

void main() {
  var reguly = <Walidator>[
    niePuste, // funkcja najwyższego poziomu
    DlugoscMax(5).sprawdz, // metoda obiektu (tear-off)
    (w) => w.contains(' ') ? 'bez spacji' : null, // lambda
  ];
  print(waliduj('ala ma kota', reguly));
  print(waliduj('ok', reguly));
}
// Oczekiwane wyjście:
// [maks. 5 znaków, bez spacji]
// []
```

Interfejs (klasę) wybierz, gdy kontrakt ma kilka metod, stan albo potrzebujesz go nazwać w hierarchii typów; pojedynczą operację wyraź funkcją.

> **We Flutterze:** callbacki widżetów (`onPressed`, `onChanged`, `builder`) to właśnie typy funkcyjne — przekazujesz lambdę, a nie obiekt implementujący interfejs.

### `implements` klasy konkretnej — atrapy do testów

Ponieważ każda klasa jest interfejsem, możesz podstawić własną implementację w miejsce klasy, która w ogóle nie była pomyślana jako interfejs. To podstawowa technika pisania atrap (fake) w testach (moduł 11.1). Uwaga: pola klasy też należą do interfejsu — implementacja musi dostarczyć ich gettery.

```dart
class KlientPogody {
  final String adres;
  KlientPogody(this.adres);

  // W prawdziwym kodzie: zapytanie sieciowe
  double temperatura(String miasto) => throw UnimplementedError('sieć');
}

class Prognoza {
  final KlientPogody klient;
  Prognoza(this.klient);

  String komunikat(String miasto) {
    var t = klient.temperatura(miasto);
    return t < 0 ? '$miasto: mróz ($t°C)' : '$miasto: $t°C';
  }
}

// Atrapa: implementuje interfejs konkretnej klasy KlientPogody
class FalszywyKlient implements KlientPogody {
  @override
  String get adres => 'fake://';

  @override
  double temperatura(String miasto) => miasto == 'Zakopane' ? -3 : 12;
}

void main() {
  var prognoza = Prognoza(FalszywyKlient());
  print(prognoza.komunikat('Zakopane'));
  print(prognoza.komunikat('Gdańsk'));
}
// Oczekiwane wyjście:
// Zakopane: mróz (-3.0°C)
// Gdańsk: 12.0°C
```

Gdy zapomnisz którejś składowej, kompilator wskaże ją wprost:

```dart
// ❌ BŁĄD KOMPILACJI — niepełna implementacja interfejsu
abstract interface class Repozytorium {
  void zapisz(String element);
  List<String> wszystkie();
}

class RepozytoriumPamieciowe implements Repozytorium {
  // Błąd: Missing concrete implementation of 'Repozytorium.wszystkie'.
  // Try implementing the missing method, or make the class abstract.
  final _dane = <String>[];

  @override
  void zapisz(String element) => _dane.add(element);
}
```

### `extends`, `implements` czy kompozycja?

- **Kompozycja** (pole z innym obiektem + delegowanie) — domyślny wybór. Najmniej sprzężenia.
- **`implements`** — gdy potrzebujesz zamienności (wiele implementacji jednego kontraktu, atrapy w testach).
- **`extends`** — gdy podklasa naprawdę „jest” nadklasą i chcesz współdzielić implementację, a nadklasa została do tego zaprojektowana (zwykle jest `abstract` albo `base`, moduł 5.5).
- **Mixin** (`with`) — współdzielenie fragmentu zachowania między niepowiązanymi klasami; moduł 5.3.

---

## Klasa `Object` i `toString()`

Wszystkie klasy (poza specjalnym `Null`) dziedziczą po `Object`. Stamtąd pochodzą `toString()`, `operator ==`, `hashCode` i `runtimeType`. Domyślne `toString()` zwraca mało przydatne `Instance of 'Punkt'`, więc w klasach-wartościach warto je nadpisać — korzysta z niego `print` i interpolacja.

```dart
class Punkt(final int x, final int y) {
  @override
  String toString() => 'Punkt($x, $y)';
}

class Surowy(final int x);

void main() {
  print(Punkt(3, 5));
  print('Start: ${Punkt(0, 0)}');
  print(Surowy(1));
}
// Oczekiwane wyjście:
// Punkt(3, 5)
// Start: Punkt(0, 0)
// Instance of 'Surowy'
```

---

## Równość obiektów

### Domyślnie: tożsamość

Domyślny `operator ==` z `Object` sprawdza, czy to **ten sam obiekt** — jak porównanie dwóch wskaźników (adresów), a nie zawartości. Jeśli przywykłeś do struktur porównywanych po polach, to częsta niespodzianka:

```dart
class Punkt(final int x, final int y);

void main() {
  var a = Punkt(1, 2);
  var b = Punkt(1, 2);
  var c = a;
  print(a == b); // różne obiekty, mimo tych samych pól
  print(a == c);
  print({a, b}.length); // Set uważa a i b za różne elementy
}
// Oczekiwane wyjście:
// false
// true
// 2
```

To samo dotyczy kolekcji: instancje zwykłych klas są kluczami `Map` i elementami `Set` **według tożsamości**, dopóki nie nadpiszesz `==` i `hashCode`. Dwa „takie same” obiekty to dwa różne klucze, a odczyt `mapa[Punkt(1, 2)]` nowym obiektem zwróci `null`.

Do jawnego sprawdzenia tożsamości służy `identical(a, b)` — działa zawsze tak samo, niezależnie od tego, czy klasa nadpisała `==`.

### Nadpisywanie `==` i `hashCode`

Jeśli obiekty mają być równe „po wartości”, nadpisz **oba**: `operator ==` i getter `hashCode`. Kontrakt: obiekty równe według `==` muszą mieć ten sam `hashCode` — inaczej `Set` i klucze `Map` (tablice haszujące) przestają działać. Do liczenia skrótu z kilku pól służy `Object.hash(...)` (dla kolekcji `Object.hashAll`).

```dart
class Wspolrzedne(final double szerokosc, final double dlugosc) {
  @override
  bool operator ==(Object other) =>
      other is Wspolrzedne &&
      other.szerokosc == szerokosc &&
      other.dlugosc == dlugosc;

  @override
  int get hashCode => Object.hash(szerokosc, dlugosc);

  @override
  String toString() => '($szerokosc, $dlugosc)';
}

void main() {
  var krakow = Wspolrzedne(50.06, 19.94);
  print(krakow == Wspolrzedne(50.06, 19.94));
  print(identical(krakow, Wspolrzedne(50.06, 19.94)));

  // Teraz obiekty działają jako klucze mapy
  var nazwy = {krakow: 'Kraków'};
  print(nazwy[Wspolrzedne(50.06, 19.94)]);
}
// Oczekiwane wyjście:
// true
// false
// Kraków
```

Szczegóły, które mają znaczenie:

- Parametr `==` ma typ `Object` (nie `Wspolrzedne`) — tak brzmi sygnatura w `Object`. Test `other is Wspolrzedne` jednocześnie sprawdza typ i promuje `other`.
- `null` nigdy nie trafia do twojego `==`: Dart obsługuje `x == null` sam.
- W hierarchiach z podklasami `other is Punkt` sprawia, że obiekt podklasy może być „równy” obiektowi nadklasy, ale nie odwrotnie. Jeśli to problem, porównuj `other.runtimeType == runtimeType` albo zamknij klasę (`final class`, moduł 5.5).

Co się dzieje, gdy nadpiszesz tylko `==`? Kod się kompiluje, ale `Set` nie znajduje duplikatów, bo szuka ich po domyślnym, tożsamościowym `hashCode`:

```dart
class Etykieta(final String nazwa) {
  // Celowy błąd: brak hashCode — lint hash_and_equals zgłasza tu ostrzeżenie
  @override
  bool operator ==(Object other) => other is Etykieta && other.nazwa == nazwa;
}

void main() {
  print(Etykieta('pilne') == Etykieta('pilne'));
  print({Etykieta('pilne'), Etykieta('pilne')}.length);
}
// Oczekiwane wyjście:
// true
// 2
```

### Pułapka: modyfikowalne pole w `hashCode`

Jeśli obiekt jest kluczem mapy albo elementem zbioru, a zmienisz pole, od którego zależy `hashCode`, zbiór „gubi” element — jest w środku, ale szukany jest w innym kubełku:

```dart
class Pozycja {
  int x;
  Pozycja(this.x);

  @override
  bool operator ==(Object other) => other is Pozycja && other.x == x;

  @override
  int get hashCode => x.hashCode;
}

void main() {
  var p = Pozycja(1);
  var odwiedzone = {p};
  p.x = 2; // zmiana pola wchodzącego do hashCode
  print(odwiedzone.contains(p));
  print(odwiedzone.length);
}
// Oczekiwane wyjście:
// false
// 1
```

Zasada: równość po wartości definiuj tylko dla obiektów **niezmiennych** (pola `final`) — wtedy klucza nie da się zmienić po włożeniu do mapy czy zbioru.

### Rekordy — typy wartościowe za darmo

Jeśli potrzebujesz tylko grupy wartości z równością po wartości, nie pisz klasy — użyj rekordu (pełne omówienie w module [7.1 Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md)). Rekordy mają strukturalne `==` i `hashCode`:

```dart
void main() {
  var a = (x: 1, y: 2);
  var b = (x: 1, y: 2);
  print(a == b);

  var odwiedziny = <({int x, int y}), int>{};
  odwiedziny[a] = (odwiedziny[a] ?? 0) + 1;
  odwiedziny[b] = (odwiedziny[b] ?? 0) + 1;
  print(odwiedziny);

  // Uwaga: pola porównywane są ich własnym ==, a listy porównują tożsamość
  print(([1, 2], 'x') == ([1, 2], 'x'));
}
// Oczekiwane wyjście:
// true
// {(x: 1, y: 2): 2}
// false
```

Ostatnia linia to pułapka: porównanie rekordów z listą w środku się kompiluje, ale listy porównywane są po tożsamości, więc wynik to `false`. Równość zawartości list omawia moduł [1.5 Kolekcje](../01-basics/05-collections.md).

Kiedy klasa, a kiedy rekord? Klasa, gdy potrzebujesz metod, walidacji w konstruktorze, nazwanego typu w API albo hierarchii; rekord — do lokalnego grupowania wartości, kluczy złożonych i wielu wartości zwracanych.

> **We Flutterze:** frameworki zarządzania stanem porównują stare i nowe obiekty stanu przez `==`, żeby zdecydować o przebudowie. Klasa stanu bez nadpisanego `==` (albo z modyfikowalnymi polami) to częsta przyczyna „ekran się nie odświeża” albo „odświeża się za często”.

---

## Podsumowanie

1. `extends` daje jedną nadklasę, dziedziczenie implementacji i podtypowanie; wszystkie metody są wirtualne.
2. Super-parametry (`super.imie`) przekazują argumenty do konstruktora nadklasy; `@override` jest wymagane przez zalecane linty.
3. Każda klasa definiuje interfejs, ale interfejsy są **nominalne**: bez `implements` pasujące metody nic nie dają.
4. `abstract interface class` deklaruje sam kontrakt; pojedynczą operację wyrażaj typem funkcyjnym, który jest strukturalny.
5. `implements` klasy konkretnej pozwala pisać atrapy do testów.
6. Domyślne `==` porównuje tożsamość (jak porównanie wskaźników); równość po wartości wymaga nadpisania `==` **i** `hashCode` (`Object.hash`) — najlepiej tylko w klasach niezmiennych.
7. Rekordy mają równość strukturalną od razu i dobrze sprawdzają się jako klucze map.

---

## Ćwiczenia

### Ćwiczenie 1: Wirtualność i równość (Przewidź wynik)

Co wypisze program?

```dart
class Zwierze {
  String dzwiek() => '...';
  String przedstaw() => 'Mówię: ${dzwiek()}';
}

class Kot extends Zwierze {
  @override
  String dzwiek() => 'miau';
}

class Id(final int wartosc) {
  @override
  bool operator ==(Object other) => other is Id && other.wartosc == wartosc;

  @override
  int get hashCode => wartosc.hashCode;
}

void main() {
  Zwierze z = Kot();
  print(z.przedstaw());
  print(z is Kot);

  var a = Id(7);
  print(a == Id(7));
  print(identical(a, Id(7)));
  print({a, Id(7), Id(8)}.length);
  print((1, 'a') == (1, 'a'));
}
```

<details>
<summary>Odpowiedź</summary>

```
Mówię: miau
true
true
false
2
true
```

`przedstaw()` jest zdefiniowane w `Zwierze`, ale `dzwiek()` jest wirtualne, więc wykonuje się wersja z `Kot`. `Id` ma równość po wartości, więc `a == Id(7)`, ale to nadal różne obiekty (`identical` → `false`); w zbiorze `a` i `Id(7)` liczą się jako jeden element. Rekordy porównują pola.
</details>

### Ćwiczenie 2: Niejawny interfejs (Znajdź błąd)

```dart
// ❌ BŁĄD KOMPILACJI — nawyk z języków, w których interfejs spełnia się niejawnie
abstract interface class Magazyn {
  String? pobierz(String klucz);
  void zapisz(String klucz, String wartosc);
}

class MagazynPamieciowy {
  final _dane = <String, String>{};
  String? pobierz(String klucz) => _dane[klucz];
  void zapisz(String klucz, String wartosc) => _dane[klucz] = wartosc;
}

String powitanie(Magazyn m) => 'Witaj, ${m.pobierz('imie') ?? 'nieznajomy'}';

void main() {
  var m = MagazynPamieciowy();
  m.zapisz('imie', 'Ola');
  print(powitanie(m));
  // Błąd: The argument type 'MagazynPamieciowy' can't be assigned to the
  // parameter type 'Magazyn'.
}
```

Dlaczego to się nie kompiluje i jak to naprawić?

<details>
<summary>Odpowiedź</summary>

Interfejsy w Darcie są nominalne: `MagazynPamieciowy` ma pasujące metody, ale nie deklaruje, że jest `Magazyn`. Poprawka: `class MagazynPamieciowy implements Magazyn` i `@override` przy obu metodach (bez `@override` lint `annotate_overrides` zgłosi uwagę).

```dart
abstract interface class Magazyn {
  String? pobierz(String klucz);
  void zapisz(String klucz, String wartosc);
}

class MagazynPamieciowy implements Magazyn {
  final _dane = <String, String>{};

  @override
  String? pobierz(String klucz) => _dane[klucz];

  @override
  void zapisz(String klucz, String wartosc) => _dane[klucz] = wartosc;
}

String powitanie(Magazyn m) => 'Witaj, ${m.pobierz('imie') ?? 'nieznajomy'}';

void main() {
  var m = MagazynPamieciowy();
  print(powitanie(m));
  m.zapisz('imie', 'Ola');
  print(powitanie(m));
}
// Oczekiwane wyjście:
// Witaj, nieznajomy
// Witaj, Ola
```
</details>

### Ćwiczenie 3: Obiekt jako klucz mapy (Przepisz idiomatycznie)

Poniższy kod liczy trafienia, sklejając współrzędne w tekstowy klucz — to obejście, bo `Pole` nie ma równości po wartości. Przepisz go idiomatycznie: kluczem mapy ma być samo `Pole` z poprawnie nadpisanymi `==` i `hashCode` (a w komentarzu napisz, jak wyglądałaby wersja z rekordem). Przy okazji pozbądź się pary `containsKey` + `!`.

```dart
class Pole(final int wiersz, final int kolumna);

void main() {
  var trafienia = <String, int>{};
  var strzaly = [Pole(1, 1), Pole(2, 3), Pole(1, 1)];
  for (var s in strzaly) {
    var klucz = '${s.wiersz},${s.kolumna}';
    if (trafienia.containsKey(klucz)) {
      trafienia[klucz] = trafienia[klucz]! + 1;
    } else {
      trafienia[klucz] = 1;
    }
  }
  print('${trafienia.length} ${trafienia['1,1']}');
}
// Oczekiwane wyjście:
// 2 2
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
class Pole(final int wiersz, final int kolumna) {
  @override
  bool operator ==(Object other) =>
      other is Pole && other.wiersz == wiersz && other.kolumna == kolumna;

  @override
  int get hashCode => Object.hash(wiersz, kolumna);
}

void main() {
  var trafienia = <Pole, int>{};
  var strzaly = [Pole(1, 1), Pole(2, 3), Pole(1, 1)];
  for (var s in strzaly) {
    // brak klucza to null, więc ?? 0 zastępuje osobne containsKey
    trafienia[s] = (trafienia[s] ?? 0) + 1;
  }
  print('${trafienia.length} ${trafienia[Pole(1, 1)]}');

  // Wersja z rekordem: typedef Pole = ({int wiersz, int kolumna});
  // i klucze (wiersz: 1, kolumna: 1) — == i hashCode są wtedy wbudowane.
}
// Oczekiwane wyjście:
// 2 2
```

Bez nadpisania `==`/`hashCode` mapa miałaby 3 klucze, a `trafienia[Pole(1, 1)]` zwróciłoby `null` — każdy `Pole(1, 1)` byłby innym obiektem.
</details>

### Ćwiczenie 4: Wersje semantyczne (Zadanie)

Napisz klasę `Wersja` (pola `major`, `minor`, `patch`), która:

- implementuje `Comparable<Wersja>` (metoda `int compareTo(Wersja other)`): porównuje najpierw `major`, przy remisie `minor`, potem `patch`,
- ma równość po wartości (`==`, `hashCode`) i `toString()` w formacie `1.2.0`,
- ma konstruktor `factory Wersja.parsuj(String tekst)`, rzucający `FormatException` dla tekstu innego niż trzy liczby oddzielone kropkami.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `Wersja.parsuj('1.2.0') == Wersja(1, 2, 0)` | `true` |
| `[Wersja(1, 2, 0), Wersja(1, 0, 5), Wersja(0, 9, 9)]..sort()` | `[0.9.9, 1.0.5, 1.2.0]` |
| `Wersja(2, 0, 0).compareTo(Wersja(1, 9, 9)) > 0` | `true` |

**Wskazówki:** `compareTo` liczb zwraca liczbę ujemną, zero lub dodatnią; zwróć wynik pierwszego porównania różnego od zera (`if (wynik != 0) return wynik;`). Operator `??` tu nie pomoże — `compareTo` nigdy nie zwraca `null`. `List.sort()` bez argumentu używa `compareTo`. Do parsowania przyda się `split('.')` i `int.tryParse`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
class Wersja(final int major, final int minor, final int patch)
    implements Comparable<Wersja> {
  factory Wersja.parsuj(String tekst) {
    var czesci = tekst.split('.').map(int.tryParse).toList();
    if (czesci case [int major, int minor, int patch]) {
      return Wersja(major, minor, patch);
    }
    throw FormatException('Niepoprawna wersja', tekst);
  }

  @override
  int compareTo(Wersja other) {
    var wynik = major.compareTo(other.major);
    if (wynik != 0) return wynik;
    wynik = minor.compareTo(other.minor);
    if (wynik != 0) return wynik;
    return patch.compareTo(other.patch);
  }

  @override
  bool operator ==(Object other) =>
      other is Wersja &&
      other.major == major &&
      other.minor == minor &&
      other.patch == patch;

  @override
  int get hashCode => Object.hash(major, minor, patch);

  @override
  String toString() => '$major.$minor.$patch';
}

void main() {
  print(Wersja.parsuj('1.2.0') == Wersja(1, 2, 0));
  print([Wersja(1, 2, 0), Wersja(1, 0, 5), Wersja(0, 9, 9)]..sort());
  print(Wersja(2, 0, 0).compareTo(Wersja(1, 9, 9)) > 0);
  try {
    Wersja.parsuj('1.x');
  } on FormatException catch (e) {
    print('${e.message}: ${e.source}');
  }
}
// Oczekiwane wyjście:
// true
// [0.9.9, 1.0.5, 1.2.0]
// true
// Niepoprawna wersja: 1.x
```

Wzorzec listowy `[int major, int minor, int patch]` w `if-case` sprawdza naraz długość listy i to, że żaden element nie jest `null` (szczegóły w module 7.1).
</details>

---

**Następny moduł:** [Mixiny](03-mixins.md)
