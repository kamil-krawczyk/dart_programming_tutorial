---
id: "1.4"
title: "Napisy i Unicode"
difficulty: "beginner"
section: "01-basics"
prerequisites:
  - "Zmienne i typy danych"
  - "Null safety"
---

# 1.4 Napisy i Unicode

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Zmienne i typy danych](01-variables-types.md), [Null safety](03-null-safety.md)
- **Cele nauki:**
  1. Tworzyć napisy: interpolacja, napisy surowe i wieloliniowe, sekwencje ucieczki
  2. Rozumieć model UTF-16 w Dart i to, co naprawdę liczy `length` i zwraca `s[i]`
  3. Przechodzić po napisie po jednostkach kodu, punktach kodowych (runes) i grafemach — i wiedzieć, kiedy co wybrać
  4. Budować napisy wydajnie (`StringBuffer`) i formatować liczby bez funkcji w stylu `printf`

---

## W pigułce

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| Model napisu | `String` = jednostki kodu UTF-16 | Nie bajty UTF-8 i nie „znaki” |
| Długość | `s.length` | Liczba jednostek UTF-16: „ą” to 1, emoji to 2 |
| Indeksowanie | `s[i]` → `String` | Jedna jednostka kodu; w Dart nie ma typu znakowego |
| Punkt kodowy | `int` (element `s.runes`) | Numer znaku Unicode |
| Iteracja | `for (final r in s.runes)` | `String` nie jest iterowalny |
| Wycinek | `s.substring(a, b)` | Indeksy w jednostkach UTF-16 — może przeciąć emoji |
| Budowanie w pętli | `StringBuffer` | `+=` w pętli za każdym razem kopiuje całość |
| Formatowanie | `'$s ma $n lat'` | Interpolacja zamiast `printf`; liczby formatują metody |
| Porównanie | `s1.compareTo(s2) < 0` | `<` nie działa dla napisów |
| Operacje | `s.toUpperCase()`, `s.split(',')` | Metody klasy `String` |
| Bajty | `utf8.encode(s)` | Z `dart:convert` |

Napisy są **niezmienne**, `==` porównuje treść, a każda „modyfikacja” tworzy nowy napis.

---

## Literały napisów

Apostrofy i cudzysłowy są równoważne — konwencja Darta to apostrofy. Interpolacja: `$nazwa` dla zmiennej, `${wyrażenie}` dla czegokolwiek innego.

```dart
void main() {
  var imie = 'Ola';
  var oceny = [5, 4, 5];
  print('Cześć, $imie!');
  print('Średnia: ${(oceny[0] + oceny[1] + oceny[2]) / oceny.length}');
  print("W cudzysłowach można pisać 'apostrofy' bez ucieczki");
  print('Cena: \$10, tabulator:\t|, unicode: \u{1F600}');
  print('Długi napis ' 'można podzielić na ' 'sąsiednie literały');
}
// Oczekiwane wyjście:
// Cześć, Ola!
// Średnia: 4.666666666666667
// W cudzysłowach można pisać 'apostrofy' bez ucieczki
// Cena: $10, tabulator:	|, unicode: 😀
// Długi napis można podzielić na sąsiednie literały
```

Sąsiednie literały są sklejane przez kompilator — tak dzieli się długie napisy na linie bez operatora `+`.

Interpolacja wywołuje na wartości metodę `toString()` — każdy obiekt ją ma, a własne klasy mogą ją nadpisać ([5.2](../05-oop/02-inheritance.md)).

### Napisy surowe i wieloliniowe

