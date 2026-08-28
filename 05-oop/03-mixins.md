---
id: "5.3"
title: "Mixiny"
difficulty: "intermediate"
section: "05-oop"
prerequisites:
  - "Dziedziczenie, interfejsy i równość obiektów"
---

# 5.3 Mixiny

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Dziedziczenie, interfejsy i równość obiektów](02-inheritance.md)
- **Cele nauki:**
  1. Deklarować mixiny (`mixin`) i dołączać je do klas (`with`), także ze stanem i z wymaganymi składowymi
  2. Rozumieć linearyzację: kolejność mixinów, łańcuch wywołań `super` i rozwiązywanie konfliktów nazw
  3. Ograniczać mixin klauzulą `on` i znać `mixin class` z Dart 3
  4. Świadomie wybierać między mixinem, dziedziczeniem a kompozycją

---

## W pigułce

| Konstrukcja | W Darcie | Na co uważać |
|-------------|----------|--------------|
| `mixin M` + `with M` | Pola i metody mixinu stają się częścią obiektu; nie ma osobnego „pola z mixinem” | Każda klasa dostaje własną kopię stanu mixinu |
| Wymagane składowe | Mixin może zadeklarować abstrakcyjny getter/metodę, które klasa **musi** dostarczyć | Metody mixinu wołają je wirtualnie — widzą dane klasy |
| Typ | Klasa z `with M` **jest** podtypem `M` | Mixin możesz użyć jako typu parametru i w `is` |
| Konflikt nazw | Wygrywa mixin wymieniony **ostatni** | Kompilator nie ostrzega — kolejność w `with` zmienia zachowanie |
| `super` w mixinie | Woła poprzednie ogniwo łańcucha | Pozwala „nakładać” zachowania warstwami |
| `on Typ` | Mixin tylko nad nadklasą będącą `Typ` | Samo `implements Typ` w klasie docelowej nie wystarczy |

Kompozycja (pole + delegowanie) nadal jest dobrym, często najlepszym wyborem. Mixin opłaca się, gdy ten sam kawałek zachowania ma trafić do wielu niepowiązanych klas.

---

## `mixin` i `with`

Klasa ma jedną nadklasę, ale może dołączyć dowolnie wiele mixinów. Mixin deklaruje się słowem `mixin`; nie ma konstruktorów i nie można utworzyć jego instancji.

```dart
mixin Logowanie {
  final _log = <String>[]; // mixin może mieć stan

  void loguj(String wiadomosc) => _log.add('[$runtimeType] $wiadomosc');

  List<String> get historia => List.unmodifiable(_log);
}

class UslugaPlatnosci with Logowanie {
  void zaplac(double kwota) => loguj('płatność $kwota zł');
}

class Magazyn with Logowanie {
  void wydaj(String towar) => loguj('wydano: $towar');
}

void main() {
  var platnosci = UslugaPlatnosci()
    ..zaplac(99.99)
    ..zaplac(10);
  var magazyn = Magazyn()..wydaj('kawa');

  print(platnosci.historia);
  print(magazyn.historia);

  Logowanie cokolwiek = magazyn; // klasa z mixinem jest jego podtypem
  print(cokolwiek.historia.length);
}
// Oczekiwane wyjście:
// [[UslugaPlatnosci] płatność 99.99 zł, [UslugaPlatnosci] płatność 10.0 zł]
// [[Magazyn] wydano: kawa]
// 1
```

Każdy obiekt dostaje **własną** listę `_log` — pola mixinu są kopiowane do każdej klasy, która go dołącza, tak jak pola zadeklarowane w niej samej.

Mixin jest też zwykłym typem: możesz go użyć jako typu parametru, sprawdzać przez `is`, a nawet zaimplementować przez `implements` (wtedy, jak przy każdym interfejsie, dostarczasz wszystko sam). Nie służy więc „wyłącznie do `with`”.

### Wymagane składowe

