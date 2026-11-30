# Evidence: language in the documents

Agent: docs-language, 2026-11-29. Źródło: wyłącznie dokumenty z `context/domain/evidence/0-documents.md`. Kodu Kotlin/Java nie otwierano. Etykiety: **E** = evidence (cytat lub odczyt dokumentu), **I** = inference, **U** = unknown.

## Co przeczytano

**Reference (części definiujące słowa i reguły biznesowe):**
- `README.md` (całość), `fastlane/metadata/android/en-US/full_description.txt` i `short_description.txt` (całość), `docs/marketing/localized_description/marketdescription.txt` (całość).
- `docs/review_reminders/README.md`, `docs/multiprofile/README.md`, `docs/analytics/README.md` (całość).
- `docs/anki-entity-relationships.png` (obejrzany obraz). Plik źródłowy `.mwb` nie był otwierany, bo to binarny projekt MySQL Workbench z tym samym commitem (`ede2112256`, 2011-02-17).
- Podręcznik https://docs.ankidroid.org/ (jedna strona, stopka: „Last updated 2026-10-17 14:44:43 UTC”). Pobrany przez WebFetch: spis treści, 9 zapytań tematycznych, 2 przebiegi weryfikacji brzmienia dla 59 fraz (wszystkie potwierdzone). Weryfikację robił model WebFetch, nie porównanie bajtowe. **Podręcznik jest chroniony prawem autorskim, więc jego definicje podaję jako oznaczoną parafrazę `[parafraza]`** z cytowaniem URL § nagłówek, plus nazwy pojęć i etykiety UI dosłownie. Jeden dosłowny cytat (definicja filtered deck). Cytowanie `docs.ankidroid.org/ § "…"` oznacza https://docs.ankidroid.org/ i nagłówek sekcji.

**Engineering (tylko reguły):** `AnkiDroid/src/main/java/com/ichi2/anki/backend/README.md`, `libanki/README.md`, `anki-common/README.md`, `common/README.md`, `common/android/README.md`, `widgets/README.md`, `AnkiDroid/src/main/assets/README.md` (tylko wersje bibliotek), `docs/development/*.md`, `docs/contributing/copyright-headers.md`, `docs/ankidroid/sdk-version-history.md` (przeskanowane grepem pod kątem reguł; reguł biznesowych brak). `baselineprofile/README.md`, `buildSrc/README.md` pominięte (narzędzia buildu, wykluczone w `0-sources.md`). `AGENTS.md`, `AI_POLICY.md`, `CONTRIBUTING.md` to reguły procesu, nie produktu: pominięte.

**Narrative.** Tytuły przeczytane dla wszystkich 10 plików w `context/` (poza `context/domain/`). Przeczytane w całości lub sekcjami (6):
- `context/map/repo-map.md` (całość);
- `context/changes/note-save-flow/change.md` (całość), `research.md` (l. 38–327, 486–665);
- `context/changes/refactor-opportunities/change.md`, `plan-brief.md` (całość), `plan.md` (l. 1–104), `research.md` (l. 47–140, 219–258).

Tylko tytuł (plus grep `full sync|schema|ordinal`): `context/changes/refactor-opportunities/reviews/plan-review.md`, `context/map/evidence/1-history.md`, `2-discussion.md`, `3-structure.md`, `4-people.md`.

`AnkiDroid/src/main/assets/changelog.html`: tylko l. 464–923 (notka 2.26.0alpha16, wydania 2.25.3, 2.25.2, 2.25.1, 2.25.0), tagi HTML usunięte przy czytaniu. Starszych wydań nie czytano.

**Upstream (tylko odczyt):** `gh search issues "review reminders"` i `gh issue view 21748`, wyłącznie do datowania konfliktu C3. Daty dokumentów: `git log --follow` (lista komend na końcu).

**Najważniejsza obserwacja o źródłach [E]:** dokumenty same odsyłają definicje rdzenia do upstream Anki. Podręcznik zaleca przeczytanie sekcji „Key Concepts” głównego podręcznika Anki, żeby zrozumieć terminologię (`docs.ankidroid.org/ § "Introduction"`). `libanki` to „a 1:1 port of Anki's `pylib`, defining core domain types” (`libanki/README.md:3`). Podręcznika Anki desktop nie ma w inwentarzu, więc rdzeń (note, card, deck, note type, card states) jest w dokumentach AnkiDroid zdefiniowany tylko częściowo.

## Terms

### A. Kolekcja i treść

