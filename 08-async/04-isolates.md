---
id: "8.4"
title: "Isolate'y — prawdziwa równoległość"
difficulty: "advanced"
section: "08-async"
prerequisites:
  - "Event loop, Future i async/await"
  - "Strumienie (Stream) i async*"
  - "Błędy w kodzie asynchronicznym"
---

# 8.4 Isolate'y — prawdziwa równoległość

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Event loop, Future i async/await](01-async-await.md), [Strumienie (Stream) i async*](02-streams.md), [Błędy w kodzie asynchronicznym](03-async-errors.md)
- **Cele nauki:**
  1. Rozumieć, czym isolate różni się od wątku ze współdzieloną pamięcią: osobna pamięć, kopiowanie wiadomości, brak muteksów — i jaki ma to koszt.
  2. Odciążać obliczenia CPU przez `Isolate.run` i zrównoleglać je przez `Future.wait`.
  3. Budować długożyjących workerów na `Isolate.spawn`, `SendPort` i `ReceivePort`, łącznie z obsługą błędów i zamykaniem.
  4. Rozpoznawać wyścigi logiczne, które zdarzają się nawet w jednym isolate'ie, między kolejnymi `await`.

---

## W pigułce

Jeśli przywykłeś do wątków, które **współdzielą pamięć** z resztą programu i synchronizuje się je muteksami, Dart zaskoczy cię innym modelem: każdy **isolate** ma własną stertę i własną pętlę zdarzeń. Isolate'y nie współdzielą pamięci — komunikują się wyłącznie wiadomościami.

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| praca w tle na innym rdzeniu | `Isolate.run(f)` / `Isolate.spawn(f, arg)` | isolate kosztuje dziesiątki mikrosekund i ok. 30 KB |
| pamięć | brak współdzielonej pamięci | wiadomości są **kopiowane**, nie ma wyścigów o dane ani muteksów |
| zmienna globalna | **osobna w każdym isolate'ie** | zmiana w workerze nie jest widoczna w `main` |
| komunikacja | `ReceivePort` + `SendPort` | porty są **nietypowane** (`dynamic`) |
| wysyłanie | `send` **nigdy nie blokuje**, kolejka bez limitu | brak naturalnego przeciwciśnienia (backpressure) |
| koniec strumienia wiadomości | brak „zamknięcia” od strony nadawcy | stosuj znacznik końca albo `onExit` |
| wysłanie na zamknięty port | wiadomość **cicho ginie** | nadawca się o tym nie dowie |
| czekanie na kilka źródeł | brak osobnej instrukcji | `Future.any`, `Stream`y, jeden port z różnymi typami wiadomości |
| nieobsłużony błąd | kończy **tylko ten isolate** | `main` dowiaduje się przez `onError`/`onExit` |
| liczba workerów | sam decydujesz, ile isolate'ów | rozsądnie: `Platform.numberOfProcessors` |

Najważniejsza zasada: **nie tworzysz isolate'a na każde żądanie czy element**. Isolate służy do pracy obciążającej procesor (CPU-bound). Na I/O wystarcza `async`/`await` w jednym isolate'ie.

---

## 1. Jeden isolate — jeden wątek wykonania

Z modułu [8.1](01-async-await.md) wiesz, że `async`/`await` przeplata zadania w **jednej** pętli zdarzeń. Dopóki wykonuje się kod synchroniczny, nic innego w tym isolate'ie nie ruszy: ani timer, ani obsługa żądania HTTP, ani (we Flutterze) rysowanie klatki. Słowo `async` przy funkcji nie tworzy wątku.

```dart
import 'dart:async';

int sumaDo(int n) {
  var suma = 0;
  for (var i = 1; i <= n; i++) {
    suma += i;
  }
  return suma;
}

// `async` niczego nie przenosi do innego wątku — ciało wykona się od razu, w całości.
Future<int> sumaAsync(int n) async => sumaDo(n);

Future<void> main() async {
  Timer(Duration.zero, () => print('timer: dopiero teraz'));
  print('start');
  print('suma: ${await sumaAsync(50000000)}');
  print('koniec main');
}
// Oczekiwane wyjście:
// start
// suma: 1250000025000000
// koniec main
// timer: dopiero teraz
```

Timer był gotowy „od razu”, ale dostał szansę dopiero, gdy pętla zdarzeń odzyskała kontrolę.

Sama maszyna wirtualna Darta jest wielowątkowa: osobne wątki obsługują odśmiecanie (GC), kompilację i operacje plikowe. Isolate'y działają na puli wątków systemowych, więc dwa isolate'y naprawdę liczą równolegle na dwóch rdzeniach. Wątek nie jest jednak przypisany do isolate'a na stałe, a **twój kod w danym isolate'ie zawsze wykonuje się sekwencyjnie**.