Mixin może zadeklarować abstrakcyjny getter lub metodę. Klasa, która go dołącza, musi je dostarczyć — dzięki temu mixin może opierać swoją logikę na danych klasy.

```dart
mixin Porownywalny<T extends Porownywalny<T>> {
  // Wymaganie: klasa musi podać klucz porównania
  num get klucz;

  bool wiekszyNiz(T inny) => klucz > inny.klucz;
  bool mniejszyNiz(T inny) => klucz < inny.klucz;
}

class Produkt with Porownywalny<Produkt> {
  final String nazwa;
  final double cena;
  Produkt(this.nazwa, this.cena);

  @override
  num get klucz => cena;
}

class Zawodnik with Porownywalny<Zawodnik> {
  final int punkty;
  Zawodnik(this.punkty);

  @override
  num get klucz => punkty;
}

void main() {
  print(Produkt('kawa', 30).wiekszyNiz(Produkt('herbata', 12)));
  print(Zawodnik(3).mniejszyNiz(Zawodnik(8)));
  // Produkt('kawa', 30).wiekszyNiz(Zawodnik(8)) — błąd kompilacji:
  // parametr typu T pilnuje, by porównywać tylko obiekty tej samej klasy
}
// Oczekiwane wyjście:
// true
// true
```

---

## Linearyzacja: kolejność ma znaczenie

Deklaracja `class C extends Baza with A, B` tworzy łańcuch klas pośrednich:

```
Object → Baza → Baza z A → (Baza z A) z B → C
```

Każdy mixin staje się „nadklasą” następnego ogniwa. Z tego wynikają dwie zasady:

1. **Konflikt nazw:** jeśli `A` i `B` mają metodę o tej samej nazwie, obowiązuje wersja położona najniżej w łańcuchu, czyli z mixinu wymienionego **ostatni** (a jeśli klasa `C` sama ją definiuje — z `C`).
2. **`super` w mixinie** odnosi się do poprzedniego ogniwa, nie do konkretnej klasy. Mixiny, które nadpisują metodę i wołają `super`, nakładają się na siebie jak warstwy.

Żeby mixin mógł wołać `super.zapisz(...)`, musi wiedzieć, że coś pod nim tę metodę ma. Służy do tego klauzula `on Typ` — mixin można wtedy dołączyć tylko nad klasą, która jest podtypem `Typ`:

```dart
abstract class Repozytorium {
  final zapisane = <String>[];

  void zapisz(String dane) => zapisane.add(dane);
}

mixin Walidacja on Repozytorium {
  @override
  void zapisz(String dane) {
    if (dane.trim().isEmpty) {
      print('  walidacja: odrzucono pusty wpis');
      return;
    }
    super.zapisz(dane);
  }
}

mixin Normalizacja on Repozytorium {
  @override
  void zapisz(String dane) {
    print('  normalizacja: "$dane"');
    super.zapisz(dane.trim().toLowerCase());
  }
}

// Wywołanie trafia najpierw do mixinu wymienionego OSTATNI
class RepoA extends Repozytorium with Walidacja, Normalizacja {}

class RepoB extends Repozytorium with Normalizacja, Walidacja {}

void main() {
  print('A (Normalizacja → Walidacja → Repozytorium):');
  var a = RepoA()
    ..zapisz('  Kawa ')
    ..zapisz('   ');
  print('  zapisane: ${a.zapisane}');

  print('B (Walidacja → Normalizacja → Repozytorium):');
  var b = RepoB()
    ..zapisz('  Kawa ')
    ..zapisz('   ');
  print('  zapisane: ${b.zapisane}');
}
// Oczekiwane wyjście:
// A (Normalizacja → Walidacja → Repozytorium):
//   normalizacja: "  Kawa "
//   normalizacja: "   "
//   walidacja: odrzucono pusty wpis
//   zapisane: [kawa]
// B (Walidacja → Normalizacja → Repozytorium):
//   normalizacja: "  Kawa "
//   walidacja: odrzucono pusty wpis
//   zapisane: [kawa]
```

