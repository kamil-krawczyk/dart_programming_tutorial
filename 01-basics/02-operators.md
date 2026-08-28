---
id: "1.2"
title: "Operatory"
difficulty: "beginner"
section: "01-basics"
prerequisites:
  - "Zmienne i typy danych"
---

# 1.2 Operatory

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Zmienne i typy danych](01-variables-types.md)
- **Cele nauki:**
  1. Znać operatory, które w Dart zachowują się inaczej, niż można się spodziewać: `/`, `~/`, `%`, `++` jako wyrażenie, priorytet przesunięć
  2. Sprawdzać typy operatorami `is` / `is!` i rozumieć, że `as` nie jest konwersją
  3. Stosować operatory warunkowe i specyficzne dla Darta: `?:`, `??`, `??=`, kaskadę `..`
  4. Rozumieć, że `==` wywołuje metodę obiektu, i znać kontrakt funkcji porównującej (comparator)

---

## W pigułce

Większość operatorów wygląda znajomo. Różnice, które naprawdę mają znaczenie:

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Dzielenie | `7 / 2 == 3.5` | `/` zawsze daje `double`, także dla dwóch `int` |
| Dzielenie całkowite | `7 ~/ 2 == 3` | Osobny operator `~/`, obcina w stronę zera |
| Reszta | `-7 % 2 == 1` | `%` daje wynik nieujemny; reszta ze znakiem dzielnej to `remainder` |
| Inkrementacja | `print(x++)` | `x++` to wyrażenie, nie tylko instrukcja |
| Operator warunkowy | `c ? a : b` | Wyrażenie — działa w interpolacji i argumentach |
| Negacja bitowa | `~x` | `^` to tylko XOR; brak „AND NOT”, pisz `a & ~b` |
| Priorytet przesunięć | `1 << 2 + 1 == 8` | Przesunięcia mają **niższy** priorytet niż `+` |
| Sprawdzenie typu | `x is int` | Po teście zmienna lokalna jest automatycznie promowana |
| Rzutowanie | `x as int` | Rzuca błąd, gdy typ się nie zgadza; **nie** konwertuje liczb |
| Równość | `a == b` | Wywołuje metodę `operator ==`; listy i zwykłe klasy porównują tożsamość |
| Przeciążanie | `operator +` w klasie | Moduł [5.1](../05-oop/01-classes-constructors.md) |

---

## Arytmetyka

```dart
void main() {
  var a = 7;
  var b = 2;

  print(a + b); // 9
  print(a / b); // 3.5 — ZAWSZE double
  print(a ~/ b); // 3 — dzielenie całkowite
  print(a % b); // 1
  print(-a ~/ b); // -3 — obcina w stronę zera
  print(-a % b); // 1 — wynik nieujemny
  print((-a).remainder(b)); // -1 — reszta ze znakiem dzielnej
}
// Oczekiwane wyjście:
// 9
// 3.5
// 3
// 1
// -3
// 1
// -1
```

Trzy rzeczy wymagają przestawienia nawyków:

1. **`/` zawsze zwraca `double`**, nawet dla dwóch `int`. Wynik `int x = 10 / 2;` się nie skompiluje. Chcesz dzielenia całkowitego — pisz `~/`.
2. **`%` daje wynik nieujemny** (dla dodatniego dzielnika jest to „matematyczne” modulo). To akurat ułatwia arytmetykę cykliczną: indeks w buforze kołowym `(i - 1) % n` jest zawsze poprawny, bez sztuczki `((i-1) % n + n) % n` potrzebnej w językach, gdzie reszta ma znak dzielnej. Gdy algorytm polega na ujemnej reszcie, użyj `remainder`.
3. **Dzielenie przez zero**: `5 / 0` daje `Infinity` (to `double`), a `5 ~/ 0` i `5 % 0` rzucają wyjątek `IntegerDivisionByZeroException`. Obsługę wyjątków poznasz w [4.1](../04-errors/01-exceptions.md).

Złożone przypisania (`+=`, `-=`, `*=`, `~/=`, `%=`, `<<=`, `&=`, …) działają tak, jak się spodziewasz. Ponieważ `/` daje `double`, przy zmiennej `int` nie skompiluje się `/=`:

```dart
// ❌ BŁĄD KOMPILACJI — /= na zmiennej int
void main() {
  var x = 10;
  x /= 2;
  // error: A value of type 'double' can't be assigned to a variable of type 'int'.
  print(x);
}
```

