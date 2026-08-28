---
id: "5.5"
title: "Modyfikatory klas i klasy zapieczętowane"
difficulty: "intermediate"
section: "05-oop"
prerequisites:
  - "Typy wyliczeniowe (enum)"
  - "Wyjątki i obsługa błędów"
---

# 5.5 Modyfikatory klas i klasy zapieczętowane

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Typy wyliczeniowe (enum)](04-enums.md), [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md)
- **Cele nauki:**
  1. Rozumieć, że modyfikatory klas działają na granicy **biblioteki** (pliku) i co dokładnie zabraniają
  2. Modelować zamknięte zbiory wariantów klasami `sealed` i obsługiwać je wyczerpującym `switch`
  3. Budować typ wyniku (`Wynik<T>`) jako alternatywę dla wyjątków — „błędy jako wartości”
  4. Stosować `base`, `interface`, `final` i `abstract interface` oraz bezpiecznie wprowadzać je w istniejącym API (`@Deprecated.extend()` i pokrewne)

---

## W pigułce

- W Darcie każdą klasę można domyślnie rozszerzyć (`extends`) i zaimplementować (`implements`) z dowolnego miejsca. Modyfikatory klas pozwalają autorowi biblioteki to ograniczyć.
- **Klasa `sealed` to typ sumacyjny (sum type / tagged union):** zamknięty zbiór wariantów, a `switch` po nim musi być wyczerpujący — pominięty wariant to błąd kompilacji, nie wyjątek w czasie działania.
- **Granicą jest plik, nie katalog ani pakiet.** Podtypy klasy `sealed` muszą być zadeklarowane w tej samej bibliotece, czyli w tym samym pliku (moduł 5.1, szczegóły w 9.1).
- **Błędy jako wartości:** typ wyniku zbudowany z klasy `sealed` wymusza obsługę błędu. Domyślnym mechanizmem błędów w Darcie pozostają jednak wyjątki (moduł 4.1).
- Słowo `final` ma w Darcie trzy znaczenia: zmienna przypisywana raz, pole tylko do odczytu i — w tym module — klasa zamknięta na rozszerzanie spoza biblioteki.
- `base`, `interface` i `final` to narzędzia głównie dla autorów bibliotek; w kodzie aplikacji najczęściej użyjesz `sealed` i `final`.

---

## Granica biblioteki

Wszystkie modyfikatory z tego modułu dotyczą tego, co wolno robić z klasą **w innych bibliotekach**. W obrębie pliku, w którym klasa jest zadeklarowana, możesz ją (prawie) dowolnie rozszerzać i implementować — autor biblioteki „ufa sam sobie”.

Dlatego pojedynczy plik z `main` nie pokaże większości tych błędów. Poniżej dwa pliki prawdziwego projektu (struktura z `dart create`, moduł 0.2); komentarze zawierają dosłowne komunikaty analizatora dla `bin/main.dart`:

```dart nocheck
// Plik: lib/platnosci.dart
base class Rejestr {
  final _wpisy = <String>[];
  void zapisz(String wpis) => _wpisy.add(wpis);
  int get liczba => _wpisy.length;
}

interface class Kanal {
  void wyslij(String tresc) => print(tresc);
}

final class Konfiguracja {
  final String srodowisko;
  Konfiguracja(this.srodowisko);
}

sealed class Stan {}

class Gotowy extends Stan {}
```

```dart nocheck
// Plik: bin/main.dart
import 'package:sklep/platnosci.dart';

// Błąd: The class 'Rejestr' can't be implemented outside of its library
// because it's a base class.
base class RejestrAtrapa implements Rejestr {
  @override
  void zapisz(String wpis) {}

  @override
  int get liczba => 0;
}

// Błąd: The type 'MojRejestr' must be 'base', 'final' or 'sealed' because the
// supertype 'Rejestr' is 'base'.
class MojRejestr extends Rejestr {}

// Błąd: The class 'Kanal' can't be extended outside of its library because
// it's an interface class.
class MojKanal extends Kanal {}

// Błąd: The class 'Konfiguracja' can't be extended outside of its library
// because it's a final class.
class MojaKonfiguracja extends Konfiguracja {
  MojaKonfiguracja() : super('test');
}

// Błąd: The class 'Stan' can't be extended, implemented, or mixed in outside of
// its library because it's a sealed class.
class Wstrzymany extends Stan {}

void main() {}
```

