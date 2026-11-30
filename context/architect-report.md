# Raport architektoniczny: moduł 4 (10xArchitect)

Streszczenie czterech artefaktów z modułu 4; liczby pochodzą z nich. **[I]** to wniosek z czytania kodu, niesprawdzony w działającej aplikacji. Plany z L4 i L5 nie są jeszcze wdrożone.

## 1. Opisane projekty

Wszystkie artefakty powstały na jednym repozytorium: **AnkiDroid**, androidowym kliencie Anki do nauki z fiszek. Pracowałem w forku `Zikuszymek/Anki-Android` (gałąź `10xdevs-m4`), którego kod aplikacji jest taki sam jak w `ankidroid/Anki-Android` na commicie `694a1ffaef`.

- **Stack:** Kotlin, Android, kilka modułów Gradle. Najważniejsze reguły (planowanie powtórek, zapis danych) wykonuje biblioteka Rust z Anki desktop, dołączona jako zależność `anki-backend-android`, więc jej kodu nie ma w repo. `libanki` to kotlinowa warstwa nad nią.
- **Skala:** 990 plików produkcyjnych; w ostatnich 12 miesiącach 3498 commitów od 113 autorów.

| Lekcja | Artefakt |
|---|---|
| L2 | [repo-map.md](map/repo-map.md) |
| L3 | [note-save-flow/research.md](changes/note-save-flow/research.md) |
| L4 | [research.md](changes/refactor-opportunities/research.md) (ranking), [plan.md](changes/refactor-opportunities/plan.md), [plan-review.md](changes/refactor-opportunities/reviews/plan-review.md) |
| L5 | [01](domain/01-domain-distillation.md), [02](domain/02-invariant-aggregate-refactor.md), [03](domain/03-anti-corruption-layer.md), [glossary.md](domain/glossary.md) |

## 2. Mapa projektu (L2)

1. **Ryzyko skupia się w czterech ekranach:** sesji nauki, ekranie talii, edytorze notatek i przeglądarce kart. Mają razem 31% zmian i najwięcej poprawek oraz zgłoszeń. Sesja nauki istnieje naraz w starej i nowej wersji.
2. **Jedno centrum niesie całą aplikację:** dostęp do kolekcji (`CollectionManager`, `Collection`). Zależy od niego 44% kodu, a jedna osoba jest autorem 73% jego zmian. Ta warstwa przecieka: 23 pliki wołają backend z jej pominięciem.
3. **Punkty wejścia:** dla użytkownika `AnkiDroidApp` i `AnkiActivity`; z zewnątrz inne aplikacje (ContentProvider, biblioteka `:api`), skrypty w szablonach kart (JS API) i intencje systemu.
4. **Niewiadome:** zachowanie backendu Rust, kto korzysta z publicznego API, jak często aplikacja pada w produkcji i powiązania niewidoczne w grafie importów (szyna zdarzeń `ChangeManager`, refleksja).

## 3. Analiza ficzera (L3)

**Przepływ:** zapis notatki w edytorze, od przycisku „Zapisz” do backendu. Mapa wskazała edytor jako strefę ryzyka nr 3: 35,6% zmian w nim to poprawki błędów, plik ma 2928 linii, a otwierają go m.in. sesja nauki, przeglądarka kart i ekran talii.

**Feature overview.** Zapis rusza z menu, skrótu Ctrl+Enter albo z dialogu; ekran, który otworzył edytor, decyduje, czy notatka jest dodawana, czy edytowana. Przy dodawaniu backend najpierw sprawdza pola (np. puste pierwsze pole), a potem notatka trafia do kolekcji jako jeden krok do cofnięcia; edycja zapisuje się bez sprawdzenia. Obie drogi idą przez jedną kolejkę dostępu do kolekcji i `libanki` do backendu Rust. Potem odświeżają się ekrany nasłuchujące zmian, a ekran, który otworzył edytor, dostaje wynik.