```dart
// ✅ POPRAWNIE — dzielenie całkowite
void main() {
  var x = 10;
  x ~/= 3;
  print(x);
}
// Oczekiwane wyjście:
// 3
```

### Inkrementacja jako wyrażenie

W Dart `x++` i `++x` są wyrażeniami — mają wartość, której można użyć dalej:

```dart
void main() {
  var x = 5;
  print(x++); // zwraca wartość SPRZED zwiększenia
  print(x);
  print(++x); // zwraca wartość PO zwiększeniu
}
// Oczekiwane wyjście:
// 5
// 6
// 7
```

Możliwość nie oznacza obowiązku: kod w rodzaju `tablica[i++] = x` bywa zwięzły, ale wyrażenia z kilkoma efektami ubocznymi trudno się czyta. Używaj `x++` przede wszystkim jako osobnej instrukcji.

---

## Równość i porównania

### `==` i `identical`

W Dart `a == b` wywołuje metodę `operator ==` obiektu `a`:

- liczby, napisy, `bool` porównują **wartości**,
- listy, mapy, zbiory porównują **tożsamość** (czy to ten sam obiekt),
- zwykłe klasy domyślnie również porównują tożsamość — chyba że nadpiszą `operator ==` ([5.2](../05-oop/02-inheritance.md)),
- rekordy porównują pola ([7.1](../07-records-patterns/01-records-patterns.md)).

`identical(a, b)` zawsze sprawdza tożsamość — jak porównanie dwóch wskaźników.

```dart
void main() {
  var s1 = 'dart';
  var s2 = 'DART'.toLowerCase(); // inny obiekt, ta sama treść
  print(s1 == s2); // napisy porównują treść
  print([1, 2] == [1, 2]); // listy — dwa różne obiekty
  var lista = [1, 2];
  var tasama = lista;
  print(lista == tasama);
}
// Oczekiwane wyjście:
// true
// false
// true
```

> **Pułapka:** `if (lista == [1, 2])` jest zawsze fałszywe. Do porównania zawartości list potrzebna jest pętla albo `ListEquality` z pakietu `collection` (pakiety: [9.1](../09-libraries/01-libraries-packages.md)).

### Operatory relacyjne

`<`, `>`, `<=`, `>=` działają dla liczb. Dla napisów — inaczej niż w wielu językach — **nie działają**:

```dart
// ❌ BŁĄD KOMPILACJI — napisów nie porównuje się operatorem <
void main() {
  print('a' < 'b');
  // error: The operator '<' isn't defined for the type 'String'.
}
```

Zamiast tego używasz metody `compareTo`, która zwraca liczbę: ujemną, gdy `a` jest „przed” `b`, zero, gdy są równe, dodatnią, gdy `a` jest „po” `b`.

```dart
void main() {
  print('apple'.compareTo('banana') < 0); // apple przed banana
  print('b'.compareTo('a') > 0);
  print(5.compareTo(5) == 0);
}
// Oczekiwane wyjście:
// true
// true
// true
```

Porównuj wynik `compareTo` z zerem (`< 0`, `> 0`), a nie z `-1`/`1` — kontrakt gwarantuje tylko znak.

### Kontrakt funkcji porównującej

Funkcja porównująca (comparator) przekazywana do `sort` musi spełniać ten sam kontrakt co `compareTo`: zwracać `0` dla elementów równych. Częsty błąd, gdy przywykłeś do funkcji „mniejszy niż” zwracającej `bool`, to zwracanie tylko `-1` albo `1`:

```dart
void main() {
  var liczby = [3, 1, 2, 3];
  // Źle byłoby: (a, b) => a > b ? -1 : 1 — dla równych zwraca 1, łamie kontrakt.
  // Dobrze: odwrócone compareTo daje sortowanie malejące.
  liczby.sort((a, b) => b.compareTo(a));
  print(liczby);
}
// Oczekiwane wyjście:
// [3, 3, 2, 1]
```

Zapis `(a, b) => …` to funkcja anonimowa (szczegóły w [3.2](../03-functions/02-lambdas-typedef.md)). Comparator zwraca `int`, nie `bool`. Sortowanie omawia dokładniej moduł [1.5](05-collections.md).

---

