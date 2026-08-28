---
id: "5.4"
title: "Typy wyliczeniowe (enum)"
difficulty: "intermediate"
section: "05-oop"
prerequisites:
  - "Switch i dopasowywanie wzorców"
  - "Dziedziczenie, interfejsy i równość obiektów"
---

# 5.4 Typy wyliczeniowe (enum)

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Switch i dopasowywanie wzorców](../02-control-flow/02-switch-patterns.md), [Dziedziczenie, interfejsy i równość obiektów](02-inheritance.md)
- **Cele nauki:**
  1. Deklarować typy wyliczeniowe i korzystać z `values`, `name`, `index`, `byName`
  2. Wykorzystywać wyczerpujący `switch` i skróty z kropką (dot shorthands, Dart 3.10)
  3. Tworzyć rozszerzone enumy (enhanced enums) z polami, konstruktorem, metodami i interfejsami
  4. Wybierać między `enum` a klasą `sealed`

---

## W pigułce

Jeśli przywykłeś do „enumów” jako nazwanych stałych całkowitych, enum w Darcie jest czymś innym:

| Cecha | W Darcie | Na co uważać |
|-------|----------|--------------|
| Wartości | **Obiekty**, zbiór zamknięty — nowej instancji nie utworzysz | Nie ma „wartości spoza listy” typu `Status(42)` |
| Tekst | `name` i `toString()` są wbudowane | Nie piszesz ręcznie konwersji na napis |
| Lista wartości | `Status.values` | Kolejność = kolejność deklaracji |
| `index` | Pozycja w deklaracji | Nie utrwalaj go — zmienia się po przestawieniu wartości |
| `switch` | Musi obsłużyć każdą wartość (błąd kompilacji) | Gałąź `_`/`default` wyłącza tę ochronę |
| Dane powiązane z wartością | Pola, konstruktor i metody w samym enumie | Pola muszą być `final` |

---

## Podstawy

```dart
enum Status { nowe, wyslane, dostarczone }

void main() {
  var s = Status.wyslane;

  print(s); // toString(): nazwa typu i wartości
  print(s.name); // sama nazwa
  print(s.index); // pozycja w deklaracji, od 0
  print(Status.values); // wszystkie wartości, w kolejności deklaracji
  print(s == Status.wyslane); // każda wartość istnieje w jednym egzemplarzu
  print(Status.values.byName('dostarczone'));
}
// Oczekiwane wyjście:
// Status.wyslane
// wyslane
// 1
// [Status.nowe, Status.wyslane, Status.dostarczone]
// true
// Status.dostarczone
```

Wartości enuma są stałymi (`const`), więc mogą być wartościami domyślnymi parametrów, elementami stałych list i kluczami map. Nie da się utworzyć nowej wartości ani rozszerzyć enuma:

```dart
// ❌ BŁĄD KOMPILACJI — tworzenie instancji enuma
enum Status { nowe, wyslane }

void main() {
  var s = Status();
  // Błąd: Generative enum constructors can only be used to create an enum
  // constant. Try using an enum value, or a factory constructor.
  print(s);
}
```

### Zamiana na tekst i z tekstu

Przy zapisie do pliku, bazy czy JSON-a zapisuj **`name`**, nie `index`. Indeks zmieni się, gdy ktoś doda wartość w środku listy albo posortuje deklarację — i stare dane po cichu zaczną znaczyć co innego. To klasyczna pułapka enumów opartych na liczbach; w Darcie łatwo jej uniknąć, bo `name` masz za darmo.

`values.byName` rzuca `ArgumentError` dla nieznanej nazwy. Jeśli tekst pochodzi z zewnątrz, wygodniej użyć `asNameMap()`, które zwraca mapę nazwa → wartość, a więc `null` dla braku:

```dart
enum Status { nowe, wyslane, dostarczone }

Status? parsujStatus(String tekst) => Status.values.asNameMap()[tekst];

void main() {
  print(parsujStatus('wyslane'));
  print(parsujStatus('zgubione'));

  try {
    Status.values.byName('zgubione');
  } on ArgumentError catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// Status.wyslane
// null
// No enum value with that name
```

---

## Wyczerpujący `switch`

Kompilator zna wszystkie wartości enuma, więc `switch` (instrukcja i wyrażenie, moduł 2.2) musi obsłużyć każdą z nich — inaczej kod się nie skompiluje:

```dart
// ❌ BŁĄD KOMPILACJI — switch nie obsługuje wszystkich wartości
enum Status { nowe, wyslane, dostarczone }

String opis(Status s) => switch (s) {
  Status.nowe => 'przyjęte',
  Status.wyslane => 'w drodze',
};
// Błąd: The type 'Status' isn't exhaustively matched by the switch cases since
// it doesn't match the pattern 'Status.dostarczone'. Try adding a wildcard
// pattern or cases that match 'Status.dostarczone'.
```

To największa przewaga enuma nad zwykłymi stałymi: gdy dodasz nową wartość, kompilator wskaże **każde** miejsce, które trzeba uzupełnić. Dlatego nie dodawaj gałęzi `_`/`default` do `switch` po enumie „na wszelki wypadek” — wyłączysz tę ochronę.

### Skróty z kropką (dot shorthands)

Od Dart 3.10, tam gdzie kompilator zna oczekiwany typ, zamiast `Status.wyslane` możesz pisać `.wyslane`: we wzorcach `case`, w przypisaniu do zmiennej o znanym typie, w argumentach, w wartościach domyślnych i po prawej stronie `==`.

```dart
enum Status { nowe, wyslane, dostarczone }

String opis(Status s) => switch (s) {
  .nowe => 'przyjęte',
  .wyslane => 'w drodze',
  .dostarczone => 'doręczone',
};

void wyslij({Status poczatkowy = .nowe}) {
  print('start: ${opis(poczatkowy)}');
}

void main() {
  Status s = .wyslane; // typ znany z deklaracji
  print(opis(s));
  print(s == .wyslane);
  wyslij();
  wyslij(poczatkowy: .dostarczone);
}
// Oczekiwane wyjście:
// w drodze
// true
// start: przyjęte
// start: doręczone
```

Skrót wymaga typu z kontekstu: `var s = .wyslane;` się nie skompiluje, bo `var` nie mówi, jakiego typu oczekujemy. Ten sam mechanizm działa dla statycznych składowych i konstruktorów innych klas, np. `Duration d = .zero;`.

> **We Flutterze:** parametry widżetów to często enumy (`MainAxisAlignment.center`, `TextAlign.left`, `BoxFit.cover`). Ze skrótami piszesz `mainAxisAlignment: .center` — kod układu robi się wyraźnie krótszy.

---

## Rozszerzone enumy (enhanced enums)

Enum może mieć pola, konstruktor, gettery i metody — jak klasa, z kilkoma ograniczeniami:

- konstruktor jest zawsze stały (`const`), a pola muszą być `final`,
- wartości wymienia się na początku, każda z argumentami konstruktora, a po ostatniej stawia się średnik,
- nie można rozszerzać enuma ani nadpisywać `index`, `==` czy `hashCode`.

Klasyczny zapis:

```dart
enum Waluta {
  pln('zł', 2),
  eur('€', 2),
  jpy('¥', 0);

  final String symbol;
  final int miejscaPoPrzecinku;

  const Waluta(this.symbol, this.miejscaPoPrzecinku);

  String formatuj(double kwota) =>
      '${kwota.toStringAsFixed(miejscaPoPrzecinku)} $symbol';
}

void main() {
  print(Waluta.pln.formatuj(12.5));
  print(Waluta.jpy.formatuj(1234.56));
}
// Oczekiwane wyjście:
// 12.50 zł
// 1235 ¥
```

Ten sam enum z konstruktorem głównym (Dart 3.13, moduł 5.1) — parametry `final` w nagłówku deklarują pola:

```dart
enum Planeta(final double masa, final double promien) {
  merkury(3.303e+23, 2.4397e6),
  ziemia(5.976e+24, 6.37814e6),
  jowisz(1.9e+27, 7.1492e7);

  static const _g = 6.67300E-11;

  double get grawitacjaNaPowierzchni => _g * masa / (promien * promien);

  double ciezar(double masaCiala) => masaCiala * grawitacjaNaPowierzchni;
}

void main() {
  for (var p in Planeta.values) {
    print('${p.name}: ${p.ciezar(80).toStringAsFixed(1)} N');
  }
}
// Oczekiwane wyjście:
// merkury: 296.2 N
// ziemia: 784.2 N
// jowisz: 1984.5 N
```

```dart
// ❌ BŁĄD KOMPILACJI — enum z polem modyfikowalnym
enum Licznik {
  a;

  int klikniecia = 0;
  // Błąd: Enums can only declare final fields. Try making the field final.
}
```