| ID | Termin | Warianty | Rodzaj | Definicja | Źródła | Et. |
|---|---|---|---|---|---|---|
| T01 | collection | collection files; `collection.anki2`; „Profile collection directory”; Collection path | entity | [parafraza] całość danych użytkownika: eksport „entire collection” obejmuje review history; „Collection path” to miejsce przechowywania danych AnkiDroid. Multi-profile: katalog, gdzie „`collection.anki2` and `collection.media/` live” | `docs.ankidroid.org/ § "Exporting collection package"`, `§ "Advanced"`; `docs/multiprofile/README.md:18`, `:100`; `fastlane/…/full_description.txt:25` | E |
| T02 | deck | flashcard decks; premade decks; shared deck; talia | entity | Brak definicji w dokumentach repo. Store: „Create your own flashcard decks or download free decks” | `fastlane/…/full_description.txt:5`; `README.md:32`; `docs.ankidroid.org/ § "The Deck List"` | E (definicja: U) |
| T03 | subdeck | parent deck / child deck; sub-decks; zapis `PARENT::CHILD` | entity (hierarchia deck) | [parafraza] podtalia tworzona w wybranej talii; nazwa w konwencji `PARENT::CHILD`. Reminders: liczenie due „including those in sub-decks” | `docs.ankidroid.org/ § "Other Deck Actions"`; `docs/review_reminders/README.md:18`, `:57` | E |
| T04 | filtered deck | dynamic deck („dynamic deck handling”); custom study session | entity | Cytat: „a temporary deck that contains cards based on various criteria”. [parafraza] karty wracają do „original deck” po nauce albo po usunięciu filtered deck; operacje rebuild i empty | `docs.ankidroid.org/ § "Filtered Decks"`, `§ "Deck Overview Screen"`; `fastlane/…/full_description.txt:32`; `changelog.html:871`, `:874` | E |
| T05 | original deck | home deck (nie występuje); `oDid` (narracja) | value (atrybut karty w filtered deck) | [parafraza] talia, do której wraca karta z filtered deck. Narracja: przy edycji karty w filtered deck talią jest „`oDid`/Default” | `docs.ankidroid.org/ § "Filtered Decks"`; `context/changes/note-save-flow/research.md:272` | E |
| T06 | Default deck | „talia Default”; „hidden Default” | entity (wyróżniona talia) | Brak definicji. Narracja (KDoc): `addNote` rzuca wyjątek m.in. przy „braku talii Default” | `context/changes/note-save-flow/research.md:244`, `:272` | E (definicja: U) |
| T07 | note | flashcards (notes); notatka | entity | [parafraza] dodanie „note” = utworzenie nowych fiszek; usunięcie notatki usuwa wszystkie jej karty. Narracja: „użytkownik tworzy notatki (pola + typ notatki → karty)” | `docs.ankidroid.org/ § "Getting started"`, `§ "Add button"`, `§ "App Bar"` (Study Screen); `context/map/repo-map.md:15` | E |
| T08 | note type | type of note; „Type” dropdown; built-in note types; model (diagram) | entity | [parafraza] typ wybierany przy dodawaniu notatki; zarządzany przez „Manage note types” (add, edit, delete); wbudowane typy pozwalają uczyć się w obu kierunkach | `docs.ankidroid.org/ § "Add Note Screen"`, `§ "Advanced Actions"`, `§ "Reverse Cards"`; `docs/anki-entity-relationships.png` (`models`) | E |
| T09 | field | fields for the note; fieldModel (diagram) | value (część note) / entity (definicja pola w note type) | [parafraza] pola notatki pod selektorem talii. Diagram: `fieldModels` z `modelId` | `docs.ankidroid.org/ § "Add Note Screen"`; `docs/anki-entity-relationships.png`; `docs/analytics/README.md:25-26` („note fields”) | E |
| T10 | card | flashcard; generated card(s); reverse card | entity | [parafraza] karty są generowane z notatki i dodawane do wybranej talii; wbudowane typy generują reverse card. Narracja: `addNote` zwraca „liczbę wygenerowanych **kart**” | `docs.ankidroid.org/ § "Add Note Screen"`, `§ "Reverse Cards"`; `context/changes/note-save-flow/research.md:131` | E |
| T11 | card template | card type; card layout; cardModel (diagram); „Card Template Editor” | entity (część note type) | [parafraza] szablon karty, napisany przez użytkownika lub „deck developer”, może definiować funkcje JS; edycję opisuje podręcznik Anki desktop | `docs.ankidroid.org/ § "User Actions"`, `§ "Custom Card Layout"`; `changelog.html:791`, `:892`; diagram `cardModels` | E |
| T12 | tag | tags; parent tags; `marked` tag; `leech` tag | value | [parafraza] dialog dodawania/usuwania tagów notatki; „Check database” usuwa nieużywane tagi; eksport bez scheduling usuwa tagi `marked` i `leech`. Changelog: „parent tags” | `docs.ankidroid.org/ § "Add Note Screen"`, `§ "Advanced Actions"`, `§ "Exporting Anki Files"`; `changelog.html:610-622` | E |
| T13 | marked (note) | mark / unmark note; `MARKED_TAG` | state (notatki, realizowany tagiem) | [parafraza] oznaczenie dodaje tag „marked” do notatki, żeby łatwo ją znaleźć w przeglądarce | `docs.ankidroid.org/ § "App Bar"` (Study Screen); `context/changes/note-save-flow/research.md:301` | E |
| T14 | flag | color coded flag; Flag card | state (karty) | [parafraza] kolorowa flaga: red, orange, green albo blue | `docs.ankidroid.org/ § "App Bar"` (Study Screen), `§ "Finding/Searching/Browsing"` | E |
| T15 | cloze deletion | cloze; Cloze syntax `{{c1,2,3::text}}`; cloze note type | operation / value | [parafraza] długie przytrzymanie w polu dodaje cloze deletion wokół zaznaczenia. Changelog: „New Cloze syntax: {{c1,2,3::text}} to hide text on cards 1, 2 and 3.” | `docs.ankidroid.org/ § "Add Note Screen"`; `changelog.html:807` | E |
| T16 | Image Occlusion | IO | value (rodzaj note type / funkcja) | Brak definicji. Changelog: „display text annotations during review” | `changelog.html:816`, `:819`; `context/map/repo-map.md:77`, `:176-182` | E (definicja: U) |
| T17 | media | images, sounds, video, MathJax, LaTeX; `collection.media/` | value | Store: „supported flashcard contents: text, images, sounds, video, mathjax, LaTeX” | `fastlane/…/full_description.txt:10`; `README.md:34`; `docs/multiprofile/README.md:18` | E |
| T18 | deck package / collection package | `.apkg`; `collection.colpkg`; `collection.apkg`; `.anki2` | value (artefakt wymiany) | [parafraza] dwa typy `.apkg`: collection package (`collection.colpkg`) przy imporcie zastępuje całą zawartość; każdy inny `.apkg` to deck package, łączony z istniejącą treścią; import `.anki2` zastępuje kolekcję | `docs.ankidroid.org/ § "Importing Anki Files"`, `§ "Importing Anki Databases (.anki2)"`, `§ "Exporting Anki Files"` | E |
| T19 | shared deck | Get shared decks; premade decks | entity (zewnętrzna) | [parafraza] talia udostępniona przez innego użytkownika, pobierana przez AnkiWeb | `docs.ankidroid.org/ § "Add button"`; `README.md:32`; `fastlane/…/full_description.txt:13` | E |
| T20 | backup | Automatic Backups; full backup system; restore from backup; `backup/` | entity | [parafraza] automatyczna kopia przy pierwszym starcie aplikacji, gdy od ostatniej minęło ponad 5 godzin; domyślnie 8 ostatnich; obejmuje karty i statystyki, bez dźwięków i obrazów | `docs.ankidroid.org/ § "Automatic Backups"`; `fastlane/…/full_description.txt:29`; `docs/multiprofile/README.md:108`, `:162` | E |
| T21 | empty card | Empty cards | state (karty) | [parafraza] akcja usuwa puste karty z kolekcji | `docs.ankidroid.org/ § "Advanced Actions"` | E (kryterium „pustej” karty: U) |

### B. Nauka i harmonogram

