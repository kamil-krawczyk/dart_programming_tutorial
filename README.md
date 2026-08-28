# Samouczek języka Dart

Samouczek dla osób, które już programowały i chcą solidnie poznać Darta — na przykład jako fundament przed nauką **Fluttera**. Nie tłumaczy od zera, czym jest pętla czy funkcja; skupia się na tym, jak Dart działa, dlaczego tak, i na pułapkach, w które łatwo wpaść z nawykami z innych języków: model pamięci, null safety, klasy i mixiny, wyjątki, `async`/`await`, strumienie i isolate'y.

Wszystkie przykłady są zweryfikowane na **Dart SDK 3.14** — każdy blok kodu kompiluje się, uruchamia i wypisuje dokładnie to, co podano w komentarzu `// Oczekiwane wyjście:`.

## Jak korzystać

1. Zainstaluj Darta (osobno albo razem z Flutterem — Flutter zawiera SDK Darta) i sprawdź wersję: `dart --version` (wymagane 3.14 lub nowsze).
2. Zacznij od modułów 0.1 i 0.2 — przegląd języka oraz narzędzia.
3. Każdy przykład skopiuj do pliku i uruchom: `dart run przyklad.dart`. Przykłady z asercjami uruchamiaj z flagą `--enable-asserts`. Bez instalacji możesz też użyć [DartPad](https://dartpad.dev).
4. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań. Szczególnie te typu „Przewidź wynik” i „Znajdź błąd” — celują w nawyki przeniesione z innych języków.

### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **W pigułce** | Na początku każdego modułu: najważniejsze cechy tematu i to, co może zaskoczyć |
| **Pułapka** | Miejsce, w którym intuicja z innych języków prowadzi do błędu |
| **We Flutterze** | Dlaczego dana cecha języka ma znaczenie przy pisaniu aplikacji we Flutterze |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny — z dosłownym komunikatem kompilatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |

## Spis treści

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Dart w pigułce](00-start/01-dart-w-pigulce.md) | beginner | Przegląd języka: model pamięci, typy, błędy, klasy, współbieżność, pakiety — i gdzie w samouczku każdy temat jest omówiony. |
| 0.2 | [Narzędzia i struktura projektu](00-start/02-narzedzia-i-projekt.md) | beginner | `dart create`, `run`, `compile exe`, `analyze`, `format`, `test`, `fix`, `migrate` i `pubspec.yaml`. |

### 1. Podstawy
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Zmienne i typy danych](01-basics/01-variables-types.md) | beginner | `var`, `final`, `const`, `late`, liczby, referencje zamiast wartości, brak zero values. |
| 1.2 | [Operatory](01-basics/02-operators.md) | beginner | Operatory i ich priorytety, `/` kontra `~/`, `%`, kaskady i spread. |
| 1.3 | [Null safety](01-basics/03-null-safety.md) | beginner | Typy nullable zamiast `nil`, operatory null-aware, promocja typów. |
| 1.4 | [Napisy i Unicode](01-basics/04-strings.md) | beginner | UTF-16 zamiast UTF-8, `runes`, interpolacja, `StringBuffer`, porównywanie i formatowanie. |
| 1.5 | [Kolekcje: List, Set, Map i Iterable](01-basics/05-collections.md) | beginner | Kolekcje i semantyka referencji, leniwe `Iterable`, collection if/for, sortowanie. |

### 2. Przepływ sterowania
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Instrukcje warunkowe i pętle](02-control-flow/01-conditionals-loops.md) | beginner | `if`, `for`, `for-in`, `while`, etykiety i iterowanie z indeksem. |
| 2.2 | [Switch i dopasowywanie wzorców](02-control-flow/02-switch-patterns.md) | beginner | Instrukcja i wyrażenie `switch`, wzorce stałe, relacyjne i logiczne, `when`. |

### 3. Funkcje
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Deklaracje funkcji i parametry](03-functions/01-declarations-params.md) | beginner | Parametry nazwane, opcjonalne i domyślne, przekazywanie argumentów przez referencję. |
| 3.2 | [Funkcje anonimowe, typy funkcyjne i typedef](03-functions/02-lambdas-typedef.md) | intermediate | Lambdy, tear-offy, typy funkcyjne, `typedef` jako alias. |
| 3.3 | [Domknięcia i funkcje wyższego rzędu](03-functions/03-closures-hof.md) | intermediate | Domknięcia, funkcje wyższego rzędu, typowe wzorce. |
| 3.4 | [Generatory synchroniczne (sync*)](03-functions/04-generators.md) | intermediate | `sync*` i `yield`, leniwe sekwencje i ich pułapki. |

### 4. Błędy
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Wyjątki i obsługa błędów](04-errors/01-exceptions.md) | intermediate | `throw`, `try`/`catch`/`finally`, `Exception` kontra `Error` — co łapać, a czego nie. |
| 4.2 | [Asercje](04-errors/02-assert.md) | beginner | `assert`, kiedy działa i czym różni się od walidacji. |

