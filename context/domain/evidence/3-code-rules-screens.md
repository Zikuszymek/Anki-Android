# Evidence: rules guarded in the code (group: screens)

**Zakres.** Ekrany i ich logika: edytor notatek (`app/NoteEditorFragment.kt`, `app/NoteFieldsCheckResult.kt`, `app/instantnoteeditor/`), przeglądarka kart (`app/browser/`, `feature/browse/src/main/`), recenzent stary i nowy (`app/AbstractFlashcardViewer.kt`, `app/Reviewer.kt`, `app/ui/windows/reviewer/`), podgląd (`app/previewer/`), lista talii (`app/DeckPicker.kt`, `app/deckpicker/`, `app/contextmenu/DeckPickerMenuContentProvider.kt`), dialogi (`app/dialogs/`, `customstudy/`, `tags/`), strony WebView (`app/pages/`), typy notatek / pola / szablony (`app/notetype/`, `app/NoteTypeFieldEditor.kt`, `app/CardTemplateEditor.kt`, `app/CardTemplateNotetype.kt`, `app/dialogs/ChangeNoteType*.kt`), tagi (`app/tags/`), talie filtrowane (`app/filtered/`), `app/study/`, `app/scheduling/` (dialogi wywoływane z ekranów), ustawienia biznesowe (`app/preferences/ReviewingSettingsFragment.kt`, `AnkiDroid/src/main/res/xml/preferences_*.xml`). Testy z `AnkiDroid/src/test/` jako dowód, że strażnik jest asertowany.

**Aliasy.** `app/` = `AnkiDroid/src/main/java/com/ichi2/anki/`; `lib/` = `libanki/src/main/java/com/ichi2/anki/libanki/`; `ac/` = `anki-common/src/main/kotlin/com/ichi2/anki/`; `test/` = `AnkiDroid/src/test/java/com/ichi2/anki/`.

**Warstwy przeszukane.** UI (wyłączone/ukryte akcje, dialogi potwierdzeń, walidacja pól), ViewModele i funkcje operacji (`undoableOp`, `withCol`), fasada `lib/` (tylko do rozstrzygnięcia reguły), wyjątki backendu łapane w Kotlinie. Baza danych: brak schematu w repo — ograniczenia danych są w backendzie Rust (**backend, poza repo**).

**Wzorce wyszukiwania.** `fieldsCheck|checkNoteFieldsResponse`, `addNote(|updateNote(|updateNotes(`, `removeNotes|suspend(Cards|Notes)|bury(Cards|Notes)|sortCards|setDeck|forgetCards|setDueDate`, `isFiltered|allowFiltered|DEFAULT_DECK_ID`, `ConfirmModSchemaException|modSchema|userAcceptsSchemaChange|launchCatchingRequiringOneWaySync`, `size < 2|<= 1|templateCount`, `isEnabled =|isVisible =`, `confirm|Confirm`, `catch (`, `mergeUndoEntries`, `undoAvailable`.

**Nie pokryto (inny agent / poza zakresem).** `CardContentProvider`, `AnkiDroidJsAPI`, workery, sync, backup/import/export, przypomnienia, multiprofil — wymienione niżej tylko jako wskazówki „pisarz omija strażnika”. Logika backendu (`net.ankiweb.rsdroid`, `anki.*`) nieczytelna.

**Konwencja.** `undoableOp` (`ac/observability/OpChangesNotifier.kt:24-43`) = `withCol { block() }` + powiadomienie `ChangeManager`; sam wpis cofania tworzy backend (**backend, poza repo**). Etykiety: **evidence** (kod/test widziany w tej sesji), **inference** (moje wnioski), **unknown**.

## Guarded rules

### A. Notatka: dodawanie i edycja