### Ściąga

| Deklaracja | Tworzenie instancji | `extends` z innej biblioteki | `implements` z innej biblioteki | Typowe zastosowanie |
|------------|:---:|:---:|:---:|---|
| `class` | tak | tak | tak | domyślnie |
| `abstract class` | nie | tak | tak | wspólna baza z częściową implementacją |
| `base class` | tak | tak (podklasa też `base`/`final`/`sealed`) | **nie** | gwarancja, że każdy podtyp dziedziczy twój kod |
| `interface class` | tak | **nie** | tak | kontrakt z domyślną implementacją, którą wolno tylko podmienić w całości |
| `abstract interface class` | nie | **nie** | tak | czysty interfejs — sam kontrakt, bez implementacji |
| `final class` | tak | **nie** | **nie** | typ zamknięty: liść hierarchii, klasa-wartość |
| `sealed class` | nie | **nie** | **nie** | zamknięty zbiór wariantów + wyczerpujący `switch` |
| `mixin class` | tak | tak | tak | klasa używana też jako mixin (moduł 5.3) |

Modyfikatory łączy się w ustalonej kolejności (np. `abstract base class`, `base mixin`). W kodzie aplikacji na co dzień używa się głównie `sealed` i `final`; `base` i `interface` to narzędzia autorów bibliotek.

---

## Klasy zapieczętowane (`sealed`)

### Problem

Funkcja przyjmuje „jeden z kilku wariantów”, a każdy wariant niesie inne dane. Z otwartą hierarchią kończy się to łańcuchem sprawdzeń typu i awaryjnym wyjątkiem na końcu:

```dart
import 'dart:math' as math;

abstract class Ksztalt {}

class Kolo extends Ksztalt {
  final double r;
  Kolo(this.r);
}

class Prostokat extends Ksztalt {
  final double a, b;
  Prostokat(this.a, this.b);
}

double pole(Ksztalt k) {
  if (k is Kolo) return math.pi * k.r * k.r;
  if (k is Prostokat) return k.a * k.b;
  throw ArgumentError('nieznany kształt'); // dodasz Trojkat — kompilator milczy
}

void main() {
  print(pole(Prostokat(2, 3)));
}
// Oczekiwane wyjście:
// 6.0
```

Każdy może dopisać nową podklasę `Ksztalt` (także w innej bibliotece), więc kompilator nie ma jak sprawdzić, czy `pole` obsługuje wszystkie przypadki.

### Mechanizm

W Darcie hierarchię zamyka modyfikator `sealed`. Klasa `sealed` jest niejawnie abstrakcyjna, a jej bezpośrednie podtypy muszą być w tej samej bibliotece. Kompilator zna więc pełną listę wariantów i wymaga, żeby `switch` obsłużył każdy z nich. Z konstruktorami głównymi (moduł 5.1) warianty zajmują po jednej linii:

```dart
import 'dart:math' as math;

sealed class Ksztalt {}

final class Kolo(final double r) extends Ksztalt;

final class Prostokat(final double a, final double b) extends Ksztalt;

final class Trojkat(final double podstawa, final double wysokosc) extends Ksztalt;

double pole(Ksztalt k) => switch (k) {
  Kolo(:final r) => math.pi * r * r,
  Prostokat(:final a, :final b) => a * b,
  Trojkat(:final podstawa, :final wysokosc) => podstawa * wysokosc / 2,
};

void main() {
  for (var k in [Kolo(1), Prostokat(2, 3), Trojkat(4, 5)]) {
    print('${k.runtimeType}: ${pole(k).toStringAsFixed(2)}');
  }
}
// Oczekiwane wyjście:
// Kolo: 3.14
// Prostokat: 6.00
// Trojkat: 10.00
```

