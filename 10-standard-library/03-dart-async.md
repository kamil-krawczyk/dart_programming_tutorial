---
id: "10.3"
title: "dart:async — Timer, Zone i kontrola przepływu"
difficulty: "advanced"
section: "10-standard-library"
prerequisites:
  - "Błędy w kodzie asynchronicznym"
---

# 10.3 dart:async — Timer, Zone i kontrola przepływu

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Błędy w kodzie asynchronicznym](../08-async/03-async-errors.md)
- **Cele nauki:**
  1. Znać mapę biblioteki `dart:async` i wiedzieć, gdzie w samouczku omówiono każdy jej element
  2. Planować pracę w czasie przez `Timer` i `Timer.periodic`, pamiętając o anulowaniu
  3. Implementować przeciwciśnienie (backpressure) w producencie opartym na `StreamController`
  4. Rozdzielać stronę zapisu i odczytu strumienia (`StreamSink` / `Stream`)
  5. Rozumieć strefy (`Zone`): globalna obsługa błędów, wartości strefy, przechwytywanie `print` i timerów

---

## W pigułce

| Potrzeba | W Dart | Na co uważać |
|----------|--------|--------------|
| wywołaj raz po czasie | `Timer(d, f)` | `cancel()` zatrzymuje, `isActive` mówi, czy jeszcze coś zrobi |
| wywołuj cyklicznie | `Timer.periodic(d, (t) {...})` | callback dostaje timer i może sam się zatrzymać |
| poczekaj | `await Future.pause(d)` / `Future.delayed(d)` | nie blokuje wątku |
| strona zapisu / odczytu | `StreamSink<T>` / `Stream<T>` | dwie strony jednego `StreamController` |
| przeciwciśnienie | `onPause`/`onResume` + `isPaused` | `add` nie blokuje — trzeba je zaprogramować |
| wartości kontekstowe | `Zone.current[klucz]` | **bez** anulowania i terminów |
| globalny chwytacz błędów | `runZonedGuarded` | siatka bezpieczeństwa, nie sposób obsługi błędów |

Najważniejsza pułapka przy timerach: aktywny timer **utrzymuje proces przy życiu** — zapomniany `Timer.periodic` oznacza program, który nigdy się nie kończy, choć `main` dawno wrócił.

---

## Mapa `dart:async`

`Future` i `Stream` są dostępne bez importu (eksportuje je `dart:core`). Wszystko inne wymaga `import 'dart:async';`.

| Element | Do czego | Gdzie w samouczku |
|---------|----------|-------------------|
| `Future`, `Future.wait`, `.wait`, `Future.any`, `Future.pause`, `Future.syncValue`, `unawaited`, `ignore` | pojedyncze wyniki asynchroniczne | [8.1](../08-async/01-async-await.md) |
| `Completer` | Future kończony ręcznie (most z callbacków) | [8.1](../08-async/01-async-await.md) |
| `ParallelWaitError`, `AsyncError` | wszystkie wyniki i błędy z `.wait` | [8.1](../08-async/01-async-await.md) |
| `Stream`, `StreamController`, `StreamSubscription`, `StreamTransformer` | sekwencje zdarzeń | [8.2](../08-async/02-streams.md) |
| `TimeoutException`, `onError<E>`, `handleError` | błędy i limity czasu | [8.3](../08-async/03-async-errors.md) |
| `Timer`, `scheduleMicrotask` | planowanie pracy | ten moduł |
| `StreamSink`, `EventSink`, `onPause`/`onResume` | strona zapisu, przeciwciśnienie | ten moduł |
| `Zone`, `runZoned`, `runZonedGuarded`, `ZoneSpecification` | kontekst wykonania | ten moduł |

Rzeczy, których w `dart:async` brakuje (łączenie strumieni `StreamGroup`, `StreamQueue` do odczytu „na żądanie”, `CancelableOperation`), są w pakiecie `async` z pub.dev, rozwijanym przez zespół Darta.

---

## Timer

`Timer(d, callback)` wywoła `callback` raz po czasie `d`; `Timer.periodic(d, callback)` — co `d`, aż do `cancel()`. Callback dostaje obiekt timera, więc może zatrzymać się sam. `tick` mówi, ile okresów minęło, a `isActive` — czy timer jeszcze coś zrobi.