**Technical debt:**
1. **Luka w obsłudze błędów i w testach.** Dodawanie notatki biegnie poza mechanizmem, który łapie błędy, więc odrzucenie przez backend najpewniej wysypie aplikację **[I]**. Żaden test tego nie sprawdza.
2. **Kruche sprzężenie: cztery drogi dodawania notatki z różnymi regułami** (edytor, Instant Editor, image occlusion, ContentProvider). ast-grep potwierdził, że ContentProvider nie sprawdza pól i nie tworzy kroku do cofnięcia (zera sprawdzone grepem).
3. **Blast radius poza kompilatorem.** Edytor zależy od 99 plików, ale przez rok ani razu nie zmienił się razem z `Collection`. Ryzyko leży w umowach z ekranami, które go otwierają (kody wyniku, flagi w intencji), a ich rozjazdu kompilator nie wykryje.

## 4. Plan refaktoryzacji (L4)

**Ranking.** Z siedmiu kandydatów wygrał **K1, jedno strzeżone wejście zapisu w edytorze**: wysoki koszt długu, mały koszt zmiany. Dalej: K3 (jeden sposób odświeżania ekranów) i K6 (kontrakt kontrolera multimediów). K2, ujednolicenie wszystkich dróg dodawania notatki, odpadł, bo wymaga decyzji, jakie reguły obowiązują inne aplikacje. Wraca w L5.

**Co zmieniamy.** Dziś zapis rusza z kilku miejsc, a każde inaczej chroni się przed podwójnym kliknięciem i błędem; samo dodanie nie ma żadnej z tych ochron. Docelowo każde wejście woła jedną funkcję zapisu: działa najwyżej raz naraz, czeka na koniec dodawania i ma jedno miejsce obsługi błędów. Przy okazji plan naprawia dwa błędy, każdy z testem, który najpierw pada.

**Czego świadomie nie robimy:** pozostałych kandydatów, zamiany synchronicznego dostępu do kolekcji (`AGENTS.md` zabrania refaktorów przy okazji), zapisu ze strony image occlusion, zmian w kodach wyniku i PR do oryginalnego repozytorium.

| Faza | Co | Jak sprawdzane |
|---|---|---|
| 1 | Testy opisujące dzisiejsze dodawanie, bez zmian w aplikacji | auto: testy zielone, commit dotyka tylko testów; ręcznie: przegląd testów |
| 2 | Błąd backendu przy dodawaniu pokazuje dialog zamiast crasha | auto: test czerwony → zielony; ręcznie: dodanie z dwóch ekranów |
| 3 | Próba narzędzia do testów wyścigów, potem jedna ścieżka zapisu | auto: testy podwójnego zapisu, grep `RunOnlyOnce` = 0; ręcznie: 3 scenariusze |
| 4 | Po nieudanym zapisie edytor znów wie o niezapisanych zmianach | auto: test czerwony → zielony; ręcznie: zwykła edycja |
| 5 | Panel przeglądarki czeka na trwający zapis | auto: `CardBrowserPaneSaveTest`, testy JVM, lint; ręcznie: tablet |

Przegląd planu w nowej sesji dał najpierw „do poprawy” (1 problem krytyczny, 2 ostrzeżenia, 3 uwagi), a po poprawkach „gotowy”. Krytyczny problem: testy wyścigów mogą się zawiesić. Dlatego faza 3 zaczyna się od próby, a każdy taki test ma limit czasu i plan awaryjny.

## 5. Domena wg DDD (L5)

**Język domeny.** **Notatka** to treść (pola), **karta** to jedno pytanie do nauki; jedna notatka daje karty według szablonów swojego **typu notatki**. **Talia** grupuje karty, a **ocena** to odpowiedź w nauce (Again, Hard, Good, Easy). Problemem jest nadmiar nazw: tylko 2 z 64 pojęć nie mają nazwy w kodzie, za to typ notatki ma ich cztery (m.in. `NotetypeJson`, `Model`), a „ease” znaczy raz ocenę, raz współczynnik łatwości.

**Najważniejszy rozjazd model–kod:** według podręcznika zmiana talii w edytorze dotyczy wybranej karty, a kod przenosi wszystkie karty przekazane przez ekran wywołujący, z przeglądarki także karty innych notatek. AnkiDroid nie ma własnego modelu domeny, przejmuje model Anki desktop (w DDD: *conformist*).