Wzorzec `Kolo(:final r)` to wzorzec obiektowy: sprawdza typ i od razu wyciąga getter `r` do zmiennej o tej samej nazwie. Szczegóły wzorców opisuje moduł [7.1 Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md).

Warianty oznaczyliśmy jako `final class`. `sealed` zamyka tylko pierwszy poziom: bez `final` ktoś w innej bibliotece mógłby rozszerzyć `Kolo` (co nie psuje wyczerpywalności — obiekt podklasy nadal pasuje do `Kolo(...)` — ale zwykle nie jest zamierzone).

### Pominięty wariant to błąd kompilacji

```dart
// ❌ BŁĄD KOMPILACJI — switch nie obsługuje wariantu Gotowka
sealed class Platnosc {}

final class Karta extends Platnosc {}

final class Gotowka extends Platnosc {}

String opis(Platnosc p) => switch (p) {
  Karta() => 'karta',
};
// Błąd: The type 'Platnosc' isn't exhaustively matched by the switch cases
// since it doesn't match the pattern 'Gotowka()'. Try adding a wildcard pattern
// or cases that match 'Gotowka()'.
```

Dzięki temu dodanie nowego wariantu jest bezpieczne: kompilator wskaże wszystkie miejsca do uzupełnienia. Tak jak przy enumach — nie dodawaj `_ =>` „na zapas”. Wyczerpywalność dotyczy też instrukcji `switch`, nie tylko wyrażeń.

### Hierarchie wielopoziomowe

Pośredni poziom hierarchii też musi być `sealed`, jeśli chcesz w `switch` wymieniać jego podtypy. Klasa `abstract` (albo zwykła) jest otwarta — ktoś może dopisać kolejną podklasę — więc kompilator wymaga gałęzi dla niej samej:

```dart
// ❌ BŁĄD KOMPILACJI — pośredni poziom abstract nie jest zamknięty
sealed class Figura {}

final class Kolo extends Figura {}

abstract class Wielokat extends Figura {}

final class Kwadrat extends Wielokat {}

String nazwa(Figura f) => switch (f) {
  Kolo() => 'koło',
  Kwadrat() => 'kwadrat',
};
// Błąd: The type 'Figura' isn't exhaustively matched by the switch cases since
// it doesn't match the pattern 'Wielokat()'. Try adding a wildcard pattern or
// cases that match 'Wielokat()'.
```

```dart
// ✅ POPRAWNIE — pośredni poziom też jest sealed
sealed class Figura {}

final class Kolo extends Figura {}

sealed class Wielokat extends Figura {}

final class Kwadrat extends Wielokat {}

final class Szesciokat extends Wielokat {}

String nazwa(Figura f) => switch (f) {
  Kolo() => 'koło',
  Kwadrat() => 'kwadrat',
  Szesciokat() => 'sześciokąt',
};

// Można też dopasować cały poziom naraz
bool maKaty(Figura f) => switch (f) {
  Kolo() => false,
  Wielokat() => true,
};

void main() {
  print('${nazwa(Kwadrat())} ${maKaty(Kwadrat())}');
  print('${nazwa(Kolo())} ${maKaty(Kolo())}');
}
// Oczekiwane wyjście:
// kwadrat true
// koło false
```

### Kiedy `sealed`, a kiedy metoda wirtualna?

Pole figury można też policzyć „po obiektowemu”: abstrakcyjna metoda `pole()` nadpisywana w każdej podklasie (moduł 5.2). Wybór zależy od tego, co będzie się zmieniać:

- **często dochodzą nowe operacje** (pole, obwód, rysowanie, serializacja), a zbiór wariantów jest stały → `sealed` + `switch` w funkcjach; każda operacja w jednym miejscu,
- **często dochodzą nowe warianty**, operacji jest mało → metody wirtualne; nowy wariant to jedna nowa klasa.

---

## Błędy jako wartości: typ `Wynik<T>`

