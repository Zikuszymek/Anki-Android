# Raport architektoniczny: moduł 4 (10xArchitect)

Liczby pochodzą z artefaktów; **[I]** to wniosek niesprawdzony w działającej aplikacji. Plany z L4 i L5 nie są wdrożone.

## 1. Opisane projekty

Wszystkie artefakty (L2–L5) powstały na jednym repozytorium: **AnkiDroid**, androidowym kliencie Anki do nauki z fiszek, w moim forku `Zikuszymek/Anki-Android` (gałąź `10xdevs-m4`, katalog `context/`; kod aplikacji jak w `ankidroid/Anki-Android` na `694a1ffaef`). Stack: Kotlin, Android, kilka modułów Gradle; skala: 990 plików produkcyjnych, w 12 miesiącach 3498 commitów od 113 autorów. Reguły planowania i zapisu wykonuje biblioteka Rust z Anki desktop (`anki-backend-android`, poza repo), a `libanki` to warstwa Kotlin nad nią.

## 2. Mapa projektu (L2)

1. **Ryzyko skupia się w czterech ekranach:** sesja nauki, ekran talii, edytor notatek i przeglądarka kart mają razem 31% zmian i najwięcej poprawek oraz zgłoszeń.
2. **Jedno centrum niesie całą aplikację:** dostęp do kolekcji (`CollectionManager`, `Collection`). Zależy od niego 44% kodu, jedna osoba jest autorem 73% jego zmian, a 23 pliki wołają backend z jego pominięciem.
3. **Punkty wejścia:** dla użytkownika `AnkiDroidApp` i `AnkiActivity`; z zewnątrz inne aplikacje (ContentProvider, biblioteka `:api`), skrypty w szablonach kart (JS API) i intencje systemu.
4. **Niewiadome:** backend Rust, zewnętrzni użytkownicy API, liczba crashy w produkcji i powiązania spoza grafu importów (szyna `ChangeManager`, refleksja).

## 3. Analiza ficzera (L3)

**Przepływ:** zapis notatki w edytorze, od przycisku „Zapisz” do backendu. Mapa wskazała edytor jako strefę ryzyka nr 3: 35,6% zmian w nim to poprawki błędów, a plik ma 2928 linii.

**Feature overview.** Zapis rusza z menu, skrótu Ctrl+Enter albo z dialogu, a ekran, który otworzył edytor, decyduje, czy notatka jest dodawana, czy edytowana. Przy dodawaniu backend najpierw sprawdza pola (np. puste pierwsze pole), a potem zapisuje notatkę jako jeden krok do cofnięcia; edycja zapisuje się bez sprawdzenia. Obie drogi idą przez kolejkę dostępu do kolekcji i `libanki` do backendu Rust, a na końcu odświeżają się ekrany nasłuchujące zmian i ekran wywołujący dostaje wynik.

**Technical debt:**
1. **Luka w obsłudze błędów i w testach:** dodawanie biegnie poza mechanizmem, który łapie błędy, więc odrzucenie przez backend najpewniej wysypie aplikację **[I]**, a żaden test tego nie sprawdza.
2. **Kruche sprzężenie:** cztery drogi dodawania notatki (edytor, Instant Editor, image occlusion, ContentProvider) mają różne reguły. ast-grep potwierdził, że ContentProvider nie sprawdza pól i nie tworzy kroku do cofnięcia (zera sprawdzone grepem).
3. **Blast radius poza kompilatorem:** edytor zależy od 99 plików, ale przez rok ani razu nie zmienił się razem z `Collection`. Ryzyko leży w kodach wyniku i flagach intencji, których kompilator nie sprawdza.

## 4. Plan refaktoryzacji (L4)

**Co zmieniamy:** pierwszy z siedmiu kandydatów, **jedno strzeżone wejście zapisu w edytorze**. Dziś każde wejście inaczej chroni się przed podwójnym kliknięciem i błędem; docelowo wszystkie wołają jedną funkcję zapisu, która działa najwyżej raz naraz i ma jedno miejsce obsługi błędów.

