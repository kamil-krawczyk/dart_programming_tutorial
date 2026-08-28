---
id: "10.1"
title: "dart:core — liczby, daty, Uri i wyrażenia regularne"
difficulty: "intermediate"
section: "10-standard-library"
prerequisites:
  - "Zmienne i typy danych"
  - "Napisy i Unicode"
  - "Wyjątki i obsługa błędów"
---

# 10.1 dart:core — liczby, daty, Uri i wyrażenia regularne

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Zmienne i typy danych](../01-basics/01-variables-types.md), [Napisy i Unicode](../01-basics/04-strings.md), [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md)
- **Cele nauki:**
  1. Bezpiecznie parsować i formatować liczby (`int.tryParse`, `toStringAsFixed`, `toRadixString`) i wiedzieć, kiedy sięgnąć po `BigInt`.
  2. Poprawnie liczyć na datach: rozróżniać czas lokalny i UTC, dodawać dni kalendarzowe zamiast 24 godzin, porównywać chwile.
  3. Budować i rozbierać adresy przez `Uri` bez ręcznego sklejania napisów.
  4. Używać `RegExp` (grupy nazwane, `allMatches`, `replaceAllMapped`) i znać ograniczenia silnika z nawracaniem (backtracking).

`dart:core` jest importowany automatycznie, nie piszesz `import`. Napisy, `StringBuffer` i Unicode omawia moduł [1.4](../01-basics/04-strings.md). `List`, `Set`, `Map` i `Iterable` omawia [1.5](../01-basics/05-collections.md). Zakres `int`, przepełnienie i operatory `/`, `~/`, `%` opisują moduły [1.1](../01-basics/01-variables-types.md) i [1.2](../01-basics/02-operators.md). Tutaj zajmujemy się resztą codziennego `dart:core`.

---

## W pigułce

| Potrzeba | W Dart | Na co uważać |
|----------|--------|--------------|
| parsowanie liczby | `int.tryParse(s)` → `int?` albo `int.parse(s)` rzucające `FormatException` | błąd to `null` albo wyjątek, nie wartość zwracana obok wyniku; białe znaki na brzegach są akceptowane |
| formatowanie liczby | `x.toStringAsFixed(2)`, `padLeft`, interpolacja | brak `printf`; formatowanie to metody + interpolacja |
| duże liczby całkowite | `BigInt` | operatory `+ * ~/` działają na `BigInt`; nie miesza się z `int` |
| data i czas | `DateTime`: **tylko** lokalny albo UTC | brak stref czasowych z nazwy (potrzebny pakiet); `add(Duration(days: 1))` to 24 h, nie dzień kalendarzowy |
| odcinek czasu | `Duration` (mikrosekundy) | `toString()` to `1:30:00.000000`; gettery `inX` obcinają |
| formatowanie daty | `toIso8601String()` / ręcznie / `package:intl` | brak wbudowanego formatowania wzorcem |
| adresy URL | `Uri`, `Uri.https(...)`, `queryParameters` | `Uri` jest niezmienny |
| wyrażenia regularne | `RegExp` (składnia JavaScript, **backtracking**) | są lookahead i odwołania wsteczne, ale możliwy jest wykładniczy czas |

---

## 1. Parsowanie liczb: `null` albo wyjątek

W Darcie parsowanie ma dwa warianty:

- `int.parse(s)` / `double.parse(s)` — rzuca `FormatException`. Stosuj, gdy niepoprawne dane oznaczają błąd programu albo pliku konfiguracyjnego.
- `int.tryParse(s)` / `double.tryParse(s)` — zwraca `null`. Stosuj przy danych od użytkownika. W połączeniu z `??` lub `if (... case final x?)` obsłużysz błąd w jednej linii.

