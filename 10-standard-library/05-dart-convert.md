---
id: "10.5"
title: "dart:convert — JSON i kodowania"
difficulty: "intermediate"
section: "10-standard-library"
prerequisites:
  - "Rekordy i dopasowywanie wzorców"
  - "Modyfikatory klas i klasy zapieczętowane"
  - "dart:io — pliki, procesy i sieć"
---

# 10.5 dart:convert — JSON i kodowania

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Rekordy i dopasowywanie wzorców](../07-records-patterns/01-records-patterns.md), [Modyfikatory klas i klasy zapieczętowane](../05-oop/05-class-modifiers.md), [dart:io — pliki, procesy i sieć](04-dart-io.md)
- **Cele nauki:**
  1. Rozumieć, co dokładnie zwraca `jsonDecode` (typy dynamiczne, `int` kontra `double`) i dlaczego nie wypełnia automatycznie twoich klas.
  2. Walidować zdekodowany JSON wzorcami map (`if (json case {...})`) zamiast łańcucha rzutowań.
  3. Pisać `toJson`/`fromJson` dla klas i hierarchii `sealed` oraz wiedzieć, kiedy sięgnąć po generator kodu.
  4. Poprawnie zamieniać tekst na bajty (`utf8`, `latin1`, `base64`) i przetwarzać duże dane strumieniowo.

---

## W pigułce

| Zadanie | W Dart (`dart:convert`) | Na co uważać |
|---------|-------------------------|--------------|
| Obiekt → JSON | `jsonEncode(v)` | Na nieznanych obiektach woła `toJson()` — po nazwie, bez interfejsu. |
| JSON → obiekt | `jsonDecode(s)` → `Map<String, dynamic>` / `List<dynamic>` | Zamianę na własne typy i walidację piszesz **sam** (`fromJson`). |
| Liczby | `1` → `int`, `1.0` i `1e3` → `double` | `as double` na `10` rzuca wyjątek — czytaj `num` i wołaj `toDouble()`. |
| Listy | `List<dynamic>`, nawet gdy zawiera same liczby | `as List<int>` rzuca — użyj `List<int>.from` albo `.cast<int>()`. |
| Nazwy kluczy, pomijanie `null` | ręcznie w `toJson`/`fromJson` albo generator (`json_serializable`) | Brak adnotacji wbudowanych w język i brak refleksji w AOT. |
| Daty i mapy | `DateTime` → `toIso8601String()`; klucze map tylko `String` | Inne typy rzucają `JsonUnsupportedObjectError`. |
| Czytelny zapis | `JsonEncoder.withIndent('  ')` | — |
| Duży JSON | dekodowanie porcjami (`utf8.decoder.fuse(json.decoder)`) | Wynik i tak buduje się w pamięci w całości; brak API tokenów. |
| Tekst ↔ bajty | `utf8.encode(s)` → `Uint8List`, `utf8.decode(b)` | `String` to UTF-16, nie bajty; granicę przekraczasz zawsze przez kodek. |
| Base64 | `base64`, `base64Url` (zawsze z `=`), `base64Url.normalize` | Wariant bez `=` (np. JWT) robisz sam. |

Najważniejsza rzecz: w Darcie nie podajesz dekoderowi typu docelowego, który ten wypełniłby automatycznie przez refleksję. Dart nie ma refleksji w skompilowanych programach (`dart:mirrors` nie działa w AOT ani we Flutterze i jest od Darta 3.14 przestarzałe). `jsonDecode` zwraca więc **nietypowane** mapy i listy, a zamiana ich na twoje typy, łącznie z walidacją, jest twoim zadaniem.

---

## 1. `jsonEncode` i `jsonDecode`

```dart
import 'dart:convert';

void main() {
  final tekst = jsonEncode({
    'imie': 'Ewa',
    'wiek': 31,
    'wzrost': 1.68,
    'tagi': ['kotlin', 'dart'],
    'adres': null,
  });
  print(tekst);

  final dane = jsonDecode(tekst);
  print(dane['tagi'][1]); // dynamic — kompilator niczego tu nie sprawdza

  // Czytelny zapis z wcięciami.
  print(const JsonEncoder.withIndent('  ').convert({'ok': true, 'n': [1, 2]}));
}
// Oczekiwane wyjście:
// {"imie":"Ewa","wiek":31,"wzrost":1.68,"tagi":["kotlin","dart"],"adres":null}
// dart
// {
//   "ok": true,
//   "n": [
//     1,
//     2
//   ]
// }
```

Kodować da się tylko: `null`, `bool`, `num` (skończone, bez `NaN`), `String`, `List`, `Map` z kluczami `String` oraz obiekty z metodą `toJson()`. Wszystko inne rzuca `JsonUnsupportedObjectError`.

