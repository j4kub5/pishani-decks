# AGENTS.md — Pishani Decks (v2.0)

## Cel repozytorium

To publiczne repozytorium talii do gry Pishani ([aplikacja](https://j4kub5.github.io/pishani/), [kod](https://github.com/j4kub5/pishani)). Talia zawiera hasła do odgadywania, opisywania lub pokazywania w grze towarzyskiej (Tilt/Swipe), nie pytania quizowe ani fiszki z odpowiedziami.

Konfiguracja synchronizacji: `j4kub5/pishani-decks`, gałąź `main`, katalog `decks`.

## Struktura

- Jedna talia = jeden zwykły plik JSON w UTF-8, z rozszerzeniem `.json` (małe litery).
- Wszystkie talie umieszczaj w `decks/` lub jego podkatalogach. Podkatalogi służą organizacji plików, nie tworzą automatycznie kategorii w aplikacji.
- Nazwy plików i katalogów: małe litery ASCII, słowa oddzielone myślnikami; np. `decks/kultura/kino.json`.
- Nie umieszczaj schematów, manifestów, konfiguracji, kopii zapasowych ani innych JSON-ów w `decks/`. Każdy regularny plik .json w tym drzewie zostanie potraktowany jako talia. Nie używaj symlinków ani submodułów do publikowania talii.
- Nie dodawaj zależności, kodu aplikacji ani mechanizmu budowania. Zmiany danych nie wymagają ponownej publikacji Pishani.

## Format obowiązkowy

```json
{
  "id": "pl-przykladowe-zwierzeta",
  "title": "😎 Zwierzęta",
  "tag": "Przyroda",
  "blurb": "Zwierzęta domowe, dzikie i egzotyczne.",
  "words": [
    "😎 Żyrafa",
    "😎 Wiewiórka",
    "😎 Krokodyl",
    "🤔 Dziobak",
    "😎 Jeż"
  ]
}
```

Przykład jest skrócony. Zachowaj dokładnie te pięć pól. Trudność oznaczaj wyłącznie prefiksem emoji w `title` i każdym elemencie `words`. Nie dodawaj osobnych pól trudności, numeracji, odpowiedzi, wskazówek ani metadanych synchronizacji. Limity długości obejmują prefiks.

| Pole | Typ | Wymagania techniczne |
| --- | --- | --- |
| id | string | 1–80 znaków ASCII; regex `^[A-Za-z0-9][A-Za-z0-9_-]*$`; unikalny w całym źródle |
| title | string | niepusty, maks. 100 znaków |
| tag | string | maks. 60 znaków; może być pusty |
| blurb | string | maks. 300 znaków; może być pusty |
| words | string[] | od 1 niepustego hasła po normalizacji; maks. 10 000 elementów wejściowych; maks. 200 znaków na hasło |

Limity długości tekstu odpowiadają JavaScript `String.length` (jednostki UTF-16). Parser usuwa białe znaki na końcach, pomija puste hasła i scala identyczne hasła po przycięciu, zachowując kolejność pierwszego wystąpienia i rozróżniając wielkość liter. Autor powinien dostarczyć czyste dane, a nie polegać na tej normalizacji.

Dodatkowe limity: 1 000 000 bajtów UTF-8 na pojedynczy plik i jego znormalizowaną postać; maks. 100 plików oraz 2 000 000 bajtów JSON na synchronizowane źródło. Aplikacja ma dodatkowy wspólny limit 100 zdalnych talii (również zachowanych po usunięciu lub odłączeniu) i 2 000 000 bajtów pamięci z metadanymi, więc pozostaw zapas. Nie traktuj limitów technicznych jako docelowej wielkości talii.

## Identyfikatory i aktualizacje

- Nowe polskie talie: używaj stabilnych, opisowych ID `pl-<temat>`, np. `pl-historia-polski`. Inne języki oznacz analogicznym prefiksem.
- Przed dodaniem sprawdź ID wszystkich talii w całym `decks/` (także w podkatalogach). ID jest rozróżniane według wielkości liter; przyjmij małe litery jako konwencję.
- Nie używaj ID zarezerwowanych przez Pishani (talie wbudowane, sekcje, quizy, MIX), nazw z `Object.prototype` ani wewnętrznych ID `repo-<64 znaki hex>`. Dla nowych talii unikaj również prefiksów `repo-` i `custom-`.
- Przy edycji haseł, tytułu, tagu, opisu, zmianie nazwy lub przeniesieniu pliku **zachowaj istniejące ID**. Zmiana ID oznacza inną talię i może oddzielić ją od dotychczasowych statystyk. Nie zmieniaj ID tylko po to, by dopasować je do nazwy pliku.
- Nie usuwaj ani nie zastępuj istniejących talii bez wyraźnego polecenia użytkownika. Przeniesienie pliku wykonaj w jednym commicie, aby nie publikować stanu pośredniego z duplikatem ID.
- Usunięcie pliku nie usuwa automatycznie kopii pobranej przez graczy; aplikacja zachowuje ją jako usuniętą ze źródła. Przywrócenie tego samego ID przywraca synchronizację.

## Zasady doboru haseł

Poniższe zasady to konwencje redakcyjne, nie dodatkowe wymagania parsera. Konkretne polecenia użytkownika mają pierwszeństwo.

- Domyślnie twórz talie po polsku, z poprawnymi znakami diakrytycznymi, naturalną pisownią i nazwami rozpoznawalnymi przez polskich graczy.
- Dobieraj spójny temat, jednoznaczny tytuł, zwięzły tag kategorii i krótki opis, który pomaga wybrać talię przed grą.
- Każdy element `words` to pojedyncze samodzielne hasło do odgadnięcia. Preferuj słowa, nazwy własne i krótkie frazy zamiast pełnych zdań, definicji czy pytań. Dłuższe nazwy dopuszczaj, jeśli są naturalne i czytelne na telefonie.
- Najważniejsza jest zgadywalność pod presją czasu. Domyślnie pisz dla dorosłych graczy z wiedzą ogólną. Celuj w odgadnięcie większości haseł w około 10 sekund i orientacyjnie 75–85% trafień. Są to cele redakcyjne. Nie przedstawiaj ich jako zmierzonej skuteczności.
- Standardowa talia zawiera co najmniej 200 unikalnych haseł. Zwykle wystarczy 200–400. Rozszerzaj pulę, gdy temat na to pozwala. Nie wyrównuj liczebności kosztem jakości. Dla wąskich tematów, przykładów i testów dopuszczaj mniejsze pule.
- Nie mieszaj języków bez uzasadnienia tematem.
- Weryfikuj pisownię nazw własnych i fakty, gdy ich poprawność jest niepewna. Nie kopiuj cudzych gotowych list w całości bez odpowiednich praw. Nie dodawaj prywatnych danych, sekretów ani informacji nieprzeznaczonych do publicznego repozytorium.

### Test grywalności

Oceń każde nowe lub zmieniane hasło, biorąc pod uwagę temat talii.

1. Czy gracz prawdopodobnie zna pojęcie?
2. Czy da się je opisać lub pokazać bez użycia słów z hasła?
3. Czy potrafisz wskazać dwa naturalne sposoby naprowadzenia gracza?
4. Czy skojarzenia prowadzą do konkretnej odpowiedzi? Uznaj naturalne odpowiedniki znaczeniowe. Odrzuć frazy wymagające odtworzenia przypadkowych szczegółów lub dokładnego brzmienia.
5. Czy odgadnięcie w krótkim czasie jest realistyczne?

Jeżeli odpowiedź brzmi „nie”, uprość lub wymień hasło. W profilu ambitnym można obniżyć wymaganie powszechnej znajomości pojęcia. Stosuj pozostałe kryteria we wszystkich taliach. Przykładowo „latająca krowa” daje się pokazać dwoma gestami, a „pingwin negocjujący kredyt hipoteczny” wymaga odgadnięcia kilku niezależnych szczegółów.

## Oznaczenia trudności

Oceń łącznie znajomość pojęcia, łatwość opisu i możliwość szybkiego odgadnięcia. Użyj dokładnie jednego emoji i jednej zwykłej spacji przed tekstem hasła oraz przed nazwą talii.

| Emoji | Wartość | Hasło | Średnia talii |
| --- | ---: | --- | --- |
| 😎 | 1 | Powszechnie znane, oczywiste skojarzenia | poniżej 1,50 |
| 🤔 | 2 | Wymaga namysłu lub pomysłowego opisu | od 1,50 do poniżej 2,50 |
| 🤯 | 3 | Wymaga większej wiedzy lub trudniejszych skojarzeń | od 2,50 |

Po zmianie puli lub ocen oblicz średnią arytmetyczną wartości wszystkich haseł. Dobierz emoji tytułu według średniej przed zaokrągleniem. Nie zapisuj średniej w JSON. Poprawny tytuł to `😎 Zwierzęta`. Nie dopisuj liczbowej oceny trudności.

### Profile redakcyjne

Dla nowych talii domyślnie wybieraj profil łatwy. Proporcje są orientacyjne. Nie zmieniaj ocen tylko po to, aby osiągnąć zadany rozkład. Emoji tytułu zawsze wynika z zawartości.

| Profil | 😎 | 🤔 | 🤯 | Talie |
| --- | ---: | ---: | ---: | --- |
| Bardzo łatwy | 90% | 10% | 0% | Życie codzienne, Impreza i humor |
| Łatwy | 75% | 23% | 2% | Geografia świata, Zwierzęta, Rośliny, Zawody, Gry komputerowe, Marki i produkty, Wynalazki i odkrycia, Sławni ludzie, Ekonomia i biznes, Absurdalne sytuacje |
| Średni | 55% | 40% | 5% | Kosmos, Nauka, Komputery, Nietypowe słowa, Pojęcia abstrakcyjne |
| Ambitny | 35% | 50% | 15% | Trudne słowa |

## Generowanie i czyszczenie

1. Określ zakres tematyczny, profil i planowaną liczbę nowych haseł. Przy tworzeniu talii przygotuj o 30–50% więcej kandydatów, niż zamierzasz opublikować.
2. Przeprowadź test grywalności. Skróć rozbudowane frazy, usuń zbędne szczegóły i zastąp niepotrzebny żargon. Zadbaj o różnorodność skojarzeń.
3. Porównaj hasła w całym katalogu. Do porównania usuń prefiks trudności, znormalizuj Unicode do NFC, przytnij i scal białe znaki oraz pomiń wielkość liter. Zachowaj polskie znaki. Domyślnie pozostaw każde identyczne hasło tylko w jednej talii. Przy konflikcie z talią poza zakresem zadania wybierz innego kandydata w edytowanej talii.
4. Oceń osobno synonimy, odmiany i podobne warianty. Usuń powtórzenia znaczeniowe w obrębie talii. Jeżeli po selekcji brakuje haseł, przygotuj kolejną partię i powtórz kontrolę.
5. Przypisz oceny, sprawdź proporcje i wylicz emoji tytułu.

## Kontrola przed commitem

1. Odczytaj istniejące talie i sprawdź, czy zamówiony temat już istnieje; aktualizuj zamiast dublować, jeśli użytkownik oczekuje rozszerzenia.
2. Sprawdź ścisłą poprawność JSON i UTF-8 (bez komentarzy, końcowych przecinków i wielokrotnych kluczy obiektu).
3. Zweryfikuj wszystkie pola, typy, długości, liczbę haseł oraz unikalność ID globalnie w `decks/`. Sprawdź zarezerwowane ID w kodzie Pishani.
4. Sprawdź cały katalog pod kątem duplikatów, liczebności i limitów źródła. Zweryfikuj prefiksy, zgodność emoji tytułów ze średnimi i brak liczbowych ocen w tytułach. Osobno oceń język, grywalność oraz zgodność z profilem w zakresie zmian.
5. Formatuj JSON z wcięciem 2 spacji, jednym hasłem na linię, zachowując Unicode bez zbędnego escapowania i końcowy znak nowej linii.
6. Sprawdź diff; zachowaj niezmienione ID i pliki spoza zakresu zadania. Nie publikuj wadliwych plików na main nawet przejściowo. Wyjątkiem jest wyraźnie autoryzowany kontrolowany test błędu z późniejszym sprzątaniem.
7. Po zapisaniu odczytaj wynik i podaj użytkownikowi ścieżkę pliku, tytuł, ID, liczbę haseł oraz wynik walidacji technicznej. Ocenę redakcyjną raportuj oddzielnie. Nie twierdź, że synchronizacja w przeglądarce została sprawdzona, jeśli zweryfikowano tylko dane na GitHubie.

## Synchronizacja i źródła prawdy

Po commicie użytkownik może wybrać **My decks → Add / manage decks → Deck repositories → Sync now**. Automatyczna synchronizacja odbywa się w otwartej aplikacji, gdy jest wymagana (nie w tle przy zamkniętej aplikacji), z uwzględnieniem limitów GitHub API. Nie potrzeba tokena ani ponownego deploymentu.

Błąd dowolnej talii (np. niepoprawny JSON lub zduplikowane ID) może zablokować aktualizację całego źródła. Poprzednia poprawna kopia pozostaje dostępna.

Powyższe wymagania techniczne zweryfikowano na wdrożonym commicie Pishani `41d0ba2d3f74c390a03bf55fdba06c1234bf9dc3` (v0.8.0). W razie zmiany aplikacji sprawdź aktualny kod i dokumentację:
- [Dokumentacja talii](https://github.com/j4kub5/pishani/blob/41d0ba2d3f74c390a03bf55fdba06c1234bf9dc3/docs/custom-decks.md)
- [Parser i walidator](https://github.com/j4kub5/pishani/blob/41d0ba2d3f74c390a03bf55fdba06c1234bf9dc3/src/data/customDecks.ts)
- [Odkrywanie plików i synchronizacja](https://github.com/j4kub5/pishani/blob/41d0ba2d3f74c390a03bf55fdba06c1234bf9dc3/src/data/repository/github.ts)
- [Tożsamość i przestrzeń ID](https://github.com/j4kub5/pishani/blob/41d0ba2d3f74c390a03bf55fdba06c1234bf9dc3/src/data/repository/identity.ts)
- [Zarezerwowane ID](https://github.com/j4kub5/pishani/blob/41d0ba2d3f74c390a03bf55fdba06c1234bf9dc3/src/data/index.ts)