```dart
void main() {
  print(int.tryParse('42')); // 42
  print(int.tryParse(' 42 ')); // białe znaki na brzegach są ignorowane
  print(int.tryParse('4 2')); // null
  print(int.tryParse('0x1F')); // prefiks 0x jest rozumiany
  print(int.tryParse('ff', radix: 16)); // dowolna podstawa 2–36
  print(int.tryParse('1_000')); // separator cyfr działa tylko w kodzie źródłowym

  print(double.tryParse('3.5e2'));
  print(double.tryParse('1,5')); // polski przecinek dziesiętny NIE przejdzie

  // Wzorzec „parsuj albo wartość domyślna”.
  final strona = int.tryParse('abc') ?? 1;
  print('strona: $strona');

  // num.parse wybiera typ według zapisu.
  print('${num.parse('7').runtimeType} ${num.parse('7.0').runtimeType}');
}
// Oczekiwane wyjście:
// 42
// 42
// null
// 31
// 255
// null
// 350.0
// null
// strona: 1
// int double
```

> **Pułapka:** `int.parse(' 42 ')` daje 42 — białe znaki na brzegach są po cichu ignorowane, choć wiele parserów w innych językach zgłosiłoby błąd. Dart jest też liberalny pod innym względem: akceptuje `0x1F` bez podania podstawy. Gdy format ma być ścisły (np. identyfikator złożony wyłącznie z cyfr), sprawdź go najpierw wyrażeniem regularnym (sekcja 5).

Liczba spoza zakresu 64-bitowego `int` przy `int.parse` daje `FormatException`, a przy `tryParse` daje `null`. Duże liczby obsłuży `BigInt` (sekcja 2).

### Formatowanie bez `printf`

Dart nie ma funkcji w stylu `printf`. Zamiast specyfikatorów formatu używasz metod liczb i interpolacji:

| Specyfikator `printf` | Dart |
|-----------------------|------|
| `%.2f` | `x.toStringAsFixed(2)` |
| `%.3g` | `x.toStringAsPrecision(3)` |
| `%.2e` | `x.toStringAsExponential(2)` |
| `%b`, `%x` | `n.toRadixString(2)`, `n.toRadixString(16)` |
| `%05d` | `'$n'.padLeft(5, '0')` |
| `%-10s` | `s.padRight(10)` |

```dart
void main() {
  const cena = 1234.5;
  print(cena.toStringAsFixed(2));
  print(3.14159.toStringAsPrecision(3));
  print(12345.6789.toStringAsExponential(2));
  print(255.toRadixString(2));
  print(255.toRadixString(16).toUpperCase().padLeft(4, '0'));
  print('|${'kot'.padRight(6)}|${'7'.padLeft(3)}|');

  // double zawsze wypisuje część ułamkową, a toString daje najkrótszy zapis,
  // który wczytany z powrotem odtworzy dokładnie tę samą liczbę.
  print(100.0);
  print(0.1 + 0.2);

  // Zaokrąglanie: round() odsuwa połówki od zera (nie „do parzystej”).
  print('${2.5.round()} ${(-2.5).round()} ${2.7.floor()} ${2.2.ceil()}');
  // toStringAsFixed działa na wartości binarnej: 1.005 to naprawdę 1.00499999...
  print(1.005.toStringAsFixed(2));
}
// Oczekiwane wyjście:
// 1234.50
// 3.14
// 1.23e+4
// 11111111
// 00FF
// |kot   |  7|
// 100.0
// 0.30000000000000004
// 3 -3 2 3
// 1.00
```

Separatory tysięcy, przecinek dziesiętny i nazwy walut zależą od języka użytkownika. Obsługuje je `NumberFormat` z `package:intl`, nie `dart:core`. Kwot pieniężnych nie trzymaj w `double`. Trzymaj je w groszach jako `int`.

---

## 2. `BigInt` — liczby bez limitu

`int` w Darcie na platformach natywnych to 64-bitowa liczba ze znakiem, która po przepełnieniu się zawija (moduł [1.1](../01-basics/01-variables-types.md)). Gdy potrzebujesz dokładnych dużych liczb (silnie, kryptografia, identyfikatory 128-bitowe), użyj `BigInt`. Działają na nim zwykłe operatory (`+`, `*`, `~/`, `%`), a nie metody w rodzaju `mul(x, y)`.

