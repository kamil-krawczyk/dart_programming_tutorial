---
id: "3.1"
title: "Deklaracje funkcji i parametry"
difficulty: "beginner"
section: "03-functions"
prerequisites:
  - "Instrukcje warunkowe i pętle"
  - "Null safety"
---

# 3.1 Deklaracje funkcji i parametry

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Instrukcje warunkowe i pętle](../02-control-flow/01-conditionals-loops.md), [Null safety](../01-basics/03-null-safety.md)
- **Cele nauki:**
  1. Deklarować funkcje z jawnym typem zwracanym i wiedzieć, dlaczego pominięcie typu jest pułapką
  2. Rozumieć, co dzieje się z argumentem przekazanym do funkcji (referencja przekazywana przez wartość)
  3. Stosować parametry nazwane, opcjonalne pozycyjne, wartości domyślne i `required` zamiast obiektów konfiguracyjnych i „magicznych” wartości
  4. Zwracać kilka wartości naraz za pomocą rekordu
  5. Dobierać rodzaj parametrów do API

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Deklaracja | `int dodaj(int a, int b)` | Typ zwracany **przed** nazwą, typ parametru przed nazwą parametru |
| Brak typu zwracanego | wynik ma typ `dynamic` | Nie `void` i nie typ wywnioskowany — zawsze pisz typ zwracany |
| Przekazanie argumentu | kopiowana jest referencja do obiektu | Nie ma `&` ani `*`; zmiana listy w funkcji jest widoczna u wywołującego |
| Opcje funkcji | `{nazwane}`, `[opcjonalne]`, `= domyślna`, `required` | Zastępują obiekty konfiguracyjne i „magiczne” zera |
| Zmienna liczba argumentów | brak funkcji wariadycznych | Przekaż `List<T>` |
| Kilka wyników | rekord `(int, int)` | Błędy sygnalizuje się wyjątkami (moduł 4.1), nie drugim wynikiem |
| Przeciążanie | brak | Różne nazwy albo parametry opcjonalne |

Największe pułapki:

- **Funkcja bez typu zwracanego** kompiluje się, ale jej wynik ma typ `dynamic` — znika kontrola typów.
- **Przekazanie listy lub obiektu nie robi kopii.** Funkcja, która zmienia przekazaną listę, zmienia listę wywołującego.
- Parametr opcjonalny bez wartości domyślnej ma wartość `null` — nie ma „wartości zerowej” typu.

---

## Deklaracja funkcji

Funkcja najwyższego poziomu (top-level) ma składnię z rodziny C: najpierw typ, potem nazwa. Dotyczy to zarówno typu zwracanego, jak i parametrów. Funkcja, która nic nie zwraca, ma typ `void`.

```dart
// Typ zwracany przed nazwą funkcji, typ parametru przed jego nazwą
int dodaj(int a, int b) {
  return a + b;
}

// void — funkcja wykonywana dla efektu ubocznego
void wyswietlSeparator(int szerokosc) {
  print('-' * szerokosc);
}

void main() {
  print(dodaj(3, 5));
  wyswietlSeparator(10);
}
// Oczekiwane wyjście:
// 8
// ----------
```

Funkcje mogą być zadeklarowane w dowolnej kolejności w pliku i nie potrzebują deklaracji zapowiadających. Program zaczyna się od funkcji `main`.

### Pułapka: pominięty typ zwracany

Pominięcie typu zwracanego **nie** oznacza `void` i nie oznacza, że typ zostanie wywnioskowany z ciała funkcji. Deklaracja bez typu dostaje typ zwracany `dynamic`, czyli „cokolwiek, nie sprawdzaj”.

```dart
// Celowo bez typu zwracanego — analizator zgłasza lint strict_top_level_inference
pomnoz(int x, int y) {
  return x * y;
}

void main() {
  print(pomnoz(4, 7));
  print(pomnoz.runtimeType); // typ funkcji widoczny w czasie wykonania
}
// Oczekiwane wyjście:
// 28
// (int, int) => dynamic
```