W Darcie domyślnie rzuca się wyjątki (moduł 4.1), ale gdy błąd jest **spodziewanym** wynikiem operacji (walidacja formularza, parsowanie danych od użytkownika, „nie znaleziono”), wygodniej zwrócić go jako wartość. Klasa `sealed` sprawia, że wywołujący **nie może** zapomnieć o obsłudze błędu — inaczej niż przy kodzie błędu, który łatwo zignorować, `switch` bez gałęzi `Blad` się nie skompiluje:

```dart
sealed class Wynik<T> {}

final class Ok<T>(final T wartosc) extends Wynik<T>;

final class Blad<T>(final String komunikat) extends Wynik<T>;

Wynik<int> parsujPort(String tekst) {
  var port = int.tryParse(tekst);
  if (port == null) return Blad('"$tekst" nie jest liczbą');
  if (port < 1 || port > 65535) return Blad('port $port poza zakresem');
  return Ok(port);
}

void main() {
  for (var wejscie in ['8080', 'http', '70000']) {
    var komunikat = switch (parsujPort(wejscie)) {
      Ok(:final wartosc) => 'port: $wartosc',
      Blad(:final komunikat) => 'błąd: $komunikat',
    };
    print(komunikat);
  }
}
// Oczekiwane wyjście:
// port: 8080
// błąd: "http" nie jest liczbą
// błąd: port 70000 poza zakresem
```

Kiedy który mechanizm?

| Sytuacja | Mechanizm |
|----------|-----------|
| Błąd jest częścią normalnego przepływu i wywołujący powinien go obsłużyć od razu | `Wynik<T>` (sealed) |
| Błąd jest rzadki, a obsługuje go ktoś wyżej w stosie wywołań (I/O, sieć, niespójne dane) | wyjątek (`Exception`) |
| Błąd programisty (zły argument, niespełniony warunek) | `Error` — nie łapiesz go, poprawiasz kod |

> **We Flutterze:** stan ekranu modeluje się bardzo często jako hierarchię `sealed` (`Ladowanie`, `Zaladowano(dane)`, `Blad(komunikat)`), a metoda `build` zwraca widżet z wyczerpującego `switch`. Dodanie nowego stanu od razu pokazuje, który ekran trzeba uzupełnić.

---

## `base` — dziedzicz, nie podmieniaj

`base` zabrania `implements` spoza biblioteki. Każdy podtyp musi więc odziedziczyć twoją implementację — razem z prywatnym stanem i niezmiennikami — zamiast dostarczyć własną. Dodatkowo każda podklasa klasy `base` musi sama być `base`, `final` albo `sealed`, żeby nikt „po drodze” nie otworzył hierarchii z powrotem. Ta reguła obowiązuje też w obrębie jednego pliku:

```dart
// ❌ BŁĄD KOMPILACJI — podklasa klasy base bez modyfikatora
abstract base class Platnosc(final double prowizja) {
  double doZaplaty(double kwota) => kwota * (1 + prowizja);
}

class Przelew extends Platnosc {
  Przelew() : super(0);
}
// Błąd: The type 'Przelew' must be 'base', 'final' or 'sealed' because the
// supertype 'Platnosc' is 'base'.
```

```dart
// ✅ POPRAWNIE — prowizja ustalana przez konstruktor nadklasy, liście są final
abstract base class Platnosc(final double prowizja) {
  String get nazwa;

  // Wspólna logika — każdy podtyp ją dziedziczy, nikt jej nie obejdzie przez implements
  double doZaplaty(double kwota) => kwota * (1 + prowizja);
}

final class PlatnoscKarta extends Platnosc {
  PlatnoscKarta() : super(0.02);

  @override
  String get nazwa => 'Karta';
}

final class PlatnoscBlik extends Platnosc {
  PlatnoscBlik() : super(0);

  @override
  String get nazwa => 'BLIK';
}

void main() {
  for (var p in <Platnosc>[PlatnoscKarta(), PlatnoscBlik()]) {
    print('${p.nazwa}: ${p.doZaplaty(100)}');
  }
}
// Oczekiwane wyjście:
// Karta: 102.0
// BLIK: 100.0
```