## Sprawdzanie typów: `is`, `is!`, `as`

`x is T` sprawdza, czy wartość jest typu `T`. Jeśli `x` to zmienna lokalna, po pozytywnym teście kompilator **promuje** ją do typu `T` (type promotion) — nie trzeba rzutowania. Nie powstaje nowa zmienna — ta sama zmienna ma po prostu węższy typ.

```dart
String opisz(Object wartosc) {
  if (wartosc is int) {
    return 'int, podwojony: ${wartosc * 2}'; // wartosc jest tu int
  }
  if (wartosc is! String) {
    return 'nie napis: $wartosc';
  }
  return 'napis o długości ${wartosc.length}'; // tu kompilator wie, że to String
}

void main() {
  print(opisz(21));
  print(opisz('Dart'));
  print(opisz(3.14));
}
// Oczekiwane wyjście:
// int, podwojony: 42
// napis o długości 4
// nie napis: 3.14
```

Zwróć uwagę na drugą funkcję `if`: po `return` w gałęzi `is! String` kompilator wie, że w dalszej części `wartosc` jest `String`. Do rozgałęziania po wielu typach służy `switch` z wzorcami typów — moduł [2.2](../02-control-flow/02-switch-patterns.md).

`x as T` to rzutowanie w dół (downcast): jeśli typ się nie zgadza, program rzuca błąd `TypeError`.

> **Pułapka:** `as` **nie konwertuje wartości**. `3.7 as int` nie daje `3` — rzuca `TypeError: type 'double' is not a subtype of type 'int'`. Do konwersji liczb służą metody `toInt()`, `round()`, `toDouble()` ([1.1](01-variables-types.md)). Używaj `as` tylko wtedy, gdy wiesz, że obiekt **już jest** danego typu; zwykle lepszy jest `is`, bo daje promocję bez ryzyka błędu.

---

## Operatory logiczne i warunkowy

`&&`, `||`, `!` działają standardowo, z ewaluacją skróconą (short-circuit): prawa strona `&&` nie jest obliczana, gdy lewa jest `false`.

```dart
bool sprawdz(String nazwa, bool wynik) {
  print('sprawdzam $nazwa');
  return wynik;
}

void main() {
  if (sprawdz('A', false) && sprawdz('B', true)) {
    print('oba prawdziwe');
  }
  if (sprawdz('C', true) || sprawdz('D', true)) {
    print('co najmniej jeden');
  }
}
// Oczekiwane wyjście:
// sprawdzam A
// sprawdzam C
// co najmniej jeden
```

Operator warunkowy `warunek ? a : b` to wyrażenie, więc można go użyć w interpolacji czy argumencie:

```dart
void main() {
  var wiek = 20;
  var status = wiek >= 18 ? 'dorosły' : 'niepełnoletni';
  var lista = <int>[];
  print('$status, lista ${lista.isEmpty ? 'pusta' : 'niepusta'}');
}
// Oczekiwane wyjście:
// dorosły, lista pusta
```

Nie zagnieżdżaj `?:` w kilku poziomach — wybór spośród wielu przypadków lepiej zapisać wyrażeniem `switch` ([2.2](../02-control-flow/02-switch-patterns.md)).

---

## Operatory związane z null: `??`, `??=`, `?.`

Dart ma kilka operatorów do pracy z wartościami, które mogą być `null`. Tu tylko krótki przegląd — całość w [1.3 Null safety](03-null-safety.md):

| Operator | Znaczenie |
|----------|-----------|
| `a ?? b` | `a`, chyba że `a` jest null — wtedy `b` |
| `x ??= v` | przypisz `v`, tylko jeśli `x` jest null |
| `a?.b` | `a.b`, albo `null`, gdy `a` jest null |
| `a!` | „to na pewno nie null” — w przeciwnym razie błąd w czasie działania |

```dart
void main() {
  var port = int.tryParse('80a') ?? 8080; // tryParse zwraca null dla złego tekstu
  print(port);
}
// Oczekiwane wyjście:
// 8080
```

---

## Kaskada `..`

Kaskada (cascade) pozwala wykonać kilka operacji na tym samym obiekcie bez powtarzania jego nazwy. Wyrażenie `obiekt..metoda1()..metoda2()` ma wartość `obiekt`, a nie wynik ostatniej metody. Podobny efekt dają metody zwracające `this` (styl „builder”), ale kaskada działa z **każdym** obiektem, bez specjalnego projektowania API.

