---
id: "8.2"
title: "Strumienie (Stream) i async*"
difficulty: "advanced"
section: "08-async"
prerequisites:
  - "Event loop, Future i async/await"
  - "Generatory synchroniczne (sync*)"
---

# 8.2 Strumienie (Stream) i async*

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Event loop, Future i async/await](01-async-await.md), [Generatory synchroniczne (sync*)](../03-functions/04-generators.md)
- **Cele nauki:**
  1. Rozumieć `Stream` jako sekwencję zdarzeń wypychanych do odbiorcy (push), a nie kolejkę, z której się odczytuje
  2. Tworzyć strumienie generatorami `async*` i `StreamController`, świadomie zarządzając buforowaniem i przeciwciśnieniem (backpressure)
  3. Odróżniać strumienie single-subscription od broadcast
  4. Przekształcać strumienie (`map`, `where`, `asyncMap`, własne transformacje) i łączyć kilka źródeł w jeden strumień
  5. Panować nad cyklem życia subskrypcji: `pause`, `resume`, `cancel`

---

## W pigułce

`Stream<T>` to asynchroniczna sekwencja wartości. Nie jest kolejką, z której odbiorca sam **odczytuje** (pull) — to strumień **wypycha** zdarzenia do zarejestrowanego odbiorcy (push). `await for` ukrywa tę różnicę i wygląda jak zwykła pętla `for`.

| Konstrukcja | W Dart | Na co uważać |
|-------------|--------|--------------|
| odbiór w pętli | `await for (final v in stream)` | kończy się po zamknięciu strumienia |
| zamknięcie | `controller.close()` / koniec funkcji `async*` | zdarzenie „done” |
| wysłanie wartości | `controller.add(v)` | **nigdy nie blokuje** nadawcy — bufor bez limitu! |
| producent | funkcja `async*` z `yield` | rusza dopiero przy subskrypcji |
| przerwanie odbioru | `break` / `cancel()` | subskrypcja anulowana, `finally` producenta się wykonuje |
| wielu odbiorców | **błąd** (single-subscription) albo **kopie dla wszystkich** (broadcast) | strumień nie dzieli pracy między odbiorców |
| kilka źródeł naraz | łączenie strumieni (`StreamGroup.merge` z pakietu `async`, własny kontroler) | brak instrukcji czekającej na kilka źródeł |
| błąd | zdarzenie błędu w strumieniu | strumień przenosi dane, błędy i koniec |

Strumień niesie trzy rodzaje zdarzeń: **dane**, **błędy** i **koniec** (done).

---

## Konsumowanie strumienia

Dwa sposoby: pętla `await for` (styl „pull”, czytelny) i `listen` (styl callbackowy, daje pełną kontrolę).

```dart
import 'dart:async';

Future<void> main() async {
  final liczby = Stream<int>.fromIterable([10, 20, 30]);

  await for (final v in liczby) {
    print('await for: $v');
  }

  final zakonczony = Completer<void>();
  Stream<int>.fromIterable([1, 2]).listen(
    (v) => print('listen: $v'),
    onError: (Object e) => print('błąd: $e'),
    onDone: () {
      print('koniec');
      zakonczony.complete();
    },
  );
  await zakonczony.future; // czekamy, aż strumień się skończy
}
// Oczekiwane wyjście:
// await for: 10
// await for: 20
// await for: 30
// listen: 1
// listen: 2
// koniec
```

`await for` można używać tylko w funkcji `async`; pętla czeka na każde zdarzenie i kończy się z zamknięciem strumienia. `listen` zwraca obiekt `StreamSubscription`, którym sterujesz subskrypcją (niżej). Przydatne są też metody zbierające: `toList()`, `first`, `length`, `fold`, `forEach` — każda zwraca `Future`.

---

## Generatory `async*`

Funkcja oznaczona `async*` zwraca `Stream<T>` i produkuje zdarzenia przez `yield` — tak jak generator `sync*` z modułu [3.4](../03-functions/04-generators.md), ale z możliwością `await` między wartościami. To najprostszy i zalecany sposób pisania producenta: zamiast ręcznie zarządzać kontrolerem i pamiętać o `close` piszesz zwykłą pętlę.

