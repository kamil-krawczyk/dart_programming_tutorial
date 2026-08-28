---
id: "13.1"
title: "Od Darta do Fluttera"
difficulty: "intermediate"
section: "13-next"
prerequisites:
  - "Klasy i konstruktory"
  - "Modyfikatory klas i klasy zapieczętowane"
  - "Event loop, Future i async/await"
  - "Strumienie (Stream) i async*"
  - "Projekt końcowy: narzędzie CLI"
---

# 13.1 Od Darta do Fluttera

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Klasy i konstruktory](../05-oop/01-classes-constructors.md), [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md), [Event loop, Future i async/await](../08-async/01-async-await.md), [Strumienie (Stream) i async*](../08-async/02-streams.md), [Projekt końcowy: narzędzie CLI](../12-project/01-capstone.md)
- **Cele nauki:**
  1. Rozpoznawać w kodzie Fluttera konstrukcje Darta poznane w tym samouczku i rozumieć, dlaczego Flutter ich używa
  2. Rozumieć model „UI = funkcja stanu”: niezmienne widżety, `const`, przebudowa drzewa
  3. Wiedzieć, jak `Future`, `Stream` i isolate'y przekładają się na płynny interfejs
  4. Mieć konkretny plan dalszej nauki Fluttera

## W pigułce

Wiele decyzji Fluttera wynika wprost z cech Darta poznanych w tym samouczku:

| Flutter | Mechanizm Darta i co z niego wynika |
|---------|-------------------------------------|
| `build()` zwraca drzewo widżetów na podstawie stanu | UI to funkcja stanu, zapisana jako jedno wyrażenie z `collection if`/`for` |
| widżety niezmienne, tworzone na nowo przy każdej przebudowie | klasy z polami `final` i `const` konstruktorami — tanie, krótko żyjące obiekty |
| `setState` / `ChangeNotifier` | zmiana stanu + sygnał „przebuduj”; stan zastępujesz nowym obiektem, nie mutujesz |
| główny isolate rysuje 60–120 klatek/s | pętla zdarzeń, której nie wolno blokować obliczeniami |
| `Isolate.run` / `compute` dla ciężkiej pracy | obliczenia w osobnym isolacie, wynik wraca jako `Future` |
| `FutureBuilder` / `StreamBuilder` | `Future` i `Stream` wpięte w drzewo — przebudowa po każdym wyniku lub zdarzeniu |
| hot reload / build release | JIT na maszynie wirtualnej / AOT do kodu maszynowego |

Sam Flutter to biblioteka w Darcie — nie ma w nim „innego języka”. Każda konstrukcja z poniższych sekcji to zwykły Dart, który już znasz. Bloki z kodem Fluttera (oznaczone `// Flutter — tylko do czytania`) nie uruchomią się bez Flutter SDK; bloki ```` ```dart ```` to czysty Dart pokazujący ten sam mechanizm.

## Widżety to niezmienne obiekty z `const` konstruktorami

Interfejs we Flutterze opisujesz drzewem **widżetów** — obiektów, które mówią, *jak* coś ma wyglądać, a nie *są* tym czymś na ekranie. Przy każdej zmianie stanu Flutter wywołuje `build()` i dostaje nowe drzewo, porównuje je ze starym i aktualizuje tylko to, co się zmieniło. Widżety są więc tanie i jednorazowe, a wszystkie ich pola są `final`.

```dart nocheck
// Flutter — tylko do czytania
class Powitanie extends StatelessWidget {
  const Powitanie({super.key, required this.imie});

  final String imie;

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Text('Cześć, $imie!'),
    );
  }
}
```

Co tu jest z Darta:

- **`const` konstruktor** ([moduł 5.1](../05-oop/01-classes-constructors.md)) — skoro wszystkie pola są `final`, obiekt może powstać w czasie kompilacji. `const EdgeInsets.all(16)` to jedna, kanoniczna instancja współdzielona przez całą aplikację.
- **`super.key`** — super-parametr przekazujący `key` do konstruktora klasy bazowej.
- **Nazwane parametry z `required`** — o nich w następnej sekcji.

Dlaczego `const` ma znaczenie dla wydajności: Flutter, porównując stare i nowe drzewo, sprawdza najpierw `identical(stary, nowy)`. Jeśli to ten sam obiekt, całe poddrzewo jest pomijane bez wywoływania `build()`. Czysty Dart pokazuje mechanizm:

```dart
class Odstep {
  final double wartosc;
  const Odstep(this.wartosc);
}

Odstep zbuduj() => const Odstep(16); // jak `const EdgeInsets.all(16)` w build()

