---
id: "11.1"
title: "Testowanie z package:test"
difficulty: "intermediate"
section: "11-testing"
prerequisites:
  - "Narzędzia i struktura projektu"
  - "Wyjątki i obsługa błędów"
  - "Strumienie (Stream) i async*"
  - "Biblioteki, pakiety i widoczność"
---

# 11.1 Testowanie z package:test

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Narzędzia i struktura projektu](../00-start/02-narzedzia-i-projekt.md), [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md), [Strumienie (Stream) i async*](../08-async/02-streams.md), [Biblioteki, pakiety i widoczność](../09-libraries/01-libraries-packages.md)
- **Cele nauki:**
  1. Pisać testy z `test`, `group` i `expect`, dobierać dopasowania (matchers) i czytać komunikaty o porażkach
  2. Przygotowywać i sprzątać stan testu (`setUp`, `tearDown`, `addTearDown`)
  3. Testować wyjątki, kod asynchroniczny i strumienie
  4. Zastępować zależności atrapami przez `implements` i pisać testy tabelaryczne w stylu Darta
  5. Uruchamiać wybrane testy, pomijać je, oznaczać tagami i mierzyć pokrycie

## W pigułce

| Konstrukcja | W Dart (`package:test`) | Na co uważać |
|-------------|-------------------------|--------------|
| Biblioteka testowa | zwykła zależność `dev_dependencies: test: ^1.25.6` (dodaje ją `dart create`) | Nie jest częścią SDK. |
| Plik testów | `test/x_test.dart` w osobnym katalogu | Widzi tylko publiczne API (`package:...`), nie elementy z `_`. |
| Test i grupa | `test('opis', () { ... })`, `group('nazwa', () { ... })` wewnątrz `main()` | Testy rejestruje się wywołaniami funkcji, nie deklaracjami. |
| Asercja | `expect(got, want)` lub `expect(got, matcher)` | Pierwsza porażka **rzuca wyjątek** i kończy test. |
| Porównanie kolekcji | `expect([1, 2], [1, 2])` porównuje głęboko i pokazuje różnicę | `==` na listach porównuje tożsamość. |
| Przygotowanie i sprzątanie | `setUp`/`tearDown`, `setUpAll`/`tearDownAll`, `addTearDown` | `addTearDown` wykonuje się w odwrotnej kolejności rejestracji. |
| Katalog tymczasowy | `Directory.systemTemp.createTemp()` + `addTearDown` | — |
| Pomijanie, wybór, tagi | `skip: 'powód'`, `dart test -n Wzorzec`, `@Tags([...])` + `-t`/`-x` | — |
| Pokrycie | `dart test --coverage-path=coverage/lcov.info` | — |
| Równoległość | pliki testowe równolegle (`-j`), testy w pliku po kolei | — |
| Atrapy | klasa z `implements` (lub `package:mocktail`) | Interfejsy są nominalne — `implements` trzeba napisać. |
| Benchmarki, fuzzing | nie ma w `package:test` (benchmarki: `package:benchmark_harness`) | — |

Najważniejsza rzecz: asercja w Darcie to nie ręczny `if` z komunikatem, tylko **dopasowanie** (matcher), które samo opisuje, czego oczekiwało i co dostało. Druga: test nie ma dostępu do prywatnych (`_`) elementów biblioteki, bo leży w innym pliku — testujesz przez publiczne API.

## Projekt do testowania

Przez cały moduł testujemy mały pakiet `sklep`. Utwórz go poleceniem `dart create -t package sklep` (szablon `package` nie ma `bin/`, za to ma `lib/src/`), usuń wygenerowane pliki przykładowe i dodaj poniższe.

```dart nocheck
// Plik: lib/sklep.dart
/// Mały sklep internetowy — kod, który będziemy testować.
library;

export 'src/koszyk.dart';
export 'src/kwota.dart';
export 'src/przelicznik.dart';
```

```dart nocheck
// Plik: lib/src/kwota.dart
final _wzorzecKwoty = RegExp(r'^(\d+)(?:[.,](\d{1,2}))?$');

/// Zamienia tekst w rodzaju "12", "12,5" albo "12.50" na grosze.
///
/// Rzuca [FormatException], gdy tekst nie jest poprawną kwotą.
int parsujGrosze(String tekst) {
  final dopasowanie = _wzorzecKwoty.firstMatch(tekst.trim());
  if (dopasowanie == null) {
    throw FormatException('Niepoprawna kwota', tekst);
  }
  final zlote = int.parse(dopasowanie.group(1)!);
  final grosze = (dopasowanie.group(2) ?? '0').padRight(2, '0');
  return zlote * 100 + int.parse(grosze);
}

/// Formatuje grosze jako "12,50 zł".
String formatujGrosze(int grosze) {
  final zl = grosze ~/ 100;
  final gr = (grosze % 100).toString().padLeft(2, '0');
  return '$zl,$gr zł';
}
```