**Czego świadomie nie robimy:** pozostałych kandydatów, zamiany synchronicznego dostępu do kolekcji, zapisu ze strony image occlusion i PR do oryginalnego repozytorium.

| Faza | Co | Jak sprawdzane |
|---|---|---|
| 1 | Testy opisujące dzisiejsze dodawanie | auto: testy zielone; ręcznie: przegląd testów |
| 2 | Dialog zamiast crasha | auto: test czerwony → zielony; ręcznie: 2 ekrany |
| 3 | Jedna ścieżka zapisu | auto: test podwójnego zapisu; ręcznie: 3 scenariusze |
| 4 | Edytor pamięta zmiany po błędzie | auto: test czerwony → zielony; ręcznie: edycja |
| 5 | Panel przeglądarki czeka na zapis | auto: testy panelu, lint; ręcznie: tablet |

Przegląd planu w nowej sesji: najpierw „do poprawy” (testy wyścigów mogą się zawiesić, więc faza 3 zaczyna się od próby), po poprawkach „gotowy”.

## 5. Domena wg DDD (L5)

**Język domeny.** **Notatka** to treść (pola), a **karta** to jedno pytanie do nauki, tworzone z notatki według jej **typu notatki**; **talia** grupuje karty, a **ocena** to odpowiedź w nauce (Again, Hard, Good, Easy). Problemem jest nadmiar nazw: typ notatki ma w kodzie cztery.

**Najważniejszy rozjazd model–kod:** według podręcznika zmiana talii w edytorze dotyczy wybranej karty, a kod przenosi wszystkie karty od ekranu wywołującego, z przeglądarki także karty innych notatek. AnkiDroid przejmuje model Anki desktop bez własnego (*conformist*).

**Niezmiennik #1:** *notatka trafia do kolekcji tylko po przejściu sprawdzenia pól* (niepuste pierwsze pole, poprawne użycie cloze), w agregacie **„notatka z kartami”** (#1 w `01`). Reguła żyje w 11 plikach i 7 warstwach, ale pilnuje jej tylko interfejs: sprawdzenie poprzedza 2 z 5 miejsc dodających notatkę, a test na prawdziwym backendzie pokazał, że `libanki` i backend przyjmują notatkę z pustym pierwszym polem. `02` projektuje korzeń `NewNote` z jedyną bramką `admit()`.

**Anti-Corruption Layer:** przecieka sam backend Anki (typy z protobufu), znany 135 plikom produkcyjnym w 5 modułach. Plan bierze wycinek: ocenę odpowiedzi (`CardAnswer.Rating`, dziś 10 reprezentacji), którą importuje 11 plików aplikacji i 2 pliki `libanki` i która przechodzi przez 5 warstw (`libanki`, ViewModel, widoki nauki, dialog, punkty wejścia dla innych aplikacji). Port i adapter zmniejszą te 11 plików do 1, ale backend zna dalej około 79 z 85 plików `:AnkiDroid`.

## 6. Decyzje, które należą do mnie

Wybrałem AnkiDroid, żeby poćwiczyć na dużym kodzie, którego nie pisałem, a zapis notatki, bo mapa wskazała edytor jako strefę ryzyka nr 3 i przepływ mieścił się w jednej lekcji; mapę zbudowałem od razu skillem `/10x-repo-map`, nie ręcznymi promptami. Osobną fazę dla poprawki crasha zaproponowało AI, a ja to sprawdziłem i przyjąłem, bo do czasu fazy 3 da się ją cofnąć osobno; uwagi z przeglądu planu poprawiłem od razu. `01` i `02` uzasadniają #1 różnymi regułami, a dla mnie obie są groźne, każda inaczej: sprawdzenie pól to największa luka w kodzie, a zmiana talii to największa otwarta decyzja produktowa. Ocenę odpowiedzi, wybraną przez AI do ACL, uważam naraz za najgorszy kanał przecieku i najłatwiejszy start, ale skoro maintainerzy świadomie wybrali typ z backendu (#18968), traktuję ten plan jako ćwiczenie w moim forku. Następnym razem wcześniej sprawdzałbym wyniki AI w kodzie i ograniczyłbym plan z L4 do jednego wejścia zapisu.