| ID | Termin | Warianty | Rodzaj | Definicja | Źródła | Et. |
|---|---|---|---|---|---|---|
| T22 | spaced repetition | SRS; „showing them just before you will forget” | thesis | „AnkiDroid lets you learn flashcards very efficiently by showing them just before you will forget.” | `fastlane/…/full_description.txt:1`; `README.md:17`, `:33` | E |
| T23 | scheduler | scheduling information; FSRS; „AI-optimized FSRS algorithm”; supermemo 2 (dawniej) | thesis / policy (algorytm w backendzie) | [parafraza] scheduler pilnuje, żeby treść pojawiła się, gdy jest potrzebna. README: „Spaced repetition (AI-optimized FSRS algorithm)”. Słowa „FSRS” w podręczniku nie ma | `docs.ankidroid.org/ § "Introduction"`; `README.md:33`; `marketdescription.txt:13`; `changelog.html:828`, `:831` | E |
| T24 | study / review (czynność) | studying a deck; study session; reviewing; „review their Anki cards” | operation | Reminders: „reminds the user to review their Anki cards” | `docs/review_reminders/README.md:7`; `docs.ankidroid.org/ § "Studying a Deck"`, `§ "Reaching the end of the study session"` | E |
| T25 | new card | new cards; new card queue; „New card position” | state | [parafraza] liczba po lewej (niebieska) to nowe karty do nauczenia dziś; domyślnie Anki wprowadza 20 nowych kart dziennie | `docs.ankidroid.org/ § "Deck Counts"`, `§ "Reviewing"` | E |
| T26 | learning card | learning phase; „Learning” cards; learning steps (tylko w README reminders) | state | [parafraza] czerwona liczba to karty due dziś, będące w fazie nauki. Reminders: „hour-long learning steps” | `docs.ankidroid.org/ § "Deck Counts"`; `docs/review_reminders/README.md:41-42` | E |
| T27 | review card | cards to review; due for review; „To Review” cards | state | [parafraza] zielona liczba to karty due do powtórki | `docs.ankidroid.org/ § "Deck Counts"`, `§ "Basics"`; `docs/review_reminders/README.md:40` | E |
| T28 | relearning | – | state | Brak w przeczytanych dokumentach (podręcznik: słowo nie występuje) | – | U |
| T29 | due | due cards; „cards which are currently due”; „More than n cards due” | state / measure | Reminders liczą karty „currently due (including those in sub-decks)” | `docs/review_reminders/README.md:18`; `docs.ankidroid.org/ § "Deck Counts"`, `§ "Notifications"` | E |
| T30 | deck counts | counts; liczniki new / learning / review | measure | [parafraza] trzy liczby przy talii: nowe, w nauce, do powtórki; te same trzy liczniki w ekranie nauki | `docs.ankidroid.org/ § "Deck Counts"`, `§ "Basics"`; `changelog.html:862` | E |
| T31 | answer buttons | ease buttons; Again, Hard, Good, Easy; button time | operation | [parafraza] po „show answer” pojawia się 2–4 przycisków zależnie od historii karty; czerwony = powtórz wkrótce, drugi = karta trudna do przypomnienia. Good i Easy bez definicji | `docs.ankidroid.org/ § "Basics"`, `§ "Gestures"`, `§ "Display"`; `changelog.html:904` („answerCard”) | E (Good/Easy: U) |
| T32 | bury / unbury | Bury card / Bury note; buried (manually or automatically) | operation + state | [parafraza] ukrywa kartę lub wszystkie karty notatki do następnego dnia; „Unbury” widoczne, gdy talia ma ręcznie lub automatycznie zakopane karty | `docs.ankidroid.org/ § "App Bar"` (Study Screen), `§ "Other Deck Actions"`, `§ "Overflow menu"`; `context/changes/note-save-flow/research.md:301` (`isBuryNoteAvailable`) | E |
| T33 | suspend / unsuspend | Suspend card / Suspend note | operation + state | [parafraza] ukrywa kartę lub karty notatki do ręcznego odwieszenia. Changelog: „FSRS: suspended cards are excluded from rescheduling.” | `docs.ankidroid.org/ § "App Bar"` (Study Screen), `§ "Finding/Searching/Browsing"`; `changelog.html:831` | E |
| T34 | reschedule / set due date | Set Due Date | operation | [parafraza] przeplanowanie jako review card na wskazany dzień | `docs.ankidroid.org/ § "Edit Note Screen"`; `changelog.html:895` | E |
| T35 | reset progress | forget (nie występuje) | operation | [parafraza] przenosi kartę na koniec kolejki nowych; czyści bieżący stan, ale nie historię powtórek | `docs.ankidroid.org/ § "Edit Note Screen"` | E |
| T36 | review history | revision history; statistics | entity (log) | [parafraza] historia powtórek, eksportowana z kolekcją i zachowywana przy reset progress | `docs.ankidroid.org/ § "Exporting collection package"`, `§ "Edit Note Screen"`, `§ "Automatic Backups"` | E |
| T37 | custom study | custom study session; presets (custom study) | operation | [parafraza] wybór gotowych presetów nauki poza normalnym harmonogramem; najprostszy sposób utworzenia filtered deck | `docs.ankidroid.org/ § "Other Deck Actions"`, `§ "Filtered Decks"`, `§ "Ordinary decks"`; `changelog.html:850` | E |
| T38 | deck options | Deck Options (WebView); `deck_options.xml` (prefs) | policy (konfiguracja nauki per talia) | [parafraza] opcje nauki specyficzne dla talii. Słów „preset” i „options group” w tym znaczeniu podręcznik nie używa | `docs.ankidroid.org/ § "Other Deck Actions"`, `§ "Overflow menu"`; `changelog.html:643`, `:825`, `:886`; `context/map/repo-map.md:82` | E (preset: U) |
| T39 | start of next day | day boundary | policy / measure | [parafraza] kiedy AnkiDroid zaczyna pokazywać karty następnego dnia | `docs.ankidroid.org/ § "Reviewing"` | E |
| T40 | learn ahead limit | – | policy / measure | [parafraza] zachowanie, gdy w talii nic już nie zostało do nauki | `docs.ankidroid.org/ § "Reviewing"` | E |
| T41 | timebox limit | timeboxing | measure | [parafraza] technika dzielenia sesji na bloki z okresowym komunikatem | `docs.ankidroid.org/ § "Reviewing"` | E |
| T42 | siblings | – | value | Changelog: „FSRS: faster calculations and better spacing of siblings.” Brak definicji | `changelog.html:828` | E (definicja: U) |
| T43 | Easy Days | – | policy | Changelog: „Deck Options: Prevent scrolling from changing Easy Days”. Brak definicji | `changelog.html:643` | E (definicja: U) |
| T44 | leech | leech tag | state (realizowany tagiem) | [parafraza] tag usuwany przy eksporcie bez scheduling. Brak definicji pojęcia | `docs.ankidroid.org/ § "Exporting Anki Files"` | E (definicja: U) |
| T45 | undo | Undo; undo entry; `undoableOp` (narracja) | operation | [parafraza] cofnięcie ostatniej odpowiedzi; usunięcie talii da się cofnąć z popupu. Narracja: `undoableOp` steruje tylko powiadomieniem, a wpis undo prowadzi backend | `docs.ankidroid.org/ § "App Bar"`, `§ "Other Deck Actions"`, `§ "Advanced Actions"`; `context/changes/refactor-opportunities/research.md:236` | E |

### C. Sync i zgodność z Anki

| ID | Termin | Warianty | Rodzaj | Definicja | Źródła | Et. |
|---|---|---|---|---|---|---|
| T46 | Anki / Anki Desktop | desktop application Anki; upstream `pylib` | role (system zewnętrzny) / thesis | „It is fully compatible with the spaced repetition software Anki (including synchronization)”; README: „An official port of the open source Anki … flashcard system” | `fastlane/…/full_description.txt:1`, `:7`; `README.md:17`; `libanki/README.md:3`, `:16` | E |
| T47 | AnkiWeb | AnkiWeb account; „non-libre AnkiWeb service” | role (usługa zewnętrzna) | [parafraza] darmowa chmurowa usługa synchronizacji Anki; wymaga konta. Store: „Opt-in synchronization uses the non-libre AnkiWeb service by default” | `docs.ankidroid.org/ § "Via Cloud Sync"`, `§ "AnkiDroid"` (Preferences); `fastlane/…/full_description.txt:38` | E |
| T48 | sync | synchronization; syncing; media sync („media syncing”); auto-sync | operation | [parafraza] wysyłane są tylko zmiany od poprzedniej synchronizacji; pierwszy sync przenosi karty i media | `docs.ankidroid.org/ § "Via Cloud Sync"`, `§ "Sync existing decks into a new AnkiDroid install"`, `§ "Advanced Actions"` („Check media”); `README.md:29` | E |
| T49 | full sync | one way sync; „force a full upload or download”; Force full sync | operation | [parafraza] wymuszenie pełnego uploadu lub downloadu przy następnym sync. Narracja: zmiany schematu note type „wymuszają full sync” | `docs.ankidroid.org/ § "Advanced"`; `changelog.html:526`; `context/map/repo-map.md:151`; `context/map/evidence/4-people.md:10` | E |
| T50 | merge conflict (AnkiWeb) | conflict; „AnkiWeb” button | event | [parafraza] gdy kart z urządzenia nie da się automatycznie scalić z AnkiWeb, użytkownik wybiera stronę, która nadpisze drugą | `docs.ankidroid.org/ § "Dealing with merge conflicts on AnkiWeb"` | E |
| T51 | custom sync server | Anki Sync Server (unofficial); self-hosted | role (usługa zewnętrzna) | Store: „can be changed in the settings to use an instance of the unofficial Anki Sync Server” | `fastlane/…/full_description.txt:38`; `docs.ankidroid.org/ § "Custom Sync Server"` | E |

### D. Review reminders (`docs/review_reminders/README.md`)

