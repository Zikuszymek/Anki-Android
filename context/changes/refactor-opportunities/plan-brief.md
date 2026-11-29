# K1: jedno strzeżone wejście zapisu w edytorze — Plan Brief

> Full plan: `context/changes/refactor-opportunities/plan.md`
> Research: `context/changes/refactor-opportunities/research.md`

## What & Why

Z rankingu refactor opportunities realizujemy tylko pozycję 1, czyli K1. Zapis notatki w `NoteEditorFragment` dostaje jedną ścieżkę `suspend` pod jednym guardem single-flight i z jedną granicą błędu. Dziś pięć wejść zapisu miesza dwa guardy, trzy granice błędu i trzy zakresy korutyn. Kształt jest przypadkowy (`626fb02e92`), a koszt długu najwyższy w inwentarzu: crash przy wyjątku backendu w dodawaniu (P-01), wyścig drugiego wyzwolenia (P-03) i zapisy z pominięciem guardu (P-02, P-11). Koszt zmiany to S, przy istniejących abstrakcjach.

## Starting Point

Gałąź dodawania w `saveNote()` planuje dodanie w osobnym jobie bez granicy błędu (`NEF:1361-1370`). Dialog clozy i dialog split view w `CardBrowser` zapisują z pominięciem `saveNoteJob`.

Podczas planowania znaleziono w kodzie dwie kolejne luki [E w kodzie, I w runtime]:
- Po nieudanym `updateNote` edytor uważa edycję za zapisaną, a ponowny Save nic nie robi.
- Panel przeglądarki może podmienić albo przeładować edytor w trakcie zapisu, co cicho cofa edycję. Może to być związane z #23219. Podmiana fragmentu anuluje też zapis, którego blok `withCol` jeszcze nie ruszył, więc edycja w ogóle nie trafia do bazy.

## Desired End State

- Menu, Ctrl+Enter, dialog clozy i panel przeglądarki zapisują przez jedno wejście.
- Drugie wyzwolenie w trakcie zapisu jest ignorowane, a #17375 nadal jest chronione.
- Błąd backendu przy dodawaniu pokazuje dialog zamiast crasha.
- Po nieudanym zapisie edycja zostaje jako niezapisana i da się ją zapisać ponownie.
- Panel przeglądarki zawsze czeka na trwający zapis. Po błędzie zostaje na bieżącej notatce. Z kilku wyborów wiersza w trakcie zapisu wygrywa ostatni.

## Key Decisions Made

