---
id: "1.3"
title: "Null safety"
difficulty: "beginner"
section: "01-basics"
prerequisites:
  - "Zmienne i typy danych"
  - "Operatory"
---

# 1.3 Null safety

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Zmienne i typy danych](01-variables-types.md), [Operatory](02-operators.md)
- **Cele nauki:**
  1. Rozumieć, czym typ `T?` różni się od `T` i dlaczego kompilator nie pozwala użyć `T?` tam, gdzie potrzebne jest `T`
  2. Wyrażać brak wyniku typem `T?` zamiast wartości specjalnych, flag „czy się udało” czy osobnych kodów błędu
  3. Stosować promocję typów oraz operatory `?.`, `?[]`, `??`, `??=`, `!` — i wiedzieć, kiedy `!` jest błędem projektowym
  4. Używać `late` świadomie, wiedząc, że przenosi sprawdzenie do czasu działania

---

## W pigułce

W wielu językach `null` może się pojawić w niemal każdej referencji, a kompilator nie pomaga — o odwołaniu do `null` dowiadujesz się z awarii w czasie działania. W Dart jest odwrotnie: **żaden typ nie dopuszcza `null`, dopóki tego jawnie nie zadeklarujesz** znakiem `?`.

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Wartość, której może nie być | `Uzytkownik? u` | `?` w typie = „może być null”; bez `?` null jest niemożliwy |
| Opcjonalna liczba | `int?` | Bez wskaźnika i bez wartości „magicznych” w rodzaju `-1` |
| Odczyt z mapy | `final v = m[k];` (typ `V?`) | Brak klucza → `null` |
| Parsowanie | `int.tryParse(s)` → `int?` | Gdy jedyny błąd to „nie ma wyniku” |
| Użycie po sprawdzeniu | `if (u != null) { u.imie }` | Po sprawdzeniu kompilator „wie”, że to nie null |
| Użycie bez sprawdzenia | `u.imie` dla `Uzytkownik?` | **Błąd kompilacji**, a nie awaria w czasie działania |
| Pusta kolekcja | `List<int>?` | `null` **nie** jest pustą listą — wolimy pustą listę zamiast null |

Najważniejsze: `null` w Dart nie jest „wartością zerową” typu. To osobna wartość, którą typ musi jawnie dopuścić. Dzięki temu w zmiennej typu `String` **na pewno** jest napis — ta gwarancja jest *sound* (solidna): kompilator nie dopuści, by `null` trafił tam po cichu.

---

## Typy nullable i non-nullable

Każdy typ `T` ma wersję nullable `T?`. Wartość `T` można przypisać do `T?`, ale nie odwrotnie:

```dart
// ❌ BŁĄD KOMPILACJI — przypisanie String? do String
String? znajdzPseudonim(String imie) => imie == 'Anna' ? 'Ania' : null;

void main() {
  String pseudonim = znajdzPseudonim('Jan');
  // error: A value of type 'String?' can't be assigned to a variable of type 'String'.
  print(pseudonim);
}
```

Zmienna nullable bez wartości początkowej ma wartość `null` — to jedyna „wartość domyślna” w Dart:

```dart
void main() {
  int? numerMieszkania; // null — typ to dopuszcza
  String nazwa = 'Dom'; // non-nullable: musi mieć wartość
  print('$nazwa, mieszkanie: $numerMieszkania');
}
// Oczekiwane wyjście:
// Dom, mieszkanie: null
```

Na szczycie hierarchii typów stoi `Object?` (wszystko, łącznie z `null`), pod nim `Object` (wszystko oprócz `null`). Typ `Null` ma jedną wartość, `null`, a `T?` to w praktyce „`T` albo `Null`”.

---

## Skąd w programie biorą się wartości null

W poprawnym kodzie Darta `null` nie pojawia się przypadkiem — przychodzi z API, które **mówi w typie**, że wyniku może nie być. Najczęstsze źródła:

```dart
void main() {
  var ceny = {'chleb': 5, 'mleko': 4};
  int? cenaSera = ceny['ser']; // brak klucza → null
  int? liczba = int.tryParse('12x'); // zły format → null (zamiast wyjątku)
  int? pierwszaParzysta = [1, 3, 5].where((x) => x.isEven).firstOrNull;

  print('$cenaSera $liczba $pierwszaParzysta');
}
// Oczekiwane wyjście:
// null null null
```