Zwróć uwagę, że prowizja jest polem publicznym ustawianym przez `super(...)`, a nie prywatnym polem przypisywanym w ciele podklasy. Podklasa w **innej** bibliotece nie miałaby dostępu do `_prowizja` (prywatność obejmuje plik), a Dart nie ma `protected`. Jeśli podklasy mają coś przekazać nadklasie, robią to przez jej konstruktor.

---

## `interface` i `abstract interface`

`interface class` pozwala innym bibliotekom tylko na `implements`. Gwarantujesz w ten sposób, że nikt nie odziedziczy twojej implementacji i nie będzie zależał od jej szczegółów (np. od tego, która metoda woła którą) — możesz ją swobodnie zmieniać.

Pułapka: metody z ciałem w `interface class` **nie są** implementacjami domyślnymi dla implementujących — `implements` nigdy niczego nie dziedziczy. Ciało jest używane tylko wtedy, gdy ktoś utworzy instancję samej klasy. Jeśli chcesz wyłącznie kontraktu, napisz `abstract interface class` — sam kontrakt, bez żadnej implementacji:

```dart
abstract interface class Kanal {
  String get nazwa;
  bool wyslij(String tresc);
}

final class KanalEmail implements Kanal {
  final wyslane = <String>[];

  @override
  String get nazwa => 'e-mail';

  @override
  bool wyslij(String tresc) {
    wyslane.add(tresc);
    return true;
  }
}

final class KanalSms implements Kanal {
  @override
  String get nazwa => 'SMS';

  @override
  bool wyslij(String tresc) => tresc.length <= 160;
}

void main() {
  var tresc = 'Twoje zamówienie zostało wysłane';
  for (Kanal k in [KanalEmail(), KanalSms()]) {
    print('${k.nazwa}: ${k.wyslij(tresc) ? 'wysłano' : 'odrzucono'}');
  }
}
// Oczekiwane wyjście:
// e-mail: wysłano
// SMS: wysłano
```

---

## `final` — typ zamknięty

`final class` nie pozwala innym bibliotekom ani na `extends`, ani na `implements`. Zyskujesz pewność, że każdy obiekt tego typu pochodzi z twojego kodu — możesz dodawać metody, zmieniać implementację i polegać na niej (np. w `==`) bez ryzyka, że jakaś podklasa to zepsuje. Kto potrzebuje rozszerzyć zachowanie, używa kompozycji:

```dart
final class Konfiguracja {
  final String srodowisko;
  final int limitPolaczen;

  const Konfiguracja({required this.srodowisko, this.limitPolaczen = 10});

  bool get produkcyjna => srodowisko == 'prod';
}

// Zamiast dziedziczyć po Konfiguracja — przechowujemy ją (kompozycja)
class Serwer {
  final Konfiguracja konfiguracja;
  const Serwer(this.konfiguracja);

  String start() =>
      'start (${konfiguracja.srodowisko}, '
      'limit ${konfiguracja.limitPolaczen}, '
      'produkcja: ${konfiguracja.produkcyjna})';
}

void main() {
  print(const Serwer(Konfiguracja(srodowisko: 'dev')).start());
}
// Oczekiwane wyjście:
// start (dev, limit 10, produkcja: false)
```

`final class` to dobry domyślny wybór dla klas-wartości i dla liści hierarchii `sealed`: to zwykły typ danych, którego nikt „nie podmieni” ani nie rozszerzy.

---

## Wprowadzanie modyfikatorów w istniejącym API

Dodanie `final` czy `interface` do klasy, którą ktoś już rozszerza lub implementuje, to zmiana łamiąca (breaking change). Od Dart 3.10 można najpierw **ostrzec** użytkowników adnotacjami: `@Deprecated.extend()`, `@Deprecated.implement()`, `@Deprecated.subclass()` (extends i implements naraz), `@Deprecated.mixin()` i `@Deprecated.instantiate()`. Kod nadal się kompiluje, a analizator zgłasza ostrzeżenie w innych bibliotekach. W następnej wersji głównej dodajesz właściwy modyfikator.