```dart
BigInt silnia(int n) {
  var wynik = BigInt.one;
  for (var i = 2; i <= n; i++) {
    wynik *= BigInt.from(i);
  }
  return wynik;
}

void main() {
  print(silnia(30));
  print(BigInt.two.pow(100));
  print(BigInt.parse('123456789012345678901234567890') ~/ BigInt.from(1000));

  final duza = BigInt.parse('9223372036854775808'); // int.max + 1
  print('mieści się w int? ${duza.isValidInt}');
  print('mała: ${BigInt.from(42).toInt() + 1}'); // toInt() — z powrotem do int
  print(BigInt.from(255).toRadixString(16));
}
// Oczekiwane wyjście:
// 265252859812191058636308480000000
// 1267650600228229401496703205376
// 123456789012345678901234567
// mieści się w int? false
// mała: 43
// ff
```

`BigInt` i `int` to różne typy. Kompilator nie przekonwertuje jednego w drugi — konwersję piszesz jawnie (`BigInt.from(n)`, `b.toInt()`).

```dart
// ❌ BŁĄD KOMPILACJI — mieszanie BigInt z int
// The argument type 'int' can't be assigned to the parameter type 'BigInt'.
void main() {
  final x = BigInt.one + 1;
  print(x);
}
```

```dart
// ✅ POPRAWNIE
void main() {
  final x = BigInt.one + BigInt.one;
  print(x);
}
// Oczekiwane wyjście:
// 2
```

`BigInt` jest wolniejszy od `int` o rząd wielkości albo więcej. Używaj go tylko tam, gdzie zakres 64 bitów naprawdę nie wystarcza.

---

## 3. `DateTime` i `Duration`

`DateTime` to chwila w czasie z dokładnością do mikrosekundy, oznaczona jako **lokalna** (strefa systemu, na którym działa program) albo **UTC**. Innych stref nie ma: w `dart:core` nie wczytasz strefy po nazwie, np. `Europe/Warsaw`. Do obsługi nazwanych stref służy pakiet (`package:timezone`).

```dart
void main() {
  final utc = DateTime.utc(2024, 3, 9, 7, 5);
  print(utc);
  print(utc.toIso8601String());
  print('${utc.year}-${utc.month}-${utc.day}, dzień tygodnia: ${utc.weekday}');

  // Parsowanie ISO 8601: z „Z” lub przesunięciem → UTC; bez → czas lokalny.
  print(DateTime.parse('2024-03-30T12:00:00+02:00'));
  print(DateTime.parse('2024-03-30T12:00:00Z').isUtc);
  print(DateTime.parse('2024-03-30 12:00').isUtc);

  // Czas uniksowy.
  print(DateTime.fromMillisecondsSinceEpoch(0, isUtc: true));
  print(DateTime.utc(2024).millisecondsSinceEpoch);

  // parse nie waliduje zakresów — miesiąc 13 „przechodzi” na następny rok.
  print(DateTime.tryParse('2024-13-01'));
  print(DateTime.tryParse('30.03.2024')); // nie ISO 8601 → null
}
// Oczekiwane wyjście:
// 2024-03-09 07:05:00.000Z
// 2024-03-09T07:05:00.000Z
// 2024-3-9, dzień tygodnia: 6
// 2024-03-30 10:00:00.000Z
// true
// false
// 1970-01-01 00:00:00.000Z
// 1704067200000
// 2025-01-01 00:00:00.000
// null
```

`weekday` liczy od poniedziałku = 1 do niedzieli = 7 (stałe `DateTime.monday` … `DateTime.sunday`). Jeśli przywykłeś do numeracji od niedzieli = 0, uważaj przy przenoszeniu kodu.

### Pułapka: dzień to nie zawsze 24 godziny

`add(Duration(days: 1))` dodaje **dokładnie 24 godziny**. W czasie lokalnym w dniu zmiany czasu (w Polsce ostatnia niedziela marca i października) daje to inną godzinę zegarową. Żeby przesunąć datę o dzień **kalendarzowy**, zbuduj nowy `DateTime` z polami. Konstruktor sam normalizuje przepełnienia (`day + 1` na końcu miesiąca przejdzie na następny).