---

## 2. `Isolate.run` — 90% przypadków

`Isolate.run` (Dart 2.19+) tworzy nowy isolate, wykonuje w nim funkcję, zwraca jej wynik jako `Future` i sprząta isolate. To „uruchom w tle i poczekaj na wynik” w jednej linii.

```dart
import 'dart:convert';
import 'dart:isolate';

// Typowe zadanie CPU: zdekodowanie dużego JSON-a.
int policzAktywnych(String json) {
  final lista = jsonDecode(json) as List<Object?>;
  return lista.where((e) => e is Map && e['aktywny'] == true).length;
}

Future<void> main() async {
  final json = jsonEncode([
    for (var i = 0; i < 100000; i++) {'id': i, 'aktywny': i % 3 == 0},
  ]);

  // Domknięcie (closure) razem z przechwyconym `json` zostaje skopiowane do nowego isolate'a.
  final aktywni = await Isolate.run(() => policzAktywnych(json));
  print('aktywnych: $aktywni');

  // Wyjątek z isolate'a wraca jako błąd tego samego typu.
  try {
    await Isolate.run(() => int.parse('nie-liczba'));
  } on FormatException catch (e) {
    print('złapano w main: ${e.message}');
  }
}
// Oczekiwane wyjście:
// aktywnych: 33334
// złapano w main: Invalid radix-10 number
```

Do nowego isolate'a trafia **kopia** domknięcia i wszystkiego, co ono przechwytuje. Wynik wraca w drugą stronę **bez kopiowania**: `Isolate.run` odsyła go przez `Isolate.exit` (sekcja 6), a ten przekazuje graf obiektów odbiorcy. Kosztowne jest więc wysyłanie dużych danych *do* isolate'a. Odbiór wyniku jest tani.

> **We Flutterze:** funkcja `compute(f, arg)` z `package:flutter/foundation.dart` to w praktyce `Isolate.run`. Typowe zastosowanie to dekodowanie dużej odpowiedzi JSON tak, żeby nie zgubić klatek animacji. Wątek UI ma na klatkę ok. 16 ms.

### Równoległość: `Future.wait` na kilku `Isolate.run`

Wzorzec fan-out/fan-in (rozdziel pracę, zbierz wyniki) to w Darcie lista `Future` z `Isolate.run` przekazana do `Future.wait`. Wyniki wracają w kolejności listy, nie w kolejności ukończenia.

```dart
import 'dart:io';
import 'dart:isolate';

bool czyPierwsza(int n) {
  if (n < 2) return false;
  for (var d = 2; d * d <= n; d++) {
    if (n % d == 0) return false;
  }
  return true;
}

int policzPierwsze(int od, int doWylacznie) {
  var ile = 0;
  for (var n = od; n < doWylacznie; n++) {
    if (czyPierwsza(n)) ile++;
  }
  return ile;
}

Future<void> main() async {
  const gorna = 2000000;
  final rdzenie = Platform.numberOfProcessors; // tyle isolate'ów, ile rdzeni
  final krok = (gorna / rdzenie).ceil();

  final czesci = await Future.wait([
    for (var start = 0; start < gorna; start += krok)
      Isolate.run(() => policzPierwsze(start, (start + krok).clamp(0, gorna))),
  ]);

  print('liczb pierwszych < $gorna: ${czesci.reduce((a, b) => a + b)}');
}
// Oczekiwane wyjście:
// liczb pierwszych < 2000000: 148933
```

Zmienna pętli `for` w Darcie jest nowa w każdej iteracji, więc każde domknięcie widzi własne `start`. W językach, w których zmienna pętli jest jedna na całą pętlę, wszystkie domknięcia widziałyby jej ostatnią wartość — tu ten problem nie występuje.

---

## 3. Co trafia do isolate'a: kopie, nie referencje

Isolate'y uruchomione przez `Isolate.run` i `Isolate.spawn` należą do tej samej **grupy isolate'ów** (isolate group) co twórca: współdzielą skompilowany kod, ale nie obiekty. Przesłać można prawie wszystko: typy proste, kolekcje, rekordy, instancje własnych klas, domknięcia, `SendPort`. Każdy niezmienny obiekt (np. `String`, obiekty `const`) może być współdzielony. Wszystko inne jest **kopiowane głęboko**.

Nie da się przesłać obiektów związanych z zasobem natywnym albo z konkretnym isolate'em:

- `ReceivePort` i `RawReceivePort` — przesyłasz ich `sendPort`,
- `Socket`, `RawSocket`, otwarty `RandomAccessFile`,
- `Pointer`, `DynamicLibrary` i obiekty `Finalizable` z `dart:ffi`.

