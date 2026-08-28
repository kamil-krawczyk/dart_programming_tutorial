---
id: "9.1"
title: "Biblioteki, pakiety i widoczność"
difficulty: "intermediate"
section: "09-libraries"
prerequisites:
  - "Klasy i konstruktory"
  - "Narzędzia i struktura projektu"
---

# 9.1 Biblioteki, pakiety i widoczność

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Klasy i konstruktory](../05-oop/01-classes-constructors.md), [Narzędzia i struktura projektu](../00-start/02-narzedzia-i-projekt.md)
- **Cele nauki:**
  1. Rozumieć, że biblioteka to plik, a `_` oznacza prywatność w obrębie pliku (nie katalogu ani klasy)
  2. Importować biblioteki przez URI (`dart:`, `package:`, ścieżki względne) i kontrolować nazwy przez `show`, `hide`, `as`
  3. Budować pakiet: publiczna fasada w `lib/`, implementacja w `lib/src/`, `export`
  4. Zarządzać zależnościami w `pubspec.yaml` (`dart pub add`, ograniczenia wersji, `pubspec.lock`)
  5. Wiedzieć, do czego służą adnotacje i `part` (generowanie kodu), oraz stosować importy warunkowe

---

## W pigułce

| Konstrukcja | W Darcie | Na co uważać |
|-------------|----------|--------------|
| Jednostka widoczności | **Biblioteka = plik** | Każdy plik `.dart` to osobna biblioteka |
| Prywatność | `_nazwa` widoczna tylko w tym pliku | Nie per klasa i nie per katalog; wielkość liter nie ma znaczenia |
| Kod wewnętrzny pakietu | `lib/src/` | Tylko konwencja + lint `implementation_imports`, nie błąd kompilacji |
| Import | URI: `package:nazwa/plik.dart`, `dart:core`, `'plik.dart'` | Importujesz plik, nie katalog |
| Nazwy z importu | Trafiają do pliku **bez prefiksu** | Prefiks tylko przez `as`; zakres przez `show`/`hide` |
| Zależności | `pubspec.yaml` + `pubspec.lock`, `dart pub add` | pub wybiera **najnowsze** wersje zgodne z ograniczeniami |
| Metadane | Adnotacje + generator kodu przed kompilacją | Brak refleksji w AOT/Flutterze/na webie |
| Kod zależny od platformy | Import warunkowy `if (dart.library.io)` | Wszystkie warianty muszą mieć ten sam interfejs |
| Inicjalizacja | Zmienne top-level inicjalizowane leniwie | Brak funkcji uruchamianych automatycznie przed `main` |

---

## Biblioteka = plik, `_` = prywatne w pliku

W Dart jednostką widoczności jest **biblioteka (library), czyli jeden plik**. Nazwa zaczynająca się od `_` (klasa, funkcja, zmienna, pole, metoda, konstruktor) jest widoczna wyłącznie w pliku, w którym ją zadeklarowano.

Ważna konsekwencja: prywatność **nie** dotyczy klas. Dwie klasy w tym samym pliku widzą nawzajem swoje pola `_`:

```dart
class Konto {
  int _saldo = 0; // prywatne dla TEGO PLIKU, nie dla klasy

  int get saldo => _saldo;
}

class Przelew {
  // Inna klasa w tym samym pliku — ma dostęp do _saldo
  static void wykonaj(Konto z, Konto na, int kwota) {
    z._saldo -= kwota;
    na._saldo += kwota;
  }
}

void main() {
  final a = Konto(), b = Konto();
  Przelew.wykonaj(a, b, 100);
  print('${a.saldo} ${b.saldo}');
}
// Oczekiwane wyjście:
// -100 100
```

Gdyby `Przelew` leżał w innym pliku, odwołanie `z._saldo` byłoby błędem `The getter '_saldo' isn't defined for the type 'Konto'.` — dla innej biblioteki ta nazwa po prostu nie istnieje.

Kilka zasad wynikających z tego modelu:

- Kod, który ma współdzielić prywatne szczegóły, umieszczasz w jednym pliku. Pliki Darta bywają więc dość długie.
- Nie ma odpowiednika `protected` z innych języków. Konwencje i adnotacje z pakietu `meta` (niżej) pomagają, ale kompilator ich nie wymusza.
- Od Dart 3.12 parametr nazwany może inicjalizować pole prywatne: konstruktor `Punkt({required this._x})` wywołuje się jako `Punkt(x: 1)` — nazwa parametru traci podkreślenie.

### Zmienne top-level są leniwe

W Dart nie ma kodu inicjalizacji uruchamianego automatycznie przed `main`. Zmienna top-level (lub statyczna) z inicjalizatorem jest obliczana **przy pierwszym odczycie**:

```dart
int _wczytajKonfiguracje() {
  print('wczytuję konfigurację');
  return 42;
}

final konfiguracja = _wczytajKonfiguracje(); // obliczone przy pierwszym użyciu

void main() {
  print('start main');
  print(konfiguracja);
  print(konfiguracja); // drugi odczyt — bez ponownej inicjalizacji
}
// Oczekiwane wyjście:
// start main
// wczytuję konfigurację
// 42
// 42
```

Dzięki temu kolejność plików i importów nie wpływa na inicjalizację, a nieużywane zmienne nic nie kosztują.

---

## Importy

Importujesz **plik** (bibliotekę), wskazując go przez URI:

- `import 'dart:math';` — biblioteka SDK,
- `import 'package:sklep/sklep.dart';` — plik `lib/sklep.dart` z pakietu `sklep` (twojego albo zależności),
- `import 'src/cena.dart';` — ścieżka względna do innego pliku tego samego pakietu.

W obrębie `lib/` własnego pakietu możesz używać zarówno ścieżek względnych, jak i `package:` — ważne, by nie mieszać obu sposobów dla tego samego pliku. Z `bin/` i `test/` do kodu z `lib/` odwołujesz się zawsze przez `package:`.

### `show`, `hide`, `as`

Domyślnie import wprowadza do pliku **wszystkie** publiczne nazwy biblioteki, bez prefiksu. Trzy kombinatory pozwalają to kontrolować:

```dart
import 'dart:collection' hide HashMap; // wszystko poza HashMap
import 'dart:convert' as convert; // nazwy tylko z prefiksem: convert.jsonEncode
import 'dart:math' show pi, sqrt; // tylko te dwie nazwy

void main() {
  print(sqrt(16));
  print(pi.toStringAsFixed(2));

  final kolejka = Queue<int>()..addAll([1, 2, 3]);
  print(kolejka.first);

  print(convert.jsonEncode({'a': 1}));
}
// Oczekiwane wyjście:
// 4.0
// 3.14
// 1
// {"a":1}
```

Prefiks `as` warto stosować dla bibliotek o ogólnych nazwach (np. `import 'package:path/path.dart' as p;` i `p.join(...)`). Kombinatory można łączyć: `import 'dart:math' as math show max;`.

### Konflikty nazw

Deklaracja w twoim pliku **przesłania** nazwę z importu — to nie jest błąd. Poniższy program definiuje własne `log`, choć `dart:math` też eksportuje `log`, i kompiluje się bez ostrzeżeń:

```dart
import 'dart:math';

String log(String s) => 'LOG: $s'; // przesłania log z dart:math

void main() {
  print(log('start'));
  print(sqrt(2).toStringAsFixed(3)); // reszta dart:math działa normalnie
}
// Oczekiwane wyjście:
// LOG: start
// 1.414
```

Błąd pojawia się dopiero wtedy, gdy **dwa importy** dostarczają tę samą nazwę, a ty jej użyjesz:

```dart
// ❌ BŁĄD KOMPILACJI — ta sama nazwa z dwóch importów
import 'dart:developer';
import 'dart:math';

void main() {
  log(e);
  // The name 'log' is defined in the libraries 'dart:developer' and 'dart:math'.
}
```