| reguła (inferencja) | strzeżona w (warstwa: path:line) | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Nowa notatka musi przejść sprawdzenie pól: pierwsze pole niepuste (`EMPTY`), cloze w notatce cloze (`MISSING_CLOZE`), brak cloze poza typem cloze (`NOTETYPE_NOT_CLOZE`) i poza polem cloze (`FIELD_NOT_CLOZE`). Dla image occlusion inny komunikat. | app: `app/NoteFieldsCheckResult.kt:36-62` (mapuje `NoteFieldsCheckResponse.State`); logika: **backend, poza repo** przez `lib/Note.kt:258` `col.backend.noteFieldsCheck(...)`. Wywołania: `app/NoteEditorFragment.kt:1361-1369`, `app/instantnoteeditor/InstantEditorViewModel.kt:139-142`. Testy: `test/NoteEditorTest.kt:126` (`errorSavingNoteWithNoFirstFieldDisplaysNoFirstField`), `:268` (`clozeNoteWithNoClozeDeletionsDoesNotSave`), `:293` (`clozeNoteWithClozeInWrongFieldDoesNotSave`). | Dodawanie w `NoteEditorFragment` i w `InstantNoteEditor`. **Nie**: edycja w `NoteEditorFragment` (`:1371-1423`), image occlusion (`app/pages/PostRequestHandler.kt:168-177` → `addImageOcclusionNoteRaw`), find & replace (`app/browser/CardBrowserViewModel.kt:1670-1689`), ContentProvider (`app/provider/CardContentProvider.kt:935`, `:984`, inny agent). | soft | named error (snackbar z tłumaczeniem `TR.adding…`, `app/NoteEditorFragment.kt:494-503`; ostrzeżenie w `InstantNoteEditorActivity.kt:404-421`) |
| Duplikat pierwszego pola nie blokuje zapisu — tylko oznaczenie wizualne. | app: `app/NoteFieldsCheckResult.kt:41-42` (`NORMAL, DUPLICATE -> Success`); UI: `app/NoteEditorFragment.kt:2194-2210` (`setDupeStyle`). | wszystkie ścieżki dodawania | evidence: brak blokady (reguła „ostrzeżenie”) | — |
| Brak cloze w notatce cloze można świadomie zatwierdzić („Save mimo to”). | UI: `app/NoteEditorFragment.kt:494-516` (`noClozeDialog` → `saveNoteWithProgress()` bez ponownego sprawdzenia); `app/instantnoteeditor/InstantNoteEditorActivity.kt:500-501`, `:527-535` (`skipClozeCheck = true`) → `InstantEditorViewModel.kt:134-136` pomija **całe** sprawdzenie. | oba edytory | soft (świadome obejście, tylko dla `MISSING_CLOZE`) | — |
| Nowa notatka nie trafia do talii filtrowanej: wybór talii filtrowanej zastępowany domyślną. | app: `app/NoteEditorFragment.kt:801-804` (`deck.isFiltered` → `defaults.deckId`), `:819` (`allowFiltered = false`); `app/instantnoteeditor/InstantEditorViewModel.kt:94-103` (→ `decks.getDefault()`), `InstantNoteEditorActivity.kt:219`. Test: `test/NoteEditorTest.kt:876`. Dokumentacja wyjątku: `lib/Collection.kt:712-715` („card generation needs a fallback and Default is missing or filtered”, **backend, poza repo**). | oba edytory; ContentProvider ma własny strażnik (`app/provider/CardContentProvider.kt:903`, inny agent) | hard (app) w ekranach; backend dla fallbacku | silently corrects (podmiana talii) |
| Edytowana karta w talii filtrowanej zachowuje talię macierzystą (`oDid`), inaczej `DEFAULT_DECK_ID`. | app: `app/NoteEditorFragment.kt:806-813`; `lib/Card.kt:248` (`currentDeckId() = oDid.ifZero { did }`). Testy: `test/NoteEditorTest.kt:920`, `:969`. | edycja | hard (app) | silently corrects |
| Zmiana talii w edycji przenosi wszystkie karty przekazane przez wywołującego (rodzeństwo), inaczej tylko bieżącą kartę. | app: `app/NoteEditorFragment.kt:1437-1444` (`getAffectedCards`), `:1379`. Test: `test/NoteEditorTest.kt:1189`. | edycja | hard (app) | — |
| Jeden zapis naraz (wielokrotne kliknięcia ignorowane). | app: `app/NoteEditorFragment.kt:1325-1331` (`saveNoteJob?.isActive`), `:1361` (`addNoteJob = RunOnlyOnce`, `app/utils/OnlyOnce.kt`); `InstantNoteEditorActivity.kt:392-402` (`isSaveIgnored`). | oba edytory | client-only | logs and continues (`Timber.i`) |
| Wyjście z niezapisanymi zmianami wymaga potwierdzenia odrzucenia. | UI: `app/NoteEditorFragment.kt:1753-1769` (`hasUnsavedChanges` → `DiscardChangesDialog`); `:1204-1245`. Testy: `test/NoteEditorTest.kt:1051-1167`. | edytor notatek | client-only (stan na kliencie z natury) | — |