(`(x) => x.isEven` to funkcja anonimowa — szczegóły w [3.2](../03-functions/02-lambdas-typedef.md).)

Jak wybierać między `T?` a innymi sposobami sygnalizowania braku wyniku:

- **Odczyt z mapy** zwraca `V?` — nie potrzebujesz osobnej flagi „czy klucz istnieje”. Uwaga na mapę, której wartości same mogą być null (`Map<String, int?>`): wtedy `m['k'] == null` nie odróżnia braku klucza od klucza z wartością `null` — użyj `m.containsKey('k')`.
- **Wynik albo błąd**: typu `T?` używaj tylko wtedy, gdy porażka ma jeden oczywisty powód („nie znaleziono”, „nie da się sparsować”). Gdy powodów jest wiele i wywołujący powinien je rozróżnić, Dart używa wyjątków ([4.1](../04-errors/01-exceptions.md)).
- **Pusta kolekcja to nie null**: `null` nie ma metod listy i nie zachowuje się jak pusta lista. Jeśli „brak elementów” to zwykły stan, zwracaj pustą listę, a nie `List<T>?`.

> **Uwaga o przykładach.** Gdy napiszesz `String? x = 'tekst';`, analiza przepływu (flow analysis) od razu wie, że `x` nie jest null, i traktuje go jak `String`. Wtedy operatory `?.`, `??` czy `!` są zbędne, a analizator pokaże ostrzeżenia. Dlatego w przykładach wartości nullable pochodzą z funkcji, parametrów, odczytu mapy czy `int.tryParse` — tak jak w prawdziwych programach.

---

## Promocja typów: sprawdź raz, używaj dalej

Po sprawdzeniu `x != null` kompilator **promuje** zmienną lokalną do typu non-nullable — do końca bloku, w którym to sprawdzenie obowiązuje. To samo działa ze sprawdzeniem `is` ([1.2](02-operators.md)).

```dart
// ❌ BŁĄD KOMPILACJI — użycie wartości nullable bez sprawdzenia
int dlugoscNazwy(String? nazwa) {
  return nazwa.length;
  // error: The property 'length' can't be unconditionally accessed because the receiver can be 'null'.
}

void main() {
  print(dlugoscNazwy('Dart'));
}
```

```dart
// ✅ POPRAWNIE — sprawdzenie promuje String? do String
int dlugoscNazwy(String? nazwa) {
  if (nazwa == null) {
    return 0; // wczesny powrót
  }
  return nazwa.length; // tu nazwa jest typu String
}

void main() {
  print(dlugoscNazwy('Dart'));
  print(dlugoscNazwy(null));
}
// Oczekiwane wyjście:
// 4
// 0
```

Styl „wczesnego powrotu” (najpierw obsłuż przypadek brzegowy i wyjdź, potem główna logika) świetnie współpracuje z promocją.

Promocja działa dla **zmiennych lokalnych i parametrów**. Nie działa dla pól klas, które da się zmienić (ich wartość mogłaby się zmienić między sprawdzeniem a użyciem) — wyjątkiem są prywatne pola `final`. Typowe obejście: skopiuj pole do zmiennej lokalnej i sprawdzaj ją. Szczegóły zobaczysz przy klasach ([5.1](../05-oop/01-classes-constructors.md)); zwięzłą alternatywą jest wzorzec `if (pole case final wartosc?)` z modułu [7.1](../07-records-patterns/01-records-patterns.md).

---

## Operatory null-aware

### `?.` i `?[]` — dostęp warunkowy

`a?.b` zwraca `null`, jeśli `a` jest null; w przeciwnym razie `a.b`. Analogicznie `lista?[0]` i `mapa?['klucz']`.

Ważna własność: **skracanie łańcucha** (null-shorting). Jeśli `a` jest null w `a?.b.c.d()`, cała reszta łańcucha jest pomijana. Nie trzeba pisać `?.` przy każdym kroku — tylko tam, gdzie wartość *sama* może być null.