```dart nocheck
// Plik: lib/src/koszyk.dart
import 'dart:async';

/// Pozycja koszyka: niezmienna i porównywana po wartości.
class const Pozycja(final String nazwa, final int cenaGrosze, final int ilosc) {
  int get wartosc => cenaGrosze * ilosc;

  @override
  bool operator ==(Object other) =>
      other is Pozycja &&
      other.nazwa == nazwa &&
      other.cenaGrosze == cenaGrosze &&
      other.ilosc == ilosc;

  @override
  int get hashCode => Object.hash(nazwa, cenaGrosze, ilosc);

  @override
  String toString() => 'Pozycja($nazwa, $cenaGrosze gr x $ilosc)';
}

class Koszyk {
  final _pozycje = <String, Pozycja>{};
  final _zmiany = StreamController<int>.broadcast();

  /// Emituje nową sumę po każdej zmianie zawartości koszyka.
  Stream<int> get zmianySumy => _zmiany.stream;

  List<Pozycja> get pozycje => List.unmodifiable(_pozycje.values);

  int get suma => _pozycje.values.fold(0, (s, p) => s + p.wartosc);

  void dodaj(String nazwa, int cenaGrosze, {int ilosc = 1}) {
    if (ilosc <= 0) {
      throw ArgumentError.value(ilosc, 'ilosc', 'musi być dodatnia');
    }
    final obecna = _pozycje[nazwa];
    _pozycje[nazwa] = Pozycja(nazwa, cenaGrosze, (obecna?.ilosc ?? 0) + ilosc);
    _zmiany.add(suma);
  }

  void usun(String nazwa) {
    if (_pozycje.remove(nazwa) == null) {
      throw StateError('Brak pozycji: $nazwa');
    }
    _zmiany.add(suma);
  }

  Future<void> zamknij() => _zmiany.close();
}
```

```dart nocheck
// Plik: lib/src/przelicznik.dart
/// Źródło kursów walut — w produkcji np. klient HTTP do API banku.
abstract interface class ZrodloKursow {
  /// Ile złotych kosztuje jedna jednostka [waluta].
  Future<double> kurs(String waluta);
}

class Przelicznik(final ZrodloKursow _zrodlo) {
  final _pamiec = <String, double>{};

  /// Przelicza [grosze] na setne części [waluta] (np. centy).
  /// Kurs każdej waluty pobiera tylko raz.
  Future<int> przelicz(int grosze, String waluta) async {
    final kurs = _pamiec[waluta] ??= await _zrodlo.kurs(waluta);
    return (grosze / kurs).round();
  }
}
```

Zwróć uwagę, że `Przelicznik` dostaje `ZrodloKursow` w konstruktorze zamiast samemu tworzyć klienta HTTP. To wstrzykiwanie zależności przez abstrakcję i właśnie ono pozwoli podstawić atrapę w teście.

## Pierwszy test: `test`, `group`, `expect`

```dart nocheck
// Plik: test/kwota_test.dart
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

void main() {
  group('parsujGrosze', () {
    // Test tabelaryczny: lista rekordów (wejście, oczekiwany wynik).
    const przypadki = [
      ('12', 1200),
      ('12,5', 1250),
      ('12.50', 1250),
      ('0,07', 7),
      ('  3,99 ', 399),
    ];

    for (final (wejscie, oczekiwane) in przypadki) {
      test('"$wejscie" -> $oczekiwane gr', () {
        expect(parsujGrosze(wejscie), equals(oczekiwane));
      });
    }

    for (final zle in ['', 'abc', '12,345', '-5', '1 000']) {
      test('odrzuca "$zle"', () {
        expect(
          () => parsujGrosze(zle),
          throwsA(
            isA<FormatException>().having((e) => e.source, 'source', zle),
          ),
        );
      });
    }
  });

  group('formatujGrosze', () {
    test('dopisuje zera wiodące w groszach', () {
      expect(formatujGrosze(1207), '12,07 zł');
    });

    test('zero', () {
      expect(formatujGrosze(0), '0,00 zł');
    });
  });
}
```

```
$ dart test test/kwota_test.dart
00:00 +0: loading test/kwota_test.dart
00:00 +0: parsujGrosze "12" -> 1200 gr
00:00 +1: parsujGrosze "12,5" -> 1250 gr
00:00 +2: parsujGrosze "12.50" -> 1250 gr
00:00 +3: parsujGrosze "0,07" -> 7 gr
00:00 +4: parsujGrosze "  3,99 " -> 399 gr
00:00 +5: parsujGrosze odrzuca ""
00:00 +6: parsujGrosze odrzuca "abc"
00:00 +7: parsujGrosze odrzuca "12,345"
00:00 +8: parsujGrosze odrzuca "-5"
00:00 +9: parsujGrosze odrzuca "1 000"
00:00 +10: formatujGrosze dopisuje zera wiodące w groszach
00:00 +11: formatujGrosze zero
00:00 +12: All tests passed!
```

Jak to działa:

- Plik testowy to zwykły program z `main()`. Wywołania `test(...)` i `group(...)` **rejestrują** testy; runner wykonuje je później, każdy osobno. Dlatego zwykła pętla `for` może wygenerować wiele testów.
- Pełna nazwa testu to nazwy grup i testu połączone spacjami: `parsujGrosze odrzuca "abc"`. Po niej filtrujesz testy (`-n`).
- `expect(aktualna, oczekiwana)` — jeśli drugi argument nie jest matcherem, zostaje opakowany w `equals(...)`. `expect(x, 5)` i `expect(x, equals(5))` znaczą to samo.
- Nieudany `expect` **rzuca wyjątek** i kończy test — kolejne asercje w tym teście już się nie wykonają. Jeśli chcesz zebrać kilka porażek naraz, rozbij test na mniejsze.

### Testy tabelaryczne