```dart
import 'dart:async';

void main() {
  final alarm = Timer(const Duration(milliseconds: 30), () => print('alarm!'));
  final zbedny = Timer(const Duration(milliseconds: 10), () => print('nigdy'));
  zbedny.cancel();
  print('zbędny aktywny: ${zbedny.isActive}');

  Timer.periodic(const Duration(milliseconds: 10), (t) {
    print('tik ${t.tick}');
    if (t.tick == 2) {
      t.cancel(); // jak ticker.Stop(); bez tego program nigdy by się nie skończył
      print('alarm aktywny: ${alarm.isActive}');
    }
  });
}
// Oczekiwane wyjście:
// zbędny aktywny: false
// tik 1
// tik 2
// alarm aktywny: true
// alarm!
```

`main` skończył się od razu, ale program działał, dopóki były aktywne timery — gdy ostatni wypalił, proces się zakończył.

Przydatne warianty:

- `Timer.run(f)` — wykonaj `f` w kolejnym zdarzeniu (to samo co `Timer(Duration.zero, f)`);
- `scheduleMicrotask(f)` — wykonaj `f` jako mikrozadanie, przed wszystkimi zdarzeniami (8.1). Rzadko potrzebne w kodzie aplikacji.

> **We Flutterze:** timer utworzony w stanie widżetu (odświeżanie co sekundę, odliczanie) musi zostać anulowany w `dispose()`. Inaczej callback dalej wywołuje `setState` na usuniętym widżecie. To ta sama zasada co z subskrypcjami strumieni (8.2).

---

## Przeciwciśnienie w `StreamController`

Z modułu [8.2](../08-async/02-streams.md) wiesz, że `controller.add` nie blokuje, a bufor kontrolera nie ma limitu. Jeśli producent nie zwraca uwagi na odbiorcę, wszystko trafia do pamięci:

```dart
import 'dart:async';

Future<void> main() async {
  final kontroler = StreamController<int>();
  var odebrane = 0;
  final sub = kontroler.stream.listen((_) => odebrane++);
  sub.pause(); // odbiorca nie nadąża

  for (var i = 0; i < 100000; i++) {
    kontroler.add(i); // nic nie blokuje — wszystko ląduje w buforze
  }
  print('kontroler wstrzymany: ${kontroler.isPaused}');
  print('dodano 100000, odebrano $odebrane');

  sub.resume();
  await kontroler.close();
  print('po wznowieniu odebrano $odebrane');
}
// Oczekiwane wyjście:
// kontroler wstrzymany: true
// dodano 100000, odebrano 0
// po wznowieniu odebrano 100000
```

Nic nie zatrzyma producenta automatycznie — musi **sam** sprawdzać `isPaused` i reagować na `onPause`/`onResume`. Wzorzec: produkuj w pętli z `await` (żeby oddawać sterowanie), przerwij pętlę, gdy kontroler jest wstrzymany, i wznów ją w `onResume`:

```dart
import 'dart:async';

Stream<int> licznik(int ile) {
  late final StreamController<int> kontroler;
  var i = 0;
  var produkuje = false;

  Future<void> produkuj() async {
    if (produkuje) return; // jedna pętla naraz
    produkuje = true;
    while (i < ile) {
      if (kontroler.isPaused) {
        print('  producent: wstrzymany po $i elementach');
        produkuje = false;
        return; // onResume uruchomi nas ponownie
      }
      kontroler.add(i++);
      await Future.pause(); // oddaj sterowanie pętli zdarzeń
    }
    await kontroler.close();
  }

  kontroler = StreamController<int>(
    onListen: produkuj,
    onResume: produkuj,
    onPause: () => print('  producent: dostałem onPause'),
  );
  return kontroler.stream;
}

Future<void> main() async {
  final koniec = Completer<void>();
  late final StreamSubscription<int> sub;
  sub = licznik(4).listen((v) {
    print('odbiorca: $v');
    if (v == 1) {
      print('odbiorca: pauza na 30 ms');
      sub.pause(Future.pause(const Duration(milliseconds: 30)));
    }
  }, onDone: koniec.complete);
  await koniec.future;
}
// Oczekiwane wyjście:
// odbiorca: 0
// odbiorca: 1
// odbiorca: pauza na 30 ms
//   producent: dostałem onPause
//   producent: wstrzymany po 2 elementach
// odbiorca: 2
// odbiorca: 3
```