### B. Talie: tworzenie, zmiana nazwy, usuwanie, filtrowane

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Nazwa talii nie może być pusta. | lib: `lib/Decks.kt:741` (`isValidDeckName = trim().isNotEmpty()`); UI: `ac/dialogs/CreateDeckDialog.kt:141-145`; app: `:193-206`, `:242-246`; podtalia: `lib/Decks.kt:685-698` (`getSubdeckName` null dla pustej/samych cudzysłowów). Test: `test/dialogs/CreateDeckDialogTest.kt:246`, `:485`. | create, rename, subdeck w `CreateDeckDialog` | hard (app) w tym dialogu; dalsza normalizacja **backend, poza repo** | named error (`invalid_deck_name` snackbar/toast) |
| Nazwa talii musi być unikalna (poza własną przy rename). | UI: `ac/dialogs/CreateDeckDialog.kt:146-151` (przycisk wyłączony, `error_name_exists`). Testy: `CreateDeckDialogTest.kt:348`, `:617`, `:629`. | tylko przycisk dialogu | soft: `createDeck(name)` (`:193`) woła `decks.id(name)`, które **zwraca istniejącą talię** (`lib/Decks.kt:123-131`) zamiast błędu | silently corrects (inference: komunikat „deck_created” mimo braku nowej talii) |
| Nie można utworzyć podtalii pod talią filtrowaną. | backend, poza repo: `BackendDeckIsFilteredException` łapany w `ac/dialogs/CreateDeckDialog.kt:216` i `:257` (rename); UI: opcja `CREATE_SUBDECK` ukryta dla filtrowanych `app/contextmenu/DeckPickerMenuContentProvider.kt:94-96`. Testy: `CreateDeckDialogTest.kt:113`, `:152`. | create, rename | hard (backend) + client-only ukrycie | named error (zlokalizowany komunikat backendu) |
| Usunięcie talii usuwa poddrzewo i karty; wybrana talia przechodzi na sąsiednią widoczną (pusta `Default` ukryta). | app: `app/deckpicker/DeckDeletion.kt:26-50`; `app/deckpicker/DeckPickerViewModel.kt:274-295`. Testy: `test/deckpicker/DeckDeletionTest.kt:28-151`. | wszystkie ścieżki usuwania z listy talii | hard (app) | — |
| Potwierdzenie usunięcia talii. | UI: `app/dialogs/DeckPickerConfirmDeleteDeckDialog.kt` (tylko przez `requestDeleteDeckConfirmation`, `app/deckpicker/DeckPickerViewModel.kt:241-254`, wywołane wyłącznie klawiszem DEL w trybie dzielonym `app/DeckPicker.kt:1871`). | **bez potwierdzenia**: menu kontekstowe `app/DeckPicker.kt:1104-1113`, menu paska `:1584-1586`, Shift+DEL `:1866-1867`; każda z cofnięciem w snackbarze `:844-849` | soft | — |
| Talia `Default` — reguła usuwania. | brak strażnika w Kotlinie: `DELETE_DECK` zawsze w menu (`DeckPickerMenuContentProvider.kt:112`). Test: `DeckDeletionTest.kt:142` („falls back to Default”). | — | unknown (**backend, poza repo**) | — |
| Dla talii filtrowanej: tylko przebuduj/opróżnij; brak podtalii, custom study, opisu. Opcje talii ukryte w starym recenzencie. | UI: `app/contextmenu/DeckPickerMenuContentProvider.kt:82-112`; `app/Reviewer.kt:1359-1361`. | menu | client-only | — |

### C. Typy notatek, pola, szablony kart

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Typ notatki musi mieć ≥1 pole (nie usuwa się ostatniego). | UI/app: `app/NoteTypeFieldEditor.kt:387-390` i ponownie `:227-232` (`fieldsLabels.size < 2`, `toast_last_field`). | edytor pól | client-only w repo; backend unknown | named error (toast) |
| Nazwa pola niepusta i unikalna w typie. | app: `app/NoteTypeFieldEditor.kt:295-321` (`uniqueName`: usuwa `\n\r{}:"` i wiodące `#^/` spacje; `toast_empty_name`, `toast_duplicate_field`), `:214-218`. | dodawanie (nazwa oczyszczona), zmiana nazwy (**zapis surowego tekstu** `:563-570`) | soft (inference: test unikalności na nazwie oczyszczonej, zapis surowej; końcowa normalizacja **backend, poza repo**) | named error (toast) |
| Zmiana schematu (dodaj/usuń/przesuń pole, pole sortowania, dodaj/usuń/przesuń szablon, usuń typ notatki, zmiana typu notatki) wymaga zgody na pełną (jednokierunkową) synchronizację, jeśli schemat nie jest już zmieniony. | lib: `lib/Collection.kt:389-400` (`modSchema(check)` rzuca `ConfirmModSchemaException`); app: `app/NoteTypeFieldEditor.kt:338-348`, `:392-405`, `:519-531`, `:579-585`; `app/CardTemplateEditor.kt:1608-1631` (`executeWithSyncCheck`), `:1051`; `app/sync/SchemaChanges.kt:29-46` (`launchCatchingRequiringOneWaySync`), `:82-99` (`userAcceptsSchemaChange`); `app/notetype/ManageNotetypes.kt:124-131`, `:333-338`. Testy: `test/NoteTypeFieldEditorRecreationTest.kt:74-120`, `test/CardTemplateRepositionTest.kt:240`. | edytor pól, edytor szablonów, menedżer typów, `ChangeNoteTypeDialog` | soft — route WebView `"changeNotetype"` bez dialogu (`app/pages/PostRequestHandler.kt:117`) | named error → dialog `full_sync_confirmation` |
| Zmiana nazwy pola nie wymaga zgody na pełną synchronizację. | `app/NoteTypeFieldEditor.kt:563-571` nie woła `modSchema`; `lib/Notetypes.kt:358-365`, `:411-418`. | rename | evidence: brak strażnika; handler `ConfirmModSchemaException` w `:452-468` nieosiągalny (inference) | — |
| Typ notatki musi mieć ≥1 szablon karty. | UI: `app/CardTemplateEditor.kt:1119-1123` (`templateCount < 2`, `card_template_editor_cant_delete`); stan `CantDeleteLastTemplate` `:325-326`. | edytor szablonów | client-only w repo | named error (dialog) |
| Nie można usunąć szablonu, jeśli jakaś notatka zostałaby bez kart (osierocona). | app: `app/CardTemplateEditor.kt:1125-1128`, `:1473-1494` (`deletionWouldOrphanNote` → `notetypes.getCardIdsForNoteType`). Testy: `test/CardTemplateEditorTest.kt:377`, `:475`. | edytor szablonów (uwzględnia oczekujące usunięcia, nie oczekujące dodania — komentarz `:1487-1490`) | hard (app) w ekranie | named error (`orphan_note_message`) |
| Usunięcie/dodanie szablonu wymaga potwierdzenia z liczbą dotkniętych kart. | UI: `app/CardTemplateEditor.kt:1131-1139`, `:1538-1563`, `:1162-1173`, `:1570-1594`. | edytor szablonów | client-only | — |
| Typy cloze/image occlusion nie dostają nowych szablonów. | app: `app/CardTemplateEditor.kt:1163-1166` (`isCloze` → `Timber.w`, return); `:1090-1094`. | dodawanie szablonu | client-only | logs and continues |
| Nazwa typu karty niepusta i unikalna bez względu na wielkość liter. | UI: `app/notetype/RenameCardTypeDialog.kt:44-51`; `app/notetype/CardTypeName.kt` (`equals` ignoreCase). | rename typu karty | client-only | named error (`error_name_exists`) |
| Pozycja pola/szablonu w zakresie 1..n. | UI: `app/NoteTypeFieldEditor.kt:509`; `app/notetype/RepositionCardTemplateDialog.kt` (walidator `number < 1 || number > numberOfTemplates`). | reposition | client-only | przycisk wyłączony |
| Nie usuwa się ostatniego typu notatki. | app: `app/notetype/ManageNoteTypesViewModel.kt:190-193` (`noteTypes.size <= 1` → `UserMessage.DeletingLastModel`). Test: `test/notetype/ManageNoteTypesViewModelTest.kt:287`. | **tylko** pojedyncze `delete`; `deleteSelectedNoteTypes` (`:300-345`) bez tego sprawdzenia | soft (bypass: zaznacz wszystkie i usuń) — zachowanie backendu unknown | named error (toast `toast_last_model`) |
| Nazwa typu notatki — unikalność. | lib: `lib/Notetypes.kt:222-230` (`ensureNameUnique` dopisuje sufiks); rename w `app/notetype/ManageNoteTypesViewModel.kt:391-401` → `updateNotetype` | rename/add w menedżerze | **backend, poza repo** / silently corrects w legacy | generic error (`ReportableException`) |