| ID | Termin | Warianty | Rodzaj | Definicja (cytat) | Źródła | Et. |
|---|---|---|---|---|---|---|
| T52 | Review Reminder | Reminder; `ReviewReminder`; deck-specific / app-wide / global reminder | entity | „A recurring, scheduled notification that reminds the user to review their Anki cards.” | `:7`, `:17`, `:119-120` | E |
| T53 | Notification | OS notification | event | „An individual instance of a review reminder firing and displaying an OS-enabled visual on the user's device.” | `:8` | E |
| T54 | ReviewReminderScope | Scope; deck-specific; app-wide; `Global` / `DeckSpecific` | value | „The set of associated cards a review reminder inspects … Either a specific deck (deck-specific) or the overall collection (app-wide).” | `:9`, `:93`, `:108` | E |
| T55 | Fire | firing; latest firing; `latestNotifTime` | event | „The act of a review reminder displaying an OS-enabled notification to the user.” | `:10`, `:194-195`, `:207` | E |
| T56 | Card Trigger Threshold | threshold; `cardTriggerThreshold`; threshold filters („To Review”, „Learning”) | measure | „The number of cards that must be due in a review reminder's scope for the review reminder to fire.” | `:11`, `:18-19`, `:40-42` | E |
| T57 | orphaned review reminder | orphaned | state | „mark it as "orphaned" (i.e. its associated deck no longer exists)” | `:149-153` | E |
| T58 | snooze | snoozed alarm | operation | „Notifications can be snoozed … either for five minutes or for one hour.” | `:214`, `:221-222` | E |
| T59 | „only notify if no reviews” | `onlyNotifyIfNoReviews`; advanced review reminder settings | policy (warunek fire) | Opcja z przykładu: przypomnienie, gdy użytkownik nie robił dziś powtórek | `:20`, `:35`, `:97` | E |
| T60 | legacy notifications system | legacy notification; „More than n cards due” | policy (stara funkcja) | „They were provided in a simplified form by the legacy notifications system, which review reminders replace.” | `:27`, `:36`; `docs.ankidroid.org/ § "Notifications"` | E |

### E. Profile (`docs/multiprofile/README.md`, dokument sam zastrzega, że nie jest źródłem prawdy, `:3-6`)

| ID | Termin | Warianty | Rodzaj | Definicja (cytat) | Źródła | Et. |
|---|---|---|---|---|---|---|
| T61 | profile | Multi-Profile; Default profile; active profile; „Alice's profile” | entity | Brak jednozdaniowej definicji. Profil ma własne pliki, ustawienia i kolekcję, wyprowadzone z ProfileId | `:32`, `:40-42`, `:129-169` | E |
| T62 | ProfileId | `"default"`; `p_` + 8 hex | value (tożsamość) | „Immutable string identifier. … **Never the user's display name.**” | `:13` | E |
| T63 | ProfileMetadata | displayName, version, createdTimestamp | value | „User-visible data about a profile: `displayName`, `version`, `createdTimestamp`.” | `:14` | E |
| T64 | Global Profile Registry | registry; `profiles_prefs.xml`; `last_active_profile_id` | entity (rejestr) | „A single `SharedPreferences` file shared across the whole app. Contains the registered profiles …” | `:15`, `:22-32`, `:53-54` | E |
| T65 | Profile-namespaced SharedPreferences | per-profile user settings; `profile_<profileId>_*.xml` | policy (izolacja) | „Every pref filename is prefixed … so profiles cannot see each other's settings.” | `:16`, `:90` | E |
| T66 | Profile collection directory | deckPath; `PREF_COLLECTION_PATH` | value | „The absolute path stored in `PREF_COLLECTION_PATH` ("deckPath") … This is where `collection.anki2` and `collection.media/` live.” | `:18`, `:100-102`, `:121-125` | E |
| T67 | registered / dormant profile | – | state | „The profile is now *registered* but *dormant*.” | `:138` | E |

### F. Prywatność i telemetria

| ID | Termin | Warianty | Rodzaj | Definicja (cytat) | Źródła | Et. |
|---|---|---|---|---|---|---|
| T68 | analytics (opt-in) | usage data; GA4; `analytics_opt_in_v2`; opted out | policy | „AnkiDroid sends opt-in anonymous usage data to Google Analytics 4 (GA4).” | `docs/analytics/README.md:3`, `:42-54`; `fastlane/…/full_description.txt:42`; `changelog.html:785` | E |
| T69 | crash reporting (opt-in) | ACRA; crash report | policy | „Opt-in / off-by-default crash reporting will send data to a private / AnkiDroid open source team controlled crash reporting server” | `fastlane/…/full_description.txt:40`; `docs/analytics/README.md:30` | E |
| T70 | client_id | – | value | „a UUID generated and persisted once per install … not tied to any Anki account and survives profile switches” | `docs/analytics/README.md:34-36` | E |

### G. Integracje i role

| ID | Termin | Warianty | Rodzaj | Definicja | Źródła | Et. |
|---|---|---|---|---|---|---|
| T71 | user | użytkownik | role | Brak definicji; podmiot wszystkich operacji | wszędzie | E |
| T72 | deck developer | autor szablonu | role | [parafraza] autor custom card template, który może zdefiniować funkcje JS | `docs.ankidroid.org/ § "User Actions"` | E |
| T73 | other applications (add by intent) | dictionaries; ColorDict, GoldenDict, Leo.org, Aedict; AnkiDroid API | role (klient zewnętrzny) | „add cards by intent from other applications like dictionaries” | `fastlane/…/full_description.txt:26-27`; `README.md:35`, `:120` (LGPL dla „AnkiDroid API”); `changelog.html:698` | E |
| T74 | JavaScript API | JS API; card templates JS | policy (granica zaufania) | „JavaScript API: blocked calls which could read and modify cards (other than the currently selected card)” | `changelog.html:737-741`; `context/map/repo-map.md:139` | E |

### H. Język inżynierski, który niesie pojęcia biznesowe (narracja, kod opisany w dokumentach)

| ID | Termin | Rodzaj | Definicja (cytat) | Źródła | Et. |
|---|---|---|---|---|---|
| T75 | domain types (`CardId` itp.) | thesis (granica modelu) | „`:libanki` aims to be a 1:1 implementation of upstream `pylib` which defines domain types (`CardId` etc...).” | `anki-common/README.md:18`; `libanki/README.md:3`; `common/README.md:30-32` („`libAnki` (business logic)”) | E |
| T76 | note fields check (stany: NORMAL, DUPLICATE, EMPTY, MISSING_CLOZE, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE, UNRECOGNIZED) | value (wynik walidacji, liczony w backendzie, poza repo) | Tabela stanów i skutków w UI | `context/changes/note-save-flow/research.md:62-67`, `:250-257` | E |
| T77 | NoteEditorCaller (tryby EDIT, PREVIEWER_EDIT, DECKPICKER, REVIEWER_ADD, CARDBROWSER_ADD, NOTEEDITOR, NOTEEDITOR_INTENT_ADD, INSTANT_NOTE_EDITOR, IMG_OCCLUSION, ADD_IMAGE) | value (kanał wejścia do dodania/edycji) | Tabela 1.1 | `context/changes/note-save-flow/research.md:100-111` | E |
| T78 | ścieżki zapisu notatki (edytor, instant editor, IO, ContentProvider, JS API, reviewer) | operation (wiele kanałów) | „Istnieją cztery niezależne ścieżki dodawania lub aktualizacji notatek” (+ zapisy z review) | `context/changes/note-save-flow/research.md:70-76`; `context/changes/refactor-opportunities/research.md:223-234` | E |
| T79 | capability (review, deck-picker, note-editor, card-browser, storage-profiles, engine, sync, scheduling, note-types, import-export, integrations, settings, reminders, widgets, telemetry) | thesis (podział mapy) | Tabela „Teren” | `context/map/repo-map.md:73-89` | E |

### I. Ekrany (nazwy z UI, które dokumenty traktują jak pojęcia)