void main() {
  final a = zbuduj();
  final b = zbuduj();
  print(identical(a, b)); // ten sam obiekt przy każdym „buildzie”

  final c = Odstep(16); // bez const: nowy obiekt przy każdym wywołaniu
  final d = Odstep(16);
  print(identical(c, d));
  print(identical(const Odstep(16), const Odstep(16)));
}
// Oczekiwane wyjście:
// true
// false
// true
```

> **We Flutterze:** zestaw lintów `flutter_lints` podpowiada `prefer_const_constructors` — dodawaj `const` wszędzie, gdzie się da. W Darcie `const` nie ogranicza się do liczb i napisów: stałą może być całe drzewo obiektów.

## Nazwane parametry: konstruktory widżetów

Typowy widżet ma kilkanaście opcjonalnych właściwości. Zamiast osobnej struktury opcji czy budowniczego (builder) Dart ma to wbudowane — parametry nazwane z wartościami domyślnymi i `required` ([moduł 3.1](../03-functions/01-declarations-params.md)):

```dart nocheck
// Flutter — tylko do czytania
ElevatedButton(
  onPressed: zapisz,
  style: ElevatedButton.styleFrom(padding: const EdgeInsets.all(12)),
  child: const Text('Zapisz'),
)
```

Konwencja Fluttera: `child`/`children` jest **ostatnim** argumentem, żeby drzewo czytało się z góry na dół. Formatter (`dart format`, moduł 0.2) łamie takie wywołania w pionie, więc zagnieżdżone widżety układają się w czytelne wcięcia.

## Drzewo widżetów jako wyrażenie: `collection if` i `for`

`build()` zwraca **jedno wyrażenie**. Warunkowe i powtarzane elementy wstawiasz bezpośrednio do listy dzieci przez `if`, `for` i rozwinięcie `...` w literale kolekcji ([moduł 1.5](../01-basics/05-collections.md)). Czysty Dart z napisami zamiast widżetów:

```dart
List<String> zbudujListe({
  required List<String> zadania,
  required bool ladowanie,
  String? blad,
}) {
  return [
    'Nagłówek: Moje zadania',
    if (ladowanie) 'Wskaźnik ładowania',
    ?blad, // null-aware element: dodany tylko, gdy nie jest null
    for (final (i, z) in zadania.indexed) 'Wiersz ${i + 1}: $z',
    if (zadania.isEmpty && !ladowanie) 'Pusto — dodaj pierwsze zadanie',
  ];
}

void main() {
  zbudujListe(
    zadania: ['kupić mleko', 'napisać testy'],
    ladowanie: false,
  ).forEach(print);
  print('---');
  zbudujListe(zadania: [], ladowanie: true, blad: 'Brak sieci').forEach(print);
}
// Oczekiwane wyjście:
// Nagłówek: Moje zadania
// Wiersz 1: kupić mleko
// Wiersz 2: napisać testy
// ---
// Nagłówek: Moje zadania
// Wskaźnik ładowania
// Brak sieci
```

We Flutterze wygląda to identycznie, tylko elementami są widżety:

```dart nocheck
// Flutter — tylko do czytania
Column(
  children: [
    const Text('Moje zadania'),
    if (ladowanie) const CircularProgressIndicator(),
    for (final z in zadania) ListTile(title: Text(z.tytul)),
  ],
)
```

Bez tych konstrukcji musiałbyś budować listę dzieci imperatywnie przed `return` — kod UI szybko staje się wtedy nieczytelny.

## Callbacki i domknięcia

Interakcje to funkcje przekazywane jako parametry: `onPressed`, `onChanged`, `onTap`. Typy pochodzą z `typedef` ([moduł 3.2](../03-functions/02-lambdas-typedef.md)): `VoidCallback` to `void Function()`, `ValueChanged<T>` to `void Function(T)`. Domknięcie ([moduł 3.3](../03-functions/03-closures-hof.md)) przechwytuje zmienne z otoczenia — zwykle stan widżetu.

```dart nocheck
// Flutter — tylko do czytania
class Licznik extends StatefulWidget {
  const Licznik({super.key});

  @override
  State<Licznik> createState() => _LicznikState();
}