```dart
import 'dart:convert';

void main() {
  for (final wartosc in <Object?>[
    DateTime.utc(2024),
    {1: 'a'},
    double.nan,
  ]) {
    try {
      print(jsonEncode(wartosc));
    } on JsonUnsupportedObjectError catch (e) {
      print('nie da się zakodować: ${e.unsupportedObject.runtimeType}');
    }
  }

  // toEncodable — zamiana typów nieobsługiwanych, np. obcych klas bez toJson().
  print(jsonEncode(
    {'utworzono': DateTime.utc(2024, 5, 1)},
    toEncodable: (o) => o is DateTime ? o.toIso8601String() : o,
  ));
}
// Oczekiwane wyjście:
// nie da się zakodować: DateTime
// nie da się zakodować: _Map<int, String>
// nie da się zakodować: double
// {"utworzono":"2024-05-01T00:00:00.000Z"}
```

---

## 2. Co naprawdę zwraca `jsonDecode`

`jsonDecode` zwraca `dynamic`. Obiekty JSON stają się `Map<String, dynamic>`, tablice `List<dynamic>`, a liczby — i tu łatwo się pomylić, jeśli przywykłeś do jednego typu liczbowego w JSON-ie — **`int` albo `double` zależnie od zapisu**:

- `10` → `int`,
- `10.0`, `1e3` → `double`,
- liczba całkowita poza zakresem 64 bitów → `double` (po cichu traci precyzję).

```dart
import 'dart:convert';

void main() {
  final dane = jsonDecode('{"a": 10, "b": 10.0, "c": 1e3, "d": 12345678901234567890}')
      as Map<String, dynamic>;
  for (final MapEntry(:key, :value) in dane.entries) {
    print('$key: $value (${value.runtimeType})');
  }

  final lista = jsonDecode('[1, 2, 3]');
  print('${lista.runtimeType}, is List<int>? ${lista is List<int>}');
}
// Oczekiwane wyjście:
// a: 10 (int)
// b: 10.0 (double)
// c: 1000.0 (double)
// d: 12345678901234567000.0 (double)
// List<dynamic>, is List<int>? false
```

Z tego wynikają dwie klasyczne pułapki:

1. **`as double` na liczbie bez kropki rzuca wyjątek.** Serwer wysłał `"cena": 10`, a ty oczekujesz ceny ułamkowej. Bezpiecznie: `(json['cena'] as num).toDouble()`, co przyjmie oba zapisy.
2. **`as List<int>` na zdekodowanej liście rzuca wyjątek.** Lista ma typ `List<dynamic>`, nawet jeśli zawiera same liczby. Użyj `List<int>.from(x)` (kopia, sprawdza od razu) albo `(x as List).cast<int>()` (leniwy widok, sprawdza dopiero przy odczycie elementu).

```dart
import 'dart:convert';

void main() {
  final json = jsonDecode('{"cena": 10, "ids": [3, 1, 2]}') as Map<String, dynamic>;

  try {
    print(json['cena'] as double);
  } on TypeError {
    print('as double: TypeError');
  }
  print((json['cena'] as num).toDouble());

  try {
    print(json['ids'] as List<int>);
  } on TypeError {
    print('as List<int>: TypeError');
  }
  final ids = List<int>.from(json['ids'] as List)..sort();
  print(ids);
}
// Oczekiwane wyjście:
// as double: TypeError
// 10.0
// as List<int>: TypeError
// [1, 2, 3]
```

`TypeError` to `Error`, nie `Exception` (moduł [4.1](../04-errors/01-exceptions.md)), czyli w zamyśle błąd programisty, którego się nie łapie. W tym przykładzie łapiemy go tylko po to, żeby pokazać, co się dzieje. Dane z sieci waliduje się tak, żeby `TypeError` w ogóle nie powstał. O tym jest następna sekcja.

---

## 3. Walidacja wzorcami zamiast rzutowań

Częsty wzorzec „bezpiecznego parsowania” wygląda tak:

```dart
import 'dart:convert';

Map<String, dynamic>? bezpiecznyParse(String tekst) {
  try {
    return jsonDecode(tekst) as Map<String, dynamic>;
  } on FormatException {
    return null;
  }
}

void main() {
  print(bezpiecznyParse('{"ok": true}'));
  print(bezpiecznyParse('}}nie-json'));
  try {
    print(bezpiecznyParse('[1, 2]')); // poprawny JSON, ale nie obiekt
  } on TypeError {
    print('TypeError uciekł z „bezpiecznej” funkcji');
  }
}
// Oczekiwane wyjście:
// {ok: true}
// null
// TypeError uciekł z „bezpiecznej” funkcji
```

`FormatException` obejmuje tylko błędną **składnię**. Poprawny JSON o złym **kształcie** (tablica zamiast obiektu, napis zamiast liczby, brak pola) kończy się `TypeError` przy pierwszym rzutowaniu, czasem daleko od miejsca parsowania.

