---
id: "10.6"
title: "dart:math i dart:typed_data"
difficulty: "intermediate"
section: "10-standard-library"
prerequisites:
  - "Operatory"
  - "Rozszerzenia: extension methods i extension types"
  - "dart:convert — JSON i kodowania"
---

# 10.6 dart:math i dart:typed_data

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Operatory](../01-basics/02-operators.md), [Rozszerzenia: extension methods i extension types](../09-libraries/02-extensions.md), [dart:convert — JSON i kodowania](05-dart-convert.md)
- **Cele nauki:**
  1. Generować liczby losowe powtarzalnie (`Random(ziarno)`) i bezpiecznie (`Random.secure()`) oraz znać ograniczenia `nextInt`.
  2. Korzystać z funkcji `dart:math`, wiedząc, gdzie mogą zaskoczyć (`pow` na `int`, brak `log10`).
  3. Pracować na bajtach przez `Uint8List` i spółkę: rozróżniać kopie od widoków na tę samą pamięć.
  4. Czytać i zapisywać formaty binarne przez `ByteData` z jawną kolejnością bajtów.

---

## W pigułce

| Zadanie | W Dart | Na co uważać |
|---------|--------|--------------|
| Powtarzalne liczby losowe | `Random(42)` | Sekwencja może się zmienić między wersjami SDK. |
| Liczby losowe do kryptografii | `Random.secure()` | Zwykły `Random` nie nadaje się do tokenów i haseł. |
| Losowa liczba z zakresu | `rng.nextInt(n)` | `n` co najwyżej 2³². |
| Potęgowanie | `pow(x, y)` → `num` | `pow(int, int)` to `int` i **zawija się** po cichu. |
| Bufor bajtów | `Uint8List` | **Stała długość**, brak `add`; zapis obcina wartość do 8 bitów. |
| Rosnący bufor bajtów | `BytesBuilder` | `takeBytes()` czyści budowniczego. |
| Fragment bufora | `b.sublist(2, 5)` **kopiuje**, `Uint8List.sublistView(b, 2, 5)` współdzieli | Pomyłka daje cichy błąd albo zbędne kopiowanie. |
| Kopiowanie do istniejącej listy | `dst.setRange(start, end, src)` | — |
| Porównanie zawartości | `a.rangeEquals(0, a.length, b)` (3.14) | `==` porównuje tożsamość! |
| Liczby w formacie binarnym | `ByteData.sublistView(b).getUint32(0, Endian.little)` | `ByteData` domyślnie big-endian, widoki list — kolejność **hosta**. |
| Wywołania bibliotek C | `dart:ffi` | Sekcja 7; tylko platformy natywne. |

---

## 1. Liczby losowe: `Random`

`Random(ziarno)` to generator pseudolosowy z jawnym ziarnem. Ta sama wartość ziarna daje tę samą sekwencję w danej wersji SDK, co przydaje się w testach i symulacjach. Dokumentacja zastrzega jednak, że algorytm **może się zmienić między wersjami**. Nie zapisuj więc „wylosowanych” wyników w plikach oczekiwanych testów na lata. `Random()` bez argumentu dostaje losowe ziarno.

```dart
import 'dart:math';

/// Liczba całkowita z przedziału [od, doWlacznie].
int losujZakres(Random rng, int od, int doWlacznie) =>
    od + rng.nextInt(doWlacznie - od + 1);

void main() {
  final rng = Random(42);
  print([rng.nextInt(6) + 1, rng.nextInt(6) + 1]); // rzuty kością
  print(rng.nextDouble()); // [0.0, 1.0)
  print(rng.nextBool());
  print(losujZakres(rng, -5, 5));

  final talia = [for (var i = 1; i <= 8; i++) i]..shuffle(Random(7));
  print(talia);

  try {
    rng.nextInt(1 << 40); // więcej niż 2^32
  } on RangeError {
    print('nextInt: max to 2^32');
  }
}
// Oczekiwane wyjście (dla tej wersji SDK):
// [2, 1]
// 0.6041479725361217
// false
// -3
// [2, 1, 4, 6, 7, 3, 8, 5]
// nextInt: max to 2^32
```

Większe zakresy złożysz z dwóch wywołań (`(rng.nextInt(1 << 32) << 32) | rng.nextInt(1 << 32)`) albo wylosujesz bajty.