Rozwiązanie: `hide log` przy jednym z importów, `show` z listą potrzebnych nazw albo prefiks `as`.

### Ładowanie odroczone

`import 'duza_biblioteka.dart' deferred as duza;` pozwala załadować bibliotekę później. Przed pierwszym użyciem trzeba jawnie wywołać `await duza.loadLibrary()`. Ma to znaczenie głównie na webie (mniejszy początkowy plik JavaScript); w aplikacjach natywnych korzyść jest niewielka.

---

## Pakiet: struktura i publiczne API

Pakiet (package) to katalog z plikiem `pubspec.yaml`. Podstawy tworzenia projektu (`dart create`) są w module 0.2. Poniżej kompletny, zbudowany i uruchomiony przykład pakietu `sklep`:

```
sklep/
├── pubspec.yaml
├── analysis_options.yaml
├── bin/
│   └── sklep.dart          ← program (dart run)
└── lib/
    ├── sklep.dart          ← publiczne API: import 'package:sklep/sklep.dart'
    └── src/                ← implementacja (wewnętrzna)
        ├── cena.dart
        ├── koszyk.dart
        ├── produkt.dart
        ├── produkt.g.dart
        ├── platforma.dart
        ├── platforma_io.dart
        ├── platforma_stub.dart
        └── platforma_web.dart
```

```yaml
# Plik: pubspec.yaml
name: sklep
description: Przykładowy pakiet z modułu 9.1.
version: 1.0.0
publish_to: none

environment:
  sdk: ^3.14.0

dependencies:
  collection: ^1.19.0
  meta: ^1.16.0

dev_dependencies:
  lints: ^6.0.0
```

### `lib/src` i `export` — fasada pakietu

Publiczne API pakietu wyznacza konwencja:

- Implementacja leży w `lib/src/`. Inne pakiety **nie powinny** importować tych plików — pilnuje tego lint `implementation_imports` (w zestawie `recommended`): `Import of a library in the 'lib/src' directory of another package.` To ostrzeżenie, nie błąd — i tylko dla kodu w `lib/` pakietu importującego.
- Plik `lib/<nazwa_pakietu>.dart` jest fasadą: dyrektywa `export` czyni symbole z `src/` częścią jego API. `export` przyjmuje też `show` i `hide`.

```dart nocheck
// Plik: lib/sklep.dart — publiczne API pakietu (fasada)
export 'src/cena.dart' show formatujCene;
export 'src/koszyk.dart';
export 'src/platforma.dart';
export 'src/produkt.dart' show Produkt;
```

```dart nocheck
// Plik: lib/src/cena.dart
String formatujCene(int grosze) => '${_zlote(grosze)},${_grosze(grosze)} zł';

// Prywatne dla tej biblioteki (tego pliku)
String _zlote(int grosze) => '${grosze ~/ 100}';
String _grosze(int grosze) => (grosze % 100).toString().padLeft(2, '0');
```

```dart nocheck
// Plik: lib/src/koszyk.dart
import 'package:collection/collection.dart';
import 'package:meta/meta.dart';

import 'produkt.dart';

class Koszyk {
  final _pozycje = <Produkt>[]; // prywatne dla biblioteki koszyk.dart

  void dodaj(Produkt p) => _pozycje.add(p);

  int get suma => _pozycje.map((p) => p.cena).sum; // .sum z package:collection

  // Posortowane po cenie; mergeSort jest stabilny — równe ceny zachowują kolejność
  List<String> get nazwyWgCeny {
    final kopia = List.of(_pozycje);
    mergeSort(kopia, compare: (a, b) => a.cena.compareTo(b.cena));
    return [for (final p in kopia) p.nazwa];
  }

  @visibleForTesting
  int get liczbaPozycji => _pozycje.length; // tylko dla testów
}
```