```dart nocheck
// Plik: lib/platnosci.dart (wersja 2.x biblioteki)
@Deprecated.subclass('W wersji 3.0 klasa Platnosc stanie się final')
class Platnosc {
  final double kwota;
  Platnosc(this.kwota);
}
```

```dart nocheck
// Plik: bin/main.dart (kod użytkownika biblioteki)
import 'package:sklep/platnosci.dart';

// Ostrzeżenie: Subclassing 'Platnosc' is deprecated. Try removing the 'extends'
// clause, or removing 'Platnosc' from the 'implements' clause.
class Przelew extends Platnosc {
  Przelew(super.kwota);
}

void main() {
  print(Platnosc(10).kwota); // tworzenie instancji jest nadal w porządku
  print(Przelew(5).kwota);
}
```

---

## Podsumowanie

1. Modyfikatory klas ograniczają, co **inne biblioteki** (pliki) mogą zrobić z klasą; we własnym pliku wolno prawie wszystko.
2. `sealed` = zamknięty zbiór wariantów w jednej bibliotece + wyczerpujący `switch`; pominięty wariant to błąd kompilacji.
3. Pośrednie poziomy hierarchii też oznaczaj `sealed`, a liście — `final`.
4. `Wynik<T>` na klasach `sealed` daje błędy jako wartości, których nie da się zignorować; wyjątki zostają dla błędów rzadkich i obsługiwanych wyżej.
5. `base` wymusza dziedziczenie implementacji; podklasy muszą być `base`/`final`/`sealed`, a dane do nadklasy przekazują przez konstruktor (nie ma `protected`).
6. `abstract interface class` to czysty kontrakt; ciała metod w `interface class` nie są dziedziczone przez implementacje.
7. `final class` zamyka typ całkowicie — rozszerzaj go kompozycją.
8. `@Deprecated.extend()`/`.implement()`/`.subclass()`/`.mixin()`/`.instantiate()` pozwalają zapowiedzieć modyfikator przed zmianą łamiącą.

---

## Ćwiczenia

### Ćwiczenie 1: Zdarzenia (Przewidź wynik)

Co wypisze program?

```dart
sealed class Zdarzenie {}

final class Klik(final int x, final int y) extends Zdarzenie;

final class Klawisz(final String znak) extends Zdarzenie;

final class Przewiniecie(final double delta) extends Zdarzenie;

String opisz(Zdarzenie z) => switch (z) {
  Klik(x: 0, y: 0) => 'klik w narożniku',
  Klik(:final x) when x > 100 => 'klik po prawej',
  Klik() => 'klik',
  Klawisz(znak: 'q') => 'wyjście',
  Klawisz(:final znak) => 'klawisz $znak',
  Przewiniecie(:final delta) => delta > 0 ? 'w dół' : 'w górę',
};

void main() {
  var zdarzenia = [Klik(0, 0), Klik(150, 3), Klik(5, 0), Klawisz('q'), Przewiniecie(-2)];
  print(zdarzenia.map(opisz).join(' | '));
}
```

<details>
<summary>Odpowiedź</summary>

```
klik w narożniku | klik po prawej | klik | wyjście | w górę
```

Gałęzie sprawdzane są od góry; pierwsza pasująca wygrywa. `Klik(5, 0)` nie pasuje do narożnika (x ≠ 0) ani do `when x > 100`, więc trafia do ogólnego `Klik()`. Gdyby usunąć gałąź `Klik()`, kod by się nie skompilował — gałęzie z `when` i stałymi nie pokrywają wszystkich kliknięć.
</details>

### Ćwiczenie 2: Hierarchia z „abstrakcyjnym” środkiem (Znajdź błąd)

Programista chciał wyczerpującego `switch` po wszystkich środkach transportu:

```dart
// ❌ BŁĄD KOMPILACJI — switch po hierarchii z otwartym poziomem pośrednim
sealed class Transport {}

final class Rower extends Transport {}

class Pojazd extends Transport {
  final int miejsca;
  Pojazd(this.miejsca);
}

final class Autobus extends Pojazd {
  Autobus() : super(50);
}

final class Taksowka extends Pojazd {
  Taksowka() : super(4);
}

int pasazerowie(Transport t) => switch (t) {
  Rower() => 1,
  Autobus() => 50,
  Taksowka() => 4,
};
// Błąd: The type 'Transport' isn't exhaustively matched by the switch cases
// since it doesn't match the pattern 'Pojazd()'. Try adding a wildcard pattern
// or cases that match 'Pojazd()'.
```

Dlaczego, skoro `Transport` jest `sealed`? Podaj dwie poprawki.

<details>
<summary>Odpowiedź</summary>

`sealed` zamyka tylko **bezpośrednie** podtypy `Transport` (`Rower`, `Pojazd`). `Pojazd` to zwykła klasa — każdy może ją rozszerzyć, więc kompilator nie zakłada, że `Autobus` i `Taksowka` to wszystkie pojazdy.

1. Zamknij poziom pośredni: `sealed class Pojazd extends Transport` (wtedy nie da się utworzyć „gołego” `Pojazd`, co tu pasuje).
2. Albo obsłuż cały poziom jedną gałęzią, korzystając z pola: `Pojazd(:final miejsca) => miejsca`.

```dart
sealed class Transport {}

final class Rower extends Transport {}

sealed class Pojazd(final int miejsca) extends Transport;

final class Autobus extends Pojazd {
  Autobus() : super(50);
}

final class Taksowka extends Pojazd {
  Taksowka() : super(4);
}

int pasazerowie(Transport t) => switch (t) {
  Rower() => 1,
  Pojazd(:final miejsca) => miejsca,
};

void main() {
  print([Rower(), Autobus(), Taksowka()].map(pasazerowie).toList());
}
// Oczekiwane wyjście:
// [1, 50, 4]
```
</details>

### Ćwiczenie 3: Polecenia (Przepisz idiomatycznie)

Poniższy kod działa, ale opiera się na otwartej hierarchii, sprawdzeniach `is` i awaryjnym wyjątku, a do tego modyfikuje listę przekazaną jako argument. Przepisz go z klasą `sealed` i wyczerpującym `switch` (bez `default`/`_`). Funkcja `wykonaj` ma zwracać nową listę zamiast modyfikować argument.

```dart
abstract class Polecenie {}

class Dodaj extends Polecenie {
  final String element;
  Dodaj(this.element);
}

class Usun extends Polecenie {
  final int indeks;
  Usun(this.indeks);
}

class Wyczysc extends Polecenie {}

void wykonaj(List<String> lista, Polecenie p) {
  if (p is Dodaj) {
    lista.add(p.element);
  } else if (p is Usun) {
    if (p.indeks >= 0 && p.indeks < lista.length) lista.removeAt(p.indeks);
  } else if (p is Wyczysc) {
    lista.clear();
  } else {
    throw StateError('nieznane polecenie');
  }
}

void main() {
  var lista = <String>[];
  for (var p in [Dodaj('mleko'), Dodaj('chleb'), Usun(0), Usun(7), Dodaj('masło')]) {
    wykonaj(lista, p);
    print(lista);
  }
  wykonaj(lista, Wyczysc());
  print(lista);
}
// Oczekiwane wyjście:
// [mleko]
// [mleko, chleb]
// [chleb]
// [chleb]
// [chleb, masło]
// []
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
sealed class Polecenie {}

final class Dodaj(final String element) extends Polecenie;

final class Usun(final int indeks) extends Polecenie;

final class Wyczysc extends Polecenie {}

List<String> wykonaj(List<String> lista, Polecenie p) => switch (p) {
  Dodaj(:final element) => [...lista, element],
  Usun(:final indeks) when indeks < 0 || indeks >= lista.length => lista,
  Usun(:final indeks) => [...lista]..removeAt(indeks),
  Wyczysc() => const [],
};

void main() {
  var polecenia = [Dodaj('mleko'), Dodaj('chleb'), Usun(0), Usun(7), Dodaj('masło')];
  var lista = <String>[];
  for (var p in polecenia) {
    lista = wykonaj(lista, p);
    print(lista);
  }
  print(wykonaj(lista, Wyczysc()));
}
// Oczekiwane wyjście:
// [mleko]
// [mleko, chleb]
// [chleb]
// [chleb]
// [chleb, masło]
// []
```