```dart
void main() {
  var liczby = [30, 10, 20, 40]
    ..sort() // sort zwraca void, ale kaskada zwraca listę
    ..removeLast()
    ..insert(0, 5);

  print(liczby);

  // Bez kaskady to by nie zadziałało: [3, 1].sort() ma typ void
  var kopia = [...liczby]..removeLast();
  print(kopia);
}
// Oczekiwane wyjście:
// [5, 10, 20, 30]
// [5, 10, 20]
```

Najczęstszy idiom to `[...lista]..sort()`: skopiuj, posortuj kopię, użyj jej jako wartości — bez psucia oryginału. Wariant `?..` wykonuje całą kaskadę tylko wtedy, gdy obiekt nie jest null. Kaskadę najczęściej zobaczysz przy konfigurowaniu obiektów (ustawianiu wielu pól), o czym w [5.1](../05-oop/01-classes-constructors.md).

---

## Operatory bitowe

Działają na liczbach `int`: `&`, `|`, `^` (XOR), `~` (negacja bitowa), `<<`, `>>` i przesunięcie bez znaku `>>>` — to ostatnie zastępuje typy bez znaku, których Dart nie ma. Nie ma operatora „AND NOT” (`&^`) — piszesz `a & ~b`.

```dart
void main() {
  const odczyt = 1 << 2; // 4
  const zapis = 1 << 1; // 2
  const wykonanie = 1 << 0; // 1

  var prawa = odczyt | zapis;
  print(prawa.toRadixString(2).padLeft(3, '0'));
  print(prawa & wykonanie != 0); // & wiąże mocniej niż !=
  prawa &= ~zapis; // wyczyść bit zapisu
  print(prawa.toRadixString(2).padLeft(3, '0'));
  print(-1 >>> 60); // przesunięcie bez znaku
  print(-16 >> 2); // przesunięcie ze znakiem
}
// Oczekiwane wyjście:
// 110
// false
// 100
// 15
// -4
```

```dart
// ❌ BŁĄD KOMPILACJI — w Dart nie ma operatora &^
void main() {
  var flagi = 7;
  flagi = flagi &^ 2;
  // error: Expected an identifier.
  print(flagi);
}
```

> **Na webie** operacje bitowe działają na liczbach 32-bitowych (tak działa JavaScript), więc `-1 >>> 60` da tam inny wynik. Kod do binarnych protokołów i haszowania pisz z myślą o platformie natywnej albo używaj `dart:typed_data`.

---

## Priorytet operatorów

Od najwyższego do najniższego (operatory w tym samym wierszu mają ten sam priorytet):

| Kategoria | Operatory |
|-----------|-----------|
| przyrostkowe (postfix) | `e++` `e--` `()` `[]` `?[]` `.` `?.` `!` |
| przedrostkowe (prefix) | `-e` `!e` `~e` `++e` `--e` `await` |
| multiplikatywne | `*` `/` `~/` `%` |
| addytywne | `+` `-` |
| przesunięcia | `<<` `>>` `>>>` |
| bitowe AND | `&` |
| bitowe XOR | `^` |
| bitowe OR | `\|` |
| relacyjne i typów | `<` `>` `<=` `>=` `as` `is` `is!` |
| równości | `==` `!=` |
| logiczne AND | `&&` |
| logiczne OR | `\|\|` |
| if-null | `??` |
| warunkowy | `? :` |
| kaskada | `..` `?..` |
| przypisania | `=` `+=` `??=` … |

Postfiksowe `!` to operator „na pewno nie null” z [1.3](03-null-safety.md), a nie negacja.

Dwie pułapki:

- **Przesunięcia są poniżej dodawania.** Jeśli przywykłeś do traktowania `<<` jak mnożenia (o tym samym priorytecie co `*`), spodziewasz się `1 << 2 + 1 == 5`. W Dart to `1 << (2 + 1) == 8`.
- **`??` ma bardzo niski priorytet**, niższy niż arytmetyka. `ile ?? 0 + 1` znaczy `ile ?? (0 + 1)`, a nie `(ile ?? 0) + 1`.

Natomiast operatory bitowe wiążą mocniej niż porównania, więc `flagi & maska != 0` znaczy `(flagi & maska) != 0` — nawiasy nie są potrzebne (w niektórych językach są).