class _LicznikState extends State<Licznik> {
  int _wartosc = 0;

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Text('$_wartosc'),
        IconButton(
          icon: const Icon(Icons.add),
          onPressed: () => setState(() => _wartosc++),
        ),
      ],
    );
  }
}
```

`StatefulWidget` dzieli się na dwie klasy: niezmienny widżet (konfiguracja) i długożyjący obiekt `State` (zmienny stan). `setState` przyjmuje funkcję, która zmienia stan, a potem oznacza widżet do przebudowy. Pole `_wartosc` jest prywatne w bibliotece (pliku) — stąd konwencja `_LicznikState` ([moduł 9.1](../09-libraries/01-libraries-packages.md)).

> **Pułapka:** `onPressed: zapisz` przekazuje funkcję, a `onPressed: zapisz()` **wywołuje ją od razu** podczas budowania i przekazuje wynik. Typ zwykle to wyłapie (`void` nie jest funkcją), ale gdy `zapisz` zwraca funkcję albo gdy parametr ma typ `dynamic`, błąd ujawni się dopiero w działaniu: akcja wykona się przy każdym `build()`. Patrz ćwiczenie 1.

## Stan, niezmienność i `copyWith`

Większość rozwiązań do zarządzania stanem (`ValueNotifier`, Provider, Riverpod, Bloc) działa tak samo: trzymasz **niezmienny** obiekt stanu, a zmiana polega na zastąpieniu go nowym. Powiadomienie o zmianie zależy od porównania starego i nowego obiektu — dlatego mutowanie stanu „w miejscu” nie odświeży ekranu (ćwiczenie 2).

Idiom tworzenia zmodyfikowanej kopii to metoda `copyWith`:

```dart
class const StanKoszyka(
  final List<String> produkty, {
  final bool zapisywanie = false,
}) {
  StanKoszyka copyWith({List<String>? produkty, bool? zapisywanie}) =>
      StanKoszyka(
        produkty ?? this.produkty,
        zapisywanie: zapisywanie ?? this.zapisywanie,
      );

  @override
  String toString() => 'StanKoszyka($produkty, zapisywanie: $zapisywanie)';
}

void main() {
  const poczatkowy = StanKoszyka([]);
  final poDodaniu = poczatkowy.copyWith(
    produkty: [...poczatkowy.produkty, 'chleb'],
  );
  final wTrakcie = poDodaniu.copyWith(zapisywanie: true);

  print(poczatkowy);
  print(poDodaniu);
  print(wTrakcie);
  // lista jest współdzielona przez obie kopie:
  print(identical(poDodaniu.produkty, wTrakcie.produkty));
}
// Oczekiwane wyjście:
// StanKoszyka([], zapisywanie: false)
// StanKoszyka([chleb], zapisywanie: false)
// StanKoszyka([chleb], zapisywanie: true)
// true
```

Obiekty są referencjami (moduł 0.1), więc kopię trzeba zrobić jawnie, a niezmienność zapewniają pola `final`. Zwróć uwagę, że kopia jest płytka — lista jest współdzielona, więc też musi być traktowana jako niezmienna (nowa lista przez `[...stara, nowy]`, nigdy `add`). Generowanie `copyWith`, `==` i `hashCode` automatyzują pakiety takie jak `freezed`.

## Asynchroniczność: nigdy nie blokuj głównego isolate'u

Wszystko, co dotyczy UI — `build()`, obsługa dotyku, animacje — wykonuje się w głównym isolacie, który ma ok. 16 ms (przy 60 Hz) na przygotowanie klatki. Z [modułu 8.1](../08-async/01-async-await.md) wiesz, że `await` na I/O nie blokuje wątku, a pętla obliczeniowa — tak.

- **Sieć, pliki, baza danych** → `Future` + `async`/`await`. Interfejs rysuje się dalej w trakcie czekania.
- **Ciężkie obliczenia** (parsowanie dużego JSON-a, przetwarzanie obrazu, analiza logów jak w [module 12.1](../12-project/01-capstone.md)) → `Isolate.run` (we Flutterze także `compute`) — [moduł 8.4](../08-async/04-isolates.md).

Flutter ma dwa widżety, które „wpinają” asynchroniczność w drzewo:

```dart nocheck
// Flutter — tylko do czytania
FutureBuilder<List<Zadanie>>(
  future: _zadania, // Future utworzony RAZ, np. w initState — nie w build()!
  builder: (context, snapshot) => switch (snapshot) {
    AsyncSnapshot(hasError: true, :final error) => Text('Błąd: $error'),
    AsyncSnapshot(hasData: true, :final data!) => ListaZadan(data),
    _ => const CircularProgressIndicator(),
  },
)
```

`StreamBuilder` działa analogicznie dla `Stream` ([moduł 8.2](../08-async/02-streams.md)): przebudowuje się przy każdym zdarzeniu — jak pętla `await for`, która po każdej wartości odświeża widok. Dwie zasady, których złamanie jest najczęstszym błędem początkujących:

1. **Nie twórz `Future` w `build()`.** `build()` może być wołane wiele razy na sekundę; `future: pobierzZadania()` wysłałoby żądanie przy każdej przebudowie. Utwórz go raz (np. w `initState`) i zapamiętaj w polu.
2. **Po `await` sprawdź `mounted`** (we `State`) albo `context.mounted`, zanim użyjesz `context` lub wywołasz `setState`. Użytkownik mógł w międzyczasie zamknąć ekran, a wtedy `State` jest już usunięty z drzewa i `setState` zgłosi błąd.

## `sealed` i `switch`: stany ekranu

Ekran ładujący dane ma zwykle kilka wykluczających się stanów. Modelowanie ich klasą `sealed` ([moduł 5.5](../05-oop/05-class-modifiers.md)) i wyrażeniem `switch` ([moduł 7.1](../07-records-patterns/01-records-patterns.md)) gwarantuje, że `build()` obsłuży każdy z nich:

```dart
sealed class StanEkranu {}