| ID | Termin | Warianty | Źródła | Et. |
|---|---|---|---|---|
| T80 | Deck List | Deck Picker, `DeckPicker`, Decks (drawer), home screen | `docs.ankidroid.org/ § "The Deck List"`, `§ "Navigation Drawer"`; `changelog.html:487`; `docs/review_reminders/README.md:21`, `:52` | E |
| T81 | Deck Overview Screen | Study Options, `StudyOptions` | `docs.ankidroid.org/ § "Deck Overview Screen"`; `changelog.html:883`; `docs/review_reminders/README.md:53` | E |
| T82 | Study Screen | Reviewer, reviewer, legacy `Reviewer`, New Study Screen, Reviewing | `docs.ankidroid.org/ § "Study Screen"`; `changelog.html:583`, `:791`, `:907`; `context/map/repo-map.md:160-166`; `context/changes/refactor-opportunities/research.md:138` | E |
| T83 | Card Browser | browser, Split Browser, Browse tab | `docs.ankidroid.org/ § "Finding/Searching/Browsing"`; `changelog.html:601-607`, `:776-779` | E |
| T84 | Note Editor | Add Note Screen, Edit Note Screen, card editor/adder, instant editor | `docs.ankidroid.org/ § "Add Note Screen"`, `§ "Edit Note Screen"`; `fastlane/…/full_description.txt:22`; `changelog.html:889` | E |
| T85 | Previewer | Preview | `changelog.html:880`; `docs.ankidroid.org/ § "Finding/Searching/Browsing"` | E |

## Lifecycles

**L1. Card (stan harmonogramu)** [E, częściowo]. Źródło: `docs.ankidroid.org/ § "Deck Counts"`, `§ "Basics"`, `§ "App Bar"`, `§ "Edit Note Screen"`, `§ "Filtered Decks"`.
- Stany nazwane: new, learning, review (due). Relearning nie występuje [U].
- Powstanie: karta jest generowana z notatki przy dodaniu (`§ "Add Note Screen"`; `context/changes/note-save-flow/research.md:131`).
- new → learning → review: przez odpowiedzi w ekranie nauki (answer buttons). Reguł przejścia (kiedy learning przechodzi w review, rola Good/Easy) dokumenty nie podają [U]. Wykonuje to scheduler (FSRS) w backendzie, poza repo (`README.md:33`, `changelog.html:828-831`).
- * → buried: Bury card/note, ręcznie lub automatycznie; buried → aktywna: następnego dnia albo przez Unbury.
- * → suspended: Suspend card/note; suspended → aktywna: tylko ręcznie (unsuspend). FSRS nie przeplanowuje suspended (`changelog.html:831`).
- * → new: Reset progress (koniec kolejki nowych, historia zostaje).
- * → review na wskazany dzień: Reschedule / Set Due Date.
- home deck → filtered deck: przez kryteria filtered deck / custom study; filtered deck → original deck: po nauce, przez Empty albo po usunięciu filtered deck.
- * → usunięta: Delete note (usuwa wszystkie karty notatki); Empty cards (puste karty); Change note type do typu z mniejszą liczbą kart (zostaje pierwsze n).
- Brakujące przejścia: kryterium „empty card”, kiedy karta wchodzi w learning ponownie po błędzie (relearning), leech.

**L2. Note** [E, częściowo]. Źródło: podręcznik `§ "Add Note Screen"`, `§ "Edit Note Screen"`; narracja `context/changes/note-save-flow/research.md`.
- Dodanie: wybór note type i talii, wypełnienie pól, tagi; zapis generuje karty. Narracja: przy dodaniu backend sprawdza pola (EMPTY, cloze) i blokuje zapis; DUPLICATE jest dozwolony (`research.md:62-67`) — backend, poza repo.
- Edycja: zmiana pól i tagów; zmiana talii dotyczy wybranej karty, nie notatki (`§ "Edit Note Screen"`). Narracja: przy edycji nie ma fields check (`research.md:67`).
- Zmiana note type: zostaje pierwsze n kart, gdy nowy typ ma ich mniej.
- Oznaczenie: marked (tag), flagi są na kartach.
- Usunięcie: Delete note usuwa notatkę i wszystkie jej karty.
- Brakujące: czy edycja może zostawić notatkę z pustym pierwszym polem [U, backend poza repo]; co oznacza „zapis notatki” dla kanałów zewnętrznych (`context/changes/refactor-opportunities/research.md:249-254`).

**L3. Deck** [E, częściowo]. `docs.ankidroid.org/ § "Add button"`, `§ "Other Deck Actions"`, `§ "Deck Overview Screen"`; `changelog.html:853`.
- create (Create deck / Create subdeck; nowa talia staje się wybrana, `changelog.html:853`) → rename → options → delete (z możliwością undo).
- Filtered deck: create (kryteria, limit liczby kart) → rebuild ↔ empty → delete (karty wracają do original deck).
- Usunięcie talii a review reminders: przypomnienie przechodzi w orphaned (L4).
- Brakujące: co dzieje się z kartami i podtaliami usuwanej zwykłej talii [U]; reguły Default deck [U].

**L4. Review Reminder** [E]. `docs/review_reminders/README.md`.
- created (unikalne ID, `:119-120`) → scheduled (alarm, `:192`) → przy czasie: sprawdzenie, czy firing już nie nastąpił, i zapis `latestNotifTime` (`:194-195`) → zaplanowanie następnego dnia (`:196`) → pre-fire checks (threshold, advanced) → fire albo skip (`:17-20`, `:197-198`).
- fired → snoozed (5 min / 1 h) → jednorazowy fire bez nowego planowania (`:214-222`).
- enabled ↔ disabled (pole `enabled`, `:94`, `:109`) [I: przejście opisane tylko przykładem JSON].
- * → orphaned, gdy talia znika; orphaned → aktywne, gdy talia wraca; orphaned → deleted tylko ręcznie (`:149-153`).
- modyfikacja = destroy + recreate z nowym ID (`:119`).
- błąd migracji schematu → deleted + exception report + toast (`:134-136`).
- restart urządzenia/procesu → reschedule wszystkich; zaległy fire natychmiast (`:200-204`).

**L5. Profile** [E]. `docs/multiprofile/README.md:129-169`.
- added = registered + dormant (tylko metadane w registry, bez folderów) → loaded/active (folders, `deckPath`) → switched (zapis `last_active_profile_id`, restart aplikacji) → deleted (nie aktywny; dysk najpierw, wpis w registry na końcu).
- Brakujące: zmiana nazwy (rename) profilu [U]; co z AnkiWeb login przy przełączaniu (TODO `:34-36`).

**L6. Sync kolekcji** [E, częściowo]. `docs.ankidroid.org/ § "Via Cloud Sync"`, `§ "Dealing with merge conflicts on AnkiWeb"`, `§ "Advanced"`.
- pierwszy sync (upload albo download, potwierdzenie nadpisania pustej kolekcji) → incremental sync (tylko zmiany) → conflict → wybór strony (full upload/download, druga strona traci zmiany od ostatniego sync) → sync jak zwykle. Force full sync wymusza pełny transfer.
- Narracja: zmiana schematu note type wymusza full sync (`context/map/repo-map.md:151`) — backend, poza repo [I co do mechanizmu].

**L7. Zgoda na analytics** [E]. `docs/analytics/README.md:42-54`; `changelog.html:785`.
- opted out (domyślnie) → opted in (checkbox, `analytics_opt_in_v2`) → w próbie 10% albo nie (`:65-66`). 2.25.0 zresetował wszystkie flagi opt-in.