Taka próba kończy się `ArgumentError` w czasie wykonania. Ostrzejsze reguły (tylko typy proste, kolekcje i `SendPort`) dotyczą wyłącznie `Isolate.spawnUri`, który uruchamia program z innego pliku. W praktyce prawie się go nie używa.

```dart
import 'dart:isolate';

class Zamowienie {
  final int id;
  final List<String> pozycje;
  Zamowienie(this.id, this.pozycje);
}

var licznikGlobalny = 0; // każdy isolate ma WŁASNĄ kopię tej zmiennej

Future<void> main() async {
  final zamowienie = Zamowienie(7, ['kawa']);

  final (id, ile) = await Isolate.run(() {
    zamowienie.pozycje.add('ciastko'); // modyfikujemy KOPIĘ
    licznikGlobalny += 100; // zmienna globalna innego isolate'a
    return (zamowienie.id, zamowienie.pozycje.length);
  });

  print('w workerze: id=$id, pozycji=$ile');
  print('w main: pozycje=${zamowienie.pozycje}, licznik=$licznikGlobalny');
}
// Oczekiwane wyjście:
// w workerze: id=7, pozycji=2
// w main: pozycje=[kawa], licznik=0
```

> **Pułapka:** przy wątkach ze współdzieloną pamięcią naturalne jest dopisanie wyniku do wspólnej listy albo zwiększenie globalnego licznika pod muteksem. W Darcie to się **kompiluje i nie działa**: zmiany lądują w kopii albo w zmiennych globalnych innego isolate'a. Wynik wraca tylko jako wartość zwracana albo wiadomość. W zamian nie ma wyścigów o dane i nie potrzebujesz muteksów.

### Domknięcie przechwytuje więcej, niż myślisz

Maszyna wirtualna Darta trzyma zmienne przechwycone przez domknięcia jednej funkcji we wspólnym „kontekście”. Domknięcie wysłane do isolate'a ciągnie ze sobą cały ten kontekst, także zmienne, których samo nie używa.

```dart
import 'dart:isolate';

Future<void> main() async {
  final port = ReceivePort();
  void zamknijPort() => port.close(); // inne domknięcie przechwytuje `port`

  final dane = [1, 2, 3];
  try {
    // To domknięcie używa tylko `dane`, ale kontekst main zawiera też `port`.
    await Isolate.run(() => dane.length);
  } on ArgumentError catch (e) {
    // Pełny komunikat zawiera też ścieżkę: „<- Context ... <- Closure ...”.
    print('nie da się wysłać: ${(e.message as String).split(':').first}');
  }
  zamknijPort();

  // Rozwiązanie: funkcja, która dostaje tylko to, czego potrzebuje.
  print('długość: ${await policzWIsolacie(dane)}');
}

Future<int> policzWIsolacie(List<int> dane) => Isolate.run(() => dane.length);
// Oczekiwane wyjście:
// nie da się wysłać: Illegal argument in isolate message
// długość: 3
```

Ta sama pułapka pojawia się w metodach klas: domknięcie odwołujące się do pola przechwytuje `this`, a z nim wszystkie pola obiektu. Bezpieczny wzorzec to osobna funkcja (najlepiej najwyższego poziomu albo statyczna), która przyjmuje wyłącznie potrzebne dane.

### Duże bufory binarne: `TransferableTypedData`

Zwykłe wysłanie `Uint8List` kopiuje bajty przy każdym `send`. `TransferableTypedData.fromList` kopiuje je **raz**, przy tworzeniu obiektu. Potem obiekt przechodzi przez port bez dalszego kopiowania, a odbiorca wywołuje `materialize()`, żeby dostać `ByteBuffer`. Oryginalna lista nadawcy pozostaje niezależna. Jednorazowy jest sam obiekt transferowy: drugie `materialize()` rzuca `ArgumentError`.

```dart
import 'dart:isolate';
import 'dart:typed_data';

void odbiorca(TransferableTypedData paczka) {
  final bajty = paczka.materialize().asUint8List();
  print('worker: ${bajty.length} bajtów, suma=${bajty.reduce((a, b) => a + b)}');
}

Future<void> main() async {
  final bufor = Uint8List(1024)..fillRange(0, 1024, 1);
  final paczka = TransferableTypedData.fromList([bufor]); // jedna kopia tutaj

  final koniec = ReceivePort();
  await Isolate.spawn(odbiorca, paczka, onExit: koniec.sendPort);
  await koniec.first;
  print('main: bufor nadal ma ${bufor.length} bajtów');
}
// Oczekiwane wyjście:
// worker: 1024 bajtów, suma=1024
// main: bufor nadal ma 1024 bajtów
```

`print` działa w każdym isolate'ie i pisze na to samo standardowe wyjście procesu.

---

## 4. Długożyjący worker: `Isolate.spawn` i porty