class Ladowanie extends StanEkranu {}

class Dane extends StanEkranu {
  final List<String> elementy;
  Dane(this.elementy);
}

class Blad extends StanEkranu {
  final String komunikat;
  Blad(this.komunikat);
}

// W prawdziwej aplikacji ta funkcja byłaby metodą build() i zwracała Widget.
String zbuduj(StanEkranu stan) => switch (stan) {
  Ladowanie() => '[kręcące się kółko]',
  Dane(elementy: []) => '[pusto]',
  Dane(:final elementy) => '[lista: ${elementy.join(', ')}]',
  Blad(:final komunikat) => '[błąd: $komunikat] [Spróbuj ponownie]',
};

void main() {
  for (final stan in [
    Ladowanie(),
    Dane([]),
    Dane(['Ala', 'Ola']),
    Blad('timeout'),
  ]) {
    print(zbuduj(stan));
  }
}
// Oczekiwane wyjście:
// [kręcące się kółko]
// [pusto]
// [lista: Ala, Ola]
// [błąd: timeout] [Spróbuj ponownie]
```

Dodanie nowego stanu (np. `Odswiezanie`) sprawi, że kompilator wskaże każdy `switch`, który go nie obsługuje. Gałąź `_` (domyślna) by to ukryła — dlatego w takich `switch` jej nie piszesz. Ten wzorzec jest podstawą biblioteki Bloc (stany i zdarzenia jako klasy `sealed`) i jest zalecany przez dokumentację Fluttera dotyczącą architektury aplikacji.

## Enumy, rekordy i wzorce

- **Enumy z polami** ([moduł 5.4](../05-oop/04-enums.md)) opisują skończone zbiory opcji UI: zakładki nawigacji (ikona + etykieta), tryby motywu, sortowanie. Flutter sam ich używa (`MainAxisAlignment.center`, `TextAlign.left`). Dzięki dot shorthands (Dart 3.10) piszesz `mainAxisAlignment: .center`, gdy typ parametru jest znany.
- **Rekordy** ([moduł 7.1](../07-records-patterns/01-records-patterns.md)) przydają się do zwracania kilku wartości z funkcji pomocniczych (`(szerokosc, wysokosc)`), jako klucze map i w `switch` po kilku wartościach naraz, np. `switch ((zalogowany, ladowanie))`.
- **Wzorce obiektowe** destrukturyzują `AsyncSnapshot`, `MediaQueryData` czy własne stany, jak w przykładzie z `FutureBuilder` wyżej.

## Rozszerzenia: wygodny dostęp do `BuildContext`

`BuildContext` to uchwyt do miejsca widżetu w drzewie. Przez niego sięgasz po motyw, rozmiar ekranu, tłumaczenia czy nawigację: `Theme.of(context).colorScheme.primary`. Rozszerzenia ([moduł 9.2](../09-libraries/02-extensions.md)) skracają te wywołania:

```dart nocheck
// Flutter — tylko do czytania
extension KontekstX on BuildContext {
  ThemeData get motyw => Theme.of(this);
  ColorScheme get kolory => Theme.of(this).colorScheme;
  bool get waskiEkran => MediaQuery.sizeOf(this).width < 600;
}

// użycie w build():
Container(color: context.kolory.primary, child: ...)
```

Rozszerzenie dodaje metody do typu z cudzego pakietu (tu z samego Fluttera) statycznie — bez dziedziczenia i bez opakowywania.

## Mixiny w `State`

Animacje wymagają „zegara” zsynchronizowanego z odświeżaniem ekranu. Dostarcza go mixin ([moduł 5.3](../05-oop/03-mixins.md)) dołączany do klasy stanu:

```dart nocheck
// Flutter — tylko do czytania
class _PulsState extends State<Puls> with SingleTickerProviderStateMixin {
  late final AnimationController _kontroler = AnimationController(
    vsync: this, // `this` jest TickerProviderem dzięki mixinowi
    duration: const Duration(seconds: 1),
  )..repeat(reverse: true);