**L8. Backup** [E]. `docs.ankidroid.org/ § "Automatic Backups"`: created (przy starcie, >5 h od poprzedniego) → retained (domyślnie 8 ostatnich) → restore (z menu ekranu talii). Co restore nadpisuje: [U].

## Rules

| ID | Reguła (cytat, dla podręcznika parafraza) | Wiąże | Zakres | Źródło | Uwagi |
|---|---|---|---|---|---|
| R01 | „If the number of due cards is greater than or equal to the card trigger threshold, the review reminder fires … Otherwise, the notification is skipped” | Review Reminder, due, Card Trigger Threshold | encja | `docs/review_reminders/README.md:18-20` | E |
| R02 | Due liczone „including those in sub-decks” | Scope, subdeck | encja | `docs/review_reminders/README.md:18` | E |
| R03 | „A `ReviewReminder` is (essentially) immutable and must be destroyed and recreated with a new ID to be modified. This ensures no two reminders will have the same ID.” | Review Reminder | encja | `docs/review_reminders/README.md:119-120` | E |
| R04 | „Notifications do not fire for these orphaned review reminders” | orphaned, Fire | encja | `docs/review_reminders/README.md:150` | E |
| R05 | „only one notification is actually sent to the user” (przy podwójnym fire) | Fire, Notification | encja | `docs/review_reminders/README.md:206-208` | E |
| R06 | „If a migration fails, the app intentionally does not crash … the failing review reminders are deleted” | Review Reminder | polityka | `docs/review_reminders/README.md:134-136` | E |
| R07 | „it is good policy to always add a schema migration for any change, no matter how small” | Review Reminder schema | polityka (inżynierska) | `docs/review_reminders/README.md:140` | E |
| R08 | Przypomnienie o zakresie A da się zapisać w preferencji zakresu B: „a fragile invariant” | Scope, Review Reminder | encja | `docs/review_reminders/README.md:168-170` | E: dokument sam mówi, że niezmiennik nie jest strukturalnie strzeżony |
| R09 | Przypomnienia talii nie listują przypomnień talii podrzędnych: „the review reminders of child decks are not listed” | Scope, subdeck | encja | `docs/review_reminders/README.md:56-57` | E |
| R10 | „If dismissed, the `PermissionsBottomSheet` is never shown again.” | notification permission | polityka | `docs/review_reminders/README.md:229-230` | E |
| R11 | ProfileId: „**Never the user's display name.**” | ProfileId, ProfileMetadata | encja | `docs/multiprofile/README.md:13`, `:65` | E |
| R12 | „profiles cannot see each other's settings” | profile, prefs | polityka | `docs/multiprofile/README.md:16` | E |
| R13 | „All user preferences are per-profile. … There is no global SharedPreferences for user settings.” | profile, prefs | polityka | `docs/multiprofile/README.md:40-42`, `:53-54` | E; patrz konflikt C4 |
| R14 | „Refuse to delete the currently-active profile.” | profile, active profile | encja | `docs/multiprofile/README.md:165` | E |
| R15 | „Registry removal: only after all files are confirmed gone” (disk-first, registry-last) | profile, registry | encja | `docs/multiprofile/README.md:154`, `:169` | E |
| R16 | Usuwanie profilu usuwa tylko „a whitelist of known AnkiDroid filenames” | profile, collection directory | polityka (bezpieczeństwo danych) | `docs/multiprofile/README.md:161-163` | E |
| R17 | `deckPath` nie jest nadpisywany, jeśli już ustawiony | Profile collection directory | encja | `docs/multiprofile/README.md:125` | E |
| R18 | „the authoritative location is whatever `PREF_COLLECTION_PATH` holds” | collection, profile | encja | `docs/multiprofile/README.md:102` | E |
| R19 | Przełączenie profilu wymaga restartu aplikacji | profile | encja | `docs/multiprofile/README.md:142-145` | E |
| R20 | „We never include card content, deck names, note fields, sync credentials, or file paths.” | analytics, card, deck, field | polityka | `docs/analytics/README.md:25-26` | E |
| R21 | „Default state: **opted out**. A hit leaves the device only if all of the following are true” | analytics | polityka | `docs/analytics/README.md:42-54` | E |
| R22 | Sync, crash reporting i analytics są opt-in; dane crash tylko do naprawy crashy, analytics tylko do ustalania priorytetów | sync, crash reporting, analytics | polityka | `fastlane/…/full_description.txt:38-42` | E |
| R23 | „JavaScript API: blocked calls which could read and modify cards (other than the currently selected card)”, z możliwością odblokowania w advanced settings | JS API, card | polityka | `changelog.html:737-741` | E (2.25.0) |
| R24 | „Reviewer: cards require permission to launch apps” | card template, Study Screen | polityka | `changelog.html:727-731` | E (2.25.0) |
| R25 | [parafraza] Bury ukrywa do następnego dnia; Suspend do ręcznego unsuspend | bury, suspend | encja (card) | `docs.ankidroid.org/ § "App Bar"` (Study Screen) | E |
| R26 | [parafraza] Delete note usuwa notatkę i wszystkie jej karty | note, card | encja | `docs.ankidroid.org/ § "App Bar"` (Study Screen) | E |
| R27 | [parafraza] Karty z filtered deck wracają do original deck po nauce lub po usunięciu filtered deck | filtered deck, original deck | encja | `docs.ankidroid.org/ § "Filtered Decks"` | E; mechanizm: backend, poza repo [I] |
| R28 | [parafraza] Import collection package całkowicie zastępuje zawartość; deck package się scala; import `.anki2` zastępuje kolekcję | collection, deck package | polityka | `docs.ankidroid.org/ § "Importing Anki Files"`, `§ "Importing Anki Databases (.anki2)"` | E |
| R29 | [parafraza] Przy konflikcie sync jedna strona nadpisuje drugą; zmiany po drugiej stronie od ostatniego sync przepadają | sync, merge conflict | polityka | `docs.ankidroid.org/ § "Dealing with merge conflicts on AnkiWeb"` | E |
| R30 | [parafraza] Kopiowanie przez USB oznacza utratę powtórek zrobionych na urządzeniu | collection, review history | polityka | `docs.ankidroid.org/ § "Via USB"` | E |
| R31 | [parafraza] Backup powstaje tylko, gdy od poprzedniego minęło ponad 5 h; domyślnie trzymanych jest 8; bez dźwięków i obrazów | backup | polityka | `docs.ankidroid.org/ § "Automatic Backups"` | E |
| R32 | [parafraza] Zmiana note type na typ z mniejszą liczbą kart zachowuje tylko pierwsze n kart | note type, card | encja (note) | `docs.ankidroid.org/ § "Edit Note Screen"` | E; backend, poza repo [I] |
| R33 | [parafraza] Reset progress czyści stan karty, ale nie historię powtórek | card, review history | encja | `docs.ankidroid.org/ § "Edit Note Screen"` | E |
| R34 | [parafraza] Zmiana talii w edytorze dotyczy wybranej karty | card, deck, note | encja | `docs.ankidroid.org/ § "Edit Note Screen"` | E |
| R35 | [parafraza] Eksport bez scheduling information jest traktowany jako udostępnianie talii (usuwa tagi marked i leech) | export, tag | polityka | `docs.ankidroid.org/ § "Exporting Anki Files"` | E |
| R36 | [parafraza] Domyślnie 20 nowych kart dziennie | new card, deck options | polityka (domyślna) | `docs.ankidroid.org/ § "Deck Counts"` | E; liczy backend, poza repo [I] |
| R37 | „FSRS: suspended cards are excluded from rescheduling.” | FSRS, suspend | polityka | `changelog.html:831` (sekcja „Anki 26.05 features”) | E; backend, poza repo (dokument przypisuje to Anki 26.05) |
| R38 | Przy dodawaniu backend blokuje EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE, UNRECOGNIZED; MISSING_CLOZE wymaga potwierdzenia; „DUPLICATE jest sukcesem” | note, field, cloze, note type | encja (note) | `context/changes/note-save-flow/research.md:62-67`, `:250-257` | E (opis kodu); walidacja: backend, poza repo |
| R39 | `addNote` rzuca wyjątek „przy braku typu notatki, złej liczbie pól albo braku talii Default”, oraz przy `note.id != 0` | note, note type, field, Default deck | encja (note) | `context/changes/note-save-flow/research.md:244` (KDoc) | E (twierdzenie KDoc); backend, poza repo |
| R40 | Talią dodania nie może być filtered deck: „gdy brak talii albo jest filtrowana, `defaults.deckId`” | note, filtered deck | encja | `context/changes/note-save-flow/research.md:268` | E (opis kodu); jako reguła produktu: I |
| R41 | „Wstecz / Up … **nigdy nie zapisuje**”; przy niezapisanych zmianach dialog odrzuć/anuluj | note, Note Editor | encja | `context/changes/note-save-flow/research.md:121` | E (opis kodu) |
| R42 | „Część nośna, czyli ochrona przed podwójnym dodaniem z #17375, musi zostać.” | note (add) | encja | `context/changes/refactor-opportunities/research.md:56`; `plan.md:5` | E |
| R43 | Stan docelowy: „Wyjątek backendu przy dodawaniu pokazuje dialog błędu, nie crash. Notatka nie powstaje, a edytor zostaje otwarty z treścią.” | note | encja | `context/changes/refactor-opportunities/plan.md:49` | E; **stan planowany, nie obecny** |
| R44 | Stan docelowy: po nieudanym zapisie edycji edycja zostaje jako niezapisana i da się ją zapisać ponownie | note | encja | `context/changes/refactor-opportunities/plan.md:50`; `plan-brief.md:23` | E; stan planowany |
| R45 | Zmiany schematu note type wymuszają full sync | note type, full sync | polityka | `context/map/repo-map.md:151`; `context/map/evidence/4-people.md:10` | E (twierdzenie mapy); backend, poza repo |
| R46 | `:libanki` ma odwzorowywać upstream `pylib`; dodatki AnkiDroid wymagają „strong justification” | domain types | polityka (inżynierska granica modelu) | `libanki/README.md:16`, `:20-24`; `anki-common/README.md:18-19`; `AnkiDroid/src/main/java/com/ichi2/anki/backend/README.md:6-7` | E |
| R47 | „Removal of donation links” / Play policy | – | polityka (dystrybucja) | `changelog.html:678`, `:847` | E; nie dotyczy modelu, odnotowane dla kompletności |