Test tabelaryczny to tabela przypadków (wejście, oczekiwany wynik) i jedna pętla, która dla każdego wiersza rejestruje osobny test. W Darcie tabelą jest **lista rekordów**, a każdy wiersz staje się osobnym wywołaniem `test` z własną nazwą — porażka jednego przypadku nie zatrzymuje pozostałych, a w raporcie od razu widać, który wiersz zawiódł. Destrukturyzacja `for (final (wejscie, oczekiwane) in przypadki)` (moduł 7.1) daje nazwy kolumnom. Przy więcej niż dwóch–trzech kolumnach użyj rekordów z nazwanymi polami: `(nazwa: 'zero', grosze: 0, chcemy: '0,00 zł')` — patrz ćwiczenie 3.

Znana z wielu języków pułapka z domknięciami w pętli (wszystkie domknięcia widzą ostatnią wartość zmiennej) w Darcie nie występuje: `for (final ...)` tworzy nową zmienną w każdej iteracji, więc każdy zarejestrowany test widzi swoje dane.

### Jak wygląda porażka

Celowo zepsuty test:

```dart nocheck
// Plik: test/porazka_test.dart
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

void main() {
  test('formatowanie', () {
    expect(formatujGrosze(1207), '12,7 zł');
  });

  test('pozycje', () {
    final koszyk = Koszyk()..dodaj('chleb', 450);
    expect(koszyk.pozycje, [const Pozycja('chleb', 450, 2)]);
  });
}
```

```
$ dart test test/porazka_test.dart
00:00 +0: loading test/porazka_test.dart
00:00 +0: formatowanie
00:00 +0 -1: formatowanie [E]
  Expected: '12,7 zł'
    Actual: '12,07 zł'
     Which: is different.
            Expected: 12,7 zł
              Actual: 12,07 zł
                         ^
             Differ at offset 3

  package:matcher             expect
  test/porazka_test.dart 6:5  main.<fn>

00:00 +0 -1: pozycje
00:00 +0 -2: pozycje [E]
  Expected: [Pozycja:Pozycja(chleb, 450 gr x 2)]
    Actual: [Pozycja:Pozycja(chleb, 450 gr x 1)]
     Which: at location [0] is Pozycja:<Pozycja(chleb, 450 gr x 1)> instead of Pozycja:<Pozycja(chleb, 450 gr x 2)>

  package:matcher              expect
  test/porazka_test.dart 11:5  main.<fn>

00:00 +0 -2: Some tests failed.
```

`+N` to testy zaliczone, `-N` — niezaliczone, `~N` — pominięte. Kod wyjścia jest różny od zera, więc CI zauważy porażkę. Opis obiektu w komunikacie pochodzi z `toString()` — warto go nadpisywać w klasach z danymi, inaczej zobaczysz bezużyteczne `Instance of 'Pozycja'`.

## Matchery

Matcher to obiekt, który sprawdza wartość i umie opisać, czego oczekiwał. Najczęściej używane:

| Kategoria | Matchery |
|-----------|----------|
| Równość | `equals(x)` (głęboka dla list, map i zbiorów), `same(x)` (tożsamość, `identical`) |
| Wartości | `isTrue`, `isFalse`, `isNull`, `isNotNull`, `isZero`, `isNaN` |
| Liczby | `greaterThan(n)`, `lessThanOrEqualTo(n)`, `inInclusiveRange(a, b)`, `closeTo(x, delta)` |
| Napisy | `contains('x')`, `startsWith`, `endsWith`, `matches(RegExp(...))`, `equalsIgnoringCase` |
| Kolekcje | `isEmpty`, `hasLength(n)`, `contains(e)`, `containsAll([...])`, `unorderedEquals([...])`, `everyElement(m)`, `containsPair(k, v)` |
| Typy | `isA<T>()`, z doprecyzowaniem `.having((x) => x.pole, 'opis', matcher)` |
| Logika | `allOf(m1, m2)`, `anyOf(m1, m2)`, `isNot(m)`, `predicate((x) => ..., 'opis')` |
| Wyjątki | `throwsA(m)`, `throwsArgumentError`, `throwsStateError`, `throwsFormatException`, `throwsUnsupportedError`, `returnsNormally` |
| Asynchroniczne | `completion(m)`, `throwsA` (działa też na `Future`) |
| Strumienie | `emits(m)`, `emitsInOrder([...])`, `emitsDone`, `emitsError(m)`, `emitsThrough(m)`, `neverEmits(m)`, `mayEmit(m)` |

Matchery można zagnieżdżać — `everyElement(isA<Pozycja>().having((p) => p.ilosc, 'ilosc', greaterThan(0)))` sprawdza, że każda pozycja ma dodatnią ilość. Dla `double` zawsze używaj `closeTo`, bo `0.1 + 0.2` to nie `0.3` (arytmetyka zmiennoprzecinkowa IEEE 754).

> **Pułapka:** `expect([1, 2], [1, 2])` przechodzi, bo `equals` porównuje kolekcje element po elemencie (głęboko). Ale `expect(a == b, isTrue)` dla dwóch list **nie przejdzie**, bo `==` na listach porównuje tożsamość. Dla własnych klas `equals` używa ich `==` — bez nadpisanego `operator ==` dwie „równe” instancje są różne. Patrz ćwiczenie 1.

Obok `package:test` istnieje nowsza biblioteka asercji `package:checks` (`check(x).equals(5)`, `check(lista).length.equals(2)`) z lepszymi podpowiedziami w edytorze. Matchery z `expect` są jednak wszechobecne — także we Flutterze.

## Przygotowanie i sprzątanie: `setUp`, `tearDown`