Prefiks `r` tworzy napis surowy (raw): `\` i `$` nie mają specjalnego znaczenia. Potrójne apostrofy (`'''`) dają napis wieloliniowy; jeśli zaraz po `'''` jest znak nowej linii, nie wchodzi on do napisu.

```dart
void main() {
  var wzorzec = r'\d+\.\d+ $USD'; // bez interpretacji \ i $
  var wiersz = '''
Pierwsza linia
  Druga, z wcięciem''';
  print(wzorzec);
  print(wiersz);
}
// Oczekiwane wyjście:
// \d+\.\d+ $USD
// Pierwsza linia
//   Druga, z wcięciem
```

Napisy surowe przydają się do wyrażeń regularnych ([10.1](../10-standard-library/01-dart-core.md)) i ścieżek Windows.

---

## Najważniejsze metody

Operacje na napisach to metody klasy `String`. Wszystkie zwracają **nowy** napis.

```dart
void main() {
  var dane = '  jabłko,gruszka,,śliwka  ';
  var czyste = dane.trim(); // usuwa białe znaki z obu końców
  var owoce = czyste.split(','); // dzieli na listę
  print(owoce);
  print(czyste.contains('gruszka'));
  print(czyste.startsWith('jab'));
  print(czyste.indexOf('gruszka')); // -1 gdy brak
  print(czyste.replaceAll(',,', ','));
  print(czyste.substring(0, 6).toUpperCase()); // wycinek + wielkie litery
  print('-' * 10); // powtórzenie napisu
  print(['a', 'b', 'c'].join(' | ')); // join to metoda listy, nie napisu
  print('42'.padLeft(5, '0')); // dopełnienie z lewej
  print('Dart'.isEmpty); // czy pusty
}
// Oczekiwane wyjście:
// [jabłko, gruszka, , śliwka]
// true
// true
// 7
// jabłko,gruszka,śliwka
// JABŁKO
// ----------
// a | b | c
// 00042
// false
```

Zwróć uwagę na `split`: puste fragmenty zostają (`''` między `,,`). Indeks spoza zakresu w `substring` lub `s[i]` rzuca `RangeError`.

### Formatowanie liczb

Dart nie ma funkcji w stylu `printf` z ciągiem formatującym. Zamiast tego używasz interpolacji i metod liczb:

| Cel | W Dart |
|-----|--------|
| dwa miejsca po przecinku | `x.toStringAsFixed(2)` |
| zera wiodące do szerokości 5 | `n.toString().padLeft(5, '0')` |
| wyrównanie do lewej na 10 znaków | `'${s.padRight(10)}\|'` |
| zapis szesnastkowy / binarny | `n.toRadixString(16)` / `toRadixString(2)` |
| notacja wykładnicza | `x.toStringAsExponential(2)` |

```dart
void main() {
  var produkty = {'chleb': 4.5, 'masło': 12.99, 'sól': 2.0};
  for (final wpis in produkty.entries) {
    var nazwa = wpis.key.padRight(8, '.');
    var cena = wpis.value.toStringAsFixed(2).padLeft(6);
    print('$nazwa$cena zł');
  }
  print(255.toRadixString(16).toUpperCase());
}
// Oczekiwane wyjście:
// chleb...  4.50 zł
// masło... 12.99 zł
// sól.....  2.00 zł
// FF
```

Do formatowania zależnego od języka (separatory tysięcy, waluty, daty po polsku) służy pakiet `intl` — używany powszechnie we Flutterze.

---

## Unicode: jednostki kodu, runes i grafemy

To najważniejsza część modułu. Tekst w Unicode ma trzy poziomy:

1. **Jednostki kodu (code units)** — to, co jest w pamięci. W UTF-8 to bajty, w Dart — 16-bitowe jednostki UTF-16.
2. **Punkty kodowe (code points)** — numery znaków Unicode, np. `ą` = U+0105, 😀 = U+1F600. W Dart to po prostu `int`, dostępne przez `s.runes`.
3. **Grafemy (grapheme clusters)** — to, co użytkownik widzi jako jeden znak. Może składać się z kilku punktów kodowych: flaga 🇵🇱 to dwa, `é` zapisane jako `e` + znak łączący to dwa.

W UTF-16 znaki o numerach do U+FFFF (w tym wszystkie polskie litery) zajmują jedną jednostkę, a pozostałe (emoji, rzadkie pismo) — dwie, tzw. **parę zastępczą** (surrogate pair).

```dart
import 'dart:convert';