Dart 3 ma lepsze narzędzie: **wzorzec mapy** (moduł [7.1](../07-records-patterns/01-records-patterns.md)). Jeden `if-case` sprawdza naraz, że wartość jest mapą, że ma wymagane klucze i że wartości mają właściwe typy. Przy okazji wiąże zmienne już z poprawnymi typami. Działa jak deklaratywny opis oczekiwanego kształtu danych, a nie łańcuch ręcznych rzutowań.

```dart
import 'dart:convert';

typedef Uzytkownik = ({String imie, int wiek, String? email});

Uzytkownik parsujUzytkownika(String tekst) {
  final json = jsonDecode(tekst); // FormatException przy złej składni
  if (json case {
    'imie': String imie,
    'wiek': int wiek,
  } when wiek >= 0) {
    // Pole opcjonalne: brak klucza i null dają null, zły typ — błąd.
    final email = switch (json['email']) {
      String e => e,
      null => null,
      final inny => throw FormatException('email: oczekiwano napisu, jest $inny'),
    };
    return (imie: imie, wiek: wiek, email: email);
  }
  throw FormatException('niepoprawny użytkownik: $tekst');
}

void main() {
  for (final wejscie in [
    '{"imie": "Ewa", "wiek": 31, "email": "ewa@example.com", "extra": 1}',
    '{"imie": "Jan", "wiek": 40}',
    '{"imie": "Jan", "wiek": "40"}',
    '{"imie": "Jan"}',
    '[1, 2]',
    '{"imie": "Jan", "wiek": 40, "email": 7}',
    '{oops}',
  ]) {
    try {
      print(parsujUzytkownika(wejscie));
    } on FormatException catch (e) {
      print('odrzucono: ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// (email: ewa@example.com, imie: Ewa, wiek: 31)
// (email: null, imie: Jan, wiek: 40)
// odrzucono: niepoprawny użytkownik: {"imie": "Jan", "wiek": "40"}
// odrzucono: niepoprawny użytkownik: {"imie": "Jan"}
// odrzucono: niepoprawny użytkownik: [1, 2]
// odrzucono: email: oczekiwano napisu, jest 7
// odrzucono: Unexpected character
```

Szczegóły działania wzorca mapy:

- jest **otwarty**: nadmiarowe klucze (`"extra"`) są ignorowane,
- wymaga obecności wymienionych kluczy. Pole opcjonalne obsłuż osobno (`json['email']`) albo drugim `case`,
- `'cena': num cena` przyjmie i `10`, i `10.5`, a potem `cena.toDouble()`,
- wszystkie błędy są teraz `FormatException`, więc wywołujący łapie jeden przewidywalny typ.

> **We Flutterze:** odpowiedzi API dekoduje się dokładnie tak: `jsonDecode(response.body)` → `fromJson` z walidacją → obiekt modelu. Błąd formatu zamienia się na stan „błąd” widoczny na ekranie, a nie na czerwony ekran wyjątku.

---

## 4. Własne klasy: `toJson` i `fromJson`

Konwencja jest prosta: klasa ma metodę `toJson()`, zwracającą mapę z typami JSON, i konstruktor fabryczny `fromJson`. `jsonEncode` wywołuje `toJson()` **dynamicznie, po nazwie**. Nie ma interfejsu, który by to wymuszał, więc literówka (`tojson`) wychodzi dopiero w czasie wykonania jako `JsonUnsupportedObjectError`.

Hierarchię typów koduje się polem-dyskryminatorem. Klasa `sealed` (moduł [5.5](../05-oop/05-class-modifiers.md)) daje wyczerpujący `switch` przy dalszym przetwarzaniu.

```dart
import 'dart:convert';

sealed class Zdarzenie {
  const Zdarzenie();

  Map<String, Object?> toJson();

  factory Zdarzenie.fromJson(Object? json) => switch (json) {
        {'typ': 'logowanie', 'uzytkownik': String u} => Logowanie(u),
        {'typ': 'zakup', 'kwotaGrosze': int k, 'pozycje': List p} =>
          Zakup(k, List<String>.from(p)),
        _ => throw FormatException('nieznane zdarzenie: $json'),
      };
}

final class Logowanie extends Zdarzenie {
  final String uzytkownik;
  const Logowanie(this.uzytkownik);

  @override
  Map<String, Object?> toJson() => {'typ': 'logowanie', 'uzytkownik': uzytkownik};
}

final class Zakup extends Zdarzenie {
  final int kwotaGrosze; // pieniądze w groszach — nie w double
  final List<String> pozycje;
  const Zakup(this.kwotaGrosze, this.pozycje);

  @override
  Map<String, Object?> toJson() =>
      {'typ': 'zakup', 'kwotaGrosze': kwotaGrosze, 'pozycje': pozycje};
}

String opisz(Zdarzenie z) => switch (z) {
      Logowanie(:final uzytkownik) => '$uzytkownik się zalogował',
      Zakup(:final kwotaGrosze, :final pozycje) =>
        'zakup ${pozycje.length} szt. za ${(kwotaGrosze / 100).toStringAsFixed(2)} zł',
    };

void main() {
  final zdarzenia = <Zdarzenie>[const Logowanie('ewa'), const Zakup(1999, ['kawa'])];
  final tekst = jsonEncode(zdarzenia); // toJson() wołane automatycznie
  print(tekst);

  final odtworzone = (jsonDecode(tekst) as List).map(Zdarzenie.fromJson).toList();
  odtworzone.map(opisz).forEach(print);
}
// Oczekiwane wyjście:
// [{"typ":"logowanie","uzytkownik":"ewa"},{"typ":"zakup","kwotaGrosze":1999,"pozycje":["kawa"]}]
// ewa się zalogował
// zakup 1 szt. za 19.99 zł
```