### D. Zmiana typu notatki

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Zmiana typu dotyczy niepustej listy różnych notatek tego samego typu. | app: `app/dialogs/ChangeNoteTypeViewModel.kt:108-112` (`require`); przeglądarka: `app/browser/CardBrowserViewModel.kt:413-424`, `:1932-1937` (`allOfSameNoteType`), UI `app/browser/CardBrowserFragment.kt:1347-1349`. | przeglądarka, edytor (jedna notatka `app/NoteEditorFragment.kt:1491-1496`) | hard (app) dla niepustości; „ten sam typ” tylko w przeglądarce (ViewModel bierze typ pierwszej notatki `:281`) | named error (`different_note_types_selected`) |
| Mapowanie szablonów tylko regular→regular; z/do cloze tylko pola. | app: `app/dialogs/ChangeNoteTypeViewModel.kt:175-187`, `:381-385`. | dialog | hard (app) | — |
| Brak zmian = błąd „no changes”. | app: `app/dialogs/ChangeNoteTypeViewModel.kt:388-394` (`ChangeNoteTypeException(NO_CHANGES)`); UI `ChangeNoteTypeDialog.kt:709-711`. | dialog | hard (app) | named error |

### E. Akcje na kartach (recenzent, przeglądarka, podgląd)

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Usunięcie notatki z recenzenta wymaga potwierdzenia. | UI: `app/AbstractFlashcardViewer.kt:810-832`, `:1720-1721`, `app/Reviewer.kt:824`. | stary recenzent | soft: nowy recenzent usuwa bez dialogu (`app/ui/windows/reviewer/ReviewerViewModel.kt:350-357`, `:729`); przeglądarka bez dialogu (`app/browser/CardBrowserFragment.kt:1813-1819`, VM `CardBrowserViewModel.kt:893-907`) | — (wszędzie cofnięcie w snackbarze) |
| Zmiana talii z przeglądarki nie pozwala wybrać talii filtrowanej ani „wszystkich”. | UI: `app/browser/CardBrowserFragment.kt:1669-1680` (`allowFiltered = false`). | przeglądarka | client-only (ViewModel `moveSelectedCardsToDeck` `CardBrowserViewModel.kt:1463-1471` przyjmuje dowolne `deckId`; backend unknown) | — |
| Przestawić (reposition) można tylko karty nowe (`type == New` lub `queue == New`). | app: `app/browser/CardBrowserViewModel.kt:1881` (`canRepositionCard`), `:1227-1245` (podział, `NoRepositionableCardsError`), UI `CardBrowserFragment.kt:1781-1791` (`reposition_card_not_new_error`). Zapis `:1283-1300` wysyła **wszystkie** zaznaczone ID → filtr w **backend, poza repo**, asertowany: `test/browser/CardBrowserViewModelTest.kt:1339` („only new cards should be repositioned”, count 1). | przeglądarka | hard (backend) + client pre-check | named error (dialog) gdy żadna karta nowa |
| Akcje zaznaczenia (suspend/bury/mark): jeśli wszystkie już mają stan → zdejmij, inaczej nałóż na wszystkie. | app: `app/browser/CardBrowserViewModel.kt:1161-1167`, `:1199-1210`, `:877-883`. | przeglądarka | hard (app) | — |
| Akcje masowe dostępne tylko przy zaznaczeniu; edycja notatki i informacje o karcie tylko dla jednego wiersza. | UI: `app/browser/CardBrowserFragment.kt:867-917`, `:837-839`; VM `:1153-1156` (`hasSelectedAnyRows`), `:1184-1187`. | przeglądarka | client-only (VM sprawdza niepustość dla suspend/bury) | logs and continues |
| Opcja „zawieś/zakop notatkę” pokazywana tylko, gdy istnieje rodzeństwo, którego dotyczy. | UI: `app/Reviewer.kt:1365-1372`, `:2096-2120`; nowy: `ReviewerViewModel.kt:94-95`, `:607-608`, `app/servicelayer/NoteService.kt:193-209`, `ReviewerMenu.kt:74-105`. | menu | client-only (akcja `SUSPEND_NOTE`/`BURY_NOTE` z klawisza/gestu nie sprawdza flagi — `ReviewerViewModel.kt:788-799`, inference) | — |
| Ustal termin (set due date): dzień ≥ 0; zakres start ≥ 0 i start ≤ end; czekaj na status FSRS. | app: `app/scheduling/SetDueDateViewModel.kt:172-193`, `:224-229`. | przeglądarka, recenzent | hard (app) przed wysłaniem | null (brak operacji) |