void main() {
  var slowo = 'zażółć';
  print('${slowo.length} jednostek, ${utf8.encode(slowo).length} bajtów UTF-8');

  var e = 'a😀b';
  print(e.length); // a + 2 jednostki emoji + b
  print(e.runes.length); // 3 punkty kodowe
  print(e.codeUnits); // surowe jednostki UTF-16
  print(e.runes.toList()); // punkty kodowe
  print(e[1] == '😀'); // e[1] to tylko połowa pary zastępczej
  print('🇵🇱'.runes.length); // flaga = 2 punkty kodowe, 1 grafem
}
// Oczekiwane wyjście:
// 6 jednostek, 10 bajtów UTF-8
// 4
// 3
// [97, 55357, 56832, 98]
// [97, 128512, 98]
// false
// 2
```

Dla tekstu `zażółć`: 10 bajtów w UTF-8, 6 punktów kodowych i `length` równe 6. Dla polskiego tekstu `length` w Dart „przypadkiem” liczy znaki — i to usypia czujność, dopóki w danych nie pojawi się emoji.

### Gdzie to boli

- **`substring` i `s[i]` mogą przeciąć parę zastępczą.** Skracanie `tekst.substring(0, 10)` w polu „podgląd wiadomości” potrafi zostawić połowę emoji, która wyświetli się jako `�`.
- **Odwracanie napisu przez `split('')`** odwraca jednostki kodu i psuje emoji.
- **Limit długości** (np. „maksymalnie 280 znaków”) liczony przez `length` jest niezgodny z tym, co widzi użytkownik.

```dart
void main() {
  var tekst = 'ok😀!';
  // Źle: odwracanie jednostek UTF-16 rozbija parę zastępczą
  var zle = tekst.split('').reversed.join();
  // Lepiej: odwracanie punktów kodowych
  var dobrze = String.fromCharCodes(tekst.runes.toList().reversed);
  print(zle == dobrze);
  print(dobrze);
}
// Oczekiwane wyjście:
// false
// !😀ko
```

Runes rozwiązują problem par zastępczych, ale **nie grafemów**: flaga 🇵🇱 odwrócona po punktach kodowych zamieni się w inną flagę, a `e` + akcent rozdzieli się. Do pracy z grafemami służy pakiet [`characters`](https://pub.dev/packages/characters) (rozszerzenie `tekst.characters`), którego używa Flutter. Zasada praktyczna:

| Zadanie | Użyj |
|---------|------|
| parsowanie formatów ASCII (CSV, JSON, protokoły) | jednostek kodu: `s[i]`, `codeUnitAt`, `substring` |
| analiza znaków Unicode (klasy znaków, kody) | `runes` |
| wszystko, co dotyczy tego, co widzi użytkownik (długość, przycinanie, kursor) | `characters` |

### Iterowanie po napisie

W Dart `String` nie jest kolekcją — pętla `for-in` po napisie się nie skompiluje:

```dart
// ❌ BŁĄD KOMPILACJI — String nie jest Iterable
void main() {
  for (final znak in 'abc') {
    print(znak);
  }
  // error: The type 'String' used in the 'for' loop must implement 'Iterable'.
}
```

```dart
// ✅ POPRAWNIE — iteracja po punktach kodowych
void main() {
  for (final r in 'Łódź'.runes) {
    print('${String.fromCharCode(r)} U+${r.toRadixString(16).toUpperCase()}');
  }
}
// Oczekiwane wyjście:
// Ł U+141
// ó U+F3
// d U+64
// ź U+17A
```

`String.fromCharCode` zamienia punkt kodowy z powrotem na napis.

### Porównywanie i sortowanie

`==` porównuje jednostki kodu: dwa napisy wyglądające identycznie, ale zapisane inaczej (`é` jako jeden punkt kodowy albo jako `e` + akcent), **nie są równe**. `compareTo` i `sort()` porządkują według wartości jednostek UTF-16 — nie według alfabetu:

```dart
void main() {
  var slowa = ['żaba', 'Zenek', 'ala', 'ąkla', 'Ola'];
  slowa.sort();
  print(slowa);
  print('é' == 'é'); // é na dwa sposoby
}
// Oczekiwane wyjście:
// [Ola, Zenek, ala, ąkla, żaba]
// false
```

Wielkie litery wypadają przed małymi, a polskie litery za całym alfabetem łacińskim. Sortowanie zgodne z polskim alfabetem wymaga reguł językowych (collation), których `dart:core` nie ma.

> **Pułapka:** `compareTo` porównuje jednostki UTF-16, a wiele systemów (np. porównujących bajty UTF-8) porządkuje napisy według punktów kodowych. Dla znaków spoza BMP (emoji) te dwie kolejności bywają różne. Jeśli porządek napisów ma być identyczny na serwerze i w aplikacji w Darcie (np. klucze w synchronizacji), nie polegaj na `compareTo` — porównuj bajty z `utf8.encode` albo używaj identyfikatorów ASCII.

---

## Budowanie napisów: `StringBuffer`

Napisy są niezmienne, więc `wynik += fragment` w pętli za każdym razem kopiuje całość — przy wielu iteracjach to koszt kwadratowy. Do budowania napisu kawałek po kawałku służy `StringBuffer`:

```dart
void main() {
  var bufor = StringBuffer();
  for (var i = 1; i <= 3; i++) {
    bufor.write('wiersz $i');
    bufor.write(i < 3 ? ', ' : '\n');
  }
  bufor.writeln('koniec'); // write + znak nowej linii
  bufor.writeAll(['a', 'b', 'c'], '-'); // jak join, ale do bufora
  print(bufor.toString());
  print('Długość: ${bufor.length}');
}
// Oczekiwane wyjście:
// wiersz 1, wiersz 2, wiersz 3
// koniec
// a-b-c
// Długość: 41
```

Przy kilku fragmentach wystarczy interpolacja albo `join` na liście — `StringBuffer` ma sens w pętlach i przy generowaniu większych tekstów (raportów, plików).

---

## Napisy i bajty

Gdy potrzebujesz bajtów (pliki, sieć, sumy kontrolne), konwersję robisz jawnie przez `dart:convert`:

```dart
import 'dart:convert';