Producent zatrzymał się z jednym elementem „w drodze” (dodanym tuż przed pauzą) i ruszył dalej po wznowieniu — bufor nie rośnie. Generator `async*` robi to samo automatycznie, dlatego jest pierwszym wyborem; `onPause`/`onResume` potrzebujesz, gdy dane przychodzą z callbacków (gniazdo sieciowe, czujnik) i źródło da się wstrzymać.

---

## `StreamSink` i `Stream` — dwie strony kontrolera

Przekazując funkcji tylko jedną stronę strumienia, ograniczasz, co może z nim zrobić: producent tylko dodaje, konsument tylko słucha. `StreamController` ma dwie takie strony: `controller.sink` (typ `StreamSink<T>`: `add`, `addError`, `addStream`, `close`) i `controller.stream` (typ `Stream<T>`: tylko subskrypcja).

```dart
import 'dart:async';

// Producent widzi tylko wejście — nie może słuchać ani podmienić strumienia
Future<void> produkuj(StreamSink<String> wyjscie) async {
  wyjscie.add('nagłówek');
  // addStream przelewa cały strumień i kończy się razem z nim
  await wyjscie.addStream(Stream.fromIterable(['wiersz 1', 'wiersz 2']));
  await wyjscie.close();
}

// Konsument widzi tylko wyjście — nie może nic dodać
Future<List<String>> konsumuj(Stream<String> wejscie) => wejscie.toList();

Future<void> main() async {
  final kontroler = StreamController<String>();
  final wynik = konsumuj(kontroler.stream);
  await produkuj(kontroler.sink);
  print(await wynik);
}
// Oczekiwane wyjście:
// [nagłówek, wiersz 1, wiersz 2]
```

W trakcie `addStream` nie wolno wołać `add` (dostaniesz `StateError`) — poczekaj na zakończenie `addStream`. Ten sam interfejs `StreamSink` mają m.in. `IOSink` przy zapisie plików i gniazd (moduł 10.4).

---

## Strefy (Zone)

Każdy kod Darta wykonuje się w jakiejś **strefie** — na początku w `Zone.root`. Strefa to kontekst, który **podróżuje razem z kodem asynchronicznym**: callback timera, kontynuacja po `await` czy mikrozadanie wykonują się w strefie, w której je zaplanowano. Dzięki temu strefa może:

1. przechwytywać nieobsłużone błędy asynchroniczne (`runZonedGuarded`);
2. przenosić wartości kontekstowe (`zoneValues`) — np. identyfikator żądania;
3. podmieniać podstawowe operacje: `print`, tworzenie timerów, planowanie mikrozadań (`ZoneSpecification`).

W kodzie aplikacji używasz stref rzadko, ale spotkasz je w `main` aplikacji Fluttera, w bibliotekach testowych i w serwerach.

### `runZonedGuarded` — siatka bezpieczeństwa

`runZonedGuarded(body, onError)` uruchamia `body` w nowej strefie; każdy błąd, który w tej strefie byłby nieobsłużony (z timera, z niezaawaitowanego Future, rzucony synchronicznie w `body`), trafia do `onError` zamiast kończyć proces.

```dart
import 'dart:async';

void obsluzZadanie(int nr) {
  // błąd w callbacku timera — żaden try/catch wokół tego wywołania go nie złapie
  Timer(Duration(milliseconds: nr * 10), () {
    if (nr == 2) throw StateError('zadanie $nr: zły stan');
    print('zadanie $nr ok');
  });
}

void main() {
  runZonedGuarded(
    () {
      for (final nr in [1, 2, 3]) {
        obsluzZadanie(nr);
      }
    },
    (blad, stos) => print('LOG: nieobsłużony błąd: $blad'),
  );
}
// Oczekiwane wyjście:
// zadanie 1 ok
// LOG: nieobsłużony błąd: Bad state: zadanie 2: zły stan
// zadanie 3 ok
```

Proces przeżył, a błąd jest zalogowany. Ale to tylko ostatnia linia obrony — `StateError` jest bugiem, który trzeba naprawić, a błędy spodziewane obsługuje się `try`/`catch` przy `await` (8.3).