Wartości enuma są stałymi współdzielonymi przez cały program, więc nie mogą mieć stanu, który się zmienia. Licznik kliknięć trzymaj poza enumem, np. w mapie `Map<Przycisk, int>`.

### Metody statyczne i konstruktory `factory`

Enum może mieć składowe statyczne i konstruktor `factory`, który zwraca **istniejącą** wartość — przydatne przy parsowaniu z innej reprezentacji niż nazwa:

```dart
enum Waluta(final String kod) {
  pln('PLN'),
  eur('EUR');

  factory Waluta.zKodu(String kod) => values.firstWhere(
    (w) => w.kod == kod,
    orElse: () => throw FormatException('Nieznana waluta', kod),
  );
}

void main() {
  print(Waluta.zKodu('EUR'));
  try {
    Waluta.zKodu('USD');
  } on FormatException catch (e) {
    print('${e.message}: ${e.source}');
  }
}
// Oczekiwane wyjście:
// Waluta.eur
// Nieznana waluta: USD
```

### Interfejsy, mixiny i porządek

Enum może implementować interfejsy i dołączać mixiny. Domyślnie wartości enuma **nie** są porównywalne (`compareTo` nie istnieje) — do sortowania po kolejności deklaracji służy `Enum.compareByIndex`, a własny porządek nadasz, implementując `Comparable`:

```dart
abstract interface class MaEtykiete {
  String get etykieta;
}

enum Priorytet(final int waga, final String nazwaWyswietlana)
    implements MaEtykiete, Comparable<Priorytet> {
  niski(1, 'Niski'),
  krytyczny(10, 'KRYTYCZNY'),
  sredni(5, 'Średni');

  @override
  String get etykieta => nazwaWyswietlana;

  @override
  int compareTo(Priorytet inny) => waga.compareTo(inny.waga);
}

void wypisz(List<MaEtykiete> elementy) =>
    print(elementy.map((e) => e.etykieta).join(', '));

void main() {
  var zgloszenia = [Priorytet.sredni, Priorytet.krytyczny, Priorytet.niski];
  var wedlugWagi = [...zgloszenia]..sort(); // Comparable
  var wedlugDeklaracji = [...zgloszenia]..sort(Enum.compareByIndex);

  wypisz(zgloszenia);
  wypisz(wedlugWagi);
  wypisz(wedlugDeklaracji);
}
// Oczekiwane wyjście:
// Średni, KRYTYCZNY, Niski
// Niski, Średni, KRYTYCZNY
// Niski, KRYTYCZNY, Średni
```

---

## `enum` czy klasa `sealed`?

Oba mechanizmy dają zamknięty zbiór możliwości i wyczerpujący `switch`. Różnica jest w tym, **czym** są warianty:

| Pytanie | `enum` | `sealed class` (moduł 5.5) |
|---------|--------|----------------------------|
| Ile jest egzemplarzy każdego wariantu? | dokładnie jeden (stała) | dowolnie wiele obiektów |
| Czy warianty niosą **różne** dane, ustalane w czasie działania? | nie — wszystkie mają te same pola, znane w czasie kompilacji | tak — `Sukces(dane)`, `Blad(komunikat, kod)` |
| Lista wszystkich wariantów w czasie działania | `values` | brak |
| Zapis/odczyt przez nazwę | `name`, `byName` | ręcznie |

Reguła: **stała lista nazwanych wartości → `enum`; warianty z własnymi danymi → `sealed`**. Kolor, dzień tygodnia, waluta, priorytet to enumy. Wynik operacji (sukces z danymi / błąd z komunikatem), zdarzenie wejściowe (kliknięcie w punkcie / naciśnięty klawisz) to hierarchie `sealed`.

> **We Flutterze:** te same dwa narzędzia rządzą stanem ekranu. Prosty tryb (`enum Filtr { wszystkie, aktywne, zakonczone }`) to enum; stan ładowania danych (`Ladowanie`, `Zaladowano(lista)`, `Blad(wiadomosc)`) to zwykle hierarchia `sealed` obsługiwana wyczerpującym `switch` w metodzie `build`.

---

## Podsumowanie