W wariancie A pusty wpis najpierw przechodzi przez normalizację (bo `Normalizacja` jest ostatnia, więc wywołanie trafia do niej pierwszej), a dopiero potem jest odrzucany. W B walidacja odcina go wcześniej. Ten sam zestaw mixinów, inna kolejność — inne zachowanie.

### Konflikt nazw: ostatni wygrywa, bez ostrzeżenia

```dart
mixin A {
  String kto() => 'A';
}

mixin B {
  String kto() => 'B';
}

class C with A, B {}

class D with B, A {}

void main() {
  print(C().kto()); // B — ostatni mixin wygrywa
  print(D().kto()); // A
}
// Oczekiwane wyjście:
// B
// A
```

> **Pułapka:** kompilator nie ostrzeże cię, że dwa mixiny dostarczają tę samą metodę. Zmiana kolejności w `with` potrafi po cichu zmienić zachowanie. Jeśli konflikt jest możliwy, nadpisz metodę w klasie i jawnie zdecyduj, co ma się stać.

---

## Klauzula `on` — wymagania wobec klasy bazowej

`on Typ` oznacza: „tę klasę mieszam tylko nad czymś, co już jest `Typ`”. Daje to dostęp do składowych `Typ` (także przez `super`). Wymaganie dotyczy **nadklasy** w miejscu dołączenia — nie wystarczy, że klasa docelowa sama zadeklaruje `implements Typ`.

```dart
// ❌ BŁĄD KOMPILACJI — mixin z on dołączony do klasy, która nie dziedziczy po Zwierze
class Zwierze {
  String dzwiek() => '...';
}

mixin Glosne on Zwierze {
  String krzyknij() => dzwiek().toUpperCase();
}

class Robot with Glosne {}
// Błąd: 'Glosne' can't be mixed onto 'Object' because 'Object' doesn't
// implement 'Zwierze'. Try extending the class 'Glosne'.
// (analizator zgłasza tu też: Missing concrete implementation of
// 'Zwierze.dzwiek'.)
```

Poprawnie: `class Pies extends Zwierze with Glosne { ... }`.

---

## `mixin class` i zmiana w Dart 3

Do Dart 2.19 w `with` można było użyć każdej klasy, która nie deklarowała konstruktorów i dziedziczyła wprost po `Object`. Od Dart 3 klasa i mixin to osobne pojęcia: zwykłej klasy nie wmieszasz.

```dart
// ❌ BŁĄD KOMPILACJI — zwykła klasa użyta jako mixin
class Identyfikowalny {
  int id = 0;
}

class Dokument with Identyfikowalny {}
// Błąd: The class 'Identyfikowalny' can't be used as a mixin because it's
// neither a mixin class nor a mixin.
```

Jeśli typ ma pełnić obie role — zwykłej klasy (instancje, `extends`) i mixinu — zadeklaruj go jako `mixin class`. Taka deklaracja nie może mieć `extends`, `with` ani `on`.

```dart
mixin class Identyfikowalny {
  int id = 0;
  String get oznaczenie => '#$id';
}

class Dokument with Identyfikowalny {
  final String tytul;
  Dokument(this.tytul);
}

class Encja extends Identyfikowalny {}

void main() {
  var d = Dokument('Raport')..id = 42;
  var e = Encja()..id = 7;
  var samodzielny = Identyfikowalny()..id = 1;
  print('${d.tytul} ${d.oznaczenie}, ${e.oznaczenie}, ${samodzielny.oznaczenie}');
}
// Oczekiwane wyjście:
// Raport #42, #7, #1
```

Pozostałe modyfikatory (`base mixin` itd.) omawia moduł 5.5.

---

## Mixin, dziedziczenie czy kompozycja?

