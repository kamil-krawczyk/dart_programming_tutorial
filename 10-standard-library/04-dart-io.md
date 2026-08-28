---
id: "10.4"
title: "dart:io — pliki, procesy i sieć"
difficulty: "advanced"
section: "10-standard-library"
prerequisites:
  - "Strumienie (Stream) i async*"
  - "Błędy w kodzie asynchronicznym"
  - "Isolate'y — prawdziwa równoległość"
---

# 10.4 dart:io — pliki, procesy i sieć

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Strumienie (Stream) i async*](../08-async/02-streams.md), [Błędy w kodzie asynchronicznym](../08-async/03-async-errors.md), [Isolate'y — prawdziwa równoległość](../08-async/04-isolates.md)
- **Cele nauki:**
  1. Pisać narzędzia wiersza poleceń: argumenty, kod wyjścia, `stdout`/`stderr`, pliki czytane strumieniowo.
  2. Rozumieć, dlaczego operacje `...Sync` i `sleep` blokują cały isolate, a nie tylko jeden wątek czy zadanie.
  3. Rozpoznawać błędy plikowe po typie (`PathNotFoundException`, `PathAccessException`) i uruchamiać procesy bez zakleszczeń.
  4. Budować serwer HTTP, który obsługuje żądania współbieżnie, i protokół TCP z poprawnym podziałem na ramki.

---

## W pigułce

| Zadanie | W Dart (`dart:io`) | Na co uważać |
|---------|--------------------|--------------|
| Argumenty programu | `void main(List<String> args)` | Lista **nie** zawiera nazwy programu. |
| Kod wyjścia | `exitCode = 2` (lepiej) / `exit(2)` | `exit` kończy proces natychmiast i pomija `finally`. |
| Cały plik naraz | `File(p).readAsString()`, `writeAsString()` | Wersje `...Sync` blokują cały isolate. |
| Duży plik po liniach | `openRead().transform(utf8.decoder).transform(const LineSplitter())` | Błąd otwarcia pojawia się dopiero przy pierwszym odczycie strumienia. |
| Brak pliku / brak uprawnień | `on PathNotFoundException` / `on PathAccessException` | Nie sprawdzaj `exists()` przed operacją (TOCTOU). |
| Uruchomienie procesu | `Process.run(...)` / `Process.start(...)` | Przy `start` odczytaj do końca `stdout` i `stderr`, inaczej dziecko może się zablokować. |
| Serwer i klient HTTP | `HttpServer.bind`, `HttpClient` / `package:shelf`, `package:http` | `await for` po żądaniach obsługuje je **po kolei**. |
| Gniazda TCP | `ServerSocket.bind`, `Socket.connect` | TCP to strumień bajtów, nie wiadomości — potrzebujesz ramek. |
| Pauza | `await Future.delayed(...)` | **Nie** `sleep` — ten zatrzymuje cały isolate. |

Najważniejsza rzecz do zapamiętania: w Darcie wywołanie synchroniczne zatrzymuje **cały isolate**, czyli wszystkie timery, wszystkie obsługiwane żądania i wszystkie `Future`. Jeśli przywykłeś do środowisk, w których blokujące wywołanie zatrzymuje tylko jeden wątek, a reszta pracuje dalej, tutaj tak nie jest. Dlatego prawie każda operacja ma dwie wersje: asynchroniczną (`readAsString`) i synchroniczną (`readAsStringSync`).

`dart:io` działa na wszystkich platformach natywnych: w CLI, na serwerze, w aplikacjach Fluttera na Androida, iOS i desktop. **Nie** działa na webie.

---

## 1. Program wiersza poleceń

Argumenty dostajesz jako parametr `main`, bez nazwy programu (pierwszy element to już pierwszy argument). Kod wyjścia ustawiasz zmienną globalną `exitCode`. Program kończy się wtedy normalnie: wykonują się bloki `finally` i dopisują się bufory `stdout`. `exit(n)` kończy proces **natychmiast**, bez żadnego sprzątania.

```dart
import 'dart:io';

/// Zwraca kod wyjścia — łatwo to przetestować bez kończenia procesu.
int uruchom(List<String> args) {
  if (args.isEmpty) {
    stderr.writeln('użycie: raport <plik>...'); // komunikaty błędów → stderr
    return 64; // EX_USAGE, jak w sysexits.h
  }
  for (final a in args) {
    stdout.writeln('przetwarzam $a');
  }
  return 0;
}

void main(List<String> args) {
  print('bez argumentów → kod ${uruchom([])}');
  // Na potrzeby przykładu podstawiamy argumenty, gdy ich nie podano.
  exitCode = uruchom(args.isEmpty ? ['styczen.csv', 'luty.csv'] : args);
}
// Oczekiwane wyjście:
// bez argumentów → kod 64
// przetwarzam styczen.csv
// przetwarzam luty.csv
```

Do parsowania flag (`--verbose`, `-o plik`) służy `package:args` (pakiety omawia moduł [9.1](../09-libraries/01-libraries-packages.md)).

```dart
import 'dart:io';

void main() {
  try {
    print('przed exit');
    exit(0); // proces kończy się tutaj
  } finally {
    print('finally — to się NIE wypisze');
  }
}
// Oczekiwane wyjście:
// przed exit
```

> **Pułapka:** odruch „błąd → `exit(1)`” działa, ale pomija `finally` i nie czeka na niezakończone operacje asynchroniczne (np. zapis do pliku przez `IOSink`). W kodzie asynchronicznym ustaw `exitCode = 1` i pozwól `main` się zakończyć. `exit` zostaw na sytuacje, gdy naprawdę trzeba przerwać wszystko.

`stdout` i `stderr` to `IOSink`: mają `write`, `writeln` i `writeAll`. `print` pisze na `stdout`. Linię z klawiatury czyta `stdin.readLineSync()`, który zwraca `null` na końcu wejścia. Blokuje on isolate, co w prostym CLI nie przeszkadza.

---

## 2. Pliki

`File('ścieżka')` to sama ścieżka: utworzenie obiektu nie dotyka dysku. Operacje zwracają `Future`, a ich wersje `...Sync` zwracają wynik bezpośrednio.

```dart
import 'dart:io';

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('demo_');
  final plik = File('${katalog.path}/notatki.txt');

  await plik.writeAsString('pierwsza\ndruga\n'); // nadpisuje cały plik
  await plik.writeAsString('trzecia\n', mode: FileMode.append);

  print(await plik.readAsLines());
  print('rozmiar: ${await plik.length()} B');

  final bajty = await plik.readAsBytes(); // Uint8List — surowe bajty
  print('pierwszy bajt: ${bajty.first} (${String.fromCharCode(bajty.first)})');

  await for (final wpis in katalog.list()) {
    print('w katalogu: ${wpis.uri.pathSegments.last} (${wpis is File ? 'plik' : 'inne'})');
  }

  await katalog.delete(recursive: true); // usuwa katalog z zawartością
  print('istnieje po usunięciu: ${await katalog.exists()}');
}
// Oczekiwane wyjście:
// [pierwsza, druga, trzecia]
// rozmiar: 23 B
// pierwszy bajt: 112 (p)
// w katalogu: notatki.txt (plik)
// istnieje po usunięciu: false
```

Ścieżki skleja się tu interpolacją. W prawdziwym kodzie wieloplatformowym używa się `package:path` (`p.join(a, b)`), który zna separator i reguły ścieżek danej platformy.

### Duże pliki: strumieniowo

`readAsString` wczytuje wszystko do pamięci. Plik z milionem linii czytaj strumieniem bajtów, dekodując UTF-8 i dzieląc na linie w locie. Zapis buforowany daje `openWrite()`, który zwraca `IOSink` (bufor zapisu). Na końcu **musisz** wywołać `await sink.close()`. Bez tego część danych może nie trafić na dysk — bufor nie zostanie opróżniony.

```dart
import 'dart:convert';
import 'dart:io';

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('log_');
  final log = File('${katalog.path}/app.log');

  final zapis = log.openWrite();
  for (var i = 1; i <= 1000; i++) {
    zapis.writeln(i % 100 == 0 ? 'ERROR wpis $i' : 'INFO wpis $i');
  }
  await zapis.close(); // flush + zamknięcie deskryptora

  var bledy = 0;
  final linie = log
      .openRead() // Stream<List<int>>, kawałki po 64 KB
      .transform(utf8.decoder)
      .transform(const LineSplitter());
  await for (final linia in linie) {
    if (linia.startsWith('ERROR')) bledy++;
  }
  print('błędów: $bledy');

  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// błędów: 10
```

### Sync czy async?

Dokumentacja `File` mówi wprost: jeśli nie masz konkretnego powodu, wybieraj wersję asynchroniczną. Konkretne powody to: krótki skrypt CLI, który i tak nic innego nie robi, albo kod wykonywany w osobnym isolate'ie. W serwerze, aplikacji Fluttera i każdym programie z timerami lub wieloma zadaniami naraz wywołanie `...Sync` zatrzymuje wszystko.

To samo dotyczy `sleep` z `dart:io`. Wygląda jak zwykła pauza, ale zamraża cały isolate:

```dart
import 'dart:async';
import 'dart:io';

Future<void> main() async {
  var tyki = 0;
  var timer = Timer.periodic(const Duration(milliseconds: 10), (_) => tyki++);
  sleep(const Duration(milliseconds: 100)); // blokuje isolate
  timer.cancel();
  print('podczas sleep: $tyki tyknięć');

  tyki = 0;
  timer = Timer.periodic(const Duration(milliseconds: 10), (_) => tyki++);
  await Future<void>.delayed(const Duration(milliseconds: 100)); // oddaje sterowanie
  timer.cancel();
  print('podczas Future.delayed timer działał: ${tyki > 5}');
}
// Oczekiwane wyjście:
// podczas sleep: 0 tyknięć
// podczas Future.delayed timer działał: true
```

> **Pułapka:** `sleep`, `readAsStringSync`, `Process.runSync` i `stdin.readLineSync` w handlerze HTTP sprawiają, że **wszyscy** klienci czekają, a nie tylko ten, którego żądanie obsługujesz. Serwer nie ma osobnego wątku na żądanie, który mógłby się zablokować w izolacji.

> **We Flutterze:** aplikacja ma jeden isolate UI. `readAsStringSync` na dużym pliku w `build()` albo w obsłudze przycisku oznacza zamrożony ekran. Zawsze używaj wersji `Future` (i `FutureBuilder`/stanu), a ciężkie parsowanie przenieś do `Isolate.run`.

---

## 3. Błędy plikowe po typie

Każdy błąd systemu plików to `FileSystemException` z polami `message`, `path` i `osError` (kod `errno`). Od Darta 3.0 najczęstsze przypadki mają własne podklasy, więc nie musisz porównywać numerów `errno`:

| Sytuacja | Dart |
|----------|------|
| plik lub katalog nie istnieje (`ENOENT`) | `on PathNotFoundException` |
| brak uprawnień (`EACCES`) | `on PathAccessException` |
| ścieżka już istnieje (`EEXIST`) | `on PathExistsException` |
| pozostałe | `on FileSystemException` (np. `ENOTDIR`, `ENOSPC`) |

```dart
import 'dart:io';

Future<String> wczytajKonfiguracje(String sciezka) async {
  try {
    return await File(sciezka).readAsString();
  } on PathNotFoundException {
    return '{}'; // brak pliku = konfiguracja domyślna
  } on PathAccessException catch (e) {
    throw StateError('brak uprawnień do ${e.path}');
  }
}

Future<void> main() async {
  print(await wczytajKonfiguracje('/nie/ma/takiego/pliku.json'));

  final katalog = await Directory.systemTemp.createTemp('err_');
  final plik = File('${katalog.path}/blokada.lock')..writeAsStringSync('pid');
  try {
    // exclusive: true = O_CREAT|O_EXCL — przydatne do plików blokad
    await plik.create(exclusive: true);
  } on PathExistsException catch (e) {
    print('${e.runtimeType}: ${e.message}');
  }

  try {
    await File('/nie/ma/takiego/pliku.json').readAsString();
  } on FileSystemException catch (e) {
    // message to krótki opis; szczegóły są w osError.
    print('${e.message} | errno=${e.osError?.errorCode}');
  }
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// {}
// PathExistsException: Cannot create file
// Cannot open file | errno=2
```

Nie sprawdzaj `exists()` przed otwarciem pliku. Między sprawdzeniem a odczytem plik może zniknąć (TOCTOU). Spróbuj operacji i obsłuż wyjątek.

---

## 4. Procesy

`Process.run(program, argumenty)` uruchamia program **bez powłoki**. Argumenty trafiają do programu bez interpretacji, więc nie ma ryzyka wstrzyknięcia poleceń. Gdy potrzebujesz potoków albo `*`, uruchom jawnie `sh -c` albo użyj `runInShell: true`.

```dart
import 'dart:io';

Future<void> main() async {
  final ok = await Process.run('echo', ['Witaj', r'$HOME']); // bez powłoki: $HOME dosłownie
  // stdout ma typ dynamic: String (domyślnie) albo bajty, gdy stdoutEncoding: null.
  print('kod ${ok.exitCode}: ${(ok.stdout as String).trim()}');

  final zly = await Process.run('sh', ['-c', 'echo "problem" >&2; exit 3']);
  print('kod ${zly.exitCode}, stderr: ${(zly.stderr as String).trim()}');

  // Proces zabity sygnałem ma UJEMNY kod: -numer sygnału (SIGKILL = 9).
  final zabity = await Process.run('sh', ['-c', r'kill -9 $$']);
  print('zabity: ${zabity.exitCode}');

  try {
    await Process.run('program-ktorego-nie-ma', []);
  } on ProcessException catch (e) {
    print('ProcessException: ${e.executable}');
  }
}
// Oczekiwane wyjście:
// kod 0: Witaj $HOME
// kod 3, stderr: problem
// zabity: -9
// ProcessException: program-ktorego-nie-ma
```

Na macOS od Darta 3.14 i na Windows `PATH` z parametru `environment` jest ignorowany przy szukaniu programu. Dokumentacja zaleca podawanie **ścieżki bezwzględnej** do programu, gdy działasz poza zwykłym środowiskiem powłoki.

### `Process.start` — strumienie i potoki

`Process.start` zwraca działający proces ze strumieniami `stdout`, `stderr` i ujściem `stdin`. Obowiązują dwie zasady, wspólne dla każdej pracy z potokami procesu potomnego:

1. **Odczytaj do końca oba strumienie**, `stdout` i `stderr`. Jeśli dziecko zapełni bufor potoku `stderr`, którego nikt nie czyta, zablokuje się, a `exitCode` nigdy się nie zakończy. Niepotrzebny strumień opróżnij przez `drain()`.
2. `exitCode` może się zakończyć, zanim przetworzysz całe wyjście. Czekaj również na koniec strumieni.

```dart
import 'dart:convert';
import 'dart:io';

Future<void> main() async {
  final proces = await Process.start('sort', ['-r']);

  // Piszemy do stdin dziecka i zamykamy (EOF).
  proces.stdin
    ..writeln('gruszka')
    ..writeln('ananas')
    ..writeln('jabłko');
  await proces.stdin.close();

  final bledy = proces.stderr.transform(utf8.decoder).join(); // czytamy też stderr
  final wynik = await proces.stdout
      .transform(utf8.decoder)
      .transform(const LineSplitter())
      .toList();
  final kod = await proces.exitCode;

  print('kod: $kod, linie: $wynik, stderr: "${await bledy}"');
}
// Oczekiwane wyjście:
// kod: 0, linie: [jabłko, gruszka, ananas], stderr: ""
```

---

## 5. Serwer HTTP

`HttpServer` to `Stream<HttpRequest>`. Odpowiedź piszesz do `request.response` i **zamykasz** ją (`close()`). Bez tego klient czeka w nieskończoność.

### Pułapka: `await for` obsługuje żądania po kolei

Wiele serwerów HTTP uruchamia każde żądanie w osobnym wątku. W Darcie wszystko dzieje się w jednym isolate'ie, a współbieżność zależy od tego, **jak konsumujesz strumień**. Pętla `await for` nie pobierze następnego żądania, dopóki ciało pętli się nie zakończy. Jeśli handler czeka na bazę danych, kolejni klienci stoją w kolejce. `listen` wywołuje handler dla każdego żądania od razu, a handlery przeplatają się na swoich `await`.

```dart
import 'dart:io';

Future<void> handler(HttpRequest zadanie) async {
  await Future<void>.delayed(const Duration(milliseconds: 300)); // np. zapytanie do bazy
  zadanie.response.write('ok');
  await zadanie.response.close();
}

Future<int> czterejKlienci(int port) async {
  final klient = HttpClient();
  final zegar = Stopwatch()..start();
  await Future.wait([
    for (var i = 0; i < 4; i++)
      klient
          .get('127.0.0.1', port, '/')
          .then((z) => z.close())
          .then((o) => o.drain<void>()),
  ]);
  klient.close();
  return zegar.elapsedMilliseconds;
}

Future<void> main() async {
  final a = await HttpServer.bind(InternetAddress.loopbackIPv4, 0); // port 0 = dowolny wolny
  () async {
    await for (final z in a) {
      await handler(z); // kolejne żądanie dopiero po zakończeniu tego
    }
  }();
  print('await for: ${await czterejKlienci(a.port)} ms');
  await a.close(force: true);

  final b = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  b.listen(handler); // handler startuje dla każdego żądania od razu
  print('listen:    ${await czterejKlienci(b.port)} ms');
  await b.close(force: true);
}
// Przykładowe wyjście (4 × 300 ms po kolei vs. równolegle):
// await for: 1215 ms
// listen:    308 ms
```

### Pełny przykład: routing, stan i klient

Poniższy serwer ma licznik odwiedzin. W serwerze wielowątkowym licznik współdzielony przez handlery wymagałby muteksu albo operacji atomowej. Tutaj **nie** wymaga: wszystkie handlery działają w jednym isolate'ie, a `licznik++` nie zawiera `await`, więc nic nie może mu przerwać (moduł [8.4](../08-async/04-isolates.md), sekcja o wyścigach).

```dart
import 'dart:convert';
import 'dart:io';

Future<HttpServer> uruchomSerwer() async {
  final serwer = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  var licznik = 0;

  serwer.listen((zadanie) async {
    final odp = zadanie.response;
    switch ((zadanie.method, zadanie.uri.path)) {
      case ('GET', '/'):
        licznik++;
        odp.write('Witaj! Odwiedziny nr $licznik');
      case ('GET', '/zdrowie'):
        odp.headers.contentType = ContentType.json;
        odp.write(jsonEncode({'status': 'ok', 'odwiedziny': licznik}));
      case (_, '/'):
        odp.statusCode = HttpStatus.methodNotAllowed;
      default:
        odp.statusCode = HttpStatus.notFound;
        odp.write('Nie znaleziono');
    }
    await odp.close();
  });
  return serwer;
}

Future<void> main() async {
  final serwer = await uruchomSerwer();
  final klient = HttpClient()..connectionTimeout = const Duration(seconds: 5);

  for (final (metoda, sciezka) in [
    ('GET', '/'),
    ('GET', '/'),
    ('GET', '/zdrowie'),
    ('POST', '/'),
    ('GET', '/admin'),
  ]) {
    final uri = Uri.http('127.0.0.1:${serwer.port}', sciezka);
    final zadanie = await klient.openUrl(metoda, uri);
    final odpowiedz = await zadanie.close();
    final tresc = await odpowiedz.transform(utf8.decoder).join();
    print('$metoda $sciezka → ${odpowiedz.statusCode} $tresc');
  }

  klient.close();
  await serwer.close();
}
// Oczekiwane wyjście:
// GET / → 200 Witaj! Odwiedziny nr 1
// GET / → 200 Witaj! Odwiedziny nr 2
// GET /zdrowie → 200 {"status":"ok","odwiedziny":2}
// POST / → 405
// GET /admin → 404 Nie znaleziono
```

`HttpClient` nie ma domyślnego limitu czasu połączenia (`connectionTimeout` jest `null`), więc zawieszony serwer może trzymać klienta w nieskończoność. Ustaw go albo opakuj cały `Future` w `.timeout(...)`. W aplikacjach zamiast `HttpClient` zwykle używa się `package:http` (`http.get(uri)`). Ma prostsze API, działa też na webie i łatwo go podmienić w testach. Serwery buduje się na `package:shelf` (handler `Request → Response` + middleware) albo na frameworkach zbudowanych na nim.

### Wiele rdzeni: `shared: true` i isolate'y

Jeden isolate to jeden rdzeń. Handler, który liczy coś przez 300 ms, zatrzymuje cały serwer. Runtime nie rozkłada pracy na rdzenie sam. Uruchamiasz kilka isolate'ów, z których każdy wiąże ten sam port z `shared: true`, a system rozdziela między nie połączenia.

```dart
import 'dart:convert';
import 'dart:io';
import 'dart:isolate';

var licznik = 0; // osobny w KAŻDYM isolate'ie!

Future<void> serwuj((int, int) parametry) async {
  final (id, port) = parametry;
  final serwer = await HttpServer.bind(InternetAddress.loopbackIPv4, port, shared: true);
  serwer.listen((z) {
    licznik++;
    final zegar = Stopwatch()..start();
    while (zegar.elapsedMilliseconds < 200) {} // praca CPU blokuje tylko ten isolate
    z.response.write('isolate $id, odwiedziny nr $licznik');
    z.response.close();
  });
}

Future<void> main() async {
  // Pierwszy serwer wybiera wolny port; pozostałe dołączają do niego.
  final glowny = await HttpServer.bind(InternetAddress.loopbackIPv4, 0, shared: true);
  final port = glowny.port;
  await glowny.close();
  final workery = [for (var i = 0; i < 4; i++) await Isolate.spawn(serwuj, (i, port))];
  await Future<void>.delayed(const Duration(milliseconds: 100));

  final klient = HttpClient();
  final zegar = Stopwatch()..start();
  final odpowiedzi = await Future.wait([
    for (var i = 0; i < 8; i++)
      klient
          .get('127.0.0.1', port, '/')
          .then((z) => z.close())
          .then((o) => o.transform(utf8.decoder).join()),
  ]);
  print('8 × 200 ms CPU na 4 isolate\'ach: ${zegar.elapsedMilliseconds} ms');
  odpowiedzi.forEach(print);

  klient.close();
  for (final w in workery) {
    w.kill();
  }
}
// Przykładowe wyjście (przydział połączeń zależy od systemu):
// 8 × 200 ms CPU na 4 isolate'ach: 430 ms
// isolate 2, odwiedziny nr 1
// isolate 0, odwiedziny nr 1
// isolate 3, odwiedziny nr 1
// isolate 1, odwiedziny nr 1
// isolate 2, odwiedziny nr 2
// isolate 0, odwiedziny nr 2
// isolate 3, odwiedziny nr 2
// isolate 1, odwiedziny nr 2
```

Zauważ „odwiedziny nr 1” cztery razy. Zmienne globalne są osobne w każdym isolate'ie, więc licznik z poprzedniego przykładu po przeskalowaniu na rdzenie **przestaje być globalny**. Wspólny stan serwera wielordzeniowego trzymasz poza procesem (baza danych, Redis) albo w jednym isolate'ie-właścicielu, do którego pozostałe wysyłają wiadomości.

---

## 6. Gniazda TCP i ramkowanie

`ServerSocket.bind` nasłuchuje, a `Socket.connect` łączy się z serwerem. `Socket` jest jednocześnie `Stream<Uint8List>` (dane przychodzące) i `IOSink` (dane wychodzące). Nie czytasz do własnego bufora w pętli. Dostajesz strumień **kawałków** (chunks), których granice wyznacza sieć, a nie nadawca.

> **Pułapka:** jeden `write('ping')` po stronie klienta nie oznacza jednego zdarzenia w `listen` po stronie serwera. Dwie wiadomości mogą przyjść w jednym kawałku, a jedna może zostać rozcięta, nawet w środku wielobajtowego znaku UTF-8. Potrzebujesz **ramkowania** (framing): separatora linii albo prefiksu długości.

Najprostsze ramkowanie to linie: `socket.transform(utf8.decoder).transform(const LineSplitter())` (dekoder UTF-8 poprawnie skleja rozcięte znaki). Poniżej wariant binarny: 2-bajtowy prefiks długości (big-endian), a potem treść w UTF-8. Klient celowo dzieli dane w połowie ramki.

```dart
import 'dart:convert';
import 'dart:io';
import 'dart:typed_data';

Uint8List ramka(String tekst) {
  final dane = utf8.encode(tekst);
  return (BytesBuilder()
        ..add([dane.length >> 8, dane.length & 0xff]) // długość: Uint16 big-endian
        ..add(dane))
      .takeBytes();
}

/// Składa kawałki z sieci w kompletne wiadomości.
Stream<String> wiadomosci(Stream<Uint8List> wejscie) async* {
  final bufor = BytesBuilder(); // rosnący bufor bajtów
  await for (final kawalek in wejscie) {
    bufor.add(kawalek);
    final dane = bufor.takeBytes();
    var poz = 0;
    while (dane.length - poz >= 2) {
      final dlugosc = (dane[poz] << 8) | dane[poz + 1];
      if (dane.length - poz - 2 < dlugosc) break; // ramka jeszcze niepełna
      yield utf8.decode(Uint8List.sublistView(dane, poz + 2, poz + 2 + dlugosc));
      poz += 2 + dlugosc;
    }
    bufor.add(Uint8List.sublistView(dane, poz)); // resztka czeka na dalsze dane
  }
}

Future<void> main() async {
  final serwer = await ServerSocket.bind(InternetAddress.loopbackIPv4, 0);
  // `first` przyjmie jedno połączenie i przestanie nasłuchiwać.
  final odebrane = serwer.first.then((polaczenie) async {
    final lista = await wiadomosci(polaczenie).toList();
    polaczenie.destroy(); // serwer nic nie odsyła — zamykamy oba kierunki
    return lista;
  });

  final klient = await Socket.connect(InternetAddress.loopbackIPv4, serwer.port);
  final wszystko = [...ramka('ping'), ...ramka('zażółć'), ...ramka('koniec')];
  klient.add(wszystko.sublist(0, 9)); // ucinamy w połowie drugiej ramki
  await klient.flush();
  await Future<void>.delayed(const Duration(milliseconds: 20));
  klient.add(wszystko.sublist(9));
  await klient.close(); // zamyka tylko kierunek wysyłania (half-close)
  klient.destroy(); // nikt nie czyta odpowiedzi — bez tego proces by nie zakończył się

  print(await odebrane);
}
// Oczekiwane wyjście:
// [ping, zażółć, koniec]
```

`close()` na gnieździe zamyka tylko wysyłanie. Otwarte gniazdo trzyma proces przy życiu, dopóki obie strony nie zamkną obu kierunków. Dlatego tutaj, gdzie żadna strona nie odsyła odpowiedzi, obie wołają na końcu `destroy()`. Ramki o stałym układzie (nagłówek z typem i długością) dekoduje się wygodniej przez `ByteData` (moduł [10.6](06-dart-math-typed.md)).

---

## 7. `Platform` — informacje o środowisku

`Platform` ma wyłącznie składowe statyczne. Konstruktor `Platform()` usunięto w Darcie 3.6.

```dart
import 'dart:io';

void main() {
  print('system: ${Platform.operatingSystem}'); // linux, macos, windows, android, ios
  print('Linux? ${Platform.isLinux}, macOS? ${Platform.isMacOS}');
  print('rdzenie: ${Platform.numberOfProcessors}'); // do doboru liczby isolate'ów
  print('separator: ${Platform.pathSeparator}');
  print('HOME: ${Platform.environment['HOME']}');
  // Dla `dart run` to plik maszyny wirtualnej `dart`; po `dart compile exe`
  // — sam skompilowany program.
  print('plik wykonywalny: ${Platform.resolvedExecutable}');
  print('wersja Darta: ${Platform.version.split(' ').first}');
}
// Przykładowe wyjście (macOS, Apple Silicon):
// system: macos
// Linux? false, macOS? true
// rdzenie: 10
// separator: /
// HOME: /Users/jan
// plik wykonywalny: /opt/homebrew/share/flutter/bin/cache/dart-sdk/bin/dart
// wersja Darta: 3.14.0
```

`Platform.environment` jest tylko do odczytu: przypisanie rzuca `UnsupportedError`, bo Dart nie pozwala zmieniać środowiska własnego procesu. Zmienne dla procesu potomnego przekazujesz parametrem `environment:` w `Process.run`/`start`. Argumenty programu bierzesz z `main(List<String> args)`. `Platform.executableArguments` to flagi maszyny wirtualnej, nie argumenty programu.

> **We Flutterze:** `Platform.isAndroid`/`isIOS` działają na urządzeniach, ale import `dart:io` psuje kompilację na web. W kodzie, który ma działać także w przeglądarce, sprawdza się `kIsWeb` z Fluttera, zanim w ogóle sięgnie się po `Platform`.

---

## Podsumowanie

1. Argumenty dostajesz w `main(List<String> args)`, kod wyjścia ustawiasz przez `exitCode`. `exit()` kończy proces natychmiast i pomija `finally`.
2. Każde wywołanie `...Sync` i `sleep` blokuje **cały isolate**, nie jedno żądanie. W serwerach i aplikacjach używaj wersji asynchronicznych.
3. Duże pliki czytaj strumieniem (`openRead` + `utf8.decoder` + `LineSplitter`), zapisuj przez `openWrite` i pamiętaj o `await sink.close()`.
4. Błędy plików rozpoznawaj po typie: `PathNotFoundException`, `PathAccessException`, `PathExistsException`. Nie sprawdzaj istnienia przed otwarciem.
5. `Process.run` nie używa powłoki. Przy `Process.start` opróżniaj **oba** strumienie i czekaj na ich koniec. Kod ujemny oznacza zabicie sygnałem.
6. Serwer HTTP konsumuj przez `listen`, nie przez `await for`, jeśli handler ma `await`. Na wiele rdzeni skaluj przez isolate'y z `shared: true`. Stan globalny jest wtedy osobny w każdym isolate'ie.
7. TCP to strumień bajtów bez granic wiadomości. Zawsze stosuj ramkowanie i dekoder UTF-8 działający na strumieniu.

---

## Ćwiczenia

### Ćwiczenie 1: Kto posprząta? (Przewidź wynik)

```dart
import 'dart:io';

void sprzataj() => print('sprzątanie');

void main() {
  exitCode = 0;
  try {
    print('praca');
    if (Platform.numberOfProcessors > 0) exit(0);
  } finally {
    sprzataj();
  }
  print('koniec');
}
```

<details><summary>Odpowiedź</summary>

Wypisze tylko `praca`. `exit(0)` kończy proces natychmiast: nie wykonuje bloków `finally` ani dalszego kodu, więc nie ma żadnej szansy na sprzątanie. Gdyby zamiast `exit(0)` było `return;`, wypisałoby się `praca` i `sprzątanie`, a `exitCode` ustawiłby kod wyjścia.

</details>

### Ćwiczenie 2: Serwer, który „nie skaluje się” (Znajdź błąd)

Ktoś zasymulował powolne zapytanie do bazy zwykłą pauzą, z nawykiem z języków, w których każde żądanie ma własny wątek:

```dart
import 'dart:io';

Future<void> main() async {
  final serwer = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  serwer.listen((zadanie) {
    sleep(const Duration(milliseconds: 200)); // „zapytanie do bazy”
    zadanie.response
      ..write('ok')
      ..close();
  });
  print('serwer działa');
  await serwer.close();
}
```

Dlaczego dziesięć jednoczesnych żądań będzie obsługiwanych ok. 2 sekundy zamiast ok. 200 ms, mimo że użyto `listen`? Jak to poprawić?

<details><summary>Odpowiedź</summary>

`sleep` z `dart:io` blokuje cały isolate, a nie jedno żądanie. Przez 200 ms nie wykona się nic innego: ani kolejny handler, ani odczyt z gniazd. Żądania są więc obsługiwane ściśle po kolei: 10 × 200 ms. Poprawka: czekanie asynchroniczne. Prawdziwy sterownik bazy danych i tak zwraca `Future`.

```dart
import 'dart:io';

Future<void> main() async {
  final serwer = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  serwer.listen((zadanie) async {
    await Future<void>.delayed(const Duration(milliseconds: 200));
    zadanie.response.write('ok');
    await zadanie.response.close();
  });
  print('serwer działa');
  await serwer.close();
}
// Oczekiwane wyjście:
// serwer działa
```

Gdyby opóźnienie wynikało z pracy CPU (np. generowania PDF), `Future.delayed` by nie pomógł. Trzeba by tę pracę przenieść do `Isolate.run` albo skalować serwer na wiele isolate'ów z `shared: true`.

</details>

### Ćwiczenie 3: `grep -c` (Przepisz idiomatycznie)

Ta funkcja działa, ale ma trzy wady: blokuje isolate (`...Sync`), wczytuje cały plik do pamięci i sprawdza istnienie pliku przed odczytem (TOCTOU).

```dart
import 'dart:io';

int policz(String sciezka, String slowo) {
  final plik = File(sciezka);
  if (!plik.existsSync()) {
    return 0; // brak pliku = zero trafień
  }
  final linie = plik.readAsLinesSync();
  var n = 0;
  for (var i = 0; i < linie.length; i++) {
    if (linie[i].contains(slowo)) {
      n = n + 1;
    }
  }
  return n;
}
```

Napisz `Future<int> policz(String sciezka, String slowo)`, która czyta plik strumieniowo, a brak pliku traktuje jak zero trafień.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:io';

Future<int> policz(String sciezka, String slowo) async {
  try {
    var n = 0;
    final linie = File(sciezka)
        .openRead()
        .transform(utf8.decoder)
        .transform(const LineSplitter());
    await for (final linia in linie) {
      if (linia.contains(slowo)) n++;
    }
    return n; // strumień sam zamyka plik po dojściu do końca
  } on PathNotFoundException {
    return 0;
  }
}

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('grep_');
  final plik = File('${katalog.path}/log.txt');
  await plik.writeAsString('ERROR dysk\nINFO start\nERROR sieć\n');

  print(await policz(plik.path, 'ERROR'));
  print(await policz('${katalog.path}/brak.txt', 'ERROR'));
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// 2
// 0
```

Błąd otwarcia pliku pojawia się dopiero przy pierwszym odczycie strumienia, czyli w `await for`. Dlatego cała pętla siedzi w `try`. Inne błędy (np. `PathAccessException` albo niepoprawny UTF-8 jako `FormatException`) propagują się do wywołującego.

</details>

### Ćwiczenie 4: Mini-serwer plików (Zadanie)

Napisz `Future<HttpServer> serwerPlikow(Directory katalog)`, który na losowym porcie (`0`) obsługuje `GET /<nazwa>`:

- jeśli plik `<katalog>/<nazwa>` istnieje — status `200` i jego treść (strumieniowo, bez wczytywania całości do pamięci),
- jeśli nie istnieje — `404` i tekst `brak pliku`,
- jeśli nazwa zawiera `..` albo `/` — `400` i tekst `zła nazwa` (ochrona przed wyjściem poza katalog),
- inna metoda niż `GET` — `405`.

Obsługa ma być współbieżna, a wszystkie operacje na plikach asynchroniczne. Przetestuj serwer z `main` przy użyciu `HttpClient`.

Wskazówki: `request.uri.pathSegments`, `File.openRead()` i `response.addStream(...)`. Brak pliku rozpoznasz po `PathNotFoundException` rzucanym przez strumień albo wcześniej przez `await plik.length()`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:io';

Future<HttpServer> serwerPlikow(Directory katalog) async {
  final serwer = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  serwer.listen((zadanie) async {
    final odp = zadanie.response;
    final segmenty = zadanie.uri.pathSegments;
    if (zadanie.method != 'GET') {
      odp.statusCode = HttpStatus.methodNotAllowed;
    } else if (segmenty.length != 1 || segmenty.single.contains('..')) {
      odp.statusCode = HttpStatus.badRequest;
      odp.write('zła nazwa');
    } else {
      final plik = File('${katalog.path}/${segmenty.single}');
      try {
        odp.contentLength = await plik.length(); // rzuci, gdy pliku nie ma
        await odp.addStream(plik.openRead()); // strumieniowo, kawałkami
      } on PathNotFoundException {
        odp.statusCode = HttpStatus.notFound;
        odp.write('brak pliku');
      }
    }
    await odp.close();
  });
  return serwer;
}

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('www_');
  await File('${katalog.path}/powitanie.txt').writeAsString('Cześć, Dart!');
  final serwer = await serwerPlikow(katalog);
  final klient = HttpClient();

  for (final (metoda, sciezka) in [
    ('GET', '/powitanie.txt'),
    ('GET', '/nie-ma.txt'),
    ('GET', '/../etc/passwd'),
    ('GET', '/a/b.txt'),
    ('DELETE', '/powitanie.txt'),
  ]) {
    final z = await klient.openUrl(metoda, Uri.http('127.0.0.1:${serwer.port}', sciezka));
    final o = await z.close();
    print('$metoda $sciezka → ${o.statusCode} ${await o.transform(utf8.decoder).join()}');
  }

  klient.close();
  await serwer.close();
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// GET /powitanie.txt → 200 Cześć, Dart!
// GET /nie-ma.txt → 404 brak pliku
// GET /../etc/passwd → 400 zła nazwa
// GET /a/b.txt → 400 zła nazwa
// DELETE /powitanie.txt → 405
```

Przy ścieżce `/../etc/passwd` warto zwrócić uwagę na `Uri.http`, który normalizuje `..` do `/etc/passwd`. Wtedy segmenty to `[etc, passwd]`, a odrzuca je warunek „dokładnie jeden segment”. Sprawdzenie `..` chroni przed adresami wysłanymi przez inne klienty bez normalizacji.

</details>

---

**Następny moduł:** [dart:convert — JSON i kodowania](05-dart-convert.md)