```dart
void main() {
  final sobota = DateTime(2024, 3, 30, 12); // czas lokalny

  print(sobota.add(const Duration(days: 1))); // +24 h
  print(DateTime(sobota.year, sobota.month, sobota.day + 1, 12)); // +1 dzień
  print(DateTime(2024, 4, 1).difference(DateTime(2024, 3, 31)).inHours);

  // W UTC zmian czasu nie ma, więc tam 1 dzień == 24 h.
  print(DateTime.utc(2024, 3, 30, 12).add(const Duration(days: 1)));
}
// Przykładowe wyjście (strefa Europe/Warsaw; 31 marca 2024 zegary przestawiono z 2:00 na 3:00):
// 2024-03-31 13:00:00.000
// 2024-03-31 12:00:00.000
// 23
// 2024-03-31 12:00:00.000Z
```

Normalizacja ma też ciemną stronę: „31 stycznia + 1 miesiąc” to 2 marca (w 2024 r.), bo 31 lutego nie istnieje.

```dart
void main() {
  print(DateTime.utc(2024, 1, 31 + 1)); // 32 stycznia → 1 lutego
  print(DateTime.utc(2024, 1 + 1, 31)); // 31 lutego → 2 marca
}
// Oczekiwane wyjście:
// 2024-02-01 00:00:00.000Z
// 2024-03-02 00:00:00.000Z
```

Reguły praktyczne: **przechowuj i przesyłaj czas w UTC** (`toUtc()`, ISO 8601 z `Z`), a na czas lokalny zamieniaj (`toLocal()`) dopiero przy wyświetlaniu. Do arytmetyki w dniach kalendarzowych używaj konstruktora z polami.

### Porównywanie chwil

`==` na `DateTime` porównuje chwilę **i** to, czy obiekt jest lokalny czy UTC. Ta sama chwila zapisana raz jako UTC, a raz jako czas lokalny nie jest `==`. Do porównania chwil służą `isAtSameMomentAs`, `isBefore`, `isAfter` i `compareTo`.

```dart
void main() {
  final a = DateTime.utc(2024, 6, 1, 10);
  final b = a.toLocal();

  print(a == b);
  print(a.isAtSameMomentAs(b));
  print(a.isBefore(a.add(const Duration(seconds: 1))));

  final daty = [DateTime.utc(2024, 5), DateTime.utc(2023, 12), DateTime.utc(2024, 1)];
  daty.sort(); // DateTime implementuje Comparable
  print(daty.map((d) => d.toIso8601String().substring(0, 7)).toList());
}
// Oczekiwane wyjście:
// false
// true
// true
// [2023-12, 2024-01, 2024-05]
```

### `Duration`

`Duration` przechowuje mikrosekundy (nie nanosekundy). Tworzy się go z nazwanych parametrów i można go dodawać, mnożyć przez `int` i dzielić całkowicie. Gettery `inHours`, `inMinutes` itd. **obcinają** wartość (90 minut to `inHours == 1`).

```dart
void main() {
  const przerwa = Duration(hours: 1, minutes: 30);
  print(przerwa);
  print('${przerwa.inHours} h, ${przerwa.inMinutes} min');
  print(przerwa * 2);
  print(przerwa ~/ 4);
  print(const Duration(seconds: -5).isNegative);

  // toString() daje 1:30:00.000000. Inny format składasz sam:
  final h = przerwa.inHours;
  final m = przerwa.inMinutes.remainder(60);
  print('${h}h${m}m');

  final start = DateTime.utc(2024, 1, 1, 8);
  final koniec = DateTime.utc(2024, 1, 1, 17, 45);
  print('czas pracy: ${koniec.difference(start)}');
}
// Oczekiwane wyjście:
// 1:30:00.000000
// 1 h, 90 min
// 3:00:00.000000
// 0:22:30.000000
// true
// 1h30m
// czas pracy: 9:45:00.000000
```

Bieżący czas zwraca `DateTime.now()`. Do pomiaru czasu wykonania służy `Stopwatch`, który korzysta z zegara monotonicznego. Nie odejmuj od siebie dwóch `DateTime.now()`, bo zegar ścienny może się cofnąć.

---

## 4. `Uri` — adresy bez sklejania napisów

`Uri` to niezmienny (immutable) obiekt adresu. `Uri.parse` rozbiera adres na części. `Uri.https`/`Uri.http` budują go z części i same kodują znaki specjalne. Nie skleja się więc ręcznie `'?q=' + tekst`.