```dart
Stream<String> pobierzStrony(int ile) async* {
  for (var i = 1; i <= ile; i++) {
    await Future.pause(const Duration(milliseconds: 10)); // np. zapytanie HTTP
    yield 'strona $i';
  }
  // koniec funkcji = zamknięcie strumienia
}

Future<void> main() async {
  await for (final s in pobierzStrony(3)) {
    print(s);
  }
}
// Oczekiwane wyjście:
// strona 1
// strona 2
// strona 3
```

`yield*` przekazuje dalej wszystkie zdarzenia innego strumienia (jak „wklej tu ten strumień”):

```dart
Stream<int> odliczanie(int od, int ile) async* {
  for (var i = 0; i < ile; i++) {
    yield od + i;
  }
}

Stream<int> polaczone() async* {
  yield* odliczanie(1, 3);
  yield 0; // separator
  yield* odliczanie(10, 2);
}

Future<void> main() async {
  print(await polaczone().toList());
}
// Oczekiwane wyjście:
// [1, 2, 3, 0, 10, 11]
```

### Generator jest leniwy i szanuje odbiorcę

Trzy właściwości, które sprawiają, że `async*` jest bezpieczniejszy od ręcznie pisanego producenta:

1. **Leniwość.** Ciało generatora nie rusza przy wywołaniu funkcji, tylko przy `listen` (`await for`).
2. **Przeciwciśnienie.** Gdy subskrypcja jest wstrzymana (`pause`), generator zatrzymuje się na `yield` i czeka. Nie produkuje w tle do bufora.
3. **Sprzątanie.** Gdy odbiorca przerwie (`break` w `await for`, `cancel()`), generator kończy się na najbliższym `yield`, a jego bloki `finally` się wykonują.

```dart
Stream<int> czujnik() async* {
  print('  czujnik: start (dopiero teraz!)');
  try {
    for (var i = 0;; i++) {
      await Future.pause(const Duration(milliseconds: 5));
      yield i; // nieskończony strumień
    }
  } finally {
    print('  czujnik: zamykam połączenie');
  }
}

Future<void> main() async {
  final s = czujnik();
  print('strumień utworzony, nic się nie dzieje');
  await for (final odczyt in s) {
    print('odczyt $odczyt');
    if (odczyt == 2) break; // anuluje subskrypcję
  }
  print('po pętli');
}
// Oczekiwane wyjście:
// strumień utworzony, nic się nie dzieje
//   czujnik: start (dopiero teraz!)
// odczyt 0
// odczyt 1
// odczyt 2
//   czujnik: zamykam połączenie
// po pętli
```

Nie potrzebujesz osobnego sygnału „przestań”, żeby producent nie wisiał w nieskończoność czekając na odbiorcę: anulowanie subskrypcji samo jest tym sygnałem.

> **Pułapka:** `throw` w generatorze `async*` (albo nieobsłużony wyjątek) wysyła zdarzenie błędu **i kończy strumień**. Jeśli chcesz zgłosić błąd i produkować dalej, złap go w generatorze i zdecyduj sam (np. `yield` wartości zastępczej) — szczegóły w [8.3](03-async-errors.md).

---

## StreamController — strumień sterowany z zewnątrz

Generator `async*` dobrze wyraża „pętlę produkującą wartości”. Gdy zdarzenia przychodzą z zewnątrz — z callbacków, z kilku źródeł, w nieprzewidywalnych momentach — użyj `StreamController<T>`. Ma on dwie strony: `controller.stream` dla odbiorcy i metody `add`, `addError`, `close` dla producenta (podział na „wejście” i „wyjście”, typy `StreamSink` i `Stream`, rozwija moduł [10.3](../10-standard-library/03-dart-async.md)).

```dart
import 'dart:async';

Future<void> main() async {
  final kontroler = StreamController<String>();

  // Zdarzenia dodane PRZED subskrypcją są buforowane (single-subscription)
  kontroler.add('wcześnie 1');
  kontroler.add('wcześnie 2');

  final sub = kontroler.stream.listen(
    (v) => print('odebrano: $v'),
    onError: (Object e) => print('błąd: $e'),
    onDone: () => print('zamknięty'),
  );

  kontroler.addError(const FormatException('zła ramka'));
  kontroler.add('później');
  await kontroler.close(); // kończy się, gdy odbiorca dostanie „done”
  await sub.cancel();
}
// Oczekiwane wyjście:
// odebrano: wcześnie 1
// odebrano: wcześnie 2
// błąd: FormatException: zła ramka
// odebrano: później
// zamknięty
```

