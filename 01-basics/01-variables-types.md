---
id: "1.1"
title: "Zmienne i typy danych"
difficulty: "beginner"
section: "01-basics"
prerequisites:
  - "Narzędzia i struktura projektu"
---

# 1.1 Zmienne i typy danych

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Narzędzia i struktura projektu](../00-start/02-narzedzia-i-projekt.md)
- **Cele nauki:**
  1. Dobierać deklarację (`var`, typ jawny, `final`, `const`, `late`) świadomie, rozumiejąc różnicę między `final` a `const`
  2. Rozumieć, że w Dart każda wartość jest obiektem, a zmienna przechowuje referencję — i co z tego wynika przy przypisaniu
  3. Znać zachowanie liczb `int` i `double` (64 bity, przepełnienie, brak typów bez znaku, różnice na webie)
  4. Odróżniać `dynamic`, `Object` i `Object?` oraz wiedzieć, którego użyć jako typu „cokolwiek”

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Typ wnioskowany | `var x = 42;` | Typ ustala się przy deklaracji i potem się nie zmienia |
| Typ jawny | `int x = 42;` | Typ piszesz **przed** nazwą zmiennej |
| Zmienna bez wartości | `String s;` | Nie ma wartości zerowych — odczyt przed przypisaniem to **błąd kompilacji** |
| Stała kompilacji | `const max = 10;` | Może być też listą, mapą czy obiektem — i jest wtedy głęboko niezmienna |
| Przypisanie jednokrotne | `final x = f();` | Wartość z czasu wykonania; nie zamraża zawartości obiektu |
| Liczby całkowite | `int` | Jeden typ: 64 bity ze znakiem (natywnie), brak typów bez znaku |
| Liczby zmiennoprzecinkowe | `double` | IEEE 754, 64 bity |
| Typ „cokolwiek” | `Object?` | `dynamic` to coś innego — wyłącza sprawdzanie typów |
| Przypisanie `b = a` | kopiuje referencję | Lista czy obiekt są współdzielone, nie kopiowane |

Co najczęściej zaskakuje:

- **Brak wartości zerowych.** Zmienna typu `int` nie „startuje” od `0`. Kompilator pilnuje, żeby każda zmienna była przypisana przed odczytem (definite assignment).
- **Wszystko jest obiektem.** Także `int`, `bool` i `null`. Nie ma wskaźników ani operatorów `&`/`*`; nie ma też typów wartościowych kopiowanych przy przypisaniu.
- **Nieużywana zmienna to nie błąd.** Analizator tylko ostrzega (`unused_local_variable`), program się kompiluje.

---

## Deklaracje zmiennych

### `var` i jawny typ

`var` oznacza: typ wnioskuje kompilator z wartości początkowej, a potem typ się nie zmienia — to nadal typowanie statyczne. Jawny typ piszesz przed nazwą.

```dart
void main() {
  var imie = 'Anna'; // String
  var wiek = 28; // int
  double wzrost = 1.72; // jawny typ

  imie = 'Bartek'; // OK — ten sam typ
  wiek += 1;

  print('$imie, $wiek lat, $wzrost m');
}
// Oczekiwane wyjście:
// Bartek, 29 lat, 1.72 m
```

Przypisanie wartości innego typu to błąd kompilacji:

```dart
// ❌ BŁĄD KOMPILACJI — zmiana typu zmiennej
void main() {
  var imie = 'Anna';
  imie = 42;
  // error: A value of type 'int' can't be assigned to a variable of type 'String'.
  print(imie);
}
```

> **Pułapka:** `var x;` **bez** wartości początkowej nie oznacza „typ ustalę później”. Taka zmienna dostaje typ `dynamic` i przyjmie wszystko: `x = 1; x = 'a';` się skompiluje. Analizator zgłosi lint `prefer_typing_uninitialized_variables`. Gdy deklarujesz zmienną bez wartości, zawsze podaj typ: `int x;`.

### Brak wartości zerowych — definite assignment

Jeśli przywykłeś do tego, że zadeklarowana liczba „startuje” od `0`, zaskoczy cię, że w Dart taki kod się nie skompiluje:

```dart
// ❌ BŁĄD KOMPILACJI — odczyt zmiennej przed przypisaniem
void main() {
  int licznik;
  licznik++;
  // error: The non-nullable local variable 'licznik' must be assigned before it can be used.
  print(licznik);
}
```

Deklaracja bez wartości jest dozwolona, jeśli kompilator widzi, że **na każdej ścieżce** zmienna zostanie przypisana przed odczytem. To przydaje się, gdy wartość zależy od warunku:

```dart
String opisz(int temperatura) {
  String opis; // bez wartości — ale każda gałąź ją przypisze
  if (temperatura > 25) {
    opis = 'ciepło';
  } else if (temperatura > 10) {
    opis = 'umiarkowanie';
  } else {
    opis = 'zimno';
  }
  return opis;
}

void main() {
  print(opisz(30));
  print(opisz(5));
}
// Oczekiwane wyjście:
// ciepło
// zimno
```

Usuń gałąź `else`, a kompilator zgłosi błąd — w języku z wartościami zerowymi taki kod zwróciłby po cichu pusty napis.

Dlaczego tak? Wartość zerowa bywa poprawna (`0`, `""`), ale bywa też ukrytym błędem: zapomniane pole struktury wygląda tak samo jak celowo puste. Dart woli wymusić decyzję. Jeżeli „brak wartości” ma być legalnym stanem, deklarujesz to w typie: `int?` — wtedy domyślną wartością jest `null` (moduł [1.3 Null safety](03-null-safety.md)).

### `final` — przypisanie jednokrotne

`final` oznacza: tę zmienną przypiszesz dokładnie raz. Wartość może być obliczona w czasie działania programu.

```dart
int wczytajRozmiar() => 3 * 4; // udaje odczyt z pliku

void main() {
  final rozmiar = wczytajRozmiar(); // wartość z czasu wykonania — OK
  final String nazwa = 'raport'; // można podać typ

  print('$nazwa: $rozmiar');
}
// Oczekiwane wyjście:
// raport: 12
```

`final` chroni **zmienną**, a nie obiekt, na który wskazuje. Lista oznaczona `final` nadal może się zmieniać:

```dart
void main() {
  final lista = [1, 2, 3];
  lista.add(4); // OK — zmieniamy zawartość obiektu
  // lista = [5, 6]; // błąd — nie można przypisać zmiennej ponownie

  print(lista);
}
// Oczekiwane wyjście:
// [1, 2, 3, 4]
```

W idiomatycznym Darcie zmienne lokalne, których nie przypisujesz ponownie, często deklaruje się jako `final` — czytelnik od razu wie, że wartość się nie zmieni.

### `const` — stała czasu kompilacji

`const` wymaga wartości znanej w czasie kompilacji. W wielu językach stałe mogą być tylko liczbami, napisami i wartościami logicznymi — w Dart stałą może być także lista, mapa, zbiór czy obiekt klasy z konstruktorem `const`.

```dart
const maxProby = 5; // stała najwyższego poziomu
const kolory = ['czerwony', 'zielony']; // stała lista

void main() {
  const sekundyNaDobe = 24 * 60 * 60; // wyrażenie obliczone przez kompilator
  print('$maxProby, $sekundyNaDobe, $kolory');

  // const teraz = DateTime.now(); // błąd — wartość znana dopiero w runtime
}
// Oczekiwane wyjście:
// 5, 86400, [czerwony, zielony]
```

Obiekt `const` jest **głęboko niezmienny** (deeply immutable): nie zmienisz ani zmiennej, ani zawartości. Próba `kolory.add('niebieski')` skompiluje się (typ to zwykłe `List<String>`), ale w czasie działania rzuci błąd `Unsupported operation: Cannot add to an unmodifiable list`. Obsługę takich błędów poznasz w module [4.1](../04-errors/01-exceptions.md).

Kompilator **kanonizuje** stałe: dwa identyczne wyrażenia `const` dają ten sam obiekt w pamięci. Funkcja `identical` sprawdza, czy dwie referencje wskazują na ten sam obiekt (odpowiednik porównania dwóch wskaźników):