```dart
void main() {
  final u = Uri.parse(
    'https://jan@api.example.com:8443/v1/szukaj?q=dart&tag=a&tag=b#wyniki',
  );
  print('${u.scheme} | ${u.userInfo} | ${u.host} | ${u.port}');
  print('${u.path} | ${u.pathSegments} | ${u.fragment}');
  print(u.queryParameters); // dla powtórzonych kluczy — ostatnia wartość
  print(u.queryParametersAll); // wszystkie wartości powtórzonych kluczy

  // Budowanie: polskie znaki i spacje zostaną zakodowane.
  final szukaj = Uri.https('api.example.com', '/v1/szukaj', {
    'q': 'zażółć gęślą',
    'strona': '2',
  });
  print(szukaj);

  // Modyfikacja = nowy obiekt (Uri jest niezmienny).
  print(u.replace(queryParameters: {'q': 'flutter'}, fragment: ''));
  print(u.resolve('../v2/status'));

  print(Uri.encodeComponent('a b/ż')); // do fragmentu ścieżki
  print(Uri.encodeQueryComponent('a b/ż')); // do wartości w zapytaniu
  print(Uri.tryParse('http://[::1')); // niepoprawny adres → null
}
// Oczekiwane wyjście:
// https | jan | api.example.com | 8443
// /v1/szukaj | [v1, szukaj] | wyniki
// {q: dart, tag: b}
// {q: [dart], tag: [a, b]}
// https://api.example.com/v1/szukaj?q=za%C5%BC%C3%B3%C5%82%C4%87+g%C4%99%C5%9Bl%C4%85&strona=2
// https://jan@api.example.com:8443/v1/szukaj?q=flutter#
// https://jan@api.example.com:8443/v2/status
// a%20b%2F%C5%BC
// a+b%2F%C5%BC
// null
```

`Uri` służy także do ścieżek plików (`Uri.file('/tmp/a b.txt')`) i jest typem argumentu w klientach HTTP. `package:http` przyjmuje `Uri`, a nie `String`.

---

## 5. `RegExp` — wyrażenia regularne

### Składnia i API

`RegExp` w Darcie ma składnię wyrażeń regularnych JavaScriptu. Wzorce zapisuj w surowych napisach `r'...'`, żeby `\d` nie wymagało podwajania ukośnika.

| Operacja | Dart (`RegExp`) |
|----------|-----------------|
| kompilacja wzorca | `RegExp(p)` (błędny wzorzec → `FormatException`) |
| czy pasuje | `re.hasMatch(s)` |
| pierwsze dopasowanie z grupami | `re.firstMatch(s)` → `RegExpMatch?`, potem `m[1]` / `m.group(1)` |
| wszystkie dopasowania | `re.allMatches(s)` (leniwy `Iterable`) |
| grupa nazwana | `(?<rok>...)`, `m.namedGroup('rok')` |
| zamiana z funkcją | `s.replaceAllMapped(re, (m) => ...)` |
| bez rozróżniania wielkości liter | `RegExp(p, caseSensitive: false)` (flagi `(?i)` nie ma) |
| podział napisu | `s.split(re)` |

```dart
void main() {
  final data = RegExp(r'(?<rok>\d{4})-(?<mies>\d{2})-(?<dzien>\d{2})');

  final m = data.firstMatch('termin: 2024-03-15, rezerwa: 2024-04-01');
  if (m != null) {
    print('${m.namedGroup('dzien')}.${m.namedGroup('mies')}.${m.namedGroup('rok')}');
    print('dopasowanie "${m[0]}" od pozycji ${m.start}');
  }

  print(data.allMatches('2024-03-15 i 2024-04-01').map((m) => m[0]).toList());

  // Zamiana z funkcją — wynik funkcji wstawiany w miejsce dopasowania.
  print('a1b22c333'.replaceAllMapped(RegExp(r'\d+'), (m) => '<${m[0]!.length}>'));

  // split, contains, replaceAll i startsWith przyjmują Pattern: String albo RegExp.
  print('a, b;c   d'.split(RegExp(r'[,;\s]+')));
  print('Kot kot KOT'.replaceAll(RegExp('kot', caseSensitive: false), 'pies'));
}
// Oczekiwane wyjście:
// 15.03.2024
// dopasowanie "2024-03-15" od pozycji 8
// [2024-03-15, 2024-04-01]
// a<1>b<2>c<3>
// [a, b, c, d]
// pies pies pies
```