> **Pułapka:** `add` **nigdy nie blokuje** i nie ma limitu bufora. Jeśli przywykłeś do kolejek z ograniczonym buforem, które same zatrzymują producenta, gdy odbiorca nie nadąża, tu tego nie dostaniesz. `StreamController` przyjmie milion elementów, nawet gdy odbiorca jest wstrzymany, i będzie je trzymał w pamięci. Producent, który może być szybszy od odbiorcy, musi reagować na pauzę (`onPause`/`onResume`, `controller.isPaused`) — wzorzec pokazuje moduł [10.3](../10-standard-library/03-dart-async.md). Generator `async*` robi to automatycznie.

Callbacki `onListen` i `onCancel` pozwalają uruchomić produkcję dopiero wtedy, gdy ktoś słucha, i posprzątać, gdy przestanie:

```dart
import 'dart:async';

Stream<int> tykniecia() {
  late final StreamController<int> kontroler;
  Timer? zegar;
  var n = 0;
  kontroler = StreamController<int>(
    onListen: () {
      print('  start zegara');
      zegar = Timer.periodic(
        const Duration(milliseconds: 10),
        (_) => kontroler.add(n++),
      );
    },
    onCancel: () {
      zegar?.cancel();
      print('  zegar zatrzymany');
    },
  );
  return kontroler.stream;
}

Future<void> main() async {
  final pierwsze = await tykniecia().take(3).toList(); // take anuluje po 3
  print(pierwsze);
}
// Oczekiwane wyjście:
//   start zegara
//   zegar zatrzymany
// [0, 1, 2]
```

Bez `onCancel` timer tykałby w nieskończoność, a program nigdy by się nie zakończył (pamiętasz z [8.1](01-async-await.md): proces żyje, dopóki są timery).

---

## Single-subscription i broadcast

Większość strumieni (z `async*`, ze zwykłego `StreamController`, `Stream.periodic`, odczyt pliku) to strumienie **single-subscription**: mają jednego odbiorcę i mogą buforować zdarzenia, dopóki ten się nie pojawi. Druga subskrypcja rzuca `StateError`.

Strumień **broadcast** (`StreamController.broadcast()`, `stream.asBroadcastStream()`) pozwala na wielu odbiorców — **każdy dostaje każde zdarzenie** (fan-out). Nie buforuje: zdarzenie dodane, gdy nikt nie słucha, przepada bez śladu.

```dart
import 'dart:async';

Future<void> main() async {
  final pojedynczy = StreamController<int>();
  pojedynczy.stream.listen((_) {});
  try {
    pojedynczy.stream.listen((_) {});
  } on StateError catch (e) {
    print('drugi odbiorca: ${e.message}');
  }
  await pojedynczy.close();

  final rozglos = StreamController<String>.broadcast();
  rozglos.add('nikt nie słucha'); // przepada
  final a = <String>[], b = <String>[];
  rozglos.stream.listen(a.add);
  rozglos.stream.listen(b.add);
  rozglos.add('do wszystkich');
  await rozglos.close();
  print('A: $a, B: $b');
}
// Oczekiwane wyjście:
// drugi odbiorca: Stream has already been listened to.
// A: [do wszystkich], B: [do wszystkich]
```

Kiedy który:

- **single-subscription** — sekwencja, w której liczy się każdy element i ich kolejność: zawartość pliku, odpowiedź HTTP, wyniki zapytania;
- **broadcast** — zdarzenia „dzieją się” niezależnie od tego, czy ktoś słucha: kliknięcia, zmiany stanu, powiadomienia.

> **Pułapka:** kilku odbiorców jednego strumienia to w Darcie **nie** podział pracy (jak kilku workerów pobierających zadania ze wspólnej kolejki). Single-subscription rzuci błąd, a broadcast da każdemu odbiorcy kopię każdego zdarzenia. Pulę workerów buduje się inaczej (moduł [8.4](04-isolates.md) dla pracy CPU).

---

## Przekształcanie strumieni

Metody na `Stream` przypominają te z `Iterable` (moduł 1.5): zwracają nowy strumień i są leniwe — nic się nie dzieje, dopóki ktoś nie zasubskrybuje wyniku.