`Isolate.run` tworzy isolate na jedno zadanie. Gdy zadań jest dużo (np. kolejne obrazy do przeskalowania), lepszy jest worker uruchomiony raz przez `Isolate.spawn(funkcja, argument)`. Funkcja wejściowa dostaje jeden argument, zwykle `SendPort`, przez który odeśle wiadomości. Isolate żyje, dopóki ma otwarte `ReceivePort`y albo zaplanowaną pracę.

`ReceivePort` to strumień (`Stream`) przychodzących wiadomości. Jego `sendPort` można rozdać dowolnej liczbie nadawców. Komunikacja dwukierunkowa wymaga więc „uścisku dłoni” (handshake): worker tworzy własny `ReceivePort` i odsyła jego `sendPort`.

Poniższy worker obsługuje wzorzec żądanie–odpowiedź. Każde żądanie niesie własny port odpowiedzi, więc odpowiedzi nie da się pomylić, nawet przy wielu równoległych żądaniach.

```dart
import 'dart:isolate';

// Wiadomości do workera: rekord (liczba, port odpowiedzi) albo 'stop'.
void kalkulator(SendPort doMain) {
  final skrzynka = ReceivePort();
  doMain.send(skrzynka.sendPort); // krok 1 handshake

  skrzynka.listen((wiadomosc) {
    switch (wiadomosc) {
      case (int liczba, SendPort odpowiedz):
        odpowiedz.send(liczba * liczba);
      case 'stop':
        skrzynka.close(); // brak otwartych portów → isolate kończy się sam
    }
  });
}

class Kalkulator {
  final SendPort _doWorkera;
  Kalkulator._(this._doWorkera);

  static Future<Kalkulator> uruchom() async {
    final powitanie = ReceivePort();
    await Isolate.spawn(kalkulator, powitanie.sendPort);
    // `first` anuluje subskrypcję, a to zamyka ReceivePort.
    return Kalkulator._(await powitanie.first as SendPort);
  }

  Future<int> kwadrat(int x) async {
    final odpowiedz = ReceivePort();
    _doWorkera.send((x, odpowiedz.sendPort));
    return await odpowiedz.first as int;
  }

  void zatrzymaj() => _doWorkera.send('stop');
}

Future<void> main() async {
  final k = await Kalkulator.uruchom();
  print(await k.kwadrat(7));
  print(await Future.wait([k.kwadrat(2), k.kwadrat(3), k.kwadrat(4)]));
  k.zatrzymaj();
}
// Oczekiwane wyjście:
// 49
// [4, 9, 16]
```

Zwróć uwagę na rzutowania `as SendPort` i `as int`. Port nie ma parametru typu (`SendPort<int>` nie istnieje), więc kontrakt wiadomości trzymasz w głowie albo w rekordach i `switch` z wzorcami (moduł [7.1](../07-records-patterns/01-records-patterns.md)).

### Strumień wyników i znacznik końca

`SendPort` nie ma operacji zamknięcia, więc nadawca nie może zasygnalizować odbiorcy „to już wszystko”. Zamknąć może tylko właściciel `ReceivePort`, a nadawca nawet nie dowie się, że port zamknięto: wiadomości na zamknięty port po prostu giną. Koniec strumienia sygnalizuj więc własnym znacznikiem (tu `null`).

```dart
import 'dart:isolate';

void generator(SendPort wyjscie) {
  for (var i = 1; i <= 3; i++) {
    wyjscie.send('postęp ${i * 33}%');
  }
  wyjscie.send(null); // znacznik końca — odpowiednik close(ch)
}

Future<void> main() async {
  final port = ReceivePort();
  await Isolate.spawn(generator, port.sendPort);

  await for (final wiadomosc in port) {
    if (wiadomosc == null) break; // break anuluje subskrypcję i zamyka port
    print(wiadomosc);
  }

  // Wysłanie na zamknięty port nie rzuca wyjątku — wiadomość znika.
  port.sendPort.send('nikt tego nie odbierze');
  print('koniec');
}
// Oczekiwane wyjście:
// postęp 33%
// postęp 66%
// postęp 99%
// koniec
```

> **Pułapka:** `send` nigdy nie czeka na odbiorcę. Kolejka portu nie ma limitu, a milion wiadomości wysłanych do nieczytanego portu po prostu zajmie pamięć. Jeśli producent jest szybszy od konsumenta, musisz sam wprowadzić kontrolę przepływu, np. „wyślij następną partię dopiero po potwierdzeniu”. Port nie zatrzyma producenta sam, tak jak zrobiłaby to kolejka z ograniczonym buforem.

---

## 5. Błędy, zakończenie i zabijanie isolate'a