Skoro wynik ma typ `dynamic`, kompilator nie sprawdzi, co z nim robisz: `pomnoz(4, 7).toUpperCase()` skompiluje się i dopiero w czasie wykonania rzuci `NoSuchMethodError`. Wniosek: **zawsze pisz typ zwracany** funkcji. Projekt utworzony przez `dart create` ma włączony lint `strict_top_level_inference`, który przypomni ci o tym.

Wnioskowanie typu zwracanego działa tylko dla funkcji anonimowych (moduł 3.2) — tam typ wynika z wyrażenia.

### Składnia strzałkowa `=>`

Jeżeli ciało funkcji to jedno wyrażenie, można zapisać je po strzałce. `=> wyrazenie` znaczy dokładnie `{ return wyrazenie; }`.

```dart
int kwadrat(int n) => n * n;

bool jestParzysta(int liczba) => liczba.isEven;

// Strzałka z void: wyrażenie jest wykonywane, wynik odrzucany
void przywitaj(String imie) => print('Witaj, $imie!');

// Warunek też jest wyrażeniem, więc mieści się po strzałce
int wiekszy(int a, int b) => a > b ? a : b;

void main() {
  print(kwadrat(5));
  print(jestParzysta(7));
  przywitaj('Dart');
  print(wiekszy(3, 9));
}
// Oczekiwane wyjście:
// 25
// false
// Witaj, Dart!
// 9
```

Po strzałce może stać tylko wyrażenie, nie instrukcja — `=> if (...) ...` się nie skompiluje. Wtedy użyj zwykłego ciała w klamrach.

---

## Co się dzieje z argumentem?

Dart nie rozróżnia przekazywania „przez wartość” i „przez wskaźnik” — nie ma wskaźników ani operatora `&`. **Każda wartość jest obiektem, a do funkcji przekazuje się referencję do obiektu — sama referencja jest kopiowana** (ang. *pass reference by value*). Wynikają z tego dwie reguły:

1. Jeśli funkcja **zmieni obiekt** (np. doda element do listy), wywołujący zobaczy zmianę — obiekt jest wspólny.
2. Jeśli funkcja **przypisze parametrowi nowy obiekt**, wywołujący tego nie zobaczy — zmieniła się tylko jej lokalna kopia referencji.

```dart
void modyfikuj(List<int> lista, int liczba, String tekst) {
  lista.add(99); // zmiana obiektu — widoczna na zewnątrz
  lista = [0]; // nowa referencja w zmiennej lokalnej — niewidoczna na zewnątrz
  liczba = 5; // int jest niezmienny; zmieniamy tylko zmienną lokalną
  tekst += '!'; // String też jest niezmienny
}

void main() {
  var lista = [1, 2];
  var liczba = 1;
  var tekst = 'hej';
  modyfikuj(lista, liczba, tekst);
  print(lista);
  print(liczba);
  print(tekst);
}
// Oczekiwane wyjście:
// [1, 2, 99]
// 1
// hej
```

Liczby, napisy i wartości logiczne są niezmienne (immutable), więc dla nich różnica między „kopią” a „referencją” nie ma znaczenia — nie da się ich zmienić w miejscu. Ma ona znaczenie dla list, map, zbiorów i obiektów klas (moduł 5.1).

> **Pułapka:** jeśli przywykłeś do struktur kopiowanych przy przekazaniu do funkcji, pamiętaj, że w Dart takich nie ma — każdy obiekt zachowuje się tak, jakbyś zawsze przekazywał wskaźnik do niego. Jeśli funkcja ma pracować na kopii, zrób ją jawnie: `List.of(lista)` albo `[...lista]`. Najczęściej jednak lepiej nie zmieniać argumentów, tylko zwrócić nowy wynik.

Skoro nie ma `&`, funkcja nie może „zwrócić wyniku przez parametr” (parametr wyjściowy wskazujący na zmienną wywołującego). Zamiast tego zwraca wartość — a gdy wartości ma być kilka, zwraca rekord (niżej).

---

## Parametry nazwane `{}`

W językach bez parametrów nazwanych i domyślnych funkcja z wieloma opcjami przyjmuje zwykle osobny obiekt konfiguracyjny, a „nie podano” udaje się wartością specjalną — zerem albo pustym napisem. Wtedy port równy 0 nie da się odróżnić od „portu nie podano”.

