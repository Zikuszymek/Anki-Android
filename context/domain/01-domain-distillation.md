---
title: "Destylacja domeny: AnkiDroid"
created: 2026-11-29
type: domain-distillation
artifact: domain-distillation
repo_root: .
code_scope: ". (moduły aplikacji i bibliotek; bez lint-rules, buildSrc, baselineprofile, tools, vbpd, compat, tłumaczeń values-*)"
head: c3ffc7cc79
path_alias: "app/ = AnkiDroid/src/main/java/com/ichi2/anki/ · lib/ = libanki/src/main/java/com/ichi2/anki/libanki/ · ac/ = anki-common/src/main/kotlin/com/ichi2/anki/"
documents: "0 requirements, 10 narrative (6 przeczytanych), 8 reference (w tym podręcznik docs.ankidroid.org i diagram ER), 6 engineering"
previous: none
evidence: context/domain/evidence/
glossary: context/domain/glossary.md
---

# Destylacja domeny: AnkiDroid

Konwencje: `docs.ankidroid.org § "X"` oznacza https://docs.ankidroid.org/ (jedna strona, stopka „Last updated 2026-10-17”), sekcję o nagłówku X. Podręcznik jest chroniony prawem autorskim, więc jego definicje podaję jako oznaczoną `[parafraza]`; brzmienie sprawdzone w tej sesji dosłownie dla wierszy rozjazdów. **backend, poza repo** = reguła wykonywana w bibliotece Rust `anki-backend-android` (`gradle/libs.versions.toml:77-78`, `:197-199`), której źródeł nie ma w repozytorium — szczegółów nie zgaduję. Kod produktu jest w stanie z `694a1ffaef` (commity kursu od `61a970d4b0` dotykają tylko `context/`, `.agents/`, `.claude/`).

## Podsumowanie