```dart
void main() {
  const a = [1, 2, 3];
  const b = [1, 2, 3];
  final c = [1, 2, 3];

  print(identical(a, b)); // ten sam obiekt
  print(identical(a, c)); // dwa różne obiekty
}
// Oczekiwane wyjście:
// true
// false
```

Porównanie dwóch podobnych słów kluczowych:

| | `final` | `const` |
|---|---|---|
| Kiedy znana wartość | runtime | kompilacja |
| Dozwolone typy | dowolne | dowolne z konstruktorem `const` (w tym literały kolekcji) |
| Czy zawartość obiektu można zmienić | tak | nie |
| Czy identyczne wartości to ten sam obiekt | nie | tak (kanonizacja) |

> **We Flutterze:** `const` jest bardzo ważne. Widżet utworzony jako `const` (np. `const Text('Witaj')`) jest kanonizowany, więc Flutter przy przebudowie ekranu wie, że nic się w nim nie zmieniło, i może go pominąć. Analizator Fluttera podpowiada `prefer_const_constructors` — warto go słuchać.

### `late` — inicjalizacja odłożona w czasie

`late` mówi kompilatorowi: „tej zmiennej nie da się przypisać teraz, ale obiecuję, że zrobię to przed pierwszym odczytem”. Sprawdzenie przenosi się z czasu kompilacji do czasu działania: odczyt nieprzypisanej zmiennej `late` rzuca błąd `LateInitializationError`. Główne zastosowanie to pola klas inicjalizowane później ([5.1](../05-oop/01-classes-constructors.md)) — dla zmiennych lokalnych zwykle wystarcza opisany wyżej mechanizm definite assignment.

`late` z inicjalizatorem daje **leniwą** inicjalizację: wyrażenie oblicza się przy pierwszym odczycie, a potem wynik jest zapamiętany.

```dart
int oblicz(String skad) {
  print('Obliczam ($skad)...');
  return 42;
}

void main() {
  final a = oblicz('final'); // obliczone TERAZ
  late final b = oblicz('late final'); // obliczone przy pierwszym odczycie
  print('Przed odczytem');
  print('a = $a');
  print('b = $b');
  print('b = $b'); // drugi odczyt — bez ponownego obliczania
}
// Oczekiwane wyjście:
// Obliczam (final)...
// Przed odczytem
// a = 42
// Obliczam (late final)...
// b = 42
// b = 42
```

> **Pułapka:** zmienne najwyższego poziomu (top-level) i pola statyczne z inicjalizatorem są w Dart leniwe **zawsze**, także bez `late` — wyrażenie obliczy się przy pierwszym odczycie, a nie przed `main`. Nie licz na to, że zmienne globalne zostaną zainicjalizowane przy starcie programu. Jeżeli inicjalizator ma efekt uboczny (np. wypisuje log), w Dart może się on nigdy nie wykonać.

---

## Wszystko jest obiektem, zmienne to referencje

W wielu językach część typów (struktury, tablice) to wartości kopiowane przy przypisaniu, a część — referencje do wspólnych danych. W Dart **nie ma tej dwoistości**: każda zmienna przechowuje referencję do obiektu, a przypisanie kopiuje referencję.

```dart
void main() {
  var a = [1, 2, 3];
  var b = a; // b wskazuje na TEN SAM obiekt co a
  b.add(4);
  print(a); // zmiana widoczna przez a

  var c = [...a]; // jawna kopia (spread — moduł 1.5)
  c.add(5);
  print(a); // a bez zmian
  print(c);
}
// Oczekiwane wyjście:
// [1, 2, 3, 4]
// [1, 2, 3, 4]
// [1, 2, 3, 4, 5]
```

Dlaczego liczby się tak „nie zachowują”? `int`, `double`, `bool` i `String` są **niezmienne** (immutable). `x += 1` nie modyfikuje obiektu liczby, tylko przypisuje zmiennej nowy obiekt. Skoro współdzielonego obiektu nie da się zmienić, współdzielenie jest niewidoczne.

To samo dotyczy argumentów funkcji: funkcja dostaje referencję. Może zmienić zawartość przekazanej listy, ale przypisanie nowej wartości do parametru nie wpływa na zmienną wywołującego. Lista rośnie „w miejscu”, więc funkcja dodająca elementy nie musi zwracać nowej listy.