W Dart tę rolę pełnią **parametry nazwane** — zapisane w klamrach `{}` na końcu listy parametrów. Przy wywołaniu podajesz nazwę i wartość (`port: 3000`), w dowolnej kolejności. Wartość domyślną wpisujesz w deklaracji, więc nie musisz udawać, że zero oznacza „nie podano”.

```dart
String konfiguruj({
  String host = 'localhost',
  int port = 8080,
  bool ssl = false,
}) {
  final protokol = ssl ? 'https' : 'http';
  return '$protokol://$host:$port';
}

void main() {
  print(konfiguruj()); // wszystkie domyślne
  print(konfiguruj(port: 3000)); // tylko port
  print(konfiguruj(ssl: true, host: '0.0.0.0')); // dowolna kolejność
}
// Oczekiwane wyjście:
// http://localhost:8080
// http://localhost:3000
// https://0.0.0.0:8080
```

Parametr nazwany jest domyślnie **opcjonalny**. Dlatego musi mieć wartość domyślną albo typ nullable — inaczej nie byłoby wiadomo, jaką wartość ma, gdy go pominięto. Typ nullable pozwala odróżnić „nie podano” (`null`) od zera.

```dart
String budujUrl(String baza, {String? sciezka, int? strona}) {
  var url = baza;
  if (sciezka != null) url += '/$sciezka';
  if (strona != null) url += '?page=$strona'; // strona: 0 to poprawna wartość
  return url;
}

void main() {
  print(budujUrl('https://api.example.com'));
  print(budujUrl('https://api.example.com', sciezka: 'users'));
  print(budujUrl('https://api.example.com', sciezka: 'users', strona: 0));
}
// Oczekiwane wyjście:
// https://api.example.com
// https://api.example.com/users
// https://api.example.com/users?page=0
```

Argumenty nazwane możesz zapisać w dowolnym miejscu listy argumentów, także przed pozycyjnymi: `budujUrl(sciezka: 'x', 'https://...')` jest poprawne. Formatter i konwencje zalecają jednak pozycyjne na początku.

### `required` — parametr nazwany obowiązkowy

Czasem parametr jest konieczny, ale nazwa przy wywołaniu poprawia czytelność. Wtedy oznaczasz go słowem `required`. Brak takiego argumentu to błąd kompilacji.

```dart
// ❌ BŁĄD KOMPILACJI — brak argumentu required
void zapisz({required String sciezka, bool nadpisz = false}) {}

void main() {
  zapisz(nadpisz: true);
  // The named parameter 'sciezka' is required, but there's no corresponding argument.
}
```

```dart
// ✅ POPRAWNIE
String zapisz({required String sciezka, bool nadpisz = false}) =>
    'zapis do $sciezka (nadpisz: $nadpisz)';

void main() {
  print(zapisz(sciezka: 'dane.txt'));
  print(zapisz(nadpisz: true, sciezka: 'dane.txt'));
}
// Oczekiwane wyjście:
// zapis do dane.txt (nadpisz: false)
// zapis do dane.txt (nadpisz: true)
```

> **We Flutterze:** konstruktory widżetów to niemal wyłącznie parametry nazwane, często `required` (`Text('...', style: ...)`, `ElevatedButton(onPressed: ..., child: ...)`). Ten moduł to codzienna składnia Fluttera.

---

## Opcjonalne parametry pozycyjne `[]`

Drugi rodzaj parametrów opcjonalnych to parametry pozycyjne w nawiasach kwadratowych `[]`, również na końcu listy. Podajesz je bez nazw, w ustalonej kolejności, i możesz pominąć tylko te z końca.

```dart
String powtorz(String tekst, [int razy = 1, String separator = ' ']) =>
    List.filled(razy, tekst).join(separator);

String pelneImie(String imie, [String? nazwisko]) =>
    nazwisko == null ? imie : '$imie $nazwisko';

void main() {
  print(powtorz('ha'));
  print(powtorz('ha', 3));
  print(powtorz('ha', 3, '-'));
  print(pelneImie('Anna'));
  print(pelneImie('Anna', 'Nowak'));
}
// Oczekiwane wyjście:
// ha
// ha ha ha
// ha-ha-ha
// Anna
// Anna Nowak
```