```dart
int? wczytajLicznik() => null; // udaje wartość, której może nie być

void main() {
  print(1 << 2 + 1);
  print((1 << 2) + 1);
  var ile = wczytajLicznik();
  print(ile ?? 0 + 1); // ile ?? (0 + 1)
  print((ile ?? 0) + 1);
}
// Oczekiwane wyjście:
// 8
// 5
// 1
// 1
```

W ostatnim przykładzie oba wyniki wyszły równe, bo `ile` jest null — gdyby `ile` miało wartość `5`, pierwsza wersja dałaby `5`, a druga `6`. Takie błędy są podstępne, bo testy z `null` ich nie wykryją. Gdy łączysz `??` z arytmetyką, zawsze stawiaj nawiasy.

---

## Podsumowanie

- `/` zawsze daje `double`; dzielenie całkowite to `~/`. `%` daje wynik nieujemny, reszta ze znakiem dzielnej to `remainder`.
- `~/ 0` rzuca wyjątek, `/ 0` daje `Infinity`.
- `x++` jest wyrażeniem; `?:` to wyrażenie warunkowe.
- `==` wywołuje metodę obiektu: napisy i liczby porównują wartości, listy i zwykłe obiekty — tożsamość. `identical` zawsze sprawdza tożsamość.
- Napisów nie porównuje się `<`; używa się `compareTo`, a comparator musi zwracać 0 dla równych.
- `is` sprawdza typ i promuje zmienną; `as` rzutuje i rzuca błąd przy niezgodności — **nie** konwertuje liczb.
- Kaskada `..` zwraca obiekt, na którym działa: `[...lista]..sort()`.
- Przesunięcia mają niższy priorytet niż `+`, a `??` niższy niż arytmetyka. Nie ma `&^` — pisz `& ~`.

---

## Ćwiczenia

### Ćwiczenie 1: Arytmetyka z ujemnymi liczbami (przewidź wynik)

Co wypisze program? Zwróć uwagę na wyniki, które zaskoczyłyby kogoś przywykłego do dzielenia całkowitego przez `/` i reszty ze znakiem dzielnej.

```dart
void main() {
  print(-7 ~/ 2);
  print(-7 % 3);
  print((-7).remainder(3));
  print(7 / 2);
  print(2 + 3 << 1);
  print(10 - 2 - 3);
}
```

<details><summary>Odpowiedź</summary>

```
-3
2
-1
3.5
10
5
```

`~/` obcina w stronę zera (`-3`, a nie `-4`). `-7 % 3` daje wynik nieujemny (`2`); reszta ze znakiem dzielnej (`-1`) to `remainder`. `7 / 2` to `3.5`, nie `3` — `/` zawsze daje `double`. `2 + 3 << 1` to `(2 + 3) << 1 = 10`, bo przesunięcie ma niższy priorytet niż dodawanie; gdyby `<<` wiązało jak mnożenie, wyszłoby `2 + (3 << 1) = 8`. Odejmowanie jest lewostronnie łączne: `(10 - 2) - 3`.

</details>

### Ćwiczenie 2: Bufor kołowy z nawykami z innych języków (znajdź błąd)

Funkcja `poprzedni` ma zwracać indeks poprzedniego elementu w buforze kołowym, a `srodek` — połowę długości. Kod kompiluje się i działa poprawnie — ale autor, przyzwyczajony do innych reguł dzielenia, zostawił w nim zbędną (i mylącą) sztuczkę, a w innym miejscu ma błąd. Znajdź oba problemy.

```dart
int poprzedni(int i, int n) => ((i - 1) % n + n) % n;

int srodek(int dlugosc) => (dlugosc / 2).toInt();

void main() {
  print(poprzedni(0, 5));
  print(srodek(7));
  print(srodek(-7));
}
// Oczekiwane wyjście:
// 4
// 3
// -3
```

<details><summary>Odpowiedź</summary>

1. W językach, gdzie reszta ma znak dzielnej, `(i - 1) % n` dla `i = 0` daje `-1`, stąd sztuczka z `+ n`. W Dart `%` już daje wynik nieujemny, więc wystarczy `(i - 1) % n`.
2. `(dlugosc / 2).toInt()` to próba uzyskania dzielenia całkowitego przez zamianę na `double` i z powrotem. Działa, ale jest wolniejsze i dla bardzo dużych liczb traci precyzję (`double` ma 53 bity mantysy). Właściwy operator to `~/`.

