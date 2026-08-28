---
id: "8.3"
title: "Błędy w kodzie asynchronicznym"
difficulty: "advanced"
section: "08-async"
prerequisites:
  - "Wyjątki i obsługa błędów"
  - "Strumienie (Stream) i async*"
---

# 8.3 Błędy w kodzie asynchronicznym

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Wyjątki i obsługa błędów](../04-errors/01-exceptions.md), [Strumienie (Stream) i async*](02-streams.md)
- **Cele nauki:**
  1. Rozumieć, jak wyjątek wędruje przez `Future` i kiedy `try`/`catch` go przechwyci
  2. Wiedzieć, kiedy błąd staje się „nieobsłużony” i dlaczego kończy to proces
  3. Bezpiecznie używać `then`/`catchError`/`onError`, `unawaited` i `ignore`
  4. Obsługiwać błędy w strumieniach: `onError`, `cancelOnError`, `await for`, `handleError`, generatory `async*`
  5. Stosować limity czasu i czytać asynchroniczne ślady stosu

Podstawy wyjątków (`throw`, `on`, `finally`, `Exception` kontra `Error`) znasz już z modułu [4.1](../04-errors/01-exceptions.md). Ten moduł dotyczy wyłącznie tego, co zmienia asynchroniczność.

---

## W pigułce

- Wyjątek rzucony w funkcji `async` **sam trafia do zwróconego `Future`** i wyskakuje w miejscu `await` — nie musisz go nigdzie ręcznie przekazywać.
- Nieobsłużony błąd asynchroniczny **kończy cały proces** (kod wyjścia 255).
- „Nieobsłużony” oznacza: Future skończył się błędem, a **w tym momencie** nikt na niego nie czekał. Późniejszy `await` już nie pomoże — błąd nie czeka „w buforze” na odbiorcę.
- `unawaited(f)` wycisza tylko lint — **nie** obsługuje błędu. Żeby naprawdę odrzucić błąd operacji w tle, użyj `f().ignore()`.
- Błędy w grupie operacji (`.wait`, `ParallelWaitError`) i limity czasu (`timeout`) omawia moduł [8.1](01-async-await.md) — tutaj tylko o tym, co dzieje się z błędami.

---

## Błąd wędruje przez Future

Wyjątek rzucony w funkcji `async` — nawet **przed** pierwszym `await` — nie leci do wywołującego synchronicznie. Funkcja zwraca `Future` zakończony błędem, a wyjątek pojawia się ponownie dopiero w miejscu `await`.

```dart
Future<int> wczytaj(String nazwa) async {
  if (nazwa.isEmpty) {
    throw const FormatException('pusta nazwa'); // jeszcze przed await!
  }
  await Future.pause(const Duration(milliseconds: 5));
  return nazwa.length;
}

Future<void> main() async {
  try {
    final f = wczytaj(''); // nic tu nie leci
    print('wywołanie przeszło, mam Future');
    await f; // dopiero tu wyjątek „wyskakuje”
  } on FormatException catch (e) {
    print('złapano przy await: ${e.message}');
  } finally {
    print('finally po await — jak w kodzie synchronicznym');
  }
}
// Oczekiwane wyjście:
// wywołanie przeszło, mam Future
// złapano przy await: pusta nazwa
// finally po await — jak w kodzie synchronicznym
```

Wniosek: `try`/`catch` przechwyci błąd asynchroniczny tylko wtedy, gdy **wewnątrz bloku `try`** czekasz na ten Future przez `await`. `try { wczytaj(''); } catch ...` bez `await` nie złapie niczego — blok `try` skończy się, zanim błąd zostanie dostarczony.

Funkcja synchroniczna, która zwraca `Future` (bez `async`), może za to rzucić **od razu** — przed zwróceniem czegokolwiek. Jeśli piszesz taką funkcję i chcesz, by wszystkie błędy szły przez Future, oznacz ją `async` albo użyj `Future.sync(() => ...)`.

---

## Kiedy błąd jest „nieobsłużony”