Opcjonalnych pozycyjnych używaj oszczędnie: przy wywołaniu `powtorz('ha', 3, '-')` nie widać, co znaczy `3`. Sprawdzają się dla jednego, oczywistego parametru (jak `separator` w `join([separator])`).

### Reguła: albo `[]`, albo `{}`

Jedna funkcja może mieć parametry opcjonalne pozycyjne **albo** nazwane — nie oba rodzaje naraz.

```dart
// ❌ BŁĄD KOMPILACJI — [] i {} w jednej funkcji
void loguj(String wiadomosc, [int poziom = 0], {bool znacznik = false}) {}
// Expected to find ')'.

void main() {}
```

Poprawka: zamień opcjonalne pozycyjne na nazwane (`{int poziom = 0, bool znacznik = false}`).

---

## Wartości domyślne muszą być stałymi

Wartość domyślna jest obliczana w czasie kompilacji, więc musi być stałą (`const`): literałem liczby lub napisu, `null`, stałą listą `const [...]` itp. Zwykły literał `[]` tworzy nową, zmienną listę przy każdym wykonaniu, więc nie jest stały.

```dart
// ❌ BŁĄD KOMPILACJI — niestała wartość domyślna
void loguj(String wiadomosc, {List<String> tagi = []}) {}
// The default value of an optional parameter must be constant.

void main() {}
```

```dart
// ✅ POPRAWNIE — const [] jest stałą (niemodyfikowalną) listą
String loguj(
  String wiadomosc, {
  String poziom = 'INFO',
  List<String> tagi = const [],
}) {
  final etykiety = tagi.isEmpty ? '' : ' $tagi';
  return '[$poziom] $wiadomosc$etykiety';
}

void main() {
  print(loguj('Start aplikacji'));
  print(
    loguj('Połączenie nieudane', poziom: 'ERROR', tagi: ['siec', 'krytyczne']),
  );
}
// Oczekiwane wyjście:
// [INFO] Start aplikacji
// [ERROR] Połączenie nieudane [siec, krytyczne]
```

Gdy wartość domyślna nie może być stałą — bo zależy od innych argumentów albo od stanu programu — przyjmij parametr nullable i oblicz wartość w ciele funkcji operatorem `??`:

```dart
// Domyślna długość zależy od innego argumentu, więc nie może być const
String skroc(String tekst, {int? maks, String sufiks = '...'}) {
  final limit = maks ?? tekst.length ~/ 2; // obliczona wartość domyślna
  if (tekst.length <= limit) return tekst;
  return '${tekst.substring(0, limit)}$sufiks';
}

void main() {
  print(skroc('Programowanie w Dart'));
  print(skroc('Programowanie w Dart', maks: 5));
  print(skroc('Dart', maks: 10));
}
// Oczekiwane wyjście:
// Programowa...
// Progr...
// Dart
```

---

## Brak przeciążania i brak funkcji wariadycznych

W Dart nie ma przeciążania funkcji: dwie funkcje o tej samej nazwie w jednym zasięgu to błąd.

```dart
// ❌ BŁĄD KOMPILACJI — dwie funkcje o tej samej nazwie
int dlugosc(String s) => s.length;
int dlugosc(List<int> l) => l.length;
// The name 'dlugosc' is already defined.

void main() {}
```

Rozwiązania: różne nazwy (`int.parse` i `int.tryParse`) albo parametry opcjonalne i nazwane. Wiele „wariantów” funkcji to w Dart jedna funkcja z kilkoma parametrami nazwanymi.

Nie ma też funkcji wariadycznych (przyjmujących dowolną liczbę argumentów). Funkcja przyjmuje listę, a wywołujący tworzy ją literałem:

```dart
int suma(List<int> liczby) {
  var wynik = 0;
  for (final n in liczby) {
    wynik += n;
  }
  return wynik;
}

void main() {
  print(suma([1, 2, 3]));
  print(suma([]));
}
// Oczekiwane wyjście:
// 6
// 0
```

---

## Kilka wartości zwracanych: rekordy (zapowiedź)