| Metoda | Działanie |
|--------|-----------|
| `map`, `where`, `expand` | przekształć, odfiltruj, rozwiń element w kilka |
| `take(n)`, `skip(n)`, `takeWhile`, `skipWhile` | przytnij strumień (`take` anuluje źródło po `n` elementach) |
| `distinct()` | pomiń element równy **poprzedniemu** |
| `asyncMap(f)` | jak `map`, ale `f` zwraca `Future`; czeka na każdy wynik **po kolei** |
| `asyncExpand(f)` | każdy element zamienia na strumień i wkleja go w całości |
| `handleError` | przechwyć zdarzenia błędu (8.3) |
| `timeout(d)` | błąd (albo akcja), gdy przez `d` nie przyjdzie zdarzenie |

```dart
Future<String> pobierzNazwe(int id) async {
  print('  pobieram $id');
  await Future.pause(const Duration(milliseconds: 5));
  return 'użytkownik$id';
}

Future<void> main() async {
  final nazwy = Stream.fromIterable([3, 1, 1, 2, 7, 4])
      .distinct() // [3, 1, 2, 7, 4]
      .where((id) => id < 5) // [3, 1, 2, 4]
      .take(3) // [3, 1, 2]
      .asyncMap(pobierzNazwe); // jedno zapytanie naraz
  print(await nazwy.toList());
}
// Oczekiwane wyjście:
//   pobieram 3
//   pobieram 1
//   pobieram 2
// [użytkownik3, użytkownik1, użytkownik2]
```

`asyncMap` wstrzymuje źródło na czas każdego `Future`, więc zachowuje kolejność, ale **nie przetwarza niczego współbieżnie** — to nie jest pula workerów. Jeśli chcesz kilku zapytań naraz, zbierz paczkę i użyj `.wait` (8.1).

### Własne przekształcenia

Najprostsza własna transformacja to funkcja `Stream<A> → Stream<B>` napisana jako generator `async*`. Stan (licznik, bufor) jest zwykłą zmienną lokalną — każda subskrypcja dostaje własny:

```dart
Stream<List<T>> wPaczkach<T>(Stream<T> zrodlo, int rozmiar) async* {
  var paczka = <T>[];
  await for (final element in zrodlo) {
    paczka.add(element);
    if (paczka.length == rozmiar) {
      yield paczka;
      paczka = <T>[];
    }
  }
  if (paczka.isNotEmpty) yield paczka; // ostatnia, niepełna
}

Future<void> main() async {
  print(await wPaczkach(Stream.fromIterable([1, 2, 3, 4, 5]), 2).toList());
}
// Oczekiwane wyjście:
// [[1, 2], [3, 4], [5]]
```

Jeśli chcesz używać jej w łańcuchu (`stream.transform(...)`), opakuj taką funkcję w `StreamTransformer.fromBind`:

```dart
import 'dart:async';

StreamTransformer<int, int> sumaNarastajaca() =>
    StreamTransformer.fromBind((zrodlo) async* {
      var suma = 0; // stan osobny dla każdego bind (każdej subskrypcji)
      await for (final v in zrodlo) {
        suma += v;
        yield suma;
      }
    });

Future<void> main() async {
  final t = sumaNarastajaca();
  print(await Stream.fromIterable([1, 2, 3]).transform(t).toList());
  print(await Stream.fromIterable([1, 2, 3]).transform(t).toList());
}
// Oczekiwane wyjście:
// [1, 3, 6]
// [1, 3, 6]
```

W starszym kodzie spotkasz `StreamTransformer.fromHandlers` ze stanem trzymanym w domknięciu fabryki. Uważaj: wtedy ten sam obiekt transformera użyty dla dwóch strumieni **dzieli stan** (druga lista wyszłaby `[7, 9, 12]`). Wersja z `async*` nie ma tego problemu.

---

## Cykl życia subskrypcji

`listen` zwraca `StreamSubscription`, czyli uchwyt do sterowania przepływem:

- `pause([Future? wznowPo])` — wstrzymuje dostarczanie. Dla strumieni single-subscription to sygnał dla producenta (generator `async*` staje na `yield`, kontroler dostaje `onPause`). Zdarzenia, które mimo to powstaną, są buforowane.
- `resume()` — wznawia (z bufora najpierw).
- `cancel()` — kończy subskrypcję na stałe; zwraca `Future`, który kończy się, gdy producent posprząta (np. wykona `finally`).
- parametr `cancelOnError: true` w `listen` — pierwszy błąd kończy subskrypcję (tak zachowuje się `await for`).