Awaryjny `throw` na końcu jest zbędny: gdyby ktoś dodał `Zamien`, kompilator wskaże `wykonaj` jako niekompletne.
</details>

### Ćwiczenie 4: Walidacja formularza (Zadanie)

Napisz funkcję `Wynik<Uzytkownik> zarejestruj(String email, String wiek)`, używając typu `Wynik<T>` z tego modułu (`Ok`/`Blad`). Zasady:

- `email` musi zawierać dokładnie jeden znak `@` i co najmniej jeden znak przed i po nim — w przeciwnym razie `Blad('niepoprawny e-mail')`,
- `wiek` musi być liczbą całkowitą od 13 do 120 — w przeciwnym razie `Blad('niepoprawny wiek: <tekst>')`,
- przy sukcesie zwróć `Ok(Uzytkownik(email, wiek))`; `Uzytkownik` to `final class` z konstruktorem głównym.

Dodaj funkcję `String komunikat(Wynik<Uzytkownik> w)`, która wyczerpującym `switch` (bez `_`) zwraca `Witaj, <email> (<wiek>)` albo `Błąd: <komunikat>`.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `('ola@example.com', '30')` | `Witaj, ola@example.com (30)` |
| `('ola.example.com', '30')` | `Błąd: niepoprawny e-mail` |
| `('jan@x.pl', 'dziesięć')` | `Błąd: niepoprawny wiek: dziesięć` |
| `('jan@x.pl', '7')` | `Błąd: niepoprawny wiek: 7` |

**Wskazówki:** `email.split('@')` daje listę części — wzorzec listowy `[var przed, var po]` w `if-case` sprawdzi, że są dokładnie dwie. Do wieku użyj `int.tryParse` i warunku zakresu.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
sealed class Wynik<T> {}

final class Ok<T>(final T wartosc) extends Wynik<T>;

final class Blad<T>(final String komunikat) extends Wynik<T>;

final class Uzytkownik(final String email, final int wiek);

Wynik<Uzytkownik> zarejestruj(String email, String wiek) {
  if (email.split('@') case [var przed, var po]
      when przed.isNotEmpty && po.isNotEmpty) {
    var lata = int.tryParse(wiek);
    if (lata == null || lata < 13 || lata > 120) {
      return Blad('niepoprawny wiek: $wiek');
    }
    return Ok(Uzytkownik(email, lata));
  }
  return Blad('niepoprawny e-mail');
}

String komunikat(Wynik<Uzytkownik> w) => switch (w) {
  Ok(wartosc: Uzytkownik(:final email, :final wiek)) => 'Witaj, $email ($wiek)',
  Blad(:final komunikat) => 'Błąd: $komunikat',
};

void main() {
  var proby = [
    ('ola@example.com', '30'),
    ('ola.example.com', '30'),
    ('jan@x.pl', 'dziesięć'),
    ('jan@x.pl', '7'),
  ];
  for (var (email, wiek) in proby) {
    print(komunikat(zarejestruj(email, wiek)));
  }
}
// Oczekiwane wyjście:
// Witaj, ola@example.com (30)
// Błąd: niepoprawny e-mail
// Błąd: niepoprawny wiek: dziesięć
// Błąd: niepoprawny wiek: 7
```

Wzorzec `Ok(wartosc: Uzytkownik(:final email, :final wiek))` zagnieżdża wzorzec obiektowy w innym — destrukturyzuje wynik i użytkownika w jednym kroku (moduł 7.1).
</details>

---

**Następny moduł:** [Klasy generyczne](../06-generics/01-generic-classes.md)