Konsekwencje:

- Nie ma wskaźników, `&x` ani `*p`. Nie potrzebujesz ich: obiekty i tak są przekazywane przez referencję.
- Nie zwalniasz pamięci ręcznie — zarządza nią garbage collector.
- Gdy chcesz niezależnej kopii, robisz ją jawnie (`[...lista]`, `List.of(lista)`, `{...mapa}`). Szczegóły w [1.5](05-collections.md).
- Najbliższym odpowiednikiem „struktury kopiowanej przez wartość” są niezmienne obiekty i rekordy ([7.1](../07-records-patterns/01-records-patterns.md)). W Dart zamiast kopiować i modyfikować, zwykle tworzy się nowy obiekt.

---

## Liczby: `int`, `double` i `num`

W Dart są dwa typy liczbowe i ich wspólny nadtyp `num`:

- `int` — liczby całkowite. Na platformach natywnych (`dart run`, `dart compile exe`, aplikacje Fluttera na Androida/iOS/desktop) to zawsze 64-bitowa liczba ze znakiem w kodzie uzupełnień do dwóch.
- `double` — liczba zmiennoprzecinkowa IEEE 754, 64 bity. Nie ma 32-bitowego odpowiednika poza `dart:typed_data`.
- `num` — „int albo double”. Przydaje się rzadko, głównie w API, które przyjmuje oba.

### Literały

```dart
void main() {
  var populacja = 1_800_000; // separator cyfr (Dart 3.6)
  var maska = 0xFF_FF; // szesnastkowo
  var naukowy = 1.5e3; // double
  var binarny = int.parse('1010', radix: 2); // literałów 0b… brak
  var zeroWiodace = 010; // to jest DZIESIĘĆ, nie ósemkowe 8!

  print('$populacja $maska $naukowy $binarny $zeroWiodace');
}
// Oczekiwane wyjście:
// 1800000 65535 1500.0 10 10
```

> **Pułapka:** w wielu językach `010 == 8` (zapis ósemkowy), a `0b1010` i `0o17` to poprawne literały. W Dart nie ma literałów ósemkowych ani binarnych, a zero wiodące jest ignorowane. Liczby w innych systemach odczytujesz przez `int.parse(tekst, radix: …)`, a wypisujesz przez `toRadixString`.

### Przepełnienie i brak typów bez znaku

```dart
void main() {
  var max = 9223372036854775807; // największy int64
  print(max + 1); // przepełnienie zawija się — bez błędu
  print((-1).toUnsigned(8)); // obcięcie do 8 bitów (jak bajt bez znaku)
  print(300.toUnsigned(8)); // 300 mod 256
  print(200.toSigned(8)); // interpretacja jako int8
}
// Oczekiwane wyjście:
// -9223372036854775808
// 255
// 44
// -56
```

Przepełnienie nie rzuca błędu — wynik się „zawija”, nikt cię nie ostrzega. Do tego:

- Nie ma typów całkowitych o innej szerokości ani typów bez znaku. Emulujesz je metodami `toUnsigned(n)` i `toSigned(n)` albo używasz list z `dart:typed_data` (`Uint8List`, `Int32List` — moduł [10.6](../10-standard-library/06-dart-math-typed.md)).
- Nie ma gotowej stałej z maksymalną wartością `int`. Gdy potrzebujesz liczb większych niż 64 bity, używasz `BigInt` (moduł [10.1](../10-standard-library/01-dart-core.md)).
- **Na webie** (`dart compile js`, Flutter Web) `int` jest liczbą JavaScriptu: dokładne są tylko wartości do 2⁵³, a operacje bitowe działają na 32 bitach. Kod, który liczy na zawijanie 64-bitowe (np. funkcje skrótu), zachowa się tam inaczej.

### `int` i `double` razem

Dart pozwala mieszać je w **wyrażeniach** (wynik jest `double`), ale nie pozwala przypisać `int` do zmiennej `double`:

```dart
void main() {
  int sztuki = 3;
  double cena = 2.5;
  var razem = sztuki * cena; // int * double → double
  double rabat = 1; // literał całkowity w kontekście double — OK, to 1.0
  print('$razem ${razem - rabat}');
}
// Oczekiwane wyjście:
// 7.5 6.5
```