AnkiDroid to androidowy klient Anki: użytkownik tworzy **notatki** (pola + **typ notatki**), z których powstają **karty**, uczy się ich na **ekranie nauki** z oceną odpowiedzi, a **harmonogram** (FSRS) wybiera, kiedy karta wróci. Rdzeń to dwie subdomeny, **Nauka i harmonogram** oraz **Tworzenie treści (notatka → karty)**, a ich reguły wykonuje głównie backend poza repo, więc AnkiDroid jest wobec Anki w relacji *conformist* (`libanki` to „a 1:1 port of Anki's `pylib`”, `libanki/README.md:3`). Słownik ma 64 terminy (30 Core, 34 Supporting) i tylko 2 z nich nie mają nazwy w kodzie: oba to stany („orphaned” przypomnienie, „dormant” profil). Problemem jest nadmiar nazw: typ notatki ma cztery nazwy, a „card type”, „ease” i „orphan” znaczą po dwie różne rzeczy. Najmocniejszy rozjazd jest w rdzeniu: według podręcznika zmiana talii w edytorze dotyczy wybranej karty, a kod przenosi wszystkie karty przekazane przez wywołującego, z przeglądarki w trybie Cards także zaznaczone karty innych notatek (D-01). **#1 do refaktoru to agregat „Notatka z kartami”**, bo przez D-01 ma najgorszy status w rdzeniu (contradicted). Jego główną regułę, sprawdzenie pól przed dodaniem notatki (R-01), wykonują tylko 2 z co najmniej 4 kanałów dodania (edytor i Instant Editor; bez sprawdzenia: ContentProvider i strona image occlusion), a sonda z `02` pokazała, że backend jej nie pilnuje. „Kanał” to droga, którą notatka trafia do kolekcji; `02` liczy wywołania `addNote` w Kotlinie i ma ich 5, a czy pozostałe kanały mają odrzucać to samo co edytor, to otwarta decyzja produktowa (Q-01).

Rozjazdy wg strony naprawy: **code 3 · docs 5 · decision 4**; otwarte pytania: **9**.

## Kontekst i źródła (krok 0)

- **Stack:** Kotlin (+ trochę Javy), Android, Gradle multi-module (`settings.gradle.kts`). Silnik biznesowy to zależność Rust (`net.ankiweb.rsdroid`, protobuf `anki.*`), poza repo. Własny schemat AnkiDroid ma tylko baza aplikacji `ankidroid.db` (`app/MetaDB.kt:35-38`, `:76-155`) i magazyny JSON w SharedPreferences (przypomnienia, profile).
- **Gdzie żyje logika:** nie ma własnej warstwy domenowej. `lib/` to fasada nad backendem, typy to opakowania JSON/protobuf (`lib/Deck.kt:20-23`). Logika aplikacyjna jest rozproszona po ViewModelach (39 plików `*ViewModel.kt`), aktywnościach, `app/servicelayer/` i punktach wejścia (ContentProvider `app/provider/`, JS API `app/AnkiDroidJsAPI.kt`, intencje `app/IntentHandler.kt`, workery). Dostęp do kolekcji przechodzi przez `ac/CollectionManager.kt` (kolejka jednowątkowa, `:85`).
- **Dokumenty:** nie ma `prd.md`, `tech-stack.md`, ADR ani słownika produktu. Model niosą: `README.md`, opis w sklepie (`fastlane/metadata/android/en-US/full_description.txt`), podręcznik docs.ankidroid.org, README funkcji w `docs/` (review reminders, multiprofile, analytics), diagram `docs/anki-entity-relationships.png` (2011, sam przyznaje, że jest niepełny), changelog (`AnkiDroid/src/main/assets/changelog.html`) oraz narracja kursu z 2026-11-29 (`context/map/repo-map.md`, `context/changes/note-save-flow/`, `context/changes/refactor-opportunities/`). Podręcznik odsyła definicje pojęć rdzenia do „Key Concepts” podręcznika Anki desktop (`docs.ankidroid.org § "Introduction"`), którego tu nie ma. **To główne ograniczenie:** definicje note/card/card state są w źródłach AnkiDroid tylko częściowe.
- **Inwentarz i dowody:** `evidence/0-sources.md` (kod, bez słownictwa), `evidence/0-documents.md`, `evidence/1-docs-language.md` (85 terminów, 47 reguł), `evidence/2-code-language.md` (26 pojęć w warstwach), `evidence/3-code-rules-engine.md` i `evidence/3-code-rules-screens.md` (strażnicy w dwóch grupach).

## Ubiquitous language (krok 1)

Kolumna „w kodzie” podaje dominujący identyfikator. Cytaty z dokumentów repo są dosłowne, z podręcznika to `[parafraza]`.

### Core — Nauka i harmonogram

| id | termin | rodzaj | definicja | źródło | w kodzie (path:line) lub **BRAK w kodzie** | inne nazwy w kodzie |
|---|---|---|---|---|---|---|
| T-01 | card | entity | [parafraza] generowana z notatki i dodawana do wybranej talii; usunięcie notatki usuwa jej karty | `docs.ankidroid.org § "Add Note Screen"`, `§ "App Bar"` (Study Screen) | `Card` `lib/Card.kt:58` | `BackendCard` (`lib/Card.kt:16`); w UI „AnkiDroid card” = notatka (B-08) |
| T-02 | card state: new / learning / review (+ relearning) | state | [parafraza] trzy liczniki: nowe, w nauce, do powtórki | `§ "Deck Counts"` | `CardType` New/Lrn/Rev/Relearning `lib/Consts.kt:10-19`; `QueueType` `:37-58` | `type`/`ctype`, `queue`, „card type” (B-01); `CardState` przeglądarki z innymi kodami (`feature/browse/.../search/CardState.kt:34-44`). „Relearning” nie występuje w dokumentach |
| T-03 | due | state / measure | „counts the number of cards which are currently due (including those in sub-decks)” | `docs/review_reminders/README.md:18` | `is:due` `app/model/CardStateFilter.kt:10-21`; `cards.due` | `dueCardsCount`, `revCount` |
| T-04 | deck counts | measure | [parafraza] trzy liczby przy talii i w ekranie nauki | `§ "Deck Counts"` | `Counts(new, lrn, rev)` `lib/sched/Counts.kt:11-20` | `DeckNode.newCount/lrnCount/revCount`; JS `newCardCount` (`app/AnkiDroidJsAPI.kt:221-223`) |
| T-05 | answer buttons (Again, Hard, Good, Easy) | operation | [parafraza] po „show answer” 2–4 przyciski zależnie od historii karty | `§ "Basics"` | proto `CardAnswer.Rating`; `Ease` `@Deprecated` `lib/sched/Ease.kt:11-18` | `ease`, `answer_ease` (`api/.../FlashCardsContract.kt:1157`), `EASE_1..4`, `easeButton1..4` (B-02) |
| T-06 | study / review (czynność) i Study Screen | operation | [parafraza] nauka talii: stuknięcie w nazwę talii otwiera ekran nauki; użytkownik patrzy na pytanie, odsłania odpowiedź i ocenia, jak dobrze ją pamiętał | `docs.ankidroid.org § "Studying a Deck"`, `§ "Study Screen"` › „Basics” | `Reviewer` (legacy, domyślny) i `ReviewerViewModel` `app/ui/windows/reviewer/` za `Prefs.isNewStudyScreenEnabled` (domyślnie false, `app/settings/Prefs.kt:462`) | reviewer, flashcard viewer, „New study screen” (B-03) |
| T-07 | bury / unbury | operation + state | [parafraza] ukrywa kartę lub karty notatki do następnego dnia | `§ "App Bar"` (Study Screen) | `buryCards`/`buryNotes` `lib/sched/Scheduler.kt:231-307`; `QueueType.ManuallyBuried(-3)`/`SiblingBuried(-2)` `lib/Consts.kt:40-42` | `BURY_USER`/`BURY_SCHED`, user/sched, manual/sibling |
| T-08 | suspend / unsuspend | operation + state | [parafraza] ukrywa do ręcznego odwieszenia | `§ "App Bar"` (Study Screen) | `suspendCards`/`suspendNotes` `lib/sched/Scheduler.kt:231-307`; `QueueType.Suspended(-1)` | `isSuspended = queue.code < 0` obejmuje też zakopane (`app/ui/windows/reviewer/ReviewerViewModel.kt:546`) |
| T-09 | reset progress | operation | [parafraza] przenosi kartę na koniec kolejki nowych; czyści stan, nie historię | `§ "Edit Note Screen"` | `forgetCards` `lib/sched/Scheduler.kt:324`; `ForgetCardsDialog` `app/scheduling/` | forget, `scheduleCardsAsNew`, `resetCards`, JS `resetProgress` |
| T-10 | set due date / reschedule | operation | [parafraza] przeplanowuje jako review card na wskazany dzień | `§ "Edit Note Screen"` | `setDueDate`/`reschedCards` `lib/sched/Scheduler.kt:346-357`; `SetDueDateDialog` | `RESCHEDULE_NOTE` (`app/cardviewer/ViewerCommand.kt:58`), JS `setCardDue` |
| T-11 | leech | state (tagiem / zawieszeniem) | [parafraza] tag usuwany przy eksporcie bez harmonogramu; definicji brak | `§ "Exporting Anki Files"` | `stateIsLeech` `lib/sched/Scheduler.kt:156`; `lapse.leechAction` `lib/DeckConfig.kt:108` | obsługa w dwóch ekranach wg różnych warunków (`app/Reviewer.kt:1583-1598` vs `ReviewerViewModel.kt:543-556`) |
| T-12 | scheduler / FSRS | policy (algorytm) | „Spaced repetition (AI-optimized FSRS algorithm)” | `README.md:33` | `Scheduler` `lib/sched/Scheduler.kt`; reguły przejść: backend, poza repo | `sched`, `schedVer`, v3 (`lib/Collection.kt:252`) |
| T-13 | review history | entity (log) | [parafraza] historia powtórek, eksportowana z kolekcją i zachowywana przy reset progress | `§ "Exporting collection package"`, `§ "Edit Note Screen"` | tabela `revlog` tylko w SQL (`lib/sched/Scheduler.kt:583-589`); brak typu | revision history |
| T-14 | start of next day | policy | [parafraza] godzina, od której pokazywane są karty następnego dnia | `§ "Reviewing"` | `rolloverHour` `ac/common/utils/ext/Config.kt:87` | `rollover`, pref `dayOffset` |
| T-15 | learn ahead limit | policy | [parafraza] zachowanie, gdy w talii nic nie zostało | `§ "Reviewing"` | `learnAheadSeconds()` ← `collapseTime` `lib/sched/Scheduler.kt:688` | pref `learnCutoff`, proto `learnAheadSecs` |
| T-16 | timebox | measure | [parafraza] dzielenie sesji na bloki z komunikatem | `§ "Reviewing"` | `timeboxSecs()` ← `timeLim` `lib/sched/Scheduler.kt:690` | pref `timeLimit`, `timeLimitSecs`; „time limit” (B-11) |
| T-17 | siblings | value | „FSRS: faster calculations and better spacing of siblings.” (bez definicji) | `changelog.html:828` | niejawnie: `QueueType.SiblingBuried` `lib/Consts.kt:42` + SQL `nid = ? and id != ?` powielony w `app/Reviewer.kt:2101` i `app/servicelayer/NoteService.kt:196` | brak typu |
| T-18 | undo | operation | [parafraza] cofa ostatnią odpowiedź; usunięcie talii da się cofnąć | `§ "App Bar"`, `§ "Other Deck Actions"` | `undoAvailable()` `app/Undo.kt:16-30`; `undoableOp` `ac/observability/OpChangesNotifier.kt:24` | wpis cofania tworzy backend |

### Core — Tworzenie treści (notatka → karty)

| id | termin | rodzaj | definicja | źródło | w kodzie | inne nazwy w kodzie |
|---|---|---|---|---|---|---|
| T-19 | note | entity | [parafraza] dodanie notatki tworzy nowe fiszki; „użytkownik tworzy notatki (pola + typ notatki → karty)” | `§ "Getting started"`; `context/map/repo-map.md:15` | `Note` `lib/Note.kt:19` | fact (`fact_adder_intent_title`), `CardEditor*`, intencja `CREATE_FLASHCARD` (`app/NoteEditorFragment.kt:2861`), „card” w etykietach (B-08) |
| T-20 | note type | entity | [parafraza] typ wybierany przy dodawaniu, zarządzany w „Manage note types” | `§ "Add Note Screen"`, `§ "Advanced Actions"` | `NotetypeJson` „a.k.a. Model” `lib/NotetypeJson.kt:26`; `Notetypes` `lib/Notetypes.kt:56` | Model, `mid`, `curModel`, `modelId`, URI `models`, zasoby `model_*`, diagram `models` |
| T-21 | field | value | [parafraza] pola notatki pod selektorem talii | `§ "Add Note Screen"` | `Field` `lib/Field.kt:43` | `flds`, fieldModel (diagram) |
| T-22 | card template | entity (część note type) | [parafraza] szablon karty pisany przez użytkownika lub autora talii, może definiować funkcje JS | `§ "Custom Card Layout"`, `§ "User Actions"` | `CardTemplate` `lib/CardTemplate.kt:46` | „Card types” (`common/android/src/main/res/values/01-core.xml:107`), `CardTypeName`, `tmpls`, cardModel (B-01) |
| T-23 | cloze deletion | value / operation | „New Cloze syntax: {{c1,2,3::text}} to hide text on cards 1, 2 and 3.” | `changelog.html:807` | `NoteTypeKind.Cloze` `lib/Consts.kt:86-91` | `isCloze` |
| T-24 | Image Occlusion | value (rodzaj typu notatki) | brak definicji; „display text annotations during review” | `changelog.html:816` | `addImageOcclusionNoteRaw` `app/pages/PostRequestHandler.kt:168-172` | IO, `IMG_OCCLUSION` |
| T-25 | tag | value | [parafraza] dialog dodawania/usuwania tagów notatki; „parent tags” | `§ "Add Note Screen"`; `changelog.html:610-622` | `TagsDialog` `app/dialogs/tags/`; separator `"::"` `app/dialogs/tags/TagTree.kt:184` | — |
| T-26 | marked | state (realizowany tagiem) | [parafraza] dodaje tag „marked” do notatki | `§ "App Bar"` (Study Screen) | `MARKED_TAG = "marked"` `app/servicelayer/NoteService.kt:191` (+ 7 literałów) | JS `markCard`/`cardMark` (choć tag jest na notatce) |
| T-27 | flag | state (karty) | [parafraza] kolorowa flaga: red, orange, green, blue | `§ "App Bar"` (Study Screen) | `Flag` NONE..PURPLE `app/Flag.kt:42-64` | 3 bity `cards.flags`; `SearchNode.Flag` z innymi kodami (`app/Flag.kt:115-116`) |
| T-28 | empty card | state | [parafraza] akcja usuwa puste karty z kolekcji | `§ "Advanced Actions"` | `EmptyCardsResult` + `removeCardsAndOrphanedNotes` `app/deckpicker/DeckPickerViewModel.kt:313-331` | — |
| T-29 | note fields check | value | „Blokują: EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE i UNRECOGNIZED.” | `context/changes/note-save-flow/research.md:63` | `NoteFieldsCheckResult` `app/NoteFieldsCheckResult.kt:36-62` → backend `noteFieldsCheck` `lib/Note.kt:258` | duplicate / „dupe” (`setDupeStyle`) |
| T-30 | media | value | „supported flashcard contents: text, images, sounds, video, mathjax, LaTeX” | `fastlane/.../full_description.txt:10` | `Media` `lib/Media.kt` | `collection.media` |

### Supporting — Organizacja kolekcji, cykl życia, sync, integracje, przypomnienia, profile

| id | termin | rodzaj | definicja | źródło | w kodzie | inne nazwy w kodzie |
|---|---|---|---|---|---|---|
| T-31 | collection | entity | [parafraza] całość danych użytkownika; eksport „entire collection” obejmuje historię | `§ "Exporting collection package"`; `docs/multiprofile/README.md:18` | `Collection` `lib/Collection.kt:133` | `col`, `collection.anki2` |
| T-32 | deck | entity | „Create your own flashcard decks or download free decks” (definicji brak) | `fastlane/.../full_description.txt:5` | `Deck` „Wraps legacy deck JSON” `lib/Deck.kt:20-21`; `Decks` | `did`/`DeckId`, `DeckNode`, `SelectableDeck.Deck`, `Normal`/`Regular` (B-10) |
| T-33 | subdeck | entity (hierarchia) | [parafraza] podtalia o nazwie `PARENT::CHILD` | `§ "Other Deck Actions"` | separator `"::"` `lib/Decks.kt:738`; `getSubdeckName` `:685-698` | child deck |
| T-34 | filtered deck | entity | [parafraza] tymczasowa talia z kartami wybranymi wg kryteriów; rebuild, empty | `§ "Filtered Decks"` | `Deck.isFiltered` `lib/Deck.kt:34` | dynamic, `dyn`, `isDynamic`, cram, `rebuildCram`/`emptyCram` (`app/StudyOptionsFragment.kt:303-309`) |
| T-35 | original deck | value | [parafraza] talia, do której wraca karta z filtered deck | `§ "Filtered Decks"` | `oDid`, `currentDeckId() = oDid.ifZero { did }` `lib/Card.kt:248` | home deck (`FlashCardsContract` `ORIGINAL_DECK_ID`), `odid`, `originalDeckId` |
| T-36 | Default deck | entity | brak definicji; KDoc `addNote` rzuca „przy braku talii Default” | `context/changes/note-save-flow/research.md:244` | `DEFAULT_DECK_ID = 1L` `lib/Consts.kt:135` | „Default” (B-04) |
| T-37 | deck options | policy (konfiguracja nauki) | [parafraza] opcje nauki specyficzne dla talii | `§ "Other Deck Actions"` | `DeckConfig` `lib/DeckConfig.kt:26`; strona `DeckOptions` `app/pages/DeckOptions.kt:48` | `conf`; „preset” w tym znaczeniu: brak (szukano `preset` w kodzie produkcyjnym: tylko „Presets” wyszukiwania `app/browser/search/AdvancedSearchFragment.kt:108`) |
| T-38 | custom study | operation | [parafraza] gotowe presety nauki poza harmonogramem; najprostszy sposób na filtered deck | `§ "Other Deck Actions"`, `§ "Filtered Decks"` | `CustomStudyDialog` `app/dialogs/customstudy/` | `CustomStudyRequest.Cram` |
| T-39 | collection package / deck package | value | [parafraza] collection package zastępuje całą zawartość, deck package się scala | `§ "Importing Anki Files"` | `importColpkg` `ac/CollectionManager.kt:563-579`; eksport `.colpkg` `app/export/ExportDialogFragment.kt:271` | `.colpkg`, `.apkg`; „collection.apkg” w podręczniku (D-11) |
| T-40 | shared deck | entity (zewnętrzna) | [parafraza] talia innego użytkownika pobierana z AnkiWeb | `§ "Add button"` | `SharedDecksActivity` `app/shareddeck/` | premade decks, „Download deck” |
| T-41 | backup | entity | [parafraza] automatyczna kopia przy starcie, gdy minęło ponad 5 h; 8 ostatnich; bez mediów | `§ "Automatic Backups"` | `performBackupInBackground` `app/BackendBackups.kt:27-32`; `BackupManager` | backup limits (daily/weekly/monthly) |
| T-42 | sync | operation | [parafraza] wysyłane są tylko zmiany od ostatniej synchronizacji | `§ "Via Cloud Sync"` | `app/Sync.kt`; `SyncWorker` `app/worker/SyncWorker.kt` | auto-sync, media sync (`SyncMediaWorker`) |
| T-43 | full sync | operation | [parafraza] wymuszenie pełnego uploadu lub downloadu | `§ "Advanced"` | `modSchema(check)` / `ConfirmModSchemaException` `lib/Collection.kt:388-400` | one-way sync, schema modified, `scm`, `launchCatchingRequiringOneWaySync` |
| T-44 | merge conflict | event | [parafraza] gdy nie da się scalić, użytkownik wybiera stronę, która nadpisze drugą | `§ "Dealing with merge conflicts on AnkiWeb"` | `ConflictResolution` `app/Sync.kt:52-55` | `ChangesRequired.FULL_SYNC` |
| T-45 | AnkiWeb | role (usługa) | „Opt-in synchronization uses the non-libre AnkiWeb service by default” | `fastlane/.../full_description.txt:38` | konto `hkey`/`username` (`AnkiDroid/src/main/res/values/preferences.xml:28-29`), `SyncAuth` `ac/sync/SyncAuth.kt:15-19` | sync account |
| T-46 | custom sync server | role | „…an instance of the unofficial Anki Sync Server” | `fastlane/.../full_description.txt:38` | `AnkiDroid/src/main/res/xml/preferences_custom_sync_server.xml` | — |
| T-47 | Anki / pylib compatibility | policy | „It is fully compatible with the spaced repetition software Anki (including synchronization)” | `fastlane/.../full_description.txt:1` | `@LibAnkiAlias` `lib/utils/LibAnkiAlias.kt:5-12` (249 użyć), `@NotInPyLib` (62) | upstream |
| T-48 | add by intent / AnkiDroid API | role (klient zewnętrzny) | „Add cards by intent from other applications like dictionaries” | `README.md:35` | `FlashCardsContract` `api/.../FlashCardsContract.kt`; `AddContentApi`; `CardContentProvider` `app/provider/` | „cards” = notatki |
| T-49 | JavaScript API | policy (granica zaufania) | „JavaScript API: blocked calls which could read and modify cards (other than the currently selected card)” | `changelog.html:737` | `AnkiDroidJsAPI` `app/AnkiDroidJsAPI.kt`; `requirePermission` `app/security/AppPermissions.kt:80-89` | JS API contract 0.0.3 |
| T-50 | deck developer | role | [parafraza] autor szablonu, który może definiować funkcje JS | `§ "User Actions"` | `cardSuppliedDeveloperContact` `app/AnkiDroidJsAPI.kt:112` | developer contact |
| T-51 | Review Reminder | entity | „A recurring, scheduled notification that reminds the user to review their Anki cards.” | `docs/review_reminders/README.md:7` | `ReviewReminder` `app/reviewreminders/ReviewReminder.kt:215` | reminder |
| T-52 | ReviewReminderScope | value | „Either a specific deck (deck-specific) or the overall collection (app-wide).” | `docs/review_reminders/README.md:9` | `ReviewReminderScope.Global/DeckSpecific` `app/reviewreminders/ReviewReminder.kt:137-149` | klucze `app_wide`, `deck_<did>` (B-05) |
| T-53 | Card Trigger Threshold | measure | „The number of cards that must be due in a review reminder's scope for the review reminder to fire.” | `docs/review_reminders/README.md:11` | `cardTriggerThreshold` `app/services/NotificationService.kt:214` | threshold filter |
| T-54 | Fire / Notification | event | „The act of a review reminder displaying an OS-enabled notification to the user.” | `docs/review_reminders/README.md:10` | `handleReviewReminderNotification` `app/services/NotificationService.kt:108-163` | `latestNotifTime` (B-09) |
| T-55 | orphaned review reminder | state | „mark it as "orphaned" (i.e. its associated deck no longer exists)” | `docs/review_reminders/README.md:149-153` | **BRAK w kodzie** jako stan przypomnienia (szukano `orphan` w `AnkiDroid/src/main/java` i `res`: dla przypomnień tylko komentarz `ReviewReminder.kt:259`). To samo słowo w kodzie znaczy też „notatka bez kart” (B-13) | zachowanie bez nazwy: przerwanie, gdy talii nie ma w drzewie (`NotificationService.kt:199-205`) |
| T-56 | snooze | operation | „Notifications can be snoozed … either for five minutes or for one hour.” | `docs/review_reminders/README.md:214` | `SnoozeService`; `scheduleSnoozedNotification` `app/reviewreminders/ReviewReminderAlarmManager.kt:285-326` | — |
| T-57 | legacy notifications | policy | „…the legacy notifications system, which review reminders replace.” | `docs/review_reminders/README.md:27` | `triggerNotificationFor` `app/services/NotificationService.kt:366-380`; `@LegacyNotifications` `common/src/main/java/com/ichi2/anki/common/annotations/LegacyNotifications.kt:6-15` | „More than n cards due” |
| T-58 | only notify if no reviews | policy (warunek fire) | przykład opcji zaawansowanej | `docs/review_reminders/README.md:35` | `onlyNotifyIfNoReviews` (`app/reviewreminders/AddEditReminderDialog.kt:135`) | — |
| T-59 | profile | entity | (bez jednozdaniowej definicji) cykl życia: dodanie, przełączenie, usunięcie | `docs/multiprofile/README.md:129-169` | `ProfileManager` `app/multiprofile/ProfileManager.kt:33` | Default profile (B-04) |
| T-60 | ProfileId | value | „Immutable string identifier. … **Never the user's display name.**” | `docs/multiprofile/README.md:13` | `ProfileId` `app/multiprofile/ProfileId.kt:12-28` | `profileID: String` (`ReviewReminder.kt:222`), `PROFILE_ID: Int = 0` (`ReviewRemindersDatabase.kt:44`) |
| T-61 | ProfileMetadata | value | „User-visible data about a profile: `displayName`, `version`, `createdTimestamp`.” | `docs/multiprofile/README.md:14` | `ProfileMetadata` `app/multiprofile/ProfileManager.kt:80` | — |
| T-62 | Global Profile Registry | entity | „A single `SharedPreferences` file shared across the whole app.” | `docs/multiprofile/README.md:15` | `profileRegistry`, plik `profiles_prefs` `app/multiprofile/ProfileManager.kt:766-767` | — |
| T-63 | Profile collection directory | value | „The absolute path stored in `PREF_COLLECTION_PATH` ("deckPath")” | `docs/multiprofile/README.md:18` | `PREF_COLLECTION_PATH = "deckPath"` `ac/common/storage/CollectionHelper.kt:32` | deckPath |
| T-64 | registered / dormant profile | state | „The profile is now *registered* but *dormant*.” | `docs/multiprofile/README.md:138` | **BRAK w kodzie** jako stan (szukano `dormant|registered` w `app/multiprofile/`: tylko KDoc „registered profiles” `ProfileManager.kt:114`) | — |

**Liczby.** Dowody: 85 terminów w dokumentach (`evidence/1-docs-language.md`), 26 pojęć rozpisanych po warstwach w kodzie (`evidence/2-code-language.md`). W tabeli: 64 terminy (30 Core, 34 Supporting). Generic tylko jako liczba: 3 terminy telemetrii (analytics opt-in, crash reporting, `client_id`); 6 nazw ekranów z dokumentów złożyłem w T-06 i nazwy pokrewne. **Missing in code:** 2, oba to *stany* (T-55, T-64); encje, wartości, operacje i miary: 0. Nazwa *thesis* (spaced repetition) jest wymieniona, ale nie liczona.

**Pojęcia tylko w kodzie:**
- ease factor (`Card.factor`, `easeFactor`, `sm2_factor`, `lib/Card.kt:85`, `:145`) — *nie ma go w próbce dokumentów*;
- wersja schedulera v1/v2/v3 (`lib/Collection.kt:218-262`) — *nie ma go w próbce dokumentów*;
- tryb przeglądarki Cards/Notes i `CardOrNoteId` (`feature/browse/.../CardOrNoteId.kt:22-23`) — *nie ma go w próbce dokumentów*;
- deck override, czyli talia domyślna szablonu (`lib/CardTemplate.kt:34`, `app/CardTemplateEditor.kt:1425`) — *nie ma go w próbce dokumentów*;
- language hint pola (`ad-hint-locale`, `app/servicelayer/LanguageHintService.kt:42`) i przypisania języka TTS (`app/MetaDB.kt:76-82`) — podręcznik ma sekcję „Automatic Language Selection”, której agent dokumentów nie rozpisał: *nie ma go w próbce dokumentów*;
- saved search (`savedFilters`, `ac/common/utils/ext/Config.kt:115`) — *nie ma go w próbce dokumentów*;
- wybór lokalizacji magazynu przed otwarciem kolekcji (`StorageDecision`, `ac/common/storage/StorageDecision.kt:5-17`) — *nie ma go w próbce dokumentów*;
- metered sync policy (`app/sync/MeteredSyncPolicy.kt:17-61`) — *nie ma go w próbce dokumentów*;
- `QueueType.DayLearnRelearn`/`Preview` (`lib/Consts.kt:37-58`) — *szukano w dokumentach* (podręcznik nie zna relearning ani preview queue).

## Wiele znaczeń i granice kontekstów

| id | słowo | znaczenie A (kontekst, źródło) | znaczenie B (kontekst, źródło) | sugerowane nazwy |
|---|---|---|---|---|
| B-01 | card type | Harmonogram: stan karty `CardType` New/Lrn/Rev/Relearning (`lib/Consts.kt:10-19`; kontrakt `Card.TYPE`) | Tworzenie treści: szablon typu notatki, ekran „Card types” (`common/android/src/main/res/values/01-core.xml:107`; `app/notetype/RenameCardTypeDialog.kt:17`; komentarz `lib/Card.kt:38`) | **card state** / **card template** |
| B-02 | ease | Sesja nauki: ocena odpowiedzi, przycisk (`lib/sched/Ease.kt:12`; `answer_ease`; `app/AbstractFlashcardViewer.kt:1872-1875`) | Algorytm harmonogramu (SM-2): współczynnik łatwości (`lib/Card.kt:85`, `:145`; „Ease” w `app/browser/search/AdvancedSearchFragment.kt:169`) | **rating** / **ease factor** |
| B-03 | review | Nauka (czynność): „reminds the user to review” (`docs/review_reminders/README.md:7`) | Stan karty „review card” (`§ "Deck Counts"`; `docs/review_reminders/README.md:40`) oraz ekran „reviewer” (`:21`, `app/Reviewer.kt`) | **study** (czynność) / **review card** (stan) / **Study Screen** (UI) |
| B-04 | Default | Profile: `ProfileId.DEFAULT = "default"` (`app/multiprofile/ProfileId.kt:16`; `docs/multiprofile/README.md:13`) | Organizacja kolekcji: talia o id 1 (`lib/Consts.kt:135`; `context/changes/note-save-flow/research.md:244`) | **default profile** / **Default deck** |
| B-05 | global / app-wide | Przypomnienia: zakres = cała kolekcja bieżącego profilu (`ReviewReminderScope.Global`, `docs/review_reminders/README.md:9`) | Profile: plik wspólny dla wszystkich profili (`docs/multiprofile/README.md:53-54`) | **collection-wide** / **install-wide** |
| B-06 | preferences / settings | Profil/urządzenie: SharedPreferences z przestrzenią nazw profilu (`app/multiprofile/ProfileContextWrapper.kt:112-126`; „All user preferences are per-profile”, `docs/multiprofile/README.md:40`) | Kolekcja: konfiguracja synchronizowana z kolekcją (`app/utils/CollectionPreferences.kt:17-19`; zapis z ekranu ustawień `app/preferences/ReviewingSettingsFragment.kt:38-56`) | **profile setting** / **collection setting** |
| B-07 | deck options | Harmonogram: opcje nauki talii (`DeckConfig`, strona `deck-options`, `app/pages/DeckOptions.kt:48`) | Profile: plik preferencji `profile_<id>_deck_options.xml` (`docs/multiprofile/README.md:86`); w kodzie nie znaleziono pliku prefs o tej nazwie (szukano `deck_options` w `AnkiDroid/src/main/java`, `common`, `anki-common`: tylko id menu) | **deck options** (tylko A); przykład B do korekty |
| B-08 | card / flashcard | Język użytkownika i sklepu: fiszka = to, co użytkownik dodaje („Add cards by intent”, `README.md:35`; „AnkiDroid card” jako tytuł dodawania, `common/android/src/main/res/values/02-strings.xml:127`) | Tworzenie treści: karta generowana z notatki (`lib/Card.kt:58`; `§ "Add Note Screen"`) | **note** (co się dodaje) / **card** (co się studiuje) |
| B-09 | notification | Przypomnienia: jedno odpalenie przypomnienia (`docs/review_reminders/README.md:8`) | Legacy: „More than n cards due” (`§ "Notifications"`; `app/services/NotificationService.kt:366-380`) oraz powiadomienia sync (`app/worker/SyncWorker.kt:101-110`) | **reminder notification** / **due-count notification** / **sync notification** |
| B-10 | deck | Organizacja kolekcji: jednostka z kartami (`lib/Deck.kt:20`) | Wymiana: plik do pobrania/importu („Download deck”, `02-strings.xml:301`; „Deck package (.apkg)”, `03-dialogs.xml:198`) | **deck** / **deck package**, **shared deck** |
| B-11 | time limit | Sesja nauki: maksymalny czas odpowiedzi `maxTaken` (`lib/Card.kt:251-257`) | Sesja nauki: timebox (`timeLim`, „Timebox time limit”, `10-preferences.xml:161`) | **max answer time** / **timebox** |
| B-13 | orphan | Przypomnienia: przypomnienie, którego talia już nie istnieje (`docs/review_reminders/README.md:149-153`; w kodzie tylko komentarz `app/reviewreminders/ReviewReminder.kt:259`) | Tworzenie treści: notatka bez kart, np. po usunięciu szablonu (`app/CardTemplateEditor.kt:1142-1150`, `:1473-1482`; `removeCardsAndOrphanedNotes` w `app/deckpicker/DeckPickerViewModel.kt:329`) | **orphaned reminder** / **orphan note** |
| B-12 | type (tylko kod) | `cards.type` = stan karty, `NotetypeJson.type` = Std/Cloze (`lib/NotetypeJson.kt:179-183`) | `revlog.type` (kody nieznane, backend) i parametr `type: DeckConfigId` jako flaga „filtrowana” (`lib/Decks.kt:124-136`) | nazwy z B-01; `isFiltered` zamiast `type` |

Wniosek o granicach: AnkiDroid nie ma własnego modelu rdzenia. Kontekst **Anki (upstream)**, czyli `lib/`, protobuf i backend, jest przejmowany 1:1 (`libanki/README.md:3`, `@LibAnkiAlias`). Na nim siedzą konteksty własne AnkiDroid: **Przypomnienia**, **Profile**, **Integracje** (ContentProvider, JS API) i **Ekrany**. Słowa przeciekają między nimi bez tłumaczenia (B-01, B-02, B-08). Publiczny kontrakt API utrwala nazwy legacy (`Model`, `mid`) i wersjonuje je (`api/.../FlashCardsContract.kt:394`).

## Subdomeny (krok 2)

Celów produktu nie ma w PRD. Opieram się na opisie w sklepie i README (cele w `evidence/0-documents.md`). Brak success criteria i non-goals.

| subdomena | klasa | pojęcia | dlaczego |
|---|---|---|---|
| Nauka i harmonogram | **Core** | T-01…T-18 | „AnkiDroid lets you learn flashcards very efficiently by showing them just before you will forget.” (`fastlane/.../full_description.txt:1`); FSRS w `README.md:33`. Sens produktu. Algorytm i przejścia stanów to backend, poza repo; przewaga AnkiDroid leży w ekranie nauki na telefonie („Study … wherever and whenever you want”, `:3`). |
| Tworzenie treści (notatka → karty) | **Core** | T-19…T-30 | „Create your own flashcard decks …” (`:5`), „Add material … directly through AnkiDroid. The application even supports adding material automatically from a dictionary!” (`:7`). Bez treści nie ma nauki; edytor jest strefą ryzyka nr 3 mapy (`context/map/repo-map.md`). |
| Organizacja kolekcji (talie, talie filtrowane, opcje, custom study) | Supporting | T-31…T-38 | Potrzebna do nauki i specyficzna dla Anki, ale model jest kopią upstream (`libanki/README.md:3`), więc nie tu AnkiDroid wygrywa. |
| Synchronizacja i zgodność z Anki | Supporting | T-42…T-47 | „fully compatible with … Anki (including synchronization)” (`:1`) to gwarancja produktu, ale mechanizm należy do backendu i AnkiWeb. |
| Cykl życia kolekcji (backup, import/eksport, shared decks) | Supporting | T-39…T-41 | „full backup system”, „import existing collection files” (`:29`, `:25`). |
| Integracje (ContentProvider/API, intencje, JS API) | Supporting | T-48…T-50 | „add cards by intent from other applications like dictionaries” (`:27`); publiczny, wersjonowany kontrakt. |
| Przypomnienia i powiadomienia | Supporting | T-51…T-58 | Specyficzne dla mobile; własny schemat i migracje AnkiDroid (`app/reviewreminders/ReviewReminderSchema.kt:14-78`). |
| Profile | Supporting | T-59…T-64 | Specyficzne dla AnkiDroid, w budowie (`docs/multiprofile/README.md:3-6`). |
| Widżety | Supporting (peryferyjna) | progress widget, liczniki w `ankidroid.db` | „Progress widget” (`README.md:27`). |
| Telemetria i prywatność | Generic | analytics opt-in, crash reporting, `client_id` | GA4 i ACRA; rozwiązanie dostawcy (`docs/analytics/README.md:3`). Polityki prywatności z `:40-42` sklepu zostają w części Niezmienniki. |
| Ustawienia aplikacji, motyw, TTS, whiteboard, nagrywanie | Generic | — | Rozwiązania platformowe, bez reguł biznesowych. |

## Niezmienniki i polityki (krok 3)

Status: **enforced**, **declared**, **ignored**, **contradicted**, **undocumented**; dla reguł, których jedyny strażnik siedzi w Rust, piszę **backend, poza repo** (bez oceny).

### A. Notatka z kartami (agregat, Core)

| id | niezmiennik (cytat) | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-01 | „Blokują: EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE i UNRECOGNIZED.” (przy dodaniu notatki) | `context/changes/note-save-flow/research.md:63` | **declared** (po `02`: naruszana w kanałach bez sprawdzenia [E]) | `app/NoteEditorFragment.kt:1361-1369`, `app/instantnoteeditor/InstantEditorViewModel.kt:139` → backend `noteFieldsCheck` (`lib/Note.kt:258`) | Bez sprawdzenia w Kotlinie dodają: ContentProvider `insert`/`bulkInsert` (`app/provider/CardContentProvider.kt:984`, `:935`) i strona IO (`app/pages/PostRequestHandler.kt:168-172`; walidacja strony to backend, poza repo). `skipClozeCheck` pomija wszystkie stany, nie tylko MISSING_CLOZE (`InstantEditorViewModel.kt:134-136`). Czy `addNote` w backendzie sam odrzuca: nie, sonda z `02` pokazała, że `libanki` i backend przyjmują notatkę z pustym pierwszym polem (`evidence/5-invariant-probe.md`, P1–P5) [E]. |
| R-02 | [parafraza] zmiana talii w edytorze notatki dotyczy wybranej karty | `docs.ankidroid.org § "Edit Note Screen"` | **contradicted** | — | `app/NoteEditorFragment.kt:1374-1379` przenosi `getAffectedCards()` (`:1437-1444`), czyli wszystkie karty z argumentu. Przeglądarka podaje całe rodzeństwo (tryb Notes) albo wszystkie zaznaczone karty, także innych notatek (tryb Cards), `app/browser/CardBrowserViewModel.kt:382-396`. → D-01 |
| R-03 | [parafraza] usunięcie notatki usuwa notatkę i wszystkie jej karty | `§ "App Bar"` (Study Screen) | backend, poza repo | `removeNotes` przez `undoableOp` (`app/browser/CardBrowserViewModel.kt:901`) | Potwierdzenie niespójne: stary reviewer pyta (`app/AbstractFlashcardViewer.kt:810-832`), nowy reviewer (`app/ui/windows/reviewer/ReviewerViewModel.kt:350-357`) i przeglądarka (`app/browser/CardBrowserFragment.kt:1813-1819`) nie. Wszędzie jest undo. |
| R-04 | „gdy brak talii albo jest filtrowana, `defaults.deckId`” (nowa notatka nie trafia do talii filtrowanej) | `context/changes/note-save-flow/research.md:268` | **enforced** | `app/NoteEditorFragment.kt:801-804`; `app/instantnoteeditor/InstantEditorViewModel.kt:94-103`; provider `app/provider/CardContentProvider.kt:903-905`; fallback backendu (`lib/Collection.kt:712-715`) | Strażnik po stronie danych: backend, poza repo. |
| R-05 | „Część nośna, czyli ochrona przed podwójnym dodaniem z #17375, musi zostać.” | `context/changes/refactor-opportunities/research.md:56` | **enforced** (client-only, z natury: kliknięcia) | `app/NoteEditorFragment.kt:1325-1331`, `:1361` (`RunOnlyOnce`) | Wyjątek z `addNoteJob` biegnie poza `launchCatchingTask` i prawdopodobnie kończy się crashem (`context/changes/note-save-flow/research.md:67`, [I]). |
| R-06 | [parafraza] zmiana typu notatki na typ z mniejszą liczbą kart zachowuje pierwsze n kart | `§ "Edit Note Screen"` | backend, poza repo | jeden `changeNotetypeOfNotes` w `withCol` (`app/dialogs/ChangeNoteTypeViewModel.kt:363-397`) | — |

### B. Karta i jej stan w harmonogramie (agregat, Core)

Kotlin nigdy sam nie przypisuje `queue` ani `type` (wzorzec `\.(queue|type)\s*=\s*(QueueType|CardType)` w kodzie produkcyjnym: 0 trafień, `evidence/2-code-language.md`). Wszystkie przejścia zleca backendowi.

| id | niezmiennik | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-07 | [parafraza] Bury ukrywa do następnego dnia; Suspend do ręcznego odwieszenia | `§ "App Bar"` (Study Screen) | backend, poza repo | zlecenia `lib/sched/Scheduler.kt:231-307` | `isSuspended` w nowym reviewerze obejmuje też zakopane (`ReviewerViewModel.kt:546`); KDoc `buriedOrSuspended()` opisuje odwrotność (`lib/Consts.kt:61-63`). |
| R-08 | [parafraza] reset progress przenosi kartę na koniec kolejki nowych; historia zostaje | `§ "Edit Note Screen"` | **contradicted** (domyślne dialogu) | `app/scheduling/ForgetCardsDialog.kt:77`, `:82` (`restoreOriginalPositionIfPossible` domyślnie `true`) | JS API `resetProgress` → `resetCards(restorePosition = false)` (`app/servicelayer/SchedulerService.kt:27-31`; `app/AnkiDroidJsAPI.kt:303-305`), więc jedna operacja ma dwie domyślne. → D-06, Q-07 |
| R-09 | „FSRS: suspended cards are excluded from rescheduling.” | `changelog.html:831` | backend, poza repo | — | — |
| R-10 | [parafraza] domyślnie 20 nowych kart dziennie | `§ "Deck Counts"` | backend, poza repo | `new.perDay` (`lib/DeckConfig.kt:56-127`) | — |

### C. Typ notatki: schemat pól i szablonów (agregat, Core; wiąże się z Synchronizacją)

| id | niezmiennik | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-11 | „note-types ma krytyczność high (zmiany schematu wymuszają full sync)” | `context/map/repo-map.md:151` | **declared** | `lib/Collection.kt:388-400` (`modSchema(check)` → `ConfirmModSchemaException`); `app/sync/SchemaChanges.kt:29-47`, `:82-99`; edytory pól i szablonów (`evidence/3-code-rules-screens.md` § C) | ContentProvider dodaje pole i szablon bez `modSchema`: `addFieldLegacy`/`addTemplate` → `save` → `update(skipChecks = preserveUsnAndMtime = true)` (`lib/Notetypes.kt:381-389`, `:495-503`, `:71-78`, `:233-246`); catch `ConfirmModSchemaException` w providerze jest martwy (`app/provider/CardContentProvider.kt:1087-1088`, `:1110-1111`). Trasa WebView `changeNotetype` bez dialogu (`app/pages/PostRequestHandler.kt:117`), dziś nieotwierana. Edytor szablonów oznacza schemat jeszcze przed zapisem (`app/CardTemplateEditor.kt:1620`). Czy backend sam ustawia `scm`: Q-02. → D-04 |

### D. Talia i talia filtrowana (agregat, Supporting)

| id | niezmiennik | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-12 | [parafraza] karty z filtered deck wracają do original deck po nauce, przez Empty albo po usunięciu filtered deck | `§ "Filtered Decks"` | backend, poza repo | `currentDeckId() = oDid.ifZero { did }` (`lib/Card.kt:248`); `emptyFilteredDeck` (`lib/sched/Scheduler.kt:444`) | Przebudowa talii filtrowanej idzie bez `undoableOp`, więc bez powiadomienia (`app/deckpicker/DeckPickerViewModel.kt:352-355`, [I]). |
| R-13 | [parafraza] usunięcie talii można cofnąć z popupu | `§ "Other Deck Actions"` | **enforced** | `app/deckpicker/DeckDeletion.kt:33-49` (`mergeUndoEntries`); test `DeckDeletionTest.kt:151` | Potwierdzenie tylko przy DEL w trybie dzielonym (`app/DeckPicker.kt:1871`); menu kontekstowe (`:1104`) i pasek (`:1584`) usuwają od razu. |

### E. Przypomnienie o powtórce (agregat, Supporting)

| id | niezmiennik | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-14 | „If the number of due cards is greater than or equal to the card trigger threshold, the review reminder fires” | `docs/review_reminders/README.md:18-19` | **enforced** | `app/services/NotificationService.kt:196-214`; testy `NotificationServiceTest.kt:102-496` | Liczy z `deckDueTree()`; że węzeł wlicza podtalie: backend, poza repo [I]. |
| R-15 | „A `ReviewReminder` is (essentially) immutable and must be destroyed and recreated with a new ID to be modified. This ensures no two reminders will have the same ID.” | `docs/review_reminders/README.md:119-120` | **declared** | nowe ID przy każdej edycji (`app/reviewreminders/ReviewReminder.kt:233-242`) | Usunięcie i wstawienie to dwa osobne kroki (`app/reviewreminders/ScheduleRemindersFragment.kt:483-495`). Przydział ID to odczyt i zapis bez blokady (`ReviewReminder.kt:36-41`). → D-08 |
| R-16 | „Notifications do not fire for these orphaned review reminders” | `docs/review_reminders/README.md:150` | **enforced** | `NotificationService.kt:199-205` | Stan „orphaned” nie istnieje w kodzie (T-55). |
| R-17 | „only one notification is actually sent to the user” | `docs/review_reminders/README.md:206-208` | **enforced** | `app/reviewreminders/ReviewRemindersDatabase.kt:402-447`; `ReviewReminder.kt:288-305` | — |
| R-18 | „If a migration fails, the app intentionally does not crash … the failing review reminders are deleted” | `docs/review_reminders/README.md:134-136` | **enforced** | `ReviewRemindersDatabase.kt:234-253` (usuwa klucz, raport, dialog później `:450-461`) | Silently corrects, zgodnie z dokumentem. |
| R-19 | „a fragile invariant” (przypomnienie zakresu A zapisane pod kluczem zakresu B) | `docs/review_reminders/README.md:168-170` | **declared** | dokument sam mówi, że nic tego strukturalnie nie pilnuje | — |

### F. Powiadomienie legacy (polityka, Supporting)

| id | polityka | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-20 | „More than %d cards due” (etykieta) i [parafraza] podręcznika: powiadomienie, gdy due jest więcej niż n | `common/android/src/main/res/values/10-preferences.xml:132`; `§ "Notifications"` | **contradicted** | — | `if (dueCardsCount >= minCardsDue)` (`app/services/NotificationService.kt:379`). Nowe przypomnienia celowo używają ≥ (R-14), a nadal domyślny jest system legacy (`Prefs.newReviewRemindersEnabled` domyślnie false, `app/settings/Prefs.kt:309`). → D-03 |

### G. Profil (agregat, Supporting)

| id | niezmiennik | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-21 | „Never the user's display name.” (ProfileId) | `docs/multiprofile/README.md:13` | **enforced** | `app/multiprofile/ProfileId.kt:16-28` | — |
| R-22 | „profiles cannot see each other's settings” | `docs/multiprofile/README.md:16` | **enforced** | `app/multiprofile/ProfileContextWrapper.kt:112-126` przez `app/AnkiDroidApp.kt:155-158` | `PROFILE_ID: Int = 0` w nazwie pliku przypomnień (`ReviewRemindersDatabase.kt:44-49`); izolację daje wrapper, a stała myli. |
| R-23 | „Refuse to delete the currently-active profile.” | `docs/multiprofile/README.md:165` | **enforced** | `app/multiprofile/ProfileManager.kt:403-411` | Brak synchronizacji (TODO `:396-401`); UI usuwania to zaślepka (`app/preferences/profiles/SwitchProfilesViewModel.kt:140-143`). |
| R-24 | „**Registry removal:** only after all files are confirmed gone” | `docs/multiprofile/README.md:169` | **declared** | kolejność: pliki, potem rejestr (`ProfileManager.kt:393-394`, `:439`) | Wynik `deleteRecursively()` jest tylko logowany (`:423-424`), wynik `entry.delete()` ignorowany (`:536`). Rejestr znika też przy częściowej porażce bez wyjątku. → D-09 |
| R-25 | „only removes a whitelist of known AnkiDroid filenames” | `docs/multiprofile/README.md:161-163` | **enforced** | `ProfileManager.kt:531-547` | — |
| R-26 | przełączenie profilu wymaga restartu aplikacji | `docs/multiprofile/README.md:142-145` | **enforced** | `app/multiprofile/AppRestart.kt:33-57` | — |

### H. Prywatność i telemetria (polityki, Generic)

| id | polityka | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-27 | „Default state: **opted out**.” | `docs/analytics/README.md:42` | **enforced** | `analytics_opt_in_v2` (`common/src/main/java/com/ichi2/anki/common/analytics/Analytics.kt:36`), domyślnie false | — |
| R-28 | „`client_id` is a UUID generated and persisted once per install … and survives profile switches.” | `docs/analytics/README.md:34-36` | **contradicted** [I] | — | `getSharedPreferences("analyticsPrefs")` na kontekście aplikacji (`app/analytics/AnkiDroidUsageAnalytics.kt:124`, `:228`) idzie przez `AnkiDroidApp.getSharedPreferences` (`app/AnkiDroidApp.kt:155-158`) do `ProfileContextWrapper`, który dla profilu innego niż default dodaje prefiks `profile_<id>_` (`app/multiprofile/ProfileContextWrapper.kt:116-125`). → D-05 |
| R-29 | „Opt-in / off-by-default crash reporting” | `fastlane/.../full_description.txt:40` | **enforced** | domyślnie `FEEDBACK_REPORT_ASK` (`app/AcraCrashReporter.kt:228`) | — |

### I. Synchronizacja (polityki, Supporting)

| id | polityka | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-30 | „Opt-in synchronization uses the non-libre AnkiWeb service by default” | `fastlane/.../full_description.txt:38` | **enforced** | `app/Sync.kt:57-72`, `:100` (`syncAuth() ?: return`) | — |
| R-31 | [parafraza] przy konflikcie użytkownik wybiera stronę, a druga traci zmiany od ostatniego sync | `§ "Dealing with merge conflicts on AnkiWeb"` | **enforced** | `app/Sync.kt:226-238` (dialog); `app/worker/SyncWorker.kt:155-162` (w tle pomija) | — |

### J. Cykl życia kolekcji (polityki, Supporting)

| id | polityka | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-32 | [parafraza] backup przy starcie, gdy minęło ponad 5 h; domyślnie 8 ostatnich; bez dźwięków i obrazów | `§ "Automatic Backups"` | **contradicted** (dokument nieaktualny) | odstęp w minutach (min. 5) i retencja dzienna/tygodniowa/miesięczna (`AnkiDroid/src/main/res/xml/preferences_backup_limits.xml:13-43`); wyzwalacz to odświeżenie listy talii (`app/deckpicker/DeckPickerViewModel.kt:466`, `:486-489`); wygasanie: backend, poza repo (`lib/Collection.kt:414-424`) | → D-07 |
| R-33 | [parafraza] import collection package zastępuje całą zawartość, deck package się scala | `§ "Importing Anki Files"` | **enforced** | `ac/CollectionManager.kt:563-579` | Zgoda tylko w UI (`app/dialogs/ImportDialog.kt:60-64`); backup przed zastąpieniem: Q-09. |

### K. JS API (polityka granicy zaufania, Supporting)

| id | polityka | źródło | status | strzeżone w | luka |
|---|---|---|---|---|---|
| R-34 | „JavaScript API: blocked calls which could read and modify cards (other than the currently selected card)” | `changelog.html:737` | **enforced** (dla innych notatek) | `app/AnkiDroidJsAPI.kt:442-448` (`addTagToNote` dla innej notatki), `:575` (`searchCardWithCallback`); `app/security/AppPermissions.kt:80-89` | `buryNote`/`suspendNote` (`app/AnkiDroidJsAPI.kt:256-278`) działają na całym rodzeństwie bez opt-in. Czy rodzeństwo to „inne karty”: Q-04. JS API działa tylko w legacy `Reviewer` (`evidence/3-code-rules-engine.md` § F). |
| R-35 | „Reviewer: cards require permission to launch apps” | `changelog.html:727` | **enforced** | `app/security/AppPermissions.kt:47-66` | HTTP(S) znów dozwolone (`changelog.html:490`). |

### Reguły tylko w kodzie (bez dokumentu)

- **Szeregowy dostęp do kolekcji** (soft): „This guarantee does not hold if legacy code calls [getColUnsafe].” (`ac/CollectionManager.kt:151-153`). `getColUnsafe` pada 103 razy w 16 plikach, w tym we wszystkich zapisach providera i JS API (`evidence/3-code-rules-engine.md` § A).
- **Lokalizacja magazynu musi być wybrana przed otwarciem kolekcji** (hard app, `ac/common/storage/StorageDecision.kt:5-17`, `ac/CollectionManager.kt:391-409`).
- **ContentProvider:**
  - wymaga uprawnienia `READ_WRITE_DATABASE` (hard app, `app/provider/CardContentProvider.kt:283-285` i inne metody);
  - nie sprawdza duplikatów, robi to klient (`api/.../AddContentApi.kt:42`);
  - `bulkInsert` nie jest atomowy: notatka po notatce (`CardContentProvider.kt:909-943`), choć atomowe `Collection.addNotes` istnieje (`lib/Collection.kt:727-748`);
  - `answerCard`/`bury`/`suspend` łapią wyjątek i mimo to zwracają sukces (`:781`, `:1293-1330`).
- **Tylko nowe karty da się przestawić** (backend + wstępne sprawdzenie w kliencie, `app/browser/CardBrowserViewModel.kt:1881`; test `CardBrowserViewModelTest.kt:1339`).
- **Typ notatki ma ≥1 pole i ≥1 szablon; nie usuwa się ostatniego typu:** tylko UI. Hurtowe `deleteSelectedNoteTypes` omija sprawdzenie (`app/notetype/ManageNoteTypesViewModel.kt:190-193` vs `:300-345`).
- **Szablon nie może osierocić notatki** (hard app w ekranie, `app/CardTemplateEditor.kt:1125-1128`, `:1473-1494`).
- **Nazwa talii niepusta i unikalna** (soft): dialog blokuje, ale `decks.id(name)` po cichu zwraca istniejącą talię (`lib/Decks.kt:123-131`).
- **Karty nie trafiają do talii filtrowanej:** hard app w providerze (`CardContentProvider.kt:610`), client-only w przeglądarce (`app/browser/CardBrowserFragment.kt:1669-1680`).
- **Edycja notatki ze zmianą talii to dwa wpisy cofania** (`app/NoteEditorFragment.kt:1379`, `:1416-1420`); nieudany `updateNote` zostawia talię już zmienioną.
- **Sync:**
  - wylogowanie po złej autoryzacji tylko na pierwszym planie (`app/Sync.kt:115-118` vs `app/worker/SyncWorker.kt:101-110`);
  - metered sync soft (`app/sync/MeteredSyncPolicy.kt:20-22`);
  - backup przed pełnym downloadem hard app (`app/Sync.kt:276-285`, `SyncWorker.kt:185-195`).
- **Rozmiar pliku media ≤ limit AnkiWeb** (soft, `app/servicelayer/NoteService.kt:117-132`; omija go provider i `MediaRegistration`).

## Rozjazdy model vs kod (krok 4)

| id | dokumenty mówią (najnowsze) | kod robi | dowód (path:line) | skutek | naprawa |
|---|---|---|---|---|---|
| D-01 | [parafraza] zmiana talii w edytorze dotyczy wybranej karty (`docs.ankidroid.org § "Edit Note Screen"`) | przenosi wszystkie karty przekazane przez wywołującego; przeglądarka podaje rodzeństwo (Notes) albo wszystkie zaznaczone karty (Cards) | `app/NoteEditorFragment.kt:1374-1379`, `:1437-1444`; `app/browser/CardBrowserViewModel.kt:382-396` | Edycja z przeglądarki przy zaznaczeniu wielu kart przenosi karty innych notatek; w trybie Notes przenosi całe rodzeństwo. | **decision** (Q-03) |
| D-02 | „Blokują: EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE i UNRECOGNIZED.” przy dodaniu (`context/changes/note-save-flow/research.md:63`); reguła dla kanałów zewnętrznych to wprost otwarta decyzja (`context/changes/refactor-opportunities/research.md:249-251`) | sprawdzenie wołają tylko dwa edytory; ContentProvider dodaje bez niego | `app/provider/CardContentProvider.kt:984`, `:935`; `app/pages/PostRequestHandler.kt:168-172` | Aplikacja zewnętrzna może dodać notatkę, której edytor by nie przyjął [I, zależne od backendu]. | **decision** (Q-01) |
| D-03 | „More than %d cards due” (`common/android/src/main/res/values/10-preferences.xml:132`) i [parafraza] podręcznika: więcej niż n (`§ "Notifications"`) | powiadamia przy `>=` | `app/services/NotificationService.kt:379` | Powiadomienie przy dokładnie n kartach, choć etykieta mówi „more than”. | **decision** (Q-05) |
| D-04 | „zmiany schematu wymuszają full sync” (`context/map/repo-map.md:151`) | ContentProvider dodaje pole i szablon przez ścieżkę `skipChecks = true` bez `modSchema`; catch na brak zgody jest martwy | `lib/Notetypes.kt:381-389`, `:495-503`, `:71-78`, `:233-246`; `app/provider/CardContentProvider.kt:1087-1088`, `:1110-1111` | Zmiana schematu przez API bez zgody użytkownika. Jeśli backend nie ustawia `scm`, schemat może się rozjechać między urządzeniami [I]. | **decision** (Q-02) |
| D-05 | „`client_id` … persisted once per install … survives profile switches” (`docs/analytics/README.md:34-36`); KDoc „profiles share the same analytics client id” (`app/analytics/AnkiDroidUsageAnalytics.kt:53-55`) | plik `analyticsPrefs` dostaje prefiks profilu | `app/analytics/AnkiDroidUsageAnalytics.kt:124`, `:228`; `app/AnkiDroidApp.kt:155-158`; `app/multiprofile/ProfileContextWrapper.kt:116-125` | W profilu innym niż default powstaje nowy `client_id` i statystyki rozpadają się per profil [I: ścieżka wywołań przeczytana, nie uruchomiona]. | **code** (README i KDoc zgodnie deklarują intencję) |
| D-06 | [parafraza] reset progress: karta na koniec kolejki nowych (`§ "Edit Note Screen"`) | dialog domyślnie przywraca pierwotną pozycję | `app/scheduling/ForgetCardsDialog.kt:77`, `:82` | Użytkownik dostaje inne zachowanie, niż opisuje podręcznik. | **docs**: późniejsza decyzja `f514af9e2c` (2024-04-18, „feat: forget cards dialog”) |
| D-07 | [parafraza] backup co ponad 5 h przy starcie, 8 kopii (`§ "Automatic Backups"`) | odstęp w minutach (min. 5) i retencja dzienna/tygodniowa/miesięczna; wyzwalacz to odświeżenie listy talii | `AnkiDroid/src/main/res/xml/preferences_backup_limits.xml:13-43`; `app/deckpicker/DeckPickerViewModel.kt:466`, `:486-489` | Opis retencji w podręczniku nie odpowiada ustawieniom. | **docs**: „Backup options unified with Anki Desktop” (`changelog.html:3434`, 2.17.0) i `17a9d93ec0` (2022-11-08) |
| D-08 | „must be destroyed and recreated with a new ID … ensures no two reminders will have the same ID” (`docs/review_reminders/README.md:119-120`) | edycja to dwa osobne zapisy; przydział ID bez blokady | `app/reviewreminders/ScheduleRemindersFragment.kt:483-495`; `app/reviewreminders/ReviewReminder.kt:36-41` | Awaria między usunięciem a wstawieniem gubi przypomnienie [I]. | **code** |
| D-09 | „Registry removal: only after all files are confirmed gone” (`docs/multiprofile/README.md:169`); KDoc „If deletion fails … the registry entry remains” (`ProfileManager.kt:393-394`) | rejestr jest usuwany także wtedy, gdy kasowanie plików zwróciło false | `app/multiprofile/ProfileManager.kt:423-424`, `:536`, `:439` | Profil znika z listy, a pliki zostają na dysku. | **code** |
| D-10 | [parafraza] flagi: red, orange, green, blue (`§ "App Bar"`) | 7 flag z możliwością zmiany nazwy | `app/Flag.kt:42-64`, `:98` | Podręcznik nie zna 3 kolorów ani zmiany nazw. | **docs**: „Flags added: Pink, turquoise & purple flags as in Desktop” (`changelog.html:3828`, 2.16.2), „Added renaming flags” (`:2759`, 2.19.1) |
| D-11 | [parafraza] eksport kolekcji jako `collection.apkg` (`§ "Advanced Actions"`; sam podręcznik mówi gdzie indziej o `collection.colpkg`) | eksportuje `.colpkg` | `app/export/ExportDialogFragment.kt:271` | Użytkownik szuka złego pliku. | **docs**: `fd5eb4e950` (2022-06-22, „Add support for colpkg import/export & backups”) |
| D-12 | diagram ER: `decks.currentModelId`, `models`, `cardModels`, `fieldModels` (`docs/anki-entity-relationships.png`) | szablony i pola to JSON wewnątrz typu notatki; diagramu brakuje note, card, tag, revlog | `lib/NotetypeJson.kt:26`; `lib/CardTemplate.kt:46`; `lib/Field.kt:43`; `lib/Note.kt:19`; `lib/Card.kt:58` | Nowa osoba czyta model z 2011 roku. | **docs**: `libanki/README.md:3` („a 1:1 port of Anki's `pylib`, defining core domain types”) |

## Nieaktualne dokumenty

- `fastlane/metadata/android/en-US/full_description.txt:11`, `:5`, `:13` (2024-08-16): brak FSRS, „more than 6000” decks. Nowsze: `README.md:32-33` (2025-05-09, „docs: supermemo -> FSRS”, `fdc67a5db2`).
- `docs/marketing/localized_description/marketdescription.txt:27`, `:35`: „via Anki Desktop”, „27 localisations”. Nowsze w tych pozycjach jest `fastlane/.../full_description.txt:25`, `:34`.
- `changelog.html:724` (2.25.0, „cards can no longer open dangerous links”) zastąpione przez `changelog.html:490` (2.25.3, „Re-enable HTTP(s) links”).
- `docs/multiprofile/README.md:86`: przykład pliku `profile_<id>_deck_options.xml`, którego kod nie tworzy (B-07).
- `docs/multiprofile/README.md:53-54` vs `docs/analytics/README.md:34-36`: dokumenty się kłócą. Kod zgadza się ze starszym (multiprofile), co opisuje D-05.
- `context/changes/note-save-flow/change.md:12` („przez NoteService”) skorygowane przez `context/changes/note-save-flow/research.md:61`.
- Podręcznik (stopka 2026-10-17) nie wspomina FSRS, profili, review reminders ani nowego ekranu nauki. Uzupełnienie sekcji to razem z D-06, D-07, D-10 i D-11 lista do edycji dokumentacji.

## Ranking (krok 5)

Kolejność wg reguły: status (contradicted > ignored > declared > enforced), potem Core > Supporting > Generic. Odstępstwa mają jednozdaniowe uzasadnienie.

| # | kandydat | rodzaj | subdomena | status | ID | powód | gotowe, gdy… |
|---|---|---|---|---|---|---|---|
| 1 | **Notatka z kartami** | agregat | Core | contradicted | R-01, R-02, R-03, R-05, D-01, D-02, Q-01, Q-03 | Najgorszy status w rdzeniu. Strażnicy rozrzuceni po 6 kanałach (edytor, Instant Editor, IO, ContentProvider, JS API, przeglądarka). | Jeden test parametryzowany po kanałach zapisu notatki (edytor, Instant Editor, ContentProvider `insert` i `bulkInsert`) przechodzi z tą samą asercją dla notatki z pustym pierwszym polem i dla zbioru kart przeniesionych przy zmianie talii, zgodnie z odpowiedziami na Q-01 i Q-03. |
| 2 | Typ notatki: schemat ↔ pełny sync | agregat | Core | declared (przesunięty w górę) | R-11, D-04, Q-02 | Przesunięty nad pozycje „contradicted” z Supporting/Generic: rozjazd schematu między urządzeniami grozi utratą danych przy sync, a obejście siedzi w publicznym API. | Test w `ContentProviderTest`: po dodaniu pola przez provider do kolekcji, której schemat nie zmienił się od sync, operacja jest odrzucona albo `col.schemaChanged()` zwraca true. Dziś `testInsertField` przechodzi bez żadnej z tych asercji. |
| 3 | Powiadomienie legacy „More than n” | polityka | Supporting | contradicted | R-20, D-03, Q-05 | Najwyżej z pozostałych sprzecznych; błąd o jeden widoczny dla każdego, kto ma włączone powiadomienia. | Test `NotificationService.triggerNotificationFor` z progiem n i dokładnie n kartami due daje wynik zgodny z etykietą `notification_minimum_cards_due` (albo etykieta i podręcznik mówią „at least”). |
| 4 | `client_id` telemetrii | polityka | Generic | contradicted | R-28, D-05, Q-06 | Sprzeczność z dokumentem i z własnym KDoc; skutek tylko dla statystyk. | Test: `getOrCreateClientId` zwraca ten sam UUID przed i po przełączeniu z profilu `default` na `p_…`. |
| 5 | Karta: reset postępu | agregat | Core | contradicted (przesunięty w dół) | R-07–R-10, D-06, Q-07 | Przesunięty pod pozycje 1–4: kod realizuje świadomą decyzję (`f514af9e2c`), więc poprawka to dokument plus ujednolicenie domyślnych. Bez ryzyka dla danych. | `rg -n 'restorePosition: Boolean = ' AnkiDroid/src/main/java` daje tę samą wartość co domyślna w `ForgetCardsDialog`, a § „Edit Note Screen” podręcznika opisuje obie opcje. |
| 6 | Backup | polityka | Supporting | contradicted (przesunięty w dół) | R-32, R-33, D-07, Q-09 | Poprawka dotyczy tylko dokumentu; retencję liczy backend. | § „Automatic Backups” podręcznika nie zawiera „5 hours” ani „last 8 backups”. |
| 7 | Przypomnienie o powtórce | agregat | Supporting | declared | R-14–R-19, D-08 | Edycja nieatomowa, przydział ID bez blokady. | Test: wyjątek rzucony po `deleteReminder`, a przed `insertReminder`, zostawia w `ReviewRemindersDatabase` starą albo nową wersję przypomnienia, nigdy żadnej. |
| 8 | Profil | agregat | Supporting | declared | R-21–R-26, D-09 | Kolejność usuwania sprawdzana tylko przy wyjątkach. | Test: gdy kasowanie katalogu profilu zwraca false, `getAllProfiles()` nadal zawiera ten profil. |
| 9 | JS API | polityka | Supporting | enforced (z pytaniem) | R-34, R-35, Q-04 | Strażnik jest, niejasny zakres „bieżącej karty”. | `AnkiDroidJsAPITest` ma test `suspendNote` z wyłączonym `pref_allow_dangerous_js_api`, a jego asercja odpowiada Q-04. |
| 10 | Talia i talia filtrowana | agregat | Supporting | enforced / backend | R-12, R-13 | Reguły dokumentu trzyma backend albo undo; luki są w regułach tylko z kodu. | Test: `CardBrowserViewModel.moveSelectedCardsToDeck` z id talii filtrowanej jest odrzucane tak samo jak `update` providera („Cards cannot be moved to a filtered deck”). |
| 11 | Synchronizacja | polityka | Supporting | enforced | R-30, R-31 | Reguły dokumentu spełnione; luka w regule tylko z kodu (wylogowanie w tle). | Test `SyncWorker` z `BackendSyncAuthFailedException` czyści `hkey` tak samo jak `app/Sync.kt:115-118`. |

**#1: Notatka z kartami.** To jedyny kandydat rdzeniowy ze statusem contradicted (R-02, D-01). Jego główna reguła (R-01) jest pilnowana tylko na 2 z co najmniej 4 kanałów dodania. Narracja zatrzymała się tu słowami „STOP: przeprojektowanie pojęć biznesowych” (`context/changes/refactor-opportunities/research.md:249`), bo brakuje definicji, co znaczy „zapis notatki” w każdym kanale. Bez odpowiedzi na Q-01 i Q-03 refaktor edytora (K1: jedno strzeżone wejście zapisu, K2: ujednolicenie ścieżek dodawania notatki; oba z `context/changes/refactor-opportunities/research.md`) nie ma wzorca, z którym porównać kod. `02` bierze z tego agregatu regułę R-01, a R-02 zostawia do decyzji Q-03.

## Pytania

| id | pytanie | kto odpowie | odblokowuje |
|---|---|---|---|
| Q-01 | Czy każdy kanał dodania notatki (ContentProvider/`:api`, strona IO, Instant Editor ze `skipClozeCheck`) ma odrzucać to, co odrzuca edytor (pusty pierwszy element, błędna cloze)? Część backendowa jest rozstrzygnięta w `02`: backend `addNote` tego nie sprawdza (P5) [E]. | maintainer edytora notatek razem z maintainerem `:api` (decyzja produktowa) | R-01, D-02, #1 |
| Q-02 | Czy backendowe `addOrUpdateNotetype(skipChecks = true)` oznacza `scm` przy dodaniu pola lub szablonu? Jeśli nie, czy provider ma żądać zgody na pełny sync? | maintainer `anki-backend-android`; maintainer ContentProvidera | R-11, D-04, #2 |
| Q-03 | Zmiana talii w edytorze: tylko edytowana karta (podręcznik) czy wszystkie karty od wywołującego (rodzeństwo, wszystkie zaznaczone)? | product owner AnkiDroid / maintainer przeglądarki; potem autor podręcznika | R-02, D-01, #1 |
| Q-04 | Czy „other than the currently selected card” (GHSA-54q9-5c5p-9rxg) obejmuje rodzeństwo bieżącej karty (`buryNote`/`suspendNote` bez opt-in)? | autor poprawki bezpieczeństwa JS API | R-34, #9 |
| Q-05 | Próg legacy powiadomienia: „more than n” (etykieta, podręcznik) czy „≥ n” (kod, nowe przypomnienia)? | maintainer powiadomień / review reminders | R-20, D-03, #3 |
| Q-06 | Czy `client_id` ma być per instalacja? Proszę potwierdzić na urządzeniu, że profil niedomyślny tworzy `profile_<id>_analyticsPrefs.xml`. | maintainer analytics | R-28, D-05, #4 |
| Q-07 | Czy JS API `resetProgress` ma mieć te same domyślne co `ForgetCardsDialog` (przywróć pozycję)? | maintainer reviewera / JS API | R-08, #5 |
| Q-08 | Czy backend pozwala usunąć talię Default i ostatni typ notatki (hurtowe usuwanie typów omija sprawdzenie w Kotlinie)? | maintainer `anki-backend-android` | T-36, reguły tylko w kodzie |
| Q-09 | Czy import `.colpkg` robi kopię zapasową kolekcji przed jej zastąpieniem? | maintainer `anki-backend-android` | R-33, #6 |

## Niewiadome i ograniczenia

- **Brak dokumentów wymagań.** Nie ma PRD, success criteria ani non-goals. Core oceniłem z opisu w sklepie i README. Dokumenty `context/` pochodzą z tego samego kursu (2026-11-29) i opisują kod, a nie decyzje produktowe.
- **Reguły rdzenia są w backendzie poza repo:** przejścia stanów kart, generowanie kart, walidacja pól, normalizacja nazw talii i pól, retencja backupów, `scm` przy zmianie schematu. Oznaczone „backend, poza repo”; nic tu nie zgadywałem.
- **Podręcznik:** cytowany jako parafraza (prawo autorskie). Brzmienie sprawdzone dosłownie dla D-01, D-03, D-06, D-07, D-10, D-11. Podręcznik odsyła definicje do „Key Concepts” Anki desktop, którego nie czytałem, więc definicje note, card states, relearning i Good/Easy są częściowe.
- **Próbka narracji:** 6 z 10 plików `context/`. Changelog czytany w całości tylko dla 2.25.x; dla flag i backupów zrobiłem celowane wyszukiwania. `gh` (tylko odczyt) posłużył wyłącznie do datowania konfliktu podręcznik vs review reminders (#21748).
- **Nieprzeszukane:**
  - treść wysyłana przez analytics. Polityka „We never include card content, deck names, note fields, sync credentials, or file paths” (`docs/analytics/README.md:25-26`) nie jest oceniona;
  - wnętrze widżetów, statystyk, image occlusion i import/eksport poza nazwami;
  - teksty etykiet `TR.*` (522 użycia, treść w backendzie).
- **Wnioskowane, nieuruchamiane:** D-05 (prefiks profilu dla `analyticsPrefs`), skutek D-04 zależny od backendu, prawdopodobny crash przy wyjątku `addNote` (R-05).
- **Przypomnienia:** nie znaleziono receivera `TIME_SET`/`TIMEZONE_CHANGED`/`MY_PACKAGE_REPLACED`. Zachowanie po zmianie strefy czasowej lub aktualizacji aplikacji zależy od systemu (`evidence/3-code-rules-engine.md`, Scheduled work).

## Zmiany od poprzedniego przebiegu

Pierwszy przebieg; nie ma wcześniejszego raportu.