```dart
int poprzedni(int i, int n) => (i - 1) % n;

int srodek(int dlugosc) => dlugosc ~/ 2;

void main() {
  print(poprzedni(0, 5));
  print(srodek(7));
  print(srodek(-7));
  print(9007199254740993 ~/ 1);
  print((9007199254740993 / 1).toInt()); // utrata precyzji przez double
}
// Oczekiwane wyjście:
// 4
// 3
// -3
// 9007199254740993
// 9007199254740992
```

</details>

### Ćwiczenie 3: Uprawnienia (przepisz idiomatycznie)

Program działa, ale flagi uprawnień zapisano jak zwykłe liczby: bez stałych, z `+` zamiast operacji bitowych i z `if`, żeby odebrać prawo. Przepisz go idiomatycznie, zachowując wyjście.

```dart
void main() {
  var odczyt = 1;
  var zapis = 2;
  var wykonanie = 4;

  var prawa = odczyt + zapis + wykonanie;
  if (prawa & zapis != 0) {
    prawa = prawa - zapis; // odbierz prawo zapisu
  }
  print('$prawa ${prawa & zapis != 0} ${prawa & odczyt != 0}');
}
// Oczekiwane wyjście:
// 5 false true
```

<details><summary>Rozwiązanie referencyjne</summary>

Flagi to stałe najwyższego poziomu zapisane przesunięciami — od razu widać, który bit odpowiada za które prawo (dla zbiorów nazwanych wartości bez operacji bitowych zwykle lepszy jest `enum`, moduł [5.4](../05-oop/04-enums.md)). Flagi łączysz `|`, nie `+`: `zapis + zapis` dałoby `4`, czyli po cichu prawo wykonania, a `zapis | zapis` to nadal `zapis`. Bit czyścisz przez `&= ~` — bez `if`, bo operacja jest poprawna niezależnie od tego, czy bit był ustawiony.

```dart
const odczyt = 1 << 0;
const zapis = 1 << 1;
const wykonanie = 1 << 2;

void main() {
  var prawa = odczyt | zapis | wykonanie;
  prawa &= ~zapis;
  print('$prawa ${prawa & zapis != 0} ${prawa & odczyt != 0}');
}
// Oczekiwane wyjście:
// 5 false true
```

</details>

### Ćwiczenie 4: Dzień tygodnia za N dni (zadanie)

Dni tygodnia numerujemy od `0` (poniedziałek) do `6` (niedziela). Napisz funkcję `int dzienZa(int dzis, int przesuniecie)`, która zwraca numer dnia po przesunięciu o dowolną (także ujemną i bardzo dużą) liczbę dni, oraz funkcję `String nazwa(int dzien)`. Wypisz wyniki dla par: `(0, 3)`, `(0, -1)`, `(5, -15)`, `(2, 1000)`.

Oczekiwane wyjście:

```
pon + 3 = czw
pon + -1 = nd
sob + -15 = pt
śr + 1000 = wt
```

Wskazówki:

1. Wystarczy jeden operator — który?
2. Nazwy dni trzymaj w stałej liście i indeksuj ją.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
const nazwyDni = ['pon', 'wt', 'śr', 'czw', 'pt', 'sob', 'nd'];

int dzienZa(int dzis, int przesuniecie) => (dzis + przesuniecie) % 7;

String nazwa(int dzien) => nazwyDni[dzien];

void main() {
  const przypadki = [
    [0, 3],
    [0, -1],
    [5, -15],
    [2, 1000],
  ];
  for (final p in przypadki) {
    final wynik = dzienZa(p[0], p[1]);
    print('${nazwa(p[0])} + ${p[1]} = ${nazwa(wynik)}');
  }
}
// Oczekiwane wyjście:
// pon + 3 = czw
// pon + -1 = nd
// sob + -15 = pt
// śr + 1000 = wt
```

W Dart `%` z dodatnim dzielnikiem zawsze daje wynik w `0..6`, także dla ujemnego przesunięcia. Gdyby reszta miała znak dzielnej (jak `remainder`), `(0 + -1)` dałoby `-1` i indeks poza zakresem — potrzebna byłaby korekta `+ 7`.

</details>

---

**Następny moduł:** [Null safety](03-null-safety.md)