Kilka decyzji z tego przykładu:

- `Map<String, Object?>` zamiast `Map<String, dynamic>`: z `Object?` kompilator nie pozwoli wywołać metody bez sprawdzenia typu. `dynamic` wyłącza sprawdzanie.
- `fromJson` przyjmuje `Object?`, a nie mapę. Dzięki temu da się go podać wprost do `map` i sam sprawdza, czy dostał mapę.
- Kwoty w groszach jako `int`, bo `double` nie reprezentuje dokładnie 19,99.

### Generowanie kodu

Przy kilkudziesięciu klasach ręczne `fromJson` jest żmudne. Projekty Darta używają wtedy **generatora kodu**: pakiet `json_serializable` z adnotacjami (`@JsonSerializable()`, `@JsonKey(name: 'first_name')` do zmiany nazwy klucza) i narzędziem `build_runner`, które generuje plik `*.g.dart` z funkcjami `_$OsobaFromJson`/`_$OsobaToJson`. Podobnie działają `freezed` (klasy niezmienne + unie) i `dart_mappable`. Wygenerowany kod to zwykłe rzutowania. Walidację w stylu z sekcji 3 nadal dobrze mieć na granicy systemu.

---

## 5. Duże dane: bajty, porcje i NDJSON

Typowa ścieżka danych to bajty z pliku lub sieci, potem UTF-8, potem JSON. `utf8.decoder.fuse(json.decoder)` łączy oba kroki w jeden konwerter. Maszyna wirtualna Darta ma dla tego połączenia szybką ścieżkę, która parsuje JSON wprost z bajtów.

```dart
import 'dart:convert';

void main() {
  final bajty = utf8.encode('{"miasto": "Łódź", "kod": "90-001"}');
  final dekoder = utf8.decoder.fuse(json.decoder);
  final mapa = dekoder.convert(bajty) as Map<String, dynamic>;
  print(mapa['miasto']);
}
// Oczekiwane wyjście:
// Łódź
```

> **Pułapka:** `Stream<List<int>>.transform(utf8.decoder.fuse(json.decoder))` oraz `JsonDecoder.startChunkedConversion` przyjmują dane **porcjami**, ale wynik i tak jest **jednym** obiektem zbudowanym w całości w pamięci. Unikasz tylko sklejania wejścia w jeden napis. `dart:convert` nie ma API, które pozwalałoby przetwarzać tablicę JSON element po elemencie. Plik JSON o rozmiarze 2 GB zdekodowany tak czy inaczej zajmie kilka GB w pamięci.

Gdy danych jest naprawdę dużo, stosuje się format **NDJSON** (JSON Lines): jeden obiekt JSON w linii. Przetwarza się go strumieniowo z pamięcią rzędu jednego rekordu, a każdą linię dekoduje się osobno.

```dart
import 'dart:convert';

Future<void> main() async {
  // Symulacja strumienia bajtów z sieci: granice kawałków są przypadkowe.
  final ndjson = utf8.encode(
    '{"id":1,"kwota":250}\n{"id":2,"kwota":100}\n{"id":3,"kwota":75}\n',
  );
  // Jawny typ Stream<List<int>> — patrz pułapka pod przykładem.
  final strumien = Stream<List<int>>.fromIterable([
    ndjson.sublist(0, 13),
    ndjson.sublist(13, 40),
    ndjson.sublist(40),
  ]);

  var suma = 0;
  await for (final linia in strumien
      .transform(utf8.decoder)
      .transform(const LineSplitter())) {
    if (jsonDecode(linia) case {'id': int id, 'kwota': int kwota}) {
      suma += kwota;
      print('rekord $id');
    }
  }
  print('suma: $suma');
}
// Oczekiwane wyjście:
// rekord 1
// rekord 2
// rekord 3
// suma: 425
```