### F. Odpowiedź i ocena

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Ocena tylko po pokazaniu odpowiedzi (stary recenzent: przycisk oceny najpierw odwraca kartę). | UI: `app/AbstractFlashcardViewer.kt:1087-1093` (`flipOrAnswerCard`), `:1676-1694`. Nowy: wiązanie klawisza ze stroną karty `ReviewerViewModel.kt:793-797`; `answerCardInternal` (`:525-545`) sam nie sprawdza `showingAnswer` (inference). | oba recenzenty | client-only | — |
| Jedna odpowiedź naraz. | app: `app/AbstractFlashcardViewer.kt:857-861` (`preventSimultaneousExecutions(ANSWER_CARD)`, `inAnswer`); nowy `ReviewerViewModel.kt:721` (`actionsMutex`), `:527-528` (`mutationSignal`, `queueState ?: return`). | oba | hard (app) | logs and continues (`Timber.w` w `OnlyOnce`) |
| Pijawka (leech) jest wykrywana po ocenie i komunikowana (zawieszona/nie). | app: `app/Reviewer.kt:1584-1599`; `ReviewerViewModel.kt:543-548`, `:553-560`. Reguła progu: **backend, poza repo** (`sched.stateIsLeech`). | oba | backend | named message |

### G. Custom study i talie filtrowane

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Custom study tylko dla talii widocznej i z kartami. | app: `app/dialogs/customstudy/CustomStudyViewModel.kt:51-72` (`hasCustomStudyCards`). | dialog | hard (app) | `CustomStudyInitialization.Empty` |
| Limity wejścia: zwiększenie limitu ±`DYN_MAX_SIZE` (99999, `lib/Consts.kt:118`), ≠0; zapomniane 1..`FORGOT_MAX_DAYS` (30, `CustomStudyDialog.kt:1038`); naprzód/podgląd/tagi 1..99999. | UI: `app/dialogs/customstudy/CustomStudyDialog.kt:822-866`, `:546-572`; dla FORGOT/AHEAD/PREVIEW dodatkowo wymóg pasujących kart `:603-630`. | dialog | client-only; backend zwraca błąd „No cards matched…” | named error (`maximum_value_is`, backend `BackendException` bez crash-reportu `:189-192`) |
| Dostępność opcji „zwiększ limit” zależna od kart oczekujących. | `CustomStudyDialog.kt:946-947` (`isUsable get() = true // TODO`) | — | **wyłączona** (evidence: zawsze true) | — |
| Custom study po tagach: maks. 100 tagów łącznie (włącz+wyklucz). | UI: `app/dialogs/customstudy/TagLimitFragment.kt:93-96` (blokuje); `app/dialogs/tags/TagsDialog.kt:269-285` (tylko komunikat); limit pochodzi z backendu (`TR.errors100TagsMax`). | dialog | client-only (+ backend unknown) | named error (snackbar); **po odrzuceniu `allowSubmit` nie jest przywracany** (`:83`) → przycisk OK martwy (inference) |
| Talia filtrowana: nazwa niepusta i unikalna; limit niepusty i liczbowy; budowanie zablokowane przy błędach. | app: `app/filtered/FilteredDeckOptionsViewModel.kt:90-104`, `:117-131`; `app/filtered/FilteredDeckOptionsState.kt:100-107`; UI `FilteredDeckOptionsFragment.kt:192`. | ekran opcji talii filtrowanej | client-only; zakres limitu i poprawność wyszukiwania — **backend, poza repo** (`:398-403`) | named error (pola); błąd backendu w `state.throwable` (`:275-288`) |