Nieobsłużony wyjątek w isolate'ie kończy **tylko ten isolate** (domyślnie `errorsAreFatal: true`). Proces i `main` działają dalej. Żeby się o tym dowiedzieć, przekaż do `Isolate.spawn` porty `onError` i `onExit`:

- `onError` dostaje listę `[opisBłędu, stosWywołań]`. Oba elementy to `String`, bo obiekt wyjątku nie przechodzi przez granicę isolate'a.
- `onExit` dostaje wiadomość (domyślnie `null`), gdy isolate się zakończy z dowolnego powodu.

```dart
import 'dart:isolate';

void kruchyWorker(int n) {
  if (n < 0) throw ArgumentError.value(n, 'n', 'musi być nieujemne');
  print('worker: przetworzono $n');
}

Future<void> main() async {
  final bledy = ReceivePort();
  final koniec = ReceivePort();

  await Isolate.spawn(
    kruchyWorker,
    -1,
    onError: bledy.sendPort,
    onExit: koniec.sendPort,
  );

  final [opis, _] = await bledy.first as List; // [String, String]
  print('błąd z workera: $opis');
  await koniec.first;
  print('worker zakończony, main działa dalej');
}
// Oczekiwane wyjście:
// błąd z workera: Invalid argument (n): musi być nieujemne: -1
// worker zakończony, main działa dalej
```

Starsze materiały pokazują zamiast tego `paused: true` + `addErrorListener` + `resume`. Parametry `onError`/`onExit` robią to samo, a rejestracja następuje, zanim worker wykona pierwszą instrukcję.

Do kończenia isolate'a z zewnątrz służy `isolate.kill(priority: Isolate.immediate)`. Przerywa on nawet nieskończoną pętlę bez `await`. Nie wykonają się wtedy żadne bloki `finally` w workerze, więc nie używaj tego do sprzątania zasobów, które worker trzyma (plików, połączeń).

```dart
import 'dart:isolate';

var obroty = 0;

void wiecznyWorker(SendPort gotowy) {
  gotowy.send('start');
  while (true) {
    obroty++; // pętla nigdy nie oddaje sterowania pętli zdarzeń
  }
}

Future<void> main() async {
  final gotowy = ReceivePort();
  final koniec = ReceivePort();
  final isolate = await Isolate.spawn(
    wiecznyWorker,
    gotowy.sendPort,
    onExit: koniec.sendPort,
  );
  print('worker: ${await gotowy.first}');
  isolate.kill(priority: Isolate.immediate);
  await koniec.first;
  print('worker zabity');
}
// Oczekiwane wyjście:
// worker: start
// worker zabity
```

### `Isolate.exit` — ostatnia wiadomość bez kopiowania

`Isolate.exit(port, wiadomosc)` wysyła wiadomość i natychmiast kończy bieżący isolate. Odbiorca jest w tej samej grupie, a nadawca znika, więc maszyna wirtualna nie musi kopiować grafu obiektów. Przepina go do odbiorcy. Przy 2 mln małych map (Dart 3.14, AOT) `send` trwał ok. 1,3 s, a `Isolate.exit` ok. 0,3 s. Tak właśnie `Isolate.run` zwraca wynik.

```dart
import 'dart:isolate';

void budujIndeks(SendPort wynik) {
  final indeks = {for (var i = 0; i < 100000; i++) 'klucz$i': i};
  Isolate.exit(wynik, indeks); // nic po tej linii się nie wykona
}

Future<void> main() async {
  final port = ReceivePort();
  await Isolate.spawn(budujIndeks, port.sendPort);
  final indeks = await port.first as Map<String, int>;
  print('wpisów: ${indeks.length}, klucz99999 → ${indeks['klucz99999']}');
}
// Oczekiwane wyjście:
// wpisów: 100000, klucz99999 → 99999
```

---

## 6. Wyścigi bez wątków

Brak współdzielonej pamięci eliminuje wyścigi o dane (data races). **Nie** eliminuje wyścigów logicznych (race conditions) w obrębie jednego isolate'a. Każdy `await` to miejsce, w którym może wykonać się inny kod. Wzorzec „odczytaj → `await` → zapisz na podstawie odczytu” gubi aktualizacje dokładnie tak, jak współbieżny kod wielowątkowy bez muteksu.

```dart
var saldo = 100;

Future<void> wyplacZle(int kwota) async {
  final odczyt = saldo; // odczyt...
  await Future<void>.delayed(Duration.zero); // ...np. zapytanie do serwera...
  if (odczyt >= kwota) saldo = odczyt - kwota; // ...zapis na podstawie starej wartości
}

Future<void> wyplacDobrze(int kwota) async {
  await Future<void>.delayed(Duration.zero); // najpierw cała asynchroniczna praca
  // Odczyt i zapis bez await pomiędzy — nikt nie wejdzie w środek.
  if (saldo >= kwota) saldo -= kwota;
}

Future<void> main() async {
  await Future.wait([wyplacZle(80), wyplacZle(80)]);
  print('źle: saldo=$saldo (wypłacono 160 ze 100)');

  saldo = 100;
  await Future.wait([wyplacDobrze(80), wyplacDobrze(80)]);
  print('dobrze: saldo=$saldo');
}
// Oczekiwane wyjście:
// źle: saldo=20 (wypłacono 160 ze 100)
// dobrze: saldo=20
```

