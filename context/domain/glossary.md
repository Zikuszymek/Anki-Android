---
artifact: domain-glossary
title: "Słownik domeny: AnkiDroid"
created: 2026-11-29
type: domain-glossary
source: context/domain/01-domain-distillation.md
---

# Słownik: AnkiDroid

Używaj tych słów w kodzie, testach, commitach i rozmowach. Gdy nazwa w kodzie różni się od terminu, w nowym kodzie wygrywa termin; zmiana nazw w starym kodzie to osobna decyzja. Nazwy w `libanki` celowo kopiują upstream Anki (`pylib`), więc tam ich nie zmieniaj. Dowody i źródła są w raporcie.

## Nauka i harmonogram

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| card | Jednostka nauki generowana z notatki przez szablon; to ją się ocenia. | `Card` | flashcard (gdy chodzi o to, co użytkownik dodaje — to notatka) |
| card state | Etap karty w harmonogramie: new, learning, review, relearning. | `CardType` (+ `QueueType` dla kolejki) | card type, type |
| due | Karta, której termin powtórki już nadszedł. | `cards.due`, `is:due` | — |
| deck counts | Trzy liczby talii: nowe, w nauce, do powtórki. | `Counts`, `DeckNode.newCount/lrnCount/revCount` | — |
| rating | Ocena odpowiedzi: Again, Hard, Good, Easy. | dziś `CardAnswer.Rating`, typ z protobufu backendu, nie domenowy (plan `03`: domenowy `Rating` w `:anki-common`) | ease, `Ease` (przestarzałe), EASE_1..4 |
| ease factor | Współczynnik łatwości SM-2 przechowywany na karcie. | `Card.factor` / `easeFactor` | ease (bez dopowiedzenia) |
| study | Czynność przechodzenia kart z oceną. | (ekran) `Reviewer`, `ReviewerViewModel` | review (to stan karty) |
| Study Screen | Ekran nauki; legacy jest domyślny, nowy włącza preferencja. | `Reviewer` (legacy), `ReviewerFragment`/`ReviewerViewModel` (nowy) | flashcard viewer |
| bury | Ukrycie karty do następnego dnia, ręczne albo automatyczne dla rodzeństwa. | `buryCards`, `buryNotes`, `QueueType.ManuallyBuried` / `SiblingBuried` | user buried, sched buried |
| suspend | Ukrycie karty do ręcznego odwieszenia. | `suspendCards`, `QueueType.Suspended` | `isSuspended` dla kart zakopanych |
| reset progress | Przywrócenie karty do nowych; historia powtórek zostaje. | `forgetCards`, `ForgetCardsDialog` | forget (w tekstach dla użytkownika), schedule as new |
| set due date | Ustawienie terminu karty na wskazany dzień. | `setDueDate`, `SetDueDateDialog` | reschedule, `RESCHEDULE_NOTE` |
| leech | Karta z wieloma pomyłkami, oznaczana tagiem albo zawieszana. | `stateIsLeech`, `leechAction` | — |
| siblings | Inne karty tej samej notatki. | brak typu; niejawnie `QueueType.SiblingBuried` i zapytania SQL | — |
| scheduler | Algorytm terminów (FSRS) wykonywany przez backend. | `Scheduler`, `sched` | — |
| review history | Log wszystkich odpowiedzi. | `revlog` (tylko SQL) | revision history |
| start of next day | Godzina, od której liczy się nowy dzień nauki. | `rolloverHour` | rollover, dayOffset |
| learn ahead limit | Jak daleko w przód pokazywać karty w nauce, gdy nic nie zostało. | `learnAheadSeconds()` | collapseTime, learnCutoff |
| timebox | Limit długości bloku sesji z komunikatem. | `timeboxSecs()` | time limit |
| max answer time | Górny limit czasu liczony dla jednej odpowiedzi. | `DeckConfig.maxTaken`, `Card.timeLimit()` | time limit |
| undo | Cofnięcie ostatniej operacji (wpis prowadzi backend). | `undoableOp`, `undoAvailable()` | — |

## Tworzenie treści

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| note | To, co użytkownik dodaje i edytuje: pola i tagi, z których powstają karty. | `Note` | card, flashcard, fact |
| note type | Definicja pól i szablonów kart dla notatek. | `NotetypeJson`, `NoteTypeId` | model, `mid`, `curModel` (w nowym kodzie) |
| field | Nazwane pole notatki zdefiniowane w typie notatki. | `Field` | field model |
| card template | Szablon jednej karty w typie notatki. | `CardTemplate` | card type, card model |
| cloze | Typ notatki i składnia ukrywania tekstu `{{c1::…}}`. | `NoteTypeKind.Cloze` | — |
| Image Occlusion | Typ notatki, w którym zasłania się fragmenty obrazu. | `addImageOcclusionNoteRaw` | IO (tylko w kodzie wewnętrznym) |
| tag | Etykieta notatki; hierarchia przez `::`. | tags, `TagsDialog` | — |
| marked | Notatka oznaczona tagiem „marked”. | `MARKED_TAG` | mark card (to dotyczy notatki) |
| flag | Kolor 0–7 na karcie, z nazwą nadawaną przez użytkownika. | `Flag` | — |
| note fields check | Walidacja notatki przed dodaniem: puste pierwsze pole i błędna cloze blokują dodanie, duplikat tylko ostrzega. | `NoteFieldsCheckResult` | — |
| empty card | Karta, której szablon nic nie wyświetla. | `EmptyCardsResult` | — |
| orphan note | Notatka bez kart, np. po usunięciu szablonu. | `removeCardsAndOrphanedNotes`, `DeletionWouldOrphanNote` | orphaned (bez dopowiedzenia; to też stan przypomnienia) |
| media | Pliki multimedialne używane w polach. | `Media` | — |