### H. Tagi

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Tag nie zawiera spacji: spacja (także japońska) zamieniana na separator `::`. | UI: `app/tags/TagNameInputFilter.kt` (`createTagNameInputFilter`); `app/tags/TagName.kt:63-67` (`build`: pusty → null, spacja → `_`); `app/dialogs/tags/TagsDialog.kt:345`, `:403`. | dialog tagów | client-only | silently corrects |
| Dodawany tag nie może już istnieć. | UI: `app/dialogs/tags/TagsDialog.kt:420-445` (`tag_already_exists`). | dialog tagów | client-only | przycisk wyłączony |
| Zmiana nazwy tagu: niepusta, bez pustych komponentów, zmieniona, bez kolizji; tylko gdy poddrzewo jest używane przez notatki; nie można przenieść tagu pod samego siebie. | app: `app/tags/TagInputValidation.kt:9-31` (z komentarzami `DEFECT` o różnicach Unicode z backendem `:15`, `:23-28`); `app/tags/TagTreeOperations.kt:11`, `:45` (`require(... "A tag cannot be moved under itself")`). | `ManageTagsViewModel` — **brak ekranu w `AnkiDroid/src/main` (kt+xml), który go używa** (unknown, czy osiągalne) | hard (app) | named error / `IllegalArgumentException` |

### I. Cofanie (undo)

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Cofnij/ponów tylko gdy backend raportuje dostępność. | app: `app/Undo.kt:16-30` (`undoAvailable()`/`redoAvailable()`); UI: `app/browser/CardBrowserFragment.kt:630`, `app/Reviewer.kt:1233-1240`, `app/ui/windows/reviewer/ReviewerMenu.kt:60`, `:69`. | wszystkie ekrany | hard (app) | named message (`actionsNothingToUndo`) |

### J. Ustawienia biznesowe

| reguła (inferencja) | strzeżona w | ścieżki objęte | ścisłość | obsługa błędu |
| --- | --- | --- | --- | --- |
| Limit „learn ahead” 0..999 min; początek dnia 0..23 h. | UI: `AnkiDroid/src/main/res/xml/preferences_reviewing.xml:20-30`; zapis do konfiguracji kolekcji `app/preferences/ReviewingSettingsFragment.kt:38-42`, `:52-56`, `:87-91`. | ekran ustawień | client-only | — |

## Soft and client-only rules

- **Sprawdzenie pól tylko przy dodawaniu.** Ścieżka edycji `app/NoteEditorFragment.kt:1371-1423` zapisuje `updateNote` bez `checkNoteFieldsResponse`; adnotacja `@NeedsTest("14664: 'first field must not be empty' no longer applies after saving the note")` (`:1334`) sugeruje, że to zamierzone. Inne pisarze bez sprawdzenia: find & replace (`CardBrowserViewModel.kt:1670-1689`), image occlusion (`PostRequestHandler.kt:168-177`), JS API (`app/AnkiDroidJsAPI.kt:453`, `:476`), ContentProvider (`CardContentProvider.kt:935`, `:984`) — dwa ostatnie: inny agent. Czy backend odrzuca puste pierwsze pole przy `updateNotes`/`addNote`: **unknown (backend, poza repo)**. (evidence/inference)
- **Ostatni typ notatki:** bypass przez `deleteSelectedNoteTypes` (`app/notetype/ManageNoteTypesViewModel.kt:300-345`) — brak sprawdzenia `size <= 1`. (evidence; skutek w backendzie unknown)
- **Unikalność nazwy talii:** tylko wyłączony przycisk; `createDeck` → `decks.id(name)` reużywa talię (`lib/Decks.kt:129-131`). (evidence + inference co do komunikatu)
- **Ostatnie pole / ostatni szablon / limity custom study / limity ustawień / tagi:** wyłącznie w UI. (evidence)
- **Potwierdzenia destrukcyjnych akcji niespójne:** usunięcie notatki (stary recenzent — tak; nowy recenzent i przeglądarka — nie), usunięcie talii (tylko DEL w trybie dzielonym). Wszystkie mają cofnięcie. (evidence)
- **Zmiana talii z przeglądarki:** `allowFiltered = false` tylko w dialogu wyboru. (evidence)
- **Pełna synchronizacja:** ścieżka `"changeNotetype"` w `collectionMethods` (`app/pages/PostRequestHandler.kt:117`) nie przechodzi przez `launchCatchingRequiringOneWaySync`; enum `CHANGE_NOTETYPE` (`app/pages/SvelteKitPage.kt:19`) nie jest nigdzie otwierany w `AnkiDroid/src/main` (szukano `CHANGE_NOTETYPE`) — martwa, ale otwarta trasa. (evidence/inference)

## Writers that work against a guard

- `noClozeDialog` w obu edytorach zapisuje z pominięciem sprawdzenia; w `InstantEditorViewModel.kt:134-136` flaga `skipClozeCheck` pomija **wszystkie** stany, nie tylko `MISSING_CLOZE` (dziś wywoływana tylko z dialogu cloze, `InstantNoteEditorActivity.kt:531`). (evidence)
- `ensureNameUnique` (`lib/Notetypes.kt:222-230`) „naprawia” duplikat nazwy typu notatki dopisaniem sufiksu zamiast odrzucić. (evidence)
- Edytor pól: zmiana nazwy sprawdza unikalność na tekście oczyszczonym (`NoteTypeFieldEditor.kt:295-321`), a zapisuje surowy tekst (`:563-570`). (inference)
- Edytor szablonów oznacza schemat jako zmieniony (`modSchema(check = false)`, `CardTemplateEditor.kt:1620`) już przy potwierdzeniu, zanim zmiany zostaną zapisane (`saveToDatabase`, `CardTemplateNotetype.kt:99-109`); porzucenie edycji nie cofa wymogu pełnej synchronizacji. To samo w `NoteTypeFieldEditor.kt:233`, `:244`, `:250` (oznaczenie przed operacją, która może się nie udać). (inference)
- Edycja notatki: zmiana typu notatki z poziomu edytora (`NoteEditorFragment.kt:873-875`) nie sprawdza `hasUnsavedChanges`, a po zakończeniu dialog zamyka edytor przez `closeNoteEditorAfterSave()` (`:882-886`), który zeruje flagi bez zapisu — niezapisane pola/tagi przepadają bez pytania. (inference)