> **Pułapka:** grupy nazwane w składni `(?P<nazwa>...)`, spotykanej w części silników wyrażeń regularnych, w Darcie powodują `FormatException: Invalid group`. Pisz `(?<nazwa>...)`.

### Unicode i klasy znaków

Domyślnie `\w` oznacza tylko `[A-Za-z0-9_]`, a `.` dopasowuje jedną **jednostkę UTF-16** (moduł [1.4](../01-basics/04-strings.md)). Dla polskich liter i emoji włącz tryb `unicode: true` i używaj klas `\p{L}` (litera), `\p{N}` (cyfra) itd.

```dart
void main() {
  print(RegExp(r'^\w+$').hasMatch('zażółć'));
  print(RegExp(r'^\p{L}+$', unicode: true).hasMatch('zażółć'));
  print(RegExp(r'^.$').hasMatch('😀')); // emoji to dwie jednostki UTF-16
  print(RegExp(r'^.$', unicode: true).hasMatch('😀'));
}
// Oczekiwane wyjście:
// false
// true
// false
// true
```

### Silnik z nawracaniem (backtracking)

Niektóre silniki wyrażeń regularnych (z rodziny RE2) gwarantują czas liniowy kosztem braku odwołań wstecznych i lookahead. `RegExp` w Darcie to silnik z nawracaniem (backtracking), taki sam jak w przeglądarkach. Obsługuje więcej konstrukcji, ale źle napisany wzorzec potrafi działać **wykładniczo długo**.

```dart
void main() {
  // Odwołanie wsteczne \1 — „ta sama litera dwa razy”.
  print(RegExp(r'(\p{L})\1', unicode: true).firstMatch('kotek, lassie')?[0]);

  // Lookahead: liczba, po której stoi „ zł”, bez „ zł” w dopasowaniu.
  print(RegExp(r'\d+(?= zł)').firstMatch('3 szt. po 120 zł')?[0]);
}
// Oczekiwane wyjście:
// ss
// 120
```

```dart
void main() {
  // Zagnieżdżone kwantyfikatory + brak dopasowania = katastrofalny backtracking.
  final zly = RegExp(r'^(a+)+$');
  for (final n in [18, 20, 22, 24]) {
    final zegar = Stopwatch()..start();
    zly.hasMatch('${'a' * n}b');
    print('n=$n: ${zegar.elapsedMilliseconds} ms');
  }
}
// Przykładowe wyjście (każde +2 znaki ≈ 4× dłużej):
// n=18: 19 ms
// n=20: 76 ms
// n=22: 302 ms
// n=24: 1208 ms
```

Wniosek: nie wykonuj wyrażeń regularnych podanych przez użytkownika i unikaj wzorców typu `(x+)+`. Wejście do wyrażenia regularnego ogranicz co do długości, jeśli pochodzi z sieci.

---

## Podsumowanie

1. `int.tryParse`/`double.tryParse` zwracają `null`, a `parse` rzuca `FormatException`. Dart akceptuje białe znaki na brzegach i prefiks `0x`, ale nie akceptuje przecinka dziesiętnego.
2. Formatowanie to metody (`toStringAsFixed`, `toRadixString`, `padLeft`), a nie `printf`. Lokalne formaty liczb i dat zapewnia `package:intl`.
3. `BigInt` to liczby całkowite bez limitu, z operatorami. Z `int` się go nie miesza.
4. `DateTime` jest albo lokalny, albo UTC. Czas przechowuj w UTC, a dni kalendarzowe dodawaj konstruktorem z polami, bo `add(Duration(days: 1))` to 24 h, co psuje się przy zmianie czasu.
5. Chwile porównuj przez `isAtSameMomentAs`/`isBefore`/`compareTo`, nie przez `==`. `Duration.inX` obcina wartość. Czas wykonania mierz `Stopwatch`.
6. `Uri.https(host, ścieżka, parametry)` sam koduje znaki. `Uri` jest niezmienny, a zmiany robisz przez `replace`.
7. `RegExp` ma składnię JS i backtracking: są lookahead i odwołania wsteczne, grupy nazwane to `(?<n>...)`, a polskie litery wymagają `unicode: true` i `\p{L}`. Uważaj na wzorce o wykładniczym czasie.