Future zakończony błędem szuka odbiorcy: `await`, `then(..., onError: ...)`, `catchError`, `onError`. Jeśli w chwili zakończenia nie ma żadnego, błąd trafia do handlera bieżącej strefy (Zone), a domyślny handler programu konsolowego wypisuje `Unhandled exception` i **kończy proces**. Zaplanowane timery i pozostałe zadania już się nie wykonają.

```dart nocheck
// Plik: bin/w_tle.dart — program celowo kończy się błędem
import 'dart:async';

Future<void> wyslijStatystyki() async {
  await Future.pause(const Duration(milliseconds: 5));
  throw const FormatException('serwer statystyk odrzucił dane');
}

void main() {
  Timer(const Duration(milliseconds: 50), () => print('ten timer się nie wykona'));
  unawaited(wyslijStatystyki()); // „odpal i zapomnij”
  print('main: koniec');
}
// Przykładowe wyjście (kod wyjścia 255):
// main: koniec
// Unhandled exception:
// FormatException: serwer statystyk odrzucił dane
// #0      wyslijStatystyki (file:///.../bin/w_tle.dart:6:3)
// <asynchronous suspension>
```

`unawaited` mówi analizatorowi „wiem, że nie czekam” — i nic więcej. Gdy błąd operacji w tle jest naprawdę nieistotny, użyj `ignore()`; gdy jest istotny, obsłuż go w miejscu odpalenia:

```dart
import 'dart:async';

Future<void> wyslijStatystyki() async {
  await Future.pause(const Duration(milliseconds: 5));
  throw const FormatException('serwer statystyk odrzucił dane');
}

Future<void> main() async {
  // 1. Błąd nieistotny: jawnie go ignorujemy
  wyslijStatystyki().ignore();

  // 2. Błąd istotny, ale nie chcemy czekać: obsługa w tle
  unawaited(
    wyslijStatystyki().onError<FormatException>(
      (e, _) => print('w tle: ${e.message}'),
    ),
  );

  print('main pracuje dalej');
  await Future.pause(const Duration(milliseconds: 20));
  print('koniec');
}
// Oczekiwane wyjście:
// main pracuje dalej
// w tle: serwer statystyk odrzucił dane
// koniec
```