```dart nocheck
// Plik: test/koszyk_test.dart
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

void main() {
  late Koszyk koszyk;

  setUp(() {
    koszyk = Koszyk(); // świeży koszyk przed KAŻDYM testem
  });

  tearDown(() async {
    await koszyk.zamknij();
  });

  group('dodawanie', () {
    test('pusty koszyk ma sumę 0', () {
      expect(koszyk.suma, 0);
      expect(koszyk.pozycje, isEmpty);
    });

    test('sumuje pozycje', () {
      koszyk.dodaj('chleb', 450);
      koszyk.dodaj('masło', 899, ilosc: 2);
      expect(koszyk.suma, 450 + 2 * 899);
    });

    test('ten sam produkt zwiększa ilość', () {
      koszyk.dodaj('chleb', 450);
      koszyk.dodaj('chleb', 450, ilosc: 2);
      expect(koszyk.pozycje, [const Pozycja('chleb', 450, 3)]);
    });

    test('ilość musi być dodatnia', () {
      expect(() => koszyk.dodaj('chleb', 450, ilosc: 0), throwsArgumentError);
    });
  });

  group('usuwanie', () {
    test('usuwa pozycję', () {
      koszyk.dodaj('chleb', 450);
      koszyk.usun('chleb');
      expect(koszyk.suma, 0);
    });

    test('brakująca pozycja to StateError', () {
      expect(
        () => koszyk.usun('kawior'),
        throwsA(
          isA<StateError>().having(
            (e) => e.message,
            'message',
            contains('kawior'),
          ),
        ),
      );
    });
  });

  test('lista pozycji jest tylko do odczytu', () {
    koszyk.dodaj('chleb', 450);
    expect(
      () => koszyk.pozycje.add(const Pozycja('x', 1, 1)),
      throwsUnsupportedError,
    );
  });

  test('strumień zmian emituje kolejne sumy', () async {
    // Oczekiwanie ustawiamy PRZED zmianami: to strumień broadcast,
    // więc zdarzenia wysłane wcześniej przepadłyby.
    final oczekiwanie = expectLater(
      koszyk.zmianySumy,
      emitsInOrder([450, 1350, 900, emitsDone]),
    );

    koszyk.dodaj('chleb', 450);
    koszyk.dodaj('ser', 900);
    koszyk.usun('chleb');
    await koszyk.zamknij();

    await oczekiwanie;
  });
}
```

```
$ dart test test/koszyk_test.dart
00:00 +0: loading test/koszyk_test.dart
00:00 +0: dodawanie pusty koszyk ma sumę 0
00:00 +1: dodawanie sumuje pozycje
00:00 +2: dodawanie ten sam produkt zwiększa ilość
00:00 +3: dodawanie ilość musi być dodatnia
00:00 +4: usuwanie usuwa pozycję
00:00 +5: usuwanie brakująca pozycja to StateError
00:00 +6: lista pozycji jest tylko do odczytu
00:00 +7: strumień zmian emituje kolejne sumy
00:00 +8: All tests passed!
```

- `setUp` działa przed każdym testem w swoim zasięgu (pliku lub grupy), `tearDown` — po każdym, także po porażce. `setUpAll`/`tearDownAll` działają raz na grupę — jak `TestMain`, ale można je zagnieżdżać w grupach.
- `late Koszyk koszyk;` to standardowy idiom: zmienna jest przypisywana w `setUp`, więc nie może mieć inicjalizatora, a nie chcemy typu nullable. `late` gwarantuje, że odczyt przed przypisaniem rzuci błąd zamiast dać `null` (moduł 1.3).
- Każdy test dostaje świeży stan. Testy w pliku wykonują się po kolei, ale nie zakładaj żadnej kolejności — `dart test --test-randomize-ordering-seed=random` szybko wykaże ukryte zależności między testami.

### `addTearDown` — sprzątanie rejestrowane w teście

Gdy zasób powstaje w środku testu, sprzątanie rejestrujesz od razu obok — nie trzeba pamiętać o nim na końcu testu ani w `tearDown`:

```dart nocheck
// Plik: test/eksport_test.dart
@Tags(['io'])
library;

import 'dart:io';

import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

/// Zapisuje paragon do pliku — funkcja „produkcyjna” zdefiniowana tu
/// dla zwięzłości przykładu.
Future<void> zapiszParagon(Koszyk koszyk, File plik) async {
  final linie = [
    for (final p in koszyk.pozycje)
      '${p.nazwa};${p.ilosc};${formatujGrosze(p.wartosc)}',
    'RAZEM;;${formatujGrosze(koszyk.suma)}',
  ];
  await plik.writeAsString('${linie.join('\n')}\n');
}

void main() {
  test('zapisuje paragon do pliku', () async {
    // Katalog tymczasowy + sprzątanie zarejestrowane od razu po utworzeniu.
    final katalog = await Directory.systemTemp.createTemp('sklep_test_');
    addTearDown(() => katalog.delete(recursive: true));

    final koszyk = Koszyk()..dodaj('chleb', 450, ilosc: 2);
    addTearDown(koszyk.zamknij);

    final plik = File('${katalog.path}/paragon.csv');
    await zapiszParagon(koszyk, plik);

    expect(await plik.readAsLines(), ['chleb;2;9,00 zł', 'RAZEM;;9,00 zł']);
  });

  test(
    'drukowanie na drukarce fiskalnej',
    () {},
    skip: 'wymaga podłączonej drukarki',
  );
}
```

```
$ dart test test/eksport_test.dart
00:00 +0: loading test/eksport_test.dart
00:00 +0: zapisuje paragon do pliku
00:00 +1: drukowanie na drukarce fiskalnej
  Skip: wymaga podłączonej drukarki
00:00 +1 ~1: All tests passed!
```