```dart nocheck
// Plik: bin/sklep.dart
import 'package:collection/collection.dart';
import 'package:sklep/sklep.dart';

void main() {
  final koszyk = Koszyk()
    ..dodaj(const Produkt('mleko', 459))
    ..dodaj(const Produkt('chleb', 699))
    ..dodaj(const Produkt('masło', 459));

  print('Suma: ${formatujCene(koszyk.suma)}');
  print('Wg ceny: ${koszyk.nazwyWgCeny}');
  print(const Produkt('mleko', 459).toJson());

  const porownaj = ListEquality<String>();
  print(porownaj.equals(koszyk.nazwyWgCeny, ['mleko', 'masło', 'chleb']));
  print(['a'] == ['a']); // listy porównywane przez tożsamość

  print('Platforma: ${nazwaPlatformy()}');
}
// Przykładowe wyjście (dart run na macOS):
// Suma: 16,17 zł
// Wg ceny: [mleko, masło, chleb]
// {nazwa: mleko, cena: 459}
// true
// false
// Platforma: natywna (macos)
```

`bin/sklep.dart` nie widzi `_pozycje` ani `_zlote` — dla niego te nazwy nie istnieją. Plik `produkt.dart` i import warunkowy omawiamy niżej.

### Pakiety `collection` i `meta`

Przykład korzysta z dwóch pakietów utrzymywanych przez zespół Darta, które spotkasz niemal w każdym projekcie:

- **`package:collection`** uzupełnia `dart:core`: `.sum`, `.max`, `.firstWhereOrNull`, `groupBy`, `ListEquality`/`DeepCollectionEquality` (porównywanie list i map po zawartości — operator `==` na listach porównuje tożsamość, jak widać w ostatnim wydruku) oraz **stabilne** sortowanie `mergeSort`. `List.sort` z `dart:core` nie gwarantuje stabilności: elementy równe według komparatora mogą zmienić kolejność.
- **`package:meta`** dostarcza adnotacje sprawdzane przez analizator: `@visibleForTesting` (użycie poza plikiem deklaracji i testami daje ostrzeżenie `The member 'liczbaPozycji' can only be used within 'package:sklep/src/koszyk.dart' or a test.`), `@protected` (składowa przeznaczona dla podklas), `@mustCallSuper`, `@immutable`. To jedyny sposób na „chronioną” widoczność — i tylko na poziomie ostrzeżeń.

---

## Zależności: `pubspec.yaml` i `dart pub`

| Polecenie | Do czego |
|-----------|----------|
| `dart pub add y` (albo `dart pub add y:^1.2.0`) | dodaje zależność do `pubspec.yaml` i pobiera ją |
| `dart pub add dev:test` | zależność tylko do testów i narzędzi (`dev_dependencies`) |
| `dart pub get` | pobiera zależności zgodnie z `pubspec.yaml` / `pubspec.lock` |
| `dart pub upgrade` | podnosi wersje do najnowszych zgodnych z ograniczeniami |
| `dart pub outdated` | pokazuje, które zależności mają nowsze wersje |
| `dart pub deps` | drzewo zależności |
| `pkg: {path: ../lokalny}` w `dependencies` | zależność z lokalnego katalogu |
| `workspace:` w `pubspec.yaml` (Dart 3.6+) | kilka pakietów w jednym repozytorium (workspace pub) |

Ograniczenia wersji zapisuje się zwykle w składni z daszkiem: `^1.19.0` znaczy `>=1.19.0 <2.0.0`, a dla wersji 0.x — `^0.4.2` znaczy `>=0.4.2 <0.5.0`.

Rozwiązywanie zależności: `dart pub get` wybiera **najnowsze** wersje zgodne z ograniczeniami i zapisuje wynik w `pubspec.lock`. Kolejne `pub get` używają wersji z pliku blokady, dopóki nie wywołasz `dart pub upgrade`. Dlatego w aplikacjach commituj `pubspec.lock` — inaczej dwie osoby mogą zbudować program z różnych wersji zależności.

> **We Flutterze:** to te same narzędzia pod nazwą `flutter pub add` / `flutter pub get`. Pakiety z pub.dev (np. `http`, `provider`, `shared_preferences`) dodajesz dokładnie tak jak tutaj.

---

## Adnotacje