```dart
List<String>? wczytajTagi(bool sukces) => sukces ? ['dart', 'flutter'] : null;

void main() {
  var tagi = wczytajTagi(true);
  print(tagi?.first.toUpperCase()); // .toUpperCase() bez ?. — first nie jest null

  tagi = wczytajTagi(false);
  print(tagi?.first.toUpperCase()); // cały łańcuch pominięty
  print(tagi?[0]); // indeks warunkowy
}
// Oczekiwane wyjście:
// DART
// null
// null
```

### `??` — wartość domyślna

`a ?? b` daje `a`, chyba że `a` jest null — wtedy `b`. Prawa strona jest obliczana tylko w razie potrzeby. Połączenie `?.` z `??` to najczęstszy idiom:

```dart
Map<String, String> ustawienia = {'host': 'localhost'};

void main() {
  var host = ustawienia['host'] ?? '0.0.0.0';
  var port = int.tryParse(ustawienia['port'] ?? '') ?? 8080;
  var dlugoscNazwy = ustawienia['nazwa']?.length ?? 0;
  print('$host:$port, $dlugoscNazwy');
}
// Oczekiwane wyjście:
// localhost:8080, 0
```

Bez tych operatorów każda linia byłaby osobną instrukcją `if`. Pamiętaj o niskim priorytecie `??` (pułapka z [1.2](02-operators.md)): przy arytmetyce stawiaj nawiasy, `(a ?? 0) + 1`.

### `??=` — przypisz, jeśli null

```dart
String? wczytajNazwe() => null; // udaje brak danych

void main() {
  var nazwa = wczytajNazwe();
  nazwa ??= 'bez nazwy'; // przypisuje, bo nazwa jest null
  print(nazwa);
}
// Oczekiwane wyjście:
// bez nazwy
```

### Elementy null-aware w kolekcjach