  @override
  void dispose() {
    _kontroler.dispose(); // zwolnij zasoby, gdy widżet znika z drzewa
    super.dispose();
  }

  @override
  Widget build(BuildContext context) =>
      FadeTransition(opacity: _kontroler, child: widget.child);
}
```

Widać tu kilka konstrukcji naraz: mixin `with` (zachowanie dołączone do klasy bez dziedziczenia po niej), `late final` z inicjalizatorem (pole tworzone leniwie przy pierwszym użyciu, kiedy `this` już istnieje — [moduł 1.3](../01-basics/03-null-safety.md)) i kaskada `..repeat(...)` (wywołanie metody na nowym obiekcie z zachowaniem go jako wyniku). Zwróć uwagę na `dispose`: zasoby takie jak kontrolery, subskrypcje strumieni (`StreamSubscription.cancel`) i timery musisz zwalniać sam — GC nie zamknie ich za ciebie, tak jak nie zamknie otwartego pliku.

## Kaskady

Kaskada `..` ([moduł 1.2](../01-basics/02-operators.md)) jest wszechobecna przy konfiguracji obiektów, które nie są widżetami — pędzli w `CustomPainter`, kontrolerów, ścieżek:

```dart nocheck
// Flutter — tylko do czytania
final pedzel = Paint()
  ..color = Colors.blue
  ..strokeWidth = 4
  ..style = PaintingStyle.stroke;
```

## Hot reload, JIT i AOT

Z [modułu 0.1](../00-start/01-dart-w-pigulce.md) wiesz, że Dart ma dwa tryby kompilacji. Flutter wykorzystuje oba:

| Tryb | Kompilacja | Do czego | Cechy |
|------|-----------|----------|-------|
| **debug** (`flutter run`) | JIT | rozwój | hot reload (podmiana kodu w działającej aplikacji, stan zachowany), `assert` włączone, DevTools, wolniejsze działanie |
| **profile** (`flutter run --profile`) | AOT | pomiary wydajności | prawie jak release, ale z narzędziami do profilowania |
| **release** (`flutter build apk/ipa/...`) | AOT | publikacja | kod maszynowy, szybki start, bez `assert`, mały rozmiar |

Hot reload działa, bo maszyna wirtualna JIT umie podmienić kod funkcji w locie i ponownie wywołać `build()` — stan obiektów `State` zostaje zachowany. Konsekwencja: zmiany w `initState` czy w inicjalizatorach pól globalnych nie zadziałają po hot reload — potrzebny jest hot restart. Nigdy nie oceniaj wydajności w trybie debug: JIT i dodatkowe sprawdzenia potrafią spowolnić aplikację kilkukrotnie.

## Plan dalszej nauki

1. **Instalacja.** Zainstaluj Flutter SDK według [docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install) i uruchom `flutter doctor`. Pamiętaj z [modułu 0.2](../00-start/02-narzedzia-i-projekt.md): Flutter zawiera Darta — usuń osobną instalację z `PATH` albo upewnij się, że `which dart` wskazuje na katalog Fluttera. Najszybciej zaczniesz od celu **desktop** (macOS/Linux/Windows) albo **web** — nie potrzebujesz emulatora.
2. **Pierwsza aplikacja.** `flutter create moja_app`, `flutter run`, zmień tekst i naciśnij `r` (hot reload). Przeczytaj wygenerowany `lib/main.dart` — rozpoznasz w nim `const` konstruktory, `StatefulWidget`, `setState` i nazwane parametry.
3. **Oficjalne materiały.** Codelab „Your first Flutter app” i ścieżka nauki na [docs.flutter.dev](https://docs.flutter.dev) (sekcje o układzie — *layout*, interaktywności i zarządzaniu stanem), seria „Widget of the Week” na kanale Flutter na YouTube, katalog widżetów w dokumentacji.
4. **Co zbudować najpierw** (od najprostszego):
   - **Licznik → lista zadań** z dodawaniem, usuwaniem i stanem w `StatefulWidget`. Potem przenieś stan do `ValueNotifier` lub `ChangeNotifier` i zobacz, dlaczego niezmienność ma znaczenie.
   - **Interfejs dla `logstat` z modułu 12.1.** Kod z `lib/` jest zwykłym pakietem Darta — dodaj go do aplikacji Fluttera jako zależność ścieżkową (`logstat: {path: ../logstat}`), wybierz plik, uruchom analizę przez `Isolate.run` i wyświetl raport. Nauczysz się przy tym układu, `FutureBuilder`, stanów `sealed` (ładowanie/dane/błąd) i tego, że logika bez zależności od UI przenosi się 1:1.
   - **Aplikacja sieciowa:** lista elementów z publicznego API (`package:http`), parsowanie JSON-a (`fromJson`, [moduł 10.5](../10-standard-library/05-dart-convert.md)), odświeżanie przeciągnięciem, obsługa błędów i braku sieci.
5. **Testy.** `flutter test` uruchamia testy jednostkowe dokładnie tak jak w [module 11.1](../11-testing/01-testing.md), plus testy widżetów (`testWidgets`). Zacznij od testowania logiki (stan, parsowanie) — to czysty Dart.
6. **Zarządzanie stanem i architektura.** Po kilku ekranach przeczytaj przewodnik po architekturze aplikacji w dokumentacji Fluttera i wybierz jedno rozwiązanie (Provider lub Riverpod są dobrym startem). Wszystkie opierają się na tym, co już znasz: niezmiennych obiektach, `Stream`/`Future`, `sealed` i rozszerzeniach.

## Podsumowanie

- Flutter to biblioteka w czystym Darcie — każda konstrukcja w kodzie Fluttera to Dart z tego samouczka.
- Widżety są niezmiennymi obiektami z `const` konstruktorami; `const` pozwala Flutterowi pominąć przebudowę całych poddrzew.
- Nazwane i wymagane parametry zastępują struktury opcji; `collection if`/`for` i `?element` pozwalają pisać drzewo widżetów jako jedno wyrażenie.
- Interakcje to callbacki i domknięcia; `onPressed: f` przekazuje funkcję, `onPressed: f()` ją wywołuje.
- Stan zmieniasz, zastępując niezmienny obiekt nowym (`copyWith`), a nie mutując go w miejscu.
- Główny isolate rysuje interfejs: I/O przez `Future`/`Stream` (`FutureBuilder`, `StreamBuilder`), obliczenia przez `Isolate.run`. Nie twórz `Future` w `build()`, sprawdzaj `mounted` po `await`.
- `sealed` + `switch` modelują stany ekranu z gwarancją kompletności; rozszerzenia upraszczają dostęp do `BuildContext`; mixiny dostarczają m.in. zegar animacji.
- Debug = JIT z hot reload, release = AOT. Wydajność mierz w trybie profile.

## Ćwiczenia

### Ćwiczenie 1: Kiedy wykona się akcja? (Przewidź wynik)

Poniżej czysty Dart naśladujący przycisk. Co wypisze program?

```dart
class Przycisk {
  final String etykieta;
  final void Function()? onPressed;
  const Przycisk(this.etykieta, {this.onPressed});