W wersji „złej” obie wypłaty przeszły, a saldo pokazuje 20 zamiast odmowy drugiej wypłaty. W wersji „dobrej” druga wypłata została odrzucona. Zasada: **kod synchroniczny między dwoma `await` jest atomowy**. Gdy sekcja krytyczna sama musi zawierać `await` (np. odczyt i zapis do pliku), potrzebujesz asynchronicznej blokady. Daje ją np. `package:synchronized` (klasa `Lock`) albo własna kolejka `Future`.

---

## 7. Koszty i decyzja: isolate czy `async`

Liczby orientacyjne (Dart 3.14, MacBook z procesorem ARM):

- utworzenie isolate'a w istniejącej grupie: kilkadziesiąt mikrosekund (`Isolate.run` z pustą funkcją ok. 40–70 µs),
- bazowy narzut pamięci: rzędu 30 KB (wg dokumentacji `Isolate.spawn`),
- kopiowanie wiadomości: liniowe względem rozmiaru grafu obiektów. Megabajty bajtów to milisekundy, miliony małych obiektów to sekundy.

```dart
import 'dart:isolate';

Future<void> main() async {
  for (var i = 0; i < 20; i++) {
    await Isolate.run(() => 0); // rozgrzewka
  }
  const proby = 200;
  final zegar = Stopwatch()..start();
  for (var i = 0; i < proby; i++) {
    await Isolate.run(() => i);
  }
  print('Isolate.run: ${zegar.elapsedMicroseconds ~/ proby} µs na wywołanie');
}
// Przykładowe wyjście (zależy od maszyny i trybu JIT/AOT):
// Isolate.run: 55 µs na wywołanie
```

Isolate jest więc dużo tańszy od procesu, ale wyraźnie droższy od zwykłego wywołania funkcji asynchronicznej. Z tego wynikają reguły:

- **I/O (pliki, sieć, baza danych) → `async`/`await` w jednym isolate'ie.** Czekanie nie zużywa CPU, a pętla zdarzeń obsługuje w tym czasie inne zadania. Isolate na I/O to sam narzut. Wyjątek: musisz wywołać API blokujące (`readAsStringSync`, blokującą funkcję C przez `dart:ffi`). Wtedy isolate chroni pętlę zdarzeń.
- **Pojedyncze ciężkie obliczenie → `Isolate.run`.** Opłaca się, gdy obliczenie trwa wyraźnie dłużej niż kopiowanie danych wejściowych.
- **Wiele niezależnych obliczeń → kilka `Isolate.run` + `Future.wait`,** z pracą podzieloną na tyle części, ile jest rdzeni. Nie twórz isolate'a na każdy element.
- **Strumień zadań → długożyjący worker** albo pula workerów (ćwiczenie 4).

Na web (Flutter Web, `dart compile js`/`wasm`) isolate'ów nie ma. `Isolate.run` i `Isolate.spawn` nie zadziałają, a równoległość zapewniają tam web workery przeglądarki. Nie ma tam też `dart:io` (moduł [10.4](../10-standard-library/04-dart-io.md)).

> **We Flutterze:** jeśli przewijana lista „zacina się” przy parsowaniu danych albo przetwarzaniu obrazu, to sygnał, że praca CPU blokuje isolate UI. Przenieś ją do `Isolate.run`/`compute`. Na zapytania HTTP i odczyt plików isolate nie jest potrzebny.

Dart nie ma w stabilnym API współdzielonej pamięci ani muteksów między isolate'ami. Eksperymenty za flagami (`--experimental-shared-data`, biblioteka `dart:concurrent`) nie są przeznaczone do kodu produkcyjnego i nie opieraj się na nich.

---

## Podsumowanie