> **Pułapka:** strefa z handlerem błędów jest **granicą błędów**. Future, który zakończy się błędem wewnątrz takiej strefy, nie przekaże go do kodu poza nią — błąd idzie do `onError`, a Future na zewnątrz **nigdy się nie kończy**. `await runZonedGuarded(() async { ... }, ...)` zawiśnie na zawsze, jeśli w środku poleci wyjątek. Nie próbuj więc przekazywać wyników przez granicę strefy chronionej; wynik i błędy obsłuż wewnątrz.

```dart
import 'dart:async';

Future<void> main() async {
  final wynik = runZonedGuarded(
    () async {
      await Future.pause();
      throw const FormatException('błąd w strefie');
    },
    (blad, _) => print('strefa: $blad'),
  );
  // Sprawdzamy, czy Future ze strefy się kończy — z limitem czasu
  final stan = await wynik!
      .then((_) => 'zakończony')
      .timeout(const Duration(milliseconds: 50), onTimeout: () => 'wisi');
  print('Future ze strefy: $stan');
}
// Oczekiwane wyjście:
// strefa: FormatException: błąd w strefie
// Future ze strefy: wisi
```

> **We Flutterze:** w `main` aplikacji spotkasz globalne handlery błędów (`FlutterError.onError` dla błędów frameworka, `PlatformDispatcher.instance.onError` dla błędów asynchronicznych; starsze projekty opakowują `runApp` w `runZonedGuarded`). Podpina się tam raportowanie awarii — reszta kodu nadal ma obsługiwać swoje błędy sama.

### Wartości strefy — kontekst bez anulowania

`runZoned(body, zoneValues: {...})` ustawia wartości dostępne przez `Zone.current[klucz]` w całym kodzie wywołanym z `body` — także po `await` i w timerach. Typowe zastosowania: identyfikator żądania, użytkownik, logger. Wartości nie trzeba przekazywać parametrem, ale strefa **nie niesie** sygnału anulowania ani terminów — anulowanie projektujesz osobno (8.1).

```dart
import 'dart:async';

const kluczZadania = #idZadania; // symbol jako klucz — nie zderzy się z kluczami innych bibliotek

void log(String tekst) => print('[${Zone.current[kluczZadania] ?? '-'}] $tekst');

Future<void> zapiszDoBazy() async {
  await Future.pause(const Duration(milliseconds: 5));
  log('zapis do bazy'); // nie dostaje id parametrem
}

Future<void> obsluzZadanie(String id) => runZoned(
      () async {
        log('start');
        await zapiszDoBazy();
        log('koniec');
      },
      zoneValues: {kluczZadania: id},
    );

Future<void> main() async {
  log('serwer gotowy');
  await [obsluzZadanie('req-1'), obsluzZadanie('req-2')].wait;
}
// Oczekiwane wyjście:
// [-] serwer gotowy
// [req-1] start
// [req-2] start
// [req-1] zapis do bazy
// [req-1] koniec
// [req-2] zapis do bazy
// [req-2] koniec
```

Dwa żądania przeplatają się na jednym wątku, a każde „widzi” swoje id. Używaj tego oszczędnie: niejawny kontekst utrudnia czytanie kodu, a jawny parametr jest zwykle lepszy.

### `ZoneSpecification` — podmiana `print` i timerów

Strefę można utworzyć z własną implementacją podstawowych operacji. Najczęstsze zastosowanie to testy: przechwycenie wydruków albo „sztuczny czas” (pakiet `fake_async` podmienia `createTimer`, żeby test z `Timer` o godzinie trwał milisekundy).

```dart
import 'dart:async';

List<String> przechwycWydruki(void Function() kod) {
  final wydruki = <String>[];
  runZoned(
    kod,
    zoneSpecification: ZoneSpecification(
      print: (self, parent, zone, linia) => wydruki.add(linia),
      // nie wołamy parent.print — nic nie trafia na konsolę
    ),
  );
  return wydruki;
}

void main() {
  final zebrane = przechwycWydruki(() {
    print('pierwsza');
    print('druga');
  });
  print('przechwycono: $zebrane');
}
// Oczekiwane wyjście:
// przechwycono: [pierwsza, druga]
```

Handler dostaje strefę rodzica (`parent`); gdy chcesz tylko coś dodać (prefiks, licznik), zwykle na końcu delegujesz do niej, np. `parent.print(zone, '[LOG] $linia')`.

---

## Podsumowanie

