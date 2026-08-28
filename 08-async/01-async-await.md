---
id: "8.1"
title: "Event loop, Future i async/await"
difficulty: "advanced"
section: "08-async"
prerequisites:
  - "Domknięcia i funkcje wyższego rzędu"
  - "Wyjątki i obsługa błędów"
  - "Rekordy i dopasowywanie wzorców"
---

# 8.1 Event loop, Future i async/await

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Domknięcia i funkcje wyższego rzędu](../03-functions/03-closures-hof.md), [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md), [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md)
- **Cele nauki:**
  1. Zbudować poprawny model mentalny: jeden wątek na isolate, pętla zdarzeń, przełączanie tylko w `await`
  2. Wiedzieć, kiedy wykonuje się ciało funkcji `async` i kiedy kontynuacja po `await`
  3. Uruchamiać kilka operacji jednocześnie (`Future.wait`, `.wait` na rekordach) i rozumieć, co się dzieje przy błędzie
  4. Radzić sobie z brakiem anulowania: limity czasu, `Future.any`, anulowanie kooperacyjne
  5. Mostkować API oparte na callbackach przez `Completer`

---

## W pigułce

Najpierw model mentalny — większość błędów w asynchronicznym Darcie bierze się z założenia, że `async` uruchamia coś w osobnym wątku. **Nie uruchamia.**