  void nacisnij() {
    final akcja = onPressed;
    if (akcja == null) {
      print('$etykieta: wyłączony');
    } else {
      akcja();
    }
  }
}

void Function() zapisz(String co) {
  print('przygotowuję zapis: $co');
  return () => print('zapisano: $co');
}

void main() {
  print('build');
  final przyciski = [
    Przycisk('A', onPressed: zapisz('A')),
    Przycisk('B', onPressed: () => zapisz('B')()),
    const Przycisk('C'),
  ];
  print('klik');
  for (final p in przyciski) {
    p.nacisnij();
  }
}
// Oczekiwane wyjście:
// build
// przygotowuję zapis: A
// klik
// zapisano: A
// przygotowuję zapis: B
// zapisano: B
// C: wyłączony
```

<details>
<summary>Odpowiedź</summary>

- `onPressed: zapisz('A')` **wywołuje** `zapisz` w trakcie „budowania” — stąd `przygotowuję zapis: A` przed `klik`. Kompiluje się, bo `zapisz` zwraca funkcję o pasującym typie. We Flutterze ten kod wykonywałby się przy każdym `build()`, czyli potencjalnie dziesiątki razy na sekundę.
- `onPressed: () => zapisz('B')()` przekazuje domknięcie; cała praca dzieje się dopiero po kliknięciu.
- `onPressed: null` to we Flutterze umowny sposób na **wyłączenie** przycisku (`ElevatedButton` rysuje się wtedy na szaro). Stąd typ `void Function()?` — nullable typ funkcyjny.
- `const Przycisk('C')` jest możliwe, bo wszystkie pola są `final`, a domyślne `onPressed` to stała `null`.

</details>

### Ćwiczenie 2: Ekran się nie odświeża (Znajdź błąd)

`Obserwowany<T>` naśladuje `ValueNotifier` z Fluttera: powiadamia słuchaczy tylko wtedy, gdy nowa wartość jest różna (`!=`) od starej. Programista dodaje produkt do koszyka, ale „ekran” (słuchacz) się nie odświeża. Dlaczego? Popraw `main`, nie zmieniając klasy.

```dart
class Obserwowany<T> {
  T _wartosc;
  final _sluchacze = <void Function(T)>[];