```dart
// ❌ BŁĄD KOMPILACJI — brak niejawnej konwersji int → double
void main() {
  int i = 1;
  double d = i;
  // error: A value of type 'int' can't be assigned to a variable of type 'double'.
  print(d);
}
```

```dart
// ✅ POPRAWNIE — jawna konwersja metodą
void main() {
  int i = 1;
  double d = i.toDouble();
  print(d);
}
// Oczekiwane wyjście:
// 1.0
```

Konwersje między liczbami to metody, a nie składnia rzutowania w rodzaju `(int) x` czy `int(x)`:

```dart
void main() {
  var x = 3.7;
  print(x.toInt()); // obcina w stronę zera
  print(x.round()); // zaokrągla do najbliższej
  print((-3.7).floor()); // w dół
  print(x.ceil()); // w górę
  print(x.toStringAsFixed(2)); // formatowanie z 2 miejscami po przecinku
  print(int.parse('42') + 1); // napis → liczba
}
// Oczekiwane wyjście:
// 3
// 4
// -4
// 4
// 3.70
// 43
```

`int.parse` przy niepoprawnym napisie rzuca wyjątek. Gdy napis może być niepoprawny, użyj `int.tryParse`, który zamiast wyjątku zwraca `null` — omówimy go w [1.3](03-null-safety.md). Operatory arytmetyczne (w tym pułapki `/` i `%`) są w [1.2](02-operators.md).

---

## `bool`, `String` i kolekcje w skrócie

`bool` ma dwie wartości, `true` i `false`. Warunek **musi** być typu `bool` — `if (1)` czy `if (lista)` to błąd kompilacji.

`String` to niezmienny napis w apostrofach lub cudzysłowach, z interpolacją `$zmienna` i `${wyrażenie}`. Uwaga: w Dart napisy są w UTF-16, więc `length` nie jest liczbą bajtów ani zawsze liczbą widocznych znaków. Cały moduł [1.4](04-strings.md) poświęcony jest napisom.

Kolekcje mają literały: `[1, 2]` to `List<int>`, `{'a': 1}` to `Map<String, int>`, `{1, 2}` to `Set<int>`. Omawia je moduł [1.5](05-collections.md).

```dart
void main() {
  var aktywny = true;
  var imie = 'Ola';
  var oceny = [5, 4, 5];
  var stolice = {'Polska': 'Warszawa'};

  print('$imie: aktywny=$aktywny, ocen: ${oceny.length}, ${stolice['Polska']}');
}
// Oczekiwane wyjście:
// Ola: aktywny=true, ocen: 3, Warszawa
```

Istnieje jeszcze typ `Symbol` (literały `#nazwa`), używany dawniej przy refleksji — w zwykłym kodzie się go nie spotyka.

---

## Wnioskowanie typów

Typ zmiennej `var` jest **statyczny** — ustalony przez kompilator. Najedź kursorem na zmienną w IDE, a zobaczysz go. Dla kolekcji kompilator wybiera najwęższy wspólny typ elementów:

```dart
void main() {
  var liczby = [1, 2.5, 3]; // List<num> — wspólny nadtyp int i double
  var rozne = [1, 'dwa', true]; // List<Object>
  var puste = <String>[]; // pusta lista — typ trzeba podać

  puste.add('element');
  print('${liczby.length} ${rozne.length} $puste');
}
// Oczekiwane wyjście:
// 3 3 [element]
```

Bez `<String>` pusty literał `[]` miałby typ `List<dynamic>` — kompilator przestałby sprawdzać typ elementów. Dlatego przy pustych kolekcjach zawsze podawaj typ: `<String>[]`, `<String, int>{}`.

Kiedy pisać typ jawnie? Konwencja Darta: w zmiennych lokalnych zwykle `var`/`final`, a typy w sygnaturach funkcji, polach klas i publicznym API — tam są dokumentacją.

---

## `dynamic`, `Object` i `Object?`

Szukając typu, który przyjmie „cokolwiek”, łatwo sięgnąć po `dynamic` — i to błąd. Porównanie:

| Typ | Co przyjmuje | Czy kompilator sprawdza wywołania |
|-----|--------------|-----------------------------------|
| `Object` | każdą wartość oprócz `null` | tak |
| `Object?` | każdą wartość, także `null` | tak |
| `dynamic` | każdą wartość, także `null` | **nie** — wszystko się kompiluje |

`Object?` to właściwy typ „cokolwiek”: przyjmie każdą wartość, ale żeby jej użyć, musisz sprawdzić jej typ operatorem `is` ([1.2](02-operators.md)):

```dart
// ❌ BŁĄD KOMPILACJI — Object nie ma pola length
void main() {
  Object? x = 'tekst';
  print(x.length);
  // error: The getter 'length' isn't defined for the type 'Object'.
}
```

```dart
// ✅ POPRAWNIE — najpierw sprawdzenie typu
void opisz(Object? x) {
  if (x is String) {
    print('napis o długości ${x.length}'); // tu x jest już String
  } else {
    print('coś innego: $x');
  }
}

void main() {
  opisz('tekst');
  opisz(42);
}
// Oczekiwane wyjście:
// napis o długości 5
// coś innego: 42
```

`dynamic` wyłącza sprawdzanie typów: `dynamic y = 42; y.length;` skompiluje się bez słowa, a dopiero w czasie działania rzuci `NoSuchMethodError`. To odpowiednik pisania całego kodu przez refleksję. `dynamic` spotkasz w praktyce przy danych z JSON-a (`jsonDecode` zwraca `dynamic`, moduł [10.5](../10-standard-library/05-dart-convert.md)) — ale zasada jest prosta: zamieniaj je na konkretne typy możliwie szybko i nie deklaruj `dynamic` sam z siebie.

---

## Podsumowanie

- `var` = typ wnioskowany (ale statyczny), typ jawny piszemy przed nazwą. `var x;` bez wartości to pułapka (`dynamic`).
- Nie ma wartości zerowych: kompilator wymaga przypisania przed odczytem. Brak wartości wyrażasz typem nullable (`int?`).
- `final` = jedno przypisanie (wartość z runtime), `const` = stała kompilacji, głęboko niezmienna, możliwa też dla kolekcji i obiektów. `final` nie zamraża zawartości obiektu.
- `late` przenosi sprawdzenie przypisania do czasu działania; z inicjalizatorem daje leniwe obliczenie. Zmienne globalne są leniwe zawsze.
- Każda wartość jest obiektem, zmienne przechowują referencje — przypisanie listy nie kopiuje jej. Kopię robisz jawnie.
- `int` to 64 bity ze znakiem (natywnie), przepełnienie się zawija, typów bez znaku brak, na webie obowiązują reguły JavaScriptu. `010 == 10`.
- Typ „cokolwiek” to `Object?`, nie `dynamic`.

---

## Ćwiczenia

### Ćwiczenie 1: Referencje i `const` (przewidź wynik)

Co wypisze program?

```dart
void main() {
  final a = [1, 2];
  final b = a;
  var c = [...a];
  b.add(3);
  c.add(4);
  const x = [1, 2];
  const y = [1, 2];
  print('$a $b $c');
  print('${identical(a, b)} ${identical(a, c)} ${identical(x, y)}');
}
```

<details><summary>Odpowiedź</summary>

```
[1, 2, 3] [1, 2, 3] [1, 2, 4]
true false true
```

`b` to ta sama lista co `a`, więc `add(3)` widać przez obie zmienne. `[...a]` tworzy nową listę z kopią elementów, więc `c` zmienia się niezależnie. `final` nie przeszkadza w `add` — chroni tylko zmienną. Dwie identyczne stałe `const` kompilator zamienia w jeden obiekt, więc `identical(x, y)` to `true`.

</details>

### Ćwiczenie 2: Licznik z nawykiem z innych języków (znajdź błąd)

Funkcja ma liczyć elementy dodatnie. Dlaczego się nie kompiluje i jak ją poprawić?