- `Timer` wywołuje callback raz, `Timer.periodic` cyklicznie; aktywny timer utrzymuje proces przy życiu — zawsze go anuluj.
- `StreamController.add` nie blokuje; przeciwciśnienie implementujesz przez `isPaused`, `onPause`, `onResume` (albo używasz `async*`).
- `controller.sink` (`StreamSink`) i `controller.stream` to strona zapisu i strona odczytu — przekazuj każdemu tylko tę, której potrzebuje.
- Strefa podróżuje z kodem asynchronicznym. `runZonedGuarded` to siatka bezpieczeństwa i miejsce na log, a nie sposób obsługi błędów; Future z chronionej strefy nie przekaże błędu na zewnątrz.
- `zoneValues` przenoszą kontekst przez kod asynchroniczny — bez anulowania i terminów.
- `ZoneSpecification` podmienia `print`, timery i mikrozadania — głównie w testach.
- Brakujące klocki (`StreamGroup`, `StreamQueue`, `CancelableOperation`) są w pakiecie `async`.

---

## Ćwiczenia

### Ćwiczenie 1: Wyścig timerów (Przewidź wynik)

```dart
import 'dart:async';

void main() {
  var licznik = 0;
  final t = Timer.periodic(const Duration(milliseconds: 10), (_) => licznik++);
  Timer(const Duration(milliseconds: 35), () {
    t.cancel();
    print('licznik: $licznik, tick: ${t.tick}');
  });
  scheduleMicrotask(() => print('mikrozadanie: $licznik'));
  print('main: $licznik');
}
```

<details><summary>Odpowiedź</summary>

```text
main: 0
mikrozadanie: 0
licznik: 3, tick: 3
```

Kod synchroniczny `main` wykonuje się pierwszy, potem mikrozadanie (przed jakimkolwiek zdarzeniem), a timery dopiero później. Do 35 ms timer okresowy wypalił w 10, 20 i 30 ms. Program kończy się po anulowaniu — nie ma już aktywnych timerów.

</details>

### Ćwiczenie 2: Program, który się nie kończy (Znajdź błąd)

Programista napisał monitor, który co 10 ms sprawdza stan, a po 3 sprawdzeniach wypisuje raport. Raport się pojawia, ale program nigdy się nie kończy, choć `main` dawno wrócił — w wielu środowiskach powrót z `main` zakończyłby program. Dlaczego? Popraw.

```dart nocheck
// Plik: bin/monitor.dart — program nigdy się nie kończy
import 'dart:async';

void main() {
  final pomiary = <int>[];
  Timer.periodic(const Duration(milliseconds: 10), (t) {
    pomiary.add(t.tick);
    if (pomiary.length == 3) {
      print('raport: $pomiary');
    }
  });
}
```

<details><summary>Odpowiedź</summary>

Powrót z `main` nie kończy procesu: w Darcie proces żyje, dopóki są aktywne timery — a timer okresowy bez `cancel()` jest aktywny zawsze. Trzeba go zatrzymać (z wnętrza callbacku, bo dostajesz w nim obiekt timera):

```dart
import 'dart:async';

void main() {
  final pomiary = <int>[];
  Timer.periodic(const Duration(milliseconds: 10), (t) {
    pomiary.add(t.tick);
    if (pomiary.length == 3) {
      t.cancel();
      print('raport: $pomiary');
    }
  });
}
// Oczekiwane wyjście:
// raport: [1, 2, 3]
```

</details>

### Ćwiczenie 3: Id żądania w logach (Przepisz idiomatycznie)

Poniższy kod przeciąga mapę `kontekst` przez każdą funkcję tylko po to, żeby logger znał identyfikator zamówienia. Przepisz go z wartościami strefy tak, aby ani `zapisz`, ani `loguj` nie dostawały identyfikatora parametrem. Wyjście ma pozostać takie samo.

```dart
void loguj(Map<String, String> kontekst, String msg) =>
    print('[${kontekst['id']}] $msg');

Future<void> zapisz(Map<String, String> kontekst) async {
  await Future.pause(const Duration(milliseconds: 5));
  loguj(kontekst, 'zapisano');
}

Future<void> main() async {
  final kontekst = {'id': 'zam-42'};
  loguj(kontekst, 'przyjęto zamówienie');
  await zapisz(kontekst);
}
// Oczekiwane wyjście:
// [zam-42] przyjęto zamówienie
// [zam-42] zapisano
```