`LineSplitter` rozpoznaje `\n`, `\r\n` i `\r`, a `utf8.decoder` poprawnie skleja znaki rozcięte między kawałkami. Dlatego `String.fromCharCodes` na pojedynczym kawałku byłoby błędem.

> **Pułapka:** `utf8.encode` zwraca `Uint8List`, więc `Stream.fromIterable([utf8.encode(...)])` ma typ `Stream<Uint8List>`. `utf8.decoder` to transformer dla `List<int>`, a typy generyczne transformerów nie są kowariantne „w tę stronę”. Analizator odrzuca wtedy `.transform(utf8.decoder)`, a gdy strumień przekażesz przez parametr typu `Stream<List<int>>`, błąd wychodzi dopiero w czasie wykonania (`type 'Utf8Decoder' is not a subtype of type 'StreamTransformer<Uint8List, String>'`). Rozwiązanie: tworzyć strumień jako `Stream<List<int>>` albo wywołać `.cast<List<int>>()`. Strumienie z `File.openRead()` i `Socket` mają już właściwy typ.

---

## 6. Napisy a bajty: UTF-8, Latin-1, ASCII

Jeśli przywykłeś do napisów będących ciągiem bajtów, zwróć uwagę: w Darcie `String` to ciąg jednostek **UTF-16** (moduł [1.4](../01-basics/04-strings.md)) i nie może przechowywać dowolnych bajtów. Granicę między tekstem a bajtami przekraczasz zawsze jawnie, przez kodek:

- `utf8.encode(s)` → `Uint8List` (od Darta 3.0, wcześniej `List<int>`),
- `utf8.decode(bajty)` → `String`. Niepoprawne bajty rzucają `FormatException`, chyba że podasz `allowMalformed: true` (wtedy pojawi się znak zastępczy `U+FFFD`).

```dart
import 'dart:convert';
import 'dart:typed_data';

void main() {
  const tekst = 'Zażółć';
  final Uint8List bajty = utf8.encode(tekst);
  print('${tekst.length} jednostek UTF-16, ${bajty.length} bajtów: $bajty');

  print(utf8.decode(bajty));
  final zle = String.fromCharCodes(bajty); // ŹLE: każdy bajt potraktowany jak znak
  print('fromCharCodes: ${zle.length} znaków, równe oryginałowi? ${zle == tekst}');

  try {
    utf8.decode([0x7a, 0xff]);
  } on FormatException catch (e) {
    print('FormatException: ${e.message}');
  }
  print(utf8.decode([0x7a, 0xff], allowMalformed: true));
}
// Oczekiwane wyjście:
// 6 jednostek UTF-16, 10 bajtów: [90, 97, 197, 188, 195, 179, 197, 130, 196, 135]
// Zażółć
// fromCharCodes: 10 znaków, równe oryginałowi? false
// FormatException: Invalid UTF-8 byte
// z�
```

### Latin-1 i polskie litery

`latin1` (ISO-8859-1) koduje znaki U+0000–U+00FF jako pojedyncze bajty. To kodowanie **zachodnioeuropejskie**: z polskich liter zawiera tylko `ó`. Pozostałe (`ą ć ę ł ń ś ź ż`) są w ISO-8859-2 i Windows-1250, a tych kodowań `dart:convert` nie ma. Do starych polskich plików potrzebny jest pakiet z pub.dev. `ascii` przyjmuje tylko znaki 0–127.

```dart
import 'dart:convert';

void main() {
  print(latin1.encode('Café ó'));
  for (final s in ['ą', 'ż']) {
    try {
      latin1.encode(s);
    } on ArgumentError {
      print('"$s" nie istnieje w Latin-1');
    }
  }
  // Dekodowanie Latin-1 nigdy nie zawodzi: bajt n → znak U+00nn.
  // Tak „po cichu” powstają krzaki, gdy plik w CP1250 czyta się jako Latin-1.
  print(latin1.decode([0x7a, 0xbf, 0xf3])); // w CP1250 to byłoby „zżó”
}
// Oczekiwane wyjście:
// [67, 97, 102, 233, 32, 243]
// "ą" nie istnieje w Latin-1
// "ż" nie istnieje w Latin-1
// z¿ó
```

### Base64

`base64` używa alfabetu standardowego (`+`, `/`), a `base64Url` alfabetu bezpiecznego dla adresów (`-`, `_`). Oba **zawsze** dodają dopełnienie `=`. Dekoder wymaga poprawnej długości, a `base64Url.normalize` uzupełnia brakujące `=`. Wariantu bez `=` (używanego np. w JWT) nie ma, ale robi się go w jednej linii.