## Organizacja kolekcji

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| collection | Wszystkie dane nauki użytkownika w jednym profilu. | `Collection` | — |
| deck | Talia kart; hierarchia przez `::`. | `Deck`, `DeckId` | deck package (to plik) |
| subdeck | Talia podrzędna `PARENT::CHILD`. | separator `"::"` | child deck |
| filtered deck | Tymczasowa talia z kartami wybranymi wg wyszukiwania. | `Deck.isFiltered` | dynamic deck, dyn, cram, `isDynamic` |
| original deck | Talia, do której wraca karta z talii filtrowanej. | `oDid`, `currentDeckId()` | home deck, odid |
| Default deck | Talia o id 1. | `DEFAULT_DECK_ID` | default (bez „deck”; myli się z default profile) |
| deck options | Opcje nauki przypisane do talii. | `DeckConfig` | preset, options group, deck_options.xml |
| custom study | Jednorazowa nauka poza harmonogramem, tworzy talię filtrowaną. | `CustomStudyDialog` | cram |
| collection package | Plik `.colpkg`, który zastępuje całą kolekcję. | `importColpkg`, `.colpkg` | collection.apkg |
| deck package | Plik `.apkg` scalany z kolekcją. | `.apkg` | deck |
| shared deck | Talia innego użytkownika pobierana z AnkiWeb. | `SharedDecksActivity` | premade deck |
| backup | Kopia kolekcji z retencją ustawianą w opcjach. | `BackendBackups`, `BackupManager` | — |

## Synchronizacja

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| sync | Wymiana zmian kolekcji z AnkiWeb lub własnym serwerem. | `Sync.kt`, `SyncWorker` | — |
| full sync | Pełny upload albo download kolekcji wymagany po zmianie schematu. | `modSchema`, `ConflictResolution.FULL_*` | one-way sync (tylko w UI), schema change (to przyczyna) |
| merge conflict | Stan, w którym użytkownik wybiera stronę nadpisującą drugą. | `ConflictResolution` | — |
| AnkiWeb | Usługa synchronizacji Anki; wymaga konta. | `SyncAuth`, `hkey` | sync account |
| collection setting | Ustawienie zapisywane w kolekcji i synchronizowane. | `CollectionPreferences`, klucze config kolekcji | preference (bez dopowiedzenia) |
| profile setting | Ustawienie urządzenia w przestrzeni nazw profilu, niesynchronizowane. | `Prefs`, SharedPreferences | preference (bez dopowiedzenia) |

## Integracje

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| AnkiDroid API | Publiczny kontrakt dla aplikacji zewnętrznych (dodawanie notatek, odczyt). | `FlashCardsContract`, `AddContentApi`, `CardContentProvider` | add cards (dodaje notatki) |
| JS API | Funkcje dostępne dla JavaScriptu w szablonach kart. | `AnkiDroidJsAPI` | — |
| deck developer | Autor szablonu korzystający z JS API. | `cardSuppliedDeveloperContact` | — |

## Przypomnienia

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| review reminder | Cykliczne przypomnienie o nauce dla talii albo całej kolekcji. | `ReviewReminder` | notification (to jedno odpalenie) |
| reminder scope | Talia albo cała kolekcja bieżącego profilu. | `ReviewReminderScope.Global` / `DeckSpecific` | global (myli się z install-wide) |
| card trigger threshold | Minimalna liczba kart due, przy której przypomnienie odpala. | `cardTriggerThreshold` | — |
| fire | Jedno wyświetlenie powiadomienia przez przypomnienie. | `handleReviewReminderNotification` | — |
| orphaned reminder | Przypomnienie, którego talia już nie istnieje; nie odpala. | BRAK w kodzie | orphan note (to notatka bez kart) |
| due-count notification | Stary system: powiadomienie po przekroczeniu n kart due. | `triggerNotificationFor`, `@LegacyNotifications` | review reminder |

## Profile

| termin | znaczy | nazwa w kodzie | nie nazywaj tego |
|---|---|---|---|
| profile | Oddzielny zestaw kolekcji, ustawień i plików na jednym urządzeniu. | `ProfileManager` | user, account |
| ProfileId | Niezmienny identyfikator profilu (`default` albo `p_` + 8 hex). | `ProfileId` | display name, `PROFILE_ID: Int` |
| profile metadata | Nazwa wyświetlana, wersja i data utworzenia profilu. | `ProfileMetadata` | — |
| profile registry | Jedyny wspólny plik z listą profili. | `profileRegistry`, `profiles_prefs` | — |
| default profile | Profil o id `default`, z danymi w starych ścieżkach. | `ProfileId.DEFAULT` | Default (bez „profile”; myli się z Default deck) |
| dormant profile | Profil zarejestrowany, ale jeszcze bez folderów. | BRAK w kodzie | — |