W literałach kolekcji `?element` dodaje element tylko wtedy, gdy nie jest null (Dart 3.8), a `...?lista` rozwija listę, która może być null. Szczegóły w [1.5](05-collections.md#kolekcje-budowane-warunkowo-if-for-spread):

```dart
List<String> argumenty(String? plik, List<String>? flagi) => [
  'run',
  ?plik,
  ...?flagi,
];

void main() {
  print(argumenty('main.dart', ['-v']));
  print(argumenty(null, null));
}
// Oczekiwane wyjście:
// [run, main.dart, -v]
// [run]
```

### `!` — „wiem, że to nie jest null”

`wyrazenie!` zamienia `T?` w `T`. Jeśli wartość jednak jest null, program rzuca w czasie działania błąd z komunikatem `Null check operator used on a null value` — to odpowiednik dereferencji pustego wskaźnika, tyle że z czytelnym komunikatem.

```dart
void main() {
  var ceny = {'chleb': 5};
  // Klucz wstawiliśmy linijkę wyżej — mamy pewność, że istnieje
  int cena = ceny['chleb']!;
  print(cena);
}
// Oczekiwane wyjście:
// 5
```

Kiedy `!` jest w porządku? Gdy wiesz coś, czego kompilator nie jest w stanie wywnioskować, i ta wiedza wynika z kodu obok — jak wyżej. Kiedy nie? Gdy używasz go, żeby „uciszyć” kompilator przy danych z zewnątrz. Wtedy zamiast błędu kompilacji dostaniesz awarię u użytkownika.

> **Pułapka:** błędu rzuconego przez `!` (to `TypeError`, podklasa `Error`) **nie łapie się** w `try`/`catch`. W Dart `Error` oznacza błąd programisty, a `Exception` — przewidywalną porażkę, którą wywołujący może obsłużyć. Zamiast łapać błąd `!`, popraw kod: sprawdź null, podaj wartość domyślną przez `??` albo zmień typ na non-nullable. Więcej w [4.1](../04-errors/01-exceptions.md).

---

## `late` w kontekście null safety

`late` pozwala zadeklarować zmienną non-nullable bez wartości, obiecując przypisanie przed odczytem ([1.1](01-variables-types.md#late--inicjalizacja-odłożona-w-czasie)). Z perspektywy null safety to **wyłom**: zamiast sprawdzenia w czasie kompilacji dostajesz sprawdzenie w czasie działania. Odczyt nieprzypisanej zmiennej `late` rzuca `LateInitializationError` — również `Error`, czyli błąd programisty.

Kiedy więc `late`, a kiedy `T?`?

- **`late`** — gdy wartość *zawsze* będzie przypisana przed użyciem, tylko kompilator nie potrafi tego udowodnić (typowo: pole klasy ustawiane w metodzie inicjalizującej). Wtedy `T?` zmuszałoby do pisania `!` w każdym miejscu użycia.
- **`T?`** — gdy brak wartości to prawdziwy, legalny stan, który kod musi obsłużyć.

Dla zmiennych lokalnych `late` zwykle nie jest potrzebne — wystarczy definite assignment.

> **We Flutterze:** typowe miejsce dla `late` to pola stanu widżetu, inicjalizowane w metodzie `initState()`, np. `late final TextEditingController kontroler;`. Konstruktor jest wtedy za wcześnie, a `initState` zawsze wykona się przed pierwszym `build`. Null safety jest też powodem, dla którego API Fluttera jasno pokazuje, które parametry widżetu są wymagane, a które opcjonalne.

---

## Podsumowanie

- Typy są domyślnie non-nullable. `T?` jawnie dopuszcza `null`; `null` to jedyna wartość domyślna, i tylko dla `T?`.
- `null` przychodzi z API, które deklarują to w typie: odczyt mapy, `tryParse`, `firstOrNull`. To zastępuje flagi „czy się udało” i proste przypadki „wynik albo błąd”.
- Sprawdzenie `!= null` (lub `is`) promuje zmienną lokalną do typu non-nullable. Wczesny powrót świetnie z tym współpracuje.
- `?.` skraca cały łańcuch, `??` podaje wartość domyślną (niski priorytet!), `??=` przypisuje tylko do null, `?x` i `...?` działają w literałach kolekcji.
- `!` to odpowiednik dereferencji bez sprawdzenia: przy `null` rzuca `Error` (błąd programisty). Nie łap go — popraw kod.
- `late` przenosi sprawdzenie do czasu działania; używaj go, gdy wartość na pewno będzie, a `T?`, gdy może jej nie być.
- Dla map z wartościami nullable brak klucza sprawdzaj przez `containsKey`.

---

## Ćwiczenia

### Ćwiczenie 1: Skracanie łańcucha (przewidź wynik)

Co wypisze program?

```dart
Map<String, List<String>>? wczytajIndeks(bool sukces) =>
    sukces ? {'dart': ['lang', 'google']} : null;

void main() {
  var indeks = wczytajIndeks(true);
  print(indeks?['dart']?.first.length);
  print(indeks?['flutter']?.first.length);
  print(indeks?['flutter']?.length ?? -1);
  indeks = wczytajIndeks(false);
  print(indeks?['dart']?.first.length ?? 0 + 10);
}
```

<details><summary>Odpowiedź</summary>

```
4
null
-1
10
```

1. Klucz `dart` istnieje: `first` to `'lang'`, długość 4.
2. Klucz `flutter` nie istnieje, więc `indeks?['flutter']` to `null`, a `?.` skraca resztę łańcucha.
3. Jak wyżej, ale `?? -1` podaje wartość domyślną.
4. `indeks` to null. `?? 0 + 10` to `?? (0 + 10)` — priorytet `??` jest niższy niż `+`.

</details>

### Ćwiczenie 2: Brak klucza czy brak wartości? (znajdź błąd)

Funkcja ma zwracać `"brak klucza"`, `"klucz bez wartości"` albo wartość. Dla jednego z przypadków działa źle. Dla którego i dlaczego?

```dart
String opisz(Map<String, String?> m, String klucz) {
  final v = m[klucz];
  if (v == null) {
    return 'brak klucza';
  }
  return v;
}

void main() {
  final m = <String, String?>{'a': 'jeden', 'b': null};
  print(opisz(m, 'a'));
  print(opisz(m, 'b'));
  print(opisz(m, 'c'));
}
// Oczekiwane wyjście:
// jeden
// brak klucza
// brak klucza
```

<details><summary>Odpowiedź</summary>

Dla klucza `'b'`. Wartości tej mapy mogą być null, więc `m[klucz] == null` nie odróżnia „brak klucza” od „klucz z wartością null”. O istnieniu klucza niezależnie od wartości mówi `containsKey`.

```dart
String opisz(Map<String, String?> m, String klucz) {
  if (!m.containsKey(klucz)) {
    return 'brak klucza';
  }
  return m[klucz] ?? 'klucz bez wartości';
}

void main() {
  final m = <String, String?>{'a': 'jeden', 'b': null};
  print(opisz(m, 'a'));
  print(opisz(m, 'b'));
  print(opisz(m, 'c'));
}
// Oczekiwane wyjście:
// jeden
// klucz bez wartości
// brak klucza
```

</details>

### Ćwiczenie 3: Parsowanie z wartością domyślną (przepisz idiomatycznie)

Ta wersja używa wyjątku do sterowania przepływem: `int.parse` rzuca `FormatException` przy złym napisie, a `try`/`catch` (dokładnie omówione w [4.1](../04-errors/01-exceptions.md)) go łapie. Przepisz funkcję idiomatycznie — bez `try`/`catch` i bez `!`, z tym samym wyjściem.

```dart
int parsujPort(String s) {
  try {
    final n = int.parse(s);
    if (n <= 0 || n > 65535) {
      return 8080;
    }
    return n;
  } on FormatException {
    return 8080;
  }
}

void main() {
  print('${parsujPort('3000')} ${parsujPort('abc')} ${parsujPort('70000')}');
}
// Oczekiwane wyjście:
// 3000 8080 8080
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
int parsujPort(String s) {
  final n = int.tryParse(s);
  if (n == null || n <= 0 || n > 65535) {
    return 8080;
  }
  return n; // promocja: tu n jest int
}

void main() {
  print('${parsujPort('3000')} ${parsujPort('abc')} ${parsujPort('70000')}');
}
// Oczekiwane wyjście:
// 3000 8080 8080
```

`int.tryParse` zwraca `null` zamiast rzucać wyjątek, więc „zły format” i „poza zakresem” obsługuje jeden warunek. Zauważ, że promocja działa także po złożonym warunku: jeśli `n == null` byłoby prawdą, funkcja już by wróciła, więc w ostatniej linii `n` jest `int`.

</details>

### Ćwiczenie 4: Ustawienia z wieloma źródłami (zadanie)

Napisz funkcję `String opisPolaczenia(Map<String, String> argumenty, Map<String, String> plik)`, która ustala `host`, `port` i `uzytkownik` według priorytetu: najpierw `argumenty`, potem `plik`, a na końcu wartości domyślne `localhost`, `5432`, `anonim`. Port musi być poprawną liczbą — jeśli w źródle o wyższym priorytecie jest niepoprawny, bierzemy następne źródło. Wynik zwróć w formacie `uzytkownik@host:port`.

| `argumenty` | `plik` | Wynik |
|-------------|--------|-------|
| `{}` | `{}` | `anonim@localhost:5432` |
| `{'host': 'db'}` | `{'host': 'x', 'port': '6000'}` | `anonim@db:6000` |
| `{'port': 'abc', 'uzytkownik': 'ola'}` | `{'port': '7000'}` | `ola@localhost:7000` |

Wskazówki:

1. Łańcuch `a ?? b ?? c` wybiera pierwszą wartość różną od null.
2. `int.tryParse` przyjmuje `String`, nie `String?` — wartość domyślna `''` przyda się jako argument.
3. Nie używaj `!`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
int? port(Map<String, String> zrodlo) => int.tryParse(zrodlo['port'] ?? '');

String opisPolaczenia(Map<String, String> argumenty, Map<String, String> plik) {
  final host = argumenty['host'] ?? plik['host'] ?? 'localhost';
  final numer = port(argumenty) ?? port(plik) ?? 5432;
  final uzytkownik = argumenty['uzytkownik'] ?? plik['uzytkownik'] ?? 'anonim';
  return '$uzytkownik@$host:$numer';
}

void main() {
  print(opisPolaczenia({}, {}));
  print(opisPolaczenia({'host': 'db'}, {'host': 'x', 'port': '6000'}));
  print(opisPolaczenia({'port': 'abc', 'uzytkownik': 'ola'}, {'port': '7000'}));
}
// Oczekiwane wyjście:
// anonim@localhost:5432
// anonim@db:6000
// ola@localhost:7000
```

Bez `??` każde źródło wymagałoby osobnego `if` — tu cały priorytet mieści się w jednej linii na ustawienie.

</details>

---

**Następny moduł:** [Napisy i Unicode](04-strings.md)