### Sekrety: `Random.secure()`

`Random.secure()` korzysta z kryptograficznie bezpiecznego źródła systemu operacyjnego. Nie przyjmuje ziarna. Tokeny sesji, hasła jednorazowe i klucze generuj wyłącznie nim. Zwykłe `Random` da się przewidzieć po kilku obserwacjach.

```dart
import 'dart:convert';
import 'dart:math';
import 'dart:typed_data';

/// Losowy token: n bezpiecznych bajtów zakodowanych jako base64url bez dopełnienia.
String token(int bajtow) {
  final rng = Random.secure();
  final b = Uint8List(bajtow);
  for (var i = 0; i < b.length; i++) {
    b[i] = rng.nextInt(256);
  }
  return base64Url.encode(b).replaceAll('=', '');
}

void main() {
  final t = token(32);
  print('długość: ${t.length}, tylko znaki URL: ${RegExp(r'^[A-Za-z0-9_-]+$').hasMatch(t)}');
  print('różne: ${token(16) != token(16)}');
}
// Oczekiwane wyjście:
// długość: 43, tylko znaki URL: true
// różne: true
```

---

## 2. Funkcje matematyczne

`dart:math` zawiera funkcje najwyższego poziomu (`min`, `max`, `sqrt`, `pow`, `exp`, `log`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`) i stałe (`pi`, `e`, `ln2`, `ln10`, `sqrt2`). Zaokrąglanie (`round`, `floor`, `ceil`, `truncate`), `abs` i `clamp` są **metodami** liczb, nie funkcjami.

```dart
import 'dart:math';

void main() {
  print(min(3, 8)); // min/max są generyczne: dla dwóch int dają int
  print(max(2.5, 1));
  print(sqrt(2)); // zawsze double
  print(pow(2, 10)); // int ^ int = int
  print(pow(2.0, 10)); // double, gdy któryś argument jest double
  print(pow(2, -1)); // ujemny wykładnik → double

  print(log(100) / ln10); // brak log10 — dzielimy logarytm naturalny
  print(atan2(1, 1) * 180 / pi); // radiany → stopnie

  print(sin(pi)); // nie dokładnie 0 — pi to przybliżenie
  print(cos(pi)); // a to akurat wychodzi dokładnie

  print((-7.5).abs().clamp(0, 5));
  print(min(1, double.nan)); // NaN „zaraża” min/max
}
// Oczekiwane wyjście:
// 3
// 2.5
// 1.4142135623730951
// 1024
// 1024.0
// 0.5
// 2.0
// 45.0
// 1.2246467991473532e-16
// -1.0
// 5
// NaN
```

> **Pułapka:** w wielu językach potęgowanie zawsze zwraca liczbę zmiennoprzecinkową. W Darcie `pow` dla dwóch `int` liczy na liczbach całkowitych i **przepełnia się po cichu**, jak każdy `int` (moduł [1.2](../01-basics/02-operators.md)). Do dużych wykładników używaj `BigInt.pow` (moduł [10.1](01-dart-core.md)).

```dart
import 'dart:math';

void main() {
  print(pow(2, 62));
  print(pow(2, 63)); // przekroczony zakres int64 → wartość ujemna
  print(pow(2, 64)); // wszystkie bity „wypadły” → 0
  print(pow(2.0, 64)); // double: duża, przybliżona wartość
  print(BigInt.two.pow(64));
}
// Oczekiwane wyjście:
// 4611686018427387904
// -9223372036854775808
// 0
// 18446744073709552000.0
// 18446744073709551616
```

### Punkty i prostokąty: rekordy zamiast `Point`

`dart:math` zawiera też klasy `Point`, `Rectangle` i `MutableRectangle`. Dokumentacja SDK oznacza je jako **przestarzałe w praktyce** („Legacy: new usages are discouraged”) i planuje ich wycofanie. Zamiast nich używaj rekordów, które dają równość strukturalną za darmo, ewentualnie z rozszerzeniem (moduł [9.2](../09-libraries/02-extensions.md)). We Flutterze odpowiednikami są `Offset`, `Size` i `Rect` z `dart:ui`.

```dart
import 'dart:math';

typedef Punkt = ({double x, double y});

extension GeometriaPunktu on Punkt {
  double odlegloscDo(Punkt p) => sqrt(pow(p.x - x, 2) + pow(p.y - y, 2));
  Punkt operator +(Punkt p) => (x: x + p.x, y: y + p.y);
}

void main() {
  const Punkt a = (x: 0, y: 0);
  const Punkt b = (x: 3, y: 4);
  print(a.odlegloscDo(b));
  print(b + (x: 1, y: 1));
  print(b == (x: 3.0, y: 4.0)); // równość strukturalna: porównywane są pola
}
// Oczekiwane wyjście:
// 5.0
// (x: 4.0, y: 5.0)
// true
```

---

## 3. Typowane listy: `Uint8List` i rodzina

Zwykła `List<int>` przechowuje elementy jako wskaźniki lub małe liczby oznaczone tagiem, po 8 bajtów na element na 64-bitowej maszynie. Typowane listy z `dart:typed_data` trzymają liczby w ciągłym buforze o stałym rozmiarze elementu, jak zwykła tablica bajtów w pamięci. Tego typu oczekują API plików, gniazd i kodeków: `readAsBytes`, `utf8.encode` i `Socket` używają `Uint8List`.

| Typ | Bajtów | Zakres |
|-----|--------|--------|
| `Uint8List` / `Int8List` | 1 | 0…255 / −128…127 |
| `Uint8ClampedList` | 1 | 0…255, wartości spoza zakresu są **przycinane** |
| `Uint16List` / `Int16List` | 2 | |
| `Uint32List` / `Int32List` | 4 | |
| `Uint64List` / `Int64List` | 8 | niedostępne na web |
| `Float32List` / `Float64List` | 4 / 8 | `float32` / `float64` |

Dwie cechy odróżniają je od zwykłych list:

- **Stała długość.** `add`, `addAll` i `remove` rzucają `UnsupportedError`. Nie ma `append`. Bufor rosnący daje `BytesBuilder` (sekcja 6).
- **Obcięcie przy zapisie.** Wartość spoza zakresu jest obcinana do najniższych bitów (256 → 0, −1 → 255), bez wyjątku. Wyjątkiem jest `Uint8ClampedList`, która przycina do 0 albo 255.

```dart
import 'dart:typed_data';

void main() {
  final b = Uint8List(4); // wypełniona zerami
  b[0] = 255;
  b[1] = 256; // → 0
  b[2] = -1; // → 255
  b[3] = 300; // → 44 (300 & 0xFF)
  print(b);
  print(Uint8ClampedList.fromList([300, -5, 128]));
  print(Float32List.fromList([0.1])[0]); // precyzja float32

  try {
    b.add(1);
  } on UnsupportedError catch (e) {
    print('UnsupportedError: ${e.message}');
  }

  // == porównuje tożsamość, nie zawartość (jak dla każdej List).
  final x = Uint8List.fromList([1, 2, 3]);
  final y = Uint8List.fromList([1, 2, 3]);
  print('${x == y} ${x.rangeEquals(0, x.length, y)}'); // rangeEquals: Dart 3.14
}
// Oczekiwane wyjście:
// [255, 0, 255, 44]
// [255, 0, 128]
// 0.10000000149011612
// UnsupportedError: Cannot add to a fixed-length list
// false true
```

---

## 4. Kopie i widoki

Każda typowana lista jest **widokiem** na `ByteBuffer`, czyli surowy blok pamięci. Wiele widoków może patrzeć na ten sam bufor, każdy z własnym przesunięciem (`offsetInBytes`) i długością.

| Operacja | Wynik |
|----------|-------|
| `b.sublist(2, 5)` | **nowa kopia** |
| `Uint8List.sublistView(b, 2, 5)` | widok na tę samą pamięć |
| `Uint8List.fromList(b)` | kopia |
| `dst.setRange(0, n, src)` | kopiowanie do istniejącej listy |

```dart
import 'dart:typed_data';

void main() {
  final dane = Uint8List.fromList([10, 20, 30, 40, 50]);

  final kopia = dane.sublist(1, 3); // to kopia, nie widok
  kopia[0] = 99;
  print('po zmianie kopii: $dane');

  final widok = Uint8List.sublistView(dane, 1, 3); // widok na bajty 1–2 tej samej pamięci
  widok[0] = 99;
  print('po zmianie widoku: $dane');
  print('widok: $widok, offset w buforze: ${widok.offsetInBytes}');

  final cel = Uint8List(6);
  cel.setRange(2, 5, dane); // kopiuje dane[0..2] do cel[2..4]
  print('cel: $cel');
}
// Oczekiwane wyjście:
// po zmianie kopii: [10, 20, 30, 40, 50]
// po zmianie widoku: [10, 99, 30, 40, 50]
// widok: [99, 30], offset w buforze: 1
// cel: [0, 0, 10, 99, 30, 0]
```

> **Pułapka:** jeśli przywykłeś, że wycinek tablicy współdzieli z nią pamięć, odruchowe `b.sublist(...)` działa poprawnie, ale kopiuje dane, co przy dużych buforach kosztuje. Tam, gdzie liczysz na współdzielenie (zapis przez fragment), daje cichy błąd: zmiany trafiają do kopii.

### Pułapka: `.buffer` to cały bufor, nie twój fragment

`lista.buffer` zwraca **cały** `ByteBuffer`, także jeśli `lista` jest widokiem na jego środek. `widok.buffer.asByteData()` zaczyna się więc od bajtu 0 całego bufora, a nie od początku widoku. Wzorzec `bajty.buffer.asByteData()` działa tylko przypadkiem, gdy lista zaczyna się na początku własnego bufora. Wycinki gniazd, `BytesBuilder` i `sublistView` często tego nie spełniają.

```dart
import 'dart:typed_data';

void main() {
  // Dwa rekordy po 2 bajty (Uint16 big-endian): 1 i 2.
  final plik = Uint8List.fromList([0, 1, 0, 2]);
  final drugi = Uint8List.sublistView(plik, 2); // widok na drugi rekord

  print('źle:   ${drugi.buffer.asByteData().getUint16(0)}'); // czyta rekord 1!
  print('dobrze: ${ByteData.sublistView(drugi).getUint16(0)}');
  // Równoważnie: drugi.buffer.asByteData(drugi.offsetInBytes, drugi.lengthInBytes)
}
// Oczekiwane wyjście:
// źle:   1
// dobrze: 2
```

Reguła: **`ByteData.sublistView(lista)`** zamiast `lista.buffer.asByteData()`. Analogicznie `Uint8List.sublistView(...)` zamiast `lista.buffer.asUint8List()`.

---

## 5. `ByteData` i kolejność bajtów

`ByteData` to widok, przez który czytasz i zapisujesz liczby dowolnego typu pod dowolnym przesunięciem: `getUint16`, `setInt32`, `getFloat64` itd. Każda metoda wielobajtowa przyjmuje opcjonalny argument `Endian`:

- **domyślnie `Endian.big`** (kolejność sieciowa),
- `Endian.little` — kolejność procesorów x86 i ARM,
- `Endian.host` — kolejność maszyny, na której działa program.

Natomiast widoki typowanych list (`bufor.asUint32List()`, `Uint32List.view(...)`) zawsze używają **kolejności hosta**, bo po prostu interpretują surową pamięć. Ta sama biblioteka ma więc dwie różne domyślne kolejności:

```dart
import 'dart:typed_data';

void main() {
  final dane = ByteData(4)..setUint32(0, 1); // bez Endian → big-endian
  print(Uint8List.sublistView(dane)); // [0, 0, 0, 1]

  // Ten sam bufor jako Uint32List — kolejność hosta (little-endian na x86/ARM).
  print(dane.buffer.asUint32List()[0]);
  print('host little-endian: ${Endian.host == Endian.little}');

  dane.setUint32(0, 1, Endian.little);
  print(Uint8List.sublistView(dane)); // [1, 0, 0, 0]
  print(dane.getUint32(0, Endian.little));
}
// Oczekiwane wyjście:
// [0, 0, 0, 1]
// 16777216
// host little-endian: true
// [1, 0, 0, 0]
// 1
```

Zasada: przy formatach plików i protokołach **zawsze podawaj `Endian` jawnie**, nawet gdy domyślny jest właściwy. Czytelnik nie musi wtedy pamiętać, jaki jest domyślny.

Widoki typowanych list wymagają **wyrównania**: `bufor.asInt32List(1)` rzuci `RangeError`, bo przesunięcie musi być wielokrotnością 4. `ByteData` czyta spod dowolnego przesunięcia. Do parsowania nagłówków używaj więc `ByteData`.

### Rekord binarny o stałym układzie

Format „pomiaru czujnika”: `Uint16` id, `Uint32` znacznik czasu, `Float64` temperatura, razem 14 bajtów, little-endian. Układ jest dokładnie taki, jaki zapiszesz: **bez wyrównania i dopełnienia**. Struktura z tymi samymi polami w pamięci natywnej (z wyrównaniem) miałaby zwykle 16 bajtów.

```dart
import 'dart:typed_data';

typedef Pomiar = ({int id, int czas, double temperatura});

const rozmiarPomiaru = 14;

void zapiszPomiar(ByteData d, int offset, Pomiar p) {
  d
    ..setUint16(offset, p.id, Endian.little)
    ..setUint32(offset + 2, p.czas, Endian.little)
    ..setFloat64(offset + 6, p.temperatura, Endian.little);
}

Pomiar czytajPomiar(ByteData d, int offset) => (
      id: d.getUint16(offset, Endian.little),
      czas: d.getUint32(offset + 2, Endian.little),
      temperatura: d.getFloat64(offset + 6, Endian.little),
    );

void main() {
  final pomiary = <Pomiar>[
    (id: 1, czas: 1700000000, temperatura: 21.5),
    (id: 2, czas: 1700000060, temperatura: -3.25),
  ];

  final plik = Uint8List(rozmiarPomiaru * pomiary.length);
  final zapis = ByteData.sublistView(plik);
  for (final (i, p) in pomiary.indexed) {
    zapiszPomiar(zapis, i * rozmiarPomiaru, p);
  }
  print('${plik.length} bajtów, pierwsze 6: ${plik.sublist(0, 6)}');

  // Odczyt drugiego rekordu przez widok — działa dzięki ByteData.sublistView.
  final drugi = Uint8List.sublistView(plik, rozmiarPomiaru);
  print(czytajPomiar(ByteData.sublistView(drugi), 0));

  try {
    czytajPomiar(ByteData.sublistView(plik), 20); // za mało bajtów
  } on RangeError {
    print('RangeError — Dart sprawdza granice, nie ma przepełnienia bufora');
  }
}
// Oczekiwane wyjście:
// 28 bajtów, pierwsze 6: [1, 0, 0, 241, 83, 101]
// (czas: 1700000060, id: 2, temperatura: -3.25)
// RangeError — Dart sprawdza granice, nie ma przepełnienia bufora
```

---

## 6. `BytesBuilder` — rosnący bufor bajtów

Skoro `Uint8List` ma stałą długość, dane o nieznanym rozmiarze zbierasz w `BytesBuilder`: `addByte`, `add(lista)`, a na końcu `toBytes()` (kopia, budowniczy zostaje) albo `takeBytes()` (bez kopii, budowniczy jest czyszczony). Ramki protokołu sklejasz z nagłówka zapisanego przez `ByteData` i treści.

```dart
import 'dart:convert';
import 'dart:typed_data';

/// Ramka: [typ: Uint8][długość: Uint16 BE][treść UTF-8]
Uint8List ramka(int typ, String tresc) {
  final dane = utf8.encode(tresc);
  final naglowek = ByteData(3)
    ..setUint8(0, typ)
    ..setUint16(1, dane.length, Endian.big);
  return (BytesBuilder(copy: false)
        ..add(Uint8List.sublistView(naglowek))
        ..add(dane))
      .takeBytes();
}

/// Czyta kolejne ramki z bufora; zwraca (typ, treść) dla każdej kompletnej.
List<(int, String)> czytajRamki(Uint8List bufor) {
  final wynik = <(int, String)>[];
  final d = ByteData.sublistView(bufor);
  var poz = 0;
  while (bufor.length - poz >= 3) {
    final typ = d.getUint8(poz);
    final dlugosc = d.getUint16(poz + 1, Endian.big);
    if (bufor.length - poz - 3 < dlugosc) break; // ramka niepełna
    wynik.add((typ, utf8.decode(Uint8List.sublistView(bufor, poz + 3, poz + 3 + dlugosc))));
    poz += 3 + dlugosc;
  }
  return wynik;
}

void main() {
  final strumien = BytesBuilder()
    ..add(ramka(1, 'ping'))
    ..add(ramka(2, 'zażółć'))
    ..add(ramka(3, 'ucięta').sublist(0, 5)); // niepełna ramka na końcu
  print(czytajRamki(strumien.toBytes()));
  print(ramka(1, 'ok'));
}
// Oczekiwane wyjście:
// [(1, ping), (2, zażółć)]
// [1, 0, 2, 111, 107]
```

To ten sam schemat co ramkowanie TCP w module [10.4](04-dart-io.md): dane z sieci dopisujesz do bufora i wyjmujesz z niego tylko kompletne ramki.

---

## 7. `dart:ffi` w skrócie

`dart:ffi` (Foreign Function Interface) pozwala wywoływać funkcje z bibliotek C bez pisania kodu łączącego w C i bez kompilatora C w czasie budowania. Działa na platformach natywnych (nie na webie). Najprostszy przykład wywołuje `getpid` z biblioteki C, już załadowanej do procesu (macOS i Linux):

```dart
import 'dart:ffi';
import 'dart:io';

// Sygnatura po stronie C i odpowiadająca jej sygnatura Darta.
typedef GetPidC = Int32 Function();
typedef GetPidDart = int Function();

void main() {
  final libc = DynamicLibrary.process(); // symbole już załadowane do procesu
  final getpid = libc.lookupFunction<GetPidC, GetPidDart>('getpid');
  print('getpid() z C zgadza się z pid z dart:io: ${getpid() == pid}');
}
// Oczekiwane wyjście:
// getpid() z C zgadza się z pid z dart:io: true
```

Struktury C odwzorowuje się klasami dziedziczącymi po `Struct`, a pola opisuje adnotacjami typów natywnych. `@Packed(1)` wyłącza wyrównanie, tak jak `__attribute__((packed))`:

```dart
import 'dart:ffi';

// struct __attribute__((packed)) pomiar { uint16_t id; uint32_t czas; double temp; };
@Packed(1)
final class PomiarC extends Struct {
  @Uint16()
  external int id;

  @Uint32()
  external int czas;

  @Double()
  external double temp;
}
```

Pamięć natywną (`Pointer<T>`) przydziela się zwykle przez `calloc`/`malloc` z oficjalnego `package:ffi`, a zwalnia ręcznie lub przez `Arena`. Napisy konwertuje się przez `toNativeUtf8()`. Wiązania do całych nagłówków `.h` generuje narzędzie `ffigen`. Obiekty `Pointer` i `DynamicLibrary` **nie mogą** być przesyłane między isolate'ami (moduł [8.4](../08-async/04-isolates.md)). Blokujące wywołanie C blokuje isolate, więc długie wywołania przenosi się do osobnego isolate'a.

> **We Flutterze:** wtyczki (plugins) korzystające z bibliotek natywnych coraz częściej używają `dart:ffi` zamiast kanałów platformy (platform channels). Przykłady to SQLite i kryptografia.

---

## Podsumowanie

1. `Random(ziarno)` daje powtarzalną sekwencję w danej wersji SDK, a `Random.secure()` służy do kryptografii. `nextInt` przyjmuje maksymalnie 2³².
2. `pow(int, int)` liczy na `int` i się zawija. Nie ma `log10`: dziel przez `ln10`. Zaokrąglanie i `clamp` to metody liczb.
3. `Point`/`Rectangle` są oznaczone jako przestarzałe w praktyce. Zastąp je rekordami (z rozszerzeniem), a we Flutterze `Offset`/`Rect`.
4. Typowane listy mają stałą długość i obcinają wartości przy zapisie. `==` porównuje tożsamość, a zawartość porównuje `rangeEquals`.
5. `sublist` kopiuje, `sublistView` współdzieli pamięć. `.buffer` to zawsze **cały** bufor, więc używaj `ByteData.sublistView(lista)`.
6. `ByteData` domyślnie czyta big-endian, a widoki typowanych list używają kolejności hosta. Kolejność bajtów podawaj zawsze jawnie. Układ jest dokładnie taki, jaki zapiszesz, bez dopełnienia.
7. Dane o nieznanym rozmiarze zbieraj w `BytesBuilder`. Biblioteki C wywołujesz przez `dart:ffi`.

---

## Ćwiczenia

### Ćwiczenie 1: Kopia, widok, bajty (Przewidź wynik)

```dart
import 'dart:typed_data';

void main() {
  final b = Uint8List.fromList([1, 2, 3, 4]);
  final s = b.sublist(0, 2);
  final v = Uint8List.sublistView(b, 2);
  s[0] = 100;
  v[0] = 200;
  v[1] = 300;
  print(b);
  print(ByteData.sublistView(b).getUint16(2));
  print(b.buffer.asUint16List()[1]);
}
```

<details><summary>Odpowiedź</summary>

```
[1, 2, 200, 44]
51244
11464
```

- `s` to kopia, więc zapis do niej nie zmienia `b`. `v` to widok na bajty 2–3, więc `b[2] = 200`, a `b[3] = 300 & 0xFF = 44`.
- `ByteData.getUint16(2)` domyślnie czyta big-endian: `200 * 256 + 44 = 51244`.
- `asUint16List()` czyta w kolejności hosta (little-endian): `44 * 256 + 200 = 11464`.

</details>

### Ćwiczenie 2: Drugi rekord czyta pierwszy (Znajdź błąd)

```dart
import 'dart:typed_data';

int czytajId(Uint8List rekord) => rekord.buffer.asByteData().getUint16(0, Endian.little);

void main() {
  final plik = Uint8List.fromList([7, 0, 9, 0]); // dwa rekordy: id=7, id=9
  final ids = [
    for (var off = 0; off < plik.length; off += 2)
      czytajId(plik.sublist(off, off + 2)),
  ];
  print(ids); // [7, 9]

  // „Optymalizacja”: widok zamiast kopii.
  final ids2 = [
    for (var off = 0; off < plik.length; off += 2)
      czytajId(Uint8List.sublistView(plik, off, off + 2)),
  ];
  print(ids2); // programista oczekuje [7, 9]
}
```

Dlaczego druga wersja wypisuje `[7, 7]` i jak naprawić `czytajId`?

<details><summary>Odpowiedź</summary>

`sublist` tworzy nową listę z własnym buforem zaczynającym się od jej pierwszego bajtu, więc `buffer.asByteData()` „przypadkiem” działa. `sublistView` tworzy widok na **wspólny** bufor całego pliku, a `rekord.buffer` to ten cały bufor. `asByteData()` bez argumentów zaczyna się więc od bajtu 0 pliku i zawsze czyta pierwszy rekord. Poprawka: widok `ByteData` musi uwzględniać przesunięcie i długość listy.

```dart
import 'dart:typed_data';

int czytajId(Uint8List rekord) =>
    ByteData.sublistView(rekord).getUint16(0, Endian.little);

void main() {
  final plik = Uint8List.fromList([7, 0, 9, 0]);
  final ids = [
    for (var off = 0; off < plik.length; off += 2)
      czytajId(Uint8List.sublistView(plik, off, off + 2)),
  ];
  print(ids);
}
// Oczekiwane wyjście:
// [7, 9]
```

</details>

### Ćwiczenie 3: Nagłówek pliku (Przepisz idiomatycznie)

Nagłówek ma 10 bajtów: 4 bajty magii `DART`, `Uint16` wersja i `Uint32` liczba rekordów, little-endian. Ta funkcja go czyta, ale składa liczby ręcznymi przesunięciami bitów, zwraca nietypowaną mapę, a przy błędzie zwraca `null` bez podania przyczyny:

```dart
import 'dart:typed_data';

Map<String, dynamic>? czytajNaglowek(Uint8List b) {
  if (b.length < 10) return null;
  final magia = String.fromCharCodes(b.sublist(0, 4));
  if (magia != 'DART') return null;
  final wersja = b[4] | (b[5] << 8);
  final rekordy = b[6] | (b[7] << 8) | (b[8] << 16) | (b[9] << 24);
  return {'magia': magia, 'wersja': wersja, 'rekordy': rekordy};
}
```

Przepisz ją jako `({String magia, int wersja, int rekordy}) czytajNaglowek(Uint8List b)`, która czyta liczby przez `ByteData` z jawną kolejnością bajtów, nie kopiuje danych, a dla złych danych rzuca `FormatException`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:typed_data';

({String magia, int wersja, int rekordy}) czytajNaglowek(Uint8List b) {
  if (b.length < 10) throw const FormatException('za krótki');
  final magia = latin1.decode(Uint8List.sublistView(b, 0, 4)); // bajt = znak
  if (magia != 'DART') throw FormatException('zła magia: $magia');
  final d = ByteData.sublistView(b);
  return (
    magia: magia,
    wersja: d.getUint16(4, Endian.little),
    rekordy: d.getUint32(6, Endian.little),
  );
}

void main() {
  final dobry = Uint8List.fromList([68, 65, 82, 84, 3, 0, 0x10, 0x27, 0, 0, 99]);
  print(czytajNaglowek(dobry));
  for (final zly in [
    Uint8List(5),
    Uint8List.fromList([66, 76, 65, 68, 1, 0, 0, 0, 0, 0]),
  ]) {
    try {
      czytajNaglowek(zly);
    } on FormatException catch (e) {
      print('błąd: ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// (magia: DART, rekordy: 10000, wersja: 3)
// błąd: za krótki
// błąd: zła magia: BLAD
```

`latin1.decode` zamienia każdy bajt na znak o tym samym kodzie i nigdy nie rzuca. `ascii.decode` odrzuciłby bajty powyżej 127.

</details>

### Ćwiczenie 4: Serializacja listy liczb (Zadanie)

Zaimplementuj:

- `Uint8List zakoduj(List<int> liczby)` — format: `Uint32` big-endian z liczbą elementów, potem każda liczba jako `Int32` big-endian,
- `Int32List odkoduj(Uint8List bajty)` — odwrotność. Rzuca `FormatException`, gdy bufor jest krótszy niż 4 bajty albo gdy jego długość nie zgadza się z liczbą elementów z nagłówka. Ma działać także dla `bajty` będących widokiem na środek większego bufora.

Na koniec sprawdź round-trip przez `rangeEquals` (porównaj `Int32List.fromList(oryginal)` z wynikiem).

| Wejście | Wynik |
|---------|-------|
| `zakoduj([10, -20, 30]).length` | `16` |
| `odkoduj(zakoduj([10, -20, 30]))` | `[10, -20, 30]` |
| `odkoduj(Uint8List.fromList([0, 0, 0, 2, 0, 0, 0, 1]))` | `FormatException` (zapowiedziano 2 liczby, jest 1) |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

Uint8List zakoduj(List<int> liczby) {
  final d = ByteData(4 + 4 * liczby.length)
    ..setUint32(0, liczby.length, Endian.big);
  for (final (i, x) in liczby.indexed) {
    d.setInt32(4 + 4 * i, x, Endian.big);
  }
  return Uint8List.sublistView(d);
}

Int32List odkoduj(Uint8List bajty) {
  if (bajty.length < 4) throw const FormatException('brak nagłówka');
  final d = ByteData.sublistView(bajty); // NIE bajty.buffer.asByteData()
  final n = d.getUint32(0, Endian.big);
  if (bajty.length != 4 + 4 * n) {
    throw FormatException('nagłówek: $n liczb, dane: ${(bajty.length - 4) ~/ 4}');
  }
  return Int32List(n)..setAll(0, [for (var i = 0; i < n; i++) d.getInt32(4 + 4 * i, Endian.big)]);
}

void main() {
  final oryginal = [10, -20, 30, 2147483647, -2147483648];
  final bajty = zakoduj(oryginal);
  print('rozmiar: ${bajty.length}');

  // Widok na środek większego bufora — symulacja danych z gniazda.
  final wiekszy = Uint8List(bajty.length + 6)..setRange(3, 3 + bajty.length, bajty);
  final odczyt = odkoduj(Uint8List.sublistView(wiekszy, 3, 3 + bajty.length));
  print(odczyt);

  final wzorzec = Int32List.fromList(oryginal);
  print('round-trip: ${wzorzec.rangeEquals(0, wzorzec.length, odczyt)}');

  try {
    odkoduj(Uint8List.fromList([0, 0, 0, 2, 0, 0, 0, 1]));
  } on FormatException catch (e) {
    print('błąd: ${e.message}');
  }
}
// Oczekiwane wyjście:
// rozmiar: 24
// [10, -20, 30, 2147483647, -2147483648]
// round-trip: true
// błąd: nagłówek: 2 liczb, dane: 1
```

</details>

---

**Następny moduł:** [Testowanie z package:test](../11-testing/01-testing.md)