## Failure handling

| miejsce | zachowanie | etykieta |
| --- | --- | --- |
| `app/NoteEditorFragment.kt:1361-1369` — `addNoteJob.launch` (`RunOnlyOnce`, `app/utils/OnlyOnce.kt`, `scope.launch` bez handlera) | wyjątek backendu z `addNote` w `saveNoteWithProgress` (`:1309-1318`) powstaje w osobnej korutynie `lifecycleScope`, poza `launchCatchingTask` z `:1330` — trafia do domyślnego handlera nieobsłużonych wyjątków | inference |
| `app/instantnoteeditor/InstantEditorViewModel.kt:152-168` | łapie każdy `Exception`, loguje, wysyła crash report, zwraca `SaveNoteResult.Failure` → dialog „spróbuj ponownie” | logs and continues + named error |
| `app/filtered/FilteredDeckOptionsViewModel.kt:406-412` (`safeGetDecksNames`) | błąd odczytu nazw talii → pusta lista → sprawdzenie unikalności nazwy talii filtrowanej po cichu wyłączone | logs and continues (finding) |
| `app/notetype/ManageNoteTypesViewModel.kt:300-345` | błędy usuwania wielu typów zbierane w `CombinedException`; pozostałe usunięte | named error (częściowy sukces) |
| `app/notetype/ManageNoteTypesViewModel.kt:154-185` (rename) | `ReportableException`; komentarz TODO o braku typowanego `CardTypeException` | generic error |
| `ac/dialogs/CreateDeckDialog.kt:261-263` | `BackendNotFoundException` przy rename (talia już nie istnieje) tylko logowany | logs and continues |
| `app/NoteTypeFieldEditor.kt:221-224`, `:416-421`, `:461-466`, `:545-548` | `ConfirmModSchemaException` „should never be thrown” — `e.log()`; przy delete/reposition zamyka aktywność | logs and continues |
| `app/browser/CardBrowserViewModel.kt:1267-1279` | błąd odczytu min/max pozycji → crash report, dialog bez zakresu; UI pokazuje `something_wrong` (`CardBrowserFragment.kt:1796`) | logs and continues |
| `app/CardTemplateEditor.kt:1176-1205` | błąd zapisu → przycisk odblokowany, wyjątek ponownie rzucony do `launchCatchingTask` (`card_template_editor_save_error`) | generic error |
| `app/dialogs/customstudy/CustomStudyDialog.kt:189-192` | `BackendException` (np. brak pasujących kart) pokazywany bez crash reportu | named error (komunikat backendu) |
| `app/CardTemplateEditor.kt:1163-1166` | dodanie szablonu do cloze — tylko `Timber.w`, brak komunikatu | swallowed (log) |

## Atomicity