Ta sama reguła („odbiorca musi istnieć w chwili błędu”) stoi za pułapką z [8.1](01-async-await.md#future-startuje-w-chwili-wywołania): uruchomienie kilku Future i czekanie na nie po kolei może zakończyć proces, jeśli późniejszy padnie wcześniej. Grupę Future łącz przez `.wait`/`Future.wait`.

> **We Flutterze:** nieobsłużony błąd asynchroniczny nie zamyka aplikacji — framework przekazuje go do `PlatformDispatcher.instance.onError` (domyślnie: wpis w logu), a błędy z budowania widżetów do `FlutterError.onError`. Aplikacja działa dalej, często w niespójnym stanie, więc zasada jest ta sama: każdy Future ma mieć odbiorcę. W produkcji podpina się te handlery pod system raportowania awarii. `FutureBuilder` i `StreamBuilder` same odbierają błędy i udostępniają je w `snapshot.error`.

---

## `catchError`, `onError` i pułapka typów

W kodzie opartym na `then` błąd przechwytuje się metodą `catchError(handler)`. Jej haczyk: handler musi zwrócić wartość **typu Future** (dla `Future<int>` — `int`), bo staje się ona wynikiem, gdy wystąpi błąd. Parametr ma jednak typ `Function`, więc kompilator tego nie wymusza — robi to tylko analizator ostrzeżeniem, a w czasie działania dostajesz kolejny błąd:

```dart nocheck
// Plik: bin/catch_error.dart — analizator zgłasza ostrzeżenie (warning)
Future<int> liczba() async => throw const FormatException('nie liczba');

Future<void> main() async {
  final n = await liczba().catchError((Object e) => print(e));
  // warning: A value of type 'void' can't be returned by the 'onError' handler
  //   because it must be assignable to 'FutureOr<int>'.
  //   - invalid_return_type_for_catch_error
  print(n);
}
// Przykładowe wyjście w czasie działania (kod wyjścia 255):
// FormatException: nie liczba
// Unhandled exception:
// Invalid argument(s) (onError): The error handler of Future.catchError must
// return a value of the future's type
```

Bezpieczniejsza jest metoda `onError<E>` (rozszerzenie na `Future`): filtruje po typie błędu jak klauzula `on` i ma poprawnie otypowany handler, który **musi** zwrócić `T`. Błędy innych typów przechodzą dalej.

```dart
Future<int> liczba(String tekst) async {
  await Future.pause(const Duration(milliseconds: 1));
  return int.parse(tekst);
}

Future<void> main() async {
  final a = await liczba('12').onError<FormatException>((e, s) => -1);
  final b = await liczba('x').onError<FormatException>((e, s) => -1);
  print('$a $b');

  // w kodzie z async/await to samo zapisuje się zwykłym try/catch:
  int c;
  try {
    c = await liczba('y');
  } on FormatException {
    c = -1;
  }
  print(c);
}
// Oczekiwane wyjście:
// 12 -1
// -1
```

W nowym kodzie domyślnie pisz `try`/`catch` wokół `await`. `onError<E>` przydaje się w wyrażeniach i przy odpalaniu w tle (przykład wyżej); `catchError` zostaw do czytania starszego kodu.

---

## Błędy w strumieniach

Strumień przenosi błędy jako osobne zdarzenia. To, czy błąd **kończy** przetwarzanie, zależy od producenta i od sposobu słuchania:

| Sposób słuchania | Co się dzieje przy zdarzeniu błędu |
|------------------|------------------------------------|
| `listen(onData, onError: h)` | wywołuje `h`, subskrypcja trwa dalej |
| `listen(onData)` bez `onError` | **nieobsłużony błąd — koniec procesu** |
| `listen(..., cancelOnError: true)` | wywołuje `onError`, potem anuluje subskrypcję |
| `await for` | rzuca wyjątek w pętli i anuluje subskrypcję |
| `.handleError(h, test: ...)` | przechwytuje pasujące błędy, przepuszcza dane dalej |

A po stronie producenta:

| Producent | Błąd |
|-----------|------|
| `controller.addError(e)` | strumień trwa dalej |
| `throw` w generatorze `async*` | zdarzenie błędu **i koniec strumienia** |
| `yield* Stream.error(e)` w `async*` | zdarzenie błędu, generator działa dalej |

```dart
Stream<String> odczyty() async* {
  yield '21.5';
  yield 'BŁĄD';
  yield '22.0';
}

Stream<double> parsuj(Stream<String> wejscie) => wejscie.map(double.parse);

Future<void> main() async {
  print('--- listen z onError: subskrypcja trwa');
  await parsuj(odczyty())
      .handleError(
        (Object e) => print('  pomijam: ${(e as FormatException).source}'),
        test: (e) => e is FormatException,
      )
      .forEach((v) => print('  $v'));

  print('--- await for: pierwszy błąd kończy pętlę');
  try {
    await for (final v in parsuj(odczyty())) {
      print('  $v');
    }
  } on FormatException catch (e) {
    print('  przerwano na: ${e.source}');
  }
}
// Oczekiwane wyjście:
// --- listen z onError: subskrypcja trwa
//   21.5
//   pomijam: BŁĄD
//   22.0
// --- await for: pierwszy błąd kończy pętlę
//   21.5
//   przerwano na: BŁĄD
```

`map` zamienił wyjątek z `double.parse` w zdarzenie błędu — to ogólna reguła: wyjątek rzucony w funkcji przekazanej do `map`, `where`, `asyncMap` itd. staje się zdarzeniem błędu strumienia wynikowego.

### Generator, który nie przerywa się na błędzie

W generatorze `async*` rzucony wyjątek kończy strumień. Jeśli pojedynczy błąd nie powinien przerywać całości, złap go w generatorze i zdecyduj, co wysłać dalej — zwykłą wartość albo zdarzenie błędu:

```dart
Future<String> pobierz(int id) async {
  await Future.pause(const Duration(milliseconds: 2));
  if (id == 2) throw FormatException('uszkodzony rekord', '$id');
  return 'rekord $id';
}

Stream<String> wszystkie(List<int> idki) async* {
  for (final id in idki) {
    try {
      yield await pobierz(id);
    } on FormatException catch (e, s) {
      // zdarzenie błędu, ale generator działa dalej
      yield* Stream.error(e, s);
    }
  }
}

Future<void> main() async {
  final gotowe = <String>[];
  final bledy = <String>[];
  await wszystkie([1, 2, 3])
      .handleError(
        (Object e) => bledy.add((e as FormatException).message),
        test: (e) => e is FormatException,
      )
      .forEach(gotowe.add);
  print('dane: $gotowe');
  print('błędy: $bledy');
}
// Oczekiwane wyjście:
// dane: [rekord 1, rekord 3]
// błędy: [uszkodzony rekord]
```

Parametr `test` sprawia, że `handleError` przechwytuje tylko `FormatException`; każdy inny błąd (np. `StateError` będący bugiem) przejdzie dalej i nie zginie po cichu.

---

## Limity czasu

`Future.timeout` i `Stream.timeout` zgłaszają `TimeoutException` (z `dart:async`). Dla strumienia limit dotyczy przerwy **między** zdarzeniami. Pamiętaj z [8.1](01-async-await.md): limit czasu nie zatrzymuje operacji — przestajesz tylko czekać. W przypadku strumienia `await for` przerwany wyjątkiem anuluje subskrypcję, więc generator po drugiej stronie zostaje faktycznie zatrzymany.

```dart
import 'dart:async';

Stream<int> czujnik() async* {
  try {
    yield 1;
    yield 2;
    await Future.pause(const Duration(milliseconds: 100)); // czujnik „zamilkł”
    yield 3;
  } finally {
    print('czujnik: rozłączony');
  }
}

Future<void> main() async {
  try {
    await for (final v in czujnik().timeout(const Duration(milliseconds: 20))) {
      print('odczyt $v');
    }
  } on TimeoutException catch (e) {
    print('brak danych przez ${e.duration?.inMilliseconds} ms');
  }
}
// Oczekiwane wyjście:
// odczyt 1
// odczyt 2
// czujnik: rozłączony
// brak danych przez 20 ms
```

Kolejność jest pouczająca. `await for`, zanim przekaże wyjątek dalej, anuluje subskrypcję i **czeka na zakończenie anulowania**. Generator czekał akurat w `Future.pause`, więc zauważył anulowanie dopiero po 100 ms, przy następnym `yield` — wtedy wykonał `finally`, a dopiero potem sterowanie trafiło do `catch`. Anulowanie w Darcie jest zawsze kooperacyjne: producent kończy pracę w miejscu, w którym oddaje sterowanie (`yield`), a nie w dowolnym momencie.

---

## Asynchroniczne ślady stosu

Ślad stosu błędu, który przeszedł przez kilka `await`, zawiera znaczniki `<asynchronous suspension>` w miejscach, w których funkcja była zawieszona. Dzięki temu widzisz cały łańcuch wywołań `async`, a nie tylko ostatni kawałek od pętli zdarzeń.

```dart
Future<String> warstwaDanych() async {
  await Future.pause(const Duration(milliseconds: 1));
  throw const FormatException('zły rekord');
}

Future<String> warstwaUslug() async => 'profil: ${await warstwaDanych()}';

Future<void> main() async {
  try {
    await warstwaUslug();
  } on FormatException catch (e, s) {
    final slad = s.toString();
    print(e.message);
    print('zawiera warstwaDanych: ${slad.contains('warstwaDanych')}');
    print('zawiera warstwaUslug: ${slad.contains('warstwaUslug')}');
    print('zawiera zawieszenie: ${slad.contains('<asynchronous suspension>')}');
  }
}
// Oczekiwane wyjście:
// zły rekord
// zawiera warstwaDanych: true
// zawiera warstwaUslug: true
// zawiera zawieszenie: true
```

---

## Ostatnia linia obrony

Czasem chcesz przechwycić **wszystkie** nieobsłużone błędy asynchroniczne — żeby je zalogować przed zakończeniem programu albo żeby serwer nie padał przez jeden błąd w tle. Służy do tego `runZonedGuarded`, omówione w module [10.3](../10-standard-library/03-dart-async.md). Traktuj je jako siatkę bezpieczeństwa i miejsce na log, a nie zamiennik `await` i `try`/`catch`. Błędy z innych isolate'ów obsługuje się osobno — moduł [8.4](04-isolates.md).

---

## Podsumowanie

- Wyjątek w funkcji `async` (nawet przed pierwszym `await`) trafia do zwróconego Future; `try` przechwyci go tylko przez `await` wewnątrz bloku.
- Future zakończony błędem bez odbiorcy w tej chwili = nieobsłużony błąd = koniec procesu. We Flutterze — raport i działanie dalej.
- `unawaited` nie obsługuje błędów; do „odpal i zapomnij” użyj `ignore()` albo `onError<E>`.
- `catchError` ma pułapkę typów (handler musi zwrócić `T`); wolisz `try`/`catch` przy `await` lub `onError<E>`.
- W strumieniach: `listen` zawsze z `onError`; `await for` i `cancelOnError` kończą subskrypcję na pierwszym błędzie; `handleError` pozwala przetwarzać dalej; `throw` w `async*` kończy strumień, `yield* Stream.error` — nie.
- `timeout` zgłasza `TimeoutException` i niczego nie zatrzymuje (poza anulowaną subskrypcją strumienia).
- Asynchroniczne ślady stosu mają znaczniki `<asynchronous suspension>`; globalną siatkę bezpieczeństwa daje `runZonedGuarded` (10.3).

---

## Ćwiczenia

### Ćwiczenie 1: Gdzie poleci błąd (Przewidź wynik)

```dart
Future<void> zapisz(String co) async {
  await Future.pause(const Duration(milliseconds: 5));
  if (co == 'B') throw FormatException('nie zapisano $co');
  print('zapisano $co');
}

Future<void> main() async {
  try {
    zapisz('A').ignore();
    await zapisz('B').onError<FormatException>((e, _) => print('onError: ${e.message}'));
    await zapisz('C');
    print('po try');
  } on FormatException catch (e) {
    print('catch: ${e.message}');
  } finally {
    print('finally');
  }
}
```

<details><summary>Odpowiedź</summary>

```text
zapisano A
onError: nie zapisano B
zapisano C
po try
finally
```

`zapisz('A')` nie jest `await`-owane, ale jego wynik przychodzi w tym samym czasie co `B` (oba timery po 5 ms, A uruchomione pierwsze), więc „zapisano A” pojawia się przed obsługą błędu B. Błąd B jest obsłużony przez `onError` — nie dociera do `catch`, a wynikiem jest `null`, więc wykonanie idzie dalej do `C`. Klauzula `catch` nie wykonuje się wcale.

</details>

### Ćwiczenie 2: Raport w tle (Znajdź błąd)

Programista przeniósł z innych języków wzorzec „wyślij raport w tle i zignoruj błąd”. Podczas awarii serwera raportów cała aplikacja konsolowa kończy się z kodem 255, choć „błąd był przecież zignorowany”. Znajdź przyczynę i popraw kod tak, aby błąd raportu był tylko logowany.

```dart nocheck
// Plik: bin/raport.dart
import 'dart:async';

Future<void> wyslijRaport(String dane) async {
  await Future.pause(const Duration(milliseconds: 5));
  throw const FormatException('serwer raportów niedostępny');
}

Future<void> obsluzZamowienie(int nr) async {
  unawaited(wyslijRaport('zamówienie $nr')); // „odpal w tle i zignoruj błąd”
  await Future.pause(const Duration(milliseconds: 20));
  print('zamówienie $nr obsłużone');
}

Future<void> main() async {
  await obsluzZamowienie(1);
}
```

<details><summary>Odpowiedź</summary>

`unawaited` tylko wycisza lint `unawaited_futures` — nie podpina żadnego odbiorcy błędu. Gdy Future z `wyslijRaport` kończy się błędem, nikt na niego nie czeka, więc jest to nieobsłużony błąd asynchroniczny i proces kończy się, zanim zamówienie zostanie obsłużone. Samo „niepatrzenie” na wynik nie odrzuca błędu — w Darcie trzeba to zrobić jawnie:

```dart
import 'dart:async';

Future<void> wyslijRaport(String dane) async {
  await Future.pause(const Duration(milliseconds: 5));
  throw const FormatException('serwer raportów niedostępny');
}

Future<void> obsluzZamowienie(int nr) async {
  unawaited(
    wyslijRaport('zamówienie $nr').onError<FormatException>(
      (e, _) => print('raport $nr nie wysłany: ${e.message}'),
    ),
  );
  await Future.pause(const Duration(milliseconds: 20));
  print('zamówienie $nr obsłużone');
}

Future<void> main() async {
  await obsluzZamowienie(1);
}
// Oczekiwane wyjście:
// raport 1 nie wysłany: serwer raportów niedostępny
// zamówienie 1 obsłużone
```

Gdyby błąd był całkowicie nieistotny, wystarczyłoby `wyslijRaport(...).ignore()`. Zwróć uwagę, że `onError<FormatException>` przepuści inne typy błędów — i dobrze: `StateError` w raporcie to bug, który powinien być widoczny.

</details>

### Ćwiczenie 3: Ponawianie z limitem (Przepisz idiomatycznie)

Funkcja poniżej ponawia operację do 3 razy, każdą próbę ogranicza czasem 30 ms i ponawia tylko błędy przejściowe. Działa, ale błędy zgłasza przez wartość zwracaną — rekord `(wynik, błąd)` z opisem tekstowym — i rozpoznaje je, porównując napisy. To nawyk z języków bez wyjątków.

Przepisz ją idiomatycznie: `op` ma typ `Future<String> Function()` i rzuca wyjątki; błąd przejściowy to własna klasa wyjątku, przekroczenie czasu to `TimeoutException`, błąd trwały przelatuje do wywołującego bez ponawiania, a po 3 nieudanych próbach funkcja rzuca wyjątek z ostatnim błędem.

```dart
const bladPrzejsciowy = 'przejściowy';

Future<(String?, String?)> zPonowieniem(
  Future<(String?, String?)> Function() op,
) async {
  String? ostatni;
  for (var proba = 1; proba <= 3; proba++) {
    final (wynik, blad) = await op().timeout(
      const Duration(milliseconds: 30),
      onTimeout: () => (null, 'timeout'),
    );
    if (blad == null) return (wynik, null);
    if (blad != bladPrzejsciowy && blad != 'timeout') {
      return (null, blad); // błędu trwałego nie ponawiamy
    }
    ostatni = blad;
  }
  return (null, '3 nieudane próby: $ostatni');
}

Future<void> main() async {
  var wywolania = 0;
  Future<(String?, String?)> niestabilna() async {
    wywolania++;
    if (wywolania == 1) return (null, bladPrzejsciowy);
    if (wywolania == 2) await Future.pause(const Duration(milliseconds: 100));
    return ('odpowiedź po $wywolania próbach', null);
  }

  final (wynik, blad) = await zPonowieniem(niestabilna);
  print(blad ?? wynik);

  final (_, blad2) = await zPonowieniem(() async => (null, 'zła odpowiedź'));
  if (blad2 != null) print('błąd trwały, bez ponawiania: $blad2');
}
// Oczekiwane wyjście:
// odpowiedź po 3 próbach
// błąd trwały, bez ponawiania: zła odpowiedź
```

<details><summary>Rozwiązanie</summary>

```dart
import 'dart:async';

class BladPrzejsciowy implements Exception {
  final String opis;
  BladPrzejsciowy(this.opis);
  @override
  String toString() => 'BladPrzejsciowy: $opis';
}

class WyczerpanePonowienia implements Exception {
  final Object ostatni;
  WyczerpanePonowienia(this.ostatni);
  @override
  String toString() => '3 nieudane próby: $ostatni';
}

Future<String> zPonowieniem(Future<String> Function() op) async {
  Object? ostatni;
  for (var proba = 1; proba <= 3; proba++) {
    try {
      return await op().timeout(const Duration(milliseconds: 30));
    } on BladPrzejsciowy catch (e) {
      ostatni = e;
    } on TimeoutException catch (e) {
      ostatni = e;
    }
    // każdy inny wyjątek (trwały) leci dalej sam — bez ponawiania
  }
  throw WyczerpanePonowienia(ostatni!);
}

Future<void> main() async {
  var wywolania = 0;
  Future<String> niestabilna() async {
    wywolania++;
    if (wywolania == 1) throw BladPrzejsciowy('reset połączenia');
    if (wywolania == 2) await Future.pause(const Duration(milliseconds: 100));
    return 'odpowiedź po $wywolania próbach';
  }

  print(await zPonowieniem(niestabilna));

  try {
    await zPonowieniem(() async => throw const FormatException('zła odpowiedź'));
  } on FormatException catch (e) {
    print('błąd trwały, bez ponawiania: ${e.message}');
  }
}
// Oczekiwane wyjście:
// odpowiedź po 3 próbach
// błąd trwały, bez ponawiania: zła odpowiedź
```

Co się zmieniło: zamiast porównywać napisy, klauzule `on` wybierają po **typie**, które błędy ponowić; błąd trwały nie wymaga żadnego kodu — wyjątek sam leci dalej; `WyczerpanePonowienia` przechowuje oryginalny obiekt ostatniego błędu, a nie tylko jego opis; wywołujący nie musi sprawdzać rekordu po każdym wywołaniu. Jedno się nie zmieniło: w obu wersjach druga próba „wisi” dalej w tle przez 100 ms — `timeout` tylko przestał na nią czekać. Jeśli operacja ma się zatrzymać, przekaż jej własny sygnał anulowania (8.1).

</details>

### Ćwiczenie 4: Odporny import (Zadanie)

Masz strumień linii CSV `nazwa;cena` (cena w groszach). Napisz `Future<(int, List<String>)> importuj(Stream<String> linie)`, która zwraca sumę cen poprawnych linii i listę opisów błędów. Wymagania:

- parsowanie robi `map` (rzucający `FormatException` przy złej linii), błędy zbiera `handleError` — import **nie** przerywa się na złej linii;
- jeśli źródło przestanie dostarczać dane na dłużej niż 50 ms, import kończy się wyjątkiem `TimeoutException` przekazanym wywołującemu (to nie jest „zła linia”);
- błędy innych typów niż `FormatException` nie mogą zostać po cichu zebrane.

| Źródło | Wynik |
|--------|-------|
| `['kawa;1200', 'herbata', 'ciastko;abc', 'woda;300']` | `(1500, [linia "herbata": brak ";", linia "ciastko;abc": zła cena])` |
| `['a;1']`, potem 200 ms ciszy | `TimeoutException` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';

int cenaZLinii(String linia) {
  final czesci = linia.split(';');
  if (czesci.length != 2) {
    throw FormatException('linia "$linia": brak ";"');
  }
  return int.tryParse(czesci[1]) ??
      (throw FormatException('linia "$linia": zła cena'));
}

Future<(int, List<String>)> importuj(Stream<String> linie) async {
  final bledy = <String>[];
  final suma = await linie
      .timeout(const Duration(milliseconds: 50))
      .map(cenaZLinii)
      .handleError(
        (Object e) => bledy.add((e as FormatException).message),
        test: (e) => e is FormatException,
      )
      .fold<int>(0, (a, b) => a + b);
  return (suma, bledy);
}

Stream<String> zLista(List<String> l) => Stream.fromIterable(l);

Stream<String> zamilkniete() async* {
  yield 'a;1';
  await Future.pause(const Duration(milliseconds: 200));
  yield 'b;2';
}

Future<void> main() async {
  final (suma, bledy) = await importuj(
    zLista(['kawa;1200', 'herbata', 'ciastko;abc', 'woda;300']),
  );
  print('suma: $suma');
  bledy.forEach(print);

  try {
    await importuj(zamilkniete());
  } on TimeoutException {
    print('import przerwany: źródło zamilkło');
  }
}
// Oczekiwane wyjście:
// suma: 1500
// linia "herbata": brak ";"
// linia "ciastko;abc": zła cena
// import przerwany: źródło zamilkło
```

`test:` w `handleError` przepuszcza `TimeoutException` (i każdy inny typ) dalej — `fold` kończy się wtedy błędem, który `await` zamienia w wyjątek. Gdyby `handleError` nie miał `test`, timeout zostałby po cichu „zebrany” jako zła linia, a wymuszone rzutowanie `as FormatException` rzuciłoby `TypeError` (błąd programisty) w środku handlera.

</details>

---

**Następny moduł:** [Isolate'y — prawdziwa równoległość](04-isolates.md)
