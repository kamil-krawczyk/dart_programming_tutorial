---
id: "12.1"
title: "Projekt końcowy: narzędzie CLI"
difficulty: "advanced"
section: "12-project"
prerequisites:
  - "Testowanie z package:test"
  - "Isolate'y — prawdziwa równoległość"
  - "dart:io — pliki, procesy i sieć"
  - "dart:convert — JSON i kodowania"
  - "Rekordy i dopasowywanie wzorców"
  - "Modyfikatory klas i klasy zapieczętowane"
---

# 12.1 Projekt końcowy: narzędzie CLI

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Testowanie z package:test](../11-testing/01-testing.md), [Isolate'y — prawdziwa równoległość](../08-async/04-isolates.md), [dart:io — pliki, procesy i sieć](../10-standard-library/04-dart-io.md), [dart:convert — JSON i kodowania](../10-standard-library/05-dart-convert.md), [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md), [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Złożyć kompletny program w Darcie z wielu bibliotek: model, parser, agregacja, wejście-wyjście i interfejs CLI
  2. Przetwarzać duży plik strumieniowo (`Stream` + `utf8.decoder` + `LineSplitter`) i — opcjonalnie — równolegle w isolate'ach
  3. Modelować dane klasami `sealed`, rekordami i wzorcami; zgłaszać błędy wyjątkami i mapować je na kody wyjścia
  4. Zaprojektować program tak, żeby dało się go przetestować w całości przez `package:test`

## W pigułce

Oto, z czego zbudujesz poszczególne elementy narzędzia:

| Element | W Dart | Na co uważać |
|---------|--------|--------------|
| Argumenty | `package:args` (`ArgParser`) | Błędy parsowania to `FormatException` — mapuj je na kod wyjścia. |
| Czytanie linii | `File.openRead()` → `utf8.decoder` → `LineSplitter` → `await for` | Pamięć nie zależy od rozmiaru pliku. |
| Typ sumy wpisów | `sealed class` + wyczerpujący `switch` | Nowy wariant wskaże kompilator we wszystkich `switch`. |
| Parsowanie pól | `split` + wzorzec listy z warunkiem `when` | Kolejność gałęzi ma znaczenie: wygrywa pierwsza pasująca. |
| Błąd w linii | `throw FormatException(...)`, łapane piętro wyżej | Ścieżka szczęśliwa zostaje jedną linią. |
| Równoległość | `Isolate.run` + `Future.wait` | Dane do isolate'ów są **kopiowane**. |
| Łączenie wyników | każdy isolate ma własne statystyki, łączymy na końcu | Brak wspólnego stanu = brak muteksów. |
| JSON | `toJson()` zwracające `Map` + `JsonEncoder.withIndent` | — |
| Kod wyjścia | `exitCode = code` (bez przerywania programu) | `exit()` pomija `finally` i bufory. |
| Testowalny `main` | `Future<int> uruchom(args, wyjscie:, bledy:)` | Wyjście jako `StringSink`, w testach `StringBuffer`. |

Ostatni wiersz to sprawdzony wzorzec: `main` jest cienką nakładką, a cała logika siedzi w funkcji, która przyjmuje argumenty i strumienie wyjścia, a zwraca kod wyjścia. Dzięki temu testy uruchamiają „cały program” bez tworzenia procesów.

## Co budujemy

`logstat` — analizator logów serwera HTTP. Czyta plik (albo standardowe wejście), liczy wpisy według poziomu, znajduje najczęściej odpytywane endpointy, liczy percentyle czasu odpowiedzi (p50, p95) i odsetek błędów serwera. Wynik wypisuje jako tekst albo JSON.

Format logu — jeden wpis na linię, pola rozdzielone białymi znakami:

```
<czas ISO 8601> <POZIOM> <METODA> <ścieżka> <status> <N>ms     ← żądanie HTTP
<czas ISO 8601> <POZIOM> <dowolny komunikat>                   ← inny wpis
```

Poziomy: `DEBUG`, `INFO`, `WARN`, `ERROR`. Metody: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. Linie, których nie da się sparsować, są domyślnie pomijane i raportowane (z numerem linii); z flagą `--scisle` pierwsza taka linia kończy program błędem. Puste linie są ignorowane.

Kody wyjścia (konwencja `sysexits.h`, znana z narzędzi uniksowych):

| Kod | Znaczenie |
|-----|-----------|
| 0 | sukces (także gdy pominięto niepoprawne linie — informacja trafia na stderr) |
| 64 | złe argumenty |
| 65 | niepoprawne dane: zła linia w trybie `--scisle` albo plik nie jest UTF-8 |
| 66 | plik nie istnieje |
| 74 | inny błąd odczytu |

Przykładowe dane — zapisz jako `dane/przyklad.log`. Celowo zawierają cztery błędy (linie 8, 17, 20 i 22) i pustą linię:

```text
2026-11-28T10:00:00Z INFO serwer wystartował na porcie 8080
2026-11-28T10:00:01Z INFO GET /api/products 200 42ms
2026-11-28T10:00:01Z INFO GET /api/products 200 38ms
2026-11-28T10:00:02Z INFO GET /api/users/42 200 15ms
2026-11-28T10:00:03Z DEBUG pamięć podręczna: 120 wpisów
2026-11-28T10:00:03Z INFO POST /api/orders 201 180ms
2026-11-28T10:00:04Z WARN GET /api/products 200 950ms
2026-11-28T10:00:05Z TRACE GET /api/products 200 40ms
2026-11-28T10:00:05Z INFO GET /api/products 200 51ms

2026-11-28T10:00:06Z ERROR POST /api/orders 500 1200ms
2026-11-28T10:00:06Z ERROR baza danych: przekroczono limit połączeń
2026-11-28T10:00:07Z INFO GET /api/users/42 200 17ms
2026-11-28T10:00:08Z INFO GET /api/products 200 44ms
2026-11-28T10:00:08Z INFO GET /health 200 1ms
2026-11-28T10:00:09Z WARN POST /api/orders 409 95ms
2026-11-28T10:00:10Z INFO GET /api/products 20O 39ms
2026-11-28T10:00:10Z INFO DELETE /api/orders/7 204 60ms
2026-11-28T10:00:11Z ERROR GET /api/reports 503 3000ms
2026-11-28T10:00:12Z INFO GET /api/products
2026-11-28T10:00:12Z INFO GET /health 200 2ms
wczoraj INFO GET /api/users 200 10ms
2026-11-28T10:00:13Z INFO GET /api/products 200 47ms
2026-11-28T10:00:14Z WARN wolne zapytanie: SELECT * FROM orders (2100 ms)
2026-11-28T10:00:15Z INFO serwer zamyka się
```

## Krok 1: projekt

```bash
dart create -t console logstat
cd logstat
dart pub remove path
dart pub add args
rm lib/logstat.dart test/logstat_test.dart
mkdir -p lib/src dane tool
```

```yaml
# Plik: pubspec.yaml
name: logstat
description: Analizator logów serwera HTTP.
version: 1.0.0
publish_to: none

environment:
  sdk: ^3.14.0

dependencies:
  args: ^2.7.0

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6
```

`publish_to: none` mówi `pub`, że to aplikacja, której nie publikujemy na pub.dev — dzięki temu narzędzia nie wymagają pól potrzebnych do publikacji. Struktura docelowa:

```
logstat/
├── bin/logstat.dart          # cienki main
├── lib/
│   ├── logstat.dart          # publiczne API: same eksporty
│   └── src/
│       ├── wpis.dart         # model: Poziom, Wpis (sealed), BladLinii
│       ├── parser.dart       # linia tekstu -> Wpis
│       ├── statystyki.dart   # agregacja i Raport
│       ├── analiza.dart      # strumień / isolate'y -> Statystyki
│       └── cli.dart          # argumenty, wyjście, kody wyjścia
├── test/                     # parser_test, statystyki_test, cli_test
├── tool/generuj.dart         # generator dużego pliku do testów wydajności
└── dane/przyklad.log
```

Podział na pliki odpowiada warstwom: model i parser nie wiedzą nic o plikach ani o CLI, agregacja nie wie nic o isolate'ach, a `cli.dart` tylko skleja części. W Darcie każdy plik to osobna biblioteka, więc **prywatne (`_`) elementy jednego pliku są niewidoczne w drugim** — to wymusza jawne API między warstwami.

```dart nocheck
// Plik: lib/logstat.dart
/// Analizator logów serwera HTTP.
library;

export 'src/analiza.dart';
export 'src/cli.dart';
export 'src/parser.dart';
export 'src/statystyki.dart';
export 'src/wpis.dart';
```

## Krok 2: model danych

```dart nocheck
// Plik: lib/src/wpis.dart
/// Poziom wpisu w logu.
enum Poziom {
  debug,
  info,
  warn,
  error;

  /// Nazwa tak, jak występuje w pliku logu: `INFO`, `WARN`...
  String get etykieta => name.toUpperCase();

  static Poziom parsuj(String tekst) => switch (tekst) {
    'DEBUG' => debug,
    'INFO' => info,
    'WARN' => warn,
    'ERROR' => error,
    _ => throw FormatException('Nieznany poziom logowania', tekst),
  };
}

/// Jeden poprawnie sparsowany wpis. `sealed`: poza tym plikiem nie ma
/// innych podtypów, więc `switch` po [Wpis] może być wyczerpujący.
sealed class Wpis(final DateTime czas, final Poziom poziom);

/// Wpis o obsłużonym żądaniu HTTP.
final class WpisHttp(
  super.czas,
  super.poziom,
  final String metoda,
  final String sciezka,
  final int status,
  final int czasMs,
) extends Wpis {
  String get endpoint => '$metoda $sciezka';
}

/// Dowolny inny komunikat aplikacji.
final class WpisTekstowy(super.czas, super.poziom, final String komunikat)
    extends Wpis;

/// Niepoprawna linia pliku — z numerem, żeby dało się ją znaleźć.
class BladLinii(final int numer, final String powod, final String linia)
    implements Exception {
  @override
  String toString() => 'linia $numer: $powod';
}
```

Decyzje projektowe:

- **`enum Poziom` z metodą statyczną `parsuj`.** Mogłoby być `Poziom.values.byName(tekst.toLowerCase())`, ale to rzuca `ArgumentError` (błąd programisty), a niepoprawny poziom w pliku to błąd **danych** — stąd jawny `switch` z `FormatException`. Getter `etykieta` trzyma format „z pliku” w jednym miejscu ([Typy wyliczeniowe (enum)](../05-oop/04-enums.md)).
- **`sealed class Wpis`** — dwa rodzaje wpisów to typ sumy. Kompilator pilnuje, żeby każdy `switch` po `Wpis` obsłużył oba warianty; dodanie trzeciego (np. `WpisSql`) wskaże wszystkie miejsca do poprawy. Hierarchia otwarta (zwykły interfejs) wymagałaby gałęzi `default`, która niczego nie gwarantuje.
- **Konstruktory główne** (`class X(final ...)`, moduł 5.1) z `super.czas` — dane wpisu bez ani jednej linii powtarzalnego kodu. Klasy są `final`, więc nikt spoza biblioteki ich nie rozszerzy.
- **`BladLinii implements Exception`** — to oczekiwany problem z danymi, więc `Exception`, nie `Error`. Nie dziedziczy po `FormatException` celowo: w `cli.dart` łapiemy osobno złą linię i zły UTF-8 (który `utf8.decoder` zgłasza jako `FormatException`).

## Krok 3: parser

```dart nocheck
// Plik: lib/src/parser.dart
import 'wpis.dart';

const _metodyHttp = {'GET', 'POST', 'PUT', 'PATCH', 'DELETE'};
final _odstepy = RegExp(r'\s+');
final _czasTrwania = RegExp(r'^(\d+)ms$');

/// Zamienia linię logu na [Wpis]. Rzuca [FormatException] z opisem problemu.
///
/// Format: `<czas ISO 8601> <POZIOM> <METODA> <ścieżka> <status> <N>ms`
/// albo `<czas ISO 8601> <POZIOM> <dowolny komunikat>`.
Wpis parsujLinie(String linia) {
  final pola = linia.trim().split(_odstepy);
  return switch (pola) {
    [
      final czas,
      final poziom,
      final metoda,
      final sciezka,
      final status,
      final ms,
    ]
        when _metodyHttp.contains(metoda) =>
      WpisHttp(
        _parsujCzas(czas),
        Poziom.parsuj(poziom),
        metoda,
        sciezka,
        _parsujStatus(status),
        _parsujMs(ms),
      ),
    [_, _, final metoda, ...] when _metodyHttp.contains(metoda) =>
      throw const FormatException('Niepełny wpis HTTP'),
    [final czas, final poziom, ...final komunikat] when komunikat.isNotEmpty =>
      WpisTekstowy(
        _parsujCzas(czas),
        Poziom.parsuj(poziom),
        komunikat.join(' '),
      ),
    _ => throw const FormatException('Za mało pól'),
  };
}

DateTime _parsujCzas(String tekst) =>
    DateTime.tryParse(tekst) ??
    (throw FormatException('Niepoprawny znacznik czasu', tekst));

int _parsujStatus(String tekst) => switch (int.tryParse(tekst)) {
  final int kod when kod >= 100 && kod <= 599 => kod,
  _ => throw FormatException('Niepoprawny status HTTP', tekst),
};

int _parsujMs(String tekst) => switch (_czasTrwania.firstMatch(tekst)) {
  final RegExpMatch m => int.parse(m.group(1)!),
  null => throw FormatException('Niepoprawny czas odpowiedzi', tekst),
};
```

Najciekawsze jest dopasowanie **wzorca listy** do wyniku `split`:

1. Dokładnie sześć pól i trzecie jest metodą HTTP → `WpisHttp`. Warunek `when` (guard) działa jak dodatkowy `if` dla gałęzi.
2. Trzecie pole jest metodą, ale liczba pól się nie zgadza → linia wygląda na żądanie HTTP, ale jest ucięta. Bez tej gałęzi `INFO GET /api/products` zostałoby po cichu potraktowane jako komunikat tekstowy — klasyczny błąd zbyt „wyrozumiałego” parsera.
3. Co najmniej trzy pola → `WpisTekstowy`; `...final komunikat` zbiera resztę (rest pattern).
4. Wszystko inne → za mało pól.

Kolejność gałęzi ma znaczenie: wygrywa pierwsza pasująca. Pomocnicze funkcje pokazują jeszcze dwie konstrukcje: `throw` jako **wyrażenie** po `??` (bez osobnego `if`) oraz `switch` na `int?` z wzorcem `final int kod when ...`, który jednocześnie sprawdza `null`, typ i zakres. Wszystkie błędy to `FormatException` z komunikatem i — gdy ma to sens — fragmentem tekstu (`source`), który wywołujący dołączy do raportu.

Parser jest funkcją czystą: dostaje `String`, zwraca `Wpis` albo rzuca wyjątek. Nie czyta plików i nie zna numerów linii — dzięki temu testuje się go tabelą przypadków bez żadnego przygotowania.

## Krok 4: agregacja

```dart nocheck
// Plik: lib/src/statystyki.dart
import 'parser.dart';
import 'wpis.dart';

/// Ile przykładowych błędów zapamiętujemy w raporcie.
const maksPrzykladowBledow = 5;

/// Agregat wyników. Zmienny i lokalny dla jednego isolate'u: każdy
/// isolate liczy własne [Statystyki], a na końcu łączymy je [dolacz].
class Statystyki {
  int wpisy = 0;
  int odrzucone = 0;
  int bledySerwera = 0;
  final poziomy = <Poziom, int>{};
  final endpointy = <String, int>{};
  final czasyMs = <int>[];
  final przykladoweBledy = <BladLinii>[];

  /// Przetwarza jedną linię pliku. W trybie [scisle] niepoprawna linia
  /// przerywa analizę wyjątkiem [BladLinii].
  void przetworzLinie(String linia, int numer, {bool scisle = false}) {
    if (linia.trim().isEmpty) return;
    try {
      dodaj(parsujLinie(linia));
    } on FormatException catch (e) {
      final powod = e.source == null ? e.message : '${e.message} (${e.source})';
      final blad = BladLinii(numer, powod, linia);
      if (scisle) throw blad;
      odrzuc(blad);
    }
  }

  void dodaj(Wpis wpis) {
    wpisy++;
    poziomy.update(wpis.poziom, (n) => n + 1, ifAbsent: () => 1);
    if (wpis case WpisHttp(:final endpoint, :final status, :final czasMs)) {
      endpointy.update(endpoint, (n) => n + 1, ifAbsent: () => 1);
      czasyMs.add(czasMs);
      if (status >= 500) bledySerwera++;
    }
  }

  void odrzuc(BladLinii blad) {
    odrzucone++;
    if (przykladoweBledy.length < maksPrzykladowBledow) {
      przykladoweBledy.add(blad);
    }
  }

  /// Dolicza wyniki [inne] (np. z innego isolate'u) do tych statystyk.
  /// [inne] muszą dotyczyć linii położonych PO liniach z `this`.
  void dolacz(Statystyki inne) {
    wpisy += inne.wpisy;
    odrzucone += inne.odrzucone;
    bledySerwera += inne.bledySerwera;
    inne.poziomy.forEach(
      (p, n) => poziomy.update(p, (m) => m + n, ifAbsent: () => n),
    );
    inne.endpointy.forEach(
      (e, n) => endpointy.update(e, (m) => m + n, ifAbsent: () => n),
    );
    czasyMs.addAll(inne.czasyMs);
    for (final blad in inne.przykladoweBledy) {
      if (przykladoweBledy.length == maksPrzykladowBledow) break;
      przykladoweBledy.add(blad);
    }
  }

  /// Zamraża wyniki w niezmienny [Raport].
  Raport raport({int top = 3}) {
    final ranking = endpointy.entries.toList()
      ..sort((a, b) {
        final wgLiczby = b.value.compareTo(a.value); // malejąco
        return wgLiczby != 0 ? wgLiczby : a.key.compareTo(b.key);
      });
    final posortowane = [...czasyMs]..sort();
    return Raport(
      wpisy: wpisy,
      odrzucone: odrzucone,
      poziomy: {for (final p in Poziom.values) p: poziomy[p] ?? 0},
      topEndpointy: [for (final e in ranking.take(top)) (e.key, e.value)],
      zadania: czasyMs.length,
      p50Ms: percentyl(posortowane, 50),
      p95Ms: percentyl(posortowane, 95),
      bledySerwera: bledySerwera,
      przykladoweBledy: [for (final b in przykladoweBledy) b.toString()],
    );
  }
}

/// Percentyl metodą najbliższej rangi (nearest rank).
/// [posortowane] musi być posortowana rosnąco; dla pustej listy zwraca null.
int? percentyl(List<int> posortowane, int p) {
  if (posortowane.isEmpty) return null;
  final ranga = (p / 100 * posortowane.length).ceil();
  return posortowane[(ranga - 1).clamp(0, posortowane.length - 1)];
}

/// Wynik analizy — niezmienny, gotowy do wypisania.
class Raport({
  required final int wpisy,
  required final int odrzucone,
  required final Map<Poziom, int> poziomy,
  required final List<(String, int)> topEndpointy,
  required final int zadania,
  required final int? p50Ms,
  required final int? p95Ms,
  required final int bledySerwera,
  required final List<String> przykladoweBledy,
}) {
  Map<String, Object?> toJson() => {
    'wpisy': wpisy,
    'odrzucone': odrzucone,
    'poziomy': {
      for (final MapEntry(:key, :value) in poziomy.entries) key.etykieta: value,
    },
    'topEndpointy': [
      for (final (endpoint, liczba) in topEndpointy)
        {'endpoint': endpoint, 'liczba': liczba},
    ],
    'czasOdpowiedziMs': {'n': zadania, 'p50': p50Ms, 'p95': p95Ms},
    'bledySerwera': bledySerwera,
    'przykladoweBledy': przykladoweBledy,
  };

  String doTekstu() {
    final b = StringBuffer()
      ..writeln('Wpisy: $wpisy (odrzucone: $odrzucone)')
      ..writeln('Poziomy:');
    for (final MapEntry(:key, :value) in poziomy.entries) {
      b.writeln('  ${key.etykieta.padRight(6)}${'$value'.padLeft(6)}');
    }
    b.writeln('Najczęstsze endpointy:');
    for (final (i, (endpoint, liczba)) in topEndpointy.indexed) {
      b.writeln('  ${i + 1}. ${endpoint.padRight(24)}${'$liczba'.padLeft(4)}');
    }
    if (zadania == 0) {
      b.writeln('Czas odpowiedzi: brak żądań HTTP');
    } else {
      final procent = (100 * bledySerwera / zadania).toStringAsFixed(1);
      b
        ..writeln(
          'Czas odpowiedzi: p50 = $p50Ms ms, p95 = $p95Ms ms (n = $zadania)',
        )
        ..writeln('Błędy serwera (5xx): $bledySerwera z $zadania ($procent%)');
    }
    if (przykladoweBledy.isNotEmpty) {
      final ile = odrzucone > przykladoweBledy.length
          ? ' (pierwsze ${przykladoweBledy.length})'
          : '';
      b.writeln('Pominięte linie$ile:');
      for (final blad in przykladoweBledy) {
        b.writeln('  $blad');
      }
    }
    return b.toString();
  }
}
```

Decyzje projektowe:

- **`Statystyki` są zmienne, `Raport` — niezmienny.** Agregat zmienia się milion razy na sekundę, więc trzyma zwykłe pola i mapy. Raport to „zdjęcie” wyniku: konstruktor główny z nazwanymi parametrami `required`, same pola `final`, metody prezentacji (`toJson`, `doTekstu`). Ten sam podział zobaczysz we Flutterze: zmienny stan w jednym miejscu, niezmienne dane przekazywane do widoku.
- **Złapanie wyjątku w pętli.** `przetworzLinie` zamienia `FormatException` z parsera na `BladLinii` z numerem linii. Nie trzeba sprawdzać wyniku każdego wywołania: ścieżka szczęśliwa (`dodaj(parsujLinie(linia))`) jest jedną linią, a obsługa błędu — jednym blokiem. W trybie ścisłym wyjątek leci dalej i przerywa całą analizę.
- **`if (wpis case WpisHttp(...))`** — pojedyncza gałąź wzorca obiektowego wyciąga trzy pola naraz (moduł 7.1). Pełny `switch` nie jest tu potrzebny, bo dla `WpisTekstowy` nie robimy nic poza liczeniem poziomu.
- **`Map.update(..., ifAbsent:)`** zamiast `m[k]++` — odczyt brakującego klucza daje `null`, a nie zero (moduł 0.1).
- **Ranking z remisami.** Sortowanie malejąco po liczbie, a przy remisie alfabetycznie. Bez drugiego kryterium kolejność remisów zależałaby od kolejności wstawiania do mapy — a w trybie równoległym od podziału na fragmenty. Deterministyczny wynik to warunek sensownych testów.
- **Percentyl metodą najbliższej rangi** — wymaga posortowanej listy wszystkich czasów. To proste i dokładne, ale zużywa pamięć proporcjonalną do liczby żądań (8 bajtów na wpis). Dla miliardów wpisów potrzebny byłby szkic probabilistyczny (t-digest, HDR histogram) — patrz rozszerzenia.
- **`dolacz`** łączy wyniki fragmentów. Komentarz w dokumentacji mówi o kontrakcie: fragmenty łączymy w kolejności, dzięki czemu lista przykładowych błędów jest taka sama jak przy analizie sekwencyjnej.
- **Kolekcje literałowe z `for`** (`{for (final p in Poziom.values) p: ...}`) budują mapę z zerami dla brakujących poziomów — raport zawsze ma wszystkie klucze, a kolejność jest kolejnością enuma.

## Krok 5: czytanie pliku — strumieniowo i równolegle

Zanim spojrzysz na kod, zobacz, dlaczego potrzebujemy dwóch transformacji. Plik przychodzi kawałkami bajtów o dowolnych granicach — także w środku litery i w środku linii:

```dart
import 'dart:convert';

Future<void> main() async {
  final bajty = utf8.encode('INFO zażółć\nWARN gęślą jaźń\n');
  // Symulujemy odczyt pliku kawałkami po 7 bajtów — granice kawałków
  // wypadają w środku liter i w środku linii.
  final kawalki = Stream<List<int>>.fromIterable([
    for (var i = 0; i < bajty.length; i += 7)
      bajty.sublist(i, i + 7 > bajty.length ? bajty.length : i + 7),
  ]);

  final linie = kawalki
      .transform(utf8.decoder) // Stream<List<int>> -> Stream<String>
      .transform(const LineSplitter()); // Stream<String> -> linie

  var numer = 0;
  await for (final linia in linie) {
    print('${++numer}: $linia');
  }
}
// Oczekiwane wyjście:
// 1: INFO zażółć
// 2: WARN gęślą jaźń
```

`utf8.decoder` pamięta niedokończony znak między kawałkami, a `LineSplitter` — niedokończoną linię. Każdy etap potoku odpowiada za jedną rzecz.

> **Pułapka:** `transform(utf8.decoder)` wymaga strumienia typu dokładnie `Stream<List<int>>`. `File.openRead()` i `stdin` go zwracają, ale niektóre API (np. gniazda) dają `Stream<Uint8List>` i wtedy `transform` się nie skompiluje: `The argument type 'Utf8Decoder' can't be assigned to the parameter type 'StreamTransformer<Uint8List, dynamic>'.` Rozwiązanie: `utf8.decoder.bind(strumien)` albo jawny typ `Stream<List<int>>`.

```dart nocheck
// Plik: lib/src/analiza.dart
import 'dart:convert';
import 'dart:isolate';
import 'dart:math';

import 'statystyki.dart';

/// Analiza strumieniowa: czyta bajty kawałek po kawałku, więc zużycie
/// pamięci nie zależy od rozmiaru pliku.
Future<Statystyki> analizujStrumien(
  Stream<List<int>> bajty, {
  bool scisle = false,
}) async {
  final statystyki = Statystyki();
  var numer = 0;
  final linie = bajty.transform(utf8.decoder).transform(const LineSplitter());
  await for (final linia in linie) {
    statystyki.przetworzLinie(linia, ++numer, scisle: scisle);
  }
  return statystyki;
}

/// Analiza równoległa: dzieli linie na [watki] fragmentów i każdy
/// przetwarza w osobnym isolacie.
Future<Statystyki> analizujRownolegle(
  List<String> linie,
  int watki, {
  bool scisle = false,
}) async {
  if (linie.isEmpty) return Statystyki();
  final rozmiar = (linie.length / watki).ceil();
  final czesci = await Future.wait([
    for (var start = 0; start < linie.length; start += rozmiar)
      _analizujFragment(
        linie.sublist(start, min(start + rozmiar, linie.length)),
        start + 1,
        scisle,
      ),
  ]);
  // Future.wait zachowuje kolejność, więc łączymy fragmenty po kolei.
  return czesci.reduce((razem, czesc) => razem..dolacz(czesc));
}

// Osobna funkcja (a nie domknięcie wewnątrz pętli) — do isolate'u trafia
// tylko to, co widzi to domknięcie: fragment, numer i flaga.
Future<Statystyki> _analizujFragment(
  List<String> fragment,
  int pierwszyNumer,
  bool scisle,
) => Isolate.run(() {
  final statystyki = Statystyki();
  for (final (i, linia) in fragment.indexed) {
    statystyki.przetworzLinie(linia, pierwszyNumer + i, scisle: scisle);
  }
  return statystyki;
});
```

Dwa tryby:

- **`analizujStrumien`** — domyślny. Pamięć jest stała niezależnie od rozmiaru pliku (pomijając listę czasów), a `await for` daje naturalne przeciwciśnienie (backpressure): kolejny kawałek pliku jest czytany dopiero, gdy poprzedni został przetworzony. Działa też dla `stdin` — dlatego przyjmuje `Stream<List<int>>`, a nie ścieżkę.
- **`analizujRownolegle`** — dzieli linie na fragmenty i każdy przetwarza w osobnym isolacie przez `Isolate.run`. Każdy isolate ma **własną** stertę i zwraca własne `Statystyki`, które są kopiowane z powrotem do głównego isolate'u. Nie ma wspólnego stanu, więc nie ma muteksów — „każdy wątek liczy swoje, wyniki łączymy na końcu” to zresztą dobry wzorzec w każdym języku, lepszy niż wspólna mapa pod blokadą.

Dwa szczegóły:

- `Isolate.run` kopiuje do nowego isolate'u wszystko, do czego sięga przekazane domknięcie. Dlatego domknięcie powstaje w osobnej funkcji `_analizujFragment`, która widzi tylko swój fragment. Gdyby powstało bezpośrednio w `analizujRownolegle`, mogłoby przechwycić całą listę `linie` i kopiować ją do każdego isolate'u (moduł 8.4).
- Tryb równoległy wczytuje cały plik do pamięci (`readAsLines`) i dekoduje UTF-8 w głównym isolacie. To uproszczenie — konsekwencje zobaczysz w kroku 8.

## Krok 6: interfejs CLI

```dart nocheck
// Plik: lib/src/cli.dart
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';

import 'analiza.dart';
import 'wpis.dart';

/// Kody wyjścia zgodne z konwencją sysexits.h.
const kodOk = 0;
const kodUzycie = 64; // EX_USAGE: złe argumenty
const kodDane = 65; // EX_DATAERR: niepoprawne dane wejściowe
const kodBrakPliku = 66; // EX_NOINPUT: nie ma pliku
const kodBladWe = 74; // EX_IOERR: błąd odczytu

final _parser = ArgParser()
  ..addOption(
    'format',
    abbr: 'f',
    allowed: ['tekst', 'json'],
    defaultsTo: 'tekst',
    help: 'Format raportu.',
  )
  ..addOption(
    'top',
    abbr: 't',
    defaultsTo: '3',
    help: 'Ile najczęstszych endpointów pokazać.',
  )
  ..addOption(
    'watki',
    abbr: 'w',
    defaultsTo: '1',
    help: 'Liczba isolate\'ów; 1 = analiza strumieniowa.',
  )
  ..addFlag(
    'scisle',
    negatable: false,
    help: 'Przerwij z kodem 65 przy pierwszej niepoprawnej linii.',
  )
  ..addFlag(
    'pomoc',
    abbr: 'h',
    aliases: ['help'],
    negatable: false,
    help: 'Pokaż pomoc.',
  );

String get _uzycie => 'Użycie: logstat [opcje] <plik | ->\n\n${_parser.usage}';

/// Cały program: zwraca kod wyjścia zamiast wywoływać `exit()`, a pisze
/// do przekazanych ujść — dzięki temu da się go testować jak funkcję.
Future<int> uruchom(
  List<String> argumenty, {
  required StringSink wyjscie,
  required StringSink bledy,
  Stream<List<int>>? wejscie,
}) async {
  final ArgResults opcje;
  try {
    opcje = _parser.parse(argumenty);
  } on FormatException catch (e) {
    bledy
      ..writeln('logstat: ${e.message}')
      ..writeln(_uzycie);
    return kodUzycie;
  }

  if (opcje.flag('pomoc')) {
    wyjscie.writeln(_uzycie);
    return kodOk;
  }

  final top = int.tryParse(opcje.option('top')!);
  final watki = int.tryParse(opcje.option('watki')!);
  if (top == null || top < 1 || watki == null || watki < 1) {
    bledy.writeln('logstat: --top i --watki muszą być liczbami dodatnimi');
    return kodUzycie;
  }
  if (opcje.rest case [final sciezka]) {
    return _analizuj(
      sciezka,
      top: top,
      watki: watki,
      scisle: opcje.flag('scisle'),
      json: opcje.option('format') == 'json',
      wyjscie: wyjscie,
      bledy: bledy,
      wejscie: wejscie ?? stdin,
    );
  }
  bledy
    ..writeln('logstat: podaj dokładnie jeden plik (albo - dla stdin)')
    ..writeln(_uzycie);
  return kodUzycie;
}

Future<int> _analizuj(
  String sciezka, {
  required int top,
  required int watki,
  required bool scisle,
  required bool json,
  required StringSink wyjscie,
  required StringSink bledy,
  required Stream<List<int>> wejscie,
}) async {
  try {
    final statystyki = switch ((sciezka, watki)) {
      ('-', _) => await analizujStrumien(wejscie, scisle: scisle),
      (_, 1) => await analizujStrumien(
        File(sciezka).openRead(),
        scisle: scisle,
      ),
      _ => await analizujRownolegle(
        await File(sciezka).readAsLines(),
        watki,
        scisle: scisle,
      ),
    };

    final raport = statystyki.raport(top: top);
    wyjscie.write(
      json
          ? '${const JsonEncoder.withIndent('  ').convert(raport.toJson())}\n'
          : raport.doTekstu(),
    );
    if (statystyki.odrzucone > 0) {
      bledy.writeln(
        'logstat: liczba pominiętych linii: ${statystyki.odrzucone}',
      );
    }
    return kodOk;
  } on BladLinii catch (e) {
    bledy.writeln('logstat: $e');
    return kodDane;
  } on PathNotFoundException catch (e) {
    bledy.writeln('logstat: nie ma pliku ${e.path}');
    return kodBrakPliku;
  } on FileSystemException catch (e) {
    bledy.writeln('logstat: błąd odczytu ${e.path}: ${e.message}');
    return kodBladWe;
  } on FormatException catch (e) {
    // utf8.decoder rzuca FormatException dla bajtów spoza UTF-8.
    bledy.writeln('logstat: plik nie jest tekstem UTF-8 (${e.message})');
    return kodDane;
  }
}
```

```dart nocheck
// Plik: bin/logstat.dart
import 'dart:io';

import 'package:logstat/logstat.dart';

Future<void> main(List<String> argumenty) async {
  exitCode = await uruchom(argumenty, wyjscie: stdout, bledy: stderr);
}
```

Decyzje projektowe:

- **`uruchom` zwraca kod wyjścia, `main` tylko go ustawia.** `exitCode = ...` z `dart:io` ustawia kod, z jakim proces zakończy się, gdy skończy się praca — bez przerywania programu. `exit(65)` kończy proces natychmiast, nie czekając na opróżnienie buforów `stdout` ani na bloki `finally`. Używaj go tylko w ostateczności.
- **`StringSink` zamiast `stdout`.** `stdout` i `stderr` implementują `StringSink`, a w testach podstawiamy `StringBuffer`. Funkcja zależy od abstrakcji „ujścia tekstu”, a nie od konkretnego strumienia procesu. Wejście (`wejscie`) też jest wstrzykiwane — test podaje `Stream.value(...)` zamiast prawdziwego `stdin`.
- **`ArgParser`** generuje pomoc, waliduje dozwolone wartości (`allowed`) i zgłasza błędy jako `FormatException` (dokładniej `ArgParserException`). `opcje.rest` to argumenty pozycyjne — wzorzec `case [final sciezka]` sprawdza „dokładnie jeden” i od razu go wyciąga.
- **`switch` po rekordzie `(sciezka, watki)`** wybiera tryb analizy w jednym wyrażeniu. W gałęziach jest `await` — to dozwolone w wyrażeniu `switch` wewnątrz funkcji `async`.
- **Mapowanie wyjątków na kody wyjścia w jednym miejscu.** Kolejność `on` ma znaczenie: `PathNotFoundException` jest podklasą `FileSystemException`, więc musi być pierwsza — zawsze najpierw typ najbardziej szczegółowy. Wyjątki, których nie przewidzieliśmy (np. błąd w kodzie), celowo nie są łapane: program zakończy się ze śladem stosu i kodem 255, a nie udawanym „sukcesem”.

## Krok 7: uruchomienie

```
$ dart run bin/logstat.dart dane/przyklad.log
Wpisy: 20 (odrzucone: 4)
Poziomy:
  DEBUG      1
  INFO      13
  WARN       3
  ERROR      3
Najczęstsze endpointy:
  1. GET /api/products          6
  2. POST /api/orders           3
  3. GET /api/users/42          2
Czas odpowiedzi: p50 = 47 ms, p95 = 3000 ms (n = 15)
Błędy serwera (5xx): 2 z 15 (13.3%)
Pominięte linie:
  linia 8: Nieznany poziom logowania (TRACE)
  linia 17: Niepoprawny status HTTP (20O)
  linia 20: Niepełny wpis HTTP
  linia 22: Niepoprawny znacznik czasu (wczoraj)
logstat: liczba pominiętych linii: 4
```

Ostatnia linia pochodzi ze `stderr` — przekierowanie `> raport.txt` zapisze sam raport.

```
$ dart run bin/logstat.dart --format json --top 2 dane/przyklad.log 2>/dev/null
{
  "wpisy": 20,
  "odrzucone": 4,
  "poziomy": {
    "DEBUG": 1,
    "INFO": 13,
    "WARN": 3,
    "ERROR": 3
  },
  "topEndpointy": [
    {
      "endpoint": "GET /api/products",
      "liczba": 6
    },
    {
      "endpoint": "POST /api/orders",
      "liczba": 3
    }
  ],
  "czasOdpowiedziMs": {
    "n": 15,
    "p50": 47,
    "p95": 3000
  },
  "bledySerwera": 2,
  "przykladoweBledy": [
    "linia 8: Nieznany poziom logowania (TRACE)",
    "linia 17: Niepoprawny status HTTP (20O)",
    "linia 20: Niepełny wpis HTTP",
    "linia 22: Niepoprawny znacznik czasu (wczoraj)"
  ]
}
```

Błędy i kody wyjścia:

```
$ dart run bin/logstat.dart --scisle dane/przyklad.log; echo "kod: $?"
logstat: linia 8: Nieznany poziom logowania (TRACE)
kod: 65
$ dart run bin/logstat.dart brak.log; echo "kod: $?"
logstat: nie ma pliku brak.log
kod: 66
$ dart run bin/logstat.dart -t 0 dane/przyklad.log; echo "kod: $?"
logstat: --top i --watki muszą być liczbami dodatnimi
kod: 64
$ grep -v ERROR dane/przyklad.log | dart run bin/logstat.dart -t 1 - 2>/dev/null | head -8
Wpisy: 17 (odrzucone: 4)
Poziomy:
  DEBUG      1
  INFO      13
  WARN       3
  ERROR      0
Najczęstsze endpointy:
  1. GET /api/products          6
```

Pomoc generuje `package:args`:

```
$ dart run bin/logstat.dart --help
Użycie: logstat [opcje] <plik | ->

-f, --format    Format raportu.
                [tekst (default), json]
-t, --top       Ile najczęstszych endpointów pokazać.
                (defaults to "3")
-w, --watki     Liczba isolate'ów; 1 = analiza strumieniowa.
                (defaults to "1")
    --scisle    Przerwij z kodem 65 przy pierwszej niepoprawnej linii.
-h, --pomoc     Pokaż pomoc.
```

## Krok 8: równoległość — kiedy się opłaca

Do pomiarów potrzebny jest duży plik. Generator używa `Random` ze stałym ziarnem, więc zawsze tworzy ten sam plik:

```dart nocheck
// Plik: tool/generuj.dart
// Generuje duży, deterministyczny plik logu do testów wydajności.
// Użycie: dart run tool/generuj.dart <liczba_linii> <plik>
import 'dart:io';
import 'dart:math';

const _endpointy = [
  'GET /api/products',
  'GET /api/users/42',
  'POST /api/orders',
  'GET /health',
  'DELETE /api/orders/7',
];

Future<void> main(List<String> argumenty) async {
  if (argumenty case [final liczbaTekst, final sciezka]) {
    final liczba = int.parse(liczbaTekst);
    final los = Random(42); // stałe ziarno = zawsze ten sam plik
    final start = DateTime.utc(2026, 11, 28);
    final plik = File(sciezka).openWrite();
    for (var i = 0; i < liczba; i++) {
      final czas = start.add(Duration(milliseconds: i * 10)).toIso8601String();
      final endpoint = _endpointy[los.nextInt(_endpointy.length)];
      final blad = los.nextInt(100) == 0;
      final status = blad ? 500 : 200;
      final ms = blad ? 1000 + los.nextInt(2000) : 5 + los.nextInt(200);
      plik.writeln(
        '$czas ${blad ? 'ERROR' : 'INFO'} $endpoint $status ${ms}ms',
      );
    }
    await plik.close();
  } else {
    stderr.writeln('Użycie: dart run tool/generuj.dart <liczba_linii> <plik>');
    exitCode = 64;
  }
}
```

```bash
dart run tool/generuj.dart 2000000 duzy.log     # ~113 MB
mkdir -p build && dart compile exe bin/logstat.dart -o build/logstat
time build/logstat -w 1 duzy.log
time build/logstat -w 4 duzy.log
```

Przykładowe wyniki (MacBook z 6 rdzeniami wydajnościowymi, binarka AOT; czasy będą inne na twojej maszynie):

| `--watki` | czas | przyspieszenie |
|-----------|------|----------------|
| 1 (strumieniowo) | 7,9 s | 1,0× |
| 2 | 4,9 s | 1,6× |
| 4 | 4,3 s | 1,8× |
| 6 | 3,8 s | 2,1× |

Raport jest identyczny we wszystkich trybach — sprawdzają to także testy. Przyspieszenie jest jednak daleko od liniowego, i to jest najważniejsza lekcja tego kroku. Część pracy wciąż wykonuje się sekwencyjnie w głównym isolacie: odczyt pliku, dekodowanie UTF-8, podział na linie, **kopiowanie** fragmentów do isolate'ów i kopiowanie wyników z powrotem, a na końcu sortowanie dwóch milionów czasów odpowiedzi. To prawo Amdahla w praktyce. Wątki współdzielące stertę mogłyby przekazać fragment przez wskaźnik; isolate'y nie dzielą pamięci i dane trzeba skopiować (z wyjątkiem wyniku zwracanego przez `Isolate.run`, który jest przekazywany bez kopiowania, gdy to możliwe).

Wnioski praktyczne:

- dla plików rzędu megabajtów tryb strumieniowy jest wystarczający i prostszy,
- isolate'y opłacają się, gdy praca na element jest droga w porównaniu z kosztem przesłania danych,
- lepsze skalowanie dałby podział pliku na zakresy **bajtów** i odczyt każdego zakresu bezpośrednio w isolacie (`RandomAccessFile`) — wtedy główny isolate niczego nie kopiuje (ćwiczenie dla chętnych w rozszerzeniach).

## Krok 9: testy

Trzy pliki testów odpowiadają trzem warstwom: parser (czysta funkcja — tabela przypadków), statystyki (agregacja, łączenie, równoległość) i CLI (cały program przez `uruchom`).

```dart nocheck
// Plik: test/parser_test.dart
import 'package:logstat/logstat.dart';
import 'package:test/test.dart';

void main() {
  group('parsujLinie — poprawne', () {
    test('wpis HTTP', () {
      final wpis = parsujLinie(
        '2026-11-28T10:00:01Z INFO GET /api/products 200 42ms',
      );
      expect(
        wpis,
        isA<WpisHttp>()
            .having((w) => w.czas, 'czas', DateTime.utc(2026, 11, 28, 10, 0, 1))
            .having((w) => w.poziom, 'poziom', Poziom.info)
            .having((w) => w.endpoint, 'endpoint', 'GET /api/products')
            .having((w) => w.status, 'status', 200)
            .having((w) => w.czasMs, 'czasMs', 42),
      );
    });

    test('wpis tekstowy skleja komunikat', () {
      final wpis = parsujLinie(
        '2026-11-28T10:00:06Z ERROR baza danych:   limit połączeń',
      );
      expect(
        wpis,
        isA<WpisTekstowy>()
            .having((w) => w.poziom, 'poziom', Poziom.error)
            .having(
              (w) => w.komunikat,
              'komunikat',
              'baza danych: limit połączeń',
            ),
      );
    });
  });

  group('parsujLinie — niepoprawne', () {
    const przypadki = [
      ('2026-11-28T10:00:05Z TRACE start', 'Nieznany poziom logowania'),
      ('wczoraj INFO start', 'Niepoprawny znacznik czasu'),
      ('2026-11-28T10:00:05Z INFO GET /x 20O 40ms', 'Niepoprawny status HTTP'),
      ('2026-11-28T10:00:05Z INFO GET /x 999 40ms', 'Niepoprawny status HTTP'),
      (
        '2026-11-28T10:00:05Z INFO GET /x 200 40',
        'Niepoprawny czas odpowiedzi',
      ),
      ('2026-11-28T10:00:05Z INFO GET /x', 'Niepełny wpis HTTP'),
      ('2026-11-28T10:00:05Z INFO', 'Za mało pól'),
    ];

    for (final (linia, powod) in przypadki) {
      test(powod, () {
        expect(
          () => parsujLinie(linia),
          throwsA(
            isA<FormatException>().having((e) => e.message, 'message', powod),
          ),
        );
      });
    }
  });
}
```

```dart nocheck
// Plik: test/statystyki_test.dart
import 'package:logstat/logstat.dart';
import 'package:test/test.dart';

const _linie = [
  '2026-11-28T10:00:00Z INFO GET /a 200 10ms',
  '2026-11-28T10:00:01Z INFO GET /b 200 20ms',
  '2026-11-28T10:00:02Z ERROR GET /a 500 900ms',
  'zła linia',
  '2026-11-28T10:00:03Z WARN wolne zapytanie',
  '2026-11-28T10:00:04Z INFO POST /c 201 30ms',
  '2026-11-28T10:00:05Z INFO GET /b 200 40ms',
];

Statystyki _sekwencyjnie(List<String> linie) {
  final s = Statystyki();
  for (final (i, linia) in linie.indexed) {
    s.przetworzLinie(linia, i + 1);
  }
  return s;
}

void main() {
  group('percentyl', () {
    test('pusta lista daje null', () {
      expect(percentyl([], 95), isNull);
    });

    test('metoda najbliższej rangi', () {
      final dane = [for (var i = 1; i <= 20; i++) i * 10]; // 10..200
      expect(percentyl(dane, 50), 100);
      expect(percentyl(dane, 95), 190);
      expect(percentyl(dane, 100), 200);
      expect(percentyl([7], 95), 7);
    });
  });

  test('zlicza poziomy, endpointy i błędy serwera', () {
    final raport = _sekwencyjnie(_linie).raport(top: 2);
    expect(raport.wpisy, 6);
    expect(raport.odrzucone, 1);
    expect(raport.poziomy, {
      Poziom.debug: 0,
      Poziom.info: 4,
      Poziom.warn: 1,
      Poziom.error: 1,
    });
    // remis 2:2 rozstrzyga kolejność alfabetyczna
    expect(raport.topEndpointy, [('GET /a', 2), ('GET /b', 2)]);
    expect(raport.bledySerwera, 1);
    expect(raport.przykladoweBledy, ['linia 4: Za mało pól']);
  });

  test('tryb ścisły przerywa na pierwszym błędzie', () {
    final s = Statystyki();
    expect(
      () => s.przetworzLinie('zła linia', 4, scisle: true),
      throwsA(isA<BladLinii>().having((e) => e.numer, 'numer', 4)),
    );
  });

  test('dolacz daje to samo co analiza w jednym kawałku', () {
    final calosc = _sekwencyjnie(_linie);
    final pierwsza = _sekwencyjnie(_linie.sublist(0, 3));
    final druga = Statystyki();
    for (var i = 3; i < _linie.length; i++) {
      druga.przetworzLinie(_linie[i], i + 1);
    }
    pierwsza.dolacz(druga);
    expect(pierwsza.raport().toJson(), calosc.raport().toJson());
  });

  for (final watki in [1, 2, 3, 10]) {
    test('analiza równoległa (watki: $watki) = sekwencyjna', () async {
      final rownolegle = await analizujRownolegle(_linie, watki);
      expect(
        rownolegle.raport().toJson(),
        _sekwencyjnie(_linie).raport().toJson(),
      );
    });
  }
}
```

Test „`dolacz` daje to samo co analiza w jednym kawałku” i testy dla różnej liczby isolate'ów sprawdzają **własność**, a nie konkretne liczby: niezależnie od podziału wynik ma być identyczny. Porównujemy `toJson()`, bo `Raport` nie ma własnego `==` — a mapy i listy porównywane przez `expect` są porównywane głęboko (moduł 11.1).

```dart nocheck
// Plik: test/cli_test.dart
import 'dart:convert';
import 'dart:io';

import 'package:logstat/logstat.dart';
import 'package:test/test.dart';

const _log = '''
2026-11-28T10:00:00Z INFO GET /a 200 10ms
2026-11-28T10:00:01Z INFO GET /a 200 30ms
2026-11-28T10:00:02Z TRACE GET /a 200 20ms
2026-11-28T10:00:03Z ERROR POST /b 503 900ms
''';

/// Wynik jednego uruchomienia CLI.
typedef Wynik = ({int kod, String wyjscie, String bledy});

Future<Wynik> _uruchom(List<String> argumenty, {String? stdinTekst}) async {
  final wyjscie = StringBuffer();
  final bledy = StringBuffer();
  final kod = await uruchom(
    argumenty,
    wyjscie: wyjscie,
    bledy: bledy,
    wejscie: stdinTekst == null ? null : Stream.value(utf8.encode(stdinTekst)),
  );
  return (kod: kod, wyjscie: wyjscie.toString(), bledy: bledy.toString());
}

void main() {
  late String sciezka;

  setUp(() async {
    final katalog = await Directory.systemTemp.createTemp('logstat_');
    addTearDown(() => katalog.delete(recursive: true));
    sciezka = '${katalog.path}/serwer.log';
    await File(sciezka).writeAsString(_log);
  });

  test('raport JSON', () async {
    final wynik = await _uruchom(['--format', 'json', sciezka]);
    expect(wynik.kod, kodOk);
    final json = jsonDecode(wynik.wyjscie) as Map<String, Object?>;
    expect(json['wpisy'], 3);
    expect(json['odrzucone'], 1);
    expect(json['czasOdpowiedziMs'], {'n': 3, 'p50': 30, 'p95': 900});
    expect(json['topEndpointy'], [
      {'endpoint': 'GET /a', 'liczba': 2},
      {'endpoint': 'POST /b', 'liczba': 1},
    ]);
    expect(wynik.bledy, contains('liczba pominiętych linii: 1'));
  });

  test('stdin, gdy ścieżka to -', () async {
    final wynik = await _uruchom(['-'], stdinTekst: _log);
    expect(wynik.kod, kodOk);
    expect(wynik.wyjscie, startsWith('Wpisy: 3 (odrzucone: 1)'));
  });

  test('wiele isolate\'ów daje ten sam raport', () async {
    final jeden = await _uruchom(['-f', 'json', sciezka]);
    final cztery = await _uruchom(['-f', 'json', '-w', '4', sciezka]);
    expect(cztery.wyjscie, jeden.wyjscie);
  });

  group('kody wyjścia', () {
    final przypadki = <(String, List<String> Function(), int)>[
      ('brak argumentów', () => [], kodUzycie),
      ('nieznana opcja', () => ['--szybko', sciezka], kodUzycie),
      ('zły format', () => ['-f', 'xml', sciezka], kodUzycie),
      ('zerowe --top', () => ['-t', '0', sciezka], kodUzycie),
      ('brak pliku', () => ['nie_ma.log'], kodBrakPliku),
      ('tryb ścisły', () => ['--scisle', sciezka], kodDane),
      ('pomoc', () => ['-h'], kodOk),
    ];

    for (final (opis, argumenty, kod) in przypadki) {
      test(opis, () async {
        // argumenty są funkcją, bo `sciezka` powstaje dopiero w setUp
        expect((await _uruchom(argumenty())).kod, kod);
      });
    }
  });

  test('tryb ścisły podaje numer linii', () async {
    final wynik = await _uruchom(['--scisle', sciezka]);
    expect(wynik.bledy, contains('linia 3: Nieznany poziom logowania (TRACE)'));
    expect(wynik.wyjscie, isEmpty);
  });
}
```

W tabeli przypadków argumenty są funkcjami (`() => [...]`), bo `sciezka` powstaje dopiero w `setUp` — w chwili budowania tabeli (podczas rejestracji testów) jeszcze jej nie ma. Gdyby tabela powstawała wewnątrz testu, już po `setUp`, funkcje nie byłyby potrzebne — ale wtedy nie dałoby się zarejestrować osobnego testu na każdy wiersz.

```
$ dart analyze
Analyzing logstat...
No issues found!
$ dart test
...
00:00 +29: All tests passed!
```

## Podsumowanie decyzji

| Decyzja | Dlaczego |
|---------|----------|
| Parser jako czysta funkcja rzucająca `FormatException` | testy bez plików; obsługa błędów w jednym miejscu wyżej |
| `sealed class Wpis` | kompilator pilnuje obsługi wszystkich rodzajów wpisów |
| Zmienne `Statystyki` + niezmienny `Raport` | szybka agregacja, bezpieczne przekazywanie wyniku |
| Deterministyczny ranking (remisy alfabetycznie) | ten sam wynik przy każdym podziale na fragmenty |
| `Stream<List<int>>` jako wejście analizy | ten sam kod dla pliku, stdin i testów |
| Każdy isolate liczy własne statystyki, łączymy na końcu | brak wspólnego stanu, brak synchronizacji |
| `uruchom(...)` zwraca kod wyjścia, I/O wstrzykiwane | cały program testowalny jak funkcja |
| `exitCode` zamiast `exit()` | bufory i `finally` zdążą się wykonać |
| Kody `sysexits.h` | skrypty mogą odróżnić złe argumenty od złych danych |

## Pomysły na rozszerzenia

1. **Filtrowanie po czasie:** opcje `--od` i `--do` (ISO 8601). Gdzie je zastosować, żeby nie parsować niepotrzebnie całego pliku? (Wskazówka: `Stream.skipWhile`/`takeWhile`, jeśli log jest posortowany po czasie.)
2. **Tryb `--follow`** jak `tail -f`: śledzenie dopisywanych linii (`File.watch` albo okresowe `RandomAccessFile.read` od ostatniej pozycji) i wypisywanie raportu co N sekund (`Timer.periodic` lub `Stream.periodic`).
3. **Lepsza równoległość:** podziel plik na zakresy bajtów (wyrównane do końca linii) i każ isolate'om czytać je samodzielnie. Zmierz różnicę na pliku z kroku 8.
4. **Percentyle w stałej pamięci:** zamiast listy wszystkich czasów histogram z kubełkami logarytmicznymi (jak HDR Histogram). Napisz test, który sprawdza, że błąd p95 nie przekracza np. 1%.
5. **Inne formaty wejścia:** wpisy JSON w liniach (JSON Lines) albo CSV. Zrób z parsera interfejs (`abstract interface class ParserLogu`) z dwiema implementacjami wybieranymi opcją `--wejscie`.
6. **Dystrybucja:** `dart compile exe` dla macOS i kompilacja skrośna `--target-os=linux` w CI; albo `executables:` w `pubspec.yaml` i instalacja przez `dart install`.

## Podsumowanie

- Program w Darcie dzielisz na biblioteki (pliki) w `lib/src/`, eksportowane z jednego pliku `lib/<pakiet>.dart`; `bin/` zawiera tylko cienki `main`.
- Duże pliki czytasz strumieniowo: `openRead()` → `utf8.decoder` → `LineSplitter` → `await for`. Ten sam kod obsłuży `stdin` i dane testowe.
- Klasy `sealed`, wzorce list z `when` i wzorce obiektowe zastępują sprawdzanie typów w łańcuchu `if` i ręczne indeksowanie pól — z gwarancją wyczerpania wariantów.
- Błędy danych to wyjątki (`FormatException`, własny `BladLinii`), zamieniane na kody wyjścia w jednym miejscu. `exitCode` zamiast `exit()`.
- `Isolate.run` daje prawdziwą równoległość bez wspólnego stanu, ale dane są kopiowane — zysk zależy od proporcji pracy do kosztu przesłania. Mierz, zanim zrównoleglisz.
- Testowalność wynika z architektury: czyste funkcje, wstrzykiwane wejście/wyjście, deterministyczne wyniki. Testy sprawdzają zarówno konkretne przypadki, jak i własności („podział nie zmienia wyniku”).

## Ćwiczenia

### Ćwiczenie 1: Który błąd zostanie zgłoszony? (Znajdź błąd)

W trybie `--scisle --watki 2` plik ma dwie złe linie: 49 999 (pod koniec pierwszego fragmentu) i 50 001 (na początku drugiego). Użytkownik oczekuje, że program zgłosi **pierwszą** złą linię, tak jak w trybie strumieniowym. Ten test nie przechodzi:

```dart nocheck
// Plik: test/statystyki_test.dart (fragment)
test('tryb ścisły równolegle: zawsze najwcześniejsza zła linia', () async {
  const dobra = '2026-11-28T10:00:00Z INFO GET /a 200 1ms';
  final linie = List.filled(100000, dobra);
  linie[49998] = 'zła linia'; // koniec 1. fragmentu — wykryta późno
  linie[50000] = 'zła linia'; // początek 2. fragmentu — wykryta od razu
  await expectLater(
    analizujRownolegle(linie, 2, scisle: true),
    throwsA(isA<BladLinii>().having((e) => e.numer, 'numer', 49999)),
  );
});
```

```
  Expected: throws <Instance of 'BladLinii'> with `numer`: <49999>
    Actual: <Instance of 'Future<Statystyki>'>
            which has `numer` with value <50001>
```

Dlaczego program zgłasza linię 50 001? Czy wynik jest deterministyczny? Popraw `analizujRownolegle`.

<details>
<summary>Odpowiedź</summary>

`Future.wait` kończy się błędem **pierwszego `Future`, który zakończy się błędem w czasie**, a nie pierwszego na liście. Drugi isolate trafia na złą linię natychmiast, pierwszy — dopiero po przetworzeniu prawie 50 tysięcy linii. Wynik zależy więc od szybkości isolate'ów, czyli jest niedeterministyczny. To wyścig, choć nie ma tu żadnej wspólnej pamięci — wyścig o to, kto pierwszy zgłosi wynik. Ten sam błąd łatwo popełnić w każdym języku, gdy z wielu równoległych zadań bierze się „pierwszy błąd, który przyszedł”.

Poprawka: poczekać na **wszystkie** fragmenty i wybrać błąd z najwcześniejszego fragmentu. Rozszerzenie `.wait` na liście `Future` (Dart 3) robi dokładnie to: czeka na wszystkie, a w razie błędów rzuca `ParallelWaitError`, w którym błędy leżą na pozycjach odpowiadających `Future`'om.

```dart nocheck
// Plik: lib/src/analiza.dart (fragment; na górze pliku dodaj import 'dart:async';)
  final zadania = [
    for (var start = 0; start < linie.length; start += rozmiar)
      _analizujFragment(
        linie.sublist(start, min(start + rozmiar, linie.length)),
        start + 1,
        scisle,
      ),
  ];
  try {
    // .wait (Dart 3) czeka na WSZYSTKIE i zbiera błędy według pozycji.
    final czesci = await zadania.wait;
    return czesci.reduce((razem, czesc) => razem..dolacz(czesc));
  } on ParallelWaitError<List<Statystyki?>, List<AsyncError?>> catch (e) {
    // Pierwszy błąd w kolejności FRAGMENTÓW = najwcześniejsza linia.
    final pierwszy = e.errors.nonNulls.first;
    Error.throwWithStackTrace(pierwszy.error, pierwszy.stackTrace);
  }
```

Wewnątrz fragmentu tryb ścisły i tak zatrzymuje się na pierwszej złej linii, więc błąd z najwcześniejszego fragmentu to najwcześniejsza zła linia w pliku. `Error.throwWithStackTrace` zachowuje oryginalny ślad stosu. Koszt poprawki: przy błędzie czekamy, aż skończą się wszystkie isolate'y — za determinizm płacimy czasem.

</details>

### Ćwiczenie 2: Klasy statusów (Zadanie)

Dodaj do raportu liczbę odpowiedzi w każdej klasie statusów HTTP (`2xx`, `3xx`, `4xx`, `5xx`):

- w `Statystyki` — nowa mapa liczona w `dodaj` i łączona w `dolacz`,
- w `Raport` — pole `klasyStatusow` z kluczami posortowanymi rosnąco, w JSON-ie pod kluczem `statusy`, w tekście jako linia `Statusy: 2xx: 12, 4xx: 1, 5xx: 2`,
- test w `test/statystyki_test.dart`.

Dla `dane/przyklad.log` raport tekstowy powinien zawierać:

```
Błędy serwera (5xx): 2 z 15 (13.3%)
Statusy: 2xx: 12, 4xx: 1, 5xx: 2
```

Zastanów się: dlaczego klucze trzeba posortować w `raport()`, skoro mapa literałowa zachowuje kolejność wstawiania?

<details>
<summary>Rozwiązanie referencyjne</summary>

Zmiany w `lib/src/statystyki.dart` (pokazane fragmenty; reszta pliku bez zmian):

```dart nocheck
// Plik: lib/src/statystyki.dart (fragmenty)
class Statystyki {
  // ...
  final klasyStatusow = <String, int>{};

  void dodaj(Wpis wpis) {
    // ...
    if (wpis case WpisHttp(:final endpoint, :final status, :final czasMs)) {
      // ...
      klasyStatusow.update(
        '${status ~/ 100}xx',
        (n) => n + 1,
        ifAbsent: () => 1,
      );
    }
  }

  void dolacz(Statystyki inne) {
    // ...
    inne.klasyStatusow.forEach(
      (k, n) => klasyStatusow.update(k, (m) => m + n, ifAbsent: () => n),
    );
  }

  Raport raport({int top = 3}) {
    // ...
    return Raport(
      // ...
      klasyStatusow: {
        for (final k in klasyStatusow.keys.toList()..sort())
          k: klasyStatusow[k]!,
      },
      // ...
    );
  }
}

class Raport({
  // ...
  required final Map<String, int> klasyStatusow,
  // ...
}) {
  Map<String, Object?> toJson() => {
    // ...
    'statusy': klasyStatusow,
    // ...
  };

  String doTekstu() {
    // ... w gałęzi z żądaniami HTTP:
      b
        // ...
        ..writeln('Błędy serwera (5xx): $bledySerwera z $zadania ($procent%)')
        ..writeln(
          'Statusy: ${klasyStatusow.entries.map((e) => '${e.key}: ${e.value}').join(', ')}',
        );
    // ...
  }
}
```

```dart nocheck
// Plik: test/statystyki_test.dart (nowy test w main)
test('zlicza klasy statusów', () {
  final raport = _sekwencyjnie(_linie).raport();
  expect(raport.klasyStatusow, {'2xx': 4, '5xx': 1});
  expect(raport.toJson()['statusy'], {'2xx': 4, '5xx': 1});
});
```

Sortowanie: mapa zachowuje kolejność **wstawiania**, a ta zależy od danych (który status pojawił się pierwszy) i — w trybie równoległym — od tego, który fragment został dołączony jako pierwszy. Raport ma być deterministyczny, więc kolejność ustalamy jawnie. Zwróć też uwagę, że testy z kroku 9 („analiza równoległa = sekwencyjna”) automatycznie objęły nowe pole, bo porównują całe `toJson()` — zapomniane łączenie w `dolacz` od razu by je wywróciło.

</details>

### Ćwiczenie 3: Licznik poziomów (Przepisz idiomatycznie)

Ta funkcja liczy wpisy według poziomu (drugie pole linii), ale przyjmuje cały tekst naraz, więc nie da się jej użyć z dużym plikiem ani ze `stdin`. Dzieli linie tylko po `\n`, a licznik aktualizuje przez `containsKey` i `!`:

```dart
Map<String, int> policzPoziomy(String tekst) {
  final licznik = <String, int>{};
  final linie = tekst.split('\n');
  for (var i = 0; i < linie.length; i++) {
    final pola = linie[i].split(' ');
    if (pola.length < 2) {
      continue;
    }
    if (licznik.containsKey(pola[1])) {
      licznik[pola[1]] = licznik[pola[1]]! + 1;
    } else {
      licznik[pola[1]] = 1;
    }
  }
  return licznik;
}
```

Przepisz ją idiomatycznie. Funkcja ma przyjmować strumień bajtów (żeby dało się ją wywołać z plikiem, `stdin` i danymi testowymi) i przetwarzać go linia po linii, a `main` ma ją wywołać na danych z napisu.

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';

Future<Map<String, int>> policzPoziomy(Stream<List<int>> wejscie) async {
  final licznik = <String, int>{};
  final linie = wejscie.transform(utf8.decoder).transform(const LineSplitter());
  await for (final linia in linie) {
    final pola = linia.split(' ');
    if (pola.length < 2) continue;
    licznik.update(pola[1], (n) => n + 1, ifAbsent: () => 1);
  }
  return licznik;
}

Future<void> main() async {
  const log =
      '2026-11-28T10:00:00Z INFO start\n'
      '2026-11-28T10:00:01Z ERROR awaria\n'
      'śmieci\n'
      '2026-11-28T10:00:02Z INFO koniec\n';
  final wynik = await policzPoziomy(Stream.value(utf8.encode(log)));
  for (final MapEntry(:key, :value) in wynik.entries) {
    print('$key: $value');
  }
}
// Oczekiwane wyjście:
// INFO: 2
// ERROR: 1
```

- `String` → `Stream<List<int>>`; ręczny `split('\n')` → dwie transformacje strumienia (`utf8.decoder` i `LineSplitter`, który rozpoznaje też `\r\n`). Pamięć nie zależy już od rozmiaru wejścia.
- Błąd odczytu albo niepoprawny UTF-8 pojawi się jako wyjątek w `await for` i poleci do wywołującego — nie trzeba go sprawdzać osobno.
- `containsKey` + `!` → `update(..., ifAbsent:)`: jedno wyszukiwanie w mapie i żadnego wymuszenia nie-nulla. Brakujący klucz to `null`, nie `0`, więc samo `licznik[k]++` się nie skompiluje.
- `Stream.value(utf8.encode(log))` udaje plik w jednym kawałku — w testach to najprostszy sposób na dostarczenie danych.
- Kolejność wyniku (`INFO`, potem `ERROR`) to kolejność pierwszego wystąpienia — domyślna mapa w Darcie (`LinkedHashMap`) zachowuje kolejność wstawiania.

</details>

---

**Następny moduł:** [Od Darta do Fluttera](../13-next/01-dart-to-flutter.md)