| operacja | zapisy | jeden op backendu / jeden wpis cofania? | etykieta |
| --- | --- | --- | --- |
| Dodanie notatki z talią i tagami | tagi ustawiane w pamięci (`NoteEditorFragment.kt:1352`), potem `addNote(note, deckId)` (`:1314-1316`); `Prefs.lastSharedDeckId` po operacji (`:1319-1321`, SharedPreferences) | tak — jeden `addNote` | evidence |
| Edycja notatki ze zmianą talii | `setDeck` (`NoteEditorFragment.kt:1379`) **przed** `updateNote` (`:1416-1420`), dwa osobne `undoableOp` bez scalenia | nie — dwa wpisy; jeśli `updateNote` zawiedzie, talia już zmieniona (częściowy zapis) | evidence (kod) / inference (skutek) |
| Usunięcie talii + wybór sąsiedniej | `decks.remove` + `decks.select`, scalone `mergeUndoEntries` (`app/deckpicker/DeckDeletion.kt:33-49`) | jeden wpis cofania; test `DeckDeletionTest.kt:151` | evidence |
| Zmiana nazwy / przeniesienie tagu | `tags.rename` + `afterNoteUpdates`, scalone `mergeUndoEntries` (`app/tags/TagTreeOperations.kt:22-38`) | jeden wpis | evidence |
| Zmiana typu notatek | `notetypes.changeNotetypeOfNotes` w jednym `withCol` (`ChangeNoteTypeViewModel.kt:363-397`), potem `undoableOp { changes }` tylko powiadamia (`:344`) | tak | evidence |
| Zapis edytora szablonów (dodaj/usuń/przesuń/edytuj wiele szablonów) | zmiany w pamięci, jeden `notetypes.updateDict` (`CardTemplateNotetype.kt:105-107`) | tak (ale znacznik schematu ustawiany wcześniej, patrz wyżej) | evidence |
| Edycja pól typu notatki | każda operacja osobno (`modSchema` + `withCol { …Legacy }`), poza `undoableOp` (`NoteTypeFieldEditor.kt:361-385`, `:409-432`, `:536-559`, `:588-600`) | po jednym op na akcję; `modSchema` osobnym wywołaniem | evidence |
| Usunięcie wielu typów notatek | pętla, `undoableOp` per typ (`ManageNoteTypesViewModel.kt:317-326`) | nie — N wpisów, częściowy sukces | evidence |
| Reposition, suspend/bury/flag/mark masowe, find & replace, usunięcie notatek, forget, set due date, grade now | po jednym wywołaniu backendu w `undoableOp` (`CardBrowserViewModel.kt:1294-1296`, `:1161-1167`, `:1197-1211`, `:1473-1479`, `:872-884`, `:1670-1688`, `:901`; `app/scheduling/ForgetCardsDialog.kt:191-197`; `SetDueDateViewModel.kt:204`; `app/dialogs/GradeNowDialog.kt:76`) | tak | evidence |
| Odpowiedź (nowy recenzent) | `sched.answerCard(card, states, rating)` w `withCol` (obliczenie), potem `undoableOp { sched.answerCard(answer) }` (`ReviewerViewModel.kt:530-539`) | jeden zapis | evidence |
| Opróżnij / przebuduj talię filtrowaną | `decks.select` osobno, potem `emptyFilteredDeck` w `undoableOp` (`DeckPickerViewModel.kt:338-339`); przebudowa `select` + `rebuildFilteredDeck` w jednym `withCol` **bez** `undoableOp` (`:352-355`) → brak powiadomienia `ChangeManager` | dwa wywołania; rebuild bez powiadomienia (inference) | evidence |
| Custom study | `undoableOp { sched.customStudy(request) }` (`CustomStudyDialog.kt:715`), potem zapis domyślnych wartości do SharedPreferences (`:202-211`, zapis w `:204-207`) | jeden op backendu | evidence |
| Usuń puste karty | wybór ID w Kotlinie (zachowaj pierwszą kartę, jeśli notatka by zniknęła), jeden `removeCardsAndOrphanedNotes` (`DeckPickerViewModel.kt:313-331`) | tak | evidence |

## Scheduled and asynchronous work

- **Timebox:** start przy wejściu do recenzenta (`app/Reviewer.kt:745`; `ReviewerViewModel.kt:144`), sprawdzenie po każdej odpowiedzi (`Reviewer.kt:1602-1605`; nowy: `ReviewerViewModel.kt:595-598` → `timeBoxReachedFlow`). Wyzwalacz dociera do handlera. (evidence)
- **Auto-advance:** opóźnienia z konfiguracji talii (`app/ui/windows/reviewer/autoadvance/AutoAdvance.kt:74-95`, `delay(...)`), wywoływane z `ReviewerViewModel.kt:155-157`, `:228`, `:434-436`, `:477`; handler `:802`. (evidence)
- **Sprzątanie plików tymczasowych typu notatki:** `CardTemplateNotetype.clearTempNoteTypeFiles` przy zamknięciu edytora notatek (`app/NoteEditorFragment.kt:1798`) i po zapisie szablonów (`CardTemplateNotetype.kt:108`). (evidence)
- Inne harmonogramy (przypomnienia, sync, backup) — grupa silnika, nie badane.

## Unknowns

- Reguły tylko w backendzie: odrzucanie pustego pierwszego pola przy `updateNotes`; normalizacja i unikalność nazw talii/pól/typów; usuwanie talii `Default`; `setDeck` do talii filtrowanej; usunięcie ostatniego typu notatki; usunięcie ostatniego pola/szablonu przez `updateNotetype`; limity `customStudy`/`addOrUpdateFilteredDeck`; próg pijawki. Wszystkie **backend, poza repo**.
- Czy `ManageTagsViewModel` jest osiągalny z UI (szukano „ManageTags” w `AnkiDroid/src/main` *.kt/*.xml — tylko sam ViewModel i jego pomocnicy).
- Czy nieobsłużony wyjątek z `addNoteJob` (`RunOnlyOnce`) kończy aplikację — zależy od globalnego handlera (nie sprawdzano).
- Który recenzent (stary/nowy) jest domyślny — nie ustalano; reguła potwierdzenia usuwania notatki zależy od tego.

## Commands

- `sed -n`/`cat`/`grep -n` na plikach wymienionych wyżej (Read-only).
- `git ls-files 'note-editor/src/main/**' 'feature/browse/src/main/**'`, `ls` katalogów `app/`.
- `grep -rn` z wzorcami: `addNote(|updateNote(|updateNotes(|checkNoteFieldsResponse|fieldsCheck(`, `skipClozeCheck`, `userAcceptsSchemaChange|modSchema|ConfirmModSchemaException`, `CHANGE_NOTETYPE|changeNotetypeRaw`, `ManageTags`, `isBuryNoteAvailable|isSuspendNoteAvailable`, `DYN_MAX_SIZE|FORGOT_MAX_DAYS`, `undoableOp` (definicja), `launchCatchingTask` (definicja), nazwy testów `fun \`…\`` w `AnkiDroid/src/test`.