```dart
import 'dart:convert';

void main() {
  const bajty = [251, 255, 191];
  print(base64.encode(bajty)); // alfabet standardowy
  print(base64Url.encode(bajty)); // alfabet URL
  print(base64Url.encode([251, 255])); // z dopełnieniem

  // „Raw” bez dopełnienia (np. w JWT):
  final bezDopelnienia = base64Url.encode([251, 255]).replaceAll('=', '');
  print(bezDopelnienia);
  print(base64Url.decode(base64Url.normalize(bezDopelnienia)));

  try {
    base64.decode('to-nie-jest!base64');
  } on FormatException catch (e) {
    print('FormatException: ${e.message}');
  }
}
// Oczekiwane wyjście:
// +/+/
// -_-_
// -_8=
// -_8
// [251, 255]
// FormatException: Invalid character
```

---

## 7. `Codec` i `Converter` w skrócie

Wszystkie kodeki w tym module (`json`, `utf8`, `latin1`, `ascii`, `base64`) to obiekty `Codec<S, T>` z metodami `encode`/`decode` i parą konwerterów `encoder`/`decoder`. Każdy `Converter<S, T>` ma `convert` dla całych danych, a przy okazji jest `StreamTransformer`, więc działa w `stream.transform(...)`. Konwertery łączy `fuse`, a `codec.inverted` zamienia kierunki. Własny `Converter` piszesz rzadko. Przydaje się, gdy chcesz wpiąć własną transformację w potok strumieni:

```dart
import 'dart:convert';

/// Zamienia linie CSV na listy pól — działa i na całym tekście, i jako transformer strumienia.
class CsvDoPol extends Converter<String, List<String>> {
  const CsvDoPol();

  @override
  List<String> convert(String linia) => linia.split(',').map((p) => p.trim()).toList();
}

Future<void> main() async {
  print(const CsvDoPol().convert('a, b ,c'));

  final linie = Stream.value('jan,40\newa,31\n')
      .transform(const LineSplitter())
      .map(const CsvDoPol().convert);
  await for (final pola in linie) {
    print(pola);
  }
}
// Oczekiwane wyjście:
// [a, b, c]
// [jan, 40]
// [ewa, 31]
```

---

## Podsumowanie

1. `jsonDecode` zwraca `dynamic`: mapy `Map<String, dynamic>`, listy `List<dynamic>`, a liczby jako `int` albo `double` według zapisu. Dla liczb ułamkowych czytaj `num` i wołaj `toDouble()`, dla list używaj `List<T>.from`/`.cast<T>()`.
2. `FormatException` łapie tylko złą składnię. Zły kształt danych kończy się `TypeError`. Waliduj wzorcem mapy `if (json case {'pole': Typ x})` i zgłaszaj `FormatException`.
3. Nie ma adnotacji wbudowanych w dekoder ani refleksji. `toJson`/`fromJson` piszesz ręcznie albo generujesz (`json_serializable`, `freezed`). `jsonEncode` woła `toJson()` dynamicznie.
4. `DateTime`, klucze inne niż `String` i `NaN` nie są kodowalne: użyj `toEncodable` lub ręcznej konwersji. Pieniądze trzymaj w `int`.
5. Dekodowanie porcjami nie oszczędza pamięci na wyniku. Duże zbiory danych przesyłaj jako NDJSON i przetwarzaj linia po linii.
6. Tekst ↔ bajty zawsze przez kodek: `utf8.encode` zwraca `Uint8List`, a `String.fromCharCodes` na bajtach UTF-8 to błąd. Latin-1 nie zawiera polskich liter poza `ó`.
7. `base64Url` zawsze dodaje `=`. Wersję „raw” robisz przez `replaceAll('=', '')` i `normalize`.

---

## Ćwiczenia

### Ćwiczenie 1: Typy po dekodowaniu (Przewidź wynik)

```dart
import 'dart:convert';

void main() {
  final d = jsonDecode('{"a": 1, "b": 1.0, "c": [1, 2], "d": {"e": null}}')
      as Map<String, dynamic>;
  print([
    d['a'] is int,
    d['b'] is int,
    d['a'] == d['b'],
    d['c'] is List<int>,
    d['d'] is Map<String, dynamic>,
    d.containsKey('e'),
    (d['d'] as Map).containsKey('e'),
  ]);
}
```

<details><summary>Odpowiedź</summary>

```
[true, false, true, false, true, false, true]
```

- `1` dekoduje się do `int`, a `1.0` do `double`. Mimo to `1 == 1.0` daje `true`, bo w Darcie porównanie liczb uwzględnia wartość, a nie typ.
- Zagnieżdżona lista ma typ `List<dynamic>`, więc `is List<int>` jest fałszywe.
- Zagnieżdżony obiekt to `Map<String, dynamic>`.
- `"e": null` to klucz obecny z wartością `null`, ale tylko w mapie zagnieżdżonej, nie na najwyższym poziomie.

</details>

### Ćwiczenie 2: Rzutowania zamiast walidacji (Znajdź błąd)