---

## Ćwiczenia

### Ćwiczenie 1: Kalendarz kontra zegar (Przewidź wynik)

```dart
void main() {
  final a = DateTime.utc(2024, 1, 31);
  final b = DateTime.utc(a.year, a.month + 1, a.day);
  final c = DateTime.utc(2024, 3, 1).subtract(const Duration(days: 1));
  print('${b.month}/${b.day} ${c.month}/${c.day}');
  print(DateTime.utc(2024, 6, 1, 12) == DateTime.utc(2024, 6, 1, 12).toLocal());
  print(const Duration(minutes: 119).inHours);
}
```

<details><summary>Odpowiedź</summary>

```
3/2 2/29
false
1
```

- `b`: 31 lutego nie istnieje, konstruktor normalizuje datę do 2 marca (2024 to rok przestępny: 29 + 2).
- `c`: w UTC dzień to zawsze 24 h, więc dzień przed 1 marca to 29 lutego.
- `==` porównuje też „lokalność”, więc ta sama chwila jako UTC i jako czas lokalny daje `false`. Użyj `isAtSameMomentAs`.
- `inHours` obcina, więc 119 minut to 1 godzina.

</details>

### Ćwiczenie 2: Raport dzienny (Znajdź błąd)

Program ma wypisać datę każdego z siedmiu kolejnych dni o północy czasu lokalnego, licząc od 27 października 2024 (Polska: tego dnia czas zmienia się z letniego na zimowy):

```dart
void main() {
  final start = DateTime(2024, 10, 26);
  for (var i = 1; i <= 7; i++) {
    final dzien = start.add(Duration(days: i));
    print(dzien.toIso8601String());
  }
}
```

Co pójdzie źle w strefie Europe/Warsaw i jak to poprawić?

<details><summary>Odpowiedź</summary>

`add(Duration(days: i))` dodaje `i × 24` godziny. 27 października doba trwa 25 h (zegar cofa się z 3:00 na 2:00), więc od 28 października wyniki wypadają o **23:00 dnia poprzedniego**: `2024-10-27T23:00:00.000` zamiast `2024-10-28T00:00:00.000`. Raport przypisze dane do złego dnia. To typowy błąd w każdym języku, w którym „dzień” liczy się jako 24 godziny.

Poprawka: dni kalendarzowe licz konstruktorem.

```dart
void main() {
  final start = DateTime(2024, 10, 26);
  for (var i = 1; i <= 7; i++) {
    final dzien = DateTime(start.year, start.month, start.day + i);
    print(dzien.toIso8601String().substring(0, 10));
  }
}
// Oczekiwane wyjście:
// 2024-10-27
// 2024-10-28
// 2024-10-29
// 2024-10-30
// 2024-10-31
// 2024-11-01
// 2024-11-02
```

</details>

### Ćwiczenie 3: Parser linii logu (Przepisz idiomatycznie)

Poniższy parser działa, ale zwraca rekord pozycyjny z flagą `ok` i wartościami-wypełniaczami, odwołuje się do grup po numerach i łapie wyjątek z `int.parse`.

```dart
final _linia = RegExp(r'^(INFO|WARN|ERROR) (\d{3}) (\S+)$');

(String, int, String, bool) parsuj(String s) {
  final m = _linia.firstMatch(s);
  if (m == null) return ('', 0, '', false);
  int kod;
  try {
    kod = int.parse(m.group(2)!);
  } on FormatException {
    return ('', 0, '', false);
  }
  return (m.group(1)!, kod, m.group(3)!, true);
}

void main() {
  final (poziom, kod, sciezka, ok) = parsuj('ERROR 503 /api/zamowienia');
  if (ok) print('$poziom $kod $sciezka');
  final (_, _, _, ok2) = parsuj('DEBUG 200 /');
  if (!ok2) print('niepoprawna linia');
}
// Oczekiwane wyjście:
// ERROR 503 /api/zamowienia
// niepoprawna linia
```