1. `enum` to zamknięty zbiór stałych obiektów; nie utworzysz wartości spoza listy.
2. `name`, `index`, `values`, `byName` i `asNameMap()` są wbudowane — nie piszesz `String()` ręcznie.
3. Utrwalaj `name`, nie `index`: indeks zmienia się po przestawieniu wartości.
4. `switch` po enumie musi być wyczerpujący; nie dodawaj `default`, żeby nie stracić tej kontroli.
5. Skróty z kropką (`.wyslane`, Dart 3.10) działają wszędzie, gdzie typ wynika z kontekstu.
6. Rozszerzone enumy mają pola `final`, stały konstruktor (także główny), metody, `factory`, interfejsy i mixiny.
7. Stała lista wartości → `enum`; warianty z różnymi danymi → `sealed class`.

---

## Ćwiczenia

### Ćwiczenie 1: Nazwy i indeksy (Przewidź wynik)

Co wypisze program?

```dart
enum Rozmiar(final int cm) {
  s(36),
  xl(48),
  m(40);

  bool miesci(int obwod) => obwod <= cm;
}

void main() {
  print(Rozmiar.m.index);
  print(Rozmiar.values.where((r) => r.miesci(41)).map((r) => r.name).toList());
  print([...Rozmiar.values]..sort(Enum.compareByName));
  print(Rozmiar.values.asNameMap()['xxl']?.cm ?? 'brak');
}
```

<details>
<summary>Odpowiedź</summary>

```
2
[xl]
[Rozmiar.m, Rozmiar.s, Rozmiar.xl]
brak
```

`index` to pozycja w deklaracji, a nie w porządku „logicznym” (`m` jest trzeci). Tylko `xl` mieści obwód 41. `Enum.compareByName` sortuje alfabetycznie po `name`. Brak klucza `xxl` daje `null`, więc `?.` i `??` zwracają `'brak'`.
</details>

### Ćwiczenie 2: Dzień po dniu (Znajdź błąd)

Kod napisany z nawykiem traktowania dnia tygodnia jak liczby:

```dart
enum Dzien { pon, wt, sr, czw, pt, sob, nd }

Dzien nastepny(Dzien d) => Dzien.values[d.index + 1];

String rodzaj(Dzien d) => switch (d) {
  Dzien.sob || Dzien.nd => 'weekend',
  _ => 'roboczy',
};

void main() {
  print(nastepny(Dzien.pt));
  print(rodzaj(Dzien.sr));
}
```

Program działa i wypisuje `Dzien.sob` oraz `roboczy`. Znajdź dwa problemy: jeden spowoduje błąd w czasie działania dla jednego z dni, drugi „czeka” na dzień, w którym ktoś rozszerzy enum.

<details>
<summary>Odpowiedź</summary>

1. `nastepny(Dzien.nd)` wychodzi poza listę (`RangeError`) — trzeba pamiętać o zawijaniu, jak przy każdej arytmetyce na pozycjach: `values[(d.index + 1) % values.length]`.
2. Gałąź `_` w `switch` wyłącza sprawdzanie kompletności. Gdyby enum dostał nową wartość (np. `swieto`), trafiłaby po cichu do „roboczy”. Lepiej wymienić wszystkie wartości albo — jeszcze lepiej — zapisać tę wiedzę w enumie:

```dart
enum Dzien(final bool weekend) {
  pon(false),
  wt(false),
  sr(false),
  czw(false),
  pt(false),
  sob(true),
  nd(true);

  Dzien get nastepny => values[(index + 1) % values.length];
}

void main() {
  print(Dzien.pt.nastepny);
  print(Dzien.sr.weekend ? 'weekend' : 'roboczy');
  print(Dzien.nd.nastepny);
}
// Oczekiwane wyjście:
// Dzien.sob
// roboczy
// Dzien.pon
```
</details>

### Ćwiczenie 3: Poziomy logowania (Przepisz idiomatycznie)

Poniższy kod modeluje poziomy logowania jako stałe całkowite z osobnymi funkcjami. Przepisz go na rozszerzony enum `Poziom`: etykieta jako pole, `wyswietlac` i `kolor` jako składowe enuma, wyczerpujący `switch` bez `default`.

```dart
const debug = 0;
const info = 1;
const ostrzezenie = 2;
const blad = 3;

const etykiety = ['DEBUG', 'INFO', 'WARN', 'ERROR'];

bool wyswietlac(int poziom, int minimalny) => poziom >= minimalny;

String kolor(int poziom) {
  switch (poziom) {
    case blad:
      return 'czerwony';
    case ostrzezenie:
      return 'żółty';
    default:
      return 'szary';
  }
}

void main() {
  for (var p = debug; p <= blad; p++) {
    print('${etykiety[p]}: ${kolor(p)}, widoczny przy INFO: ${wyswietlac(p, info)}');
  }
}
// Oczekiwane wyjście:
// DEBUG: szary, widoczny przy INFO: false
// INFO: szary, widoczny przy INFO: true
// WARN: żółty, widoczny przy INFO: true
// ERROR: czerwony, widoczny przy INFO: true
```