void main() {
  var bajty = utf8.encode('Łódź');
  print(bajty);
  print(utf8.decode(bajty));
}
// Oczekiwane wyjście:
// [197, 129, 195, 179, 100, 197, 186]
// Łódź
```

Więcej o kodowaniach i JSON-ie w [10.5](../10-standard-library/05-dart-convert.md), o danych binarnych w [10.6](../10-standard-library/06-dart-math-typed.md).

> **We Flutterze:** widżety tekstowe rysują grafemy poprawnie, ale logika aplikacji (przycinanie podglądu, liczniki znaków, walidacja długości) jest po twojej stronie. Flutter sam używa pakietu `characters`, np. licząc znaki w polu tekstowym z limitem długości — rób tak samo, gdy liczysz „znaki” widoczne dla użytkownika.

---

## Podsumowanie

- Napisy są niezmienne; interpolacja `$x` / `${…}` zastępuje ciągi formatujące, metody `toStringAsFixed`, `padLeft`, `toRadixString` formatują liczby.
- `String` to sekwencja jednostek UTF-16: `length` nie jest liczbą bajtów ani liczbą widocznych znaków.
- `s[i]` zwraca jednoliterowy `String` (jedną jednostkę kodu), nie bajt ani runę. `substring` może przeciąć parę zastępczą.
- Po punktach kodowych iterujesz przez `runes`; `String` nie jest `Iterable`.
- To, co użytkownik widzi jako znak, to grafem — obsługuje go pakiet `characters`.
- `==`, `compareTo` i `sort` działają na jednostkach kodu: wielkie litery przed małymi, polskie litery na końcu.
- Napisy budowane w pętli składaj w `StringBuffer`; bajty uzyskasz przez `utf8.encode`.

---

## Ćwiczenia

### Ćwiczenie 1: Długości (przewidź wynik)

Co wypisze program? Dodatkowo: ile bajtów zajmuje każdy z tych napisów w UTF-8?

```dart
void main() {
  var napisy = ['ok', 'źdźbło', '👍', 'é'];
  for (final s in napisy) {
    print('${s.length} ${s.runes.length}');
  }
}
```

<details><summary>Odpowiedź</summary>

```
2 2
6 6
2 1
2 2
```

`ok` — 2 jednostki, 2 punkty kodowe (UTF-8: 2 bajty). `źdźbło` — polskie litery mieszczą się w jednej jednostce UTF-16 (UTF-8: 9 bajtów, bo `ź`, `ź` i `ł` zajmują po 2). `👍` — para zastępcza: 2 jednostki, 1 punkt kodowy (UTF-8: 4 bajty). `e` + akcent łączący — 2 punkty kodowe, choć widać jeden znak (UTF-8: 3 bajty).

</details>

### Ćwiczenie 2: Podgląd wiadomości (znajdź błąd)

Funkcja ma skracać wiadomość do `n` „znaków” i dodawać wielokropek. Programista przetestował ją na polskim tekście i wszystko działało. Co pójdzie źle i jak to poprawić bez zewnętrznych pakietów, tak by przynajmniej nie rozcinać par zastępczych?

```dart
String podglad(String tekst, int n) {
  if (tekst.length <= n) {
    return tekst;
  }
  return '${tekst.substring(0, n)}…';
}

void main() {
  print(podglad('Zażółć gęślą jaźń', 6));
  print(podglad('Super😀😀', 6));
}
// Oczekiwane wyjście:
// Zażółć…
// Super�…
```

<details><summary>Odpowiedź</summary>

`length` i `substring` liczą jednostki UTF-16. W drugim przypadku szósta jednostka to pierwsza połowa pary zastępczej 😀, więc wynik kończy się niepoprawnym znakiem `�`. Działając na punktach kodowych, nigdy nie przetniesz pary zastępczej (grafemy złożone, jak flagi, nadal wymagają pakietu `characters`).

```dart
String podglad(String tekst, int n) {
  final punkty = tekst.runes.toList();
  if (punkty.length <= n) {
    return tekst;
  }
  return '${String.fromCharCodes(punkty.take(n))}…';
}

