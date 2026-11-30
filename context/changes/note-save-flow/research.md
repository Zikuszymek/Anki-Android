---
date: 2026-11-29T11:10:39+01:00
researcher: Claude Opus 5.5 (claude-opus-5-5) via /10x-research
git_commit: ef822ce15982f66f5c5cae008ae80c88dc4efa7d
branch: 10xdevs-m4
repository: Zikuszymek/Anki-Android (fork ankidroid/Anki-Android)
topic: "Przepływ zapisu notatki w edytorze: NoteEditorFragment.saveNote() → CollectionManager → libanki Collection.addNote/updateNote → granica backendu Rust"
tags: [research, codebase, note-editor, engine, libanki, review, card-browser, save-flow]
status: complete
last_updated: 2026-11-30
last_updated_by: Claude Opus 5.5 (claude-opus-5-5) via /10x-research; poprawki po przeglądzie 2026-11-30
last_updated_note: "Weryfikacja twierdzeń strukturalnych przez ast-grep 0.51.3 (sekcja 10). Korekty: martwy subskrybent CardBrowserFragment (TD-15), kotwice CardContentProvider/JsAPI/InstantEditor, NEF:240→241, zasięg wyczerpującego when; reszta potwierdzona lub doprecyzowana."
---

# Research: przepływ zapisu notatki w edytorze

**Data**: 2026-11-29T11:10:39+01:00
**Researcher**: Claude Opus 5.5 (claude-opus-5-5) via /10x-research
**Git Commit**: `ef822ce159`. Kod produktu jest identyczny z `694a1ffaef`: `git diff 694a1ffaef HEAD` po `AnkiDroid`, `libanki`, `anki-common`, `common`, `note-editor`, `api`, `gradle` jest pusty. Commity kursu (`61a970d4b0`, `ef822ce159`) dodają tylko `context/` i narzędzia.
**Branch**: `10xdevs-m4`
**Repository**: Zikuszymek/Anki-Android (fork ankidroid/Anki-Android)

**Legenda**:
- **[E] evidence**: widziane w kodzie lub historii, z anchorem `plik:linia` albo hashem commita.
- **[I] inference**: wniosek z dowodów, niezweryfikowany w runtime.
- **[U] unknown**: poza repo albo niezbadane.

**Skróty ścieżek**:
- `NEF` = `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`
- `COL` = `libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt`
- `CM` = `anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt`
- `OCN` = `anki-common/src/main/kotlin/com/ichi2/anki/observability/OpChangesNotifier.kt`
- `CH` = `anki-common/src/main/kotlin/com/ichi2/anki/CoroutineHelpers.kt`
- `A/` = `AnkiDroid/src/main/java/com/ichi2/anki/`
- `T/` = `AnkiDroid/src/test/java/com/ichi2/anki/`
- `GB` / `RB` = `GeneratedBackend.kt` / `net/ankiweb/rsdroid/Backend.kt` z jara źródeł `anki-backend-core-0.1.77-anki26.09.4-sources.jar` w cache Gradle. Te pliki nie leżą w repo.

## Dlaczego ten przepływ

Mapa (`context/map/repo-map.md`, strefa ryzyka nr 3) wskazała edytor notatek: 35,6% jego commitów to poprawki błędów, `NoteEditorFragment.kt` ma 2928 linii, a zapis notatki to jedyne miejsce, w którym użytkownik tworzy dane. Przepływ dotyka też dwóch innych obszarów z mapy: dostępu do kolekcji (`CollectionManager`, `Collection`) i odświeżania ekranów po zmianie (szyna `ChangeManager`, której graf importów nie widzi). Edytor jest też punktem nr 5 w liście „pierwszy dzień” mapy.

## Research Question

Przeanalizować przepływ zapisu notatki w edytorze w obu gałęziach (nowa notatka i edycja istniejącej). Zwrócić uwagę na obszary z `context/map/repo-map.md`: strefę ryzyka note-editor, engine oraz powiązanie review → note-editor.

Punkty wejścia:
- `NoteEditorFragment.kt` (`saveNote`, `saveNoteWithProgress`)
- `servicelayer/NoteService.kt`
- `CollectionManager.kt`
- `libanki/Collection.kt` (`addNote`, aktualizacja notatki)

Trzy równoległe wątki:
1. Trace e2e z file:line i diagramem Mermaid. Backend Rust oznaczony jako unknown.
2. Luki w testach, ze szczególnym uwzględnieniem ścieżek błędów.
3. Blast radius: graf statyczny z `context/map/evidence/3-structure.md` plus co-change z gita z 12 miesięcy, bez commitów kursu.

Tylko analiza, bez zmian w kodzie. Raport ma mieć jawne sekcje **Feature overview** i **Technical debt** oraz oddzielać evidence, inference i unknown.

## Summary

1. **Ścieżka zapisu nie przechodzi przez `NoteService`.** Obie gałęzie wołają libanki bezpośrednio przez `undoableOp`:
   - dodawanie: `NEF:1314-1316` `undoableOp { addNote(editorNote!!, destinationDeckId) }`;
   - edycja: `NEF:1416-1420` `undoableOp(this) { updateNote(...) }`.

   `undoableOp` (`OCN:24-41`) wykonuje blok w `CollectionManager.withCol` (`CM:160`), czyli w szeregowej kolejce `Dispatchers.IO.limitedParallelism(1)` (`CM:85`). Potem powiadamia subskrybentów `ChangeManager` na Main. `NoteService` edytor używa tylko do `convertToHtmlNewline` i helperów multimediów (`NEF:1213`, `:1717`, `:2658`, `:1879-1881`) **[E]**. Notatka w `change.md` („przez NoteService i CollectionManager”) jest więc w połowie nieaktualna: `CollectionManager` tak, `NoteService` nie. Pośrednio `NoteService` jednak na ścieżce jest: `saveNote()` czeka na import mediów (`NEF:1337`), a ten idzie przez `NoteService.importMediaToDirectory` (`A/noteeditor/NoteEditorMultimediaController.kt:294`) **[E]** (sekcja 10).
2. **Walidacja działa tylko przy dodawaniu.**
   - `checkNoteFieldsResponse` (`A/NoteFieldsCheckResult.kt:36-63`) woła backendowy `noteFieldsCheck` (`libanki/.../Note.kt:257-258`, `GB:2122-2130`).
   - Blokują: EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE i UNRECOGNIZED.
   - MISSING_CLOZE daje dialog „zapisz mimo to” (`NEF:498-515`).
   - DUPLICATE jest sukcesem; duplikat tylko zmienia styl pola (`NEF:2194-2212`).
   - Gałąź edycji (`NEF:1371-1425`) nie robi żadnego fields check **[E]**.
3. **Najpoważniejszy dług dotyczy obsługi błędów przy dodawaniu.** Sprawdzenie pól i zapis biegną w `addNoteJob.launch {}` (`NEF:1361`). Ten `RunOnlyOnce` wykonuje zwykłe `scope.launch` na `lifecycleScope` fragmentu (`NEF:241`, `A/utils/OnlyOnce.kt:53-64`). To zadanie obok `launchCatchingTask` (`CH:259-273`), a nie jego dziecko, więc `runCatching`/`showException` go nie obejmuje **[E]**. `BackendException` z `addNote` najpewniej trafia do domyślnego handlera nieobsłużonych wyjątków, czyli crash zamiast dialogu **[I]**. Żaden test tego nie sprawdza **[E]**. Gałąź edycji biegnie wewnątrz `launchCatchingTask`, więc jest obsłużona **[E]**.
4. **Edytor jest osadzany jako fragment tylko w dwóch miejscach**: `NoteEditorActivity` i panel split view `CardBrowser` (`A/CardBrowser.kt:415-420`). Reviewer, previewer, deck picker, widżet i intencje uruchamiają go jako aktywność przez `NoteEditorDestination`. `CardTemplateEditor` niczego nie osadza: to edytor go uruchamia (`NEF:1840-1849`) **[E]**. Zdanie mapy „osadzany w przeglądarce, reviewerze i edytorze szablonów” jest więc trafne tylko dla przeglądarki (szczegóły w Historical Context; zdanie w mapie poprawiono 2026-11-30).
5. **Istnieją cztery niezależne ścieżki dodawania lub aktualizacji notatek** i każda ma inną walidację i inne powiadamianie (szczegóły w TD-6). „Ścieżka” to osobny punkt wejścia, który sam buduje i zapisuje notatkę; miejsc wywołań `addNote`/`updateNote` jest więcej (sekcja 4):
   - edytor;
   - `InstantEditorViewModel` (`:139`, `:158`);
   - strona image occlusion przez `pages/PostRequestHandler.kt:227-245`;
   - `CardContentProvider` (`:598`, `:935`, `:984`), bez fields check i bez `undoableOp`.

   Do tego dochodzą zapisy notatki z review: `AbstractFlashcardViewer.kt:2749`, `ReviewerViewModel.kt:683`, `AnkiDroidJsAPI.kt:453`/`:476` **[E]**.
6. **Testy (Robolectric z prawdziwym backendem Rust)** pokrywają:
   - szczęśliwą ścieżkę dodawania (DECKPICKER, REVIEWER_ADD, share);
   - edycję pól i talii;
   - błędy EMPTY i MISSING_CLOZE;
   - guard podwójnego zapisu i czekanie na media, oba tylko w edycji.

   Brak testów dla: każdego wyjątku backendu, DUPLICATE, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE (test `@Ignore`), tagów, kodów wyniku i extras, podwójnego dodania oraz callerów CARDBROWSER_ADD, NOTEEDITOR (kopia) i aedict. W `androidTest` żaden test nie zapisuje notatki **[E]**.