## Multiple meanings

| ID | Słowo | Znaczenie 1 | Znaczenie 2 (i dalsze) | Et. |
|---|---|---|---|---|
| MM1 | review | czynność nauki: „reminds the user to review their Anki cards” (`docs/review_reminders/README.md:7`) | stan karty: review card / „To Review” (`docs/review_reminders/README.md:40`; `docs.ankidroid.org/ § "Deck Counts"`); ekran: „that specific deck's reviewer” (`docs/review_reminders/README.md:21`), `changelog.html:724` („Reviewer:”) | E |
| MM2 | notification | pojedynczy fire review remindera (`docs/review_reminders/README.md:8`) | legacy powiadomienie „More than n cards due” i statusy typu zakończony sync (`docs.ankidroid.org/ § "Notifications"`); powiadomienie po sync (`changelog.html:640`) | E |
| MM3 | Default | Default profile, ProfileId `"default"` (`docs/multiprofile/README.md:13`, `:28`, `:166`) | Default deck (`context/changes/note-save-flow/research.md:244`, `:272`) | E |
| MM4 | deck options | opcje nauki talii, strona Deck Options (`docs.ankidroid.org/ § "Other Deck Actions"`; `changelog.html:643`; `context/map/repo-map.md:82`) | plik preferencji profilu `profile_<id>_deck_options.xml`, wymieniony jako per-profile user settings (`docs/multiprofile/README.md:16`, `:86`) | E dla obu użyć; że to różne dane: I |
| MM5 | card / flashcard | karta generowana z notatki (`docs.ankidroid.org/ § "Add Note Screen"`, usunięcie notatki usuwa jej karty, `§ "App Bar"`) | fiszka = notatka: flashcards (notes) (`docs.ankidroid.org/ § "Add button"`); „Add cards by intent” (`README.md:35`), „card editor/adder” (`fastlane/…/full_description.txt:22`) dodają notatki | E |
| MM6 | preset | „presets” w custom study (`docs.ankidroid.org/ § "Other Deck Actions"`) | preset jako grupa deck options: w dokumentach nie występuje (podręcznik nie ma „options group”) | E / U |
| MM7 | collection | zbiór danych użytkownika (`docs.ankidroid.org/ § "Exporting collection package"`); app-wide scope reminderów (`docs/review_reminders/README.md:9`) | plik `collection.anki2` i katalog „Profile collection directory” (`docs/multiprofile/README.md:18`); „Collection path” (`docs.ankidroid.org/ § "Advanced"`) | E (różne poziomy tego samego pojęcia, nie sprzeczność) |
| MM8 | app-wide / global | scope remindera = cała kolekcja (`docs/review_reminders/README.md:9`, `:73`) | „truly global” plik dla wszystkich profili (`docs/multiprofile/README.md:53-54`); „App-wide:” = cała aplikacja w changelogu (`changelog.html:499`) | E |

Synonimy (jedno pojęcie, wiele nazw, bez konfliktu znaczeń) [E]: filtered deck = dynamic deck (`fastlane/…/full_description.txt:32`); full sync = one way sync = force full upload/download (`changelog.html:526`; `docs.ankidroid.org/ § "Advanced"`); Deck List = Deck Picker = Decks; Deck Overview Screen = Study Options; Study Screen = Reviewer = New Study Screen (dwa ekrany równolegle, `context/map/repo-map.md:160-166`); note type = model, card template = cardModel, field = fieldModel (diagram).

## Conflicting statements