  Obserwowany(this._wartosc);

  T get wartosc => _wartosc;
  set wartosc(T nowa) {
    if (nowa == _wartosc) return; // jak ValueNotifier: brak zmiany = cisza
    _wartosc = nowa;
    for (final s in _sluchacze) {
      s(nowa);
    }
  }

  void sluchaj(void Function(T) sluchacz) => _sluchacze.add(sluchacz);
}

void main() {
  final koszyk = Obserwowany<List<String>>(['chleb']);
  koszyk.sluchaj((produkty) => print('odśwież ekran: $produkty'));

  koszyk.wartosc.add('masło'); // nawyk: zmień listę w miejscu
  koszyk.wartosc = koszyk.wartosc;
  print('w koszyku: ${koszyk.wartosc}');
}
// Oczekiwane wyjście:
// w koszyku: [chleb, masło]
```

<details>
<summary>Odpowiedź</summary>

`koszyk.wartosc.add('masło')` modyfikuje **tę samą** listę, którą trzyma `Obserwowany` (referencja, nie kopia — moduł 0.1). Przypisanie `koszyk.wartosc = koszyk.wartosc` przekazuje tę samą referencję, więc `nowa == _wartosc` jest prawdą (`==` list to tożsamość) i nikt nie zostaje powiadomiony. Dane się zmieniły, ale „ekran” o tym nie wie — klasyczny błąd we Flutterze z `ValueNotifier`, Providerem czy Blokiem.

Poprawka: traktuj stan jako niezmienny i przypisz **nową** listę:

```dart
class Obserwowany<T> {
  T _wartosc;
  final _sluchacze = <void Function(T)>[];

  Obserwowany(this._wartosc);

  T get wartosc => _wartosc;
  set wartosc(T nowa) {
    if (nowa == _wartosc) return;
    _wartosc = nowa;
    for (final s in _sluchacze) {
      s(nowa);
    }
  }

  void sluchaj(void Function(T) sluchacz) => _sluchacze.add(sluchacz);
}

void main() {
  final koszyk = Obserwowany<List<String>>(['chleb']);
  koszyk.sluchaj((produkty) => print('odśwież ekran: $produkty'));

  koszyk.wartosc = [...koszyk.wartosc, 'masło']; // nowa lista = nowy stan
  print('w koszyku: ${koszyk.wartosc}');
}
// Oczekiwane wyjście:
// odśwież ekran: [chleb, masło]
// w koszyku: [chleb, masło]
```

Aby uniemożliwić taki błąd, możesz trzymać w stanie `List.unmodifiable(...)` — wtedy `add` rzuci `UnsupportedError` od razu, zamiast po cichu zepsuć odświeżanie.

</details>

### Ćwiczenie 3: Stany logowania (Zadanie)

Zamodeluj ekran logowania jako klasę `sealed StanLogowania` z czterema podtypami: `Niezalogowany`, `Logowanie`, `Zalogowany` (z polem `uzytkownik`) i `BladLogowania` (z polem `komunikat`). Napisz:

- funkcję `String ekran(StanLogowania s)` z wyrażeniem `switch` (bez gałęzi `_`), która opisuje, co widać na ekranie,
- funkcję `Stream<StanLogowania> zaloguj(String login, String haslo)` jako generator `async*`: emituje `Logowanie`, czeka 10 ms (udawane żądanie sieciowe), a potem `Zalogowany` (gdy hasło to `tajne`) albo `BladLogowania('Złe hasło')`,
- `main`, który wypisuje ekran dla stanu początkowego, a potem dla każdego stanu z dwóch prób logowania (złe i dobre hasło) — tak, jak zrobiłby to `StreamBuilder`.

Oczekiwane wyjście:

```
[formularz logowania]
[kółko: logowanie ala...]
[formularz + błąd: Złe hasło]
[kółko: logowanie ala...]
[ekran główny: witaj, ala]
```

Wskazówka: `await for` po strumieniu z `async*` (moduł 8.2).

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
sealed class StanLogowania {
  const StanLogowania();
}

class Niezalogowany extends StanLogowania {
  const Niezalogowany();
}

class Logowanie extends StanLogowania {
  final String login;
  const Logowanie(this.login);
}

class Zalogowany extends StanLogowania {
  final String uzytkownik;
  const Zalogowany(this.uzytkownik);
}

class BladLogowania extends StanLogowania {
  final String komunikat;
  const BladLogowania(this.komunikat);
}

String ekran(StanLogowania s) => switch (s) {
  Niezalogowany() => '[formularz logowania]',
  Logowanie(:final login) => '[kółko: logowanie $login...]',
  Zalogowany(:final uzytkownik) => '[ekran główny: witaj, $uzytkownik]',
  BladLogowania(:final komunikat) => '[formularz + błąd: $komunikat]',
};

Stream<StanLogowania> zaloguj(String login, String haslo) async* {
  yield Logowanie(login);
  await Future<void>.delayed(const Duration(milliseconds: 10));
  if (haslo == 'tajne') {
    yield Zalogowany(login);
  } else {
    yield const BladLogowania('Złe hasło');
  }
}

Future<void> main() async {
  print(ekran(const Niezalogowany()));
  for (final haslo in ['zgadywane', 'tajne']) {
    await for (final stan in zaloguj('ala', haslo)) {
      print(ekran(stan)); // StreamBuilder wywołałby build() z tym stanem
    }
  }
}
// Oczekiwane wyjście:
// [formularz logowania]
// [kółko: logowanie ala...]
// [formularz + błąd: Złe hasło]
// [kółko: logowanie ala...]
// [ekran główny: witaj, ala]
```