Funkcja w Dart zwraca jedną wartość, ale może to być **rekord** (record) — anonimowa, niezmienna krotka. Typ rekordu zapisujesz w nawiasach, a wynik rozpakowujesz deklaracją `var (a, b) = ...` — efekt jest taki, jakby funkcja zwracała kilka wartości.

```dart
// Rekord z dwoma polami pozycyjnymi
(int, int) dzielZReszta(int a, int b) => (a ~/ b, a % b);

// Rekord z polami nazwanymi — czytelniejszy przy wielu wartościach
({int min, int max}) zakres(List<int> liczby) {
  var min = liczby.first, max = liczby.first;
  for (final n in liczby) {
    if (n < min) min = n;
    if (n > max) max = n;
  }
  return (min: min, max: max);
}

void main() {
  var (iloraz, reszta) = dzielZReszta(17, 5); // destrukturyzacja
  print('$iloraz r. $reszta');

  final z = zakres([4, 9, 1, 7]);
  print('min=${z.min}, max=${z.max}'); // dostęp po nazwie pola
}
// Oczekiwane wyjście:
// 3 r. 2
// min=1, max=9
```

Na tym etapie wystarczy ta składnia; pełne omówienie rekordów i wzorców jest w module 7.1.

Zwróć uwagę na to, czego tu **nie ma**: idiomu `(wynik, err)`. Dart sygnalizuje błędy wyjątkami (moduł 4.1), a „brak wyniku” — typem nullable, np. `int.tryParse('x')` zwraca `null`. Nie pisz `(int, String?) parsuj(...)` z błędem w drugim polu tylko z przyzwyczajenia do zwracania błędu jako drugiej wartości.

---

## Punkt wejścia: `main`

`main` może nie przyjmować parametrów albo przyjąć `List<String>` z argumentami wiersza poleceń. Lista **nie zawiera** nazwy programu — pierwszy element to pierwszy argument.

```dart
void main(List<String> args) {
  // dart run program.dart a b → args == [a, b]
  print('Liczba argumentów: ${args.length}');
}
// Oczekiwane wyjście:
// Liczba argumentów: 0
```

---

## Jak wybrać rodzaj parametrów

| Sytuacja | Wybór | Przykład |
|----------|-------|----------|
| 1–2 parametry o oczywistym znaczeniu i kolejności | pozycyjne | `pole(szerokosc, wysokosc)` |
| flagi `bool`, liczby „magiczne” | nazwane | `formatuj(tekst, wielkie: true)` |
| wiele ustawień z rozsądnymi wartościami domyślnymi | nazwane z domyślnymi | `konfiguruj(port: 3000)` |
| parametr konieczny, ale niejasny bez nazwy | `required` nazwany | `przelew(kwota: 100, naKonto: id)` |
| jeden oczywisty dodatek na końcu | opcjonalny pozycyjny | `join([separator])` |

Różnicę najlepiej widać w miejscu wywołania:

```dart
// Pozycyjne: co znaczą 5 i true?
String formatV1(String tekst, int maks, bool wielkie) {
  final wynik = tekst.length > maks ? '${tekst.substring(0, maks)}...' : tekst;
  return wielkie ? wynik.toUpperCase() : wynik;
}

// Nazwane: wywołanie samo się dokumentuje
String formatV2(String tekst, {int maks = 100, bool wielkie = false}) {
  final wynik = tekst.length > maks ? '${tekst.substring(0, maks)}...' : tekst;
  return wielkie ? wynik.toUpperCase() : wynik;
}

void main() {
  print(formatV1('Hello World', 5, true));
  print(formatV2('Hello World', maks: 5, wielkie: true));
}
// Oczekiwane wyjście:
// HELLO...
// HELLO...
```

---

## Podsumowanie