1. W jednym isolate'ie twój kod wykonuje się sekwencyjnie. `async` nie tworzy wątku, a ciężka pętla blokuje wszystko, łącznie z timerami.
2. `Isolate.run` to podstawowe narzędzie do pracy CPU. Fan-out/fan-in to `Future.wait` na kilku `Isolate.run`.
3. Wiadomości i przechwycone zmienne są **kopiowane**, zmienne globalne są osobne w każdym isolate'ie. Wynik wraca tylko przez wartość zwracaną lub port. W zamian nie ma wyścigów o dane i nie potrzeba muteksów.
4. Domknięcie może przechwycić więcej, niż się wydaje (np. `ReceivePort` albo `this`). Do isolate'a przekazuj dane przez wąską funkcję.
5. Porty są nietypowane, nie blokują nadawcy i nie mają limitu. Nadawca nie może ich zamknąć, a wiadomości na zamknięty port giną. Koniec strumienia oznaczaj znacznikiem.
6. Błąd kończy tylko isolate. Obserwuj go przez `onError`/`onExit`. `kill(priority: Isolate.immediate)` przerywa nawet pętlę bez `await`, a `Isolate.exit` oddaje wynik bez kopiowania.
7. Wyścigi logiczne między `await` istnieją nadal. Kod synchroniczny między dwoma `await` jest atomowy.
8. Isolate kosztuje kilkadziesiąt µs i kilkadziesiąt KB. Używaj go do pracy CPU, nie do I/O. Na webie isolate'ów nie ma.

---

## Ćwiczenia

### Ćwiczenie 1: Co zobaczy main? (Przewidź wynik)

```dart
import 'dart:isolate';

var licznik = 0;
final dziennik = <String>[];

Future<void> main() async {
  final wynik = await Isolate.run(() {
    licznik += 10;
    dziennik.add('z isolate\'a');
    return licznik;
  });
  print('wynik=$wynik licznik=$licznik dziennik=$dziennik');
}
```

<details><summary>Odpowiedź</summary>

```
wynik=10 licznik=0 dziennik=[]
```

Domknięcie nie przechwytuje zmiennych globalnych, tylko się do nich odwołuje. W nowym isolate'ie `licznik` i `dziennik` to **jego własne** zmienne globalne, zainicjalizowane od nowa (0 i pusta lista). Worker zwiększył swój licznik do 10 i zwrócił tę wartość. Zmienne w `main` pozostały nietknięte.

</details>

### Ćwiczenie 2: Wyniki „zginęły” (Znajdź błąd)

Programista przeniósł z kodu wielowątkowego wzorzec „wątki dopisują wyniki do wspólnej listy”:

```dart
import 'dart:isolate';

Future<void> main() async {
  final wyniki = <int>[];
  await Future.wait([
    for (var i = 1; i <= 4; i++) Isolate.run(() => wyniki.add(i * i)),
  ]);
  print(wyniki); // oczekiwał [1, 4, 9, 16] w dowolnej kolejności
}
```

Co wypisze program i jak go poprawić?

<details><summary>Odpowiedź</summary>

Wypisze `[]`. Każdy isolate dostaje **kopię** listy `wyniki` i dopisuje do kopii. Oryginał w `main` się nie zmienia, a muteks niczego by tu nie naprawił. Poprawka: wynik zwracaj z funkcji i zbieraj przez `Future.wait`, który zachowuje kolejność.

```dart
import 'dart:isolate';

Future<void> main() async {
  final wyniki = await Future.wait([
    for (var i = 1; i <= 4; i++) Isolate.run(() => i * i),
  ]);
  print(wyniki);
}
// Oczekiwane wyjście:
// [1, 4, 9, 16]
```

</details>

### Ćwiczenie 3: Fan-out/fan-in (Przepisz idiomatycznie)

Poniższy kod działa, ale jest napisany w stylu „licznik zadań + wspólny akumulator”: ręczne `Isolate.spawn`, jeden port na wszystkie wyniki, zliczanie oczekujących wiadomości, rzutowanie `as int` i ręczne zamykanie portu.

```dart
import 'dart:isolate';

void policzCzesc((List<int>, SendPort) zadanie) {
  final (czesc, port) = zadanie;
  var s = 0;
  for (var i = 0; i < czesc.length; i++) {
    s += czesc[i] * czesc[i];
  }
  port.send(s);
}

Future<int> sumaKwadratowRownolegle(List<int> dane, int n) async {
  final port = ReceivePort();
  final rozmiar = (dane.length + n - 1) ~/ n;
  var oczekujace = 0;
  for (var start = 0; start < dane.length; start += rozmiar) {
    final koniec = start + rozmiar < dane.length ? start + rozmiar : dane.length;
    await Isolate.spawn(policzCzesc, (dane.sublist(start, koniec), port.sendPort));
    oczekujace++;
  }
  var suma = 0;
  await for (final wiadomosc in port) {
    suma += wiadomosc as int;
    oczekujace--;
    if (oczekujace == 0) break;
  }
  port.close();
  return suma;
}

Future<void> main() async {
  final dane = List.generate(1000, (i) => i + 1);
  print(await sumaKwadratowRownolegle(dane, 4));
  print(await sumaKwadratowRownolegle([1, 2, 3], 8));
}
// Oczekiwane wyjście:
// 333833500
// 14
```