| ID | Starsze | Nowsze | Jak ustalono kolejność | Et. |
|---|---|---|---|---|
| C1 | Diagram ER: encje `decks` (z `currentModelId`), `models`, `cardModels`, `fieldModels`; notka „To be completed: A lot of tables, fields, relationships are missing” (`docs/anki-entity-relationships.png`) | Słownik podręcznika i changeloga: note type, card template / card type, field, note, card (`docs.ankidroid.org/ § "Add Note Screen"`, `§ "Custom Card Layout"`; `changelog.html:797`) | git: diagram `ede2112256` 2011-02-17; podręcznik: stopka 2026-10-17; changelog 2.25.x: 2026-09-27..10-17. Diagram nie ma note, card, collection, tag, review log | E |
| C2a | `fastlane/…/full_description.txt:11` „spaced repetition” (bez algorytmu); `:5`, `:13` „more than 6000” | `README.md:32-33` i `marketdescription.txt:13`, `:15`: „AI-optimized FSRS algorithm”, „more than 10,000 premade decks” | git: fastlane ostatnia zmiana treści `6967cc8732` 2024-08-16 (usunięto „supermemo 2 algorithm”); README i marketdescription `fdc67a5db2` 2025-05-09 „docs: supermemo -> FSRS”. Nowsze: README/marketdescription | E |
| C2b | `marketdescription.txt:27` „import existing collection files (via Anki Desktop)”, `:35` „27 localisations”, `:12` bez video/mathjax | `fastlane/…/full_description.txt:25` (bez „via Anki Desktop”), `:34` „dozens of localisations”, `:10` z video, mathjax | git: fastlane `6967cc8732` 2024-08-16 poprawił te pozycje; marketdescription zmieniano później tylko w FSRS/10,000 i kapitalizacji. Dla tych pozycji nowsza jest fastlane. Żadna kopia nie jest w pełni aktualna | E |
| C3 | Podręcznik [parafraza]: powiadomienie, gdy due jest więcej niż n kart (`docs.ankidroid.org/ § "Notifications"`) | `docs/review_reminders/README.md:27`: review reminders zastępują „legacy notifications system”; próg to „greater than or equal to” (`:18-19`) | git README: `70d076c338` 2026-09-07, `d00f4f2ca7` 2026-10-06. Upstream #21748 (otwarty, 2026-09-06) mówi, że funkcja jest nadal w alpha i czeka na publiczne wydanie. Klucz `pref_new_review_reminders` (`common/android/README.md:55`) sugeruje przełącznik [I]. Wniosek [I]: oba opisy są dziś prawdziwe dla różnych grup (publiczny legacy vs alpha); różni się też semantyka progu (> vs ≥) | E + I |
| C4 | `docs/multiprofile/README.md:53-54`: rejestr profili to „the only file that is truly global”; `:40-42` wszystkie preferencje per-profile | `docs/analytics/README.md:34-36`: `client_id` w dedykowanym pliku `analyticsPrefs`, „survives profile switches” | git: multiprofile `c318405e21` 2026-05-31; analytics `585df11dcc` 2026-08-16 … `71979b21e5` 2026-10-08. Nowsze: analytics. Multiprofile sam zastrzega, że nie jest źródłem prawdy (`:3-6`). Czy `analytics_opt_in_v2` jest per-profile: U | E |
| C5 | `changelog.html:724`: „Reviewer: cards can no longer open dangerous links” (2.25.0, 2026-09-27) | `changelog.html:490`: „Reviewing: Re-enable HTTP(s) links - our security fixes went too far” (2.25.3, 2026-10-17) | daty wydań w nagłówkach `changelog.html:471`, `:671`. Decyzja częściowo odwrócona: linki HTTP(S) znów działają; reguła o uruchamianiu aplikacji (`:727`) nie jest odwołana | E |
| C6 | Podręcznik (ten sam dokument): eksport kolekcji jako `collection.apkg` (`docs.ankidroid.org/ § "Advanced Actions"`, `§ "Copy all decks from Anki Desktop to AnkiDroid via USB"`) | Podręcznik: collection package nazywa się `collection.colpkg` (`docs.ankidroid.org/ § "Importing Anki Files"`) | brak daty sekcji; jedna strona. Który format jest bieżący: I (colpkg nowszy w Anki), do potwierdzenia w kodzie | E + I |
| C7 | `context/changes/note-save-flow/change.md:12`: zapis „przez NoteService i CollectionManager”; `context/map/repo-map.md:245`: edytor „osadzany w przeglądarce, reviewerze i edytorze szablonów” | `context/changes/note-save-flow/research.md:61` („Ścieżka zapisu nie przechodzi przez `NoteService`”), `:69`, `:631` (osadzany tylko w przeglądarce i `NoteEditorActivity`) | ten sam dzień (2026-11-29); research jest późniejszy i jawnie koryguje oba twierdzenia | E (dotyczy kodu, nie produktu) |
| C8 | Store: „import existing collection files” jako funkcja (`fastlane/…/full_description.txt:25`) | Podręcznik: ręczny import `.anki2` nie jest oficjalnie wspierany (`docs.ankidroid.org/ § "Importing anki2 files manually"`) | brak dat do porównania; możliwe, że chodzi o `.colpkg`, nie `.anki2` [I] | E + I |

## Unknowns

- **U1. Definicje rdzenia Anki** (note, card, deck, note type, card states, relearning, Good/Easy, leech, siblings, Easy Days, preset/options group, Default deck). Szukano: cały podręcznik (pytania WebFetch o te słowa: „relearning”, „sibling”, „learning steps”, „Default deck”, „options group” nie występują), README, fastlane, marketdescription, trzy README funkcji, changelog 2.25.x. Podręcznik odsyła do „Key Concepts” podręcznika Anki desktop, którego nie ma w inwentarzu.
- **U2. Reguły harmonogramu i FSRS** (kiedy karta przechodzi new → learning → review, jak liczony jest due, limity dzienne poza domyślnym 20). Dokumenty mówią tylko, że robi to scheduler/FSRS; backend, poza repo.
- **U3. Walidacja przy edycji notatki** (pusty pierwszy pole, cloze) i przy zapisie z kanałów zewnętrznych (`:api`, ContentProvider, JS API). Narracja sama zostawia to jako pytanie produktowe (`context/changes/refactor-opportunities/research.md:80`, `:249-254`).
- **U4. Usuwanie zwykłej talii**: co dzieje się z jej kartami i podtaliami. Szukano: podręcznik `§ "Other Deck Actions"` (tylko: akcja usuwa wybraną talię, z możliwością undo), README reminders (tylko orphaned).
- **U5. Restore z backupu**: co dokładnie nadpisuje i gdzie leżą backupy według podręcznika. Podręcznik tego nie mówi; multiprofile pokazuje folder `backup/` w katalogu kolekcji (`docs/multiprofile/README.md:108`).
- **U6. Profil a konto AnkiWeb**: czy login AnkiWeb jest per profil (TODO `docs/multiprofile/README.md:34-36`), czy review reminders są per profil (pole `profileID` w JSON, `docs/review_reminders/README.md:96`, przy pliku osobnym od głównych preferencji, `:71`).
- **U7. Aktualność podręcznika**: stopka 2026-10-17 to data budowy strony, nie treści. Podręcznik nie wspomina FSRS, profili, review reminders, nowego study screena ani 7 kolorów flag; podaje 4 kolory flag (`§ "App Bar"`). Które sekcje są przestarzałe: U.
- **U8. Image Occlusion** jako note type: brak definicji poza changelogiem i narracją.
- **U9. Flagi i liczba kolorów**: podręcznik wymienia 4 kolory; innego dokumentu nie ma.

## Komendy

- `Read`: brief agenta, `0-sources.md`, `0-documents.md`, `docs/anki-entity-relationships.png`, `context/map/repo-map.md`, `context/changes/note-save-flow/research.md` (2 zakresy), `context/changes/refactor-opportunities/research.md` (2 zakresy), `plan.md` (1–104).
- `cat -n` na README, fastlane, marketdescription, `docs/review_reminders/README.md`, `docs/multiprofile/README.md`, `docs/analytics/README.md`, README modułów, `change.md`, `plan-brief.md`.
- `git log --follow --format='%h %ad %s' --date=short -- <dokument>` dla 9 dokumentów; `git show --stat fdc67a5db2`; `git show 6967cc8732 -- fastlane/…/full_description.txt`; `git log -S'10,000' -- marketdescription.txt README.md`.
- `grep -n '^#'` (nagłówki narracji); `grep -n -E '<h[1-4]|Version'` i `awk` z usuwaniem tagów na `changelog.html` l. 464–923; `grep -n -i` po `docs/development`, `docs/contributing`, `docs/ankidroid`, `context/map/evidence/*.md`; `find . -name README.md`.
- `WebFetch https://docs.ankidroid.org/` × 11 (spis treści, 7 tematycznych, 1 dodatkowy, 2 weryfikacje brzmienia).
- `gh search issues --repo ankidroid/Anki-Android "review reminders"`; `gh issue view 21748 --repo ankidroid/Anki-Android` (tylko odczyt).