```dart
import 'dart:async';

Stream<int> licznik() async* {
  for (var i = 0; i < 5; i++) {
    print('  producent: yield $i');
    yield i;
  }
}

Future<void> main() async {
  final koniec = Completer<void>();
  late final StreamSubscription<int> sub;
  sub = licznik().listen((v) {
    print('odbiorca: $v');
    if (v == 1) {
      print('odbiorca: pauza');
      sub.pause(Future.pause(const Duration(milliseconds: 20)));
    }
  }, onDone: koniec.complete);
  await koniec.future;
}
// Oczekiwane wyjście:
//   producent: yield 0
// odbiorca: 0
//   producent: yield 1
// odbiorca: 1
// odbiorca: pauza
//   producent: yield 2
// odbiorca: 2
//   producent: yield 3
// odbiorca: 3
//   producent: yield 4
// odbiorca: 4
```

Podczas pauzy producent nie wyprodukował nic: stoi na `yield 1` i rusza dalej dopiero po wznowieniu (`pause` z argumentem sam wznawia subskrypcję, gdy podany Future się zakończy).

> **Pułapka:** `listen` bez `onError` to nie „ignorowanie błędów”. Zdarzenie błędu bez odbiorcy jest **nieobsłużonym błędem asynchronicznym** i kończy proces. Przy `listen` zawsze podawaj `onError` (albo używaj `await for` w `try`). Więcej w [8.3](03-async-errors.md).

> **We Flutterze:** `StreamBuilder` przerysowuje widżet przy każdym zdarzeniu strumienia — tak buduje się UI reagujący na dane na żywo (czat, lokalizacja, stan połączenia). Jeśli subskrybujesz strumień ręcznie (`listen` w stanie widżetu), **musisz** wywołać `cancel()` w `dispose()`, inaczej po zamknięciu ekranu callback dalej będzie działał i odwoływał się do nieistniejącego widżetu. Strumienie stanu współdzielone przez wiele widżetów są zwykle broadcast.

---

## Kilka źródeł naraz: łączenie strumieni

Dart nie ma instrukcji, która w pętli czekałaby na pierwsze zdarzenie z kilku źródeł. Strumienie łączy się w jeden i przetwarza jedną pętlą:

- `StreamGroup.merge([a, b])` z pakietu `async` (pub.dev, autorstwa zespołu Darta) — zdarzenia ze wszystkich źródeł w kolejności nadejścia;
- `Stream.multi` / własny `StreamController`, który subskrybuje kilka źródeł (tak to działa w środku — napiszesz to w ćwiczeniu 4);
- dla pojedynczego „kto pierwszy”: `Future.any([a.first, b.first])` (8.1).

Pakiet `async` ma też `StreamQueue` — kolejkę z metodą `next`, która pozwala pobierać elementy strumienia na żądanie (pull) — `await kolejka.next` zwraca kolejny element.

---

## Stream czy Future?

| | `Future<T>` | `Stream<T>` |
|--|------------|-------------|
| Wartości | dokładnie jedna (albo błąd) | zero lub więcej, potem „done” |
| Start | od razu przy wywołaniu | `async*` i kontrolery z `onListen` — przy subskrypcji |
| Odbiór | `await` | `await for`, `listen`, `toList`, `first`… |
| Anulowanie | brak | `subscription.cancel()` |
| Przykład | jedno zapytanie HTTP | wiersze pliku, kliknięcia, wiadomości WebSocket |

---

## Podsumowanie

- `Stream` wypycha zdarzenia (dane, błędy, done) do odbiorcy; `await for` wygląda jak zwykła pętla, ale `break` anuluje producenta i uruchamia jego `finally`.
- `async*` to zalecany producent: leniwy, zatrzymuje się na `yield` podczas pauzy i sprząta przy anulowaniu.
- `StreamController.add` nigdy nie blokuje i buforuje bez limitu — przeciwciśnienie trzeba obsłużyć (10.3). `onListen`/`onCancel` startują i zatrzymują produkcję.
- Single-subscription: jeden odbiorca, bufor. Broadcast: kopie dla wszystkich, zdarzenia bez odbiorców przepadają. Podziału pracy między odbiorców nie ma.
- `asyncMap` przetwarza po kolei; własne transformacje pisz jako funkcje `async*` (lub `StreamTransformer.fromBind`).
- `listen` bez `onError` może zakończyć proces; subskrypcje anuluj, gdy przestajesz słuchać.
- Kilka źródeł naraz — łączenie strumieni (`StreamGroup.merge` z pakietu `async` albo własny kontroler).

