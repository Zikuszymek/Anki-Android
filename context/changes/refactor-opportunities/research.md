---
date: 2026-11-29T12:04:35+01:00
researcher: Claude Opus 5.5 (claude-opus-5-5) via /10x-research
git_commit: 72bb646394d927722206f4882daae5ae2f36eec4
branch: 10xdevs-m4
repository: Zikuszymek/Anki-Android (fork ankidroid/Anki-Android)
topic: "Które problemy z analizy note-save-flow warto naprawić jako refaktor, w jakim docelowym kształcie i w jakiej kolejności"
tags: [research, refactor-opportunities, note-editor, save-flow, change-manager, card-browser, review, image-occlusion, verified]
status: complete
last_updated: 2026-11-29
last_updated_by: Claude Opus 5.5 (claude-opus-5-5) via /10x-research
last_updated_note: "2026-11-29T12:28:15+01:00: weryfikacja 62 twierdzeń strukturalnych przez ast-grep 0.51.3, każde zero potwierdzone grepem (sekcja „Weryfikacja twierdzeń (ast-grep)”). 52 × P, 9 × D, 1 × O. Korekty naniesione w miejscu w formacie „X (raport: Y)”; sekcja 3 i werdykty intencjonalności bez zmian."
verification_commit: 72bb646394d927722206f4882daae5ae2f36eec4
---

# Research: refactor opportunities z analizy note-save-flow

**Data**: 2026-11-29T12:04:35+01:00
**Researcher**: Claude Opus 5.5 (claude-opus-5-5) via /10x-research
**Git Commit**: `72bb646394`. Kod produktu jest identyczny z `694a1ffaef` (commity kursu `61a970d4b0` i późniejsze dodają tylko `context/` i narzędzia; to samo ustalenie co w analizie źródłowej).
**Branch**: `10xdevs-m4`
**Repository**: Zikuszymek/Anki-Android (fork ankidroid/Anki-Android)

**Legenda**:
- **[E] evidence**: widziane w kodzie, w historii gita albo w PR/issue upstreamu, z anchorem `plik:linia`, hashem albo numerem.
- **[I] inference**: wniosek z dowodów, niezweryfikowany w runtime.
- **[U] unknown**: brak danych.

**Skróty**:
- **NSF** = `context/changes/note-save-flow/research.md` (analiza źródłowa; jej ustalenia są tu dowodami wejściowymi).
- `NEF` = `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`
- `A/` = `AnkiDroid/src/main/java/com/ichi2/anki/`, `T/` = `AnkiDroid/src/test/java/com/ichi2/anki/`
- `AFV` = `A/AbstractFlashcardViewer.kt`, `CBF` = `A/browser/CardBrowserFragment.kt`
- `CH` = `anki-common/src/main/kotlin/com/ichi2/anki/CoroutineHelpers.kt`, `CM` = `anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt`, `OCN` = `anki-common/src/main/kotlin/com/ichi2/anki/observability/OpChangesNotifier.kt`
- `#N` = PR lub issue w `ankidroid/Anki-Android` (czytane przez `gh --repo`, tylko odczyt).

## Research Question

NSF dokumentuje dług techniczny i ryzyka strukturalne ścieżki zapisu notatki, ale celowo nie odpowiada, co z tym zrobić. Ta praca odpowiada na pytanie: **które z tych problemów warto naprawić jako refaktor, w jakim docelowym kształcie i w jakiej kolejności**. Zakres:

1. Wypisać każdy problem z NSF niezależnie od etykiety i sklasyfikować: **kandydat** (naprawa zmienia strukturę kodu) albo **nie-kandydat** (wejście do oceny kosztu i wykonalności).
2. Każdego kandydata zbadać trzema read-only sub-agentami: obecny kształt, historia i intencjonalność, wykonalność migracji.
3. Zamknąć rankingiem 2–3 najmocniejszych kandydatów z trade-offami oraz listą odrzuconych.

Twarde granice: bez zmian w kodzie, bez projektowania architektury poza nazwaniem docelowego kształtu, przeprojektowanie pojęć biznesowych to sygnał stopu. Ranking jest propozycją dla osobnej sesji planowania; nic tu nie jest decyzją.

## Summary

1. **Inwentarz (sekcja 0)**: NSF odnotowuje 23 problemy. 10 z nich to kandydaci (P-11 tylko częściowo), zgrupowani w 7 kandydatów K1–K7. 13 to nie-kandydaci: defekty z lokalną poprawką, testy, dokumentacja, nazewnictwo, pytania produktowe.
2. **Najważniejszy kontekst przekrojowy [E]**: maintainerzy traktują `NoteEditorFragment` jako ekran legacy do zastąpienia.
   - #21353 „New Anki Editor migration” jest otwarty, milestone 2.27. Nowy edytor ma wejść za flagą developerską, a legacy `NoteEditorFragment` „stays the default”.
   - W recenzji #23074 (listopad 2026) ekran nazwano wprost „legacy code without a ViewModel”, a w #23030 recenzent woli „ignoring the current issues” na rzecz nowego ekranu.
   - Jednocześnie małe poprawki w `NEF` są nadal mergowane: `2eb73a8476`, `e6e2a01545`, oba 2026-11-21.
   - Wniosek [I]: trwałą wartość mają zmiany po stronie konsumentów i kontraktów, które przeżyją wymianę edytora, oraz zmiany tanie. Duży refaktor wnętrza `NEF` jej nie ma.
