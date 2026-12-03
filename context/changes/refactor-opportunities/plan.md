# K1: jedno strzeżone wejście zapisu w edytorze — plan implementacji

## Overview

Realizujemy pozycję 1 rankingu z `research.md` (sekcja 3.1): orkiestracja zapisu notatki w `NoteEditorFragment` (NEF) dostaje jedną ścieżkę `suspend` pod jednym guardem single-flight i z jedną granicą błędu. Wszystkie wejścia z interfejsu edytora (menu, Ctrl+Enter, dialog clozy, panel przeglądarki) przechodzą przez tę ścieżkę. Ochrona przed podwójnym dodaniem z #17375 zostaje.

Przy okazji zamykamy dwa defekty jako osobne, cofalne fazy bugfix, każdą z testem regresji (`AGENTS.md`):
- P-01: wyjątek backendu przy dodawaniu wymyka się obsłudze błędów;
- utratę edycji po nieudanym zapisie w trybie edycji, znalezioną podczas planowania.

Panel przeglądarki przestaje podmieniać lub przeładowywać edytor w trakcie trwającego zapisu.

## Current State Analysis

Stan na `72bb646394`. Kod produktu jest identyczny z `694a1ffaef`.

- **Pięć wejść zapisu, dwa guardy (jeden częściowy), trzy granice błędu, trzy zakresy korutyn** (`research.md` 2.K1):
  - **Menu i Ctrl+Enter.** `launchSaveNote()` (`NEF:1325-1331`) ignoruje drugie wyzwolenie, gdy `saveNoteJob` jest aktywny. Zapis biegnie w `launchCatchingTask` (`CoroutineHelpers.kt:259-273`), czyli w `runCatching` z dialogiem błędu.
  - **Gałąź dodawania.** W `saveNote()` (`NEF:1336`) kończy się zaraz po `addNoteJob.launch { … }` (`NEF:1361-1370`). `RunOnlyOnce.launch` to zwykłe `scope.launch` bez granicy błędu (`A/utils/OnlyOnce.kt:53-64`). Wynikają z tego dwa problemy:
    - `saveNoteJob` obejmuje tylko przygotowanie, nie samo dodanie (P-03);
    - wyjątek z `addNote` nie trafia do `runCatching` (P-01, crash [I]).
  - **Dialog braku clozy.** Przycisk „Save” (`NEF:505-515`) woła `saveNoteWithProgress()` (`NEF:1309`) przez gołe `lifecycleScope.launch`, bez guardu i bez granicy błędu (P-02).
  - **Panel przeglądarki.** Dialog „zapisać zmiany?” (`A/CardBrowser.kt:393-413`) woła `fragment?.saveNote()` bezpośrednio, z pominięciem `saveNoteJob` (P-11).
  - **Strona image occlusion.** Save na stronie IO (`A/pages/ImageOcclusion.kt:80-84` → `A/pages/PostRequestHandler.kt:227-245`) ma własną ścieżkę bez guardu po stronie Kotlina. To piąte wejście; plan go nie zmienia (patrz What We're NOT Doing).
- **Zakres korutyn.** `saveNoteJob` i `addNoteJob` biegną na `lifecycleScope` fragmentu (`Fragment.launchCatchingTask` używa `lifecycle.coroutineScope`). Przeniesienie dodania do `saveNote()` nie zmienia więc zakresu ani anulowania.
- **Utrata edycji po nieudanym zapisie (tryb edycji)** [E w kodzie, I w runtime]:
  - `editorNote` to ten sam obiekt co zbuforowana notatka `currentEditedCard` (`NEF:698`, `:1384`, `libanki/.../Card.kt:218-224`), a `Note.values()` zwraca tę samą listę co `fields` (`libanki/.../Note.kt:154`).
  - Pętla `updateField` (`NEF:1393`) i `setTagsFromStr` (`NEF:1409`) zmieniają `editorNote`, zanim ruszy `updateNote` (`NEF:1418`).
  - Gdy `updateNote` się nie uda, `hasUnsavedChanges()` (`NEF:1204`) zwraca `false`, a ponowny Save trafia w `!modified` (`NEF:1404`) i zamyka edytor bez zapisu.
- **Panel przeglądarki podmienia lub przeładowuje edytor w trakcie zapisu** [E w kodzie, I w runtime]. `onNoteEditorCommand` (`A/CardBrowser.kt:508-526`) ma trzy gałęzie dla `LoadInPane`:
  1. **Odświeżenie tego samego wiersza.** Gdy `!hasUnsavedChanges()`, woła `reloadNoteFromCollection()` (`NEF:1264-1271`). Ta metoda podmienia `currentEditedCard` na świeżą kartę, więc trwający `updateNote(currentEditedCard!!.note(…))` zapisze starą treść z bazy i edycja cicho przepada. Wyzwalacz: `LoadInPane` po każdym wyszukiwaniu (`CardBrowserViewModel.kt:1583`, `:1730-1731`), także po wyszukiwaniu wywołanym przez `setDeck` z tego samego zapisu. Pasuje to do otwartego #23219 [I].
  2. **Dialog** przy niezapisanych zmianach.
  3. **Podmiana fragmentu bez dialogu.** Wystarczy, że `updateField` już skopiował pola, bo wtedy `hasUnsavedChanges()` zwraca `false`. Wyjątek to edycja tagów: `isTagsEdited` resetuje się dopiero w `closeNoteEditorAfterSave()`. Podmiana anuluje `lifecycleScope` starego fragmentu. Jeśli blok `withCol` zapisu jeszcze nie ruszył, zapis w ogóle nie trafia do bazy (`OpChangesNotifier.kt:17`). Jeśli ruszył, trafia, ale `closeNoteEditorAfterSave()` już się nie wykona.
- **Osłony testowe.**
  - Są:
    - `NoteEditorRepeatedSaveTest` (tylko tryb edycji) z harnessem kolekcji na wątku w tle (`:51-59`);
    - `NoteEditorRapidImportSaveTest`;
    - `FailOnUnhandledExceptionRule`;
    - testy JVM `:AnkiDroid` w CI na każdym PR.
  - Brakuje:
    - podwójnego zapisu w trybie dodawania;
    - wyjątku backendu przy dodaniu;
    - „Save” z dialogu clozy;
    - wszystkich sekwencji zapisu w panelu przeglądarki w trakcie trwającego zapisu.

## Desired End State

- Każde wejście zapisu z UI edytora przechodzi przez jedną ścieżkę `suspend`, chronioną przez `saveNoteJob`. W trybie dodawania `saveNote()` kończy się dopiero po dodaniu notatki.
- Jedyną granicą błędu zapisu w edytorze jest `launchCatchingTask`. `RunOnlyOnce` nie istnieje.
- Wyjątek backendu przy dodawaniu pokazuje dialog błędu, nie crash. Notatka nie powstaje, a edytor zostaje otwarty z treścią.
- Po nieudanym zapisie edycji `hasUnsavedChanges()` zwraca `true`, a ponowny Save zapisuje edycję.
- Każda komenda `LoadInPane` w przeglądarce najpierw czeka na trwający zapis edytora:
  - po sukcesie wykonuje dzisiejszą logikę gałęzi;
  - po błędzie panel zostaje na bieżącej notatce z edycjami i komunikatem błędu;
  - z kilku komend nadesłanych w trakcie zapisu wykonuje się tylko najnowsza.
- „Save” w dialogu split view dołącza do trwającego zapisu albo uruchamia nowy pod tym samym guardem i nie przełącza panelu, gdy zapis się nie udał.
- Weryfikacja: testy z faz 1–5 przechodzą, a pełny `./gradlew :AnkiDroid:testPlayDebugUnitTest` i `./gradlew lintAll ktlintCheck` są zielone.

### Key Discoveries:

- `Fragment.launchCatchingTask` pomija blok, gdy fragment jest zniszczony (`CoroutineHelpers.kt:259-273`). Publiczna granica błędu dla kodu poza tym helperem to `FragmentActivity.runCatching` (`CoroutineHelpers.kt:141`).
- `throwOnShowError = true` jest domyślne w `RobolectricTest` (`T/RobolectricTest.kt:152`). Testy ścieżek błędu muszą je wyłączyć; wzorzec jest w `T/StudyOptionsCorruptionRecoveryRegressionTest.kt:85`, a dialog błędu czyta się przez `ShadowDialog.getLatestDialog()`.
- Błąd backendu da się wymusić przez `CollectionManager.setColForTests` (`CM:542`) ze `spyk(col)`. `withCol`, `undoableOp` i `getColUnsafe` w NEF dostają wtedy ten sam obiekt. Żaden test nie szpieguje jeszcze prawdziwej `Collection`: `T/dialogs/EmptyCardsViewModelTest.kt:20-26` używa zrelaksowanego `mockk<Collection>`, więc jest precedensem tylko dla `setColForTests`. `spyk` kopiuje pola płytko, więc przechwytuje bezpośrednie `addNote`/`updateNote`, ale nie wywołania wewnątrz libanki przez `decks` czy `notetypes`.
- **Wstrzymanie zapisu (Fix A z przeglądu planu).** Wirtualna kolejka kolekcji: `withCollectionAccessOn(StandardTestDispatcher(testScheduler))` (`anki-common/src/testFixtures/kotlin/com/ichi2/testutils/CollectionManagerTestUtils.kt`; użycia: `CardBrowserViewModelTest:135`, `CardBrowserPreviewTest:25`, `SearchInBrowserTest:81`). Blok `withCol` zapisu czeka, aż test przesunie scheduler, więc wstrzymanie następuje przed startem bloku. W tym oknie dzisiejszy kod gubi edycję (gałąź 3 i odświeżenie tego samego wiersza w Current State Analysis).
- **Pułapka zakleszczenia.** `withCollectionAccessOn` ustawia `useReentrantLock = false` (`CollectionManagerTestUtils.kt:14`). `getColUnsafe` idzie wtedy przez `runBlocking { withContext(queue) }` (`CM:451-460`; ostrzeżenie w `CM:448-449`).
  - Z `StandardTestDispatcher` zadanie ruszy dopiero po przesunięciu schedulera, a wątek testu stoi w `runBlocking`. To zakleszczenie.
  - Z prawdziwym wykonawcą w tle (harness `NoteEditorRepeatedSaveTest.kt:51-59`) zakleszczenie występuje w trakcie wstrzymania, jeśli latch zwalnia wątek testu.
  - NEF woła `getColUnsafe` na wątku głównym m.in. w:
    - `allowSaveAction()` (tryb dodawania);
    - `hasUnsavedChanges()` (`NEF:1227-1228`, tryb edycji);
    - `saveNote()`: `setTagsFromStr` (`NEF:1352`) i `hasTag` (`NEF:1404`);
    - `reloadNoteFromCollection()` (`NEF:1267`).
  - Dlatego faza 3 zaczyna się od spike'u harnessu (faza 3, §1).
- Panel przeglądarki ładuje tylko `EditSelection` (W-13), więc tryb dodawania w panelu nie występuje.
- Testy dodawania wołają `saveNote()`, a potem `advanceRobolectricLooper()` (np. `T/NoteEditorDeckSelectionTest.kt:59-60`). Dodanie inline czyni je tylko bardziej deterministycznymi [I]. Wszystkich bezpośrednich wywołań `saveNote()` w testach JVM jest 34 w 4 plikach (W-15).

## What We're NOT Doing

- **K2–K7** z rankingu. K3 (protokół odświeżania) i K6 (kontrakt hosta kontrolera multimediów) mogą być osobnymi zmianami; K6 dopiero po wejściu #23078, #22885 i #23226.
- **Zamiana 5× `getColUnsafe` na `withCol`** w `saveNote` (część lokalna K4). Powód: `AGENTS.md` mówi „Avoid unrelated refactors”.
- **Przekazanie Ctrl+Enter do edytora w `CardBrowser`** (część N z P-11). To brakująca funkcja, nie struktura.
- **Zapis ze strony image occlusion** (wejście 5: `PostRequestHandler`, debounce w JS).
- **Tryb dodawania w panelu przeglądarki**: dziś nie występuje (W-13).
- **Kody wyniku, extras, `NoteEditorCaller.fromValue`.** Bez zmian, bo to decyzje nośne i K3/K5.
- **Zapis tekstu wpisanego w trakcie trwającego zapisu przez drugie wyzwolenie menu lub Ctrl+Enter.** Drugie wyzwolenie jest ignorowane, jak dziś w trybie edycji (`NoteEditorRepeatedSaveTest`). Panel przeglądarki ponownie sprawdza `hasUnsavedChanges()` po zakończeniu zapisu, więc takie zmiany dostają dialog.
- **P-17**: dwa kroki undo przy edycji ze zmianą talii.
- **PR do upstreamu i rebase na upstream main.** Dostarczamy jeden commit na fazę w forku.

## Implementation Approach

Kolejność daje każdej fazie strażnika z faz poprzednich:

1. Najpierw testy charakteryzujące bez zmian produkcyjnych. Dziś żaden test nie pilnuje podwójnego dodania w trybie dodawania (#17375), a fazy 2–3 zmieniają ten blok.
2. Bugfix P-01 jako mała, osobno cofalna poprawka z czerwonym testem regresji.
3. Refaktor do jednej ścieżki zapisu. Test P-01 pilnuje, że granica błędu przetrwała zmianę.
4. Bugfix wycofania `editorNote`. Bez niego „zostaje po błędzie” chroniłoby tylko raz.
5. Na końcu przeglądarka, która korzysta z wyniku zapisu i wycofania z fazy 4.

Każda faza to jeden commit (Conventional Commits, np. `test(note-editor): …`, `fix(note-editor): …`, `refactor(note-editor): …`) na gałęzi kursu w forku. Historia jest liniowa, bez merge commitów. Fazy bugfix (2 i 4) zaczynają się od testu regresji, który pada z właściwego powodu; implementer potwierdza ten powód przed poprawką i zapisuje go w opisie commita. Crash P-01, revert w panelu i utrata edycji po błędzie to dziś wnioski z kodu [I]. Jeśli test z fazy 2, 4 albo 5 nie pada z oczekiwanego powodu, zatrzymujemy fazę i wracamy do planu.

Nowe sprawdzenia trafiają do kodu wyłączone, a włącza je osobny krok. Test, który pada na dzisiejszym kodzie, wchodzi z `@Ignore` i powodem (z identyfikatorem problemu, jeśli jest w inwentarzu research), a `@Ignore` usuwa commit poprawki. Testy regresji z faz 2–5 wchodzą w jednym commicie z poprawką, więc w historii nigdy nie są czerwone. Nowych reguł lint ani bramek CI ten plan nie dodaje.

## Critical Implementation Details

- **Timing & lifecycle.** Testy ścieżek błędu i wyścigów muszą wyzwalać zapis przez wejście z UI (menu `action_save` albo Ctrl+Enter), nie przez bezpośrednie `saveNote()`. Samo `saveNote()` nie ma granicy błędu, więc po fazie 3 wyjątek poleciałby do testu i test przestałby pilnować granicy z `launchSaveNote`. W domyślnej konfiguracji testów `withCol` kończy się bez oddania wątku, więc wyścigi są widoczne tylko przy wstrzymanej kolejce kolekcji. Harness wybiera spike z fazy 3 (§1; patrz pułapka zakleszczenia w Key Discoveries). Każdy test wyścigu ma limit czasu, żeby zawieszenie było porażką, a nie wiszącym CI. Coroutine `withTimeout` nie przerwie wątku stojącego w `runBlocking`, więc limit musi działać spoza testu (reguła JUnit `Timeout` albo `@Test(timeout = …)`). Spike sprawdza, że wybrany mechanizm działa pod Robolectric.
- **State sequencing.** Wycofanie w fazie 4 przywraca zawartość listy `editorNote.fields` i tagi, ale nie podmienia obiektu notatki. Ten obiekt jest współdzielony z `currentEditedCard`, więc podmiana rozjechałaby te referencje. W `CardBrowser.onNoteEditorCommand` bieżący fragment trzeba odczytać **po** oczekiwaniu na zapis. Dziś `val editor = fragment` jest czytane na początku, a w czasie oczekiwania kolejne komendy mogą już podmienić fragment. Samo późne odczytanie nie wystarcza. `commit` w `loadNoteEditorFragment` (`A/CardBrowser.kt:415-421`) jest asynchroniczny, więc komendy wznowione jedna po drugiej po zapisie widzą jeszcze stary fragment. Dlatego na zapis czeka tylko najnowsza komenda `LoadInPane` (faza 5, §3).

## Faza 1: Testy charakteryzujące zapisu w trybie dodawania

### Overview

Przypinamy dzisiejsze zachowanie, które fazy 2–3 mogą zepsuć. Kod produkcyjny się nie zmienia. Włączone wchodzą tylko testy, które na obecnym kodzie przechodzą.

Jeśli któryś test pada, to znaleziony błąd. Implementer dopisuje wtedy notatkę w tej fazie (co pada, z jakim komunikatem, który problem z inwentarza research to przypomina) i nie naprawia go w fazie 1. Test wchodzi do commita fazy wyłączony, z `@Ignore` i tym powodem; włącza go dopiero commit osobnej poprawki, dla której staje się testem regresji.

### Changes Required:

#### 1. Testy podwójnego zapisu i dialogu clozy w trybie dodawania

**File**: `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorAddSaveTest.kt` (nowy, obok `NoteEditorRepeatedSaveTest.kt`)

**Intent**: Przypiąć dwie rzeczy:
- ochronę przed podwójnym dodaniem z #17375: dwa wyzwolenia w trakcie trwającego dodania dają dokładnie jedną notatkę;
- to, że „Save” w dialogu braku clozy zapisuje notatkę dokładnie raz.

**Contract**: Dwa przypadki, oba otwierają edytor przez `NoteEditorDestination.AddNote()` (lub równoważny `addNoteArgs`):
- **Podwójne wyzwolenie.** Kolekcja na wątku w tle (harness z `NoteEditorRepeatedSaveTest.kt:51-59`, wydzielony do wspólnego helpera testowego, jeśli oba pliki go potrzebują). Kolejno menu Save i Ctrl+Enter. Asercje: liczba notatek rośnie dokładnie o 1, a edytor zamyka się po dodaniu.
- **Dialog clozy.** Typ notatki Cloze z treścią bez clozy, menu Save, dialog pokazany, klik w przycisk pozytywny. Asercja: liczba notatek rośnie dokładnie o 1.

### Success Criteria:

#### Automated Verification:

- Nowe testy przechodzą na niezmienionym kodzie produkcyjnym: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorAddSaveTest'`
- Commit fazy zmienia wyłącznie pliki pod `AnkiDroid/src/test/`: `git show --stat HEAD`
- Istniejące testy edytora przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.*' --tests 'com.ichi2.anki.NoteEditorTest'`
- Formatowanie przechodzi: `./gradlew ktlintCheck`

#### Manual Verification:

- Przegląd testów: każdy opisuje dzisiejsze zachowanie, a nie docelowe, a ewentualny padający test jest wyłączony przez `@Ignore` i opisany notatką w tej fazie zamiast naprawiony

**Implementation Note**: Po zielonej weryfikacji automatycznej zatrzymaj się na potwierdzenie weryfikacji ręcznej przed fazą 2.

---

## Faza 2: Bugfix P-01, granica błędu dla dodania notatki

### Overview

Wyjątek z backendu podczas dodawania trafia do tej samej obsługi błędów co reszta zapisu: dialog błędu zamiast crasha. Poprawka jest lokalna i osobno cofalna; faza 3 przejmuje jej rolę. Druga ścieżka z tym samym crashem, czyli „Save” w dialogu clozy (gołe `lifecycleScope.launch`, `NEF:505-510`), zostaje do fazy 3 (§4).

### Changes Required:

#### 1. Test regresji P-01

**File**: `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorAddSaveTest.kt`

**Intent**: Udowodnić, że dziś wyjątek z `addNote` wymyka się obsłudze błędów, a po poprawce jest obsłużony.

**Contract**:
- `throwOnShowError = false`. `setColForTests` ze spy kolekcji, w którym `addNote(…)` rzuca: podklasę `BackendException`, jeśli da się ją zbudować w teście, inaczej `RuntimeException`, bo granica łapie `Exception`.
- Wyzwolenie przez menu `action_save` w trybie dodawania.
- Asercje: pokazany dialog błędu (`ShadowDialog.getLatestDialog()`), liczba notatek bez zmian, edytor nie kończy się (`!isFinishing`), pola zachowują treść.
- Oczekiwany czerwony przed poprawką: `MultipleFailureException` z `FailOnUnhandledExceptionRule`. Zawiera „unhandled exception” z rzuconym wyjątkiem backendu jako przyczyną, a obok niego asercję braku dialogu błędu. Implementer potwierdza oba elementy przed poprawką.

#### 2. Lokalna granica błędu

**File**: `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`

**Intent**: Objąć ciało bloku `addNoteJob.launch { … }` (`NEF:1361-1370`) tą samą granicą błędu, jakiej używa `launchCatchingTask`. Ochrona `RunOnlyOnce` zostaje bez zmian.

**Contract**: Wewnątrz bloku: `requireActivity().runCatching { … }` (`CoroutineHelpers.kt:141`) wokół sprawdzenia pól i `saveNoteWithProgress()`. Bez zmiany sygnatur i bez zmiany zachowania na ścieżce sukcesu.

### Success Criteria:

#### Automated Verification:

- Test regresji P-01 pada przed poprawką z powodu nieobsłużonego wyjątku, a powód jest zapisany w opisie commita: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorAddSaveTest'`
- Test regresji P-01 przechodzi po poprawce, a testy z fazy 1 nadal przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorAddSaveTest'`
- Testy edytora i przeglądarki przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.*' --tests 'com.ichi2.anki.NoteEditorTest' --tests 'com.ichi2.anki.NoteEditorDeckSelectionTest'`
- Formatowanie przechodzi: `./gradlew ktlintCheck`

#### Manual Verification:

- W aplikacji dodanie notatki z DeckPickera zamyka edytor, a dodanie z przeglądarki zostawia edytor otwarty ze snackbarem „dodano”, jak przed zmianą

**Implementation Note**: Po zielonej weryfikacji automatycznej zatrzymaj się na potwierdzenie weryfikacji ręcznej przed fazą 3.

---

## Faza 3: Jedna ścieżka zapisu, dodanie inline

### Overview

Dodanie notatki staje się częścią `saveNote()`: `saveNoteJob` obejmuje je w całości, a granicą błędu jest wyłącznie `launchCatchingTask`. „Save” w dialogu clozy przechodzi przez to samo strzeżone wejście. `RunOnlyOnce` znika.

Faza zaczyna się od spike'u harnessu testów wyścigów, bo od jego wyniku zależą testy wyścigów z faz 3 i 5.

### Changes Required:

#### 1. Spike harnessu testów wyścigów

**File**: `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorAddSaveTest.kt`

**Intent**: Zanim powstaną testy wyścigów, sprawdzić wprost, czy wstrzymanie zapisu przez wirtualną kolejkę przeżywa wywołanie `getColUnsafe` na wątku testu (pułapka zakleszczenia w Key Discoveries).

**Contract**:
- **Przebieg.** Edytor działa pod `withCollectionAccessOn(StandardTestDispatcher(testScheduler))`, a zapis z menu jest wstrzymany przed blokiem `withCol`. W trakcie wstrzymania test woła na wątku testu ścieżki z `getColUnsafe`:
  - Ctrl+Enter w trybie dodawania (`allowSaveAction()`);
  - `hasUnsavedChanges()` w trybie edycji (`NEF:1227-1228`).
- **Przebieg bez wstrzymania.** Ten sam przebieg powtarzamy raz bez wstrzymania. Oczekiwanie [I]: z `StandardTestDispatcher` `getColUnsafe` czeka na przesunięcie schedulera także bez wstrzymania (np. `setTagsFromStr` w `saveNote()`, `NEF:1352`). Spike może więc zawisnąć już przed pierwszym `withCol`.
- **Limit czasu.** Test ma limit czasu (Critical Implementation Details), więc zawieszenie kończy się porażką, a nie wiszącym CI.
- **Decyzja.** Trafia do planu, pod tym punktem, zanim ruszy §2:
  - spike kończy się w limicie: testy wyścigów z faz 3 i 5 używają wirtualnej kolejki;
  - spike wisi: dla każdego dotkniętego testu wybieramy jedną z dwóch dróg:
    - harness z prawdziwym wątkiem w tle i latchem zwalnianym z wątku pomocniczego, nigdy z wątku testu (Fix B z przeglądu: `await(timeout)` w spy, log kolejności zdarzeń, limit czasu);
    - przeniesienie przypadku do weryfikacji ręcznej.
  - Wybór i powód zapisujemy dla każdego testu osobno. Przeniesiony przypadek dostaje wiersz w Manual Verification swojej fazy (nowy indeks w Progress).
- **Commit.** Spike, który wisi, nie zostaje w commicie jako padający test; w planie zostaje zapis decyzji.

#### 2. Test regresji wyścigu drugiego wyzwolenia (P-03)

**File**: `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorAddSaveTest.kt`

**Intent**: Pokazać, że dziś drugie wyzwolenie w trakcie dodania wchodzi do `saveNote()` i zmienia `editorNote`, zanim backend go zapisze. Po zmianie drugie wyzwolenie jest ignorowane, tak jak w trybie edycji.

**Contract**:
- Harness wybrany w §1, z limitem czasu. Zależnie od decyzji: blok `withCol` dodania wstrzymany w wirtualnej kolejce albo `addNote` w spy czekający na latch zwalniany z wątku pomocniczego.
- Sekwencja: pole „A”, menu Save, zmiana pola na „B”, Ctrl+Enter, zwolnienie zapisu.
- Asercje: powstaje dokładnie jedna notatka i ma treść „A”.
- Oczekiwany czerwony przed zmianą: notatka ma treść „B”.

#### 3. Dodanie inline w `saveNote()`

**File**: `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`

**Intent**: Gałąź dodawania w `saveNote()` awaituje sprawdzenie pól i `saveNoteWithProgress()` inline, zamiast planować je w `addNoteJob`. Lokalna granica błędu z fazy 2 znika, bo jej rolę przejmuje `launchCatchingTask` w `launchSaveNote()`.

**Contract**:
- `suspend fun saveNote()` zachowuje sygnaturę, ale w trybie dodawania wraca dopiero po dodaniu albo po pokazaniu błędu sprawdzenia pól.
- Pole `addNoteJob` i użycie `RunOnlyOnce` znikają.
- Ochronę przed podwójnym dodaniem (#17375) zapewnia teraz `saveNoteJob` w `launchSaveNote()`.

#### 4. „Save” z dialogu clozy przez strzeżone wejście

**Files**: `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`, `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorAddSaveTest.kt`

**Intent**: Przycisk pozytywny w `noClozeDialog` (`NEF:505-515`) uruchamia zapis przez `launchSaveNote()` z jawnym pominięciem sprawdzenia pól („zapisz mimo to”), zamiast gołego `lifecycleScope.launch { saveNoteWithProgress() }`.

**Contract**:
- `launchSaveNote` i `saveNote` dostają parametr pominięcia sprawdzenia pól. Domyślnie jest wyłączony; włącza go tylko ten dialog.
- „Zapisz mimo to” ponownie przechodzi całe przygotowanie `saveNote()` (`awaitMediaImports`, `updateField`, `setTagsFromStr`, `saveToggleStickyMap`) i pomija wyłącznie `checkNoteFieldsResponse`. Dziś dialog woła tylko `saveNoteWithProgress()`. Przygotowanie jest idempotentne, więc wynik zapisu się nie zmienia.
- **Test regresji: przypadek clozy z P-01.**
  - Setup jak w fazie 2 §1: `throwOnShowError = false`, `addNote` w spy rzuca.
  - Sekwencja: dialog clozy, klik Save.
  - Asercje: dialog błędu, liczba notatek bez zmian, edytor otwarty.
  - Oczekiwany czerwony przed zmianą: nieobsłużony wyjątek z gołego `lifecycleScope.launch` (jak w fazie 2 §1).

#### 5. Usunięcie `RunOnlyOnce`

**File**: `AnkiDroid/src/main/java/com/ichi2/anki/utils/OnlyOnce.kt`

**Intent**: Klasa `RunOnlyOnce` traci jedynego użytkownika, więc ją usuwamy. Obiekt `OnlyOnce` zostaje, bo używa go `AFV:857`.

**Contract**: `grep -rn RunOnlyOnce AnkiDroid/src` daje zero trafień.

### Success Criteria:

#### Automated Verification:

- Spike harnessu kończy się w limicie czasu albo pada na limicie (zawieszenie nie blokuje CI). Decyzja o harnessie dla każdego testu jest zapisana w §1: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorAddSaveTest'`
- Test regresji P-03 pada przed zmianą, bo dodana notatka ma treść „B”: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorAddSaveTest'`
- Test clozy z błędem backendu (§4) pada przed zmianą z powodu nieobsłużonego wyjątku, a po zmianie przechodzi: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorAddSaveTest'`
- Po zmianie wszystkie testy z `NoteEditorAddSaveTest` przechodzą, także strażnicy z faz 1–2, bez zmian w ich treści
- Żadnych pozostałości `RunOnlyOnce` i `addNoteJob`: `grep -rn "RunOnlyOnce\|addNoteJob" AnkiDroid/src` zwraca pusto
- Testy z bezpośrednimi wywołaniami `saveNote()` przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.NoteEditorTest' --tests 'com.ichi2.anki.NoteEditorDeckSelectionTest' --tests 'com.ichi2.anki.browser.CardBrowserUserActionFeedbackTest' --tests 'com.ichi2.anki.CardBrowserTest' --tests 'com.ichi2.anki.noteeditor.*' --tests 'com.ichi2.anki.utils.OnlyOnceTest'`
- Formatowanie przechodzi: `./gradlew ktlintCheck`

#### Manual Verification:

- W aplikacji dodanie z DeckPickera zamyka edytor po zapisie, a dodanie z przeglądarki zostawia edytor otwarty i pokazuje snackbar z liczbą dodanych kart
- Notatka Cloze bez clozy: dialog pokazuje się, a „Save” dodaje notatkę dokładnie raz
- Ctrl+Enter z klawiatury sprzętowej w `NoteEditorActivity` zapisuje notatkę

**Implementation Note**: Po zielonej weryfikacji automatycznej zatrzymaj się na potwierdzenie weryfikacji ręcznej przed fazą 4.

---

## Faza 4: Bugfix, wycofanie stanu edytora po nieudanym zapisie edycji

### Overview

Po nieudanym `updateNote` edytor znów wie, że ma niezapisane zmiany, a ponowny Save rzeczywiście je zapisuje. Bez tego panel przeglądarki przełączyłby się po błędzie bez dialogu i edycja przepadłaby po cichu.

### Changes Required:

#### 1. Testy regresji

**Files**: `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorEditSaveFailureTest.kt` (nowy), `AnkiDroid/src/test/java/com/ichi2/anki/CardBrowserTest.kt` (lub nowy plik w `T/browser/`, jeśli helper `withBrowser` da się współdzielić)

**Intent**: Pokazać trzy rzeczy:
- dziś po nieudanym zapisie edycji `hasUnsavedChanges()` zwraca `false`;
- ponowny Save nic nie zapisuje;
- w panelu przeglądarki wybór innego wiersza przełącza panel bez dialogu.

**Contract**:
- `throwOnShowError = false`. Spy kolekcji, którego `updateNote` rzuca w pierwszym wywołaniu.
- **Edytor.** Edycja pola istniejącej notatki, menu Save. Asercje: dialog błędu, `hasUnsavedChanges() == true`. Potem ponowny Save przy normalnie działającej kolekcji. Asercja: edycja jest w bazie.
- **Przeglądarka** (`withBrowser(fragmented = true)`). Edycja w panelu, nieudany Save, wybór innego wiersza. Asercje: pokazany dialog „zapisać zmiany?”, panel nadal pokazuje edytowaną notatkę.
- Oczekiwany czerwony przed poprawką: `hasUnsavedChanges()` zwraca `false`, a w przeglądarce dialog się nie pokazuje.

#### 2. Wycofanie pól i tagów `editorNote`

**File**: `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`

**Intent**: W gałęzi edycji `saveNote()` zapamiętać pola i tagi `editorNote` przed pętlą `updateField` (`NEF:1393`). Gdy zapis notatki (`setTagsFromStr` i `updateNote`, `NEF:1409-1420`) rzuci, przywrócić je i rzucić dalej, żeby `launchCatchingTask` pokazał błąd.

**Contract**:
- Przywraca się **zawartość** `editorNote.fields` i `editorNote.tags`, nie podmienia obiektu (patrz Critical Implementation Details).
- Zmiana talii wykonana wcześniej przez `setDeck` zostaje, bo jest już w bazie.
- Tryb dodawania bez zmian: `hasUnsavedChanges()` nie opiera się tam na `editorNote`.

### Success Criteria:

#### Automated Verification:

- Testy regresji padają przed poprawką z oczekiwanego powodu (`hasUnsavedChanges()` zwraca `false`, brak dialogu w przeglądarce), a powód jest zapisany w opisie commita: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.NoteEditorEditSaveFailureTest' --tests 'com.ichi2.anki.CardBrowserTest'`
- Po poprawce testy regresji przechodzą, a ponowny Save zapisuje edycję do bazy
- Strażnicy z faz 1–3 i istniejące testy edytora przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.*' --tests 'com.ichi2.anki.NoteEditorTest' --tests 'com.ichi2.anki.NoteEditorDeckSelectionTest'`
- Formatowanie przechodzi: `./gradlew ktlintCheck`

#### Manual Verification:

- W aplikacji zwykła edycja notatki w `NoteEditorActivity` i w panelu przeglądarki zapisuje się jak przed zmianą (bez dodatkowych dialogów)

**Implementation Note**: Po zielonej weryfikacji automatycznej zatrzymaj się na potwierdzenie weryfikacji ręcznej przed fazą 5.

---

## Faza 5: Panel przeglądarki czeka na trwający zapis

### Overview

Każda komenda `LoadInPane` czeka na trwający zapis edytora, a dopiero potem wybiera gałąź: odświeżenie w miejscu, dialog albo podmianę fragmentu. Z kilku komend nadesłanych w trakcie zapisu wykonuje się tylko najnowsza. Gdy zapis się nie udał, panel zostaje na bieżącej notatce. „Save” w dialogu split view dołącza do trwającego zapisu albo uruchamia nowy pod tym samym guardem.

### Changes Required:

#### 1. Testy zapisu w panelu w trakcie trwającego zapisu

**File**: `AnkiDroid/src/test/java/com/ichi2/anki/browser/CardBrowserPaneSaveTest.kt` (nowy)

**Intent**: Przypiąć docelowe zachowanie panelu w pięciu sekwencjach. Przypadki 1–4 dziś padają. Przypadek 5 pilnuje, że samo oczekiwanie nie psuje kolejności komend.

**Contract**:
- Wspólny setup:
  - Przeglądarka w split view, złożona z publicznych helperów:
    - `getBrowserWithNotes` (`T/CardBrowserTest.kt:2357`);
    - `setCardBrowserFragmented` (`:2231`);
    - `withSplitPaneUiAsync` (`T/testutils/ScreenSize.kt`).

    Powód: `withBrowser` jest prywatny w `CardBrowserTest` (`:2189`).
  - Harness wstrzymania wybrany przez spike z fazy 3 (§1), z limitem czasu. Dziś każda `LoadInPane` woła `hasUnsavedChanges()`, czyli `getColUnsafe`, w trakcie wstrzymania. Decyzja spike'u dotyczy więc także czerwonych przebiegów tej fazy.
  - `updateNote` w spy rzuca tylko w przypadku 4.
  - Zapis wyzwalany z menu `action_save` edytora w panelu.
- Przypadki:
  1. **Inny wiersz bez dialogu** (edycja samych pól). Wybór innego wiersza w trakcie zapisu.
     - Po zmianie: panel się nie przełącza, dopóki zapis jest wstrzymany. Po zwolnieniu panel pokazuje nowy wiersz, edycja jest w bazie, a `updateNote` było wołane raz.
     - Dziś (czerwony): panel przełącza się od razu. Przy wstrzymaniu przed blokiem `withCol` (wirtualna kolejka) edycja w ogóle nie trafia do bazy, bo podmiana fragmentu anuluje jego `lifecycleScope` (`OpChangesNotifier.kt:17`).
  2. **Odświeżenie tego samego wiersza.** Wyzwalane bezpośrednią emisją `LoadInPane` w trakcie zapisu. Wyszukiwanie w trakcie wstrzymania nie ruszy, bo jego `withCol` czeka w tej samej kolejce.
     - Po zmianie: w trakcie wstrzymania pola edytora zachowują edycję. Po zwolnieniu edycja jest w bazie i w polach.
     - Dziś (czerwony): `reloadNoteFromCollection()` od razu przywraca w polach treść z bazy.
       - Przy wstrzymaniu przed blokiem `withCol` zapis rozwiązuje `currentEditedCard!!.note(…)` już na świeżej karcie i zapisuje starą treść, więc edycja przepada w bazie.
       - Przy wstrzymaniu wewnątrz `updateNote` (Fix B) argument jest już starą, edytowaną notatką i baza dostaje edycję. Odświeżenie po `OpChanges` (`A/CardBrowser.kt:660-672`, `CardBrowserViewModel.kt:844-859`) przywraca ją w polach. Czerwony widać wtedy tylko w asercji pól w trakcie wstrzymania.
  3. **Edycja tagów, zapis z menu, wybór innego wiersza w trakcie zapisu.**
     - Po zmianie: w trakcie wstrzymania nie ma dialogu ani przełączenia. Po sukcesie `isTagsEdited` jest zresetowane, więc panel przełącza się bez dialogu. `updateNote` było wołane raz.
     - Dziś (czerwony): dialog „zapisać zmiany?” pojawia się w trakcie zapisu. Save w dialogu woła drugie `saveNote()`, które trafia w `!modified` (pola i tagi już skopiowane do `editorNote`) i nic nie zapisuje. Panel przełącza się od razu, a `updateNote` jest wołane raz, nie dwa razy.
     - Semantykę „dołącz” w `saveNoteFromHost()` sprawdza wywołanie wprost w trakcie wstrzymanego zapisu: zwraca wynik trwającego zapisu, a `updateNote` jest wołane raz. Sekwencja „dialog otwarty, potem zapis z menu” nie jest osiągalna z UI, bo dialog jest modalny.
  4. **Nieudany trwający zapis i oczekujące przełączenie.** `updateNote` w spy rzuca, gdy zapis zostaje zwolniony.
     - Asercje: panel zostaje na bieżącej notatce, pokazany jest dialog błędu, edycje są w polach.
     - Dziś (czerwony): przełącza się.
  5. **Dwa wybory w trakcie zapisu.** Zapis A wstrzymany, wybór B, potem znowu A, zwolnienie.
     - Asercja: panel pokazuje A (ostatnio wybrany wiersz), a oczekująca komenda B nie ładuje fragmentu.
     - To strażnik nowego zachowania, nie test „czerwony dziś”, bo dziś każda komenda działa od razu. Pada przy oczekiwaniu bez anulowania starszej komendy: asynchroniczny `commit` w `loadNoteEditorFragment` (`A/CardBrowser.kt:415-421`) sprawia, że druga wznowiona komenda widzi stary fragment.

#### 2. Wejścia hosta w `NoteEditorFragment`

**File**: `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`

**Intent**: Udostępnić hostowi dwie operacje oparte na tym samym `saveNoteJob`:
- czekanie na trwający zapis z jego wynikiem;
- zapis „dołącz albo uruchom” z wynikiem.

`launchSaveNote()` musi zapamiętywać wynik zapisu (sukces albo błąd obsłużony przez `launchCatchingTask`).

**Contract**:
- `suspend fun awaitRunningSave(): Boolean`: `true`, gdy żaden zapis nie trwa albo trwający zakończył się sukcesem; `false` po błędzie, pominięciu albo anulowaniu.
- Wynik zapamiętuje się wewnątrz bloku `launchCatchingTask`: flagę sukcesu ustawia się dopiero po powrocie `saveNote()`. Zapis pominięty liczy się jako `false`, tak samo anulowany. `launchCatchingTask` pomija blok przy zniszczonym fragmencie albo nieważnej aktywności (`CoroutineHelpers.kt:259-273`), a `runCatching` rzuca `CancellationException` dalej.
- `suspend fun saveNoteFromHost(): Boolean`: dołącza do trwającego zapisu albo uruchamia nowy przez to samo wejście co menu. Zwraca wynik i nigdy nie uruchamia dwóch zapisów naraz.
- Nazwy można dopasować; liczy się semantyka. Wzór typowanego wyniku: `SaveNoteResult` w `A/instantnoteeditor/InstantEditorViewModel.kt:148-166` (opcjonalnie zamiast `Boolean`).

#### 3. `CardBrowser` korzysta z wejść hosta

**File**: `AnkiDroid/src/main/java/com/ichi2/anki/CardBrowser.kt`

**Intent**:
- `onNoteEditorCommand` dla `LoadInPane` (`:508-526`) najpierw czeka na `awaitRunningSave()`. Przy `false` kończy bez zmiany panelu. Przy `true` czyta bieżący fragment i wykonuje dzisiejszą logikę trzech gałęzi.
- Na zapis czeka tylko najnowsza komenda `LoadInPane`. Oczekujący job trzymamy w polu `CardBrowser` i anulujemy, gdy przychodzi nowsza `LoadInPane`. Anulujemy tylko w fazie oczekiwania: komenda, która przeszła już do gałęzi (np. pokazała dialog), nie jest anulowana.
- Przycisk Save w `showSaveChangesDialog` (`:393-413`) woła `saveNoteFromHost()` i ładuje nowy fragment tylko przy `true`.

**Contract**:
- Bez zmian w `NoteEditorCommand`, `CardBrowserViewModel` i gałęzi Discard/Cancel dialogu.
- Bez zmian w `loadNoteEditorFragment`: `commit` zostaje asynchroniczny (obszar poprawki ANR z #19737).
- Fragment czytany po oczekiwaniu, nie przed (patrz Critical Implementation Details).

### Success Criteria:

#### Automated Verification:

- Przypadki 1–4 `CardBrowserPaneSaveTest` padają przed zmianą z opisanego powodu, a przypadki przeniesione do weryfikacji ręcznej decyzją spike'u z fazy 3 są opisane w planie: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.browser.CardBrowserPaneSaveTest'`
- Po zmianie przypadki 1–4 przechodzą
- Przypadek 5 przechodzi po zmianie: po dwóch wyborach w trakcie zapisu panel pokazuje ostatnio wybrany wiersz
- Strażnicy z faz 1–4 przechodzą bez zmian w ich treści: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.noteeditor.*' --tests 'com.ichi2.anki.CardBrowserTest' --tests 'com.ichi2.anki.browser.*'`
- Pełne testy jednostkowe `:AnkiDroid` przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest`
- Lint i formatowanie przechodzą: `./gradlew lintAll ktlintCheck`

#### Manual Verification:

- Na emulatorze tabletu (przeglądarka w trybie split view): przełączanie wierszy bez zmian działa bez opóźnienia
- Edycja w panelu, potem inny wiersz: dialog „zapisać zmiany?” działa dla Save, Discard i Cancel
- Edycja w panelu, menu Save i od razu inny wiersz: panel przełącza się po zakończeniu zapisu, a edycja jest zapisana

**Implementation Note**: Po zielonej weryfikacji automatycznej zatrzymaj się na potwierdzenie weryfikacji ręcznej i zamknij zmianę.

---

## Testing Strategy

### Unit Tests:

- **Robolectric JVM.** Wszystkie nowe testy siedzą w `AnkiDroid/src/test/` i biegną w CI na każdym PR (`tests_unit.yml`).
- **Testy wyścigów.** Wymagają wstrzymanej kolejki kolekcji; bez tego `withCol` kończy się synchronicznie i wyścig jest niewidoczny.
  - Harness wybiera spike z fazy 3 (§1): wirtualna kolejka (`withCollectionAccessOn(StandardTestDispatcher)`) albo prawdziwy wątek w tle z latchem zwalnianym z wątku pomocniczego (Fix B).
  - Latcha nigdy nie zwalnia wątek testu, bo `getColUnsafe` na wątku głównym czeka wtedy na zablokowaną kolejkę.
  - Każdy test wyścigu ma limit czasu działający spoza testu.
- **Testy błędów.** Wyłączają `throwOnShowError` i wyzwalają zapis przez wejście z UI, nie przez bezpośrednie `saveNote()`.
- **Strażnicy.** Testy z faz 1–2 przechodzą bez zmian w treści przez fazy 3–5. Zmiana ich treści oznacza zmianę kontraktu i wymaga decyzji.

### Integration Tests:

- Brak testów instrumentalnych zapisu przez edytor (NSF §7), a ten plan ich nie dodaje. `tests_emulator.yml` biegnie bez zmian.

### Manual Testing Steps:

1. Dodanie notatki z DeckPickera: edytor się zamyka, notatka jest w kolekcji.
2. Dodanie z przeglądarki: edytor zostaje otwarty, pojawia się snackbar z liczbą kart, pola wracają do wartości startowych.
3. Notatka Cloze bez clozy: dialog, Save, dokładnie jedna nowa notatka.
4. Ctrl+Enter w `NoteEditorActivity` zapisuje.
5. Tablet, split view: zmiana wiersza bez edycji, z edycją (Save, Discard, Cancel) oraz Save i od razu zmiana wiersza.

## Performance Considerations

Oczekiwanie w `LoadInPane` trwa najwyżej tyle, ile trwający zapis. Bez trwającego zapisu `awaitRunningSave()` wraca od razu, więc zwykłe przełączanie wierszy (ANR z #19737) się nie zmienia.

## Migration Notes

Nie dotyczy. Formaty utrwalone i IPC (inty `NoteEditorCaller`, extras, kody wyniku) zostają bez zmian. `RunOnlyOnce` to klasa wewnętrzna `:AnkiDroid` bez użytkowników poza `NEF`.

## References

- Research (ranking, K1): `context/changes/refactor-opportunities/research.md`, sekcje 2.K1, 3.1 i weryfikacja W-01..W-16
- Analiza źródłowa: `context/changes/note-save-flow/research.md` (TD-1, TD-2, TD-3, TD-11, §7)
- Harness wyścigów: `AnkiDroid/src/test/java/com/ichi2/anki/noteeditor/NoteEditorRepeatedSaveTest.kt:51-59`
- Wzorzec testu ścieżki błędu: `AnkiDroid/src/test/java/com/ichi2/anki/StudyOptionsCorruptionRecoveryRegressionTest.kt:82-97`
- Wymuszenie błędu kolekcji: `CollectionManager.setColForTests` (`anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:542`) ze `spyk(col)`. `AnkiDroid/src/test/java/com/ichi2/anki/dialogs/EmptyCardsViewModelTest.kt:20-26` to tylko precedens dla `setColForTests`, bo używa `mockk`, a nie `spyk` (patrz Key Discoveries).
- Typowany wynik zapisu: `AnkiDroid/src/main/java/com/ichi2/anki/instantnoteeditor/InstantEditorViewModel.kt:148-166`
- Upstream: #17375 (podwójne dodanie), #16432 (`626fb02e92`, przypadkowy `launch`), #23074 (luki zaakceptowane jako legacy), #23219 (zapis w split view cofa zmiany, związek [I])

## Progress

> Convention: `- [ ]` pending, `- [x]` done. Append ` — <commit sha>` when a step lands. Do not rename step titles. See `references/progress-format.md`.

### Phase 1: Testy charakteryzujące zapisu w trybie dodawania

#### Automated

- [ ] 1.1 Nowe testy przechodzą na niezmienionym kodzie produkcyjnym
- [ ] 1.2 Commit fazy zmienia wyłącznie pliki pod AnkiDroid/src/test/
- [ ] 1.3 Istniejące testy edytora przechodzą
- [ ] 1.4 Formatowanie przechodzi

#### Manual

- [ ] 1.5 Przegląd testów: dzisiejsze zachowanie, padający test opisany notatką zamiast naprawiony

### Phase 2: Bugfix P-01, granica błędu dla dodania notatki

#### Automated

- [ ] 2.1 Test regresji P-01 pada przed poprawką z powodu nieobsłużonego wyjątku
- [ ] 2.2 Test regresji P-01 przechodzi po poprawce, testy z fazy 1 nadal przechodzą
- [ ] 2.3 Testy edytora i przeglądarki przechodzą
- [ ] 2.4 Formatowanie przechodzi

#### Manual

- [ ] 2.5 Dodanie z DeckPickera zamyka edytor, dodanie z przeglądarki zostawia go otwartym ze snackbarem

### Phase 3: Jedna ścieżka zapisu, dodanie inline

#### Automated

- [ ] 3.9 Spike harnessu: getColUnsafe na wątku testu w trakcie wstrzymania, decyzja zapisana w planie
- [ ] 3.1 Test regresji P-03 pada przed zmianą, bo dodana notatka ma treść „B”
- [ ] 3.10 Test clozy z błędem backendu pada przed zmianą i przechodzi po niej
- [ ] 3.2 Po zmianie wszystkie testy NoteEditorAddSaveTest przechodzą bez zmian w treści strażników
- [ ] 3.3 Żadnych pozostałości RunOnlyOnce i addNoteJob
- [ ] 3.4 Testy z bezpośrednimi wywołaniami saveNote() przechodzą
- [ ] 3.5 Formatowanie przechodzi

#### Manual

- [ ] 3.6 Dodanie z DeckPickera i z przeglądarki działa jak przed zmianą
- [ ] 3.7 Dialog clozy: Save dodaje notatkę dokładnie raz
- [ ] 3.8 Ctrl+Enter z klawiatury sprzętowej zapisuje notatkę

### Phase 4: Bugfix, wycofanie stanu edytora po nieudanym zapisie edycji

#### Automated

- [ ] 4.1 Testy regresji padają przed poprawką z oczekiwanego powodu
- [ ] 4.2 Po poprawce testy regresji przechodzą, a ponowny Save zapisuje edycję
- [ ] 4.3 Strażnicy z faz 1–3 i istniejące testy edytora przechodzą
- [ ] 4.4 Formatowanie przechodzi

#### Manual

- [ ] 4.5 Zwykła edycja w NoteEditorActivity i w panelu przeglądarki zapisuje się jak przed zmianą

### Phase 5: Panel przeglądarki czeka na trwający zapis

#### Automated

- [ ] 5.1 Przypadki 1–4 CardBrowserPaneSaveTest padają przed zmianą z opisanego powodu albo są przeniesione do weryfikacji ręcznej decyzją spike'u z fazy 3
- [ ] 5.2 Po zmianie przypadki 1–4 przechodzą
- [ ] 5.9 Przypadek 5: po dwóch wyborach w trakcie zapisu panel pokazuje ostatni wiersz
- [ ] 5.3 Strażnicy z faz 1–4 przechodzą bez zmian w treści
- [ ] 5.4 Pełne testy jednostkowe :AnkiDroid przechodzą
- [ ] 5.5 Lint i formatowanie przechodzą

#### Manual

- [ ] 5.6 Tablet: przełączanie wierszy bez zmian działa bez opóźnienia
- [ ] 5.7 Tablet: dialog „zapisać zmiany?” działa dla Save, Discard i Cancel
- [ ] 5.8 Tablet: Save i od razu inny wiersz przełącza panel po zapisie, edycja zapisana