- **Jeden wątek na isolate.** Cały twój kod (w obrębie jednego isolate'u) wykonuje się na jednym wątku. Nie ma wywłaszczania, nie ma wyścigów danych na zmiennych — i nie ma muteksów. Uwaga: wyścigi *logiczne* nadal są możliwe, bo między dwoma `await` może wykonać się inny kod (np. dwie „równoczesne” wypłaty z tego samego konta) — przykład w [8.4, sekcja 6](04-isolates.md#6-wyścigi-bez-wątków).
- **Przełączanie tylko w `await`.** Kod między dwoma `await` wykonuje się w całości, bez przerwy. Inne zadania dostają procesor dopiero, gdy bieżące zadanie dojdzie do `await` (albo się skończy). To wielozadaniowość kooperacyjna (cooperative multitasking), nie wywłaszczająca jak przy wątkach systemowych.
- **Wywołanie funkcji `async` od razu wykonuje jej ciało — synchronicznie, aż do pierwszego `await`.** Nic nie startuje „w tle”: funkcja w pewnym momencie oddaje sterowanie i zwraca `Future`.
- **Obliczenia CPU blokują wszystko.** Pętla licząca przez sekundę zatrzymuje wszystkie timery, I/O i (we Flutterze) rysowanie. Na prawdziwą równoległość potrzebujesz isolate'u — moduł [8.4](04-isolates.md).
- **Proces żyje, dopóki jest zaplanowana praca.** Powrót z `main` nie kończy programu, jeśli czekają timery lub I/O.
- **Nieobsłużony błąd asynchroniczny kończy cały proces** (kod wyjścia 255) — nawet jeśli powstał w Future, na który nikt nie czekał.
- **Nie ma mechanizmu anulowania Future.** `Future.wait` przy błędzie nie przerywa pozostałych zadań, `Future.any` nie zatrzymuje przegranych, a `timeout` tylko przestaje czekać.

| Potrzeba | W Dart | Na co uważać |
|----------|--------|--------------|
| „odpal i zapomnij” | `unawaited(f())` | ciało `f` rusza synchronicznie, na tym samym wątku |
| jeden wynik w przyszłości | `Future<T>` + `await` | Future może mieć wielu odbiorców; każdy dostaje tę samą wartość |
| poczekaj na kilka operacji | `Future.wait` / `(a, b).wait` | błąd **nie** anuluje pozostałych zadań |
| pierwszy z kilku wyników | `Future.any` | przegrani dalej się wykonują |
| uśpienie | `await Future.pause(d)` | nie blokuje pętli zdarzeń |
| limit czasu | `future.timeout(d)` | **nie zatrzymuje** operacji, tylko przestaje na nią czekać |
| anulowanie | brak — trzeba je zaprojektować samemu | flaga, `CancelableOperation`, subskrypcja strumienia |

---

## Pętla zdarzeń

Isolate ma **pętlę zdarzeń** (event loop) i dwie kolejki:

- **kolejkę zdarzeń** (event queue): timery, gotowe operacje I/O, wiadomości z innych isolate'ów, zadania z `Future(...)`;
- **kolejkę mikrozadań** (microtask queue): drobne „dokończenia” — `scheduleMicrotask`, `Future.microtask`, wywołania zwrotne na już zakończonych `Future`.

Algorytm jest prosty: wykonaj kod synchroniczny `main`; potem w kółko: **opróżnij całą kolejkę mikrozadań**, weź **jedno** zdarzenie, wykonaj je do końca. Jeśli pisałeś kiedyś pętlę opartą na `epoll` czy podobnym mechanizmie, rozpoznasz schemat — z tą różnicą, że pętlę pisze za ciebie środowisko uruchomieniowe.

```dart
import 'dart:async';

void main() {
  print('1 sync: start');
  Future(() => print('4 zdarzenie A'));
  Future(() {
    print('6 zdarzenie B');
    scheduleMicrotask(() => print('7 mikrozadanie z B — przed zdarzeniem C'));
  });
  Future(() => print('8 zdarzenie C'));
  scheduleMicrotask(() => print('3 mikrozadanie'));
  Future.microtask(() => print('3b mikrozadanie (Future.microtask)'));
  Timer.run(() => print('5? nie — timery to też zdarzenia, w kolejności'));
  print('2 sync: koniec main');
}
// Oczekiwane wyjście:
// 1 sync: start
// 2 sync: koniec main
// 3 mikrozadanie
// 3b mikrozadanie (Future.microtask)
// 4 zdarzenie A
// 6 zdarzenie B
// 7 mikrozadanie z B — przed zdarzeniem C
// 8 zdarzenie C
// 5? nie — timery to też zdarzenia, w kolejności
```

Kod synchroniczny idzie pierwszy, potem wszystkie mikrozadania, potem zdarzenia po kolei — a mikrozadanie zaplanowane w zdarzeniu B wykonuje się przed C. `Timer.run` dodany później ląduje za zdarzeniami dodanymi wcześniej.

W praktyce rzadko wołasz `scheduleMicrotask` ręcznie. Ważne jest coś innego: **dopóki twój kod się wykonuje, żadne zdarzenie nie zostanie obsłużone**.

---

## Future i funkcje `async`

`Future<T>` to obietnica wyniku typu `T` (albo błędu), który pojawi się później. Najczęściej dostajesz go z funkcji `async`:

```dart
Future<int> podwoj(int x) async {
  await Future.pause(const Duration(milliseconds: 10)); // „sleep” bez blokowania
  return x * 2; // zwracasz int, kompilator opakowuje go w Future<int>
}

Future<void> main() async {
  final wynik = await podwoj(21); // await rozpakowuje Future<int> do int
  print(wynik);
}
// Oczekiwane wyjście:
// 42
```

Inne sposoby utworzenia `Future`:

| Konstrukcja | Co robi |
|-------------|---------|
| `Future.value(x)` | Future, który skończy się wartością `x` (w mikrozadaniu) |
| `Future.syncValue(x)` | już zakończony Future (Dart 3.10, szybszy; podpowiada go lint `future_sync_value`) |
| `Future.error(e)` | Future zakończony błędem |
| `Future.delayed(d, () => x)` | po czasie `d` wylicza `x` |
| `Future.pause(d)` | po czasie `d` kończy się bez wartości, nigdy błędem (Dart 3.13) — „sleep”, który nie blokuje |
| `Future(() => x)` | wylicza `x` w osobnym zdarzeniu |
| `Completer<T>()` | Future kończony ręcznie (sekcja niżej) |

### Kiedy wykonuje się ciało funkcji `async`

To najważniejszy szczegół tego modułu. Prześledź kolejność:

```dart
Future<String> pobierz(String nazwa) async {
  print('  $nazwa: ciało rusza od razu, synchronicznie');
  await Future.pause(const Duration(milliseconds: 10));
  print('  $nazwa: kontynuacja po await');
  return 'dane $nazwa';
}

Future<void> main() async {
  print('main: przed wywołaniem');
  final f = pobierz('A'); // nic nie startuje „w tle” — to zwykłe wywołanie
  print('main: po wywołaniu, mam Future');
  print('main: ${await f}');
}
// Oczekiwane wyjście:
// main: przed wywołaniem
//   A: ciało rusza od razu, synchronicznie
// main: po wywołaniu, mam Future
//   A: kontynuacja po await
// main: dane A
```

Wywołanie `pobierz('A')` wykonało ciało aż do pierwszego `await`, tam funkcja się „zawiesiła” i zwróciła niezakończony `Future`. Gdy minęło 10 ms, timer zakończył `Future.pause`, a kontynuacja (reszta funkcji) wykonała się **od razu w tym samym zdarzeniu**. Precyzyjnie: kontynuacja po `await` na Future, który dopiero się skończy, rusza w zadaniu, które go kończy; gdy `await`ujesz Future już zakończony (albo zwykłą wartość), kontynuacja trafia do kolejki mikrozadań. W obu przypadkach wykona się przed kolejnym zdarzeniem.

`await` wewnątrz `try` zamienia błąd `Future` w zwykły wyjątek — dokładnie jak w [4.1](../04-errors/01-exceptions.md). Szczegóły błędów asynchronicznych: [8.3](03-async-errors.md).

### CPU blokuje wszystko

Funkcja oznaczona `async` bez `await` w środku jest po prostu zwykłą, synchroniczną funkcją, która zwraca `Future`. Długie obliczenie nie oddaje sterowania:

```dart
import 'dart:async';

Future<int> sumaAsync(int n) async {
  var suma = 0;
  for (var i = 0; i < n; i++) {
    suma += i; // żadnego await — pętla zdarzeń stoi
  }
  return suma;
}

Future<void> main() async {
  Timer(Duration.zero, () => print('timer: chciałem być pierwszy'));
  print('suma: ${await sumaAsync(100000000)}');
}
// Oczekiwane wyjście:
// suma: 4999999950000000
// timer: chciałem być pierwszy
```

Timer z zerowym opóźnieniem musiał czekać, aż skończy się cała pętla, choć ta „była asynchroniczna”. Nic jej nie wywłaszczy — sterowanie wraca do pętli zdarzeń dopiero w `await` albo po powrocie z funkcji. Ciężkie obliczenia przenosi się do osobnego isolate'u (`Isolate.run`, moduł [8.4](04-isolates.md)).

> **We Flutterze:** cały kod UI działa w jednym isolate'cie, a ekran trzeba odświeżyć co ok. 16 ms (60 FPS). Każde obliczenie dłuższe niż kilka milisekund w callbacku przycisku czy w `build` oznacza zacięcie (jank). `async`/`await` tego nie rozwiązuje — pomaga tylko przy czekaniu na I/O. Parsowanie dużego JSON-a czy przetwarzanie obrazu przenieś do isolate'u.

---

## Czas życia programu i zapomniany `await`

W wielu środowiskach program kończy się z chwilą powrotu z `main`, a działające w tle zadania giną razem z nim. W Darcie proces kończy się dopiero, gdy **nie ma już żadnej zaplanowanej pracy**: timerów, operacji I/O, otwartych portów.

```dart
Future<void> zapisz(String dane) async {
  await Future.pause(const Duration(milliseconds: 20));
  print('  [zapisano: $dane]');
}

void main() {
  print('start');
  zapisz('plik.txt'); // brak await — main nie czeka
  print('koniec main');
}
// Oczekiwane wyjście:
// start
// koniec main
//   [zapisano: plik.txt]
```

Zapis i tak się wykonał, choć `main` skończył się wcześniej. Zapomniany `await` nie gubi więc pracy, tylko psuje kolejność i — co gorsze — sprawia, że błąd z takiego `Future` nie trafi do żadnego `try`/`catch`, tylko zakończy proces (moduł [8.3](03-async-errors.md)).

Analizator potrafi wychwycić ten błąd. Dopisz do `analysis_options.yaml` (nie są w zestawie `recommended`):

```yaml
linter:
  rules:
    - unawaited_futures   # Future zwrócony w funkcji async, a nie await-owany
    - discarded_futures   # Future wywołany w funkcji, która nie jest async
```

Gdy naprawdę chcesz „odpalić i zapomnieć”, powiedz to jawnie: `unawaited(zapisz(...))` z `dart:async`. Jeśli dodatkowo nie obchodzi cię błąd, użyj `zapisz(...).ignore()` — wtedy ewentualny błąd nie zakończy procesu.

---

## Kilka operacji naraz

### Future startuje w chwili wywołania

Skoro wywołanie funkcji `async` od razu uruchamia jej ciało, to „równoległość” uzyskujesz przez **wywołanie kilku funkcji przed pierwszym `await`**. Nie robi tego żadna specjalna funkcja — `Future.wait` tylko czeka na już działające operacje.

```dart
Future<String> pobierz(String co, int ms) async {
  print('start $co');
  await Future.pause(Duration(milliseconds: ms));
  print('koniec $co');
  return co;
}

Future<void> main() async {
  print('--- sekwencyjnie: await zaraz po wywołaniu');
  final a = await pobierz('A', 30);
  final b = await pobierz('B', 10);
  print('$a $b');

  print('--- jednocześnie: najpierw wywołania, potem await');
  final fa = pobierz('A', 30);
  final fb = pobierz('B', 10);
  print('${await fa} ${await fb}');
}
// Oczekiwane wyjście:
// --- sekwencyjnie: await zaraz po wywołaniu
// start A
// koniec A
// start B
// koniec B
// A B
// --- jednocześnie: najpierw wywołania, potem await
// start A
// start B
// koniec B
// koniec A
// A B
```

W drugim wariancie oba oczekiwania nakładają się w czasie (ok. 30 ms zamiast 40 ms). To **współbieżność** (concurrency), a nie równoległość (parallelism): czekanie na timery czy sieć się nakłada, ale obliczenia nadal wykonuje jeden wątek. Trzy obliczenia CPU „uruchomione naraz” potrwają tyle, co trzy po kolei.

> **Pułapka:** wzorzec „najpierw wywołaj wszystko, potem `await` po kolei” ma groźną wadę przy błędach. Jeśli `fb` zakończy się błędem, zanim zaczniesz na niego czekać (bo wciąż czekasz na `fa`), błąd nie ma jeszcze żadnego odbiorcy i **kończy proces** — `try` wokół późniejszego `await fb` nic nie pomoże. Future nie przechowuje błędu „na później” dla kogoś, kto dopiero zacznie czekać. Dlatego do grupy operacji używaj `Future.wait` albo `.wait` (niżej), które od razu nasłuchują na wszystkie Future.

```dart nocheck
// Plik: bin/pulapka.dart — program celowo kończy się błędem
Future<int> wolne() async {
  await Future.pause(const Duration(milliseconds: 100));
  return 1;
}

Future<int> szybkiBlad() async {
  await Future.pause(const Duration(milliseconds: 10));
  throw StateError('boom');
}

Future<void> main() async {
  final a = wolne();
  final b = szybkiBlad();
  try {
    print(await a);
    print(await b);
  } on StateError catch (e) {
    print('złapano: $e'); // nigdy się nie wykona
  }
}
// Przykładowe wyjście (kod wyjścia 255):
// Unhandled exception:
// Bad state: boom
// #0      szybkiBlad (file:///.../bin/pulapka.dart:9:3)
// <asynchronous suspension>
```

### `Future.wait` i `.wait` na rekordach

`Future.wait(lista)` czeka na wszystkie Future z listy (tego samego typu) i zwraca listę wyników w kolejności wejścia. Dla wyników różnych typów wygodniejszy jest `.wait` na rekordzie (Dart 3.0) — dostajesz rekord z poprawnymi typami:

```dart
Future<String> uzytkownik(int id) async {
  await Future.pause(const Duration(milliseconds: 20));
  return 'Ala#$id';
}

Future<List<int>> zamowienia(int id) async {
  await Future.pause(const Duration(milliseconds: 10));
  return [101, 102];
}

Future<void> main() async {
  final liczby = await Future.wait([
    for (final ms in [30, 10, 20]) Future.delayed(Duration(milliseconds: ms), () => ms),
  ]);
  print(liczby); // kolejność wejścia, nie kolejność kończenia

  final (kto, co) = await (uzytkownik(7), zamowienia(7)).wait;
  print('$kto: $co');
}
// Oczekiwane wyjście:
// [30, 10, 20]
// Ala#7: [101, 102]
```

### Co się dzieje przy błędzie

Tu łatwo o błędne założenie, że pierwszy błąd przerywa całą grupę:

- **Nic nie jest anulowane.** Pozostałe operacje wykonują się do końca — Future nie da się przerwać.
- `Future.wait` domyślnie (`eagerError: false`) **czeka na wszystkie** operacje i dopiero wtedy kończy się **pierwszym** błędem; kolejne błędy i wszystkie poprawne wyniki przepadają.
- `eagerError: true` zgłasza pierwszy błąd od razu — ale pozostałe operacje i tak trwają w tle.
- `.wait` (na rekordach i `Iterable<Future>`) przy błędzie rzuca `ParallelWaitError`, w którym masz **wszystkie** wartości (`values`, z `null` w miejscu błędów) i **wszystkie** błędy (`errors`).

```dart
import 'dart:async';

Future<int> zadanie(int id, int ms, {bool zawiedz = false}) async {
  await Future.pause(Duration(milliseconds: ms));
  if (zawiedz) throw StateError('zadanie $id padło');
  print('  zadanie $id skończone');
  return id;
}

Future<void> main() async {
  print('Future.wait:');
  try {
    await Future.wait([
      zadanie(1, 10),
      zadanie(2, 20, zawiedz: true),
      zadanie(3, 40),
    ]);
  } on StateError catch (e) {
    print('  błąd dopiero po wszystkich: $e');
  }

  print('.wait na Iterable:');
  try {
    await [zadanie(4, 10), zadanie(5, 20, zawiedz: true)].wait;
  } on ParallelWaitError<List<int?>, List<AsyncError?>> catch (e) {
    print('  wartości: ${e.values}');
    print('  błędy: ${e.errors.nonNulls.map((b) => b.error).toList()}');
  }
}
// Oczekiwane wyjście:
// Future.wait:
//   zadanie 1 skończone
//   zadanie 3 skończone
//   błąd dopiero po wszystkich: Bad state: zadanie 2 padło
// .wait na Iterable:
//   zadanie 4 skończone
//   wartości: [4, null]
//   błędy: [Bad state: zadanie 5 padło]
```

Zadanie 3 wykonało się do końca, mimo że zadanie 2 dawno padło — nie dostało żadnego sygnału, że jego wynik nie jest już potrzebny. Klasy `ParallelWaitError` i `AsyncError` pochodzą z `dart:async`. Typ `ParallelWaitError` dla rekordu ma postać `ParallelWaitError<(T1?, T2?), (AsyncError?, AsyncError?)>`.

### `Future.any` — pierwszy wynik wygrywa

`Future.any(lista)` kończy się wynikiem (albo błędem) **pierwszego** zakończonego Future. Przegrane operacje nie są anulowane — po prostu nikt już nie czeka na ich wyniki.

```dart
Future<String> serwer(String nazwa, int ms) async {
  await Future.pause(Duration(milliseconds: ms));
  return nazwa;
}

Future<void> main() async {
  final najszybszy = await Future.any([
    serwer('eu', 30),
    serwer('us', 10),
    serwer('asia', 50),
  ]);
  print('odpowiedział pierwszy: $najszybszy');
}
// Oczekiwane wyjście:
// odpowiedział pierwszy: us
```

Dart nie ma konstrukcji, która w pętli czekałaby na pierwsze zdarzenie z kilku źródeł naraz — o łączeniu strumieni mowa w [8.2](02-streams.md).

---

## Limity czasu i (brak) anulowania

`future.timeout(d)` zwraca nowy Future, który po czasie `d` kończy się błędem `TimeoutException` albo — jeśli podasz `onTimeout` — wartością zastępczą. **Oryginalna operacja trwa dalej.** Nie ma żadnego sygnału, przez który wywoływana funkcja dowiedziałaby się, że ma przestać.

```dart
import 'dart:async';

Future<String> zapytanie(int ms) async {
  await Future.pause(Duration(milliseconds: ms));
  print('  zapytanie($ms ms) i tak się skończyło');
  return 'odpowiedź';
}

Future<void> main() async {
  final wynik = await zapytanie(300).timeout(
    const Duration(milliseconds: 20),
    onTimeout: () => 'timeout',
  );
  print(wynik);

  try {
    await zapytanie(100).timeout(const Duration(milliseconds: 10));
  } on TimeoutException catch (e) {
    print('wyjątek: ${e.message} po ${e.duration?.inMilliseconds} ms');
  }
}
// Oczekiwane wyjście:
// timeout
// wyjątek: Future not completed po 10 ms
//   zapytanie(100 ms) i tak się skończyło
//   zapytanie(300 ms) i tak się skończyło
```

Jeśli operacja ma się naprawdę zatrzymać, musi sama sprawdzać sygnał anulowania (anulowanie kooperacyjne). Najprostszy sygnał to obiekt z flagą przekazany jako argument (klasy znasz z modułu 5.1):

```dart
class Anulowanie {
  bool _anulowane = false;
  bool get anulowane => _anulowane;
  void anuluj() => _anulowane = true;
}

Future<int> przetworzWszystko(List<int> dane, Anulowanie token) async {
  var przetworzone = 0;
  for (final _ in dane) {
    if (token.anulowane) break; // operacja sama sprawdza, czy ma przerwać
    await Future.pause(const Duration(milliseconds: 10));
    przetworzone++;
  }
  return przetworzone;
}

Future<void> main() async {
  final token = Anulowanie();
  final praca = przetworzWszystko(List.filled(100, 0), token);
  await Future.pause(const Duration(milliseconds: 35));
  token.anuluj();
  final ile = await praca;
  print('przerwano po ${ile < 100 ? 'części' : 'całości'} pracy');
}
// Oczekiwane wyjście:
// przerwano po części pracy
```

Pakiet `async` z pub.dev ma gotowe `CancelableOperation`, a strumienie mają wbudowane anulowanie subskrypcji ([8.2](02-streams.md)).

---

## `then`, `catchError`, `whenComplete`

Przed `async`/`await` Future obsługiwało się łańcuchem wywołań zwrotnych. Spotkasz go w starszym kodzie i bibliotekach:

```dart
Future<void> main() async {
  await Future.value(5)
      .then((v) => v * 2) // wynik przechodzi do kolejnego ogniwa
      .then((v) => throw FormatException('zła wartość $v'))
      .then((_) => print('nie wykona się'))
      .catchError((Object e) => print('błąd: $e'))
      .whenComplete(() => print('zawsze — jak finally'));
}
// Oczekiwane wyjście:
// błąd: FormatException: zła wartość 10
// zawsze — jak finally
```

W nowym kodzie pisz `async`/`await` z `try`/`catch`/`finally` — czyta się jak kod synchroniczny i nie ma pułapek typowania `catchError` (opisanych w [8.3](03-async-errors.md)). Nie zastępuj też pętli `for` + `await` przez `Future.forEach` — zwykła pętla jest czytelniejsza.

---

## `Completer` — Future kończony ręcznie

Czasem dostajesz API oparte na callbackach i chcesz z niego zrobić `Future`. `Completer<T>` to „strona zapisująca”: `completer.future` oddajesz wywołującemu, a `complete(wartość)` lub `completeError(błąd)` wołasz w callbacku. Completer można zakończyć tylko raz — drugie `complete` rzuca `StateError` — a na `future` może czekać wiele miejsc naraz.

```dart
import 'dart:async';

// Stare API: wynik przez callbacki, nie zwraca Future
void pobierzStaraMetoda(
  String zasob, {
  required void Function(String) gotowe,
  required void Function(Object) blad,
}) {
  Timer(const Duration(milliseconds: 10), () {
    if (zasob.isEmpty) {
      blad(const FormatException('pusty zasób'));
    } else {
      gotowe('dane: $zasob');
    }
  });
}

Future<String> pobierz(String zasob) {
  final completer = Completer<String>();
  pobierzStaraMetoda(
    zasob,
    gotowe: completer.complete,
    blad: completer.completeError,
  );
  return completer.future;
}

Future<void> main() async {
  print(await pobierz('profil'));
  try {
    await pobierz('');
  } on FormatException catch (e) {
    print('błąd: ${e.message}');
  }
}
// Oczekiwane wyjście:
// dane: profil
// błąd: pusty zasób
```

Jeśli callback może przyjść więcej niż raz, sprawdzaj `completer.isCompleted` przed `complete`. A jeśli może przyjść **wiele** wartości, potrzebujesz strumienia, nie Future ([8.2](02-streams.md)).

> **We Flutterze:** `FutureBuilder` to widżet, który rysuje się na nowo, gdy podany Future się zakończy (pokazując np. kółko ładowania, wynik albo błąd). Najczęstszy błąd: tworzenie Future w metodzie `build` (np. `future: pobierz()`), przez co każde przerysowanie odpala zapytanie od nowa. Future tworzy się raz (w stanie widżetu) i przekazuje gotowy. Po `await` w callbacku sprawdź też, czy widżet nadal istnieje (`mounted`), zanim zmienisz jego stan.

---

## Podsumowanie

- Jeden isolate = jeden wątek i pętla zdarzeń; przełączanie zadań następuje tylko w `await`. `async` nie tworzy wątku.
- Wywołanie funkcji `async` wykonuje jej ciało synchronicznie do pierwszego `await`; kontynuacja rusza, gdy oczekiwany Future się zakończy.
- Obliczenia CPU blokują wszystko — na równoległość jest `Isolate.run` (8.4).
- Proces żyje, dopóki są timery i I/O; zapomniany `await` psuje kolejność i obsługę błędów — włącz `unawaited_futures`, a celowe przypadki oznacz `unawaited(...)`.
- Operacje nakładają się w czasie, gdy wywołasz je przed `await`. Do grupy używaj `Future.wait` lub `.wait`; pamiętaj, że nic nie jest anulowane, a `ParallelWaitError` daje wszystkie wyniki i błędy.
- `Future.any` daje pierwszy wynik, ale nie anuluje reszty; `timeout` nie zatrzymuje operacji — anulowanie trzeba zaprojektować (flaga, `CancelableOperation`, subskrypcja strumienia).
- `Completer` zamienia callbacki w Future; kończy się go tylko raz.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność wydruków (Przewidź wynik)

```dart
import 'dart:async';

Future<void> zadanie(String nazwa) async {
  print('$nazwa: 1');
  await null;
  print('$nazwa: 2');
}

void main() {
  Future(() => print('zdarzenie'));
  zadanie('A');
  scheduleMicrotask(() => print('mikro'));
  zadanie('B');
  print('main');
}
```

<details><summary>Odpowiedź</summary>

```text
A: 1
B: 1
main
A: 2
mikro
B: 2
zdarzenie
```

Ciało `zadanie` wykonuje się synchronicznie do `await`, więc `A: 1` i `B: 1` są przed `main`. `await null` czeka na wartość, która nie jest niezakończonym Future, więc kontynuacja ląduje w kolejce mikrozadań — w kolejności planowania: kontynuacja A, mikrozadanie `mikro`, kontynuacja B. Zdarzenie z `Future(...)` jest ostatnie, bo kolejka mikrozadań jest opróżniana przed kolejką zdarzeń.

</details>

### Ćwiczenie 2: Pusta lista wyników (Znajdź błąd)

Programista chciał pobrać trzy adresy „równolegle, w tle” i wypisać wyniki. Program wypisuje pustą listę. Dlaczego? Popraw go tak, aby wypisał wszystkie trzy wyniki w kolejności adresów.

```dart
final wyniki = <String>[];

Future<void> pobierzIZapisz(String adres) async {
  await Future.pause(Duration(milliseconds: adres.length));
  wyniki.add('treść $adres');
}

void main() {
  ['a.pl', 'bb.pl', 'c.pl'].forEach(pobierzIZapisz);
  print(wyniki);
}
// Oczekiwane wyjście:
// []
```

<details><summary>Odpowiedź</summary>

`forEach` wywołuje funkcję i **ignoruje zwrócony Future** — nikt nie czeka na zakończenie wywołań. Wszystkie trzy wywołania doszły do `await` i zwróciły sterowanie, więc `print` wykonał się, zanim cokolwiek dodano do listy. (Wyniki zostaną dopisane później — proces poczeka na timery — ale nikt ich już nie wypisze.) Dodatkowo kolejność `add` zależy od czasu odpowiedzi, a nie od kolejności adresów.

Poprawka: niech funkcja zwraca wynik zamiast modyfikować współdzieloną listę, a wywołujący poczeka na wszystkie Future naraz:

```dart
Future<String> pobierz(String adres) async {
  await Future.pause(Duration(milliseconds: adres.length));
  return 'treść $adres';
}

Future<void> main() async {
  final wyniki = await [for (final a in ['a.pl', 'bb.pl', 'c.pl']) pobierz(a)].wait;
  print(wyniki);
}
// Oczekiwane wyjście:
// [treść a.pl, treść bb.pl, treść c.pl]
```

</details>

### Ćwiczenie 3: Profil z dwóch źródeł (Przepisz idiomatycznie)

Poniższy kod działa, ale zapytania idą **po kolei** (ok. 30 ms zamiast 20 ms), wyniki trzymane są w zmiennych `nullable`, a błędy zbierane ręcznie. Przepisz `profil` tak, aby oba zapytania biegły jednocześnie, wyniki trafiły do typowanego rekordu, a przy niepowodzeniu funkcja zwracała wszystkie błędy. Wyjście ma pozostać takie samo.

```dart
Future<String> pobierzNazwe(int id) async {
  await Future.pause(const Duration(milliseconds: 10));
  if (id < 0) throw FormatException('złe id', '$id');
  return 'Ala';
}

Future<int> pobierzPunkty(int id) async {
  await Future.pause(const Duration(milliseconds: 20));
  if (id == 0) throw StateError('baza punktów niedostępna');
  return 42;
}

Future<String> profil(int id) async {
  String? nazwa;
  int? punkty;
  final bledy = <Object>[];
  try {
    nazwa = await pobierzNazwe(id);
  } catch (e) {
    bledy.add(e);
  }
  try {
    punkty = await pobierzPunkty(id);
  } catch (e) {
    bledy.add(e);
  }
  if (bledy.isNotEmpty) return 'błędy: $bledy';
  return '$nazwa ($punkty pkt)';
}

Future<void> main() async {
  print(await profil(7));
  print(await profil(0));
}
// Oczekiwane wyjście:
// Ala (42 pkt)
// błędy: [Bad state: baza punktów niedostępna]
```

<details><summary>Rozwiązanie</summary>

```dart
import 'dart:async';

Future<String> pobierzNazwe(int id) async {
  await Future.pause(const Duration(milliseconds: 10));
  if (id < 0) throw FormatException('złe id', '$id');
  return 'Ala';
}

Future<int> pobierzPunkty(int id) async {
  await Future.pause(const Duration(milliseconds: 20));
  if (id == 0) throw StateError('baza punktów niedostępna');
  return 42;
}

Future<String> profil(int id) async {
  try {
    final (nazwa, punkty) = await (pobierzNazwe(id), pobierzPunkty(id)).wait;
    return '$nazwa ($punkty pkt)';
  } on ParallelWaitError<(String?, int?), (AsyncError?, AsyncError?)> catch (e) {
    final (b1, b2) = e.errors;
    final opisy = [?b1?.error, ?b2?.error];
    return 'błędy: $opisy';
  }
}

Future<void> main() async {
  print(await profil(7));
  print(await profil(0));
}
// Oczekiwane wyjście:
// Ala (42 pkt)
// błędy: [Bad state: baza punktów niedostępna]
```

Co się zmieniło: oba zapytania startują przed `await`, więc ich czasy się nakładają; zamiast zmiennych `nullable` dostajesz typowany rekord wyników; `ParallelWaitError` od razu niesie wszystkie błędy. Pamiętaj, że nic nie jest anulowane: jeśli jedno zapytanie padnie, drugie i tak się dokończy. `[?b1?.error, ...]` to element null-aware z modułu 1.5 — pomija `null`.

</details>

### Ćwiczenie 4: Pierwszy sukces (Zadanie)

`Future.any` kończy się pierwszym **zakończonym** Future — także wtedy, gdy jest to błąd. Napisz `Future<T> pierwszySukces<T>(List<Future<T>> proby)`, która:

- kończy się wartością pierwszej **udanej** próby;
- ignoruje błędy, dopóki jest szansa na sukces;
- gdy wszystkie próby się nie powiodą, kończy się błędem `StateError('wszystkie próby nieudane: <liczba>')`;
- nie powoduje nieobsłużonych błędów (każdy Future z listy musi mieć odbiorcę).

| Próby (czas, wynik) | Wynik |
|---------------------|-------|
| 10 ms błąd, 30 ms `'B'`, 20 ms `'C'` | `C` |
| 10 ms błąd, 20 ms błąd | `StateError: wszystkie próby nieudane: 2` |

Wskazówki: `Completer`, `then(onError: ...)` lub `async`-owe domknięcie z `try`/`catch` dla każdej próby, licznik porażek, `isCompleted`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';

Future<T> pierwszySukces<T>(List<Future<T>> proby) {
  final wynik = Completer<T>();
  var porazki = 0;
  for (final proba in proby) {
    proba.then(
      (wartosc) {
        if (!wynik.isCompleted) wynik.complete(wartosc);
      },
      onError: (Object _) {
        porazki++;
        if (porazki == proby.length && !wynik.isCompleted) {
          wynik.completeError(
            StateError('wszystkie próby nieudane: $porazki'),
          );
        }
      },
    );
  }
  return wynik.future;
}

Future<String> proba(int ms, String? wartosc) async {
  await Future.pause(Duration(milliseconds: ms));
  return wartosc ?? (throw const FormatException('nieudana próba'));
}

Future<void> main() async {
  print(await pierwszySukces([proba(10, null), proba(30, 'B'), proba(20, 'C')]));
  try {
    await pierwszySukces([proba(10, null), proba(20, null)]);
  } on StateError catch (e) {
    print(e);
  }
}
// Oczekiwane wyjście:
// C
// Bad state: wszystkie próby nieudane: 2
```

Każda próba ma od razu podpięty `onError`, więc żaden błąd nie zostaje „bez odbiorcy” — to dokładnie ta właściwość, której brakowało w pułapce z wywołaniem kilku Future i późnym `await`. (Gdy lista `proby` jest pusta, Future nigdy się nie zakończy — w prawdziwym kodzie obsłuż ten przypadek osobno.)

</details>

---

**Następny moduł:** [Strumienie (Stream) i async*](02-streams.md)