---

## Ćwiczenia

### Ćwiczenie 1: Kto co dostanie (Przewidź wynik)

```dart
import 'dart:async';

Future<void> main() async {
  final zwykly = StreamController<int>();
  final rozglos = StreamController<int>.broadcast();

  zwykly.add(1);
  rozglos.add(1);

  final z = <int>[], r = <int>[];
  zwykly.stream.listen(z.add);
  rozglos.stream.listen(r.add);

  zwykly.add(2);
  rozglos.add(2);
  await Future.wait([zwykly.close(), rozglos.close()]);
  print('zwykły: $z, broadcast: $r');
}
```

<details><summary>Odpowiedź</summary>

`zwykły: [1, 2], broadcast: [2]`

Kontroler single-subscription buforuje zdarzenia do pojawienia się odbiorcy, więc `1` czekało i zostało dostarczone. Broadcast nie buforuje: `1` dodane, gdy nikt nie słuchał, przepadło. To różnica między „kolejką z buforem” a „wyślij tylko temu, kto akurat słucha”.

</details>

### Ćwiczenie 2: Dwóch workerów (Znajdź błąd)

Programista przeniósł z innych języków wzorzec „dwóch workerów pobiera zadania z jednej kolejki”. Program kończy się błędem. Dlaczego i jak przetworzyć zadania, rozdzielając je naprzemiennie między dwa „workery”?

```dart nocheck
// Plik: bin/workery.dart — program kończy się błędem
import 'dart:async';

Future<void> main() async {
  final zadania = StreamController<int>();
  for (final nr in [1, 2]) {
    zadania.stream.listen((z) => print('worker $nr: zadanie $z'));
  }
  for (var z = 1; z <= 4; z++) {
    zadania.add(z);
  }
  await zadania.close();
}
```

<details><summary>Odpowiedź</summary>

`StreamController` tworzy strumień single-subscription — druga pętla wywołuje `listen` ponownie i dostaje `StateError: Stream has already been listened to.` Zmiana na `.broadcast()` nie pomoże: oba workery dostałyby **wszystkie** zadania. Strumień nie dzieli pracy między odbiorców. Rozdział trzeba zrobić jawnie, jednym odbiorcą:

```dart
import 'dart:async';

void worker(int nr, int zadanie) => print('worker $nr: zadanie $zadanie');

Future<void> main() async {
  final zadania = StreamController<int>();
  var nastepny = 0;
  final sub = zadania.stream.listen((z) {
    worker(nastepny + 1, z); // round-robin: 1, 2, 1, 2...
    nastepny = (nastepny + 1) % 2;
  });
  for (var z = 1; z <= 4; z++) {
    zadania.add(z);
  }
  await zadania.close();
  await sub.cancel();
}
// Oczekiwane wyjście:
// worker 1: zadanie 1
// worker 2: zadanie 2
// worker 1: zadanie 3
// worker 2: zadanie 4
```

Pamiętaj, że wszystko to wykonuje się na jednym wątku. Jeśli „worker” liczy coś ciężkiego, potrzebujesz isolate'ów (8.4).

</details>

### Ćwiczenie 3: Generator liczb (Przepisz idiomatycznie)

Poniższy producent działa, ale jest napisany „ręcznie”: kontroler, flaga zatrzymania, jawne `close` i czekanie na końcu `main`, żeby producent zdążył posprzątać. Przepisz `liczby` jako generator `async*` z tym samym wyjściem. Zwróć uwagę na to, czego w nowej wersji nie trzeba pisać.

```dart
import 'dart:async';

Stream<int> liczby(int od) {
  late final StreamController<int> kontroler;
  var aktywny = true;

  Future<void> produkuj() async {
    for (var i = od; aktywny; i++) {
      kontroler.add(i);
      await Future.pause(Duration.zero); // oddaj sterowanie odbiorcy
    }
    print('producent: sprzątam');
    await kontroler.close();
  }

  kontroler = StreamController<int>(
    onListen: produkuj,
    onCancel: () {
      aktywny = false;
    },
  );
  return kontroler.stream;
}

Future<void> main() async {
  await for (final v in liczby(5)) {
    print(v);
    if (v == 7) break;
  }
  // daj producentowi czas na sprzątanie
  await Future.pause(const Duration(milliseconds: 10));
}
// Oczekiwane wyjście:
// 5
// 6
// 7
// producent: sprzątam
```