Funkcje przekazane do `addTearDown` wykonują się w odwrotnej kolejności rejestracji (ostatnio zarejestrowana — pierwsza) i mogą być asynchroniczne — runner poczeka na zwrócony `Future`. Adnotacja `@Tags(['io'])` przed `library;` oznacza cały plik tagiem (o tagach niżej).

## Testowanie wyjątków

```dart nocheck
expect(() => parsujGrosze('abc'), throwsFormatException);
```

Pierwszy argument to **funkcja** (`() => ...`), nie wynik wywołania. `throwsA` wywołuje ją wewnątrz `try` i sprawdza, co poleciało. Gdy napiszesz `expect(parsujGrosze('abc'), throwsFormatException)`, wyjątek zostanie rzucony, zanim `expect` w ogóle się wykona — test padnie z nieobsłużonym wyjątkiem zamiast przejść (ćwiczenie 2).

Do sprawdzenia szczegółów wyjątku służy `isA<T>().having(...)`:

```dart nocheck
throwsA(isA<FormatException>().having((e) => e.source, 'source', 'abc'))
```

`having` przyjmuje funkcję wyciągającą pole, jego nazwę (do komunikatu o błędzie) i matcher dla wartości. Sprawdzasz więc naraz typ wyjątku i zawartość jego pola.

Przypomnienie z modułu 4.1: testuj, że kod rzuca **odpowiedni typ**. `ArgumentError` i `StateError` (podklasy `Error`, błędy programisty, których się nie łapie) sygnalizują błąd wywołującego; `FormatException` (podklasa `Exception`, błąd oczekiwany) — złe dane, które wywołujący powinien obsłużyć.

## Testy asynchroniczne i atrapy

Test może być funkcją `async` — runner czeka na zwrócony `Future` i dopiero wtedy uznaje test za zakończony. Nie ma `done()` ani `sync.WaitGroup`.

```dart nocheck
// Plik: test/przelicznik_test.dart
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

/// Atrapa (fake) — zwykła klasa implementująca interfejs.
class FakeKursy implements ZrodloKursow {
  FakeKursy(this.kursy);

  final Map<String, double> kursy;
  final zapytania = <String>[];

  @override
  Future<double> kurs(String waluta) async {
    zapytania.add(waluta);
    final k = kursy[waluta];
    if (k == null) {
      throw ArgumentError.value(waluta, 'waluta', 'nieznana waluta');
    }
    return k;
  }
}

void main() {
  late FakeKursy kursy;
  late Przelicznik przelicznik;

  setUp(() {
    kursy = FakeKursy({'EUR': 4.0, 'USD': 3.6});
    przelicznik = Przelicznik(kursy);
  });

  test('przelicza złote na euro', () async {
    final centy = await przelicznik.przelicz(1000, 'EUR');
    expect(centy, 250);
  });

  test('to samo bez await: completion', () {
    expect(przelicznik.przelicz(360, 'USD'), completion(100));
  });

  test('kurs pobiera tylko raz', () async {
    await przelicznik.przelicz(100, 'EUR');
    await przelicznik.przelicz(200, 'EUR');
    await przelicznik.przelicz(300, 'USD');
    expect(kursy.zapytania, ['EUR', 'USD']);
  });

  test('błąd źródła przechodzi do wywołującego', () async {
    await expectLater(
      przelicznik.przelicz(100, 'XYZ'),
      throwsA(isA<ArgumentError>()),
    );
  });
}
```

```
$ dart test test/przelicznik_test.dart
00:00 +0: loading test/przelicznik_test.dart
00:00 +0: przelicza złote na euro
00:00 +1: to samo bez await: completion
00:00 +2: kurs pobiera tylko raz
00:00 +3: błąd źródła przechodzi do wywołującego
00:00 +4: All tests passed!
```

- **Atrapa przez `implements`.** Piszesz typ spełniający interfejs i podstawiasz go zamiast prawdziwej implementacji. `FakeKursy` musi jawnie zadeklarować `implements ZrodloKursow` — interfejsy w Darcie są nominalne, sama zgodność metod nie wystarczy. Atrapa może zapisywać wywołania (`zapytania`) — tak sprawdzasz interakcje bez biblioteki do mocków. Gdy atrap jest dużo, popularny jest `package:mocktail` (bez generowania kodu) albo `package:mockito` (z generatorem `build_runner`).
- **`expect` z `completion` i `throwsA` na `Future`** — matcher asynchroniczny zarejestruje się w runnerze, który poczeka na jego wynik, nawet jeśli nie napiszesz `await`.
- **`expectLater`** zwraca `Future`, na który możesz poczekać. Używaj go z `await`, gdy po asercji test ma robić coś dalej — inaczej kolejne linie wykonają się, zanim asercja się rozstrzygnie.
- Domyślny limit czasu testu to 30 sekund (`--timeout`, albo parametr `timeout:` w `test`). Test, który czeka na zdarzenie, które nigdy nie nadejdzie, skończy się porażką po tym czasie — nie zawiesi CI na zawsze.

## Testowanie strumieni

`expectLater(strumien, emitsInOrder([...]))` subskrybuje strumień i sprawdza kolejne zdarzenia. Matchery strumieniowe łączysz w sekwencję: `emits(450)` — jedno zdarzenie, `emitsError(isA<StateError>())` — błąd, `emitsDone` — zamknięcie, `emitsThrough(x)` — pomiń wszystko aż do `x`, `mayEmit(x)` — opcjonalne zdarzenie.

Kolejność w teście „strumień zmian” z pliku `koszyk_test.dart` jest istotna:

1. najpierw `expectLater(...)` — subskrypcja,
2. potem akcje generujące zdarzenia,
3. zamknięcie strumienia (żeby `emitsDone` się spełniło),
4. `await` na oczekiwaniu.

`zmianySumy` to strumień broadcast: zdarzenia wysłane, gdy nikt nie słucha, przepadają. Gdyby `expectLater` stało na końcu, strumień byłby już zamknięty i test zgłosiłby `emitted x Stream closed.` (ćwiczenie 2). Strumień single-subscription buforuje zdarzenia do czasu subskrypcji, więc tam kolejność jest mniej krytyczna — ale nawyk „najpierw oczekiwanie, potem akcja” sprawdza się zawsze. Szczegóły obu rodzajów strumieni: [moduł 8.2](../08-async/02-streams.md).

## Uruchamianie wybranych testów

```bash
dart test                               # wszystko z test/
dart test test/koszyk_test.dart         # jeden plik
dart test test/kwota_test.dart test/koszyk_test.dart
dart test -n 'odrzuca'                  # nazwa pasuje do wyrażenia regularnego
dart test -N 'StateError'               # zwykły fragment tekstu, bez regexa
dart test -t io                         # tylko testy z tagiem io
dart test -x io                         # wszystko poza tagiem io
dart test -r compact                    # jedna, nadpisywana linia postępu
dart test -r failures-only              # pokazuje tylko porażki
dart test --fail-fast                   # stop po pierwszej porażce
```

```
$ dart test -n 'odrzuca'
...
00:00 +4: test/kwota_test.dart: parsujGrosze odrzuca "1 000"
00:00 +5: All tests passed!
```

Tagi deklarujesz adnotacją `@Tags([...])` na pliku albo parametrem `tags:` w `test`/`group`. Używane tagi warto opisać w pliku `dart_test.yaml` w katalogu głównym pakietu — inaczej runner wypisze ostrzeżenie o nieznanym tagu. Można tam też ustawić opcje dla tagu:

```yaml
# Plik: dart_test.yaml
tags:
  io:
    timeout: 2x   # testy z dostępem do dysku dostają podwójny limit czasu
```

Pliki testowe działają równolegle (kilka naraz, liczbę ustawisz flagą `-j`), dlatego przy uruchomieniu całego katalogu linie z różnych plików przeplatają się w wyniku. Testy wewnątrz jednego pliku wykonują się sekwencyjnie.

## Pokrycie kodu

```bash
dart test --coverage-path=coverage/lcov.info
```

Powstaje plik w formacie LCOV — tym samym, który rozumieją `genhtml` (z pakietu `lcov`), rozszerzenia edytorów (np. Coverage Gutters w VS Code) i serwisy typu Codecov. Raport HTML wygenerujesz np. poleceniem `genhtml coverage/lcov.info -o coverage/html`. Flaga `--branch-coverage` dodaje pokrycie gałęzi.

> **We Flutterze:** testy widżetów i całej aplikacji piszesz w `package:flutter_test`, który jest zbudowany na `package:test`. `test`, `group`, `expect`, matchery, `setUp` i atrapy przez `implements` działają identycznie; dochodzi `testWidgets` i matchery typu `findsOneWidget`. Uruchamiasz je przez `flutter test`.

## Podsumowanie

- Testy to pliki `test/*_test.dart` z funkcją `main()`, która rejestruje testy wywołaniami `test()` i `group()`. Uruchamiasz je przez `dart test`.
- `expect(aktualna, matcher)`: matcher opisuje oczekiwanie i daje czytelny komunikat. Wartość zamiast matchera oznacza `equals`, a `equals` porównuje kolekcje głęboko, obiekty klas — przez ich `==`.
- Nieudany `expect` kończy test (rzuca wyjątek). Wyjątki testujesz, przekazując **funkcję**: `expect(() => f(), throwsA(isA<T>()))`.
- `setUp`/`tearDown` działają wokół każdego testu, `setUpAll`/`tearDownAll` — raz na grupę, `addTearDown` rejestruje sprzątanie w środku testu.
- Testy mogą być `async`; `completion`, `throwsA` i `expectLater` obsługują `Future`, a `emitsInOrder` — strumienie. Przy strumieniach broadcast ustaw oczekiwanie przed akcją.
- Atrapy to zwykłe klasy z `implements` — interfejs trzeba zadeklarować jawnie (typowanie nominalne).
- Testy tabelaryczne: lista rekordów + pętla `for` z destrukturyzacją, w której wywołujesz `test`.
- Filtrowanie: `-n`, `-N`, tagi `-t`/`-x`, `skip:`; pokrycie: `--coverage-path`.

## Ćwiczenia

### Ćwiczenie 1: Które testy przejdą? (Przewidź wynik)

```dart nocheck
// Plik: test/cw1_test.dart
import 'package:test/test.dart';

class Punkt {
  final int x;
  final int y;
  Punkt(this.x, this.y);
}

void main() {
  test('A', () => expect([1, 2], [1, 2]));
  test('B', () => expect([1, 2] == [1, 2], isTrue));
  test('C', () => expect({'a': 1, 'b': 2}, {'b': 2, 'a': 1}));
  test('D', () => expect(Punkt(1, 2), Punkt(1, 2)));
  test('E', () => expect(0.1 + 0.2, 0.3));
  test('F', () => expect(0.1 + 0.2, closeTo(0.3, 1e-9)));
}
```

<details>
<summary>Odpowiedź</summary>

Przechodzą **A, C, F**; nie przechodzą **B, D, E**.