| Sytuacja | Wybór |
|----------|-------|
| Klasa „ma” współpracownika (repozytorium, klienta HTTP), którego można podmienić | **kompozycja** — pole + delegowanie |
| To samo zachowanie (logowanie, powiadamianie słuchaczy, liczniki) w wielu niepowiązanych klasach | **mixin** |
| Rodzina typów, w której podtyp naprawdę „jest” nadtypem i współdzieli implementację | **`extends`** |
| Wymienne implementacje jednego kontraktu | **`implements`** |

Kompozycja ma jedną przewagę, której mixin nie daje: współpracownika możesz podać z zewnątrz (np. atrapę w teście). Mixin jest „wtopiony” w klasę na etapie kompilacji.

> **We Flutterze:** mixiny spotkasz od pierwszego dnia: `class _StanEkranu extends State<Ekran> with SingleTickerProviderStateMixin` (dostarcza zegar animacji) czy `class Koszyk with ChangeNotifier` (lista słuchaczy i `notifyListeners()`). To dokładnie wzorce z tego modułu: mixin ze stanem, z `on` oraz łańcuchem `super` w metodach cyklu życia.

---

## Podsumowanie

1. `mixin` deklaruje wielokrotnie używalny fragment klasy: pola, metody, gettery, wymagane (abstrakcyjne) składowe; `with` dołącza jeden lub wiele mixinów.
2. Klasa z mixinem jest jego podtypem; mixin można też użyć jako typu i zaimplementować przez `implements`.
3. `extends Baza with A, B` tworzy łańcuch Baza → A → B → klasa; ostatni mixin wygrywa konflikty nazw — bez ostrzeżenia ani błędu kompilacji.
4. `super` w mixinie wywołuje poprzednie ogniwo łańcucha, co pozwala nakładać zachowania; kolejność w `with` zmienia wynik.
5. `on Typ` wymaga, by nadklasa w miejscu dołączenia była podtypem `Typ`.
6. Od Dart 3 zwykłej klasy nie można wmieszać; do obu ról służy `mixin class`.
7. Kompozycja pozostaje domyślnym wyborem; mixin — dla zachowania współdzielonego przez niepowiązane klasy.

---

## Ćwiczenia

### Ćwiczenie 1: Łańcuch `super` (Przewidź wynik)

Co wypisze program?

```dart
class Baza {
  String opis() => 'Baza';
}

mixin X on Baza {
  @override
  String opis() => 'X(${super.opis()})';
}

mixin Y on Baza {
  @override
  String opis() => 'Y(${super.opis()})';
}

class P extends Baza with X, Y {}

class Q extends Baza with Y, X {
  @override
  String opis() => 'Q:${super.opis()}';
}

void main() {
  print(P().opis());
  print(Q().opis());
  Y y = Q(); // Q jest podtypem każdego dołączonego mixinu
  print(y.opis());
}
```

<details>
<summary>Odpowiedź</summary>

```
Y(X(Baza))
Q:X(Y(Baza))
Q:X(Y(Baza))
```

W `P` łańcuch to Baza → X → Y, więc wywołanie trafia do `Y`, jej `super` do `X`, a stamtąd do `Baza`. W `Q` kolejność mixinów jest odwrotna, a sama klasa dokłada jeszcze jedną warstwę na wierzchu. Trzecia linia: `Q` jest podtypem `Y`, ale typ zmiennej nie zmienia wyboru implementacji — wywołanie jest wirtualne, więc wykonuje się `Q.opis()`.
</details>

### Ćwiczenie 2: Dwa mixiny, jedna nazwa (Znajdź błąd)

Autor tego kodu dołączył do klasy dwa mixiny i spodziewał się, że kompilator zgłosi konflikt metod `reset` (w wielu językach dwie odziedziczone metody o tej samej nazwie to błąd):