Przepisz go jako `({String poziom, int kod, String sciezka})? parsuj(String s)`, który zwraca rekord albo `null`, z grupami nazwanymi we wzorcu.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
final _linia = RegExp(
  r'^(?<poziom>INFO|WARN|ERROR) (?<kod>\d{3}) (?<sciezka>\S+)$',
);

({String poziom, int kod, String sciezka})? parsuj(String s) {
  final m = _linia.firstMatch(s);
  if (m == null) return null;
  // \d{3} gwarantuje cyfry, więc tryParse się nie pomyli — ale wciąż zwraca int?.
  final kod = int.tryParse(m.namedGroup('kod')!);
  if (kod == null) return null;
  return (
    poziom: m.namedGroup('poziom')!,
    kod: kod,
    sciezka: m.namedGroup('sciezka')!,
  );
}

void main() {
  print(parsuj('ERROR 503 /api/zamowienia'));
  print(parsuj('DEBUG 200 /'));
  if (parsuj('INFO 200 /zdrowie') case (:final kod, :final sciezka, poziom: _)) {
    print('$sciezka → $kod');
  }
}
// Oczekiwane wyjście:
// (kod: 503, poziom: ERROR, sciezka: /api/zamowienia)
// null
// /zdrowie → 200
```

Co się zmieniło: flagę `ok` i wartości-wypełniacze zastępuje nullowalny rekord — wywołujący nie użyje pól bez sprawdzenia `null`; numery grup zastępują grupy nazwane `(?<...>)` i `namedGroup`, a pola rekordu mają nazwy zamiast pozycji; `try`/`catch` wokół `int.parse` zastępuje `tryParse`. Pola rekordu nazwanego wypisują się w kolejności alfabetycznej.

</details>

### Ćwiczenie 4: `parsujCzas` — odcinek czasu z napisu (Zadanie)

`dart:core` nie ma parsera zapisu w rodzaju `1h30m`. Napisz `Duration? parsujCzas(String s)`, która przyjmuje napisy złożone z par liczba + jednostka (`h`, `m`, `s`, `ms`), np. `1h30m`, `45s`, `2h5s`, `1500ms`, i zwraca `Duration`. Dla napisu pustego albo zawierającego cokolwiek innego zwraca `null`.

| Wejście | Wynik |
|---------|-------|
| `'1h30m'` | `1:30:00.000000` |
| `'2h5s'` | `2:00:05.000000` |
| `'1500ms'` | `0:00:01.500000` |
| `'10x'`, `''`, `'h1'` | `null` |

Wskazówki: `RegExp(r'(\d+)(ms|h|m|s)')` i `allMatches`. Kolejność alternatyw ma znaczenie, bo `ms` musi stać przed `m`. Żeby wykryć śmieci między dopasowaniami, sprawdź, czy dopasowania pokrywają cały napis (porównaj `start` każdego z `end` poprzedniego).

<details><summary>Rozwiązanie referencyjne</summary>

```dart
final _skladnik = RegExp(r'(\d+)(ms|h|m|s)');

Duration? parsujCzas(String s) {
  if (s.isEmpty) return null;
  var wynik = Duration.zero;
  var pozycja = 0;
  for (final m in _skladnik.allMatches(s)) {
    if (m.start != pozycja) return null; // coś niepasującego pomiędzy
    final ile = int.parse(m[1]!);
    wynik += switch (m[2]) {
      'h' => Duration(hours: ile),
      'm' => Duration(minutes: ile),
      's' => Duration(seconds: ile),
      _ => Duration(milliseconds: ile),
    };
    pozycja = m.end;
  }
  return pozycja == s.length ? wynik : null; // nic nie zostało na końcu
}

void main() {
  for (final s in ['1h30m', '2h5s', '1500ms', '10x', '', 'h1', '5m10']) {
    print('"$s" → ${parsujCzas(s)}');
  }
}
// Oczekiwane wyjście:
// "1h30m" → 1:30:00.000000
// "2h5s" → 2:00:05.000000
// "1500ms" → 0:00:01.500000
// "10x" → null
// "" → null
// "h1" → null
// "5m10" → null
```

</details>

---

**Następny moduł:** [dart:collection](02-dart-collection.md)