7. **Blast radius.**
   - Graf i historia się rozjeżdżają. Statycznie `NEF` ma 99 zależności wychodzących, w tym 16 do engine, i siedzi w dużym SCC.
   - W 12 miesiącach (3468 commitów po filtrach) `NEF` zmienił się 0 razy razem z `Collection.kt`, `Note.kt`, `CollectionManager.kt`, `OpChangesNotifier.kt`, `ChangeManager.kt` i `NoteFieldsCheckResult.kt`, a raz z `NoteService.kt` (`75d9330124`).
   - Najsilniejsi partnerzy co-change: `NoteEditorTest` (20/122), `NoteEditorMultimediaController` (confidence 0,67 od strony partnera), `NoteEditorActivity` (0,44) i `NoteEditorDestination` (0,41) **[E]**.
   - Najdroższe sprzężenia są behawioralne i dla jdeps niewidoczne: protokół `setResult`/`EXTRA_*` (stałe `const val` są inline'owane) i subskrybenci `ChangeManager` **[E]/[I]**.
8. **Weryfikacja ast-grep (sekcja 10)** objęła 40 twierdzeń strukturalnych:
   - 27 potwierdzonych;
   - 9 doprecyzowanych;
   - 4 obalone lub z błędnymi kotwicami, poprawione w tekście.

   Najważniejsza korekta: `CardBrowserFragment.opExecuted` nigdy nie jest wywoływany, bo fragment nie subskrybuje się do `ChangeManager` (nowy TD-15). Wcześniej raport wymieniał tę metodę jako mechanizm odświeżenia po zapisie. W przeglądarce otwartej jako osobny ekran zastępuje ją subskrypcja aktywności. W zakładce Browse na dolnym pasku nic jej nie zastępuje, więc to najpewniej realna luka w odświeżaniu listy **[I]** (pytanie 7).

## 1. Feature overview

### 1.1 Co robi funkcja

Edytor (`NEF`, 2928 linii) tworzy nową notatkę albo zapisuje zmiany w istniejącej. Tryb wybiera `NoteEditorCaller` przekazany w argumentach (`NEF:2874-2893`, rozgałęzienie `NEF:682-725`) **[E]**:

| Caller (wartość) | Tryb | Kto go ustawia |
|---|---|---|
| `NO_CALLER` (0) | zamyka aktywność (`NEF:684-687`); dla ACTION_SEND / PROCESS_TEXT / CREATE_FLASHCARD wcześniej mapowany na `NOTEEDITOR_INTENT_ADD` (`NEF:562-568`) | intencje |
| `EDIT` (1) | edycja, `addNote = false` (`NEF:689-694`) | przeglądarka (`CardBrowserViewModel.kt:400-411`), legacy reviewer (`AbstractFlashcardViewer.kt:798-807`) |
| `PREVIEWER_EDIT` (9) | edycja; `addNote` zostaje przy wartości domyślnej `false` (`NEF:300`, `:695-699`) | nowy reviewer (`ReviewerViewModel.kt:269-278`), previewer (`PreviewerViewModel.kt:161`) |
| `DECKPICKER` (3), `STUDYOPTIONS` (2), `REVIEWER_ADD` (11), `CARDBROWSER_ADD` (7), `NOTEEDITOR` (8) | dodawanie (`NEF:700-707`) | FAB deck pickera, widżet, skrót launchera, reviewer, przeglądarka (telefon), „kopiuj notatkę”. Wartości `STUDYOPTIONS` nic nie produkuje **[E]** |
| `NOTEEDITOR_INTENT_ADD` (10), `INSTANT_NOTE_EDITOR` (14) | dodawanie z tekstu intencji (`NEF:708-720`) | share/process-text, instant editor |
| `IMG_OCCLUSION` (12), `ADD_IMAGE` (13) | dodawanie IO; przycisk Save ukryty (`NEF:1518`, `:1555-1559`), zapis robi strona IO | `IntentHandler`, `IntentHandler2` |

Wartości int callera trafiają do zapisanego stanu (`NEF:550`, `:632`) i do skrótów launchera, a `fromValue` używa `.first {}` (`NEF:2892`), więc nieznana wartość rzuca wyjątek **[E]**.

### 1.2 Wyzwalacze zapisu **[E]**

| Wyzwalacz | Anchor | Uwagi |
|---|---|---|
| Przycisk Save w toolbarze (`action_save`, `res/menu/note_editor.xml:7-11`) | `NEF:1597-1603` → `launchSaveNote()` | tylko gdy `allowSaveAction()` |
| Ctrl+Enter / Ctrl+Numpad Enter | `NEF:1045-1052` | `NoteEditorActivity.kt:405-406` przekazuje klawisze do fragmentu; `CardBrowser.kt:575-596` tego nie robi, więc w panelu przeglądarki skrót prawdopodobnie nie działa **[I]** |
| Dialog braku clozy → „Save” | `NEF:505-515` | `lifecycleScope.launch { saveNoteWithProgress() }`, z pominięciem `saveNoteJob`, `addNoteJob` i `launchCatchingTask` |
| Dialog „zapisać zmiany?” w split view przeglądarki | `CardBrowser.kt:393-413` (wyzwalany z `:519-525`) | `launchCatchingTask { fragment?.saveNote(); loadNoteEditorFragment(...) }`, z pominięciem `saveNoteJob`; panel zawsze jest w trybie edycji |
| Wstecz / Up | `NEF:611-614`, `:1753-1769`, `NoteEditorActivity.kt:179-182` | **nigdy nie zapisuje**: przy niezapisanych zmianach (`NEF:1204-1245`) pokazuje `DiscardChangesDialog` (odrzuć/anuluj) |

### 1.3 Gałąź A: nowa notatka (sekwencja)

1. `launchSaveNote()` (`NEF:1325-1331`) ignoruje żądanie, gdy `saveNoteJob` jest aktywny. W przeciwnym razie uruchamia `launchCatchingTask { saveNote() }` **[E]**.
2. `saveNote()` (`NEF:1336`) najpierw czeka na import mediów (`multimediaController.awaitMediaImports()`, `NEF:1337`; `noteeditor/NoteEditorMultimediaController.kt:269-273`). Potem zapisuje mapę sticky (`NEF:1341`) **[E]**.
3. `updateField` dla każdego pola zamienia `\n` na `<br>` i zapisuje do `editorNote` (`NEF:1346-1348`, `:2656-2664`). Następnie: `checkForHanUnificationIssues()`, który tylko loguje (`NEF:1350`, `:1460-1485`), `setTagsFromStr` na `getColUnsafe` w wątku Main (`NEF:1352`) i `reloadRequired = true` **[E]**. `JSONArray tags` z `NEF:1353-1356` nie jest nigdzie używany **[E]**.
4. `addNoteJob.launch { ... }` (`NEF:1361`) wywołuje `checkNoteFieldsResponse(editorNote)`, a ono `withCol { note.fieldsCheck(this) }`, czyli `backend.noteFieldsCheck` **[E]**.
5. Przy `Failure`: `addNoteErrorMessage`, a potem `displayErrorSavingNote()`, czyli snackbar albo dialog clozy (`NEF:1363-1366`, `:494-515`) **[E]**.
6. Przy `Success`: `saveNoteWithProgress()` (`NEF:1309-1323`), czyli `withProgress(saving_facts)` i w nim `undoableOp { addNote(editorNote!!, deckId) }` z handlerem `null` **[E]**.
7. `Collection.addNote` (`COL:718-725`) wywołuje `backend.addNote(note.toBackendNote(), deckId)` (`NoteUtil.kt:8-19`; `GB:1990-2002`, `runMethodRaw(25, 1)`). Wynik ustawia `note.id = out.noteId` i zwraca `OpChangesWithCount` z liczbą wygenerowanych **kart** (KDoc `COL:712`) **[E]**.
8. `ChangeManager.notifySubscribers(changes, null)` jest wołany w `finally`, na Main, w `NonCancellable`, i tylko gdy blok zwrócił wynik (`OCN:29-39`) **[E]**.
9. Dla share intent zapisuje się `Prefs.lastSharedDeckId` (`NEF:1318-1320`). Potem `onNoteAdded(count)` (`NEF:1277-1307`) **[E]**:
   - dla `NOTEEDITOR`, `NOTEEDITOR_INTENT_ADD` i aedict: `closeNoteEditor(intent)`, z `EXTRA_ID` i toastem dla intencji;
   - dla pozostałych: reset pól z zachowaniem sticky (`refreshNoteData`), snackbar `importingCardsAdded(count)`, fokus na pierwsze pole i `delegate?.onNoteSaved()`. Kod nie rozgałęzia się na `count == 0`.

### 1.4 Gałąź B: edycja istniejącej notatki (sekwencja)

1. Kroki 1–2 jak w A. Wyjątek: dialog przeglądarki woła `saveNote()` bezpośrednio (`CardBrowser.kt:404`) **[E]**.
2. Jeśli `currentEditedCard.currentDeckId() != deckId`, wykonuje się `undoableOp(this) { setDeck(getAffectedCards(), deckId) }`, gdzie `getAffectedCards` (`NEF:1437-1444`) zwraca karty z argumentów albo bieżącą kartę. Potem przeładowanie karty i `editorNote` z `getColUnsafe` w wątku Main (`NEF:1375-1390`) **[E]**.
3. Pętla `updateField` i porównanie tagów dają `modified` (`NEF:1392-1402`). Gdy `!modified`, wykonuje się `closeNoteEditor()` i `return` (`NEF:1404-1407`) **[E]**.
4. `setTagsFromStr`, `changed = true` (`NEF:1409-1410`) **[E]**.
5. `if (caller == PREVIEWER_EDIT || caller == EDIT)`: `withProgress { undoableOp(this) { updateNote(currentEditedCard!!.note(this)) } }` (`NEF:1415-1421`). `COL:665-668` przechodzi do `backend.updateNotes(listOf(note.toBackendNote()), skipUndoEntry = false)` (`GB:2043-2055`, `runMethodRaw(25, 5)`) **[E]**. Gałąź edycji uruchamiają tylko te dwa callery (tabela 1.1), więc w obecnym kodzie warunek jest zawsze prawdziwy **[I]**.
6. `closeNoteEditorAfterSave()` (`NEF:1446-1450`) przechodzi do `closeNoteEditor()` (`NEF:1771-1823`) **[E]**:
   - `RESULT_OK` wtedy i tylko wtedy, gdy `changed`;
   - extras `EXTRA_RELOAD_REQUIRED` i `EXTRA_NOTE_CHANGED`;
   - `setResult` na aktywności hosta;
   - `finish()` / `finishWithAnimation`, z wyjątkiem panelu przeglądarki (`inCardBrowserActivity`, `NEF:1801-1804`).

### 1.5 Diagram

```mermaid
sequenceDiagram
    actor U as Użytkownik
    participant H as Host (NoteEditorActivity / CardBrowser)
    participant F as NoteEditorFragment
    participant V as checkNoteFieldsResponse
    participant Q as undoableOp + withCol (szeregowa kolejka IO)
    participant C as libanki Collection / Note
    participant B as rsdroid GeneratedBackend + JNI
    participant R as Rust backend (unknown)
    participant S as ChangeManager subscribers

    U->>F: action_save / Ctrl+Enter
    F->>F: launchSaveNote (guard saveNoteJob) → launchCatchingTask { saveNote }
    F->>F: awaitMediaImports, saveToggleStickyMap
    alt A: addNote == true
        F->>F: updateField×n, setTagsFromStr (getColUnsafe, Main)
        F->>F: addNoteJob.launch (RunOnlyOnce = lifecycleScope.launch, POZA runCatching)
        F->>V: checkNoteFieldsResponse(editorNote)
        V->>Q: withCol { note.fieldsCheck }
        Q->>C: Note.fieldsCheck → toBackendNote
        C->>B: noteFieldsCheck(anki.notes.Note) runMethodRaw(25,11)
        B->>R: NativeMethods.runMethodRaw
        R-->>B: NoteFieldsCheckResponse
        B-->>V: State
        alt EMPTY / NOTETYPE_NOT_CLOZE / FIELD_NOT_CLOZE / UNRECOGNIZED
            V-->>F: Failure(msg)
            F->>U: snackbar (zapis zablokowany)
        else MISSING_CLOZE
            V-->>F: Failure(msg)
            F->>U: AlertDialog — „Save” → saveNoteWithProgress (bez guardów)
        else NORMAL / DUPLICATE
            V-->>F: Success
            F->>Q: withProgress + undoableOp(handler=null) { addNote(note, deckId) }
            Q->>C: Collection.addNote
            C->>B: addNote(AddNoteRequest) runMethodRaw(25,1)
            B->>R: NativeMethods.runMethodRaw
            R-->>B: AddNoteResponse | BackendError
            B-->>C: AddNoteResponse | throw BackendException (nieobsłużony → crash [I])
            C-->>Q: OpChangesWithCount (note.id ustawione)
            Q->>S: notifySubscribers(changes, null) — Main, NonCancellable
            Q-->>F: changes
            alt NOTEEDITOR / NOTEEDITOR_INTENT_ADD / aedict
                F->>H: setResult(RESULT_OK, extras) + finish
            else pozostałe callery dodawania
                F->>U: reset pól (sticky), snackbar „dodano N kart”
                F->>H: delegate.onNoteSaved (odśwież panel podglądu)
            end
        end
    else B: addNote == false (EDIT / PREVIEWER_EDIT)
        opt zmieniona talia
            F->>Q: undoableOp(F) { setDeck(cardIds, deckId) }
            Q->>B: setDeck(SetDeckRequest)
            B->>R: runMethodRaw
            Q->>S: notifySubscribers(changes, F)
        end
        F->>F: updateField×n + diff tagów → modified
        alt !modified
            F->>H: closeNoteEditor (RESULT_CANCELED, chyba że changed)
        else modified
            F->>Q: withProgress + undoableOp(F) { updateNote(card.note) }
            Q->>C: Collection.updateNote
            C->>B: updateNotes(UpdateNotesRequest) runMethodRaw(25,5)
            B->>R: runMethodRaw
            R-->>B: OpChanges | BackendError
            Q->>S: notifySubscribers(changes, F)
            F->>H: setResult(RESULT_OK, EXTRA_RELOAD_REQUIRED/EXTRA_NOTE_CHANGED) + finish (nie w panelu przeglądarki)
        end
        Note over F: BackendException tutaj łapie launchCatchingTask → dialog błędu + crash report
    end
    S-->>H: opExecuted → przeglądarka re-search, reviewer/previewer reload
```

### 1.6 Granica backendu Rust

- **[E]** Wywołania przechodzą przez wygenerowany `GeneratedBackend` z artefaktu `io.github.david-allison:anki-backend-*` w wersji `0.1.77-anki26.09.4` (`gradle/libs.versions.toml:78`, `:197-199`; podpięcie w `buildSrc/.../BackendDependencies.kt:30-47` i `AnkiDroid/build.gradle.kts:796-812`; `local_backend=true` przełącza na `../Anki-Android-Backend`). `Backend.runMethodRaw` (`RB:139-146`) woła JNI `NativeMethods.runMethodRaw` pod read lockiem (`RB:152-156`). `unpackResult` rzuca `BackendException.fromError(...)` (`RB:306-319`).
- **[E]** Przez granicę przechodzą:

  | Wywołanie | Request | Response |
  |---|---|---|
  | `addNote` | `anki.notes.AddNoteRequest` | `AddNoteResponse` (`noteId`, `OpChangesWithCount`) |
  | `updateNotes` | `UpdateNotesRequest` | `anki.collection.OpChanges` |
  | `noteFieldsCheck` | `anki.notes.Note` | `NoteFieldsCheckResponse.State` |
  | `defaultsForAdding` | – | `DeckAndNotetype` |
  | `setDeck` | `anki.cards.SetDeckRequest` | `OpChangesWithCount` |
- **[U]** Strona Rust jest nieznana:
  - jak wykrywane są duplikaty i puste pola;
  - czy `updateNotes` odrzuca notatkę z pustym pierwszym polem;
  - jakie flagi `OpChanges` ustawia `add_note`;
  - jak zapisywane są wpisy undo (strona Kotlin undo nie prowadzi);
  - efekty uboczne na `defaultsForAdding` / `defaultDeckForNoteType`.

  W repo są tylko twierdzenia KDoc (`COL:705-716`): `@throws BackendInvalidInputException` przy braku typu notatki, złej liczbie pól albo braku talii Default; `@throws BackendFatalError` przy `note.id != 0`.

## Detailed Findings

### 2. Walidacja pól

| Stan backendu | Wynik (`NoteFieldsCheckResult.kt:40-62`) | Komunikat | UI |
|---|---|---|---|
| NORMAL, DUPLICATE | `Success` | – | zapis |
| EMPTY | `Failure` | `addingTheFirstFieldIsEmpty`, a dla IO `notetypesNoOcclusionCreated2` | snackbar, blokuje |
| MISSING_CLOZE | `Failure` | `addingYouHaveAClozeDeletionNote` | dialog z „Save” (`NEF:498-515`) |
| NOTETYPE_NOT_CLOZE | `Failure` | `addingClozeOutsideClozeNotetype` | snackbar, blokuje |
| FIELD_NOT_CLOZE | `Failure` | `addingClozeOutsideClozeField` | snackbar, blokuje |
| UNRECOGNIZED | `Failure(null)` | `something_wrong` (`NEF:1364`) | snackbar, blokuje |

- **[E]** `when` po enumie backendu jest wyczerpujący i jest wyrażeniem (`return when`, `NoteFieldsCheckResult.kt:40`). To jedyny `when` po `NoteFieldsCheckResponse.State` w kodzie produkcyjnym. Poza nim stan pojawia się tylko w `NEF:2205`, w porównaniu z `DUPLICATE`. `InstantEditorViewModel.kt:139-142` konsumuje zapieczętowany `NoteFieldsCheckResult` (`is Failure`). Nowy stan w backendzie oznacza więc błąd kompilacji tylko w `NoteFieldsCheckResult.kt` **[I]**. Poprzednia wersja raportu mówiła też o `InstantEditorViewModel.kt:139`, co było błędem (sekcja 10).
- **[E]** Styl duplikatu (`NEF:2194-2212`) liczy się przy każdej edycji pierwszego pola (`NEF:2815-2817`) i przy zmianie typu (`NEF:2723`). Podmienia pole 0, woła `editorNote.fieldsCheck(getColUnsafe)` **synchronicznie w wątku Main** i przywraca wartość. Komentarz „1 is empty, 2 is dupe” (`NEF:2202`) jest nieaktualny.
- **[E]** Gałąź `snackbarErrorText`, która nie korzysta z `addNoteErrorMessage` (`NEF:528-529`), jest z tego call site'u nieosiągalna, bo `NEF:1364` zawsze ustawia komunikat **[I]**.

### 3. Talia i typ notatki

- **Dodawanie** (`NEF:786-805`) **[E]**:
  - `col.defaultsForAdding()` (`COL:797-800`);
  - typ: przywrócony `selectedNoteTypeId`, jeśli wciąż istnieje, w przeciwnym razie z defaults;
  - talia: przywrócone `deckId`, potem `EXTRA_DID`, potem `Prefs.lastSharedDeckId` (tylko share intent w trybie „bieżąca talia”); gdy brak talii albo jest filtrowana, `defaults.deckId`.

  `editorNote` powstaje z `Note.fromNotetypeId`, czyli `backend.newNote` (`NEF:2250`, `Note.kt:60-66`). Ten kod (`val defaults = col.defaultsForAdding()`) wszedł w `03c859a462` (2026-10-12, „do not persist 'type' until saving”).
- **Zmiana typu przed zapisem** (tylko dodawanie): `changeNoteType` (`NEF:2706-2724`) ustawia talię na `defaultDeckForNoteType` (`COL:815-824`) i buduje nową notatkę **[E]**. Jak przenoszone są wartości pól (`populateEditFields`), nie przeczytano **[U]**.
- **Edycja**: `deckId` to `did` karty albo `oDid`/Default dla talii filtrowanej (`NEF:806-815`). Spinner typu otwiera `ChangeNoteTypeDialog` (`NEF:873-878`). Jego wynik ustawia `reloadRequired` i woła `closeNoteEditorAfterSave()` bez zapisu pól (`NEF:879-886`) **[E]**, więc niezapisane edycje pól prawdopodobnie przepadają **[I]**.
- **Wybór talii**: tap albo Ctrl+D, potem `startDeckSelection`, potem `onDeckSelected` (`NEF:477-484`, `:816-821`, `:1053-1063`) **[E]**.

### 4. Zapis i warstwa engine (`CollectionManager` / libanki)

- **[E]** `withCol` (`CM:160-181`) → `withQueue` → `withContext(queue)` (`CM:129-144`). W ścieżce zapisu jest 6 dostępów przez `getColUnsafe` (`CM:477-483`) w wątku Main: `NEF:1352`, `:1382`, `:1384`, `:1399`, `:1409`, `:2203`. W całym pliku `getColUnsafe` występuje 24 razy.
- **[E]** `undoableOp` wymaga, żeby blok zwracał podtyp `OpChanges`. W przeciwnym razie `ChangeManager` rzuca wyjątek w runtime (KDoc `OCN:19-22`, `ChangeManager.kt:185-196`). Gdy blok rzuci, nikt nie jest powiadamiany, bo `changes` zostaje `null` (`OCN:28-39`).
- **[E]** Handler w `notifySubscribers`: przy `addNote` jest `null` (`NEF:1314`), przy `setDeck` i `updateNote` to fragment (`NEF:1379`, `:1417`). `CardBrowser.opExecuted` klasyfikuje `handler is NoteEditorFragment` jako `Origin.NOTE_EDITOR`, a resztę jako `EXTERNAL` (`CardBrowser.kt:660-672`).
- **[E]** Inni wołający kontraktu libanki (poza edytorem):
  - `addNote`: `InstantEditorViewModel.kt:158`, `CardContentProvider.kt:935`/`:984`, `DeveloperOptionsFragment.kt:243`;
  - `updateNote`: `NoteService.kt:172`, `AbstractFlashcardViewer.kt:2749`, `AnkiDroidJsAPI.kt:453` (`getColUnsafe.updateNote`) i `:476` (`updateNote` wewnątrz `withCol`; w `AnkiDroidJsAPI.kt` nie ma żadnego `undoableOp`, więc oba zapisy omijają `ChangeManager`), `CardContentProvider.kt:598`, `ReviewerViewModel.kt:683`;
  - `updateNotes`: `CardBrowserViewModel.kt:1395`;
  - `Collection.addNotes`: brak wołających produkcyjnych poza libanki (`AddContentApi.addNotes`, `api/.../AddContentApi.kt:102`, to osobna metoda publicznego API idąca przez ContentResolver);
  - `toBackendNote` poza libanki: tylko `CardTemplateEditor.kt:1844`.
- **[E]** Pułapka dla wyszukiwania i blast radius: obok 5 wywołań `Collection.addNote` w kodzie produkcyjnym jest 13 homonimów `addNote(...)`, czyli funkcji UI otwierających edytor. To `DeckPicker.kt:1164`, `:1802`, `:1969`, `:2334` (`viewModel.addNote`), `DeckPickerFloatingActionMenu.kt:236`, `:245`, `:260`, `:352`, `:371`, `Reviewer.kt:882`, `:1768` oraz `CardBrowserFragment.kt:773`, `:1487`. Podobnie `AddContentApi.kt:240`/`:252` (`updateNote`) to metoda publicznego API, nie libanki. ast-grep nie rozwiązuje typów, więc trafienia trzeba klasyfikować ręcznie (sekcja 10).

### 5. Powrót do UI i odświeżanie hostów (powiązanie review → note-editor)

| Host | Jak uruchamia | Jak dowiaduje się o zapisie |
|---|---|---|
| `NoteEditorActivity` | hostuje fragment (`:152`, `:158`) | delegat `onNoteSaved` przeładowuje boczny previewer (`NoteEditorActivity.kt:439-443`); jedyna implementacja `NoteEditorFragmentDelegate` (`noteeditor/NoteEditorFragmentDelegate.kt:9-23`) |
| `CardBrowser` (tablet) | hostuje fragment w `note_editor_frame` (`:415-420`) | wywołuje API fragmentu (`saveNote`, `hasUnsavedChanges`, `isEditingSameCards`, `reloadNoteFromCollection`, `:404`, `:519-523`); `opExecuted` (`:660-672`), potem `CardBrowserViewModel.handleCollectionChanged` (`:844-857`) |
| `CardBrowserFragment` (telefon) | aktywność: add `:2004-2012`, edit `:1381` | add: activity result z re-searchem (`:217-225`). Edit: **nie przez własny `opExecuted`**. Fragment implementuje `ChangeManager.Subscriber` (`:183`) i nadpisuje `opExecuted` (`:1432-1446`), ale nigdzie się nie subskrybuje: 0 wywołań `subscribe(` w pliku, a jedynym wywołującym `opExecuted` jest `ChangeManager.kt:155`. Ta metoda jest więc martwa **[E]**. Gdy fragment jest w `CardBrowser`, odświeżenie idzie przez `CardBrowser.opExecuted` (subskrypcja `CardBrowser.kt:144`). W zakładce Browse w bottom nav (`:1404-1408`) mechanizm jest nieznany **[U]** |
| Legacy `Reviewer` / `AbstractFlashcardViewer` | aktywność `EDIT` (`AFV:798-807`), `REVIEWER_ADD` (`Reviewer.kt:1140-1144`) | `EXTRA_RELOAD_REQUIRED` przez activity result → `performReload` (`AFV:326-366`); `opExecuted` → `ViewerRefresh` (`AFV:2755-2762`); `onEditedNoteChanged()` to pusta metoda (`AFV:763`), wołana w `AFV:332`, z 0 nadpisań |
| Nowy `ReviewerViewModel` / `PreviewerViewModel` | aktywność `PREVIEWER_EDIT` / `REVIEWER_ADD` bez wyniku | tylko `opExecuted` (`ReviewerViewModel.kt:816`, `PreviewerViewModel.kt:234-255`) |
| `DeckPicker` | aktywność `DECKPICKER` | `opExecuted` tylko dla `studyQueues` (`DeckPicker.kt:2634-2644`); czy `add_note` ustawia tę flagę, nie wiadomo **[U]** |

- **[E]** `EXTRA_NOTE_CHANGED` jest ustawiany (`NEF:1782`), ale w repo nikt go nie czyta: występuje tylko w `NEF:1782` i `:2863`.
- **[E]** Wniosek dla powiązania review → note-editor: 23 krawędzie z `3-structure.md:105`, `:168` to współdzielone usługi notatki (`NoteService.toggleMark`, `SoundUtils`, `LanguageHintService`, tagi), nie ścieżka zapisu edytora. Użycia `NoteService.kt` po stronie review według ast-grep:
  - `ReviewerViewModel.kt:243-244` (`toggleMark`/`isMarked`), `:607-608` (`isBuryNoteAvailable`/`isSuspendNoteAvailable`), `:572` (`MARKED_TAG`);
  - `PreviewerViewModel.kt:107-108`, `:210`;
  - legacy: `Reviewer.kt:325` (`toggleMark`, import `:128`), `Reviewer.kt:1183` i `AbstractFlashcardViewer.kt:2313` (`isMarked`). Review i edytor łączą się w runtime przez dwa protokoły:
  - legacy: activity result plus `opExecuted`;
  - nowy ekran: tylko `opExecuted`.

  Review ma też własne zapisy notatek, wymienione w punkcie 4.

### 6. Obsługa błędów i współbieżność

- **[E]** **Edycja**: `launchCatchingTask` (`CH:259-273`) → `runCatching` → `showException` (`CH:154-207`). Wynik to dialog błędu i crash report dla `BackendException`. `withProgress` rzuca dalej po zamknięciu dialogu (`CH:564-573`).
- **[E]/[I]** **Dodawanie**: zadanie `addNoteJob` jest poza `runCatching` (Summary pkt 3). W repo nie ma `CoroutineExceptionHandler` (wyszukanie `git grep CoroutineExceptionHandler` w `*.kt` poza testami nic nie zwróciło). Domyślne handlery nieobsłużonych wyjątków ustawiają `ThrowableFilterService.kt:57` i `analytics/AnalyticsExceptionHandler.kt:40`. Nie zweryfikowano, czy któryś z nich wycisza wyjątek, więc wniosek o crashu to **[I]**.
- **[E]** Guardy:
  - `saveNoteJob` (`NEF:1325-1331`, commit `e6e2a01545`, 2026-11-21);
  - `addNoteJob = RunOnlyOnce` (`NEF:241`, commit `75dd9e043a`, 2026-01-23, „crash on multiple add clicks”).

  W gałęzi dodawania `saveNote()` kończy się zaraz po `addNoteJob.launch`, więc `saveNoteJob` nie obejmuje zapisu w backendzie **[E]**. Drugie tapnięcie ponownie wykonuje `NEF:1337-1358`, czyli zmienia `editorNote` w wątku Main, podczas gdy pierwsze dodanie może serializować tę samą notatkę w kolejce IO. Możliwy wyścig **[I]**. Dotyk jest blokowany dopiero po starcie `withProgressDialog` (`CH:536`) **[E]**.
- **[E]** Przesunięcie talii i aktualizacja notatki w edycji to dwie osobne operacje backendu (`NEF:1379` i `:1416-1420`). Prawdopodobnie dają dwa kroki undo **[I]/[U]**.

### 7. Pokrycie testami

Harness **[E]**:
- `RobolectricTest` (`T/RobolectricTest.kt:88-200`) ładuje **prawdziwy backend Rust** (`RustBackendLoader.ensureSetup()`, `:480-482`; artefakt `anki-android-backend-testing`, `libs.versions.toml:199`).
- Kolekcja jest domyślnie in-memory (`:139`).
- `ChangeManager.resetForTesting()`, `throwOnShowError = true`, reguła `FailOnUnhandledExceptionRule`.
- Editor otwierany jest przez `openNoteEditorWithArgs` (`T/noteeditor/NoteEditorTestUtils.kt:19-33`) i `NoteEditorTestBuilder` (`T/NoteEditorTest.kt:1427-1476`).
- Większość testów woła `saveNote()` bezpośrednio, z pominięciem `launchSaveNote` i `allowSaveAction`. Menu albo Ctrl+Enter używają tylko `NoteEditorRepeatedSaveTest`, `NoteEditorPendingImportTest` i `NoteEditorRapidImportSaveTest`. Według ast-grep `onMenuItemSelected(RoboMenuItem(R.id.action_save))` występuje w `NoteEditorRepeatedSaveTest.kt:27`, `NoteEditorRapidImportSaveTest.kt:45` i `NoteEditorPendingImportTest.kt:53`, a Ctrl+Enter tylko w `NoteEditorRepeatedSaveTest.kt:63`.
- Wywołania `saveNote()` w testach JVM: `NoteEditorTest` 22, `NoteEditorDeckSelectionTest` 7, `CardBrowserUserActionFeedbackTest` 3, `CardBrowserTest` 2. W `androidTest` jest ich 0, co potwierdza grep.
- W inspekcji nie było mocków backendu ani `Collection`.

| Metoda / gałąź (prod) | Pokrycie | Test | Co asertuje |
|---|---|---|---|
| Dodanie, szczęśliwa ścieżka (`NEF:1344-1369`, `:1309-1322`) | tak | `T/NoteEditorTest.kt:279-289`, `:512-534`, `:942-966`; `T/NoteEditorDeckSelectionTest.kt:98-115`, `:340-361`, `:385-410` | liczniki i talie w DB |
| EMPTY (nie IO) | tak, przez getter | `T/NoteEditorTest.kt:125-135`, `:188-203`, `:228-238`; `NoteEditorDeckSelectionTest.kt:134-151` | `snackbarErrorText` / `addNoteErrorMessage`; w share: brak zapisu, `lastSharedDeckId` bez zmian |
| MISSING_CLOZE | częściowe | `T/NoteEditorTest.kt:240-253`, `:267-277` | getter i brak kart; **dialog i jego przycisk „Save” nietestowane** |
| NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE, UNRECOGNIZED, EMPTY dla IO | **nie** | FIELD_NOT_CLOZE ma `@Ignore("Not yet implemented")` (`T/NoteEditorTest.kt:291-303`) | – |
| DUPLICATE: zapis przechodzi, styl pola | **nie** | – | – |
| Wyjątek backendu w `addNote` / `setDeck` / `updateNote` | **nie** | – | – |
| Podwójny zapis: `saveNoteJob` | częściowe, tylko edycja | `T/noteeditor/NoteEditorRepeatedSaveTest.kt:22-49` | brak `finish` w trakcie, wartość w DB |
| Podwójne dodanie: `addNoteJob` / `RunOnlyOnce` | **nie** | – | – |
| `awaitMediaImports` | częściowe, tylko edycja (`PREVIEWER_EDIT`) | `T/noteeditor/NoteEditorPendingImportTest.kt:29-63`, `NoteEditorRapidImportSaveTest.kt:26-52` | media w kolekcji, `[sound:` w polu, blokada dotyku |
| Edycja: przesunięcie talii | tak | `T/NoteEditorTest.kt:1188-1216`, `:1218-1246`, `:968-987` | `did`/`oDid` w DB |
| Edycja: zmiana pól → `updateNote` | tak | `T/browser/CardBrowserUserActionFeedbackTest.kt:106-121`, `:183-224`; `T/CardBrowserTest.kt:1666-1680` | wartość pola, re-search przeglądarki |
| Edycja: `!modified` | częściowe | `CardBrowserUserActionFeedbackTest.kt:123-133` | brak komunikatu; `RESULT_CANCELED` nieasertowany |
| Tagi (dodawanie i edycja) | **nie** | – | – |
| `closeNoteEditor`: kod wyniku, extras | **nie** (tylko `RESULT_CANCELED` przy Wstecz, `T/NoteEditorTest.kt:305-317`) | – | – |
| Snackbar sukcesu, toast intencji, `EXTRA_ID`, `delegate.onNoteSaved` | **nie** | – | – |
| `lastSharedDeckId` | tak | `NoteEditorDeckSelectionTest.kt:50-66`, `:69-87`, `:98-115`, `:134-151` | deck następnego share |
| `checkForHanUnificationIssues` | **nie** | – | – |
| Callery `CARDBROWSER_ADD`, `NOTEEDITOR` (kopia), `STUDYOPTIONS`, `INSTANT_NOTE_EDITOR`, IO, aedict (zapis w edytorze) | **nie** | testy kopiowania `T/NoteEditorTest.kt:349-659` nie zapisują | – |
| `undoableOp` | tak | `T/observability/OpChangesNotifierTest.kt:26-107`; `anki-common/.../ChangeManagerTest.kt:38-151` | przekazanie handlera, anulowanie; scenariusz „blok rzuca, brak powiadomienia” nietestowany |
| libanki `addNote` | częściowe | `libanki/.../CollectionTest.kt:182-217` | liczba kart; brak testów błędów |
| libanki `updateNote` / `updateNotes` | **brak dedykowanych testów** (tylko jako helper fixture'ów, np. `AnkiTest.kt:301`) | – | – |
| `Note.fieldsCheck` DUPLICATE | słabe | `CollectionTest.kt:207-216` | tylko `!= NORMAL` |
| Odświeżenie reviewera / previewera / deck pickera po zapisie z edytora | **nie** (`AbstractFlashcardViewerTest.kt:187-235` woła `updateNote` z pominięciem edytora) | – | – |

- **[E]** Uwaga: `getNoteEditorEditingExistingBasicNote(..., DECK_LIST)` (`T/NoteEditorTest.kt:1384-1394`) mimo nazwy otwiera edytor w trybie **dodawania**.
- **[E]** `@NeedsTest` w `NEF` związane z zapisem:
  - `:1334` (#14664: „first field must not be empty” po zapisie);
  - `:400` (#17282: powrót z edytora szablonów zapisuje dalsze zmiany);
  - `:224` (#19733, treść nieznana **[U]**).

  Dwa testy komunikatów „no cards created” są zakomentowane z `@RustCleanup` (`T/NoteEditorTest.kt:205-226`). `test_fieldChecksum` w libanki ma `@Ignore` (`CollectionTest.kt:220-221`).
- **[E]** `androidTest`: `androidTest/.../NoteEditorTest.kt` to abstrakcyjny holder bez `@Test`. `NoteEditorIntentTest.kt:40` ma `@Flaky` i tylko uruchamia edytor. Żaden test instrumentalny nie zapisuje notatki.
- Wyszukiwane wzorce (w `AnkiDroid/src/test*`, `src/androidTest*`, `libanki/src/test*`, `anki-common/src/test*`, `note-editor/src/test*`): `saveNote`, `action_save`, `snackbarErrorText`, `addNoteErrorMessage`, `DUPLICATE`, `fieldsCheck`, `HanUnification`, `RunOnlyOnce`, `EXTRA_NOTE_CHANGED`, `EXTRA_RELOAD_REQUIRED`, `onNoteSaved`, `lastSharedDeckId`, `importingCardsAdded`, `@Ignore`/`@Flaky`. Brak trafienia nie dowodzi braku pokrycia.

### 8. Blast radius

**Graf statyczny** (`context/map/evidence/3-structure.md` + `context/map/.work/edges-kotlin-java.csv`, jdeps z 2026-11-28) **[E]**:
- Capability note-editor: 81 plików produkcyjnych (78 w `:AnkiDroid`, 3 w `:note-editor`), I_f 0,88 (`3-structure.md:35`).
  - Przychodzące: review 23, card-browser 7.
  - Wychodzące, poza ujściami foundations (265) i engine (98): settings 15, note-types 8, telemetry 7, storage-profiles 5 (`:48`, `:105`).
- `NoteEditorFragment.kt`: in-degree 7 (`CardBrowser`, `IntentHandler2`, `NavigationDrawerActivity`, `NoteEditorActivity`, `FieldState`, `noteeditor/NoteEditorDestination`, `NoteEditorMultimediaController`), out-degree 99 (foundations 49, note-editor 25, engine 16, note-types 5, settings 2, import-export 1, telemetry 1).
- `NEF` jest w SCC #1. Usunięcie go zmniejsza SCC z 254 do 246 plików (`.work/scc-probe.txt`).
  - Najkrótszy cykl: `NoteEditorFragment ↔ NoteEditorMultimediaController`.
  - Długi cykl: `CardTemplateEditor → AnkiActivity → DeckPicker → NavigationDrawerActivity → NoteEditorFragment → CardTemplateEditor` (`3-structure.md:154`).
- Plik note-editor, który według jdeps omija libanki przez `net.ankiweb.rsdroid.Backend` (`3-structure.md:165`), to `A/pages/viewmodel/ImageOcclusionViewModel.kt:142` (`backend.setCurrentDeck`), a nie edytor. W `NEF` i `NoteService.kt` każde użycie `Backend.` to stała `MAX_INDIVIDUAL_MEDIA_FILE_SIZE`: `NEF:2043`, `NoteService.kt:126`, `:130` (importy w `NEF:199` i `NoteService.kt:27`). Ani `backend.$M(...)`, ani `$X.backend.$M(...)` nie występuje w plikach edytora, `noteeditor/`, `multimedia/`, `instantnoteeditor/` i IO poza `ImageOcclusionViewModel.kt:142` **[E]** (ast-grep i grep).
- Sprzężenia niewidoczne dla jdeps, bo stałe `const val` są inline'owane **[E]**:
  - `AbstractFlashcardViewer.kt:360` czyta `NoteEditorFragment.EXTRA_RELOAD_REQUIRED`;
  - `PostRequestHandler.kt:243` używa `RESULT_UPDATED_IO_NOTE`.
  - Kontrola na poziomie źródeł (ast-grep): nazwę `NoteEditorFragment` ma w kodzie produkcyjnym 9 plików poza samym edytorem. To 7 zależnych z jdeps plus dokładnie te dwa, które używają tylko stałych (`AbstractFlashcardViewer.kt`, `pages/PostRequestHandler.kt`).

**Co-change** (12 miesięcy, okno `694a1ffaef --since=2025-11-29`, 3742 commity surowe, 0 merge'y) **[E]**:
- Wykluczone:
  - boty: 185;
  - podbicia wersji: 48;
  - sweepy: 41 (> 100 plików, albo 20+ plików z tematem SPDX/KDoc/ktlint, albo 30+ plików z tematem move/rename/package);
  - ścieżki `res/values-*/`.
- Zostaje 3468 commitów (3742 − 185 − 48 − 41). Mapa liczy 3498, bo jej definicje są węższe: 43 podbicia wersji i 16 commitów masowych (`context/map/evidence/1-history.md:5-6`). Wniosek o braku wspólnych zmian edytora i `Collection.kt` od tej różnicy nie zależy (sprawdzone niżej bez żadnych filtrów).
- Rename `NoteEditor.kt` → `NoteEditorFragment.kt` (`e1f7e418bd`, 2025-07-09) wypada przed oknem. Przenosiny `CollectionManager`/`ChangeManager`/`OpChangesNotifier` do `anki-common` w oknie (np. `097c7cdc6c`) zostały zszyte z bieżącymi ścieżkami.
- Skryptu nie zachowano. Najważniejszy wynik można sprawdzić bez niego (powtórzone 2026-11-30): `git log --no-merges --since=2025-11-29 694a1ffaef --format=%H -- <plik>` dla `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt` daje 131 commitów, dla `libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt` 25, a część wspólna (`comm -12` posortowanych list) to 0.

| Anchor | Commity (po filtrach) | Co-change z `NEF` |
|---|--:|--:|
| `NoteEditorFragment.kt` | 122 | – |
| `libanki/Collection.kt` | 24 | 0 |
| `CollectionManager.kt` (obie ścieżki) | 21 | 0 |
| `libanki/Note.kt` | 2 | 0 |
| `NoteService.kt` | 1 | 1 (`75d9330124`, limit rozmiaru mediów) |
| `NoteFieldsCheckResult.kt` | 0 (tylko sweep SPDX `f1e2b0e149`) | 0 |

- Top partnerzy `NEF` (support / confidence = support ÷ 122):
  - `T/NoteEditorTest.kt` 20 / 0,16;
  - `CardTemplateEditor.kt` 10 / 0,08 (głównie refaktory kluczy i motywów: `28f8f26280`, `b3d74d326c`, `38a39bf257`);
  - `AbstractFlashcardViewer.kt` 10 / 0,08;
  - `AnkiActivity.kt` 9 (sweepy);
  - `noteeditor/NoteEditorDestination.kt` 9;
  - `NoteEditorMultimediaController.kt` 8;
  - `CardBrowser.kt` 8;
  - `NoteEditorActivity.kt` 8;
  - `DeckPicker.kt` 8;
  - `res/values/02-strings.xml` 7;
  - `CardBrowserTest.kt` 6;
  - `CardBrowserFragment.kt` 6.
- Confidence od strony partnera (wspólne / commity partnera): `NoteEditorMultimediaController` 0,67, `NoteEditorActivity` 0,44, anki-common `NoteEditorDestination` 0,42, `noteeditor/NoteEditorDestination` 0,41, `pages/ImageOcclusion` 0,27, `AbstractFlashcardViewer` 0,23, `CardTemplateEditor` 0,17. Pozostali hości są poniżej 0,10: `CardBrowser` 0,08, `ReviewerFragment` 0,03, `ReviewerViewModel` 0, `ChangeManager` 0, `OpChangesNotifier` 0.
- Commity o zapisie w oknie, od najnowszego:

  | Commit | Data | Temat |
  |---|---|---|
  | `e6e2a01545` | 2026-11-21 | ignore Save while a save is running |
  | `2eb73a8476` | 2026-11-21 | wait for media imports before saving |
  | `b301a51b1a` | 2026-10-26 | shares persist a separate deck |
  | `1c0d725f42` | 2026-10-26 | stop rebuilding the editor when closing after save |
  | `a0fabe53a6` | 2026-10-24 | retain draft fields when changing note type |
  | `b39026f2ab` | 2026-10-24 | browser counts after editor changes |
  | `03c859a462` | 2026-10-12 | do not persist 'type' until saving |
  | `76f9c3008d` | 2026-10-05 | Han Unification detection |
  | `6e09bc5289` | 2026-08-29 | AddNote → Destination |
  | `6b9043b97f` | 2026-04-19 | move all sibling cards when changing deck |
  | `75dd9e043a` | 2026-01-23 | crash on multiple add clicks |
  | `0f4f87e486` | 2025-12-28 | split-pane previewer, wprowadził delegata |
  | `2648cba6f6` | 2025-12-14 | reset edit state after saving |
- Reverty:
  - PR #19680 (2025-12-04) to 7 revertów UI image occlusion w `NEF`: `cca41d51ff`, `3e89c92c3b`, `52d26155a0`, `c765b37969`, `bb283a8b89`, `f6443a8a6f`, `2c13d9c343`. Dotyczą ukrywania pól, tagów, toolbaru i selektora talii, **nie logiki zapisu**.
  - `9d40d51c00` (2025-12-11) cofa „prefer `defaultsForAdding()` over `current()`” w `NEF`, `CardContentProvider`, `Notetypes.kt` i fixture'ach.

**Co musi zmienić się razem.**

T1, wymuszone kompilacją albo kontraktem **[E]**:
1. Publiczna powierzchnia `NoteEditorFragment`:
   - `newInstance` (`NoteEditorActivity.kt:158`, `CardBrowser.kt:417`);
   - `addNoteArgs` (`NoteEditorActivity.kt:152`);
   - `saveNote`, `hasUnsavedChanges`, `isEditingSameCards`, `reloadNoteFromCollection` (`CardBrowser.kt:404`, `:519-523`);
   - `setDelegate`;
   - stałe `EXTRA_*` / `RESULT_*` (`noteeditor/NoteEditorDestination.kt:21-69`, `NavigationDrawerActivity.kt:539`, `AFV:360`, `PostRequestHandler.kt:243`).
2. `NoteEditorFragmentDelegate` i jego jedyna implementacja (`NoteEditorActivity.kt:57`, `:419-449`).
3. Sealed `NoteEditorDestination` (`anki-common/.../common/destinations/NoteEditorDestination.kt:14-127`) i wyczerpujący `toIntent` (`A/noteeditor/NoteEditorDestination.kt:17-76`).
4. `NoteFieldsCheckResult` (`NEF:1362`, `InstantEditorViewModel.kt:139`).
5. `Collection.addNote`/`updateNote`/`updateNotes` i `toBackendNote` ze wszystkimi wołającymi z punktu 4 oraz 27 plikami testów wołającymi `addNote(` (21 JVM, 4 `androidTest`, 2 `testFixtures`).
6. Kontrakt typu zwracanego przez `undoableOp`.
7. Wersja artefaktu backendu.
8. Layouty i binding:
   - `FragmentNoteEditorBinding` (`fragment_note_editor.xml`: `note_deck_name` `:65`, `editor_toolbar` `:177`);
   - `ActivityNoteEditorBinding` (`activity_note_editor.xml` i wariant `layout-sw600dp`);
   - `menu/note_editor.xml`;
   - `layout-sw600dp/activity_card_browser.xml:27`.

T2, sprzężenie behawioralne **[E]/[I]**:
1. Protokół wyniku `closeNoteEditor` (`NEF:1771-1823`), czytany przez `AFV:326-366`, `Reviewer.kt:236-240`, `CardBrowserFragment.kt:217-225` i sam edytor (`NEF:338-345`).
2. Rozgałęzienia po callerze: `onNoteAdded`, guard `NEF:1415`, `lastSharedDeckId`.
3. Subskrybenci `ChangeManager` i rozróżnianie `handler`. W kodzie produkcyjnym 12 klas implementuje `ChangeManager.Subscriber`, a 11 z nich woła `ChangeManager.subscribe(this)`:
   - `CardBrowser.kt:144`;
   - `AbstractFlashcardViewer.kt:370`;
   - `ReviewerViewModel.kt:142`;
   - `PreviewerViewModel.kt:61`;
   - `DeckPicker.kt:468`;
   - `StudyOptionsActivity.kt:55`;
   - `StudyOptionsFragment.kt:124`;
   - `CongratsPage.kt:192`;
   - `ManageTagsViewModel.kt:82`;
   - `CustomStudyDialog.kt:152`, warunkowo;
   - `AnkiDroidApp.kt:538`.

   `CardBrowserFragment` (`:183`) implementuje interfejs, ale się nie subskrybuje (TD-15). W zakładce Browse na dolnym pasku nikt nie przekazuje mu zmian (pytanie 7). `handler is NoteEditorFragment` rozróżnia tylko `CardBrowser.kt:667`. Poprzednia lista 6 klas była niepełna i błędnie zawierała `CardBrowserFragment` (sekcja 10).
4. Równoległe ścieżki zapisu (Summary pkt 5).
5. Guardy `saveNoteJob`/`addNoteJob`/`awaitMediaImports`.
6. `CardBrowser.kt:404-405` zapisuje i od razu podmienia fragment. To bezpieczne tylko dlatego, że w panelu zawsze jest edycja, czyli zapis awaitowany. Dodawanie jest asynchroniczne (`addNoteJob`), więc ścigałoby się z podmianą **[I]**.
7. Utrwalone wartości int `NoteEditorCaller`.

T3, tylko historia **[E]**:
- `NoteEditorTest`, `NoteEditorDeckSelectionTest`, `CardBrowserTest`, `ReviewerTest`;
- `02-strings.xml`, `MultimediaImageFragment`, `FieldState`, `ChangeNoteTypeDialog`;
- `Prefs.kt` + `preferences.xml` (`b301a51b1a`), `OnlyOnce.kt` (`75dd9e043a`);
- `CardTemplateEditor`, `AnkiActivity` i `DeckPicker` to głównie sweepy refaktoryzacyjne.

## 9. Technical debt

Ocena wagi to **[I]** (ryzyko dla danych użytkownika × prawdopodobieństwo × brak testu). Fakty pod spodem mają anchory.

| # | Dług | Evidence | Inference / wpływ | Waga |
|---|---|---|---|---|
| TD-1 | Wyjątek backendu przy dodawaniu wymyka się obsłudze błędów | `NEF:241`, `:1361-1370`; `OnlyOnce.kt:53-64`; `CH:259-273`; brak testu | `BackendException` z `noteFieldsCheck` / `addNote` (np. `BackendInvalidInputException` z KDoc `COL:714`) najpewniej crashuje aplikację zamiast pokazać dialog; edycja ma ten przypadek obsłużony | **wysoka** |
| TD-2 | „Save” w dialogu braku clozy omija wszystkie guardy | `NEF:505-515`: `lifecycleScope.launch { saveNoteWithProgress() }` | brak ochrony przed podwójnym dodaniem i brak `runCatching`; przycisk nietestowany | średnia |
| TD-3 | `saveNoteJob` nie chroni zapisu w gałęzi dodawania | `NEF:1325-1331` vs `:1361`; test podwójnego zapisu tylko dla edycji (`NoteEditorRepeatedSaveTest.kt:22-49`) | drugie tapnięcie zmienia `editorNote` w wątku Main, gdy pierwsze dodanie trwa w IO: możliwy wyścig | średnia |
| TD-4 | Dostęp do kolekcji w wątku Main na ścieżce zapisu i przy każdym znaku pierwszego pola | `getColUnsafe` w `NEF:1352`, `:1382`, `:1384`, `:1399`, `:1409`; synchroniczny `fieldsCheck` w `NEF:2203` (wołany z `:2815-2817`) | blokowanie UI wywołaniem JNI i ryzyko ANR przy dużej kolekcji lub długiej operacji w kolejce | średnia |
| TD-5 | Brak walidacji przy edycji | `NEF:1371-1425` bez `checkNoteFieldsResponse` | czy backend odrzuca puste pierwsze pole przy `updateNotes` **[U]**; zachowanie różni się od dodawania | średnia (do potwierdzenia) |
| TD-6 | Cztery ścieżki zapisu z różną semantyką | edytor; `InstantEditorViewModel.kt:132-168` (łapie wyjątki tylko wokół `addNote`, `try` w `:153-166`; `checkNoteFieldsResponse` w `:139` jest poza `try`); IO przez `PostRequestHandler.kt:227-245`; `CardContentProvider.kt:598`, `:935`, `:984` (0× `undoableOp`, 0× fields check; powiadamia przez wrapper `notifyAllValuesChanged()` z `:1543`, który zawiera jedyne wywołanie `ChangeManager.publishAllValuesChanged()` w `:1545` i jest wołany w `:809`, `:841`, `:886`, `:1151`); do tego `AnkiDroidJsAPI.kt:453` (`getColUnsafe.updateNote`) i `:476` (`withCol`), oba bez `undoableOp` | poprawka walidacji lub powiadamiania w jednym miejscu nie przenosi się na pozostałe; ryzyko rozjazdu reguł | średnia |
| TD-7 | Niespójny `handler` w op-changes | `NEF:1314` (null) vs `:1379`, `:1417` (fragment); `CardBrowser.kt:660-672` | dodanie z edytora jest klasyfikowane jako `EXTERNAL` | niska |
| TD-8 | Protokół wyniku przez activity result i `const val`, niewidoczny dla grafu | `NEF:1771-1823`; `EXTRA_NOTE_CHANGED` nieczytany (`NEF:1782`, `:2863`); pusty `onEditedNoteChanged` (`AFV:763`, wołany w `:332`, 0 nadpisań); `AFV:360` | dwa protokoły (activity result w legacy, op-changes w nowym UI); martwe sygnały; zmiana protokołu nie da błędu kompilacji | średnia |
| TD-9 | Martwy lub mylący kod na ścieżce zapisu | guard `NEF:1415` zawsze prawdziwy **[I]**; nieużywany `JSONArray tags` (`NEF:1353-1356`); nieaktualny komentarz `NEF:2202`; nieosiągalne fallbacki `snackbarErrorText` (`NEF:528-529`) **[I]**; `STUDYOPTIONS` nieprodukowany; `@KotlinCleanup("fix !! on oldNoteType/newNoteType")` (`NEF:1335`) i liczne `!!` | pułapki dla kolejnych zmian; guard `:1415` jest pozostałością po #15526 (`7e21b4d723`), gdy jego brak powodował utratę edycji w reviewerze | niska |
| TD-10 | Zmiana typu notatki przy edycji zamyka edytor bez zapisu pól | `NEF:879-886` | utrata niezapisanych edycji **[I]**; czy `ChangeNoteTypeDialog` ostrzega, nie wiadomo **[U]** | średnia (do potwierdzenia) |
| TD-11 | Split view przeglądarki: zapis poza guardem, brak Ctrl+Enter | `CardBrowser.kt:393-413`, `:575-596` | utajone założenie „panel zawsze edytuje”; złamanie go daje wyścig zapisu z podmianą fragmentu **[I]** | niska |
| TD-12 | Dług testowy na ścieżkach błędów | sekcja 7: brak testów wyjątków, DUPLICATE, NOTETYPE/FIELD_NOT_CLOZE (`@Ignore` `T/NoteEditorTest.kt:291-303`), tagów, kodów wyniku, podwójnego dodania; testy błędów sprawdzają gettery, a nie wyświetlony snackbar lub dialog; `@NeedsTest` `NEF:224`, `:400`, `:1334`; zakomentowane `@RustCleanup` (`T/NoteEditorTest.kt:205-226`); zero testów zapisu w `androidTest` | każdą poprawkę TD-1..TD-5 trzeba zacząć od testu regresji (wymóg `AGENTS.md`); harness z prawdziwym backendem i `FailOnUnhandledExceptionRule` na to pozwala | **wysoka** (jako warunek zmian) |
| TD-13 | God-file i utrwalony enum callera | 2928 linii; out-degree 99; SCC #1; `NoteEditorCaller.fromValue` z `.first {}` (`NEF:2892`); int w stanie i w skrótach | każda zmiana zapisu dotyka pliku zmienianego przez 122 commity w 12 miesięcy (najgorętszy plik capability); przenumerowanie callera psuje restore i skróty | średnia |
| TD-14 | Epizod image occlusion w tym samym pliku | 7 revertów (PR #19680) ukrywania UI dla IO w `NEF`; Save ukryty dla dodawania IO (`NEF:1518`, `:1555-1559`); zapis IO w `PostRequestHandler.kt:227-245` | revert nie dotyka logiki zapisu, ale zostawił w `NEF` niespójny stan UI dla IO; powiązanie z #19678/#19679 to **[I]** z mapy | niska dla zapisu, średnia dla note-editor |
| TD-15 | Martwy subskrybent `ChangeManager` w przeglądarce | `CardBrowserFragment.kt:183` implementuje `ChangeManager.Subscriber`, `:1432-1446` nadpisuje `opExecuted` (`notifyDataSetChanged`); 0 wywołań `subscribe(` w pliku (ast-grep i grep); jedyny wywołujący `opExecuted` to `ChangeManager.kt:155` | logika odświeżenia adaptera po zapisie z edytora nigdy się nie wykonuje. W `CardBrowser` ratuje to subskrypcja aktywności (`CardBrowser.kt:144`, `:660-671`, ponowne wyszukiwanie). W zakładce Browse na dolnym pasku (`HomeScreenNavigation.kt:183`) hostem jest `DeckPicker`, którego `opExecuted` (`DeckPicker.kt:2634-2645`) obsługuje tylko `studyQueues` i niczego nie przekazuje. Lista odświeża tam tylko widoczne wiersze w `onStart` (`CardBrowserFragment.kt:1064-1067`) i ponawia wyszukiwanie po dodaniu notatki (`:217-224`). Zmiany, gdy lista jest widoczna, i zmiany, po których karta przestaje pasować do wyszukiwania, najpewniej się nie pokażą **[I]** | średnia (do potwierdzenia testem) |

## 10. Weryfikacja twierdzeń strukturalnych (ast-grep)

**Metoda**:
- `ast-grep 0.51.3`, `ast-grep run --lang kotlin -p '<wzorzec>'` albo `ast-grep scan --inline-rules` (reguły `kind`/`regex` dla identyfikatorów i deklaracji), z wyjściem `--json`.
- Zakres: całe repo z poszanowaniem `.gitignore`, a trafienia sklasyfikowane jako `main` / `test` / `androidTest` / `testFixtures`.
- `src/main` nie zawiera plików Java (`git ls-files`), więc `--lang java` nie był potrzebny. W repo jest 5 plików `.java`, wszystkie poza `src/main`.
- Każde zero z ast-grep sprawdzono klasycznym `grep`/`git grep` (tabela 10.2).
- Skryptu `run_checks.py` nie zachowano. Wzorce są w tabeli 10.1, a każde zero ma komendę grep w tabeli 10.2, więc wynik można odtworzyć.

**Ograniczenia narzędzia**:
- ast-grep dopasowuje składnię, nie typy. `addNote(...)` łapie też homonimy (sekcja 4), więc każde trafienie trzeba sklasyfikować ręcznie.
- Wywołanie bez odbiorcy (np. `addNote(...)` w lambdzie z odbiorcą `Collection`) wymaga osobnego wzorca niż `$X.addNote(...)`.
- Jedno zero okazało się artefaktem, nie brakiem wystąpień: `MARKED_TAG` przez `scan` z filtrem tekstowym dał 0, a `grep` 5 trafień. Po przełączeniu na `--json` ast-grep też zwrócił 5 (`ReviewerViewModel.kt:46`, `:572`, `PreviewerViewModel.kt:18`, `:210`, `NoteService.kt:191`). To ilustruje, po co sprawdzać zera grepem.

### 10.1 Twierdzenia i werdykty

Werdykty: **P** = potwierdzone, **D** = doprecyzowane, **O** = obalone lub poprawione. Liczby dotyczą kodu produkcyjnego, chyba że zaznaczono inaczej.

| # | Twierdzenie raportu | Wzorzec ast-grep | Wynik (pliki:linie) | Werdykt |
|---|---|---|---|---|
| 1 | Edytor używa `NoteService` tylko do `convertToHtmlNewline` i helperów multimediów | `NoteService.$M($$$)`, `convertToHtmlNewline($$$)` w `NEF` | 2: `NEF:1879` (`createEmptyNote`), `:1881` (`updateMultimediaNoteFromFields`); 3: `NEF:1213`, `:1717`, `:2658` | **D**: w samym `NEF` potwierdzone, ale zapis czeka na media importowane przez `NoteService.importMediaToDirectory` (`NoteEditorMultimediaController.kt:294`) |
| 2 | W `NEF` są trzy `undoableOp`: add bez handlera, `setDeck` i `updateNote` z handlerem fragmentu | `undoableOp { $$$ }`, `undoableOp($H) { $$$ }` | 1: `NEF:1314`; 2: `NEF:1379`, `:1417` (`$H = this@NoteEditorFragment`) | **P** |
| 3 | `checkNoteFieldsResponse` ma 2 call site'y | `checkNoteFieldsResponse($$$)` | `NEF:1362`, `InstantEditorViewModel.kt:139` | **P** |
| 4 | Fragment jest osadzany tylko w 2 miejscach | `NoteEditorFragment.newInstance($$$)`, `NoteEditorFragment()` | `CardBrowser.kt:417`, `NoteEditorActivity.kt:158`; konstruktor tylko w `NEF:2905` (wewnątrz `newInstance`) | **P** |
| 5 | `Collection.addNote` wołają: `NEF`, `InstantEditorViewModel`, `CardContentProvider` ×2, `DeveloperOptionsFragment` | `$X.addNote($$$)`, `addNote($$$)` | `NEF:1315`, `InstantEditorViewModel.kt:158`, `CardContentProvider.kt:935`, `:984`, `DeveloperOptionsFragment.kt:243` (w `withCol`), plus 13 homonimów UI | **D**: 5 call site'ów kolekcji potwierdzonych, homonimy opisane w sekcji 4 |
| 6 | Wołający `Collection.updateNote` | `$X.updateNote($$$)`, `updateNote($$$)` | `NEF:1418`, `NoteService.kt:172`, `ReviewerViewModel.kt:683`, `AFV:2749`, `AnkiDroidJsAPI.kt:453`, `:476`, `CardContentProvider.kt:598`; homonim `AddContentApi.kt:240`, `:252` | **P** (7 call site'ów w 6 plikach) |
| 7 | `AnkiDroidJsAPI.kt:453`/`:476` to `getColUnsafe.updateNote` bez `undoableOp` | `getColUnsafe.updateNote($$$)`, `undoableOp` w pliku | `getColUnsafe.updateNote` tylko `:453`; `:476` to `updateNote` w `withCol`; 0× `undoableOp` (grep 0) | **O** dla `:476` (poprawione w sekcji 4 i TD-6); „bez `undoableOp`” potwierdzone |
| 8 | `updateNotes` woła tylko `CardBrowserViewModel` | `$X.updateNotes($$$)`, `updateNotes($$$)` | `CardBrowserViewModel.kt:1395` (poza libanki `Collection.kt:655`, `:668` → `backend`) | **P** |
| 9 | `Collection.addNotes` nie ma wołających produkcyjnych poza libanki | `$X.addNotes($$$)`, `addNotes($$$)` | tylko `Collection.kt:738` (`backend.addNotes`); w testach 12 | **P** (grep 0) |
| 10 | `toBackendNote` poza libanki tylko w `CardTemplateEditor.kt:1844` | `$X.toBackendNote()`, `toBackendNote()` | libanki: `Collection.kt:656`, `:668`, `:722`, `:742`, `:1624`, `TemplateManager.kt:224`, `Note.kt:258`; poza libanki: `CardTemplateEditor.kt:1844` | **P** (8 miejsc) |
| 11 | `EXTRA_NOTE_CHANGED` jest ustawiany, ale nikt go nie czyta | reguła `simple_identifier ^EXTRA_NOTE_CHANGED$` | `NEF:1782` (put), `:2863` (definicja) | **P** (grep po nazwie i literale `"noteChanged"`: 0 czytelników; ten sam literał to też klucz stanu `STATE_NOTE_CHANGED`, `NEF:2865`) |
| 12 | `EXTRA_RELOAD_REQUIRED` czyta tylko legacy viewer | reguła `^EXTRA_RELOAD_REQUIRED$` | `NEF:1779` (put), `:2864` (definicja), `AFV:360` (odczyt) | **P** |
| 13 | `getColUnsafe` na ścieżce zapisu: `NEF:1352`, `:1382`, `:1384`, `:1399`, `:1409`, `:2203` | reguła `^getColUnsafe$` w `NEF` | 24 wystąpienia w pliku, w tym dokładnie te 6 w `saveNote` i stylu duplikatu | **D** (dodano liczbę w pliku) |
| 14 | W repo nie ma `CoroutineExceptionHandler` | reguła `simple_identifier`/`type_identifier` | 0 | **P** (grep 0 w `*.kt`) |
| 15 | Domyślne handlery wyjątków: `ThrowableFilterService.kt:57`, `AnalyticsExceptionHandler.kt:40` | `Thread.setDefaultUncaughtExceptionHandler($$$)` | instalacja `:57`, `:40`; przywrócenie `:66`, `:54` | **D** |
| 16 | `NoteEditorFragmentDelegate` ma jedną implementację | reguła klasa/obiekt z `delegation_specifier` | `NoteEditorActivity.kt:52` | **P** (grep 0 innych) |
| 17 | `STUDYOPTIONS` nic nie produkuje | reguła `^STUDYOPTIONS$` | `NEF:700` (`when`), `:2879` (definicja) | **P** (grep 0); zastrzeżenie: wartości int (np. `fromValue(2)`) AST nie wykryje |
| 18 | Edycję uruchamiają tylko `EDIT` i `PREVIEWER_EDIT` | `addNote = $V` w `NEF` | `:551` (restore), `:693` (`false`, `EDIT`), `:706`, `:720`, `:725` (`true`); `PREVIEWER_EDIT` bez przypisania (domyślne `false`, `:300`) | **P** |
| 19 | Subskrybenci op-changes reagujący na zapis: lista 6 klas z `CardBrowserFragment` | reguła `override fun opExecuted`; `ChangeManager.subscribe($$$)`; `$X.opExecuted($$$)` | 12 nadpisań `opExecuted`, 11 `subscribe(this)` (lista w T2.3); `CardBrowserFragment` bez `subscribe`; jedyny wywołujący `opExecuted` to `ChangeManager.kt:155` | **O**: lista niepełna, a `CardBrowserFragment.opExecuted` jest martwy (TD-15) |
| 20 | Rozróżnia `handler is NoteEditorFragment` tylko przeglądarka | `$H is NoteEditorFragment` | `CardBrowser.kt:667` | **P** (grep 0 innych) |
| 21 | Jedyny plik note-editor omijający libanki to `ImageOcclusionViewModel.kt:142` | `backend.$M($$$)`, `$X.backend.$M($$$)` | `ImageOcclusionViewModel.kt:142` (`setCurrentDeck`); 0 dla `$X.backend` | **P** (grep 0) |
| 22 | `NEF` i `NoteService` używają `Backend` tylko dla `MAX_INDIVIDUAL_MEDIA_FILE_SIZE` | `Backend.$X` | `NEF:2043`, `NoteService.kt:126`, `:130` | **D**: wcześniej podano linie importów (`:199`, `:27`) zamiast użyć |
| 23 | `CardContentProvider` nie ma fields check ani `undoableOp` | reguły `^undoableOp$`, `^(fieldsCheck\|checkNoteFieldsResponse\|noteFieldsCheck)$` | 0 / 0 | **P** (grep 0/0) |
| 24 | `CardContentProvider` woła `ChangeManager.publishAllValuesChanged()` w `:809`, `:886`, `:1151`, `:1543` | `ChangeManager.publishAllValuesChanged()`, `notifyAllValuesChanged()` | jedno wywołanie `:1545` wewnątrz wrappera `notifyAllValuesChanged` (`:1543`); wrapper wołany w `:809`, `:841`, `:886`, `:1151` | **O**: kotwice poprawione (brakowało `:841`, a `:1543` to definicja) |
| 25 | `InstantEditorViewModel` „łapie wyjątki” | `try { $$$ } catch ($E: $T) { $$$ }` | `:153-166` (`CancellationException` rzucany dalej, `Exception` → crash report + `Failure`) wokół `addNote`; `checkNoteFieldsResponse` w `:139` poza `try` | **D** |
| 26 | Wyczerpujący `when` po stanie backendu psuje kompilację w `NoteFieldsCheckResult` i `InstantEditorViewModel:139` | `NoteFieldsCheckResponse.State.$S` | `NoteFieldsCheckResult.kt:41`, `:44`, `:51`, `:54`, `:57`, `:60` (7 stanów) oraz `NEF:2205` (`DUPLICATE`, porównanie) | **O** dla `InstantEditorViewModel` (konsumuje `NoteFieldsCheckResult`, nie enum); poprawione w sekcji 2 |
| 27 | Walidacja tylko w gałęzi dodawania | `$X.fieldsCheck($$$)`, `checkNoteFieldsResponse($$$)` | `NoteFieldsCheckResult.kt:38`, `NEF:2203` (styl), `NEF:1362` (add); nic w `NEF:1371-1425` | **P** (grep 0 innych) |
| 28 | Styl duplikatu liczony w 2 miejscach | `setDuplicateFieldStyles()` | `NEF:2723`, `:2816` | **P** |
| 29 | Wyzwalacze zapisu: 2× `launchSaveNote`, 2× `saveNoteWithProgress`, jedyny zewnętrzny `saveNote` to przeglądarka | `launchSaveNote()`, `saveNoteWithProgress()`, `$F?.saveNote()`, `$F.saveNote()`, `saveNote()` | `NEF:1049`, `:1600`; `NEF:510`, `:1369`; zewnętrznie tylko `CardBrowser.kt:404`; `InstantEditorViewModel.kt:135`, `:145` to własna funkcja `saveNote` (homonim) | **P** |
| 30 | `addNoteJob` to jedyny `RunOnlyOnce` | `RunOnlyOnce($$$)` | `NEF:241` | **D**: kotwica poprawiona z `:240` na `:241` w całym raporcie |
| 31 | Dialog clozy zapisuje przez `lifecycleScope.launch` | `lifecycleScope.launch { $$$ }`, `launchCatchingTask { $$$ }` | `NEF:454`, `:509`, `:1940`; `launchCatchingTask` ×7, w tym `NEF:1330` (`saveNote`) | **P** |
| 32 | `fromValue` używa `.first {}` | `NoteEditorCaller.entries.first { $$$ }` | `NEF:2892` | **P** |
| 33 | `withProgress` obejmuje zapis w obu gałęziach | reguła `^withProgress$` w `NEF` | `NEF:1313`, `:1416` | **P** |
| 34 | Protokół wyniku jest tylko w `closeNoteEditor` | `setResult($$$)` w `NEF` | `NEF:1793`, `:1795` | **P** |
| 35 | Hości uruchamiają edytor przez `NoteEditorDestination` | `NoteEditorActivity::class.java`, `NoteEditorDestination.$T($$$)` | `NoteEditorActivity::class.java` tylko w `A/noteeditor/NoteEditorDestination.kt` (9×); 14 konstrukcji w 11 plikach; `AddNoteWithSplash` w `widgets/.../AddNoteWidget.kt:40`; `PassArguments` w `anki-common/.../NoteEditorDestination.kt:121` | **P** |
| 36 | Strona review używa `NoteService` (toggleMark itd.) | `NoteService.toggleMark($$$)`, `toggleMark($$$)`, `isMarked($$$)`, `isBuryNoteAvailable($$$)`, `isSuspendNoteAvailable($$$)`, `^MARKED_TAG$` | kotwice w sekcji 5 | **D** |
| 37 | `onEditedNoteChanged` jest pusta i bez nadpisań | reguła `function_declaration ^onEditedNoteChanged$`, `onEditedNoteChanged()` | deklaracja `AFV:763`, wywołanie `AFV:332`, 0 nadpisań | **D** (grep 0 nadpisań) |
| 38 | jdeps: in-degree `NEF` = 7, a sprzężenia przez `const val` są niewidoczne | reguła `^NoteEditorFragment$` (identyfikator/typ) | 9 plików produkcyjnych poza `NEF` = 7 z jdeps + `AFV`, `PostRequestHandler` | **P** (z mechanizmem) |
| 39 | Testy: menu/Ctrl+Enter tylko w 3 plikach; 27 plików testów woła `addNote(`; 0 zapisów w `androidTest` | `$X.onMenuItemSelected($$$)`, `$X.addNote($$$)`, `addNote($$$)`, `$F.saveNote()` | 3 pliki (`:27`, `:45`, `:53`), Ctrl+Enter tylko `NoteEditorRepeatedSaveTest.kt:63` (grep); 27 plików (21/4/2); `androidTest` 0 | **P** (grep 0 w `androidTest`) |
| 40 | `@NeedsTest` w `NEF`: 3 związane z zapisem; jeden `@Ignore` w `NoteEditorTest` | `@NeedsTest($$$)`, reguła `annotation ^@Ignore` | 8× `@NeedsTest` (`:224`, `:400`, `:1334`, `:1687-1689`, `:2056`, `:2487`), z czego z zapisem związane `:224`, `:400`, `:1334`; `@Ignore` tylko `NoteEditorTest.kt:292` | **P**. Bonus: `Prefs.lastSharedDeckId` ma odczyt `NEF:799` i zapis `:1319` (**P**) |

Bilans: 27 × P, 9 × D (#1, #5, #13, #15, #22, #25, #30, #36, #37), 4 × O (#7, #19, #24, #26). Korekty z #22 i #30 to poprawione kotwice, liczone jako D.

### 10.2 Zera z ast-grep potwierdzone grepem

| Zero ast-grep | Kontrola grep | Wynik grep | Wniosek |
|---|---|---|---|
| `CoroutineExceptionHandler` | `git grep CoroutineExceptionHandler -- '*.kt'` | 0 | realny brak |
| `undoableOp` w `CardContentProvider.kt` | `grep undoableOp` | 0 | realny brak |
| fields check w `CardContentProvider.kt` | `grep -E 'fieldsCheck\|checkNoteFieldsResponse\|noteFieldsCheck'` | 0 | realny brak |
| `$X.backend.$M` i inne `backend.` w plikach note-editor (poza IO VM `:142`) | `grep -rn 'backend\.'` | 0 | realny brak |
| nadpisania `onEditedNoteChanged` | `git grep 'override fun onEditedNoteChanged'` | 0 | realny brak |
| `saveNote` w `androidTest` | `git grep saveNote -- 'AnkiDroid/src/androidTest/*.kt'` | 0 | realny brak |
| wywołania `addNotes(` w kodzie produkcyjnym | `git grep 'addNotes('` minus definicje i `backend.addNotes` | 0 | realny brak |
| `STUDYOPTIONS` poza `NEF:700`/`:2879` | `git grep STUDYOPTIONS` | 0 | realny brak (z zastrzeżeniem #17) |
| inne implementacje `NoteEditorFragmentDelegate` | `git grep NoteEditorFragmentDelegate` | 0 | realny brak |
| `is NoteEditorFragment` poza `CardBrowser.kt:667` | `git grep 'is NoteEditorFragment'` | 0 | realny brak |
| `subscribe(` w `CardBrowserFragment.kt` | `grep 'subscribe('`; też `git grep -E '\bsubscribe\('` w kodzie produkcyjnym (poza `subscribe(this)`: tylko definicja `ChangeManager.kt:99`) | 0 | realny brak, podstawa TD-15 |
| `undoableOp` w `AnkiDroidJsAPI.kt` | `grep undoableOp` | 0 | realny brak |
| inne `fieldsCheck(` w kodzie produkcyjnym | `git grep 'fieldsCheck('` minus znane | 0 | realny brak |
| czytelnicy `EXTRA_NOTE_CHANGED` / `"noteChanged"` poza `NEF` | `git grep` | 0 | realny brak |
| `MARKED_TAG` (scan z filtrem tekstowym) | `git grep MARKED_TAG` | **5** | **artefakt narzędzia** (zły filtr wyjścia, nie wzorzec); po `--json` ast-grep też 5 |

## Code References

- `NEF:241` – `addNoteJob = RunOnlyOnce(scope = lifecycleScope)`
- `NEF:300` – `addNote = false` (domyślnie)
- `NEF:494-530` – wyświetlanie błędu, dialog clozy, `snackbarErrorText`
- `NEF:682-725` – tryb edytora wg `NoteEditorCaller`
- `NEF:786-815` – inicjalizacja talii i typu (dodawanie / edycja)
- `NEF:1045-1052`, `:1597-1603` – wyzwalacze zapisu
- `NEF:1277-1307` – `onNoteAdded`
- `NEF:1309-1323` – `saveNoteWithProgress`
- `NEF:1325-1331` – `launchSaveNote`
- `NEF:1336-1426` – `saveNote` (obie gałęzie)
- `NEF:1771-1823` – `closeNoteEditor` (protokół wyniku)
- `NEF:2194-2212` – styl duplikatu (`fieldsCheck` w wątku Main)
- `NEF:2874-2893` – `NoteEditorCaller`
- `A/NoteFieldsCheckResult.kt:36-63` – mapowanie stanów backendu
- `A/utils/OnlyOnce.kt:53-64` – `RunOnlyOnce`
- `anki-common/.../observability/OpChangesNotifier.kt:24-41` – `undoableOp`
- `anki-common/.../CollectionManager.kt:85`, `:129-181`, `:477-483` – kolejka, `withCol`, `getColUnsafe`
- `anki-common/.../CoroutineHelpers.kt:154-207`, `:259-273` – `runCatching` / `launchCatchingTask`
- `libanki/.../Collection.kt:651-669`, `:718-725`, `:797-824` – `updateNote(s)`, `addNote`, defaults
- `libanki/.../Note.kt:257-258`; `libanki/.../backend/model/NoteUtil.kt:8-19` – `fieldsCheck`, `toBackendNote`
- `A/CardBrowser.kt:393-413`, `:415-420`, `:519-525`, `:660-672` – host w split view
- `A/AbstractFlashcardViewer.kt:326-366`, `:763`, `:2755-2762` – legacy reviewer jako konsument
- `A/provider/CardContentProvider.kt:598`, `:935`, `:984` – zapis z pominięciem edytora
- `gradle/libs.versions.toml:78`, `:197-199` – wersja artefaktu backendu

## Architecture Insights

- **[E]** Wzorzec zapisu to `undoableOp { col.op() }`: szeregowa kolejka kolekcji, potem op-changes bus na Main. Nowe ekrany (`ReviewerViewModel`, `PreviewerViewModel`) słuchają już tylko op-changes. Legacy `AbstractFlashcardViewer` i `CardBrowserFragment` (dodawanie) nadal czytają activity result. Komentarz `NEF:1412-1414` mówi wprost, że migracja na `opChanges` jest w toku.
- **[I]** Edytor łączy kilka ról: UI pól, walidację, wybór talii/typu, orkiestrację zapisu i protokół wyniku. Ścieżki pomocnicze (instant editor, provider) skopiowały fragmenty tej logiki zamiast korzystać ze wspólnej usługi. `NoteService` mimo nazwy nie jest tą usługą.
- **[E]** Kontrakt libanki jest stabilny: 0 co-change z `NEF` w 12 miesiącach. Zmienność skupia się w samym fragmencie i w jego hostach. Plan zmian powinien więc liczyć głównie koszt T2 (zachowanie hostów), a nie T1 (kompilacja).

## Historical Context (from prior changes)

W `context/changes/` i `context/archive/` nie ma wcześniejszych zmian ani badań (tylko `README.md`). Jedynym źródłem historycznym jest `context/map/repo-map.md` z 2026-11-29. Werdykty dla poszczególnych twierdzeń:

| Twierdzenie mapy | Werdykt | Uzasadnienie |
|---|---|---|
| `NoteEditorFragment.kt` ma 2928 linii (`repo-map.md:182`) | potwierdzone | `wc -l` na HEAD |
| „Ten plik jest osadzany w przeglądarce, reviewerze i edytorze szablonów” (`repo-map.md:245`) | **częściowe** | osadzany jako fragment: przeglądarka (`CardBrowser.kt:415-420`) i `NoteEditorActivity`; reviewer go **uruchamia** jako aktywność; edytor szablonów **jest uruchamiany przez** edytor (`NEF:1840-1849`), więc to twierdzenie jest sprzeczne z kodem |
| review → note-editor 23: reviewer używa `NoteService`, `SoundUtils`, `LanguageHintService`, tagów (`repo-map.md:124`) | potwierdzone | `3-structure.md:105`, `:168`; uzupełnienie: krawędzie dotyczą usług, nie ścieżki zapisu (sekcja 5) |
| Strefa note-editor: pliki m.in. `servicelayer/NoteService.kt` (`repo-map.md:182`) | **częściowe** | `NoteService` należy do capability, ale nie do ścieżki zapisu (Summary pkt 1) |
| Revert IO: jeden PR #19680 z 7 revertami, bez ponownego wdrożenia (`repo-map.md:180`) | potwierdzone (dla 7 revertów) | 7 hashy z sekcji 8; czy UI IO wdrożono ponownie w innej formie, nie sprawdzano **[U]** |
| Engine: „revert `defaultsForAdding` bez ponownego wdrożenia” (`repo-map.md:187`) | **częściowe** | `9d40d51c00` istnieje; edytor używa jednak `col.defaultsForAdding()` od `03c859a462` (2026-10-12), więc dla edytora użycie wróciło; dla deprecjacji w całym libanki **[U]** |
| `CollectionManager` 180 zależnych / `Collection` 155 (`repo-map.md:136`) | nieweryfikowane | liczby z mapy; ta praca ich nie przeliczała |
| 1 plik note-editor omija libanki (`3-structure.md:165`) | potwierdzone, z doprecyzowaniem | to `ImageOcclusionViewModel.kt:142`, nie edytor |

## Related Research

Brak innych artefaktów `research.md` w `context/changes/**` i `context/archive/**`. Kontekst: `context/map/repo-map.md`, `context/map/evidence/1-history.md`, `2-discussion.md`, `3-structure.md`, `4-people.md`.

## Open Questions

1. **[U]** Rust: czy `update_notes` waliduje puste pierwsze pole lub clozy (dotyczy TD-5)? Jakie flagi `OpChanges` ustawia `add_note` (np. `studyQueues` dla `DeckPicker`)? Ile wpisów undo powstaje przy edycji z przesunięciem talii?
2. **[I]** Czy TD-1 rzeczywiście kończy się crashem? Częściowo zamknięte 2026-11-30: `ThrowableFilterService.kt:27-41` i `AnalyticsExceptionHandler.kt:23-28` przekazują wyjątek dalej do poprzedniego handlera, więc żaden z nich go nie wycisza. Crash jest więc bardzo prawdopodobny, ale dalej to **[I]**, dopóki nie potwierdzi go test Robolectric z `FailOnUnhandledExceptionRule` i notatką, którą backend odrzuci w `addNote`.
3. **[U]** Jak `populateEditFields` przenosi wartości pól przy zmianie typu w trybie dodawania?
4. **[U]** Czy `ChangeNoteTypeDialog` ostrzega o niezapisanych edycjach (TD-10)?
5. **[U]** Czego dotyczy `@NeedsTest("19733")` (`NEF:224`) i czy bugi #19678/#19679 mają związek z zapisem? Treści issues nie czytano.
6. **[U]** Zewnętrzni konsumenci `:api` / `CardContentProvider` (ścieżka zapisu z pominięciem edytora).
7. **[I]** Jak zakładka Browse na dolnym pasku odświeża listę po zmianie notatki, skoro `CardBrowserFragment` nie subskrybuje się do `ChangeManager` (TD-15)? Pierwsza wersja tego pytania mówiła, że fragment powstaje tylko w `CardBrowser.kt:251`. To był błąd: `HomeScreenNavigation.kt:183` tworzy go przez `showBottomNavFragment(::CardBrowserFragment, …)`, a wzorzec ast-grep szukał tylko wywołania konstruktora i tej referencji nie złapał (poprawione 2026-11-30). Hostem jest tam `DeckPicker`, który nie przekazuje zmian do przeglądarki (szczegóły w TD-15). Najtańsza weryfikacja to test Robolectric w hoście `DeckPicker`: zmiana notatki, po której karta przestaje pasować do wyszukiwania, i sprawdzenie liczby wierszy.

## Metodologia i ograniczenia

- Trzech równoległych sub-agentów (general-purpose, read-only): trace e2e, pokrycie testami, blast radius. Kluczowe anchory zweryfikowano ręcznie w głównym kontekście:
  - `NEF:241`, `:300`, `:494-530`, `:680-730`, `:786-805`, `:1045-1052`, `:1270-1450`, `:1597-1603`, `:1771-1823`, `:2196-2212`, `:2874-2893`;
  - `OnlyOnce.kt`, `OpChangesNotifier.kt`, `CoroutineHelpers.kt:255-275`;
  - `CardBrowser.kt:393-413`, `:660-672`;
  - `CardContentProvider.kt:930-986`, `NoteService.kt`, `COL:640-760`;
  - testy `T/NoteEditorTest.kt:125-135`, `:289-304`;
  - commity z sekcji 8 (przez `git show -s`).
- Nie uruchamiano buildów ani testów. Pokrycie ustalono z lektury kodu testów. Wnioski o crashu (TD-1) i wyścigach (TD-3, TD-11) to **[I]**.
- Backend Rust (`net.ankiweb.rsdroid`) jest poza repo. Sygnatury `GeneratedBackend` czytano z jara źródeł w cache Gradle, nie z repo.
- Co-change liczono per commit, więc PR-y wielocommitowe są niedoszacowane. Filtr sweepów jest heurystyczny (wariant ostrzejszy podano dla porównania). Graf jdeps pochodzi z klas `fullDebug` z 2026-11-28 i nie widzi stałych `const val` ani refleksji.
- Aktualizacja 2026-11-29: 40 twierdzeń strukturalnych sprawdzono ast-grep 0.51.3, a każde zero potwierdzono grepem (sekcja 10). ast-grep nie rozwiązuje typów, więc homonimy i wywołania bez odbiorcy sklasyfikowano ręcznie. Nie weryfikowano liczb z grafu jdeps (out-degree 99, SCC) ani z co-change, bo to nie są twierdzenia o kształcie kodu źródłowego.