| Decyzja | Wybór | Dlaczego | Source |
| --- | --- | --- | --- |
| Zakres | Tylko K1; K3 i K6 jako osobne zmiany | Najwyższy koszt długu przy koszcie S. K6 koliduje z 3 otwartymi PR. Defekt IO z K3 nie jest widoczny w reviewerze | Research / Plan |
| P-01 | Osobny bugfix przed refaktorem, z czerwonym testem regresji | Poprawka ma kilka linii, ma się dać cofnąć osobno, a jej test pilnuje potem fazy inline | Plan |
| Kolejność | Najpierw testy charakteryzujące bez zmian produkcyjnych | Podwójnego dodania (#17375) w trybie dodawania dziś nie pilnuje żaden test | Plan |
| Test, który pada w fazie 1 | Opisać jako znaleziony błąd i nie naprawiać w fazie 1 | Faza 1 ma tylko przypinać dzisiejsze zachowanie | Plan |
| Split view przy trwającym zapisie | Każde `LoadInPane` czeka na zapis; po błędzie panel zostaje | Zamyka podmianę i cichy revert przez `reloadNoteFromCollection` | Plan |
| Dialog Save przy trwającym zapisie | Dołącza do trwającego zapisu, nie startuje drugiego | Jeden zapis i żadnej podmiany fragmentu w trakcie | Plan |
| Kilka `LoadInPane` w trakcie zapisu | Na zapis czeka tylko najnowsza komenda; starsza oczekująca jest anulowana | `commit` fragmentu jest asynchroniczny, więc komendy wznowione jedna po drugiej widzą stary fragment | Plan review (F3) |
| Harness testów wyścigów | Spike na start fazy 3; najpierw wirtualna kolejka, a gdy wisi: dla każdego testu Fix B albo weryfikacja ręczna; każdy test wyścigu z limitem czasu | Wirtualna kolejka i latch zwalniany z wątku testu mogą się zakleszczyć na `getColUnsafe` z wątku testu | Plan review (F1) |
| Po nieudanym zapisie | `hasUnsavedChanges()` znów `true`, przez wycofanie pól i tagów `editorNote` | Bez tego „zostaje” chroni tylko raz, a ponowny Save nic by nie zapisał | Plan |
| Dodatki (`withCol`, Ctrl+Enter w przeglądarce) | Wyłączone | `AGENTS.md`: „Avoid unrelated refactors” | Plan |
| Dostawa | Jeden commit na fazę w forku, liniowa historia, bez PR do upstreamu | Każda faza osobno cofalna, bez kolizji z otwartymi PR | Plan |

## Scope

**In scope:**
- Jedna ścieżka zapisu w `NoteEditorFragment`: dodanie inline, usunięcie `RunOnlyOnce`, dialog clozy przez strzeżone wejście
- Bugfix P-01 i bugfix wycofania `editorNote` po nieudanym zapisie edycji
- Wejścia hosta dla `CardBrowser` (czekanie na zapis, „dołącz albo uruchom”) i czekanie we wszystkich gałęziach `LoadInPane`, z wykonaniem tylko najnowszej komendy
- Spike harnessu testów wyścigów, testy charakteryzujące i regresyjne w `AnkiDroid/src/test/`, w tym przypadek „Save” z dialogu clozy z błędem backendu

**Out of scope:**
- K2–K7, w tym protokół odświeżania (K3) i kontrakt hosta kontrolera multimediów (K6)
- `getColUnsafe` → `withCol`, Ctrl+Enter w `CardBrowser`, zapis strony IO, P-17
- Kody wyniku, extras, `NoteEditorCaller`
- PR do upstreamu

## Architecture / Approach

`launchSaveNote()` jest jedynym wejściem. Trzyma `saveNoteJob` i jego wynik, a granicą błędu jest `launchCatchingTask`. `saveNote()` w trybie dodawania awaituje sprawdzenie pól i dodanie inline. W trybie edycji przy błędzie wycofuje zmiany w `editorNote`. `CardBrowser` przed każdą komendą panelu woła `awaitRunningSave()` (czeka tylko najnowsza komenda), a w dialogu `saveNoteFromHost()`. Nie powstaje żadna nowa klasa ani warstwa.

## Phases at a Glance

| Phase | What it delivers | Key risk |
| --- | --- | --- |
| 1. Testy charakteryzujące | Strażnik #17375 w trybie dodawania i test „Save” z dialogu clozy, bez zmian produkcyjnych | Test pada na obecnym kodzie, czyli znaleziony błąd poza planem |
| 2. Bugfix P-01 | Dialog błędu zamiast crasha przy wyjątku backendu w dodawaniu | Pierwszy `spyk` na prawdziwej `Collection` w testach; `setColForTests` go przekazuje, ale nie ma precedensu |
| 3. Dodanie inline | Spike harnessu wyścigów, potem jedna ścieżka i jedna granica błędu, bez `RunOnlyOnce` | Harness wyścigów może się zakleszczyć na `getColUnsafe` z wątku testu; decyduje spike (wirtualna kolejka, Fix B albo weryfikacja ręczna) |
| 4. Bugfix wycofania `editorNote` | Po błędzie zapisu edycja zostaje niezapisana i da się ją zapisać ponownie | Wycofanie musi zachować obiekt współdzielony z `currentEditedCard` |
| 5. Panel czeka na zapis | Brak podmiany i przeładowania w trakcie zapisu; po błędzie panel zostaje; wygrywa ostatni wybór | Czerwone przebiegi wołają `getColUnsafe` w trakcie wstrzymania, więc zależą od decyzji spike'u z fazy 3 |

**Prerequisites:** zbudowany projekt i działające `./gradlew :AnkiDroid:testPlayDebugUnitTest`; emulator tabletu do ręcznej weryfikacji fazy 5.
**Estimated effort:** około 3–4 sesji. Fazy 1–2 i 4 są małe, fazy 3 i 5 średnie (głównie testy wyścigów).

## Open Risks & Assumptions

- **Luki runtime nie są potwierdzone.** Crash P-01, revert przez `reloadNoteFromCollection` i utrata edycji po błędzie to [I]: wnioski z kodu, bez uruchomienia. Testy z faz 2, 4 i 5 mają je potwierdzić czerwonym wynikiem. Jeśli któryś nie pada z oczekiwanego powodu, zatrzymujemy fazę i wracamy do planu.
- **Kolizje z upstreamem.** #23078, #22885 i #23226 zmieniają `NoteEditorFragment`, więc rebase na upstream main może wymagać rozwiązania konfliktów. W tej zmianie to poza zakresem.
- **Wyzwolenie `LoadInPane` w teście.** Odświeżenie tego samego wiersza wymaga bezpośredniej emisji komendy w trakcie zapisu, bo wyszukiwanie czeka w tej samej kolejce kolekcji. `withBrowser` jest prywatny w `CardBrowserTest`, więc testy fazy 5 składają przeglądarkę z publicznych helperów.
- **Harness testów wyścigów.** Wirtualna kolejka i latch zwalniany z wątku testu mogą się zakleszczyć na `getColUnsafe` wołanym z wątku testu. Spike na start fazy 3 to rozstrzyga, a każdy test wyścigu ma limit czasu. Jeśli spike wisi, dotknięte testy przechodzą na Fix B (latch zwalniany z wątku pomocniczego) albo do weryfikacji ręcznej. To osłabia automatyczną osłonę faz 3 i 5.

## Success Criteria (Summary)

- Żaden zapis z UI edytora nie omija guardu i granicy błędu. Błąd backendu kończy się dialogiem, nie crashem.
- Edycja w panelu przeglądarki nie przepada po cichu: ani przy szybkim przełączeniu wiersza, ani przy odświeżeniu w trakcie zapisu, ani po nieudanym zapisie. Po kilku wyborach w trakcie zapisu panel pokazuje ostatnio wybrany wiersz.
- Każdy test wyścigu ma limit czasu, więc zawieszenie jest porażką, a nie wiszącym CI.
- Każda faza kończy się zielonymi testami celowanymi i `ktlintCheck`, a po fazie 5 zielone są pełne testy JVM `:AnkiDroid` oraz `lintAll ktlintCheck`.