Adnotacja (annotation, metadata) to wyrażenie stałe poprzedzone `@`, dołączone do deklaracji. Sama niczego nie wykonuje. Czytają ją narzędzia: analizator i generatory kodu.

### Wbudowane: `@override`, `@Deprecated`, `@pragma`

`@override` oznacza metodę przesłaniającą metodę nadklasy lub interfejsu. Przesłonięcie działa także bez adnotacji — decyduje o nim nazwa metody — ale z adnotacją analizator zgłosi ostrzeżenie `override_on_non_overriding_member`, gdy literówka sprawi, że niczego nie przesłaniasz.

`@Deprecated('komunikat')` oznacza element przestarzały. Analizator ostrzega przy jego użyciu z **innego pakietu**; w obrębie tego samego pakietu — tylko po włączeniu lintu `deprecated_member_use_from_same_package`. Od Dart 3.10 można wycofywać pojedyncze sposoby użycia klasy: `@Deprecated.extend(...)`, `@Deprecated.implement(...)`, `@Deprecated.subclass(...)`, `@Deprecated.mixin(...)`, `@Deprecated.instantiate(...)` — np. zapowiedzieć, że klasy nie będzie można rozszerzać, zanim oznaczysz ją jako `final` (moduł 5.5).

```dart
class Repozytorium {
  @Deprecated('Użyj zapisz(); save() zniknie w wersji 2.0')
  void save() => zapisz();

  void zapisz() => print('zapisano');
}

@Deprecated.extend('Od wersji 2.0 ta klasa będzie final')
class Konfiguracja {
  String opis() => 'konfiguracja';
}

class PlikowaRepozytorium extends Repozytorium {
  @override
  void zapisz() => print('zapisano do pliku');
}

void main() {
  PlikowaRepozytorium().zapisz();
  print(Konfiguracja().opis()); // tworzenie instancji nie jest wycofane
}
// Oczekiwane wyjście:
// zapisano do pliku
// konfiguracja
```

`@pragma('...')` przekazuje wskazówki kompilatorowi lub maszynie wirtualnej. Najczęściej spotkasz `@pragma('vm:entry-point')`: oznacza funkcję lub klasę, którą **kod natywny albo maszyna wirtualna** wyszukuje po nazwie (np. punkty wejścia uruchamiane przez silnik Fluttera, callbacki z platformy). Bez niej kompilator AOT mógłby taki kod usunąć jako nieużywany (tree shaking). Zwykły `Isolate.spawn(funkcja, ...)` jej nie potrzebuje, bo przekazuje referencję do funkcji w kodzie Darta.

### Własne adnotacje

Adnotacją może być stała albo wywołanie konstruktora `const`:

```dart
class Kolumna {
  final String nazwa;
  final bool wymagana;
  const Kolumna(this.nazwa, {this.wymagana = false});
}

class Uzytkownik {
  @Kolumna('user_name', wymagana: true)
  final String login;

  @Kolumna('created')
  final int utworzono;

  Uzytkownik(this.login, this.utworzono);
}

void main() {
  // Adnotacje nie zmieniają działania programu
  print(Uzytkownik('ala', 2025).login);
}
// Oczekiwane wyjście:
// ala
```

### Adnotacje a refleksja

Jeśli przywykłeś do bibliotek, które odczytują metadane pól w czasie wykonania przez refleksję (np. przy serializacji do JSON-a), w Dart tak to nie działa: refleksja (`dart:mirrors`) jest niedostępna w kompilacji AOT, we Flutterze i na webie, a od Dart 3.14 cała biblioteka jest oznaczona jako przestarzała. Adnotacje czyta **generator kodu przed kompilacją**: `build_runner` uruchamia np. `json_serializable`, który dla klasy z `@JsonSerializable()` generuje plik `uzytkownik.g.dart` z funkcjami `_$UzytkownikFromJson` i `_$UzytkownikToJson`. Wygenerowany kod jest zwykłym Dartem — szybkim i sprawdzanym przez kompilator.