- Brak gałęzi `_` w `switch` to celowa decyzja: dodanie np. `WymaganeDwuetapowe` od razu wskaże `ekran()` jako miejsce do uzupełnienia.
- Strumień stanów to dokładnie model Bloca: zdarzenie (próba logowania) zamienia się w sekwencję stanów, a UI tylko je rysuje.
- Konstruktory `const` w podklasach wymagają `const` konstruktora w klasie bazowej — stąd `const StanLogowania();`.

</details>

### Ćwiczenie 4: Opcje widżetu (Przepisz idiomatycznie)

Poniższy kod przekazuje konfigurację komponentu przez zmienny obiekt opcji, a wartości domyślne uzupełnia w funkcji fabrykującej. Działa, ale nie wygląda jak kod Darta. Przepisz go w stylu konstruktora widżetu: parametry nazwane, `required` dla wymaganych, wartości domyślne w sygnaturze, `const` konstruktor.

```dart
class KartaOpcje {
  String tytul = ''; // wymagane
  String podtytul = ''; // opcjonalne
  double wysokosc = 0;
  bool klikalna = false;
}

KartaOpcje nowaKarta(KartaOpcje o) {
  if (o.wysokosc == 0) {
    o.wysokosc = 72;
  }
  return o;
}

void main() {
  final k = nowaKarta(
    KartaOpcje()
      ..tytul = 'Ustawienia'
      ..klikalna = true,
  );
  print('${k.tytul}|${k.podtytul}|${k.wysokosc}|${k.klikalna}');
}
// Oczekiwane wyjście:
// Ustawienia||72.0|true
```

<details>
<summary>Rozwiązanie referencyjne</summary>

```dart
class Karta {
  final String tytul;
  final String? podtytul;
  final double wysokosc;
  final bool klikalna;

  const Karta({
    required this.tytul,
    this.podtytul,
    this.wysokosc = 72,
    this.klikalna = false,
  });

  @override
  String toString() => '$tytul|${podtytul ?? ''}|$wysokosc|$klikalna';
}

void main() {
  const k = Karta(tytul: 'Ustawienia', klikalna: true);
  print(k);
}
// Oczekiwane wyjście:
// Ustawienia||72.0|true
```

- `required this.tytul` — brak tytułu to błąd kompilacji, a nie pusty napis (wartość domyślna `''` jest nieodróżnialna od „nie podano”).
- `podtytul` jest `String?`: „brak” to `null`, a nie pusty napis.
- Domyślne wartości stoją w sygnaturze, więc nie trzeba sprawdzać `if (o.wysokosc == 0)` — wersja wyjściowa nie odróżnia „podano 0” od „nie podano”, a tu jawne `wysokosc: 0` jest respektowane.
- Wszystkie pola są `final`, więc obiekt jest niezmienny i może być `const`. W wersji wyjściowej `nowaKarta` modyfikowała przekazany obiekt — wywołujący dostawał zmieniony **ten sam** obiekt (referencja, moduł 0.1).
- Dokładnie tak wyglądają konstruktory widżetów Fluttera, np. `ListTile({super.key, this.leading, this.title, this.subtitle, this.dense, ...})`.

</details>

---

**Koniec samouczka.** Wróć do [spisu treści](../README.md), żeby powtórzyć wybrane moduły, albo zacznij od pierwszego kroku planu nauki Fluttera powyżej.