<details><summary>Rozwiązanie</summary>

```dart
Stream<int> liczby(int od) async* {
  try {
    for (var i = od;; i++) {
      yield i;
    }
  } finally {
    print('producent: sprzątam');
  }
}

Future<void> main() async {
  await for (final v in liczby(5)) {
    print(v);
    if (v == 7) break;
  }
}
// Oczekiwane wyjście:
// 5
// 6
// 7
// producent: sprzątam
```

Znika kontroler, flaga `aktywny`, ręczne `close` i `onCancel`: `break` anuluje subskrypcję, generator kończy się na `yield`, a `finally` wykonuje się, **zanim** pętla w `main` pójdzie dalej (`await for` czeka na zakończenie anulowania). Niepotrzebne jest też czekanie na końcu `main`. Przy okazji wraca przeciwciśnienie: generator stoi na `yield`, dopóki odbiorca nie weźmie wartości.

</details>

### Ćwiczenie 4: Własny `merge` (Zadanie)

Napisz `Stream<T> polacz<T>(List<Stream<T>> zrodla)` — jeden strumień z kilku źródeł. Wymagania:

- zdarzenia danych i błędów ze wszystkich źródeł trafiają do wyniku w kolejności nadejścia;
- wynik zamyka się, gdy **wszystkie** źródła się zakończą;
- subskrypcja źródeł startuje dopiero przy `listen` na wyniku, a `cancel` na wyniku anuluje wszystkie źródła;
- pauza wyniku wstrzymuje wszystkie źródła (przeciwciśnienie).

Przetestuj na dwóch generatorach `async*` z różnymi opóźnieniami; drugi ma po drodze zgłosić błąd przez `yield* Stream.error(...)`.

Wskazówki: `StreamController<T>` z `onListen`, `onPause`, `onResume`, `onCancel`; licznik aktywnych źródeł; `Future.wait` na wynikach `cancel()`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';

Stream<T> polacz<T>(List<Stream<T>> zrodla) {
  late final StreamController<T> wynik;
  final subskrypcje = <StreamSubscription<T>>[];
  wynik = StreamController<T>(
    onListen: () {
      var aktywne = zrodla.length;
      for (final zrodlo in zrodla) {
        subskrypcje.add(zrodlo.listen(
          wynik.add,
          onError: wynik.addError,
          onDone: () {
            aktywne--;
            if (aktywne == 0) wynik.close();
          },
        ));
      }
    },
    onPause: () {
      for (final s in subskrypcje) {
        s.pause();
      }
    },
    onResume: () {
      for (final s in subskrypcje) {
        s.resume();
      }
    },
    onCancel: () => Future.wait([for (final s in subskrypcje) s.cancel()]),
  );
  return wynik.stream;
}

Stream<String> zrodlo(String nazwa, int ms, int ile, {int? bladPo}) async* {
  for (var i = 1; i <= ile; i++) {
    await Future.pause(Duration(milliseconds: ms));
    if (i == bladPo) {
      yield* Stream.error(FormatException('$nazwa: zła ramka'));
    }
    yield '$nazwa$i';
  }
}

Future<void> main() async {
  final polaczony = polacz([
    zrodlo('a', 40, 3),
    zrodlo('b', 100, 2, bladPo: 2),
  ]);
  try {
    await for (final v in polaczony) {
      print(v);
    }
  } on FormatException catch (e) {
    print('błąd: ${e.message}');
  }
}
// Oczekiwane wyjście:
// a1
// a2
// b1
// a3
// błąd: b: zła ramka
```

`await for` przerywa się na pierwszym błędzie i anuluje subskrypcję wyniku — `onCancel` anuluje wtedy oba źródła, więc `b2` już się nie pojawia. Gdybyś chciał przetwarzać dalej mimo błędów, użyj `listen` z `onError`. Gotową, przetestowaną wersję tej funkcji ma `StreamGroup.merge` z pakietu `async`.

</details>

---

**Następny moduł:** [Błędy w kodzie asynchronicznym](03-async-errors.md)