### 5. Programowanie obiektowe
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [Klasy i konstruktory](05-oop/01-classes-constructors.md) | intermediate | Klasy zamiast struktur, konstruktory zamiast `NewX`, konstruktory główne (Dart 3.13). |
| 5.2 | [Dziedziczenie, interfejsy i równość obiektów](05-oop/02-inheritance.md) | intermediate | `extends`, interfejsy nominalne, klasy abstrakcyjne, `==` i `hashCode`. |
| 5.3 | [Mixiny](05-oop/03-mixins.md) | intermediate | Wielokrotne użycie kodu przez `with`, linearyzacja, kompozycja. |
| 5.4 | [Typy wyliczeniowe (enum)](05-oop/04-enums.md) | intermediate | Enumy z polami, konstruktorami i metodami. |
| 5.5 | [Modyfikatory klas i klasy zapieczętowane](05-oop/05-class-modifiers.md) | intermediate | `sealed`, `final`, `base`, `interface` — sumy typów z kontrolą wyczerpywalności. |

### 6. Generyki
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [Klasy generyczne](06-generics/01-generic-classes.md) | intermediate | Klasy generyczne i reifikacja typów. |
| 6.2 | [Metody generyczne, ograniczenia i wariancja](06-generics/02-methods-constraints.md) | intermediate | Metody z własnymi parametrami typu, ograniczenia, kowariancja. |

### 7. Rekordy i wzorce
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 7.1 | [Rekordy i dopasowywanie wzorców](07-records-patterns/01-records-patterns.md) | intermediate | Rekordy, destrukturyzacja, wszystkie rodzaje wzorców, if-case. |

### 8. Asynchroniczność i współbieżność
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 8.1 | [Event loop, Future i async/await](08-async/01-async-await.md) | advanced | Pętla zdarzeń, `Future`, `async`/`await`, `Future.wait`, brak anulowania. |
| 8.2 | [Strumienie (Stream) i async*](08-async/02-streams.md) | advanced | Strumienie, `StreamController`, generatory `async*`. |
| 8.3 | [Błędy w kodzie asynchronicznym](08-async/03-async-errors.md) | advanced | Nieobsłużone błędy, `unawaited`, błędy w `Future.wait` i strumieniach. |
| 8.4 | [Isolate'y — prawdziwa równoległość](08-async/04-isolates.md) | advanced | Isolate'y bez współdzielonej pamięci i komunikacja przez porty. |

### 9. Biblioteki i rozszerzenia
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 9.1 | [Biblioteki, pakiety i widoczność](09-libraries/01-libraries-packages.md) | intermediate | Biblioteka = plik, prywatność `_`, importy, pakiety i `pubspec.yaml`, adnotacje. |
| 9.2 | [Rozszerzenia: extension methods i extension types](09-libraries/02-extensions.md) | advanced | Metody dla cudzych typów i zerokosztowe opakowania typów. |

### 10. Biblioteka standardowa
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 10.1 | [dart:core — liczby, daty, Uri i wyrażenia regularne](10-standard-library/01-dart-core.md) | intermediate | Parsowanie liczb, `BigInt`, `DateTime` i strefy czasowe, `Uri`, `RegExp`. |
| 10.2 | [dart:collection](10-standard-library/02-dart-collection.md) | intermediate | `Queue`, `SplayTreeMap`, `LinkedHashMap`, widoki niemodyfikowalne. |
| 10.3 | [dart:async — Timer, Zone i kontrola przepływu](10-standard-library/03-dart-async.md) | advanced | `Timer`, strefy, przeciwciśnienie (backpressure) w strumieniach. |
| 10.4 | [dart:io — pliki, procesy i sieć](10-standard-library/04-dart-io.md) | advanced | Pliki, procesy, HTTP i TCP. |
| 10.5 | [dart:convert — JSON i kodowania](10-standard-library/05-dart-convert.md) | intermediate | JSON bez tagów struktur, walidacja wzorcami, UTF-8, Base64. |
| 10.6 | [dart:math i dart:typed_data](10-standard-library/06-dart-math-typed.md) | intermediate | Liczby losowe, dane binarne, kolejność bajtów. |

### 11–13. Praktyka i dalsze kroki
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 11.1 | [Testowanie z package:test](11-testing/01-testing.md) | intermediate | Testy jednostkowe, asynchroniczne i tabelaryczne, atrapy. |
| 12.1 | [Projekt końcowy: narzędzie CLI](12-project/01-capstone.md) | advanced | Kompletne narzędzie łączące pliki, strumienie, wzorce, JSON, isolate'y i testy. |
| 13.1 | [Od Darta do Fluttera](13-next/01-dart-to-flutter.md) | intermediate | Które cechy Darta Flutter wykorzystuje najmocniej i jak zacząć. |