```dart nocheck
// Flutter — tylko do czytania (wymaga pakietów json_annotation i json_serializable)
import 'package:json_annotation/json_annotation.dart';

part 'uzytkownik.g.dart'; // wygeneruje: dart run build_runner build

@JsonSerializable()
class Uzytkownik {
  @JsonKey(name: 'user_name')
  final String login;

  Uzytkownik(this.login);

  factory Uzytkownik.fromJson(Map<String, dynamic> json) =>
      _$UzytkownikFromJson(json);
  Map<String, dynamic> toJson() => _$UzytkownikToJson(this);
}
```

---

## `part` i `part of` — tylko dla generowanego kodu

Dyrektywa `part` dołącza inny plik do bieżącej biblioteki: oba pliki tworzą **jedną** bibliotekę i widzą nawzajem swoje nazwy `_`. Wygląda to jak sposób na „bibliotekę z wielu plików”, ale **nie używaj `part` do zwykłego dzielenia kodu** — do tego służą osobne biblioteki połączone `import`/`export`. Plik `part` nie ma własnych importów, nie da się go zaimportować osobno, a narzędzia gorzej go obsługują.

Jedynym powszechnym zastosowaniem jest właśnie generowanie kodu: wygenerowane funkcje muszą sięgać do prywatnych nazw (`_$ProduktToJson`), więc generator tworzy plik `part`. W pakiecie `sklep` symuluje to ręcznie napisany plik `produkt.g.dart`:

```dart nocheck
// Plik: lib/src/produkt.dart
part 'produkt.g.dart'; // kod "wygenerowany" — dzieli z tym plikiem prywatne symbole

class Produkt {
  final String nazwa;
  final int cena; // w groszach

  const Produkt(this.nazwa, this.cena);

  // Implementacja pochodzi z pliku part — w praktyce z generatora kodu
  Map<String, Object?> toJson() => _$ProduktToJson(this);
}
```

```dart nocheck
// Plik: lib/src/produkt.g.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'produkt.dart';

Map<String, Object?> _$ProduktToJson(Produkt p) => {
  'nazwa': p.nazwa,
  'cena': p.cena,
};
```

---

## Importy i eksporty warunkowe

Dart nie ma dyrektyw kompilacji warunkowej w kodzie. Zamiast tego wybiera całą **bibliotekę** zależnie od tego, czy na platformie docelowej jest dostępna dana biblioteka SDK:

```dart nocheck
// Plik: lib/src/platforma.dart
export 'platforma_stub.dart'
    if (dart.library.io) 'platforma_io.dart'
    if (dart.library.js_interop) 'platforma_web.dart';
```

```dart nocheck
// Plik: lib/src/platforma_stub.dart
String nazwaPlatformy() => 'nieznana';
```

```dart nocheck
// Plik: lib/src/platforma_io.dart
import 'dart:io';

String nazwaPlatformy() => 'natywna (${Platform.operatingSystem})';
```

```dart nocheck
// Plik: lib/src/platforma_web.dart
String nazwaPlatformy() => 'przeglądarka';
```

Zasady:

- Wybierany jest pierwszy wariant, którego warunek jest spełniony; gdy żaden — wariant domyślny (pierwszy URI).
- `dart.library.io` jest dostępne w programach natywnych (`dart run`, `dart compile exe`, Flutter na urządzeniach), `dart.library.js_interop` — przy kompilacji na web (do JavaScriptu i do WebAssembly). Starszy warunek `dart.library.html` nie działa przy kompilacji do WebAssembly, a `dart:html` jest przestarzałe.
- Wszystkie warianty muszą mieć ten sam publiczny interfejs — kod konsumenta (`bin/sklep.dart`) importuje tylko `package:sklep/sklep.dart` i nie wie, który wariant dostał.
- Ta sama składnia działa dla `import` i `export`. W pakietach zwykle robi się to przez `export` w `src/`, jak wyżej, żeby fasada pozostała prosta.

---

## Podsumowanie