- **A** — `equals` porównuje listy element po elemencie.
- **B** — `==` na listach to porównanie tożsamości; to dwie różne listy, więc `false`. Komunikat: `Expected: true  Actual: <false>`. Nigdy nie porównuj kolekcji przez `==` w asercji.
- **C** — mapy są porównywane po parach klucz–wartość, bez względu na kolejność wstawiania (to samo dotyczy zbiorów). Porównanie jest głębokie, więc działa też dla zagnieżdżonych map i list.
- **D** — `Punkt` nie nadpisuje `==`, więc porównanie to tożsamość. Komunikat jest wyjątkowo mało pomocny: `Expected: <Instance of 'Punkt'>  Actual: <Instance of 'Punkt'>` — kolejny powód, by w klasach z danymi definiować `==`, `hashCode` i `toString()` (albo używać rekordów, które mają je wbudowane).
- **E** — `0.1 + 0.2` to `0.30000000000000004` (IEEE 754).
- **F** — `closeTo` dopuszcza tolerancję.

</details>

### Ćwiczenie 2: Dwa testy z typowymi błędami (Znajdź błąd)

Oba testy kończą się porażką, choć testowany kod działa poprawnie. Dlaczego? Jak je naprawić?

```dart nocheck
// Plik: test/cw2_test.dart
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

void main() {
  test('niepoprawna kwota', () {
    expect(parsujGrosze('abc'), throwsFormatException);
  });

  test('strumień sum', () async {
    final koszyk = Koszyk();
    koszyk.dodaj('chleb', 450);
    koszyk.dodaj('ser', 900);
    await koszyk.zamknij();
    await expectLater(koszyk.zmianySumy, emitsInOrder([450, 1350, emitsDone]));
  });
}
```

<details>
<summary>Odpowiedź</summary>

**Test 1.** `parsujGrosze('abc')` jest wywoływane jako argument — wyjątek leci, zanim `expect` dostanie sterowanie. Runner zgłasza:

```
  FormatException: Niepoprawna kwota
  abc
  package:sklep/src/kwota.dart 9:5  parsujGrosze
```

Gdyby błąd był zwracany jako wartość, asercja mogłaby go sprawdzić; tutaj wyjątek przerywa test. Poprawka — przekaż funkcję: `expect(() => parsujGrosze('abc'), throwsFormatException);`.

**Test 2.** `zmianySumy` to strumień broadcast. Zdarzenia `450` i `1350` zostały wysłane, gdy nikt nie słuchał, więc przepadły, a subskrypcja założona po `zamknij()` od razu dostaje tylko zdarzenie „koniec”:

```
     Which: emitted x Stream closed.
              which didn't emit an event that <450>
```

Poprawka — najpierw oczekiwanie, potem akcje, na końcu `await`:

```dart nocheck
test('strumień sum', () async {
  final koszyk = Koszyk();
  final oczekiwanie = expectLater(
    koszyk.zmianySumy,
    emitsInOrder([450, 1350, emitsDone]),
  );
  koszyk.dodaj('chleb', 450);
  koszyk.dodaj('ser', 900);
  await koszyk.zamknij();
  await oczekiwanie;
});
```

Strumień broadcast nie przechowuje zdarzeń dla przyszłych słuchaczy: wysłanie bez odbiorcy nie blokuje nadawcy, tylko po cichu gubi wartość.

</details>

### Ćwiczenie 3: Test tabelaryczny (Przepisz idiomatycznie)

Ten test działa, ale wszystkie przypadki siedzą w jednym teście: pierwsza porażka przerywa sprawdzanie reszty, raport nie mówi, który wiersz zawiódł, dane to `List<List<Object>>` z rzutowaniami, a porównanie to ręczny `if` z `fail`. Przepisz go idiomatycznie: każdy przypadek ma być osobnym testem nazwanym jak przypadek, a komunikat o porażce ma zawierać wartość wejściową.

```dart nocheck
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

void main() {
  test('formatujGrosze', () {
    final przypadki = [
      ['zero', 0, '0,00 zł'],
      ['same grosze', 7, '0,07 zł'],
      ['pełne złote', 1200, '12,00 zł'],
      ['duża kwota', 123456789, '1234567,89 zł'],
    ];
    for (var i = 0; i < przypadki.length; i++) {
      final grosze = przypadki[i][1] as int;
      final wynik = formatujGrosze(grosze);
      if (wynik != przypadki[i][2]) {
        fail('${przypadki[i][0]}: grosze=$grosze, jest $wynik');
      }
    }
  });
}
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart nocheck
// Plik: test/formatuj_test.dart
import 'package:sklep/sklep.dart';
import 'package:test/test.dart';

void main() {
  group('formatujGrosze', () {
    const przypadki = [
      (nazwa: 'zero', grosze: 0, chcemy: '0,00 zł'),
      (nazwa: 'same grosze', grosze: 7, chcemy: '0,07 zł'),
      (nazwa: 'pełne złote', grosze: 1200, chcemy: '12,00 zł'),
      (nazwa: 'duża kwota', grosze: 123456789, chcemy: '1234567,89 zł'),
    ];

    for (final (:nazwa, :grosze, :chcemy) in przypadki) {
      test(nazwa, () {
        expect(formatujGrosze(grosze), chcemy, reason: 'grosze=$grosze');
      });
    }
  });
}
```

```
$ dart test test/formatuj_test.dart
00:00 +0: loading test/formatuj_test.dart
00:00 +0: formatujGrosze zero
00:00 +1: formatujGrosze same grosze
00:00 +2: formatujGrosze pełne złote
00:00 +3: formatujGrosze duża kwota
00:00 +4: All tests passed!
```