```dart
// ❌ BŁĄD KOMPILACJI — licznik bez wartości początkowej
int policzDodatnie(List<int> liczby) {
  int licznik;
  for (final n in liczby) {
    if (n > 0) {
      licznik++;
    }
  }
  return licznik;
  // error: The non-nullable local variable 'licznik' must be assigned before it can be used.
}

void main() {
  print(policzDodatnie([3, -1, 4]));
}
```

<details><summary>Odpowiedź</summary>

Autor założył, że `int licznik;` zaczyna od `0`. W Dart wartości zerowych nie ma, a `int licznik;` jest nieprzypisane, więc `licznik++` (odczyt + zapis) jest błędem. Poprawka: `var licznik = 0;`.

```dart
int policzDodatnie(List<int> liczby) {
  var licznik = 0;
  for (final n in liczby) {
    if (n > 0) {
      licznik++;
    }
  }
  return licznik;
}

void main() {
  print(policzDodatnie([3, -1, 4]));
}
// Oczekiwane wyjście:
// 2
```

</details>

### Ćwiczenie 3: Stałe konfiguracji (przepisz idiomatycznie)

Kod działa, ale konfiguracja, która nigdy się nie zmienia, jest zadeklarowana jako zwykłe zmienne globalne. Przepisz go idiomatycznie. Zastanów się, co z tej konfiguracji może być stałą kompilacji.

```dart
var maxPolaczen = 100;
var limitCzasu = 30; // sekundy
var dozwoloneMetody = ['GET', 'POST'];

void main() {
  print('${maxPolaczen * 2} $limitCzasu $dozwoloneMetody');
}
// Oczekiwane wyjście:
// 200 30 [GET, POST]
```

<details><summary>Rozwiązanie referencyjne</summary>

Wszystkie trzy wartości są znane w czasie kompilacji, więc mogą być `const` — także lista. Wtedy nikt jej przypadkiem nie nadpisze ani nie zmodyfikuje: w wersji z `var` każdy fragment programu mógł zrobić `dozwoloneMetody.add('DELETE')` albo przypisać zmiennej nową listę. Samo `final` chroniłoby tylko przed ponownym przypisaniem, nie przed `add`.

```dart
const maxPolaczen = 100;
const limitCzasu = 30; // sekundy
const dozwoloneMetody = ['GET', 'POST'];

void main() {
  print('${maxPolaczen * 2} $limitCzasu $dozwoloneMetody');
}
// Oczekiwane wyjście:
// 200 30 [GET, POST]
```

</details>

### Ćwiczenie 4: Silnia do przepełnienia (zadanie)

Napisz program, który liczy kolejne silnie `n!` w typie `int` i zatrzymuje się na pierwszym `n`, dla którego wynik się przepełnił. Wypisz ostatnią poprawną silnię i `n`, dla którego nastąpiło przepełnienie. Nie korzystaj z `BigInt`.

Oczekiwane wyjście:

```
20! = 2432902008176640000
21! przepełnia int
```

Wskazówki:

1. Przepełnienie nie rzuca błędu, więc musisz je wykryć sam.
2. Jeśli `wynik = poprzedni * n` się nie przepełnił, to `wynik ~/ n == poprzedni` (operator `~/` to dzielenie całkowite, moduł 1.2). Po zawinięciu ta równość przestaje zachodzić.
3. Sprawdzanie „czy wynik jest ujemny” nie wystarczy — zawinięta wartość może być dodatnia.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
void main() {
  var silnia = 1;
  var n = 1;
  while (true) {
    final nastepna = silnia * (n + 1);
    if (nastepna ~/ (n + 1) != silnia) {
      print('$n! = $silnia');
      print('${n + 1}! przepełnia int');
      break;
    }
    silnia = nastepna;
    n++;
  }
}
// Oczekiwane wyjście:
// 20! = 2432902008176640000
// 21! przepełnia int
```

Ciekawostka: `21!` po zawinięciu daje liczbę **ujemną**, ale np. `25!` po zawinięciu jest dodatnie — dlatego test znaku byłby zawodny. Na webie ten program zachowałby się inaczej: `int` to tam liczba JavaScriptu, więc zamiast zawinięcia nastąpiłaby utrata precyzji.

</details>

---

**Następny moduł:** [Operatory](02-operators.md)