```dart
import 'dart:convert';

class Produkt {
  final String nazwa;
  final double cena;
  final List<String> tagi;
  Produkt(this.nazwa, this.cena, this.tagi);

  factory Produkt.fromJson(Map<String, dynamic> j) =>
      Produkt(j['nazwa'] as String, j['cena'] as double, j['tagi'] as List<String>);
}

Produkt? wczytaj(String body) {
  try {
    return Produkt.fromJson(jsonDecode(body) as Map<String, dynamic>);
  } on FormatException {
    return null;
  }
}

void main() {
  try {
    print(wczytaj('{"nazwa": "kawa", "cena": 12.5, "tagi": ["napoje"]}')?.nazwa);
  } on Error {
    print('awaria — błąd przeleciał przez wczytaj()');
  }
}
```

Program wypisuje „awaria” już dla poprawnego JSON-a z przykładu. Znajdź dwa błędy typów, wyjaśnij, dlaczego `try` ich nie łapie, i napisz poprawioną wersję, która dla każdego złego wejścia (składnia albo kształt) zwraca `null`. Sprawdź ją także na `{"nazwa": "herbata", "cena": 9, "tagi": []}`.

<details><summary>Odpowiedź</summary>

1. `j['tagi'] as List<String>`: zdekodowana lista to `List<dynamic>`, więc rzutowanie rzuca `TypeError`. To właśnie wywraca poprawny przykład.
2. `j['cena'] as double`: przejdzie dla `12.5`, ale dla `"cena": 9` dostaniemy `int` i `TypeError`.

`try` łapie tylko `FormatException`, czyli błędy składni. `TypeError` to `Error` i przelatuje przez `catch`. Poprawka: walidacja wzorcem, gdzie `num` akceptuje oba zapisy liczby, a `List<String>.from` sprawdza elementy.

```dart
import 'dart:convert';

class Produkt {
  final String nazwa;
  final double cena;
  final List<String> tagi;
  Produkt(this.nazwa, this.cena, this.tagi);

  static Produkt? zJson(Object? j) {
    if (j case {'nazwa': String nazwa, 'cena': num cena, 'tagi': List tagi}
        when tagi.every((t) => t is String)) {
      return Produkt(nazwa, cena.toDouble(), List<String>.from(tagi));
    }
    return null;
  }
}

Produkt? wczytaj(String body) {
  try {
    return Produkt.zJson(jsonDecode(body));
  } on FormatException {
    return null;
  }
}

void main() {
  for (final body in [
    '{"nazwa": "kawa", "cena": 12.5, "tagi": ["napoje"]}',
    '{"nazwa": "herbata", "cena": 9, "tagi": []}',
    '{"nazwa": "woda", "cena": "1", "tagi": []}',
    '{"nazwa": "sok", "cena": 4, "tagi": [1]}',
    'nie json',
  ]) {
    final p = wczytaj(body);
    print(p == null ? 'odrzucono' : '${p.nazwa} ${p.cena} ${p.tagi}');
  }
}
// Oczekiwane wyjście:
// kawa 12.5 [napoje]
// herbata 9.0 []
// odrzucono
// odrzucono
// odrzucono
```

</details>

### Ćwiczenie 3: Książka w JSON-ie (Przepisz idiomatycznie)

Ta klasa działa dla poprawnych danych, ale ma zmienne pola, imperatywnie budowaną mapę, a w `fromJson` po cichu wstawia `0`, gdy brakuje roku. Zły kształt danych kończy się `TypeError` zamiast `FormatException`.

```dart
class Ksiazka {
  String tytul;
  int rok;
  String? isbn;
  List<String> tagi;

  Ksiazka(this.tytul, this.rok, this.isbn, this.tagi);

  Map<String, dynamic> toJson() {
    final m = <String, dynamic>{};
    m['tytul'] = tytul;
    m['rok_wydania'] = rok;
    if (isbn != null) {
      m['isbn'] = isbn;
    }
    m['tagi'] = tagi;
    return m;
  }

  static Ksiazka fromJson(Map<String, dynamic> json) {
    return Ksiazka(
      json['tytul'] as String,
      (json['rok_wydania'] ?? 0) as int,
      json['isbn'] as String?,
      List<String>.from(json['tagi'] ?? []),
    );
  }
}
```

Przepisz klasę `Ksiazka`: pola niezmienne, `toJson()` jako jeden literał mapy, `static Ksiazka fromJson(Object? json)` z tymi samymi kluczami (`tytul`, `rok_wydania`, `isbn`, `tagi`). `isbn` ma być pomijane w JSON-ie, gdy jest `null`, a niepoprawne lub niekompletne dane mają dawać `FormatException`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';

class Ksiazka {
  final String tytul;
  final int rok;
  final String? isbn;
  final List<String> tagi;

  const Ksiazka(this.tytul, this.rok, this.tagi, {this.isbn});

  Map<String, Object?> toJson() => {
        'tytul': tytul,
        'rok_wydania': rok,
        'isbn': ?isbn, // null-aware element (Dart 3.8): pominięty, gdy null
        'tagi': tagi,
      };