Co jest nie tak z wersją na liczbach? `kolor(42)` kompiluje się i zwraca `'szary'`, a nowy poziom dodany do listy stałych nie wymusi aktualizacji `kolor`.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
enum Poziom(final String etykieta) {
  debug('DEBUG'),
  info('INFO'),
  ostrzezenie('WARN'),
  blad('ERROR');

  // Porównanie przez index jest tu zamierzone: kolejność deklaracji = ważność
  bool wyswietlac(Poziom minimalny) => index >= minimalny.index;

  String get kolor => switch (this) {
    .blad => 'czerwony',
    .ostrzezenie => 'żółty',
    .debug || .info => 'szary',
  };
}

void main() {
  for (var p in Poziom.values) {
    print('${p.etykieta}: ${p.kolor}, widoczny przy INFO: ${p.wyswietlac(.info)}');
  }
}
// Oczekiwane wyjście:
// DEBUG: szary, widoczny przy INFO: false
// INFO: szary, widoczny przy INFO: true
// WARN: żółty, widoczny przy INFO: true
// ERROR: czerwony, widoczny przy INFO: true
```
</details>

### Ćwiczenie 4: Cykl życia zamówienia (Zadanie)

Zamodeluj status zamówienia jako rozszerzony enum `StatusZamowienia` z wartościami `nowe`, `oplacone`, `wyslane`, `dostarczone`, `anulowane`. Każda wartość ma polską etykietę (pole `final String etykieta`). Dodaj:

- getter `bool koncowy` — `true` dla `dostarczone` i `anulowane` (użyj wyczerpującego `switch`, bez `default`),
- metodę `bool mozePrzejscDo(StatusZamowienia nastepny)`: z `nowe` można przejść do `oplacone` lub `anulowane`, z `oplacone` do `wyslane` lub `anulowane`, z `wyslane` tylko do `dostarczone`; ze statusów końcowych — nigdzie,
- funkcję `StatusZamowienia przejdz(StatusZamowienia z, StatusZamowienia na)`, która rzuca `StateError` przy niedozwolonym przejściu.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `przejdz(.nowe, .oplacone)` | `opłacone` (etykieta) |
| `przejdz(.wyslane, .anulowane)` | `StateError: wysłane → anulowane` |
| `StatusZamowienia.values.where((s) => s.koncowy)` | `dostarczone, anulowane` |

**Wskazówka:** w `mozePrzejscDo` użyj `switch` po rekordzie `(this, nastepny)` z wzorcami `||` (moduł 2.2) — albo po samym `this`, zwracając wyrażenie logiczne.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
enum StatusZamowienia(final String etykieta) {
  nowe('nowe'),
  oplacone('opłacone'),
  wyslane('wysłane'),
  dostarczone('dostarczone'),
  anulowane('anulowane');

  bool get koncowy => switch (this) {
    .dostarczone || .anulowane => true,
    .nowe || .oplacone || .wyslane => false,
  };

  bool mozePrzejscDo(StatusZamowienia nastepny) => switch (this) {
    .nowe => nastepny == .oplacone || nastepny == .anulowane,
    .oplacone => nastepny == .wyslane || nastepny == .anulowane,
    .wyslane => nastepny == .dostarczone,
    .dostarczone || .anulowane => false,
  };
}

StatusZamowienia przejdz(StatusZamowienia z, StatusZamowienia na) {
  if (!z.mozePrzejscDo(na)) {
    throw StateError('${z.etykieta} → ${na.etykieta}');
  }
  return na;
}

void main() {
  print(przejdz(.nowe, .oplacone).etykieta);
  try {
    przejdz(.wyslane, .anulowane);
  } on StateError catch (e) {
    print('StateError: ${e.message}');
  }
  print(StatusZamowienia.values.where((s) => s.koncowy).map((s) => s.etykieta).join(', '));
}
// Oczekiwane wyjście:
// opłacone
// StateError: wysłane → anulowane
// dostarczone, anulowane
```
</details>

---

**Następny moduł:** [Modyfikatory klas i klasy zapieczętowane](05-class-modifiers.md)