<details><summary>Rozwiązanie</summary>

```dart
import 'dart:async';

const kluczId = #kluczId;

void loguj(String msg) => print('[${Zone.current[kluczId]}] $msg');

Future<void> zapisz() async {
  await Future.pause(const Duration(milliseconds: 5));
  loguj('zapisano');
}

Future<void> main() async {
  await runZoned(() async {
    loguj('przyjęto zamówienie');
    await zapisz();
  }, zoneValues: {kluczId: 'zam-42'});
}
// Oczekiwane wyjście:
// [zam-42] przyjęto zamówienie
// [zam-42] zapisano
```

Co się zmieniło: kontekst nie jest już parametrem każdej funkcji — wartość „dziedziczy” cały kod uruchomiony w strefie, łącznie z kontynuacjami po `await`. Wygodne, ale niewidoczne w sygnaturach; przy dwóch–trzech funkcjach jawny parametr bywa czytelniejszy. Strefa nie niesie też sygnału anulowania.

</details>

### Ćwiczenie 4: Debounce dla pola wyszukiwania (Zadanie)

Napisz `Stream<T> debounce<T>(Stream<T> zrodlo, Duration cisza)`, który przepuszcza wartość dopiero wtedy, gdy przez czas `cisza` nie przyszła następna (typowe przy wyszukiwaniu podczas pisania). Wymagania:

- subskrypcja źródła startuje przy `listen` na wyniku;
- każda nowa wartość anuluje poprzedni `Timer` i uruchamia nowy;
- po zakończeniu źródła oczekująca wartość jest wysyłana od razu, a wynik się zamyka;
- błędy źródła przechodzą dalej;
- `cancel` na wyniku anuluje subskrypcję źródła **i** timer (inaczej program nie zakończy się od razu albo wyśle wartość do nikogo).

| Źródło (co 10 ms: `a`, `ab`, `abc`; 100 ms ciszy; `abcd`), cisza 40 ms | Wynik |
|------|-------|
| pełne źródło | `[abc, abcd]` |
| `.first` z wyniku | `abc`, a źródło zostaje anulowane |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';

Stream<T> debounce<T>(Stream<T> zrodlo, Duration cisza) {
  late final StreamController<T> wynik;
  StreamSubscription<T>? sub;
  Timer? timer;
  (T,)? oczekujaca; // rekord jednoelementowy: odróżnia „brak” od wartości null

  void wyslijOczekujaca() {
    final o = oczekujaca;
    if (o != null) {
      oczekujaca = null;
      wynik.add(o.$1);
    }
  }

  wynik = StreamController<T>(
    onListen: () {
      sub = zrodlo.listen(
        (v) {
          oczekujaca = (v,);
          timer?.cancel();
          timer = Timer(cisza, wyslijOczekujaca);
        },
        onError: wynik.addError,
        onDone: () {
          timer?.cancel();
          wyslijOczekujaca();
          wynik.close();
        },
      );
    },
    onCancel: () {
      timer?.cancel();
      return sub?.cancel();
    },
  );
  return wynik.stream;
}

Stream<String> wpisywanie() async* {
  try {
    for (final tekst in ['a', 'ab', 'abc']) {
      yield tekst;
      await Future.pause(const Duration(milliseconds: 10));
    }
    await Future.pause(const Duration(milliseconds: 100));
    yield 'abcd';
  } finally {
    print('  źródło zamknięte');
  }
}

Future<void> main() async {
  const cisza = Duration(milliseconds: 40);
  print(await debounce(wpisywanie(), cisza).toList());
  print(await debounce(wpisywanie(), cisza).first);
}
// Oczekiwane wyjście:
//   źródło zamknięte
// [abc, abcd]
//   źródło zamknięte
// abc
```

Rekord `(T,)` pozwala odróżnić „brak oczekującej wartości” od oczekującej wartości `null`, gdy `T` jest typem nullable. Przy `.first` wynik jest anulowany po pierwszym elemencie, `onCancel` zatrzymuje timer i anuluje źródło — generator kończy się na `yield` i wykonuje `finally`. We Flutterze ten sam mechanizm (zwykle z gotowej biblioteki) ogranicza liczbę zapytań wysyłanych podczas pisania w polu wyszukiwania.

</details>

---

**Następny moduł:** [dart:io — pliki, procesy i sieć](04-dart-io.md)