**Niezmiennik #1:** *notatka trafia do kolekcji tylko po przejściu sprawdzenia pól*: niepuste pierwsze pole, cloze tylko w typie cloze, brak clozy tylko za zgodą użytkownika.
- **Agregat:** „notatka z kartami”, #1 w rankingu `01`. `02` zawęża go do tej reguły i projektuje nowy korzeń `NewNote`.
- **Dlaczego ten:** z 12 reguł tylko ta jest naraz najbardziej rdzeniowa, najszerzej rozproszona (11 plików, 7 warstw) i naruszona, co pokazał test na prawdziwym backendzie. Pilnuje jej tylko interfejs: sprawdzenie poprzedza 2 z 5 miejsc dodających notatkę, a `libanki` i backend przyjmują notatkę z pustym pierwszym polem.
- **Projekt:** tylko `NewNote.admit()` wydaje „przepustkę” (`AdmittedNote`), a `NoteRepository` zapisuje wyłącznie notatki z przepustką. Reguła lint zabrania omijania repozytorium.
- **Związek z L4:** to odłożony kandydat K2; plan z `02` podpina się pod jedno wejście zapisu z K1.

**Anti-Corruption Layer:**
- **Co przecieka:** sam backend Anki (typy z protobufu `anki.*`, `net.ankiweb.rsdroid`), znany 135 plikom produkcyjnym w 5 modułach. `libanki` celowo go odzwierciedla, więc plan nie chowa go w całości.
- **Wybrany wycinek:** ocena odpowiedzi (`CardAnswer.Rating`), która ma dziś 10 reprezentacji. Typ importuje 11 plików aplikacji i 2 pliki `libanki`. Przechodzi przez 5 warstw: `libanki`, ViewModel, widoki nauki, dialog i punkty wejścia dla innych aplikacji (ContentProvider, JS API).
- **Projekt:** domenowy `Rating` w `:anki-common`, wąski port `CardAnswering` i adapter `BackendCardAnswering`, jedyny plik aplikacji znający typ z backendu. Kryterium: grep po `anki.scheduler.CardAnswer` w modułach aplikacji zwraca dziś 11 plików, potem tylko adapter.
- **Ograniczenie:** to pierwszy krok, nie pełna izolacja: 5 z tych 11 plików używa też innych typów backendu, więc po zmianie backend zna dalej około 79 z 85 plików aplikacji. Maintainerzy świadomie wybrali typ z backendu (#18968), więc w oryginalnym repozytorium plan wymagałby ich zgody.

## 6. Decyzje, które należą do mnie

- **Projekt.** Moduł 4 zrobiłem na AnkiDroid, a nie na własnym projekcie, bo chciałem poćwiczyć na dużym kodzie, którego nie pisałem, jak na prawdziwym odziedziczonym projekcie.
- **Przepływ do analizy.** Wybrałem zapis notatki, bo mapa wskazała edytor jako strefę ryzyka nr 3, a sam przepływ był na tyle mały, że dało się go prześledzić od początku do końca w jednej lekcji.
- **Gdzie zdecydowałem inaczej.** Poprawkę crasha przy dodawaniu notatki wydzieliłem jako osobną fazę przed refaktorem, żeby do czasu fazy 3, która ją zastępuje, dało się ją cofnąć osobno. Uwagi z przeglądu planu poprawiłem od razu, zamiast odkładać je na później.
- **Najgroźniejsza reguła.** Widzę dwie, każdą inaczej: sprawdzenie pól przed dodaniem notatki to największa luka do naprawienia w kodzie, a zmiana talii w edytorze to największa otwarta decyzja produktowa.
- **Ocena odpowiedzi.** To dla mnie jednocześnie najgorszy pojedynczy kanał przecieku i najłatwiejsze miejsce na start. Skoro maintainerzy świadomie wybrali typ z backendu (#18968), plan traktuję jako ćwiczenie w moim forku, a nie propozycję dla oryginalnego repozytorium.
- **Co zrobiłbym inaczej.** Wcześniej sprawdzałbym wyniki AI w kodzie (np. liczbę metod JS API i błąd odświeżania przeglądarki). Plan z L4 ograniczyłbym do samego jednego wejścia zapisu zamiast pięciu faz.