  static Ksiazka fromJson(Object? json) {
    if (json case {
      'tytul': String tytul,
      'rok_wydania': int rok,
      'tagi': List tagi,
    } when tagi.every((t) => t is String)) {
      return switch (json['isbn']) {
        final String isbn => Ksiazka(tytul, rok, List.from(tagi), isbn: isbn),
        null => Ksiazka(tytul, rok, List.from(tagi)),
        _ => throw const FormatException('isbn musi być napisem'),
      };
    }
    throw FormatException('niepoprawna książka: $json');
  }
}

void main() {
  final bez = const Ksiazka('Solaris', 1961, ['sf']);
  final z = const Ksiazka('Diuna', 1965, [], isbn: '978-83');
  print(jsonEncode(bez));
  print(jsonEncode(z));

  final odczyt = Ksiazka.fromJson(jsonDecode(jsonEncode(z)));
  print('${odczyt.tytul} ${odczyt.rok} ${odczyt.isbn}');

  try {
    Ksiazka.fromJson(jsonDecode('{"tytul": "X", "rok": 2000, "tagi": []}'));
  } on FormatException catch (e) {
    print(e.message);
  }
}
// Oczekiwane wyjście:
// {"tytul":"Solaris","rok_wydania":1961,"tagi":["sf"]}
// {"tytul":"Diuna","rok_wydania":1965,"isbn":"978-83","tagi":[]}
// Diuna 1965 978-83
// niepoprawna książka: {tytul: X, rok: 2000, tagi: []}
```

Zwróć uwagę na ostatni przypadek: klucz `rok` zamiast `rok_wydania` jest wykrywany od razu. Wersja z `?? 0` po cichu utworzyłaby książkę z rokiem `0`.

</details>

### Ćwiczenie 4: Raport z NDJSON (Zadanie)

Napisz `Future<Map<String, int>> sumyWgKategorii(Stream<List<int>> bajty)`, która czyta strumień NDJSON (linie w rodzaju `{"kategoria":"kawa","grosze":1250}`) i zwraca sumę groszy dla każdej kategorii, w kolejności pierwszego wystąpienia. Linie puste pomija. Linie, które nie są poprawnym JSON-em albo nie mają oczekiwanego kształtu, liczy jako błędne i zwraca ich liczbę pod kluczem `'_bledy'` (tylko wtedy, gdy są). Pamięć nie może zależeć od liczby linii, nie licząc mapy wyników.

| Wejście (linie) | Wynik |
|-----------------|-------|
| `{"kategoria":"kawa","grosze":1250}`, `{"kategoria":"ciasto","grosze":900}`, `{"kategoria":"kawa","grosze":1000}` | `{kawa: 2250, ciasto: 900}` |
| powyższe + `xyz` + `{"kategoria":"kawa","grosze":"10"}` + linia pusta | `{kawa: 2250, ciasto: 900, _bledy: 2}` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';

Future<Map<String, int>> sumyWgKategorii(Stream<List<int>> bajty) async {
  final sumy = <String, int>{};
  var bledy = 0;
  // Wywołujący może podać Stream<Uint8List> — cast chroni przed pułapką z sekcji 5.
  await for (final linia in bajty
      .cast<List<int>>()
      .transform(utf8.decoder)
      .transform(const LineSplitter())) {
    if (linia.trim().isEmpty) continue;
    Object? json;
    try {
      json = jsonDecode(linia);
    } on FormatException {
      bledy++;
      continue;
    }
    if (json case {'kategoria': String k, 'grosze': int g}) {
      sumy[k] = (sumy[k] ?? 0) + g;
    } else {
      bledy++;
    }
  }
  return {...sumy, if (bledy > 0) '_bledy': bledy};
}

Future<void> main() async {
  const poprawne = '{"kategoria":"kawa","grosze":1250}\n'
      '{"kategoria":"ciasto","grosze":900}\n'
      '{"kategoria":"kawa","grosze":1000}\n';
  print(await sumyWgKategorii(Stream.value(utf8.encode(poprawne))));

  final zBledami = utf8.encode(
    '${poprawne}xyz\n{"kategoria":"kawa","grosze":"10"}\n\n',
  );
  // Kawałki po 7 bajtów — granice wypadają w środku linii i znaków.
  final kawalki = Stream.fromIterable([
    for (var i = 0; i < zBledami.length; i += 7)
      zBledami.sublist(i, (i + 7).clamp(0, zBledami.length)),
  ]);
  print(await sumyWgKategorii(kawalki));
}
// Oczekiwane wyjście:
// {kawa: 2250, ciasto: 900}
// {kawa: 2250, ciasto: 900, _bledy: 2}
```

</details>

---

**Następny moduł:** [dart:math i dart:typed_data](06-dart-math-typed.md)