1. Typ zwracany i typy parametrów piszesz **przed** nazwą. Pominięty typ zwracany to `dynamic`, a nie `void` ani typ wywnioskowany — zawsze go podawaj.
2. `=> wyrazenie` to skrót od `{ return wyrazenie; }` dla funkcji z jednym wyrażeniem.
3. Argumenty to referencje przekazywane przez wartość: zmiana obiektu jest widoczna u wywołującego, przypisanie parametrowi nowej wartości — nie. Nie ma `&` ani `*`.
4. Parametry nazwane `{}` są opcjonalne (z wartością domyślną albo nullable), chyba że oznaczysz je `required`. Zastępują obiekty konfiguracyjne i „magiczne” wartości oznaczające „nie podano”.
5. Opcjonalne pozycyjne `[]` stosuj oszczędnie. Jedna funkcja nie może mieć jednocześnie `[]` i `{}`.
6. Wartość domyślna musi być stałą (`const []`, a nie `[]`); wartość obliczaną uzyskasz przez parametr nullable i `??`.
7. Brak przeciążania i brak funkcji wariadycznych — używaj różnych nazw, parametrów opcjonalnych i list.
8. Kilka wyników zwracasz rekordem `(a, b)` i rozpakowujesz przez `var (x, y) = ...`; błędy sygnalizuje się wyjątkami, nie drugim wynikiem.

---

## Ćwiczenia

### Ćwiczenie 1: Kto zobaczy zmianę? (przewidź wynik)

Co wypisze program?

```dart
void wyczysc(List<String> lista) {
  lista = [];
}

void dopisz(List<String> lista) {
  lista.add('nowy');
}

List<String> zKopia(List<String> lista) {
  final kopia = [...lista];
  kopia.add('kopia');
  return kopia;
}

void main() {
  final dane = ['a'];
  wyczysc(dane);
  dopisz(dane);
  final inna = zKopia(dane);
  print(dane);
  print(inna);
}
// Oczekiwane wyjście:
// [a, nowy]
// [a, nowy, kopia]
```

<details><summary>Odpowiedź</summary>

`wyczysc` przypisuje parametrowi nową listę — to zmienia tylko lokalną kopię referencji, więc `dane` się nie zmienia. `dopisz` zmienia sam obiekt listy, który jest wspólny, więc `dane` to teraz `[a, nowy]`. `zKopia` tworzy nową listę `[...lista]` i dopisuje do niej, więc oryginał zostaje nietknięty. To, że `dane` jest `final`, nie przeszkadza w `add`: `final` blokuje przypisanie zmiennej, a nie modyfikację obiektu.

</details>

### Ćwiczenie 2: Dwa błędy z nawyku (znajdź błąd)

Programista przeniósł z innych języków nawyk „lista pusta jako wartość domyślna” i chciał mieć jednocześnie opcjonalny poziom i nazwaną flagę. Kod się nie kompiluje. Znajdź oba błędy i popraw je tak, by wywołania w `main` działały.

```dart
// ❌ BŁĄD KOMPILACJI — znajdź dwa błędy (komunikaty analizatora w odpowiedzi)
String raport(String tytul, [int poziom = 1], {List<String> pozycje = []}) {
  return '${'#' * poziom} $tytul: ${pozycje.join(', ')}';
}

void main() {
  print(raport('Zakupy', pozycje: ['mleko', 'chleb']));
  print(raport('Pusty', poziom: 2));
}
```

<details><summary>Odpowiedź</summary>

1. Funkcja ma jednocześnie `[]` i `{}` — to niedozwolone (`Expected to find ')'.`). Wywołanie `poziom: 2` i tak wymaga, by `poziom` był nazwany.
2. `[]` nie jest stałą, więc nie może być wartością domyślną — trzeba `const []` (`The default value of an optional parameter must be constant.`). Ten komunikat zobaczysz dopiero po poprawieniu pierwszego błędu — błąd składni sprawia, że analizator gubi resztę listy parametrów i zgłasza zamiast tego mylące `Undefined name 'pozycje'`.

```dart
String raport(String tytul, {int poziom = 1, List<String> pozycje = const []}) {
  return '${'#' * poziom} $tytul: ${pozycje.join(', ')}';
}

void main() {
  print(raport('Zakupy', pozycje: ['mleko', 'chleb']));
  print(raport('Pusty', poziom: 2));
}
// Oczekiwane wyjście:
// # Zakupy: mleko, chleb
// ## Pusty:
```

</details>

### Ćwiczenie 3: Magiczne zera (przepisz idiomatycznie)

Poniższa funkcja działa, ale „nie podano” udaje zerem: `timeout` równe 0 oznacza „bez limitu”, a `retries` równe 0 — „użyj domyślnych 3”. Do tego wywołanie `opisz('https://example.com', 0, 0)` nic nie mówi bez zaglądania do deklaracji.