1. Biblioteka to jeden plik. Nazwy zaczynające się od `_` są prywatne dla pliku — nie dla klasy i nie dla katalogu. Wielkość liter nie ma znaczenia dla widoczności.
2. Zmienne top-level i statyczne są inicjalizowane leniwie, przy pierwszym odczycie; nie ma kodu uruchamianego automatycznie przed `main`.
3. Importujesz pliki przez URI: `dart:`, `package:` lub ścieżkę względną. Import bez `as` wprowadza nazwy bez prefiksu; `show`/`hide`/`as` kontrolują zakres.
4. Własna deklaracja przesłania nazwę z importu; błąd daje dopiero ta sama nazwa z dwóch importów.
5. Pakiet: `pubspec.yaml` (opis i zależności), `pubspec.lock` (przypięte wersje), fasada `lib/nazwa.dart` z `export`, implementacja w `lib/src/` (pilnowana lintem).
6. `dart pub add` dodaje zależności; pub wybiera najnowsze zgodne wersje i zapisuje je w `pubspec.lock`.
7. `package:collection` (`sum`, `ListEquality`, stabilny `mergeSort`) i `package:meta` (`@visibleForTesting`, `@protected`) to standardowe uzupełnienia.
8. Adnotacje czytają analizator i generatory kodu przed kompilacją — nie refleksja w czasie wykonania. `part` stosuj tylko dla kodu generowanego. Importy warunkowe wybierają implementację zależnie od platformy; dla webu używaj `dart.library.js_interop`.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność i widoczność (przewidź wynik)

```dart
int _licznik = 0;

final pierwsza = _nastepny('pierwsza');
final druga = _nastepny('druga');

int _nastepny(String nazwa) {
  _licznik++;
  print('inicjalizuję $nazwa');
  return _licznik;
}

class A {
  final int _sekret = 7;
}

class B {
  int podejrzyj(A a) => a._sekret;
}

void main() {
  print('main');
  print(druga);
  print(pierwsza);
  print(B().podejrzyj(A()));
}
// Oczekiwane wyjście:
// main
// inicjalizuję druga
// 1
// inicjalizuję pierwsza
// 2
// 7
```

<details><summary>Odpowiedź</summary>

Zmienne top-level są inicjalizowane leniwie, w kolejności **pierwszego odczytu**, a nie deklaracji (i dopiero po starcie `main`). Najpierw czytamy `druga`, więc to ona dostaje 1. Klasa `B` może czytać `a._sekret`, bo jest w tym samym pliku — prywatność dotyczy biblioteki, nie klasy.

</details>

### Ćwiczenie 2: Nawyki z innych języków (znajdź błąd)

Programista podzielił kod na dwa pliki w tym samym katalogu `lib/src/`, zakładając, że prywatność obejmuje katalog, a wielka litera oznacza eksport. Program się nie kompiluje. Znajdź oba błędy myślowe.

```dart nocheck
// Plik: lib/src/format.dart
String Naglowek(String s) => '== $s =='; // "eksportowana", bo z wielkiej litery
String _ramka(String s) => '[$s]'; // "prywatna w pakiecie"
```

```dart nocheck
// Plik: lib/src/raport.dart
import 'format.dart';

String raport(String tytul) => _ramka(Naglowek(tytul));
```

<details><summary>Odpowiedź</summary>

1. `_ramka` jest prywatna dla **pliku** `format.dart`, a nie dla katalogu. Z `raport.dart` jest niewidoczna: `The function '_ramka' isn't defined.` Rozwiązanie: nazwij ją bez podkreślenia (jest w `lib/src/`, więc i tak nie należy do publicznego API, jeśli fasada jej nie eksportuje) albo przenieś `raport` do tego samego pliku.
2. Wielka litera nic nie znaczy. `Naglowek` byłaby publiczna także jako `naglowek` — a konwencja Darta (lint `non_constant_identifier_names`) wymaga nazw funkcji w lowerCamelCase. Poprawnie: `naglowek`.

```dart nocheck
// Plik: lib/src/format.dart
String naglowek(String s) => '== $s ==';
String ramka(String s) => '[$s]'; // publiczna w bibliotece, ukryta przez fasadę
```