```dart
mixin Licznik {
  int wartosc = 0;
  void zwieksz() => wartosc++;
  void reset() => wartosc = 0;
}

mixin Bufor {
  final elementy = <String>[];
  void dodaj(String e) => elementy.add(e);
  void reset() => elementy.clear();
}

class Kolejka with Licznik, Bufor {
  void przyjmij(String e) {
    dodaj(e);
    zwieksz();
  }
}

void main() {
  var k = Kolejka()
    ..przyjmij('a')
    ..przyjmij('b')
    ..reset();
  print('${k.wartosc} ${k.elementy}');
}
```

Co wypisze program, dlaczego to błąd logiczny i jak go naprawić?

<details>
<summary>Odpowiedź</summary>

Wypisze `2 []`. Konflikt nie jest błędem — wygrywa `Bufor.reset` (mixin ostatni), więc licznik nie jest zerowany. Napraw to, nadpisując `reset` w klasie i jawnie wywołując obie wersje. W mixinach bez `on` nie możesz zawołać `super.reset()` obu naraz, więc najprościej nazwać metody jednoznacznie albo dodać w klasie:

```dart
mixin Licznik {
  int wartosc = 0;
  void zwieksz() => wartosc++;
  void resetLicznika() => wartosc = 0;
}

mixin Bufor {
  final elementy = <String>[];
  void dodaj(String e) => elementy.add(e);
  void wyczyscBufor() => elementy.clear();
}

class Kolejka with Licznik, Bufor {
  void przyjmij(String e) {
    dodaj(e);
    zwieksz();
  }

  void reset() {
    resetLicznika();
    wyczyscBufor();
  }
}

void main() {
  var k = Kolejka()
    ..przyjmij('a')
    ..przyjmij('b')
    ..reset();
  print('${k.wartosc} ${k.elementy}');
}
// Oczekiwane wyjście:
// 0 []
```
</details>

### Ćwiczenie 3: Wspólny znacznik czasu (Przepisz idiomatycznie)

Poniższy kod działa, ale pola audytu i metoda `opis()` są powielone w każdej klasie dokumentu. Przepisz go z użyciem mixinu `Audyt`, tak by `oznacz()` i `opis()` istniały w jednym miejscu. Wskazówka: `opis()` potrzebuje informacji z klasy — zadeklaruj ją w mixinie jako wymaganą składową.

```dart
class Faktura {
  final String numer;
  int utworzono = 0;
  String autor = '?';
  Faktura(this.numer);

  void oznacz(String autor, int czas) {
    this.autor = autor;
    utworzono = czas;
  }

  String opis() => 'Faktura $numer ($autor, $utworzono)';
}

class Umowa {
  final List<String> strony;
  int utworzono = 0;
  String autor = '?';
  Umowa(this.strony);

  void oznacz(String autor, int czas) {
    this.autor = autor;
    utworzono = czas;
  }

  String opis() => 'Umowa ${strony.join(' – ')} ($autor, $utworzono)';
}

void main() {
  print((Faktura('FV/1')..oznacz('anna', 1700000000)).opis());
  print((Umowa(['Firma A', 'Firma B'])..oznacz('bartek', 1700000500)).opis());
}
// Oczekiwane wyjście:
// Faktura FV/1 (anna, 1700000000)
// Umowa Firma A – Firma B (bartek, 1700000500)
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
mixin Audyt {
  int utworzono = 0;
  String autor = '?';

  // Wymaganie wobec klasy — każda dostarcza własną nazwę
  String get nazwaDokumentu;

  void oznacz(String autor, int czas) {
    this.autor = autor;
    utworzono = czas;
  }

  // Jedna implementacja dla wszystkich klas — wywołuje wirtualnie getter klasy
  String opis() => '$nazwaDokumentu ($autor, $utworzono)';
}

class Faktura with Audyt {
  final String numer;
  Faktura(this.numer);

  @override
  String get nazwaDokumentu => 'Faktura $numer';
}

class Umowa with Audyt {
  final List<String> strony;
  Umowa(this.strony);

  @override
  String get nazwaDokumentu => 'Umowa ${strony.join(' – ')}';
}

void main() {
  var dokumenty = <Audyt>[
    Faktura('FV/1')..oznacz('anna', 1700000000),
    Umowa(['Firma A', 'Firma B'])..oznacz('bartek', 1700000500),
  ];
  for (var d in dokumenty) {
    print(d.opis());
  }
}
// Oczekiwane wyjście:
// Faktura FV/1 (anna, 1700000000)
// Umowa Firma A – Firma B (bartek, 1700000500)
```