```dart
// timeout: 0 = bez limitu; retries: 0 = domyślnie 3
String opisz(String url, int timeout, int retries) {
  var proby = retries;
  if (proby == 0) {
    proby = 3;
  }
  var limit = 'bez limitu';
  if (timeout > 0) {
    limit = '${timeout}s';
  }
  return '$url, limit: $limit, próby: $proby';
}

void main() {
  print(opisz('https://example.com', 0, 0));
  print(opisz('https://example.com', 30, 3));
}
// Oczekiwane wyjście:
// https://example.com, limit: bez limitu, próby: 3
// https://example.com, limit: 30s, próby: 3
```

Przepisz ją idiomatycznie, z parametrami nazwanymi. Nie udawaj „nie podano” zerem — i spraw, żeby dało się zażądać naprawdę zera prób.

<details><summary>Odpowiedź</summary>

`url` jest konieczny, więc staje się parametrem `required` (albo pozycyjnym). „Brak limitu” to `null`, a nie zero, więc `timeout` jest nullable. `retries` ma prawdziwą wartość domyślną — dzięki temu `retries: 0` znaczy teraz naprawdę zero prób, czego wersja z „magicznym” zerem nie potrafi wyrazić.

```dart
String opisz({required String url, int? timeout, int retries = 3}) {
  final limit = timeout == null ? 'bez limitu' : '${timeout}s';
  return '$url, limit: $limit, próby: $retries';
}

void main() {
  print(opisz(url: 'https://example.com'));
  print(opisz(url: 'https://example.com', timeout: 30, retries: 0));
}
// Oczekiwane wyjście:
// https://example.com, limit: bez limitu, próby: 3
// https://example.com, limit: 30s, próby: 0
```

</details>

### Ćwiczenie 4: Statystyki (zadanie)

Napisz funkcję `statystyki`, która dla niepustej listy liczb całkowitych zwraca rekord z polami nazwanymi `min`, `max` i `srednia` (`double`). Funkcja ma parametr nazwany `pomin` (lista wartości do zignorowania, domyślnie pusta) oraz `miejsca` (liczba miejsc po przecinku, na jaką zaokrąglić średnią, domyślnie 2). W `main` rozpakuj wynik i wypisz go.

| Wejście | Oczekiwane wyjście |
|---------|-------------------|
| `[4, 8, 15, 16, 23, 42]` | `min=4 max=42 srednia=18.0` |
| `[4, 8, 15, 16, 23, 42]`, `pomin: [42]`, `miejsca: 1` | `min=4 max=23 srednia=13.2` |

Wskazówki:

1. Domyślna pusta lista musi być stała.
2. Zaokrąglanie: `double.parse(x.toStringAsFixed(miejsca))`.
3. Rekord z polami nazwanymi rozpakujesz wzorcem `var (:min, :max, :srednia) = ...` — dwukropek oznacza „zmienna o tej samej nazwie co pole”.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
({int min, int max, double srednia}) statystyki(
  List<int> liczby, {
  List<int> pomin = const [],
  int miejsca = 2,
}) {
  final dane = [
    for (final n in liczby)
      if (!pomin.contains(n)) n,
  ];
  var min = dane.first, max = dane.first, suma = 0;
  for (final n in dane) {
    if (n < min) min = n;
    if (n > max) max = n;
    suma += n;
  }
  final srednia = double.parse((suma / dane.length).toStringAsFixed(miejsca));
  return (min: min, max: max, srednia: srednia);
}

void main() {
  final liczby = [4, 8, 15, 16, 23, 42];

  var (:min, :max, :srednia) = statystyki(liczby);
  print('min=$min max=$max srednia=$srednia');

  final s = statystyki(liczby, pomin: [42], miejsca: 1);
  print('min=${s.min} max=${s.max} srednia=${s.srednia}');
}
// Oczekiwane wyjście:
// min=4 max=42 srednia=18.0
// min=4 max=23 srednia=13.2
```

</details>

---

**Następny moduł:** [Funkcje anonimowe, typy funkcyjne i typedef](02-lambdas-typedef.md)