</details>

### Ćwiczenie 3: Układ pakietu (przepisz idiomatycznie)

Pakiet `konfig` ma taki układ. Zaproponuj idiomatyczną wersję: drzewo katalogów, fasadę i to, gdzie trafią `waliduj`, `parsuj` i `pomocnik`. Najpierw wskaż, co w obecnym układzie jest nie tak.

```
konfig/
├── pubspec.yaml           name: konfig
└── lib/
    ├── konfig.dart        Konfig Parsuj(String s)       // woła Waliduj i _pomocnik
    ├── pomocnik.dart      String _pomocnik(String s)    // tylko dla Parsuj
    └── walidacja.dart     String? Waliduj(Konfig k)     // komunikat błędu albo null
```

<details><summary>Odpowiedź</summary>

```
konfig/
├── pubspec.yaml           name: konfig
└── lib/
    ├── konfig.dart        export 'src/parser.dart' show parsuj, Konfig;
    └── src/
        ├── parser.dart    Konfig parsuj(String s) + String _pomocnik(String s)
        └── walidacja.dart void waliduj(Konfig k)
```

Problemy w oryginale: `_pomocnik` w osobnym pliku jest niewidoczny dla `konfig.dart` (kod się nie skompiluje), `walidacja.dart` leży bezpośrednio w `lib/`, więc każdy może go zaimportować jako część API, nazwy funkcji z wielkiej litery łamią konwencję, a `Waliduj` zwraca komunikat błędu, który łatwo zignorować.

- `walidacja.dart` → `lib/src/walidacja.dart`: kod w `src/` nie jest częścią API, bo fasada go nie eksportuje.
- `pomocnik` jest używany tylko przez `parsuj`, więc trafia do **tego samego pliku** jako `_pomocnik` — prywatność kończy się na pliku.
- `parsuj` rzuca wyjątek (`FormatException`) przy błędzie (moduł 4.1). `waliduj` też rzuca wyjątek, zamiast zwracać `String?`.
- Nazwy funkcji w lowerCamelCase: `parsuj`, `waliduj`.
- Użytkownicy piszą `import 'package:konfig/konfig.dart';` (najlepiej z `as konfig`, by zachować styl `konfig.parsuj(...)`).

</details>

### Ćwiczenie 4: Dwie biblioteki, jedna nazwa (zadanie)

Program potrzebuje z `dart:math` funkcji `log` i stałej `e`, z `dart:developer` — klasy `Timeline` (pomiar w narzędziach deweloperskich), a do tego ma własną funkcję `String log(String s) => 'LOG: $s';`. Napisz importy tak, aby:

1. własna funkcja `log` była dostępna bez prefiksu,
2. `log` i `e` z `dart:math` były dostępne jako `math.log` i `math.e`,
3. z `dart:developer` importowana była tylko klasa `Timeline`.

Oblicz `math.log(math.e * math.e)` wewnątrz `Timeline.timeSync('obliczenia', () => ...)` i wypisz wynik przez własne `log`.

Oczekiwane wyjście: `LOG: wynik = 2.0`

<details><summary>Rozwiązanie referencyjne</summary>

`dart:developer` też eksportuje `log`, ale `show Timeline` go nie wprowadza. `dart:math` z prefiksem nie wprowadza żadnych nazw bez prefiksu. Własna deklaracja `log` i tak przesłoniłaby importy — konflikt powstałby dopiero przy dwóch importach bez prefiksu dostarczających `log`.

```dart
import 'dart:developer' show Timeline;
import 'dart:math' as math;

String log(String s) => 'LOG: $s';

void main() {
  final wynik = Timeline.timeSync(
    'obliczenia',
    () => math.log(math.e * math.e),
  );
  print(log('wynik = $wynik'));
}
// Oczekiwane wyjście:
// LOG: wynik = 2.0
```

</details>

---

**Następny moduł:** [Rozszerzenia: extension methods i extension types](02-extensions.md)