Przepisz `sumaKwadratowRownolegle` idiomatycznie: bez portów, bez licznika oczekujących i bez mutowalnej zmiennej `suma`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:isolate';

int sumaKwadratow(List<int> czesc) =>
    czesc.fold(0, (suma, x) => suma + x * x);

Future<int> sumaKwadratowRownolegle(List<int> dane, int n) async {
  final rozmiar = (dane.length + n - 1) ~/ n;
  final czesci = await Future.wait([
    for (var start = 0; start < dane.length; start += rozmiar)
      // sublist kopiuje fragment; do isolate'a i tak trafi kopia.
      Isolate.run(
        () => sumaKwadratow(
          dane.sublist(start, (start + rozmiar).clamp(0, dane.length)),
        ),
      ),
  ]);
  return czesci.fold<int>(0, (a, b) => a + b); // „fan-in” bez muteksu
}

Future<void> main() async {
  final dane = List.generate(1000, (i) => i + 1);
  print(await sumaKwadratowRownolegle(dane, 4));
  print(await sumaKwadratowRownolegle([1, 2, 3], 8));
}
// Oczekiwane wyjście:
// 333833500
// 14
```

Każdy `Isolate.run` dostaje kopię całego `dane`, bo domknięcie przechwytuje listę, a nie fragment. Przy dużych danych lepiej najpierw wyciąć fragment, a dopiero potem wysłać go przez wąską funkcję: `Future<int> licz(List<int> f) => Isolate.run(() => sumaKwadratow(f));`.

</details>

### Ćwiczenie 4: Pula workerów (Zadanie)

Zaimplementuj klasę `PulaWorkerow` z:

- `static Future<PulaWorkerow> utworz(int rozmiar)` — uruchamia `rozmiar` długożyjących isolate'ów przez `Isolate.spawn` (z handshake'iem),
- `Future<int> policz(int x)` — wysyła żądanie (rekord `(x, portOdpowiedzi)`) do kolejnego workera (round-robin) i zwraca `x * x * x`,
- `Future<void> zamknij()` — wysyła każdemu workerowi `'stop'` i **czeka**, aż wszystkie się zakończą (użyj `onExit`).

| Wywołanie | Wynik |
|-----------|-------|
| `policz(3)` | `27` |
| `Future.wait([policz(2), policz(5)])` | `[8, 125]` |

Wskazówki: worker po `'stop'` zamyka swój `ReceivePort` i kończy się sam. Do czekania na wszystkie zakończenia przyda się `Future.wait` na `first` z portów `onExit`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:isolate';

void workerSzescianow(SendPort doPuli) {
  final skrzynka = ReceivePort();
  doPuli.send(skrzynka.sendPort);
  skrzynka.listen((wiadomosc) {
    switch (wiadomosc) {
      case (int x, SendPort odpowiedz):
        odpowiedz.send(x * x * x);
      case 'stop':
        skrzynka.close();
    }
  });
}

class PulaWorkerow {
  final List<SendPort> _workery;
  final List<Future<Object?>> _zakonczenia;
  var _nastepny = 0;

  PulaWorkerow._(this._workery, this._zakonczenia);

  static Future<PulaWorkerow> utworz(int rozmiar) async {
    final workery = <SendPort>[];
    final zakonczenia = <Future<Object?>>[];
    for (var i = 0; i < rozmiar; i++) {
      final powitanie = ReceivePort();
      final wyjscie = ReceivePort();
      await Isolate.spawn(
        workerSzescianow,
        powitanie.sendPort,
        onExit: wyjscie.sendPort,
      );
      workery.add(await powitanie.first as SendPort);
      zakonczenia.add(wyjscie.first);
    }
    return PulaWorkerow._(workery, zakonczenia);
  }

  Future<int> policz(int x) async {
    final worker = _workery[_nastepny];
    _nastepny = (_nastepny + 1) % _workery.length;
    final odpowiedz = ReceivePort();
    worker.send((x, odpowiedz.sendPort));
    return await odpowiedz.first as int;
  }

  Future<void> zamknij() async {
    for (final w in _workery) {
      w.send('stop');
    }
    await Future.wait(_zakonczenia);
  }
}

Future<void> main() async {
  final pula = await PulaWorkerow.utworz(3);
  print(await pula.policz(3));
  print(await Future.wait([pula.policz(2), pula.policz(5)]));
  print(await Future.wait([for (var i = 1; i <= 6; i++) pula.policz(i)]));
  await pula.zamknij();
  print('pula zamknięta');
}
// Oczekiwane wyjście:
// 27
// [8, 125]
// [1, 8, 27, 64, 125, 216]
// pula zamknięta
```

</details>

---

**Następny moduł:** [Biblioteki, pakiety i widoczność](../09-libraries/01-libraries-packages.md)