3. **Ranking (sekcja 3)**:
   1. **K1, jedno strzeżone wejście zapisu w edytorze.** Kształt jest przypadkowy (`626fb02e92`, #16432, bez uzasadnienia). Koszt długu jest najwyższy w inwentarzu: prawdopodobny crash przy wyjątku backendu w dodawaniu, wyścig podwójnego dodania, niestrzeżony zapis z dialogu clozy i z panelu przeglądarki. Koszt zmiany to S i wystarczają istniejące abstrakcje. Część nośna, czyli ochrona przed podwójnym dodaniem z #17375, musi zostać.
   2. **K3, dokończenie migracji odświeżania na op-changes i usunięcie pozostałości.** Sama migracja jest świadoma i trwa (#15527 → #20882). Pozostałości są przypadkowe i dają konkretne defekty, m.in. gubiony sygnał przeładowania po edycji IO (`NEF:427-428`). Strona konsumentów przeżyje wymianę edytora. Koszt to M, a ostatni krok czeka na #20716.
   3. **K6 w zawężonej wersji: wąski kontrakt hosta dla `NoteEditorMultimediaController` i przecięcie krawędzi stałych w długim cyklu.** Pozycja wyraźnie słabsza od 1–2, bo nie ma dowodu defektu. Za nią przemawia jawna intencja, że podkomponenty mają przeżyć migrację (#20915, #1377). Koszt to S na krawędź, ale są kolizje z 3 otwartymi PR.
4. **Odrzucone (sekcja 3.4)**:
   - K2 (równoległe ścieżki zapisu) to przeprojektowanie semantyki zapisu per kanał. Stop, temat na osobną analizę.
   - K4 (god-fragment) to ekran przeznaczony do wymiany, koszt L i najwyższa kolizyjność.
   - K5 (`NoteEditorCaller`): części nośne są świadome, a część przypadkowa żyje w kodzie planowanym do usunięcia.
   - K7 (obejście fasady w IO) to zmiana jednolinijkowa o znikomej wartości.
5. **Defekt P-01 (TD-1) jest nie-kandydatem.** Minimalna poprawka jest lokalna, więc to osobny tor bugfix z testem regresji (`AGENTS.md`). Krok 3 ścieżki K1 usuwa go jako efekt uboczny [I].

## 0. Inwentarz problemów i klasyfikacja (do audytu)

**Reguła.**
- **K (kandydat)**: naprawa zmieniłaby strukturę kodu, czyli odpowiedzialności, punkty wejścia, abstrakcje, powiązania albo granice.
- **N (nie-kandydat)**: naprawa jest lokalna (poprawka zachowania w jednym miejscu, test, dokumentacja, nazwa, sprzątanie) albo jest pytaniem produktowym.
- N nie znika: w ostatniej kolumnie stoi, do oceny którego kandydata wchodzi.
- Gdy problem ma zarówno lokalną poprawkę, jak i strukturalną przyczynę, klasyfikuję go po minimalnej poprawności, a przyczynę przypisuję kandydatowi.

| P | Problem | Źródło w NSF | Klasa | Grupa / do czego wchodzi |
|---|---|---|---|---|
| P-01 | Wyjątek backendu przy dodawaniu wymyka się obsłudze błędów (`addNoteJob` poza `runCatching`) | TD-1, Summary 3, §6 | **N** | objaw K1. Minimalna poprawka to lokalna granica błędu wokół bloku, więc to defekt na osobny tor bugfix z testem regresji. Najmocniejszy dowód kosztu długu K1 |
| P-02 | „Save” w dialogu braku clozy omija wszystkie guardy | TD-2, §1.2 | **K** | K1 |
| P-03 | `saveNoteJob` nie obejmuje zapisu w gałęzi dodawania (fire-and-forget `addNoteJob`), możliwy wyścig | TD-3, §6 | **K** | K1 |
| P-04 | Dostęp do kolekcji w wątku Main: 22 miejsca użycia `getColUnsafe` w `NEF` (5 w `saveNote`) i synchroniczny `fieldsCheck` przy każdym znaku pierwszego pola | TD-4, §2, §4 | **K** | K4. 5 miejsc w `saveNote` ma lokalną poprawkę; reszta wymaga warstwy stanu |
| P-05 | Brak walidacji przy edycji | TD-5, Summary 2 | **N** | pytanie produktowe (czy edycja ma walidować), strona Rust [U]; wejście do K2 |
| P-06 | Równoległe ścieżki zapisu notatki z różną walidacją, obsługą błędów i powiadamianiem | TD-6, Summary 5, §4 | **K** | K2 |
| P-07 | Niespójny `handler` w op-changes (`null` przy dodaniu) | TD-7, §4 | **N** | zmiana jednego argumentu, ale zmienia klasyfikację `Origin` w `CardBrowser`; wejście do K3 |
| P-08 | Protokół wyniku przez activity result i `const val` (niewidoczny dla jdeps), dwa protokoły odświeżania, martwe sygnały | TD-8, Summary 7, §5, §8 | **K** | K3 |
| P-09 | Martwy lub mylący kod: guard `NEF:1415`, `JSONArray tags`, komentarz `NEF:2202`, fallbacki `snackbarErrorText`, `STUDYOPTIONS`, `!!` | TD-9 | **N** | sprzątanie lokalne; guard trafia do K3, `STUDYOPTIONS` do K5 |
| P-10 | Zmiana typu notatki przy edycji zamyka edytor bez zapisu pól | TD-10, §3 | **N** | zachowanie/UX; czy dialog ostrzega, nie wiadomo [U] |
| P-11 | Split view przeglądarki: zapis poza guardem i podmiana fragmentu zaraz po nim; brak Ctrl+Enter | TD-11, §1.2, T2.6 | **K** (zapis) / **N** (Ctrl+Enter) | K1; brak przekazania klawisza to lokalny brak |
| P-12 | Dług testowy na ścieżkach błędów | TD-12, §7 | **N** | warunek wstępny każdego kandydata (`AGENTS.md`); wejście do wykonalności |
| P-13 | God-file: 2928 linii, out-degree 99, SCC #1, wiele ról, brak warstwy stanu | TD-13, §8, Architecture Insights | **K** | K4 |
| P-14 | `NoteEditorCaller` jako przełącznik trybu z utrwalonymi wartościami int; `fromValue` z `.first {}` | TD-13, §1.1 | **K** | K5 |
| P-15 | Epizod image occlusion w `NEF` (7 revertów UI, ukryty Save, zapis IO poza edytorem) | TD-14, §8 | **N** | stan UI po decyzji produktowej o revercie; wejście do K4 i K5 |
| P-16 | Martwy subskrybent `ChangeManager` w `CardBrowserFragment` | TD-15, §5 | **N** | lokalnie: usunąć albo zasubskrybować; objaw K3 |
| P-17 | Edycja z przesunięciem talii to dwie operacje backendu (prawdopodobnie dwa kroki undo) | §6 | **N** | zachowanie zależne od API backendu [U]; wejście do K1 |
| P-18 | Cykle `NEF ↔ NoteEditorMultimediaController` oraz długi cykl przez `CardTemplateEditor → AnkiActivity → DeckPicker → NavigationDrawerActivity` | §8 | **K** | K6 |
| P-19 | `ImageOcclusionViewModel.kt:142` omija fasadę libanki (`backend.setCurrentDeck`) | §8 | **K** | K7 |
| P-20 | `NoteService` mimo nazwy nie jest usługą zapisu | Summary 1, Architecture Insights | **N** | nazewnictwo i dokumentacja; wejście do K2 |
| P-21 | 13 homonimów `addNote(...)` w UI i `AddContentApi.updateNote` utrudniają wyszukiwanie | §4 | **N** | nazewnictwo; podnosi koszt szacowania blast radius |
| P-22 | Mapa repo błędnie opisuje osadzanie edytora | Summary 4, Historical | **N** | dokumentacja |
| P-23 | Helper testowy `getNoteEditorEditingExistingBasicNote(..., DECK_LIST)` otwiera tryb dodawania | §7 | **N** | nazewnictwo testu |

**Bilans**:
- 23 problemy.
- **K**: P-02, P-03, P-04, P-06, P-08, P-11 (częściowo), P-13, P-14, P-18, P-19, czyli 10 pozycji w 7 kandydatach.
- **N**: P-01, P-05, P-07, P-09, P-10, P-12, P-15, P-16, P-17, P-20, P-21, P-22, P-23, czyli 13 pozycji.

**Pominięte jako neutralne** (fakt bez wskazanego skutku albo pytanie otwarte w NSF):
- wyczerpujący `when` tylko w `NoteFieldsCheckResult.kt`;
- runtime'owe sprawdzanie typu zwracanego przez `undoableOp` (`OCN:19-22`);
- brak rozgałęzienia na `count == 0` w `onNoteAdded`;
- „Wstecz nigdy nie zapisuje” (świadomy `DiscardChangesDialog`);
- stabilność kontraktu libanki (0 co-change);
- flaga `studyQueues` w `DeckPicker` [U];
- `populateEditFields` [U].

| Kandydat | Problemy | Wejścia (N) |
|---|---|---|
| **K1** Rozproszona orkiestracja zapisu w edytorze | P-02, P-03, P-11 | P-01, P-12, P-17 |
| **K2** Równoległe ścieżki zapisu notatki | P-06 | P-05, P-20, P-21 |
| **K3** Podwójny protokół powrotu i odświeżania | P-08 | P-07, P-09, P-16 |
| **K4** `NEF` jako wielorolowy fragment bez warstwy stanu | P-13, P-04 | P-09, P-15 |
| **K5** `NoteEditorCaller` jako utrwalony przełącznik trybu | P-14 | P-09, P-15 |
| **K6** Cykle zależności z udziałem `NEF` | P-18 | – |
| **K7** Obejście fasady libanki w image occlusion | P-19 | – |

## 1. Kontekst przekrojowy

### 1.1 Stanowisko upstreamu wobec edytora **[E]**

- **#21353**: otwarty, milestone 2.27, ostatnia aktualizacja 2026-10-26.
  - Plan: wnieść edytor Svelte z upstreamu Anki za flagą developerską.
  - Treść issue: „The legacy NoteEditorFragment stays the default”.
  - Checklista: podbicie backendu zrobione; flaga, fragment, most Kotlin i testy nie.
- **#1377** (otwarty): plan zastąpienia komponentu edytora ekranem Svelte. Podkomponenty mają przetrwać tę zmianę.
- **Przygotowania**: #22530 (`2e764b0baa`, 2026-10-15) dodał moduł `:note-editor` jako „Prep for a new Note Editor”.
- **Recenzje**:
  - #23074: guard „should have gone in the ViewModel, but it's legacy code without a ViewModel”;
  - #23030: „Since this screen is legacy; I'd side towards ignoring the current issues” (kontynuacja: wysiłek w nowy ekran).
- **NoteEditorViewModel**: żaden PR ani issue tak nazwany nie istnieje (wyszukiwanie `gh`). ViewModele w obrębie edytora obsługują tylko podkomponenty: `AudioRecordingViewModel` (#22470) i `MultimediaViewModel` (`NEF:279`).
- **Migracja reviewera**: #20716 „Make the new study screen the default one” jest otwarty, milestone 2.27. Nie znaleziono issue śledzącego usunięcie `AbstractFlashcardViewer` [U].

### 1.2 Osłony: CI, analiza statyczna, harness testów

**CI**:
- `tests_unit.yml` odpala się na `pull_request`, `push`, `merge_group` i raz w tygodniu (`:24-34`). Uruchamia `./gradlew :AnkiDroid:jacocoCiUnitTestReports` (`:233`) dla modułów wybranych przez `selectAffectedTestModules` (`:197-215`). Wybór obejmuje przechodnio moduły zależne (`buildSrc/.../TestModuleSelection.kt`), więc zmiana w `AnkiDroid/`, `anki-common/` lub `libanki/` uruchamia testy JVM `:AnkiDroid` [E]/[I]. Testy idą na ubuntu, macOS i Windows.
- `tests_emulator.yml` odpala się na PR, tylko API 36 / x86_64. Uruchamia `connectedPlayReleaseAndroidTest`. Wchodzi w to `ContentProviderTest` z testami insert/update notatki, ale żaden test instrumentalny nie zapisuje przez edytor (NSF §7).
- `lint.yml` uruchamia `lintAll ktlintCheck lint-rules:test` z `warningsAsErrors`.
- `.codecov.yml`: statusy pokrycia są informacyjne, nie są bramką.
- Lista required checks w branch protection: [U].

**Analiza statyczna**:
- `lint-rules` ma 30 reguł. Żadna nie ogranicza `getColUnsafe`, uruchamiania korutyn, bezpośredniego `backend.*`, `undoableOp` ani activity result.
- `getColUnsafe` nie jest `@Deprecated`. KDoc (`CM:466-476`) mówi, że to „not safe” i że „[withCol] is a better alternative”. Strażnikiem jest tylko `logUIHangs` w runtime.
- Nie ma detekt, Konsist ani ArchUnit, nie ma też strażnika cykli.

**Harness testów**:
- `FailOnUnhandledExceptionRule` podmienia domyślny handler, więc wymknięty wyjątek oblewa test (`common/src/testFixtures/.../FailOnUnhandledExceptionRule.kt:42-45 (raport: 41-44)`; przywrócenie handlera `:54`).
- `throwOnShowError = true` (`T/RobolectricTest.kt:152`) każe złapanym i pokazanym błędom rzucać dalej. Żeby rozróżnić „złapany” od „wymknięty”, test musi go wyłączyć; precedens: `T/StudyOptionsCorruptionRecoveryRegressionTest.kt:85`.
- Wymuszenie błędu backendu: `CollectionManager.setColForTests` (`CM:542`) plus mockk na `Collection` (`T/dialogs/EmptyCardsViewModelTest.kt:20-26`). Wariant z prawdziwym backendem, czyli usunięcie typu notatki przed zapisem, w repo nie był próbowany [I].
- Wyścigi: harness `withCollectionOnBackgroundThread` + `CollectionManager.setTestDispatcher` (`T/noteeditor/NoteEditorRepeatedSaveTest.kt:51-59`), na razie używany tylko w trybie edycji.

### 1.3 Aktywna praca upstreamu (kolizje, stan 2026-11-29) **[E]**

| Obszar | Otwarte PR | Dotyka |
|---|---|---|
| `NEF` + `NoteEditorMultimediaController` | #23078 (czekanie na wklejone obrazy przed zapisem), #22885 (nagrywanie audio w edytorze), #23226 (usunięcie layoutu nagrywarki) | K1, K4, K6 |
| `CardBrowserFragment` | #23813 (odświeżenie wierszy po imporcie), #23489, #23654, #23347, #23119, #23088, #23367, #22291, #22970, #21847 | K3 |
| `AFV` / reviewer | #22022 (legacy JS API w study screen), #22567, #23695, #23407, #22828 | K3 (K2) |
| IO / `pages` | #23004 | K7 (K2) |

Otwarte issues z tego obszaru:
- split view przeglądarki: #23144 (host panelu edytora), #23405, #23435, #23681, #23219 (zapis w split view nadpisuje lub cofa inne zmiany);
- media i niezapisane zmiany: #23065, #23184, #23400, #23185;
- IO: #23522 (zapis do innej talii niż wyświetlana).

Ich związek z K1/K3 to **[I]** (treści nie czytano w całości). Skan objął 400 najnowszych otwartych PR.

## 2. Kandydaci

### K1. Rozproszona orkiestracja zapisu w edytorze

**Obecny kształt.**

| # | Wejście | Anchor [E] | Guard | Granica błędu wokół zapisu w backendzie | Zakres |
|---|---|---|---|---|---|
| 1 | Menu `action_save` (`NEF` rejestruje się jako `MenuProvider` hosta, `NEF:617-621`, więc dotyczy też panelu przeglądarki) | `NEF:1597-1602` | `allowSaveAction` (`NEF:1555-1558`), potem `saveNoteJob?.isActive` (`NEF:1326`), przy dodawaniu `RunOnlyOnce` (`NEF:1361`) | edycja: `launchCatchingTask` → `runCatching` (`CH:259-273`); dodawanie: brak, bo `addNoteJob.launch` to zwykłe `scope.launch` (`A/utils/OnlyOnce.kt:61-63`) | `saveNoteJob` w scope fragmentu; ciało dodania w osobnym jobie na `lifecycleScope` |
| 2 | Ctrl+Enter | `NEF:1044-1051` | jak 1, o ile host przekazuje klawisze: `NoteEditorActivity.kt:405-406` przekazuje, `CardBrowser` nie (brak `dispatchKeyEvent`, `onKeyUp` `:575-596` przekazuje tylko do `cardBrowserFragment`) | jak 1 | jak 1 |
| 3 | „Save” w dialogu braku clozy | `NEF:505-515`, wywoływany z `displayErrorSavingNote` wewnątrz `addNoteJob` | brak | brak (`lifecycleScope.launch { saveNoteWithProgress() }`) | nowy job na `lifecycleScope` |
| 4 | Dialog „zapisać zmiany?” w split view | `A/CardBrowser.kt:403-406` | żaden guard `NEF` | `launchCatchingTask` aktywności (`CH:226-232`); panel ładuje tylko `EditSelection` (`A/browser/CardBrowserViewModel.kt:400-411`), więc zawsze idzie przez ścieżkę edycji | scope aktywności; fragment podmieniany zaraz potem (`:405`) |
| 5 | Save na stronie IO | `A/pages/ImageOcclusion.kt:80-84` → JS → `A/pages/PostRequestHandler.kt:168-176`, `:227-245` | po stronie Kotlin brak; debounce w JS [U] | wyjątek trafia do `PostRequestBridge:102-109`, który odpowiada HTTP 500 | `lifecycleScope` aktywności IO |

- **[E]** Gałąź dodawania w `saveNote()` kończy się zaraz po zaplanowaniu `addNoteJob` (`NEF:1361-1370`). `saveNoteJob` obejmuje więc tylko przygotowanie: media, pola i tagi.
- **[E]** W aplikacji są trzy mechanizmy pojedynczego wykonania i każdy ma jednego użytkownika:
  - `RunOnlyOnce` (`NEF:241`);
  - ręczny guard `saveNoteJob` (`NEF:1325-1331`);
  - `OnlyOnce.preventSimultaneousExecutions` (`AFV:857`).
- **Kształt w jednym zdaniu**: orkiestracja zapisu żyje w całości w `NEF` plus jedno bezpośrednie wywołanie z `CardBrowser`. Pięć wejść miesza dwa guardy (jeden częściowy), trzy różne granice błędu i trzy zakresy korutyn.

**Historia i intencjonalność.**
- **[E]** `626fb02e92` (#16432, 2024-05, „use field check from backend”) zamienił wywołanie inline `withProgress { undoableOp { addNote } }` na `lifecycleScope.launch { checkNoteFieldsResponse; saveNoteWithProgress() }`. Inline działało, bo `saveNote()` już wtedy było `suspend` i biegło w `launchCatchingTask`. Ani commit, ani PR, ani około 25 komentarzy recenzji nie uzasadnia dodatkowego `launch`.
- **[E]** Snackbar „zapisz mimo to” z tego samego PR zmieniono na dialog w `8e0db75c3b` po recenzji. Gołe `lifecycleScope.launch` przeszło bez zmian i bez komentarza.
- **[E]** `75dd9e043a` (#20131) naprawia #17375: crash `PoisonError`/`BackendFatalError` przy wielokrotnym kliknięciu „add”. Patch z recenzji podmienia jeden token na `addNoteJob.launch` i dodaje `RunOnlyOnce`. O obsłudze błędów nie dyskutowano.
- **[E]** W recenzji #23074 (`e6e2a01545`) obie luki zapisano wprost jako „acceptable findings, no action required”:
  - `saveNoteJob` jest nieaktywny, gdy dodanie wciąż trwa;
  - `CardBrowser.showSaveChangesDialog` omija single-flight.
- **[E]** `CardBrowser.kt:393-413` pochodzi z `c9260b62bc` (#16764, GSoC'24). Cel: zapytać o zapis przed przejściem do innej notatki. Dlaczego `saveNote()` wołane jest bezpośrednio, nie podano [U].
- **Werdykt: przypadkowa złożoność**, z jednym elementem nośnym. Ochrona przed podwójnym dodaniem (#17375) jest uzasadniona i musi przetrwać każdy docelowy kształt. Luki zaakceptowano w recenzji z powodu „legacy”, a ten powód wciąż obowiązuje (1.1). Luki w obsłudze błędów nie omawiano w żadnym z przejrzanych PR [E dla braku].

**Wykonalność.**
- **Abstrakcje.** Wystarczą istniejące: `launchCatchingTask` i `saveNoteJob`. Precedens typowanego wyniku zapisu: `InstantEditorViewModel.kt:150-165` (`SaveNoteResult`).
- **Blast radius.**
  - Widoczny dla kompilacji: brak, jeśli sygnatura `saveNote()` zostaje.
  - Behawioralny: `saveNote()` kończyłoby się po dodaniu, nie przed nim. To zmienia timing w testach wołających `saveNote()` bezpośrednio: według NSF §7 to 34 wywołania w 4 plikach testów JVM. Dotyka też `CardBrowser.kt:404-405`.
  - Zero co-change z engine (NSF §8), więc zmiana zostaje w `NEF` [I].
- **Osłony.**
  - Są: `NoteEditorRepeatedSaveTest` (tylko edycja), `NoteEditorRapidImportSaveTest`, `FailOnUnhandledExceptionRule`, CI JVM na PR.
  - Brakuje: podwójnego zapisu w dodawaniu, wyjątku backendu przy dodaniu, przycisku „Save” w dialogu clozy, sekwencji zapis-i-podmiana w split view w trybie dodawania.
- **Koszt: S.** Sub-agent szacuje około 40 linii w `NEF` plus testy [I].
- **Kolizje**: #23078, #22885 i #23226 dotykają `NEF`.

### K2. Równoległe ścieżki zapisu notatki

**Obecny kształt.**

| Ścieżka | Walidacja | Błędy | Powiadomienie | Wątek | Konsument |
|---|---|---|---|---|---|
| `NEF` add (`:1314-1316`) | `checkNoteFieldsResponse` (`:1362`) | wymyka się [I] | `undoableOp`, handler `null` | `withCol`; tagi przez `getColUnsafe` (`:1352`) | UI |
| `NEF` update + `setDeck` (`:1379`, `:1416-1420`) | brak | `runCatching` wołającego | `undoableOp(NEF)`, dwa razy przy zmianie talii | `withCol`; `getColUnsafe` (`:1382-1409`) | UI |
| `InstantEditorViewModel.kt:132-168` | `checkNoteFieldsResponse` (`:139`, poza `try`) | `try/catch` → `SaveNoteResult.Failure` + crash report | `undoableOp`, `null` | ViewModel + `withCol` | UI |
| IO, `PostRequestHandler.kt:168-176`, `:227-245` | backend/JS [U] | HTTP 500 | `undoableOp { OpChanges.parseFrom(data) }`, tylko powiadomienie, bo zapis robi backend | `withCol` | strona web |
| `CardContentProvider.kt:598`, `:935`, `:984` | liczba pól (`:928-930`) | wyjątki przez Binder | `publishAllValuesChanged()` (`:1543-1545`), ALL, tylko gdy count > 0 | `getColUnsafe` po `awaitCompletion` (`:267-274`) | aplikacje zewnętrzne |
| `AnkiDroidJsAPI.kt:453` / `:476` | uprawnienia (`:446-448`) / brak spacji (`:463-466`) | HTTP 500 | brak | `getColUnsafe` / `withCol` | JS kart |
| `AFV:2749`, `ReviewerViewModel.kt:683` | pominięcie, gdy tagi bez zmian | `launchCatchingTask` / `launchCatchingIO` | `undoableOp`, `null` | `withCol` | reviewer |
| `NoteService.kt:161-174` (`toggleMark`) | brak | wołającego | `undoableOp(handler)` | `withCol` | reviewer, previewer |
| `A/preferences/DeveloperOptionsFragment.kt:243` | brak | `launchCatchingTask` | brak | `withCol` | opcje developerskie |
| `CardBrowserViewModel.kt:1395` (`updateNotes`) | brak | `progressManager` | `undoableOp(VM)` | `withCol` | UI |

- **[E]** Parametr `skipUndoEntry` mają tylko `updateNote`/`updateNotes` i `updateCard`/`updateCards` (`libanki/.../Collection.kt:634-668`), z domyślną wartością `false`. Poza tymi definicjami w kodzie produkcyjnym nikt go nie przekazuje (`git grep skipUndoEntry`). Ścieżki **aktualizacji** proszą więc backend o wpis undo, także z ContentProvidera i JS API [I]. Dla `addNote` zachowanie undo zależy od backendu [U]. `undoableOp` (`OCN:24-41`) steruje tylko powiadomieniem `ChangeManager`. To doprecyzowuje NSF TD-6 dla aktualizacji: „bez `undoableOp`” znaczy „bez powiadomienia przez op-changes”, nie „bez undo”.
- **[E]** Jedyny wspólny wrapper zapisu to `undoableOp` (8 (raport: 9) z 12 ścieżek; na poziomie call site'ów: 7 z 13 wywołań `addNote`/`updateNote`/`updateNotes` leży wewnątrz `undoableOp`, a ścieżka IO używa go tylko do powiadomienia). `NoteFieldsCheckResult` używają dwie. `NoteService` to worek helperów: zapisuje tylko `toggleMark` (P-20).

**Historia i intencjonalność** (werdykt per kanał):
- **Instant editor**: wyrównany z edytorem świadomie (#16393, deklaracja w #16432).
- **IO**: zapis i walidacja należą do strony backendu (#14884, `b0d66d6eab`), z założenia.
- **ContentProvider bez `undoableOp`**: **świadome ograniczenie**.
  - #18202 („add should use ChangeManager”) zastąpiło #20907: „infeasible to make CardContentProvider compatible with suspend due to Android limitations”.
  - #21213 (`37ccebbad0`) dodał `notifyAllValuesChanged()` z TODO o węższych `OpChanges`.
- **ContentProvider bez fields check**: **unknown**, bez dowodu w żadną stronę.
- **JS API bez `undoableOp`**: **przypadkowa złożoność**. W #17795 maintainer odnotował, że `updateNote` jest undoable, ale nie jest tu obsługiwane. Follow-upu nie znaleziono [U].
- **Wspólna usługa zapisu**: upstream nigdy jej nie proponował [U, wyszukiwanie `gh`]. Najbliższa jest „Kotlin editor session” z planu #21353, ale dotyczy tylko nowego edytora.

**Wykonalność. STOP: przeprojektowanie pojęć biznesowych.** Prawdziwa naprawa K2 to decyzja, co znaczy „zapis notatki” dla każdego kanału:
- jakie reguły walidacji obowiązują aplikacje zewnętrzne (`:api`, `FlashCardsContract`) i szablony kart (JS API);
- czy ich zapisy mają powiadamiać subskrybentów;
- jak to pogodzić z synchronicznym API ContentProvidera.

To nie jest struktura kodu, tylko temat na osobną, późniejszą analizę. Jedyny bezpieczny krok bez tej decyzji to testy charakteryzujące obecne zachowanie, np. insert z providera z pustym pierwszym polem [I]. Koszt, gdyby to realizować: L, bo chodzi o zewnętrzne, wersjonowane kontrakty.

### K3. Podwójny protokół powrotu i odświeżania

**Obecny kształt.**

| Host | Uruchamia / osadza | Czyta activity result | `opExecuted` |
|---|---|---|---|
| `NoteEditorActivity` | osadza (`:152-172`); delegat `onNoteSaved` (`:439`) | n/d | nie subskrybuje |
| `CardBrowser`, panel | `newInstance(EditSelection)` (`:415-418`) | `setResult` z `NEF:1790-1795` ląduje na aktywności i nikt go nie czyta [I] | subskrybuje (`:144`); `handler is NoteEditorFragment` → `NOTE_EDITOR` (`:660-672`) |
| `CBF`, dodawanie | `onAddNoteActivityResult` (`:217-225`) | `RESULT_OK` → wyszukiwanie | własny `opExecuted` (`:1432-1446`) jest martwy; pod `CardBrowser` dodanie przychodzi z handlerem `null` → `EXTERNAL` → drugie wyszukiwanie [I] |
| Zakładka Browse w bottom nav | `HomeScreenNavigation.kt:183` (`::CardBrowserFragment`) | tylko dodawanie | `DeckPicker.opExecuted` (`DeckPicker.kt:2634-2645`) nie przekazuje zmian do przeglądarki; odświeżenie robi `CBF.onStart` → `refreshRows` (`:1064-1068`, komentarz: „Search update flows can be missed while the note editor is open”) |
| Legacy reviewer, edycja | `editCurrentCardLauncher` (`AFV:326-338`) | `EXTRA_RELOAD_REQUIRED` → `performReload` (`:359-362`); `RESULT_OK` → pusta `onEditedNoteChanged` (`:763`) | subskrybuje (`:370`), `:2755-2762` |
| Nowy reviewer, previewer, instant editor | `navigate` | nie | `ReviewerViewModel` / `PreviewerViewModel`; instant editor: nie |
| `NEF` → strona IO (edycja) | `requestIOEditorCloser` (`NEF:419-431`) | ustawia `reloadRequired = true`, ale woła `closeNoteEditor(RESULT_UPDATED_IO_NOTE, null)` | strona IO powiadamia przez własny `undoableOp` |

**Sygnały wytwarzane, a niekonsumowane** [E]:
- `EXTRA_NOTE_CHANGED` (`NEF:1782`);
- echo `EXTRA_ID` (`NEF:1284`): brak czytelnika wewnątrz aplikacji, a zewnętrzny jest nieosiągalny, bo `IntentHandler2` nie używa `FLAG_ACTIVITY_FORWARD_RESULT` [I];
- klucz stanu `customViewIds` (`NEF:642`), nigdy nieodtwarzany.

**Gubiony sygnał przy edycji IO** [E]: `closeNoteEditor(RESULT_UPDATED_IO_NOTE, null)` (`NEF:428`) woła `setResult(result)` bez intentu (`NEF:1790-1795`), więc `reloadRequired` z `:427` nie dociera do hosta.
- Legacy reviewer sprawdza tylko `RESULT_OK` i `RESULT_CANCELED` (`AFV:330-336`), a `RESULT_UPDATED_IO_NOTE = 11` (`NEF:2896 (raport: 2895)`) nie trafia w żadną gałąź.
- Odświeżenie przychodzi więc najpewniej tylko przez `opExecuted` po `undoableOp` strony IO [I].

**Sygnały konsumowane, a nigdy niewytwarzane** [E]:
- `CBF.opExecuted`;
- override `onEditedNoteChanged`.

**Asymetrie** [E]:
- `onNoteSaved` jest wołany tylko po dodaniu (`NEF:1306`);
- dodanie przekazuje handler `null` (`NEF:1314`).

**Historia i intencjonalność.**
- **[E]** Migracja na op-changes szła serią PR:
  - #15496, #15527 (`7e21b4d723`, komentarz i guard `NEF:1412-1415`);
  - #15615 (`7631ab9e45`, scalenie callerów edycji, bo „we handle the change in CardBrowser.opExecuted”);
  - #15728 (nowe previewery domyślne; usunięcie jedynego override'u `onEditedNoteChanged`);
  - #18273, #18406 („Handle changes with opExecuted instead of using an activity result”);
  - #20882 (`29f420fca3`, 2026-04-28, usunięcie ostatniego czytelnika `NOTE_CHANGED`).
- **[E]** `c1cbd16476` (#18463, 2025-06-09, „move opChanges to fragment”) dodał do `CBF` `Subscriber` i `opExecuted` bez `subscribe`. `git log -S 'ChangeManager.subscribe'` po ścieżce fragmentu nic nie zwraca, więc w historii tego pliku subskrypcji nie było. Otwarte #21669 („Undo doesn't refresh the Card Browser's row list”) może być związane [I].
- **[E]** `b39026f2ab` (#22675, 2026-10-16) dodał handler fragmentu tylko w `updateNote` i `setDeck`, żeby przeglądarka pokazywała licznik po edycji. Dodawanie było poza zakresem PR; powodu pominięcia nie podano [U].
- **Werdykt.** Migracja to **świadome ograniczenie (decyzja nośna)**. Robiona jest przyrostowo, a jej powód, czyli legacy reviewer czytający activity result, obowiązuje do czasu #20716.
- **Werdykt dla pozostałości: przypadkowa złożoność.** Dotyczy to `EXTRA_NOTE_CHANGED`, pustego hooka, zawsze prawdziwego guardu, martwego subskrybenta, handlera `null` przy dodaniu i gubionego `reloadRequired` po IO.

**Wykonalność.**
- **Abstrakcje.** Wystarczą istniejące: `ChangeManager`, `undoableOp(handler)`, `ViewerRefresh`, mapowanie `Origin` w `CardBrowser`.
- **Blast radius.**
  - T1: stałe `EXTRA_RELOAD_REQUIRED`, `EXTRA_NOTE_CHANGED` i `RESULT_UPDATED_IO_NOTE` (`NEF:2863-2865`, `:2896 (raport: 2895)`), czytane w `AFV:360` i `PostRequestHandler.kt:243`.
  - T2: `AFV:326-366`, `Reviewer.kt:236-240`, `CBF:217-225`, `NEF:338-345`, `CardBrowser.kt:660-672` i 11 subskrybentów (NSF T2.3).
  - Ryzyko zmiany zachowania: handler przy dodaniu zmienia `Origin` na `NOTE_EDITOR`, co może zdublować feedback z activity result [I].
- **Osłony.**
  - Są: `T/browser/CardBrowserCollectionChangedTest.kt:37-47`, `OpChangesNotifierTest`, `ChangeManagerTest`, `ViewerRefresh` w `AbstractFlashcardViewerCommandTest:100-112`.
  - Brakuje: testu, że zapis z edytora powiadamia subskrybentów; kodów wyniku i extras po zapisie (według sub-agenta wykonalności jedyny test kodu wyniku to `RESULT_CANCELED` przy Wstecz, `T/NoteEditorTest.kt:306-317`); odświeżenia reviewera po edycji.
- **Koszt: M.** Czterech konsumentów w dwóch hierarchiach, a ostatni krok zależy od #20716.
- **Pytanie produktowe/API**: tylko to, czy ktoś z zewnątrz czyta extras wyniku [U]. Wskazówka: `IntentHandler2` nie przekazuje wyniku dalej [I].
- **Kolizje**: około 10 otwartych PR na `CBF` i 5 na `AFV` (1.3).

### K4. `NoteEditorFragment` jako wielorolowy fragment bez warstwy stanu

**Obecny kształt.**
- **[E]** Inwentarz ról według zakresów linii (przybliżonych):
  - stan: 224-320;
  - launchery wyników: 338-431;
  - wklejanie i drag&drop: 432-466;
  - UI błędów zapisu i dialog clozy: 477-537;
  - cykl życia i save/restore: 542-652;
  - `setupEditor` z przełącznikiem callera i IO: 653-935;
  - aparat i crop IO: 937-1008;
  - formatowanie, skróty klawiszowe, import z intencji: 1009-1203;
  - wykrywanie niezapisanych zmian i API panelu: 1204-1272;
  - orkiestracja zapisu: 1274-1490;
  - menu i typ notatki: 1491-1683;
  - podgląd: 1684-1747;
  - zamykanie i protokół wyniku: 1748-1822;
  - tagi i edytor szablonów: 1823-1853;
  - multimedia: 1854-2056;
  - pola sticky: 2057-2124;
  - UI pól i styl duplikatu: 2125-2297;
  - insets: 2298-2355;
  - własne przyciski toolbaru: 2356-2591;
  - klasy wewnętrzne: 2727-2837;
  - companion: 2839-2928.
- **[E]** Stan fragmentu:
  - 38 właściwości `var` na poziomie klasy, w tym 12 (raport: 11) referencji do pojedynczych widoków (z `toolbar: Toolbar`, który dziedziczy po `FrameLayout`, `noteeditor/Toolbar.kt:69`), plus lista widoków `editFields`;
  - 10 z nich jest zapisywanych ręcznie w `addInstanceStateToBundle` (`NEF:630-652`);
  - niezapisane zostają m.in. `isTagsEdited`, `sourceText`, `aedictIntent`, `addNoteErrorMessage` i `currentImageOccPath`. Tej ostatniej potrzebuje wynik aparatu (`:940`), więc ginie przy process death [I].
- **[E]** `getColUnsafe` występuje w 24 liniach, z czego 2 to definicja właściwości (`NEF:251-252`). Zostają 22 miejsca użycia, w tym:
  - ścieżka zapisu: `:1352`, `:1382`, `:1384`, `:1399`, `:1409`;
  - styl duplikatu przy każdym znaku pierwszego pola: `:2203`;
  - getter `currentlySelectedNotetype` (`:2672`), wołany przy każdym przygotowaniu menu przez `allowSaveAction` (`:1518` → `:1555` → `:2679`).
- **[E]** Moduł `:note-editor` zawiera tylko dialog układu toolbaru (Compose), `ToolbarPreferences` i enum `ToolbarLayoutMode`. Nie ma w nim stanu notatki ani logiki zapisu. Zależy tylko od `:common:android` (`note-editor/build.gradle.kts:14-16`).
- **[E]** Wzorce, na których można się oprzeć: `InstantEditorViewModel` (`viewModelScope`, `withCol`, `undoableOp`, sealed wynik), `CardBrowserViewModel` (`undoableOp(this)`, komendy do UI), `ImageOcclusionViewModel` (`SavedStateHandle`). `NEF` już używa `MultimediaViewModel by activityViewModels()` (`NEF:279`).

**Historia i intencjonalność.**
- **[E]** `getColUnsafe` wprowadzono w `036b882677` (2022) jako przejściowe („not practical to update all the legacy code”). Od tego czasu trwa seria commitów, które go usuwają.
- **[E]** Nie było próby wprowadzenia `NoteEditorViewModel` (1.1).
- **[E]** Upstream planuje zastąpienie ekranu (#21353, #1377, #22530).
- **Werdykt: przypadkowa złożoność** (wzrost legacy), ale zamrożenie jej jest **świadomą decyzją**. Maintainerzy wolą zastąpić ekran niż go refaktoryzować. Decyzja obowiązuje na HEAD: milestone 2.27 jest otwarty.

**Wykonalność.**
- **Abstrakcje.** Potrzebna nowa klasa (ViewModel), ale według istniejącego wzorca. `:note-editor` nie może jej jeszcze hostować.
- **Blast radius.** Całe API hosta z T1 (`saveNote`, `hasUnsavedChanges`, `isEditingSameCards`, `reloadNoteFromCollection`) i ręczne klucze `Bundle` przy process death. 122 commity w 12 miesięcy (NSF §8) oznaczają wysokie ryzyko konfliktów.
- **Koszt: L.**
- **Część lokalna (N)**: zamiana `getColUnsafe` na `withCol` w 5 miejscach już-`suspend` `saveNote` jest zgodna z upstreamową serią usuwania i naturalnie wchodzi w krok 3 K1 [I].

### K5. `NoteEditorCaller` jako utrwalony przełącznik trybu

**Obecny kształt.**
- **[E]** Enum ma **12 wartości** (`NEF:2877-2888 (raport: 2875-2888)`). Numeracja sięga 14, z lukami 4–6 po usuniętych stałych, np. `CARDBROWSER_EDIT = 6` usunięte w #15615. `RESULT_UPDATED_IO_NOTE = 11` (`NEF:2896 (raport: 2895)`) ma tę samą liczbę co `REVIEWER_ADD`, ale w innej przestrzeni nazw.
- **[E]** Odczyty `caller` w `NEF`: 12 miejsc sterujących decyzją plus 1 log.
  - dodawanie lub edycja: `:564`, `:683-726`;
  - zamknięcie po zapisie i wynik: `:1280`, `:1283`, `:1286`;
  - guard aktualizacji: `:1415`;
  - domyślna talia: `:795`, `:1318`;
  - IO i obraz: `:837`, `:870`, `:920`;
  - tożsamość panelu przeglądarki: `:1254`.

  Zapisy: `:304`, `:550`, `:563`, `:567`, `:848`. Ten ostatni resetuje callera do `NO_CALLER` przy braku typu notatki; po zapisie i odtworzeniu stanu edytor by się zamknął [I].
- **[E]** Wartości int przekraczają granice trwałości i IPC:
  - zapisany stan (`:632` / `:550`);
  - argumenty `NoteEditorDestination` (`A/noteeditor/NoteEditorDestination.kt:21-65`) i `addNoteArgs` (`NEF:2913`);
  - dynamiczny skrót launchera trzymany przez OS (`A/NavigationDrawerActivity.kt:536-539`), budowany ręcznie z pominięciem Destination;
  - `PendingIntent` widżetu (`widgets/.../AddNoteWidget.kt:40-42`);
  - eksportowany `IntentHandler2`, który przekazuje wszystkie extras (`A/IntentHandler2.kt:31-40`, `AndroidManifest.xml:369-380`), więc `CALLER` z zewnątrz dociera do `NEF:563` [I].
- **[E]** Mapowanie Destination → caller jest wiele-do-jednego i istnieje tylko w `toIntent`. Mapowania odwrotnego nie ma. Żadna Destination nie produkuje `NO_CALLER`, `STUDYOPTIONS`, `NOTEEDITOR_INTENT_ADD` ani `ADD_IMAGE`.

**Historia i intencjonalność.**
- **[E]** `50b05e75dc` (#17435, 2024-12) zamienił stałe int na enum. W recenzji maintainer chce jawnych intów zamiast ordinali i odnotowuje, że `fromValue` teraz rzuca. Autor odpowiada, że woli raport crasha przy nieoczekiwanej wartości. Ten sam maintainer pisze, że nie lubi `Caller` architektonicznie i że klasa jest „planned to be deleted”.
- **[E]** #21641 (`6e09bc5289`) wprowadził `NoteEditorDestination`, żeby oddzielić funkcje od edytora (#20737, moduły funkcji). Destination opakowuje callera, nie zastępuje go. Dokumentu o zastąpieniu nie znaleziono [U].
- **Werdykt.**
  - Jawne inty i rzucanie na nieznaną wartość: **świadome ograniczenie (decyzja nośna)**, wciąż ważne.
  - Użycie callera jako rozproszonego przełącznika trybu: **przypadkowa złożoność**, tolerowana, bo klasa ma zniknąć.
  - Czy numeracja jest kontraktem kompatybilności, nikt nie napisał [U]. Skróty i widżety trzymają inty poza aplikacją [E].

**Wykonalność.**
- **Abstrakcje.** Istnieją Destination i Navigator (`anki-common/.../Navigator.kt`). Brakuje mapowania `Bundle` → tryb.
- **Ścieżka i koszty** (sub-agent):
  1. przypięcie intów w teście: S;
  2. przeniesienie enum z companion `NEF`: S, tylko kompilacja;
  3. skrót launchera przez Destination: S;
  4. jednorazowe wyprowadzenie trybu: M.
- **Korekta propozycji sub-agenta**: krok „uczynić `fromValue` totalnym” odwraca świadomą decyzję z #17435. To decyzja o zachowaniu, nie refaktor, więc wyłączam go ze ścieżki.
- **Ograniczenie biznesowe**: zachowania per caller muszą zostać 1:1. Dotyczy to `lastSharedDeckId` tylko dla `NOTEEDITOR_INTENT_ADD` (`:1318`), aedict oraz guardu aktualizacji (`:1415`).

### K6. Cykle zależności z udziałem `NEF`

**Obecny kształt.**
- **[E]** `NoteEditorMultimediaController` przyjmuje `fragment: NoteEditorFragment` (`:48`). Używa 6 członków specyficznych dla `NEF`: `getCurrentMultimediaEditableNote` (`:58`, `:85`, `:207`), `multimediaViewModel` (`:83`), `insertStringInField` (`:255`, `:304`), `editFieldAt` (`:297`), `markMultimediaChanged` (`:306`) i `showLargeMediaFileWarning` (`:308`). Reszta to ogólne API `Fragment`.
- **[E]** W drugą stronę `NEF` odwołuje się do kontrolera w 10 (raport: 8) miejscach: konstruktor `:364` i 9 wywołań, czyli `handleActions` (`:353`, `:1988`), `handleResult` (`:357`), `onPaste` (`:457`, `:1943`), save/restore (`:558`, `:644`), `handleImageIntent` (`:870`) i `awaitMediaImports` (`:1337`). To realne zachowanie w obie strony.
- **[E]** Są jeszcze dwa cykle długości 2, których nota jdeps nie wymienia:
  - `NEF ↔ NoteEditorActivity` (`NEF:321-325`, `:1526-1527`, `:2318`);
  - `NEF ↔ FieldState` (`FieldState:22`, `:160`; raport: tylko `:22`).
- **[E]** Długi cykl przechodzi przez `NEF` tylko dwiema krawędziami stałych lub companion:
  - `NavigationDrawerActivity → NEF`: tylko `EXTRA_CALLER` i `NoteEditorCaller.DECKPICKER.value` (`:41`, `:539`);
  - `NEF → CardTemplateEditor`: tylko companion `getIntent` (`NEF:1842`).

  `CardTemplateEditor` nie odwołuje się z powrotem do `NEF`.

**Historia i intencjonalność.**
- **[E]** Kontroler wydzielono w `829cd8ae31` (#20915, 2026-05-22). Uzasadnienie z PR: „keep things decoupled and testable and since NoteEditor will be migrated in future I want to clean things”. Launchery zostały we fragmencie z wymogu frameworka. Nie napisano, czy referencja zwrotna jest krokiem tymczasowym [U].
- **[E]** Krawędź skrótu launchera pochodzi z `c876b8f25a` (2021). Rozplątywanie trwa: Destination (#21641), moduły funkcji (#20737), a README `anki-common` mówi, że moduł istnieje, by łamać cykle.
- **Werdykt: przypadkowa złożoność.** Wydzielenie kontrolera jest częściowe; długi cykl to przypadek, a upstream aktywnie go rozplątuje.

**Wykonalność.**
- **Abstrakcje.** Dla kontrolera potrzebny jest nowy, wąski interfejs hosta (6 członków). Dla krawędzi stałych wystarczy przeniesienie stałych i enum, a dla edytora szablonów Destination.
- **Blast radius.** Zmiany widoczne tylko w kompilacji. Confidence co-change kontrolera z `NEF` wynosi 0,67 (NSF §8), więc szew lokalizowałby zmiany [I].
- **Osłony.**
  - Są: `NoteEditorMultimediaControllerTest` (recreate `:103`, saved state `:156-183`).
  - Brakuje strażnika cykli w CI, więc cykle mogą wrócić.
- **Koszt.** S na krawędź; rozplątanie całego SCC to L lub [U].
- **Kolizje**: #23078, #22885 i #23226 dotykają kontrolera i `NEF`.

### K7. Obejście fasady libanki w image occlusion

**Obecny kształt.**
- **[E]** `ImageOcclusionViewModel.kt:99-103` ustawia talię przez fasadę (`decks.select`). Reset w `:131-144` idzie bezpośrednio: `backend.setCurrentDeck(originalDeckId)`.
- **[E]** `Decks.setCurrent` to `col.backend.setCurrentDeck(deck)` (`libanki/.../Decks.kt:540-542`), a `Decks.select` woła `setCurrent` i odrzuca `OpChanges` (`:565-573`). Zamiana na `decks.select(originalDeckId)` daje więc ten sam call do backendu [E z kodu].

**Historia i intencjonalność.**
- **[E]** Mechanizm tymczasowej podmiany talii wszedł w `fecfa6a409` (#17409). Backend dodaje notatkę IO do bieżącej talii, a globalna zmiana talii zepsułaby reviewera. Uzasadnienie powtarza KDoc `:127-139`. Wrapper `setCurrent` istnieje od `d323167d9d` (2024-03).
- **Werdykt.** Podmiana talii to **świadome ograniczenie (decyzja nośna)**; otwarte #23522 pokazuje, że wciąż jest kruche. Wywołanie backendu zamiast libanki to **przypadkowa złożoność**.

**Wykonalność.**
- Jeden krok, istniejąca abstrakcja, test już jest (`T/pages/viewmodel/ImageOcclusionViewModelTest.kt:81-97`). Koszt: S.
- Wartość jest znikoma: bezpośredni `backend.*` jest w aplikacji powszechny, a liczby różnią się zależnie od metody.
  - sub-agent wykonalności: 21 (raport: 19) wywołań w 12 plikach `AnkiDroid/src/main` (19 bez odbiorcy `backend.$M(...)` plus 2 kwalifikowane `$X.backend.$M(...)`);
  - sub-agent historii: 34 odwołania w 24 plikach (nieodtworzone; identyfikator `backend` występuje 47 razy w 23 plikach, zob. weryfikacja W-52);
  - mapa repo: 23 pliki z `net.ankiweb.rsdroid.Backend`.

  Jedna linia nie usuwa więc kategorii problemu.
- Kolizja: #23004.

## 3. Refactor opportunities

**Kryteria rankingu**, każde z dowodem z sekcji 2:
1. **Koszt długu**: defekty i ryzyka przypisane kandydatowi.
2. **Koszt zmiany**: S/M/L, blast radius i osłony.
3. **Intencjonalność**: przypadkowa złożoność to uczciwy cel, a części nośne trzeba zachować.
4. **Trwałość wyniku**: czy zmiana przeżyje wymianę edytora (1.1).
5. **Kolizje** z aktywną pracą upstreamu (1.3). Wpływają na timing, nie na wartość.

| | Koszt długu | Koszt zmiany | Intencjonalność | Trwałość | Kolizje |
|---|---|---|---|---|---|
| K1 | **wysoki** (P-01..P-03, P-11) | **S** | przypadkowa + 1 element nośny | średnia [I] | średnie (3 PR na `NEF`) |
| K3 | średni (konkretne zgubione i martwe sygnały) | M | migracja świadoma, pozostałości przypadkowe | **wysoka** (konsumenci zostają) | wysokie (`CBF`, `AFV`) |
| K6 | niski (brak dowodu defektu) | S/krawędź | przypadkowa | **wysoka** (jawna intencja #20915, #1377) | średnie (3 PR na kontrolerze) |
| K5 | niski–średni | S–M | części nośne świadome | niska (klasa do usunięcia) | niskie |
| K4 | średni | **L** | zamrożenie świadome | **niska** (ekran do wymiany) | **najwyższe** |
| K2 | średni | L | mieszana per kanał | – | – (stop: pojęcia biznesowe) |
| K7 | znikomy | S | podmiana nośna, wywołanie przypadkowe | wysoka | niskie |

### 3.1 Miejsce 1: K1, jedno strzeżone wejście zapisu w edytorze

**Obecny → docelowy kształt.**
- **Dziś**: 5 wejść, 3 mechanizmy pojedynczego wykonania, 3 granice błędu, a dodanie biegnie jako rodzeństwo zadania z `runCatching` (2.K1).
- **Docelowo**: jedna ścieżka `suspend`, w której dodanie jest awaitowane inline, pod jednym guardem single-flight i jedną granicą błędu. Wszystkie wejścia z interfejsu edytora (menu, Ctrl+Enter, dialog clozy, dialog split view) przechodzą przez tę ścieżkę. Ochrona przed podwójnym dodaniem z #17375 zostaje.

**Dlaczego to miejsce.**
- Koszt długu jest najwyższy w inwentarzu:
  - P-01: prawdopodobny crash zamiast dialogu przy błędzie backendu w dodawaniu [I], przy czym błędy backendu na tej ścieżce zdarzały się w praktyce (#17375);
  - P-03: wyścig drugiego tapnięcia;
  - P-02 i P-11: zapisy z pominięciem guardów;
  - otwarte issues o zapisie w split view (1.3, związek [I]).
- Koszt zmiany jest najniższy: S, bez nowej abstrakcji, bez blast radius widocznego dla kompilacji, z testami JVM `:AnkiDroid` w CI na każdym PR.
- Kształt jest przypadkowy (`626fb02e92` bez uzasadnienia), więc nie łamie żadnej decyzji.
- Ryzyko „inwestycji w legacy” jest małe, bo zmiana jest rozmiaru poprawek, które upstream wciąż merguje (`2eb73a8476`, `e6e2a01545`) [I].

**Blast radius.**
- `NEF`: `launchSaveNote`, `saveNote`, `saveNoteWithProgress`, `noClozeDialog`, `addNoteJob` / `RunOnlyOnce`.
- `CardBrowser.kt:393-413`.
- Behawioralnie: `saveNote()` kończy się po dodaniu. Dotyka 34 wywołań `saveNote()` w testach JVM (NSF §7) i sekwencji zapis-i-podmiana w `CardBrowser.kt:404-405`.
- Bez zmian w engine.

**Szkic inkrementalnej ścieżki.** Każdy krok można wysłać i cofnąć osobno.
1. Testy charakteryzujące i regresyjne, bez zmian produkcyjnych (krok-prerekwizyt).
2. „Save” w dialogu clozy przez strzeżone wejście zamiast gołego `lifecycleScope.launch`.
3. Dodanie inline w `saveNote()` zamiast `addNoteJob.launch`. `saveNoteJob` obejmuje wtedy dodanie, a `launchCatchingTask` jego błędy, co usuwa P-01 jako efekt uboczny [I]. W tym samym miejscu można zamienić 5 `getColUnsafe` na `withCol` (część lokalna K4).
4. Dialog split view w `CardBrowser` przez to samo wejście (dołączenie do single-flight zamiast bezpośredniego `saveNote()`).
5. Usunięcie `RunOnlyOnce`, gdy nie ma już użytkowników; test podwójnego dodania zostaje jako strażnik #17375.

**Pierwszy krok-prerekwizyt.** Testy w `T/noteeditor/`, obok `NoteEditorRepeatedSaveTest.kt`:
- **Podwójne dodanie**: wariant w trybie dodawania (`NoteEditorDestination.AddNote()`), dwa wyzwolenia przez menu i asercja, że liczba notatek rośnie dokładnie o 1. Harness wyścigów jest w `:51-59`.
- **Błąd backendu przy dodaniu**: wymuszony przez `setColForTests(spyk(col))` (`CM:542`) albo przez usunięcie typu notatki [I], z `throwOnShowError = false`. Oczekiwanie: dialog błędu zamiast wyjątku przechwyconego przez `FailOnUnhandledExceptionRule`. Według `AGENTS.md` ten test musi dziś oblewać z oczekiwanego powodu.
- **Dialog clozy**: „Save” zapisuje dokładnie raz.

### 3.2 Miejsce 2: K3, dokończenie migracji odświeżania na op-changes i usunięcie pozostałości

**Obecny → docelowy kształt.**
- **Dziś**: cztery kanały sygnału (extras, kody wyniku, `ChangeManager`, delegat). Hosty używają różnych podzbiorów (tabela w 2.K3), są sygnały martwe i jeden gubiony.
- **Docelowo**: `ChangeManager` jako jedyny sygnał odświeżenia, z edytorem jako handlerem zarówno przy dodaniu, jak i przy edycji. Kody wyniku znaczą tylko „zamknięto” lub „anulowano”. Pozostałości znikają, a czytanie activity result w legacy reviewerze odchodzi razem z nim.

**Dlaczego to miejsce.**
- Migracja jest świadoma i trwa, więc refaktor idzie z kierunkiem upstreamu, nie pod prąd.
- Koszt długu jest średni, ale konkretny:
  - gubiony `reloadRequired` po edycji IO (`NEF:427-428`);
  - dodanie z edytora klasyfikowane jako `EXTERNAL` (`NEF:1314`, `CardBrowser.kt:660-672`);
  - martwy `CBF.opExecuted`;
  - zakładka Browse zależna od fallbacku w `onStart`.
- Większość pracy jest po stronie konsumentów (przeglądarka, reviewer), którzy przeżyją wymianę edytora. Nowy edytor dostanie gotowy, jednokanałowy kontrakt odświeżania [I].
- Ustępuje K1, bo kosztuje więcej (M), ostatni krok zależy od #20716, a kolizje na `CBF` i `AFV` są wysokie.

**Blast radius.**
- T1: stałe w companion `NEF` (`:2863-2865`, `:2895`) z czytelnikami `AFV:360` i `PostRequestHandler.kt:243`.
- T2: `AFV:326-366`, `Reviewer.kt:236-240`, `CBF:217-225`, `NEF:338-345`, `CardBrowser.kt:660-672` i 11 subskrybentów.
- Niewiadoma zewnętrzna: czytelnicy extras wyniku [U].

**Szkic inkrementalnej ścieżki.**
1. Testy (krok-prerekwizyt).
2. Usunięcie pozostałości bez zmiany zachowania:
   - implementacja `Subscriber` i `opExecuted` w `CBF`;
   - pusta `onEditedNoteChanged` z wywołaniem w `AFV:332`;
   - zawsze prawdziwy guard `NEF:1415`.
3. Handler fragmentu przy dodaniu. To zmiana zachowania feedbacku przeglądarki (`COUNT_ONLY`), którą trzeba sprawdzić testem pod kątem duplikatu z activity result.
4. Naprawa gubionego `reloadRequired` po edycji IO albo jawne oparcie tej ścieżki na op-changes strony IO.
5. Migracja konsumenta `CBF` (wynik dodania) na op-changes, przy wciąż wysyłanych kodach wyniku.
6. Wycofanie `EXTRA_NOTE_CHANGED` i czytania activity result w `AFV`, gdy wyjaśni się kwestia czytelników zewnętrznych i gdy wejdzie #20716.

**Pierwszy krok-prerekwizyt.** Test Robolectric z testowym `ChangeManager.Subscriber`, który sprawdza, że dodanie i edycja z edytora powiadamiają z `handler === fragment`. Dla dodania oczekiwany wynik dziś to czerwony [I]. Do tego asercje kodu wyniku i extras po zapisie przez `ActivityScenario.launchActivityForResult`, według wzorca `T/NoteEditorTest.kt:306-317`, w tym przypadek edycji IO z `RESULT_UPDATED_IO_NOTE`.

### 3.3 Miejsce 3: K6 zawężony, wąski kontrakt hosta dla kontrolera multimediów i przecięcie krawędzi stałych

**Obecny → docelowy kształt.**
- **Dziś**:
  - kontroler zna konkretny `NoteEditorFragment` i woła 6 jego członków;
  - `NavigationDrawerActivity → NEF` przez stałe w companion;
  - `NEF → CardTemplateEditor` przez companion `getIntent`.
- **Docelowo**:
  - kontroler zależy od wąskiego kontraktu hosta (6 członków), który może zaimplementować także nowy edytor;
  - stałe wejścia edytora i `NoteEditorCaller` żyją poza companion `NEF`, z niezmienionymi wartościami;
  - edytor szablonów jest uruchamiany przez Destination.

**Dlaczego to miejsce.**
- Spośród K1–K7 to jedyny kandydat, dla którego upstream jawnie deklaruje, że wynik ma przetrwać wymianę edytora: #20915 („NoteEditor will be migrated in future”) i #1377 (podkomponenty mają przetrwać). Trwałość K3 to tylko mój wniosek [I].
- Koszt to S na krawędź, a zmiany są widoczne tylko w kompilacji.
- Wysokie co-change kontrolera z `NEF` (0,67) sugeruje, że szew ograniczy wspólne zmiany [I].
- Pozycja jest **wyraźnie słabsza od 1–2**:
  - nie ma dowodu defektu wynikającego z cykli;
  - wartość zależy od tego, czy nowy edytor użyje kontrolera, czego nikt nie potwierdził [U];
  - trzy otwarte PR (#23078, #22885, #23226) dotykają kontrolera i `NEF`, więc realizacja ma sens dopiero po ich wejściu.
- Pozostali kandydaci wypadają słabiej z powodów z 3.4, w szczególności K5, którego tanie kroki są tu wchłonięte jako krok 1.

**Blast radius.**
- `NoteEditorMultimediaController` (konstruktor i 6 członków `NEF`).
- Użytkownicy stałych: `NavigationDrawerActivity.kt:41`, `:539`, `IntentHandler2.kt:29`, `A/noteeditor/NoteEditorDestination.kt`, `AFV:360`, `PostRequestHandler.kt:243` oraz testy `AddNoteWidgetTest:45`, `AbstractFlashcardViewerTest:250`.
- Wartości int są zamrożonym formatem (2.K5), więc przeniesienie nie może ich zmienić.

**Szkic inkrementalnej ścieżki.**
1. Test przypinający wartości `NoteEditorCaller` (krok-prerekwizyt).
2. Przeniesienie `NoteEditorCaller` i `EXTRA_CALLER` z companion `NEF` (tylko kompilacja; usuwa krawędź `NavigationDrawerActivity → NEF` [I]).
3. Skrót launchera (`NavigationDrawerActivity.kt:536-539`) przez Destination z identycznymi extras.
4. Wydzielenie kontraktu hosta dla kontrolera; `NEF` go implementuje.
5. Opcjonalnie to samo dla `FieldState`.
6. Opcjonalnie strażnik cykli w CI. To nowe narzędzie, więc wymaga osobnej decyzji.

**Pierwszy krok-prerekwizyt.**
- Zwykły test JVM, który przypina każdą wartość `NoteEditorCaller` do jej inta. Chroni skróty OS, widżety i extras z zewnątrz; harness nie jest potrzebny. Nie zmienia zachowania `fromValue` (decyzja nośna z #17435).
- Potwierdzenie, że `NoteEditorMultimediaControllerTest` przechodzi przed zmianą i po niej.

### 3.4 Rozważone i odrzucone

| Kandydat | Dlaczego odrzucony |
|---|---|
| **K2** Równoległe ścieżki zapisu | **Przeprojektowanie pojęć biznesowych, stop.** Naprawa wymaga decyzji, co znaczy zapis notatki dla aplikacji zewnętrznych, JS API kart i UI: walidacja, powiadamianie, synchroniczny ContentProvider. Część różnic jest świadoma (#20907). Temat na osobną analizę. Brak powiadomienia w JS API (#17795) to luka zachowania (tor bugfix), nie refaktor struktury |
| **K4** God-fragment bez warstwy stanu | Ekran jest przeznaczony do wymiany (#21353, #1377), a maintainerzy jawnie wolą nie inwestować w legacy (#23030, #23074). Koszt L, najwyższa kolizyjność (122 commity w 12 miesięcy i 3 otwarte PR). Lokalne fragmenty (`withCol` w `saveNote`) wchodzą do kroku 3 K1 |
| **K5** `NoteEditorCaller` jako przełącznik | Części nośne (jawne inty, rzucanie na nieznaną wartość) są świadome (#17435) i mają zostać. Część przypadkowa (12 rozproszonych odczytów) żyje w klasie „planned to be deleted” i w ekranie do wymiany. Tanie kroki (test przypinający, przeniesienie enum) są wchłonięte przez K6 |
| **K7** Obejście fasady w IO | Jednolinijkowa zmiana o identycznym zachowaniu i znikomej wartości, bo bezpośredni `backend.*` jest w aplikacji powszechny. To drobna zmiana przy okazji, nie pozycja w rankingu. Podmiana talii pozostaje nośna (#17409) |

## Weryfikacja twierdzeń (ast-grep)

**Zakres.** Strukturalne twierdzenia, na których stoi ranking:
- liczności call site'ów i wejść;
- „nadpisuje X, ale nie Y”, „implementuje, ale się nie subskrybuje”;
- pary lustrzane: `undoableOp` z handlerem i bez, odwołania `NEF ↔ X` w obie strony;
- liczby członków, wartości i miejsc;
- anchory w sekcjach 0–2, 3, Architecture Insights, Historical Context i Metodologii.

Weryfikowano kod na `72bb646394` (kod produktu = `694a1ffaef`).

**Metoda.**
- `ast-grep 0.51.3`: `ast-grep run --lang kotlin -p '<wzorzec>'` albo `ast-grep scan --inline-rules` z regułami `kind`/`regex`/`inside`/`has`, wyjście `--json`.
- Zakres ścieżek: `src/main` modułów `AnkiDroid`, `anki-common`, `libanki`, `common`, `widgets`, `feature`, `note-editor`, `api`, `compat`; dla testów `AnkiDroid/src/test` i `common/src/testFixtures`.
- Każde zero z ast-grep sprawdzono `grep -rn --include='*.kt'` (tabela zer niżej).
- Skrypt `verify.py` i `results.json` są w scratchpadzie sesji, więc są nietrwałe. Wzorce podano w tabeli, więc da się je odtworzyć.
- ast-grep dopasowuje składnię, nie typy, więc homonimy klasyfikowano ręcznie.

**Werdykty**: **P** = potwierdzone, **D** = doprecyzowane (liczba, linia lub zakres poprawione albo uzupełnione), **O** = obalone. Korekty liczb i linii poza sekcją 3 naniesiono w tekście w formacie „X (raport: Y)”.

| # | Twierdzenie | Werdykt | Dowód (plik:linia) | Metoda (wzorzec / reguła) |
|---|---|---|---|---|
| W-01 | `launchSaveNote()` ma 2 wyzwalacze (Ctrl+Enter, menu) | P | `NEF:1049`, `:1600` | `launchSaveNote()` |
| W-02 | `saveNoteWithProgress()` ma 2 call site'y (dialog clozy, gałąź dodawania) | P | `NEF:510`, `:1369` | `saveNoteWithProgress()` |
| W-03 | Jedynym zewnętrznym wywołującym `saveNote()` fragmentu jest `CardBrowser` | P | `CardBrowser.kt:404`; `InstantEditorViewModel.kt:135`, `:145` to homonim (własna `saveNote`, `:152`) | `$F?.saveNote()`, `$F.saveNote()` (0 → grep `\bsaveNote\(`) |
| W-04 | `RunOnlyOnce` ma jednego użytkownika | P | `NEF:241` (definicja `utils/OnlyOnce.kt:53`) | `RunOnlyOnce($$$)` + grep |
| W-05 | `OnlyOnce.preventSimultaneousExecutions` ma jednego użytkownika produkcyjnego | P | `AFV:857` (import `:155`); poza tym tylko `T/utils/OnlyOnceTest.kt:59`, `:76` | `preventSimultaneousExecutions($$$)`; wariant `$X.preventSimultaneousExecutions($$$)` = 0 (wywołanie bez odbiorcy) → grep |
| W-06 | `saveNoteJob` to ręczny guard tylko w `NEF` | P | `NEF:242`, `:1326`, `:1330` | reguła `simple_identifier ^saveNoteJob$` |
| W-07 | Gałąź dodawania w `saveNote()` oddaje pracę do `addNoteJob.launch` | P | `NEF:1361`, wewnątrz `fun saveNote` | `addNoteJob.launch { $$$ }` + `inside: function_declaration ^saveNote$` |
| W-08 | Dialog clozy zapisuje przez gołe `lifecycleScope.launch` | P | `NEF:509-510`; pozostałe `lifecycleScope.launch` w `NEF` to wklejanie (`:454`, `:1940`) | `lifecycleScope.launch { $$$ }`; `saveNoteWithProgress()` + `inside` tego wzorca |
| W-09 | `RunOnlyOnce.launch` to zwykłe `scope.launch` | P | `OnlyOnce.kt:63` | `scope.launch(block = $B)` |
| W-10 | `displayErrorSavingNote` jest wołany wewnątrz `addNoteJob` | P | `NEF:1365` | `displayErrorSavingNote()` + `inside: addNoteJob.launch { $$$ }` |
| W-11 | `CardBrowser` nie przekazuje klawiszy edytorowi, `NoteEditorActivity` przekazuje | P | brak `dispatchKeyEvent` w `CardBrowser.kt`; `onKeyUp` `:575`; `NoteEditorActivity.kt:406` | reguła `function_declaration ^dispatchKeyEvent$` (0 → grep 0); `$F.dispatchKeyEvent($E)` |
| W-12 | Fragment jest osadzany w 2 miejscach | P | `CardBrowser.kt:417`, `NoteEditorActivity.kt:158` | `NoteEditorFragment.newInstance($$$)` |
| W-13 | Panel przeglądarki ładuje tylko `EditSelection` | D | Wszystkie 3 konstrukcje `NoteEditorCommand.LoadInPane(...)` (`CardBrowserViewModel.kt:771`, `:817`, `:1731`) dostają wynik `editNoteDestination`, który zwraca wyłącznie `EditSelection` (`:400-411`). Pole `LoadInPane.destination` (`:194-196`) i parametr `loadNoteEditorFragment` (`CardBrowser.kt:415`) mają jednak ogólny typ `NoteEditorDestination`, więc założenie trzyma konwencja, nie typ | `NoteEditorCommand.LoadInPane($$$)`, `NoteEditorDestination.EditSelection($$$)`, reguła `function_declaration ^loadNoteEditorFragment$` |
| W-14 | `NEF` rejestruje się jako `MenuProvider` hosta | P | `NEF:617` (`(requireActivity() as MenuHost).addMenuProvider(`) | `$A.addMenuProvider($$$)` dał fałszywe trafienie (`NEF:611`, `addCallback`); `requireActivity().addMenuProvider($$$)` = 0 (rzutowanie) → grep |
| W-15 | 34 bezpośrednie wywołania `saveNote()` w 4 plikach testów JVM | P | `NoteEditorTest` 22 (18 z odbiorcą + 4 bez: `:981`, `:1003`, `:1029`, `:1037`), `NoteEditorDeckSelectionTest` 7, `CardBrowserUserActionFeedbackTest` 3, `CardBrowserTest` 2 | `$F.saveNote()` (30), `saveNote()` (4) w `AnkiDroid/src/test` |
| W-16 | `launchSaveNote` owija zapis w `launchCatchingTask`; dialog przeglądarki ma własny | P | `NEF:1330` (1 z 7 `launchCatchingTask` w `NEF`); `CardBrowser.kt:403` | `launchCatchingTask { $$$ }` |
| W-17 | `allowSaveAction` | P | `NEF:1555` | reguła `function_declaration ^allowSaveAction$` |
| W-18 | `EXTRA_NOTE_CHANGED` jest ustawiany, nikt go nie czyta | P | `NEF:1782` (put), `:2863` (definicja); literał `"noteChanged"` także w `STATE_NOTE_CHANGED` (`:2865`) | reguła identyfikatora + grep z literałem |
| W-19 | `EXTRA_RELOAD_REQUIRED` czyta tylko legacy reviewer | P | odczyt `AFV:360`; `NEF:1779` (put), `:2864` (definicja) | reguła identyfikatora |
| W-20 | `onEditedNoteChanged` jest pusta, ma 1 wywołanie i 0 nadpisań | P | deklaracja `AFV:763`, wywołanie `AFV:332` | reguła `function_declaration ^onEditedNoteChanged$` (1) + grep `fun onEditedNoteChanged` (1) |
| W-21 | 12 klas implementuje `ChangeManager.Subscriber`, 11 się subskrybuje; `CBF` nie | P | 12 `delegation_specifier` (m.in. `CBF:183`); 11 `ChangeManager.subscribe(this)` (lista z NSF T2.3, bez `CBF`) | reguła `delegation_specifier` z regex `ChangeManager\.Subscriber`; `ChangeManager.subscribe($$$)`; grep `subscribe(` w `CBF` = 0 |
| W-22 | Jedynym wywołującym `opExecuted` jest `ChangeManager` | P | `anki-common/.../ChangeManager.kt:155` (`ref.opExecuted(...)`); poza tym 12 nadpisań i deklaracja interfejsu `:51` | `$X.opExecuted($$$)`; wariant bez odbiorcy = 0 → grep (same deklaracje) |
| W-23 | W `NEF` są 3 `undoableOp`: dodanie bez handlera, `setDeck` i aktualizacja z fragmentem | P | `NEF:1314`; `:1379`, `:1417` | `undoableOp { $$$ }`, `undoableOp($H) { $$$ }` |
| W-24 | `handler is NoteEditorFragment` rozróżnia tylko `CardBrowser` | P | `CardBrowser.kt:667` | `$H is NoteEditorFragment` + grep |
| W-25 | Edycja IO zamyka przez `closeNoteEditor(RESULT_UPDATED_IO_NOTE, null)`, a ścieżka `intent == null` woła `setResult` bez extras | P | `NEF:428`; `setResult(result, intent)` `:1793`, `setResult(result)` `:1795` | `closeNoteEditor(RESULT_UPDATED_IO_NOTE, null)`, `setResult($$$)` |
| W-26 | Definicja `RESULT_UPDATED_IO_NOTE` | D | `NEF:2896 (raport: 2895)`; użycia `NEF:428`, `PostRequestHandler.kt:243` | reguła identyfikatora + grep |
| W-27 | Callback edycji w legacy reviewerze sprawdza `RESULT_OK` i `RESULT_CANCELED` | P | `AFV:330`, `:333`; `DeckPicker.RESULT_MEDIA_EJECTED` (`:352`) to wspólny `FlashCardViewerResultCallback`, poza gałęziami edycji | `result.resultCode == $X` |
| W-28 | Zakładka Browse: referencja `::CardBrowserFragment`; konstruktor wołany tylko w `CardBrowser` | P | `HomeScreenNavigation.kt:183`; `CardBrowser.kt:251` | `::CardBrowserFragment`, `CardBrowserFragment()` + grep |
| W-29 | `DeckPicker.opExecuted` nie przekazuje zmian do przeglądarki | P | `DeckPicker.kt:2634-2645`: 0 identyfikatorów `browser` | reguła `simple_identifier (?i)browser` + `inside: fun opExecuted` (0 → grep 0) |
| W-30 | `CBF.onStart` odświeża wiersze | P | `CBF:1067` (w `onStart`, `:1064`) | `cardsAdapter.refreshRows()` + `inside: fun onStart` |
| W-31 | `onNoteSaved` jest wołany tylko po dodaniu | P | `NEF:1306`, wewnątrz `onNoteAdded` | `$D?.onNoteSaved()` + `inside: fun onNoteAdded` |
| W-32 | `FLAG_ACTIVITY_FORWARD_RESULT` jest tylko w `StudyOptionsActivity`, nie w `IntentHandler2` | P | `StudyOptionsActivity.kt:87` | reguła identyfikatora + grep `FORWARD_RESULT` |
| W-33 | Testy wskazane jako osłony K3 | P | `T/browser/CardBrowserCollectionChangedTest.kt:37`, `:44` (`Origin.NOTE_EDITOR`); `T/NoteEditorTest.kt:315` (`RESULT_CANCELED`, w zakresie `:306-317`) | `Origin.NOTE_EDITOR`, `RESULT_CANCELED` |
| W-34 | `getColUnsafe` w `NEF`: 24 wystąpienia, z czego 2 w definicji; 22 użycia, 5 w `saveNote` | P | definicja `:251-252`; użycia `:377`, `:380`, `:399`, `:402`, `:600`, `:698`, `:1228`, `:1267`, `:1270`, `:1352`, `:1382`, `:1384`, `:1399`, `:1409`, `:2203`, `:2250`, `:2614`, `:2615`, `:2636`, `:2672`, `:2713`, `:2720` | reguła `simple_identifier ^getColUnsafe$` |
| W-35 | 38 klasowych `var`, w tym 11 referencji do widoków | D | 38 potwierdzone (`:235`–`:2804`); widoków 12 (raport: 11): `:259`, `:261`, `:262`, `:264`, `:266-272`, `:309` (`Toolbar : FrameLayout`, `noteeditor/Toolbar.kt:69`), plus lista `editFields` (`:305`) | reguła `property_declaration` + `has binding_pattern_kind ^var$` + `inside class_body` klasy `NoteEditorFragment` (`stopBy: neighbor`) |
| W-36 | 10 zmiennych zapisywanych ręcznie w `addInstanceStateToBundle` | P | 11 wywołań `put*` (`:632-649`), z czego `customViewIds` (`:642`) to `val`; osobno `fieldState` (`:643`) i kontroler (`:644`) | `$B.$M($K, $V)` + `inside: fun addInstanceStateToBundle` |
| W-37 | `NoteEditorCaller` ma 12 wartości | D | wpisy `NEF:2877-2888 (raport: 2875-2888)` | reguła `enum_entry` + `inside enum_class_body` klasy `NoteEditorCaller` |
| W-38 | `fromValue` używa `.first {}` | P | `NEF:2892` | `NoteEditorCaller.entries.first { $$$ }` |
| W-39 | Odczyty `caller`: 12 decyzji + 1 log; zapisy `:304`, `:550`, `:563`, `:567`, `:848` | P | 18 wystąpień identyfikatora: deklaracja `:304`; zapisy `:550`, `:563`, `:567`, `:848`; zapis stanu `:632`; log `:658`; 11 decyzji `:564`, `:683`, `:795`, `:837`, `:870`, `:920`, `:1280`, `:1283`, `:1286`, `:1318`, `:1415`. Dwunasta decyzja czyta int z argumentów (`:1254`, `NoteEditorCaller.EDIT.value`) | reguła `simple_identifier ^caller$`; `caller = $X`; `NoteEditorCaller.$C.value` |
| W-40 | `STUDYOPTIONS` nie jest produkowany | P | tylko `NEF:700` (`when`) i `:2879` (definicja) | reguła identyfikatora + grep |
| W-41 | Destination produkuje 8 callerów; nie produkuje `NO_CALLER`, `STUDYOPTIONS`, `NOTEEDITOR_INTENT_ADD` ani `ADD_IMAGE` | P | `A/noteeditor/NoteEditorDestination.kt:21`, `:28`, `:33`, `:38`, `:43`, `:48`, `:55`, `:65` | `NoteEditorCaller.$C.value`; grep 4 nazw w obu plikach Destination = 0 |
| W-42 | Inty callera przekraczają granice trwałości i IPC | P | `IntentHandler2.kt:29` (`ADD_IMAGE`), `:39` (`PassArguments.from`); `IntentHandler.kt:326`; `NavigationDrawerActivity.kt:539`; `NEF:2913` (`addNoteArgs`); `widgets/.../AddNoteWidget.kt:40` | `$I.putExtra(NoteEditorFragment.EXTRA_CALLER, $V)`, `NoteEditorDestination.PassArguments.from($$$)`; `NoteEditorDestination.AddNoteWithSplash($$$)` = 0, bo to `data object` bez wywołania → grep |
| W-43 | Testy z 3.3 używają wartości callera | P | `AddNoteWidgetTest.kt:45`, `AbstractFlashcardViewerTest.kt:250` | `NoteEditorCaller.$C.value` |
| W-44 | Kontroler multimediów przyjmuje `NoteEditorFragment` i używa 6 jego członków specyficznych | P | typ `:48` (import `:17`). Członki: `getCurrentMultimediaEditableNote` `:58`, `:85`, `:207`; `multimediaViewModel` `:83`; `insertStringInField` `:255`, `:304`; `editFieldAt` `:297`; `markMultimediaChanged` `:306`; `showLargeMediaFileWarning` `:308`. Ogólne API: `launchCatchingTask` ×3, `requireContext` ×6, `requireArguments` ×1, `showSnackbar` ×3, `withProgress` ×1 | `fragment.$M($$$)`; reguła `navigation_expression ^fragment\.` |
| W-45 | `NEF` odwołuje się do kontrolera w 8 miejscach | D | 10 (raport: 8): konstruktor `:364` + 9 wywołań `:353`, `:357`, `:457`, `:558`, `:644`, `:870`, `:1337`, `:1943`, `:1988` | reguła `navigation_expression ^multimediaController\.`; identyfikator `NoteEditorMultimediaController` |
| W-46 | `NavigationDrawerActivity → NEF` to tylko stałe | P | `:41` (import), `:539` | reguła identyfikatorów `NoteEditorFragment` / `NoteEditorCaller` |
| W-47 | `NEF → CardTemplateEditor` to tylko companion `getIntent`; brak odwołania zwrotnego | P | `NEF:1842`; w `CardTemplateEditor.kt` 0 | reguła identyfikatora (0 → grep 0) |
| W-48 | Cykl `NEF ↔ NoteEditorActivity` (`NEF:321-325`, `:1526-1527`, `:2318`) | D | Odwołania do klasy tylko w helperach `NEF:322` (`inNoteEditorActivity`) i `:325` (`noteEditorActivity`); `:1526-1527` i `:2318` używają helperów. W drugą stronę `NoteEditorActivity.kt:60`, `:152`, `:158`, `:166`, `:171` | reguła identyfikatora; `$X as? NoteEditorActivity` |
| W-49 | Cykl `NEF ↔ FieldState` (`FieldState:22`) | D | `FieldState.kt:10` (import), `:22`, `:160` (raport: `:22`); `NEF:141-143` (import), `:308` | reguła identyfikatora |
| W-50 | IO ustawia talię przez fasadę, a resetuje przez backend | P | `ImageOcclusionViewModel.kt:102` (`decks.select(it)`), `:142` (`backend.setCurrentDeck(...)`) | `decks.select($$$)`, `backend.setCurrentDeck($$$)` |
| W-51 | `Decks.setCurrent` = `col.backend.setCurrentDeck`; `select` → `setCurrent`; aplikacja nie woła `setCurrent` | P | `Decks.kt:542`, `:571`; `$X.setCurrent($$$)` w kodzie aplikacji 0 (`Notetypes.kt:245` to inny `setCurrent`, w libanki) | `$X.backend.setCurrentDeck($$$)`, `$X.setCurrent($$$)` (0 → grep 0), `setCurrent($$$)` |
| W-52 | Bezpośredni `backend.*` w `AnkiDroid/src/main`: 19 wywołań (sub-agent wykonalności), 34 odwołania w 24 plikach (sub-agent historii) | D | 21 (raport: 19) wywołań w 12 plikach: 19 bez odbiorcy w 10 plikach (m.in. `Sync.kt` ×5, `SyncMediaWorker.kt` ×3, `BackupLimitsPresenter.kt` ×3) + `GradeNowDialog.kt:76` i `CardContentProvider.kt:413`. „34 w 24” nieodtworzone: identyfikator `backend` występuje 47× w 23 plikach | `backend.$M($$$)`, `$X.backend.$M($$$)`, reguła `simple_identifier ^backend$` |
| W-53 | 13 call site'ów zapisu `Collection` (5 `addNote`, 7 `updateNote`, 1 `updateNotes`) i 13 homonimów UI | P | `addNote`: `NEF:1315`, `InstantEditorViewModel.kt:158`, `DeveloperOptionsFragment.kt:243`, `CardContentProvider.kt:935`, `:984`. `updateNote`: `AFV:2749`, `AnkiDroidJsAPI.kt:453`, `:476`, `NEF:1418`, `CardContentProvider.kt:598`, `NoteService.kt:172`, `ReviewerViewModel.kt:683`. `updateNotes`: `CardBrowserViewModel.kt:1395`. Homonimy: `DeckPicker` ×4, `DeckPickerFloatingActionMenu` ×5, `Reviewer` ×2, `CardBrowserFragment` ×2 | reguła `call_expression` z regex `^(\w+\.)?(addNote\|updateNote\|updateNotes)\(` |
| W-54 | `undoableOp` obejmuje 9 z 12 ścieżek zapisu | **O** | 8 (raport: 9) z 12 ścieżek. Na poziomie call site'ów 7 z 13 leży wewnątrz `undoableOp`: z handlerem `NEF:1418`, `CardBrowserViewModel.kt:1395`, `NoteService.kt:172`; bez handlera `AFV:2749`, `NEF:1315`, `InstantEditorViewModel.kt:158`, `ReviewerViewModel.kt:683`. Poza: `CardContentProvider` ×3, `AnkiDroidJsAPI` ×2, `DeveloperOptionsFragment.kt:243`. Ścieżka IO używa `undoableOp { OpChanges.parseFrom(data) }` (`PostRequestHandler.kt:229`, `:239`) tylko do powiadomienia | reguła z W-53 + `inside: undoableOp($$$) { $$$ }` / `inside: undoableOp { $$$ }` (`stopBy: end`) |
| W-55 | `checkNoteFieldsResponse` w 2 ścieżkach | P | `NEF:1362`, `InstantEditorViewModel.kt:139` | `checkNoteFieldsResponse($$$)` |
| W-56 | `skipUndoEntry` występuje tylko w definicjach libanki | P | `libanki/.../Collection.kt:634-668` (8 wystąpień); poza tym 0 | reguła identyfikatora + grep |
| W-57 | `CardContentProvider` i `AnkiDroidJsAPI` bez `undoableOp`; provider powiadamia przez `publishAllValuesChanged` | P | 0 / 0; `ChangeManager.publishAllValuesChanged()` `CardContentProvider.kt:1545`; `notifyAllValuesChanged()` `:809`, `:841`, `:886`, `:1151` | reguła `simple_identifier ^undoableOp$` (0 → grep 0); wzorce wywołań |
| W-58 | JS API: `getColUnsafe.updateNote` `:453`, `updateNote` w `withCol` `:476` | P | `AnkiDroidJsAPI.kt:453`, `:476` | `getColUnsafe.updateNote($$$)`; `updateNote($$$)` + `inside: withCol { $$$ }` |
| W-59 | `lint-rules` ma 30 reguł | P | 30 `Issue.create(...)` w 30 plikach `lint-rules/src/main/.../rules/` (30 klas detektorów) | `Issue.create($$$)`; reguła `class_declaration` z `Detector()` |
| W-60 | Kotwice harnessu | P | `throwOnShowError = true` `T/RobolectricTest.kt:152`; precedens `= false` `T/StudyOptionsCorruptionRecoveryRegressionTest.kt:85` (i `:104`); `setColForTests` `CM:542`; `setTestDispatcher` `CM:586`; `getColUnsafe` `CM:477` | `throwOnShowError = $V`; reguła `function_declaration` |
| W-61 | `FailOnUnhandledExceptionRule` podmienia handler (`:41-44`) | D | instalacja `:42-45 (raport: 41-44)`, przywrócenie `:54` | `Thread.setDefaultUncaughtExceptionHandler { $$$ }` (wariant z nawiasami łapie tylko `:54`) |
| W-62 | Harness wyścigów w `NoteEditorRepeatedSaveTest` (`:51-59`) | P | `CollectionManager.setTestDispatcher` `:53`, `:57`; użycie `withCollectionOnBackgroundThread` `:40` | `CollectionManager.setTestDispatcher($$$)`, `withCollectionOnBackgroundThread { $$$ }` |

**Bilans**: 62 twierdzenia, z czego 52 × P, 9 × D (W-13, W-26, W-35, W-37, W-45, W-48, W-49, W-52, W-61) i 1 × O (W-54).

**Zera z ast-grep potwierdzone grepem**

| Zero ast-grep | Kontrola grep | Wynik grep | Wniosek |
|---|---|---|---|
| `$F.saveNote()` w kodzie produkcyjnym | `grep -rnE '\bsaveNote\('` | `CardBrowser.kt:404` (`?.`), `NEF:1330`, `:1336`, homonim `InstantEditorViewModel` | realny brak |
| `$X.preventSimultaneousExecutions(...)` | `grep preventSimultaneousExecutions` | `AFV:857` bez odbiorcy (import `:155`) | **artefakt wzorca** (wywołanie bez odbiorcy) |
| `dispatchKeyEvent` w `CardBrowser.kt` | `grep dispatchKeyEvent` | 0 | realny brak |
| `opExecuted(...)` bez odbiorcy | `grep 'opExecuted('` | tylko deklaracje i `ChangeManager.kt:155` | realny brak |
| `browser` w `DeckPicker.opExecuted` | `sed -n 2634,2646p … \| grep -i browser` | 0 | realny brak |
| `NoteEditorDestination.AddNoteWithSplash(...)` | `grep AddNoteWithSplash` | 3 trafienia bez nawiasów (`data object`), m.in. `AddNoteWidget.kt:40` | **artefakt wzorca** |
| `NoteEditorFragment` w `CardTemplateEditor.kt` | `grep NoteEditorFragment` | 0 | realny brak |
| `$X.setCurrent(...)` w kodzie aplikacji | `grep -E '\.setCurrent\('` | 0 | realny brak |
| `undoableOp` w `CardContentProvider.kt` i `AnkiDroidJsAPI.kt` | `grep undoableOp` | 0 | realny brak |
| `subscribe(` w `CardBrowserFragment.kt` | `grep 'subscribe('` | 0 | realny brak, podstawa TD-15 |
| `requireActivity().addMenuProvider(...)` | `grep addMenuProvider` | `NEF:617` (`as MenuHost`) | **artefakt wzorca**. Osobno: wzorzec `$A.addMenuProvider($$$)` dał fałszywe trafienie `NEF:611` (`addCallback`), więc trafienia ast-grep też warto sprawdzać |
| nadpisania `onEditedNoteChanged` | `grep 'fun onEditedNoteChanged'` | 1 (deklaracja `AFV:763`) | realny brak |
| `FORWARD_RESULT` w `IntentHandler2.kt` | `grep FORWARD_RESULT` | tylko `StudyOptionsActivity.kt:87` | realny brak |
| czytelnicy `EXTRA_NOTE_CHANGED` / `"noteChanged"` | `grep -E` | tylko `NEF:1782`, `:2863`, `:2865` | realny brak |
| `NO_CALLER` / `STUDYOPTIONS` / `NOTEEDITOR_INTENT_ADD` / `ADD_IMAGE` w plikach Destination | `grep -E` | 0 | realny brak |
| `skipUndoEntry` poza libanki | `grep skipUndoEntry` | tylko `Collection.kt:634-668` | realny brak |

**Wpływ na ranking.** Żaden wynik nie podważa pozycji K1, K3 ani K6.
- **K1**: wszystkie twierdzenia potwierdzone. W-13 doprecyzowuje P-11: założenie „panel zawsze edytuje” trzymają trzy producenty `LoadInPane`, a nie typ.
- **K3**: wszystkie twierdzenia potwierdzone. W sekcji 3.2 (blast radius) zostaje anchor `:2895`, poprawnie `:2896` (W-26). Sekcja 3 nie była zmieniana zgodnie z poleceniem; korekta do naniesienia na etapie planowania.
- **K6**: W-45 pokazuje większe sprzężenie w kierunku `NEF → kontroler` (10 zamiast 8). Kontrakt hosta proponowany w 3.3 dotyczy kierunku przeciwnego (6 członków, W-44), który się potwierdził. W-49 dodaje drugie odwołanie `FieldState → NEF` (`:160`), co nieznacznie poszerza krok 5 ścieżki K6.
- **Odrzuceni**: W-54 (8 zamiast 9 z 12) nie zmienia odrzucenia K2, bo powodem jest semantyka per kanał. W-52 (21 wywołań w 12 plikach) wspiera tezę, że bezpośredni `backend.*` jest powszechny (K7). W-35 nie wpływa na K4.

**Poza zakresem tej weryfikacji** (nie są twierdzeniami o kształcie AST albo nie da się ich sprawdzić ast-grep):
- przybliżone zakresy ról w inwentarzu K4;
- liczby z co-change i jdeps (out-degree, SCC);
- konfiguracja CI (YAML);
- historia gita i `gh`;
- treść KDoc (`CM:466-476`);
- anchor `T/dialogs/EmptyCardsViewModelTest.kt:20-26`.

## Code References

- `NEF:241`, `:1325-1331`, `:1336-1426`, `:1361-1370`: guardy i gałąź dodawania (K1)
- `NEF:505-515`: dialog clozy z `lifecycleScope.launch` (K1)
- `A/CardBrowser.kt:393-413`, `:575-596`: dialog split view, brak przekazania Ctrl+Enter (K1)
- `A/utils/OnlyOnce.kt:53-64`, `AFV:857`: `RunOnlyOnce`, `OnlyOnce` (K1)
- `NEF:419-431`, `:1771-1806`: edycja IO i `closeNoteEditor` z `intent = null` (K3)
- `AFV:326-366`, `:763`: callback wyniku w legacy reviewerze, pusty hook (K3)
- `CBF:183`, `:1064-1068`, `:1432-1446`; `A/HomeScreenNavigation.kt:183`; `A/DeckPicker.kt:2634-2645`: odświeżanie przeglądarki (K3)
- `NEF:251-252`, `:2203`, `:2672`: `getColUnsafe` (K4)
- `NEF:2874-2896 (raport: 2875-2895)`: `NoteEditorCaller`, `RESULT_UPDATED_IO_NOTE` (K5)
- `A/NavigationDrawerActivity.kt:536-539`, `A/IntentHandler2.kt:25-42`: utrwalone i zewnętrzne wejścia callera (K5, K6)
- `A/noteeditor/NoteEditorMultimediaController.kt:48`, `:58-308`: referencja zwrotna do `NEF` (K6)
- `A/pages/viewmodel/ImageOcclusionViewModel.kt:99-144`; `libanki/.../Decks.kt:540-573`: podmiana talii IO (K7)
- `CM:466-484`: KDoc `getColUnsafe`
- `.github/workflows/tests_unit.yml:24-34`, `:197-233`; `.codecov.yml`: osłony CI

## Architecture Insights

- **[E]/[I] Kierunek upstreamu.** `NEF` jest zamrożony jako legacy, a inwestycje idą w nowy edytor (#21353), Destination (#21641), moduł `:note-editor` (#22530) i moduły funkcji (#20737). Refaktory z trwałą wartością leżą więc na granicach (kontrakt odświeżania, kontrakt hosta podkomponentów, stałe wejścia), a nie we wnętrzu fragmentu.
- **[E] Brak firmowego wzorca single-flight.** Są trzy mechanizmy i każdy ma jednego użytkownika (2.K1). Wybór w K1 nie musi się do żadnego wzorca dopasowywać [I].
- **[E] `undoableOp` to de facto wspólny wrapper zapisu (8 (raport: 9) z 12 ścieżek), ale tylko do powiadamiania.** Przy aktualizacjach wpis undo w backendzie jest zamawiany niezależnie od niego (`skipUndoEntry` zostaje `false`) [I]. Walidacja jest per ścieżka.
- **[I] Dwie osie protokołu.** Pierwsza: kto odświeża (`ChangeManager`). Druga: kto zamyka i z jakim wynikiem (kody wyniku). K3 rozdziela te osie; dziś extras mieszają obie.

## Historical Context (from prior changes)

Jedyna wcześniejsza zmiana to `context/changes/note-save-flow/` (NSF, 2026-11-29). Werdykty dla twierdzeń NSF, które ta praca sprawdzała ponownie:

| Twierdzenie NSF | Werdykt | Uzasadnienie |
|---|---|---|
| `getColUnsafe` występuje w `NEF` 24 razy (§4, §10 #13) | **częściowe** | 24 linie, ale 2 to definicja właściwości (`NEF:251-252`); miejsc użycia jest 22 |
| TD-6: `CardContentProvider` i `AnkiDroidJsAPI` są „bez `undoableOp`” | potwierdzone, z doprecyzowaniem | brak `undoableOp` oznacza brak powiadomienia op-changes; przy aktualizacjach wpis undo w backendzie i tak jest zamawiany (`skipUndoEntry` nigdzie nie jest przekazywany, więc zostaje `false`) [I], a dla `addNote` [U]; dla ContentProvider to świadome ograniczenie (#20907) |
| TD-15 / Open Q7: odświeżenie zakładki Browse w bottom nav jest nieznane | **rozstrzygnięte** | host to `HomeScreenNavigation.kt:183` (referencja `::CardBrowserFragment`, której grep po `CardBrowserFragment()` nie łapie); `DeckPicker.opExecuted` nie przekazuje zmian; działa fallback `CBF.onStart` → `refreshRows` (`:1064-1068`); czy wystarcza w każdym scenariuszu, nie wiadomo [U] |
| TD-9: guard `NEF:1415` to pozostałość po #15526 | potwierdzone | #15527 (`7e21b4d723`), potem #15615 scaliło callery edycji |
| §5: `EXTRA_NOTE_CHANGED` nikt nie czyta | potwierdzone | ostatniego czytelnika usunięto w #20882 (`29f420fca3`) |
| TD-1: crash przy wyjątku w dodawaniu | nadal **[I]** | potwierdzono brak granicy błędu i to, że błędy backendu na tej ścieżce zdarzały się (#17375); runtime niezweryfikowany |
| TD-7: handler `null` przy dodaniu | potwierdzone, z historią | #22675 dodał handler tylko dla `updateNote` i `setDeck`; pominięcia dodania nie uzasadniono |
| §1.4 / TD-8: legacy reviewer czyta wynik edytora | potwierdzone, z rozszerzeniem | nowy defekt: `RESULT_UPDATED_IO_NOTE` z `intent = null` gubi `reloadRequired` (`NEF:427-428`, `:1790-1795`, `AFV:330-362`) |
| §8: najkrótszy cykl to `NEF ↔ NoteEditorMultimediaController` | potwierdzone, niepełne | są jeszcze `NEF ↔ NoteEditorActivity` i `NEF ↔ FieldState`; długi cykl przechodzi przez `NEF` tylko krawędziami stałych lub companion |

Twierdzenia mapy repo użyte jako priory (`context/map/repo-map.md`): „23 pliki omijają libanki” zostało tylko odnotowane. Sub-agenci liczyli innymi metodami (2.K7) i nie rozstrzygano tego.

## Related Research

- `context/changes/note-save-flow/research.md`: analiza źródłowa (dowody wejściowe).
- `context/map/repo-map.md` i `context/map/evidence/1-4`: mapa projektu (priory: strefy ryzyka, graf, co-change).

## Open Questions

1. **[U]** Czy backend odrzuca `addNote` po usunięciu typu notatki? To szew z prawdziwym backendem dla testu K1; alternatywą jest mockk na `Collection`.
2. **[U]** Czy aplikacje zewnętrzne czytają extras wyniku edytora (`EXTRA_ID`, `EXTRA_NOTE_CHANGED`)? Wskazówka przeciw: brak `FLAG_ACTIVITY_FORWARD_RESULT` w `IntentHandler2` [I]. Blokuje krok 6 K3.
3. **[U]** Czy numeracja `NoteEditorCaller` jest kontraktem kompatybilności? Nikt tego nie napisał. Skróty i widżety trzymają inty poza aplikacją [E].
4. **[U]** Czy nowy edytor z #21353 użyje `NoteEditorMultimediaController`? Od tego zależy wartość K6.
5. **[U]** Harmonogram #20716 (nowy study screen domyślny). Blokuje ostatni krok K3.
6. **[U]** Dlaczego ContentProvider nie robi fields check? To wejście do osobnej analizy semantyki zapisu (K2).
7. **[I]** Czy handler przy dodaniu zdubluje feedback w przeglądarce (op-changes + activity result)? Do rozstrzygnięcia testem w kroku 3 K3.
8. **[U]** Lista required checks w branch protection i wariant testów uruchamiany przez `jacocoCiUnitTestReports`.
9. **[U]** Czy JS strony IO debounce'uje Save (wejście 5 w K1)?

## Metodologia i ograniczenia

- **Sub-agenci.** Trzech równoległych sub-agentów (`general-purpose`, read-only, model domyślny), każdy na wszystkich K1–K7:
  1. obecny kształt;
  2. historia i intencjonalność (git ≤ `694a1ffaef`, `gh --repo ankidroid/Anki-Android` tylko odczyt);
  3. wykonalność (CI, lint, harness, ścieżka).

  Wszyscy trzej zakończyli pracę.
- **Weryfikacja w głównym kontekście** (anchory decydujące o rankingu):
  - `NEF:236-245`, `:494-530`, `:1305-1430`, `:416-431`, `:1771-1806`, `:2872-2896`;
  - `OnlyOnce.kt:40-70`, `AFV:326-366`;
  - `HomeScreenNavigation.kt:178-186`, `CBF:1060-1070`, `DeckPicker.kt:2632-2646`;
  - `IntentHandler2.kt:25-42`, `NavigationDrawerActivity.kt:532-542`;
  - `Decks.kt:536-575`, `ImageOcclusionViewModel.kt:96-145`, `CM:464-484`;
  - `tests_unit.yml:24-34`, `:195-235`, `.codecov.yml`;
  - diff `626fb02e92`;
  - `gh`: #23074, #23030, #21353, #20716.
- **Korekta własnej odprawy.** Odprawa dla sub-agentów podawała błędnie „14 wartości” `NoteEditorCaller`. Poprawna liczba to 12 (`NEF:2877-2888 (raport: 2875-2888)`); sub-agent historii wykrył błąd, a kod go potwierdził.
- **Konflikt między sub-agentami.** Sub-agent wykonalności proponował uczynić `fromValue` totalnym, co odwraca świadomą decyzję z #17435 (ustalenie sub-agenta historii). Krok wyłączono ze ścieżki (2.K5, 3.3).
- **Granice pracy.** Nie uruchamiano buildów ani testów. Każde „dziś czerwony” to [I]. Kod nie był zmieniany.
- **Ograniczenia `gh`.** Wyszukiwanie wielowyrazowe zwracało puste zbiory, więc część powiązanych issues mogła umknąć. Związki otwartych issues z K1/K3 to [I].
- **Weryfikacja ast-grep (2026-11-29, `72bb646394`).** 62 twierdzenia strukturalne sprawdzono wzorcami i regułami ast-grep, a każde zero potwierdzono grepem (sekcja „Weryfikacja twierdzeń (ast-grep)”). Wynik: 52 × P, 9 × D, 1 × O. Korekty liczb i linii naniesiono poza sekcją 3 w formacie „X (raport: Y)”. Sekcji 3 i werdyktów intencjonalności nie zmieniano; jedyny błędny anchor w sekcji 3 (`:2895` w 3.2) opisano w sekcji weryfikacji.
- **Cytaty.** Cytaty z PR i issues ograniczono do krótkich fragmentów jako dowodu intencji. Atrybucję do osób w kilku miejscach zastąpiono rolą („maintainer”, „recenzja”), bo nie każdą zweryfikowano w głównym kontekście.