Mixin deklaruje `nazwaDokumentu` jako wymaganie i dostarcza `opis()` raz — jego metoda wywołuje wirtualnie getter klasy, więc nie trzeba jej powielać. Dodatkowo obie klasy są teraz podtypami `Audyt`, więc możesz je trzymać w jednej liście.
</details>

### Ćwiczenie 4: Obserwowalny licznik (Zadanie)

Napisz mixin `Obserwowalny` (uproszczony odpowiednik `ChangeNotifier` z Fluttera):

- prywatna lista słuchaczy typu `void Function()`,
- metody `dodajSluchacza(void Function() s)`, `usunSluchacza(void Function() s)` i `powiadom()` (wywołuje wszystkich słuchaczy).

Następnie klasy `Licznik` (metoda `zwieksz()`, getter `wartosc`) i `Koszyk` (metoda `dodaj(String)`, getter `liczba`) — obie z mixinem, wołające `powiadom()` po każdej zmianie. W `main` podłącz słuchaczy i pokaż, że po `usunSluchacza` przestają dostawać powiadomienia.

| Akcja | Oczekiwane wyjście |
|-------|-------------------|
| `licznik.zwieksz()` (słuchacz podłączony) | `licznik: 1` |
| `koszyk.dodaj('kawa')` | `koszyk: 1 szt.` |
| `usunSluchacza(...)`, potem `licznik.zwieksz()` | brak wyjścia, ale `licznik.wartosc == 2` |

**Wskazówki:** słuchacza usuwasz przez `remove` — działa, bo przekazujesz ten sam obiekt funkcji (zapisz lambdę w zmiennej). Iteruj po kopii listy (`[..._sluchacze]`), żeby słuchacz mógł się bezpiecznie wypisać w trakcie powiadamiania.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
mixin Obserwowalny {
  final _sluchacze = <void Function()>[];

  void dodajSluchacza(void Function() s) => _sluchacze.add(s);
  void usunSluchacza(void Function() s) => _sluchacze.remove(s);

  void powiadom() {
    for (var s in [..._sluchacze]) {
      s();
    }
  }
}

class Licznik with Obserwowalny {
  int _wartosc = 0;
  int get wartosc => _wartosc;

  void zwieksz() {
    _wartosc++;
    powiadom();
  }
}

class Koszyk with Obserwowalny {
  final _produkty = <String>[];
  int get liczba => _produkty.length;

  void dodaj(String produkt) {
    _produkty.add(produkt);
    powiadom();
  }
}

void main() {
  var licznik = Licznik();
  var koszyk = Koszyk();

  void pokazLicznik() => print('licznik: ${licznik.wartosc}');
  licznik.dodajSluchacza(pokazLicznik);
  koszyk.dodajSluchacza(() => print('koszyk: ${koszyk.liczba} szt.'));

  licznik.zwieksz();
  koszyk.dodaj('kawa');

  licznik.usunSluchacza(pokazLicznik);
  licznik.zwieksz(); // nikt nie słucha
  print('wartość po cichu: ${licznik.wartosc}');
}
// Oczekiwane wyjście:
// licznik: 1
// koszyk: 1 szt.
// wartość po cichu: 2
```
</details>

---

**Następny moduł:** [Typy wyliczeniowe (enum)](04-enums.md)