void main() {
  print(podglad('Zażółć gęślą jaźń', 6));
  print(podglad('Super😀😀', 6));
}
// Oczekiwane wyjście:
// Zażółć…
// Super😀…
```

</details>

### Ćwiczenie 3: Raport (przepisz idiomatycznie)

Program działa, ale dopełnia napisy spacjami w pętlach `while` i dokleja kolejne wiersze do napisu przez `+=`. Przepisz go idiomatycznie, z tym samym wyjściem.

```dart
void main() {
  var nazwy = ['kawa', 'herbata', 'sok'];
  var ceny = [9.5, 7.0, 6.25];
  var raport = '';
  for (var i = 0; i < nazwy.length; i++) {
    var nazwa = nazwy[i];
    while (nazwa.length < 8) {
      nazwa = '$nazwa ';
    }
    var cena = ceny[i].toStringAsFixed(2);
    while (cena.length < 6) {
      cena = ' $cena';
    }
    raport += '$nazwa$cena\n';
  }
  print(raport.substring(0, raport.length - 1));
}
// Oczekiwane wyjście:
// kawa      9.50
// herbata   7.00
// sok       6.25
```

<details><summary>Rozwiązanie referencyjne</summary>

Ręczne pętle dopełniające zastępują `padRight` (wyrównanie do lewej) i `padLeft` (wyrównanie do prawej). Zamiast doklejać wiersze przez `+=` (każde doklejenie kopiuje cały dotychczasowy napis), składasz je w `StringBuffer`. Pętla z indeksem `i` to klasyczny `for` (o `.indexed` w [2.1](../02-control-flow/01-conditionals-loops.md)). `print` dodaje własny znak nowej linii, więc ostatni `\n` usuwamy przez `trimRight`.

```dart
void main() {
  var nazwy = ['kawa', 'herbata', 'sok'];
  var ceny = [9.5, 7.0, 6.25];
  var b = StringBuffer();
  for (var i = 0; i < nazwy.length; i++) {
    b.writeln('${nazwy[i].padRight(8)}${ceny[i].toStringAsFixed(2).padLeft(6)}');
  }
  print(b.toString().trimRight());
}
// Oczekiwane wyjście:
// kawa      9.50
// herbata   7.00
// sok       6.25
```

</details>

### Ćwiczenie 4: Polskie znaki w tekście (zadanie)

Napisz funkcję `Map<String, int> polskieZnaki(String tekst)`, która zlicza wystąpienia liter `ąćęłńóśźż` (bez rozróżniania wielkości liter) i zwraca mapę tylko z literami, które wystąpiły, w kolejności pierwszego wystąpienia. Dodatkowo wypisz, ile **bajtów więcej** zajmuje tekst w UTF-8 niż liczba jego punktów kodowych.

| Wejście | Wyjście |
|---------|---------|
| `'Zażółć gęślą jaźń'` | `{ż: 1, ó: 1, ł: 1, ć: 1, ę: 1, ś: 1, ą: 1, ź: 1, ń: 1}` i `nadmiar UTF-8: 9` |

Wskazówki:

1. Iteruj po `toLowerCase().runes` i zamieniaj każdy punkt kodowy na napis przez `String.fromCharCode`.
2. Do zliczania w mapie przyda się `m[k] = (m[k] ?? 0) + 1` (null safety z [1.3](03-null-safety.md)); domyślna mapa pamięta kolejność wstawiania.
3. Liczbę bajtów da `utf8.encode(tekst).length`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';

const polskie = 'ąćęłńóśźż';

Map<String, int> polskieZnaki(String tekst) {
  var wynik = <String, int>{};
  for (final r in tekst.toLowerCase().runes) {
    final znak = String.fromCharCode(r);
    if (polskie.contains(znak)) {
      wynik[znak] = (wynik[znak] ?? 0) + 1;
    }
  }
  return wynik;
}

void main() {
  const tekst = 'Zażółć gęślą jaźń';
  print(polskieZnaki(tekst));
  final nadmiar = utf8.encode(tekst).length - tekst.runes.length;
  print('nadmiar UTF-8: $nadmiar');
}
// Oczekiwane wyjście:
// {ż: 1, ó: 1, ł: 1, ć: 1, ę: 1, ś: 1, ą: 1, ź: 1, ń: 1}
// nadmiar UTF-8: 9
```

Każda z dziewięciu polskich liter w tym tekście zajmuje w UTF-8 dwa bajty zamiast jednego — stąd nadmiar 9. W UTF-16 (w Darcie) każda zajmuje jedną jednostkę, więc `length` równa się liczbie punktów kodowych.

</details>

---

**Następny moduł:** [Kolekcje: List, Set, Map i Iterable](05-collections.md)