- Lista list z rzutowaniami → lista rekordów z nazwanymi polami; typy pól zna kompilator, a `const`, bo wszystkie dane są stałe.
- `for (final (:nazwa, :grosze, :chcemy) in ...)` — wzorzec rekordu, w którym `:nazwa` to skrót od `nazwa: nazwa` (moduł 7.1).
- Jeden test z pętlą → `group` + osobny `test` na wiersz: porażka jednego przypadku nie ukrywa pozostałych. Ręczny `if` + `fail` → `expect`: „oczekiwano/jest” wypisze matcher, a `reason:` dodaje kontekst do komunikatu.

</details>

### Ćwiczenie 4: Wyścig w jednym wątku (Zadanie)

Dart wykonuje kod isolate'u w jednym wątku, więc nie ma wyścigów danych. Ale **wyścigi logiczne między `await`** istnieją. Napisz test sprawdzający, że dwa **równoczesne** wywołania `przelicznik.przelicz(..., 'EUR')` (uruchomione przez `Future.wait`) pytają źródło o kurs tylko raz. Test nie przejdzie — wyjaśnij dlaczego i popraw `Przelicznik`. Dopisz też test, że po błędzie źródła kolejne wywołanie próbuje ponownie (porażka nie może zostać zapamiętana).

Wskazówka: przyjrzyj się linii `_pamiec[waluta] ??= await _zrodlo.kurs(waluta);` i zastanów się, co dzieje się z drugim wywołaniem, gdy pierwsze czeka na `await`. W kodzie wielowątkowym sięgnąłbyś po muteks; w Darcie wystarczy zmienić to, co trzymasz w mapie.

<details>
<summary>Rozwiązanie referencyjne</summary>

Pierwsza wersja testu kończy się porażką:

```
  Expected: ['EUR']
    Actual: ['EUR', 'EUR']
     Which: at location [1] is ['EUR', 'EUR'] which longer than expected
```

Dlaczego: pierwsze wywołanie sprawdza mapę (pusto), zaczyna pobieranie i na `await` oddaje sterowanie. Drugie wywołanie startuje, sprawdza mapę — nadal pusto, bo wynik jeszcze nie wrócił — i też pyta źródło. Poprawka: zapamiętuj `Future` zamiast gotowej liczby, a przy błędzie usuń go z mapy.

```dart nocheck
// Plik: lib/src/przelicznik.dart
/// Źródło kursów walut — w produkcji np. klient HTTP do API banku.
abstract interface class ZrodloKursow {
  /// Ile złotych kosztuje jedna jednostka [waluta].
  Future<double> kurs(String waluta);
}

class Przelicznik(final ZrodloKursow _zrodlo) {
  // Pamiętamy Future, nie gotową liczbę: drugie wywołanie
  // dostaje to samo, jeszcze niezakończone zapytanie.
  final _pamiec = <String, Future<double>>{};

  /// Przelicza [grosze] na setne części [waluta] (np. centy).
  /// Kurs każdej waluty pobiera tylko raz.
  Future<int> przelicz(int grosze, String waluta) async {
    final kurs = _pamiec[waluta] ??= _pobierz(waluta);
    return (grosze / await kurs).round();
  }

  Future<double> _pobierz(String waluta) async {
    try {
      return await _zrodlo.kurs(waluta);
    } catch (_) {
      // Nie zapamiętuj porażki — następne wywołanie spróbuje ponownie.
      _pamiec.remove(waluta);
      rethrow;
    }
  }
}
```

Nowe testy (w `test/przelicznik_test.dart`, korzystają z `FakeKursy`):

```dart nocheck
// Plik: test/przelicznik_test.dart (fragment)
group('równoczesność', () {
  late FakeKursy kursy;
  late Przelicznik przelicznik;

  setUp(() {
    kursy = FakeKursy({'EUR': 4.0});
    przelicznik = Przelicznik(kursy);
  });

  test('równoczesne wywołania pytają źródło raz', () async {
    final wyniki = await Future.wait([
      przelicznik.przelicz(400, 'EUR'),
      przelicznik.przelicz(800, 'EUR'),
    ]);
    expect(wyniki, [100, 200]);
    expect(kursy.zapytania, ['EUR']);
  });

  test('po błędzie źródła próbuje ponownie', () async {
    await expectLater(przelicznik.przelicz(100, 'USD'), throwsArgumentError);
    kursy.kursy['USD'] = 3.6;
    expect(await przelicznik.przelicz(360, 'USD'), 100);
    expect(kursy.zapytania, ['USD', 'USD']);
  });
});
```

```
$ dart test test/przelicznik_test.dart
...
00:00 +6: All tests passed!
```

- `_pamiec[waluta] ??= _pobierz(waluta)` wykonuje się **synchronicznie** (bez `await` po drodze), więc drugie wywołanie zawsze zobaczy wpis pierwszego. Między sprawdzeniem a zapisem nie ma punktu, w którym mógłby wejść inny kod — w jednym wątku to wystarcza zamiast mutexu.
- Bez `remove` w `catch` nieudany `Future` zostałby zapamiętany na zawsze i każde kolejne wywołanie dostawałoby ten sam błąd.
- `FakeKursy.kursy` to zwykła mapa, więc test może zmienić zachowanie atrapy w trakcie — kolejna zaleta prostych atrap pisanych ręcznie.

</details>

---

**Następny moduł:** [Projekt końcowy: narzędzie CLI](../12-project/01-capstone.md)
