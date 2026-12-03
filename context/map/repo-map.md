---
artifact: repo-map
generated: 2026-11-29
repo_root: . (fork Zikuszymek/Anki-Android of ankidroid/Anki-Android, branch 10xdevs-m4)
history_window: "12 months ago..HEAD @ 61a970d4b0 (course commit, excluded; last counted 694a1ffaef) — effective 2025-11-29..2026-11-27 (committer date), 3498 counted commits"
evidence_sources: git + gh (ankidroid/Anki-Android, read-only — 2670 PRs, 1486 issues)
graph_coverage: "Kotlin/Java: jdeps 25 -filter:none on compiled classes built 2026-11-28 (level 2), high, 990/990 production files; Gradle modules: settings/build.gradle.kts (level 1), high; card-viewer JS: git grep (level 4), low; TS tools/localization: relative imports (level 4), medium, build-only; lint-rules/buildSrc/baselineprofile/shell/Python: none"
evidence: context/map/evidence/
---

# Mapa projektu: AnkiDroid

## TL;DR

AnkiDroid to androidowy klient Anki: użytkownik tworzy notatki (pola + typ notatki → karty), uczy się ich w sesji nauki, a planowaniem powtórek (FSRS) i modelem danych zarządza backend Rust (`net.ankiweb.rsdroid`), opakowany w Kotlinie przez `libanki`.
Kolekcja synchronizuje się z AnkiWeb, a zewnętrzne aplikacje i szablony kart sięgają do niej przez publiczny ContentProvider i JS API.
Rdzeń produktu to cztery ekrany: **sesja nauki** (`review`), **przeglądarka kart** (`card-browser`), **edytor notatek** (`note-editor`) i **ekran talii** (`deck-picker`); razem mają 31% zmian, najwięcej fixów w liczbach bezwzględnych i najwięcej bugów od użytkowników.
W 2026Q4 tempo skoczyło do ~718 commitów/mies., głównie przez kampanię jednego maintainera (modularyzacja, motywy/Compose, odporność na process death; 91% commitów z trailerem `Assisted-by`), więc liczby bezwzględne między kwartałami nie są porównywalne i ranking opiera się na udziałach.
Wśród ekranów najbardziej boli tam, gdzie zbiegają się krytyczność, zgłoszenia i splątanie: `DeckPicker.kt` (2692 linie) jest zrośnięty pętlami z synchronizacją, plikami kolekcji i importem, dwa ekrany nauki (stary i nowy) żyją równolegle i zbierają najwięcej bugów, a edytor ma niezamknięty epizod image occlusion.
Pod ekranami są dwa ryzyka dla całej aplikacji: dostęp do kolekcji (`CollectionManager`/`libanki`) to nośny kontrakt, który niesie praktycznie jedna osoba i którego fasada przecieka, a nowe multi-profile w warstwie plików kolekcji jest dopiero w budowie.
Przeglądarka kart jest w połowie migracji do `:feature:browse`.

Graf capability (krawędzie runtime ≥ 10 powiązań plik→plik, bez ujść foundations/engine; linia przerywana = krawędź pod prąd z foundations). Źródło: `evidence/3-structure.md` (jdeps), nie rysowany ręcznie:

```mermaid
graph LR
  card_browser["card-browser"]
  deck_picker["deck-picker"]
  foundations["foundations (ujście)"]
  note_editor["note-editor"]
  note_types["note-types"]
  reminders["reminders"]
  review["review"]
  scheduling["scheduling"]
  settings["settings"]
  storage_profiles["storage-profiles"]
  sync["sync"]
  telemetry["telemetry"]
  widgets["widgets"]
  foundations -.->|36| telemetry
  review -->|33| settings
  settings -->|33| review
  foundations -.->|29| storage_profiles
  foundations -.->|29| settings
  deck_picker -->|24| storage_profiles
  review -->|23| note_editor
  foundations -.->|18| review
  note_editor -->|15| settings
  deck_picker -->|14| sync
  storage_profiles -->|14| settings
  sync -->|14| settings
  reminders -->|14| storage_profiles
  review -->|11| storage_profiles
  card_browser -->|11| settings
  note_types -->|11| review
  deck_picker -->|11| scheduling
  deck_picker -->|11| settings
  card_browser -->|11| review
  review -->|10| scheduling
  foundations -.->|10| widgets
  note_types -->|10| telemetry
  settings -->|10| telemetry
  settings -->|10| storage_profiles
  reminders -->|10| settings
```

Wszystkie capability płyną do dwóch ujść: **foundations** i **engine**. Najwięcej krawędzi do engine mają review (150), note-editor (98) i scheduling (78). Do diagramu nie weszły import-export, integrations i engine, bo żadna ich krawędź poza ujściami nie ma ≥ 10 powiązań.

## Teren

Buzz: **W** (wysoki), **Ś** (średni), **N** (niski), względem pozostałych capability. Kolumny: zmiana = udział zmian i trend (historia), fixy = udział fixów i reverty (historia), tarcie = bugi, reverty, drugie podejścia, review (forge), uwaga = plany i proza (dyskusja), zasięg = blast radius i cykle (graf). Krytyczność: **high**, gdy obszar tworzy, zmienia lub usuwa dane użytkownika, obsługuje konto AnkiWeb, wystawia dane innym aplikacjom albo zależy od niego cała aplikacja; **medium** dla powiadomień, widgetów, ustawień i telemetrii; **low** dla dokumentacji.

| Capability | Co robi | Kryt. | Zmiana | Fixy | Tarcie | Uwaga | Zasięg | Trend | Gdzie żyje |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **review** | sesja nauki: stary `Reviewer` + nowy study screen, render kart, TTS, whiteboard, previewer | high | W (9,2%) | Ś (33%) | **W** (61 bugów użytk., cherry-pick 8,5%) | Ś | W (rdzeń SCC, eksportuje model sterowania) | fading (udział) | `ui/windows/reviewer/`, `Reviewer.kt`, `AbstractFlashcardViewer.kt`, `cardviewer/`, `previewer/` |
| **deck-picker** | ekran główny, drzewo talii, nawigacja, start sync/importu | high | W (6,0%) | Ś (31%; Q4 39%) | **W** (seria 7 fixów `restore`, CR 23%) | N | **W** (fan-out 177, pętle z sync/storage/import) | constant | `DeckPicker.kt`, `deckpicker/`, `navigation/`, `HomeScreenNavigation.kt` |
| **note-editor** | notatki, media, nagrywanie, tagi, image occlusion | high | W (7,1%) | W (35,6%) | **W** (revert IO, 15 otwartych bugów, najstarsze 360 d) | **W** (5 issues planistycznych) | Ś | constant | `NoteEditorFragment.kt`, `noteeditor/`, `multimedia/`, `recorder/`, `tags/` |
| **card-browser** | wyszukiwanie, kolumny, operacje masowe | high | W (8,9%) | W (Q4 45%) | **W** (11 otwartych bugów, ANR 353 d, p90 29 d) | N | Ś | seasonal | `browser/` w `AnkiDroid` + `feature/browse`, `CardBrowser.kt` |
| **storage-profiles** | start, storage, uprawnienia, multi-profile, backup, sprawdzanie bazy | high | W (5,2%, rising) | Ś (Q4 39%) | N (code-scan liczony osobno) | **W** (`docs/multiprofile`) | **W** (zależy od niej 15/15) | rising | `multiprofile/`, `preferences/profiles/`, `startup/`, `InitialActivity.kt`, `utils/Permissions.kt` |
| **engine** | API kolekcji nad backendem Rust, lease/lock, undo, `ChangeManager` | high | N (2,9%) | N (20%) | **W**\* (revert bez ponownego wdrożenia, CR 24%, p90 32 d) | **W** (`libanki/README`, migracje na backend) | **W** (`CollectionManager` 180 zależnych) | constant | `libanki/`, `anki-common/…/CollectionManager.kt` |
| sync | logowanie AnkiWeb, sync, workery mediów | high | N (1,9%) | **W** (38,5%; Q4 52%) | Ś (p90 33 d) | N | Ś (pętla z `DeckPicker`, 5 plików woła `Backend`) | constant | `Sync.kt`, `sync/`, `worker/`, `account/` |
| scheduling | deck options, custom study, filtered decks, study options, statystyki | high | Ś (3,7%) | W (Q4 46%) | Ś (17 bugów użytk.) | N | N (logika w Rust) | constant | `dialogs/customstudy/`, `StudyOptions*`, `scheduling/`, `pages/DeckOptions.kt` |
| note-types | typy notatek, edytor szablonów, change note type | high | Ś (3,8%) | Ś (29,5%) | Ś (CR 22%) | Ś | N (liść, I_f 0,96) | seasonal | `CardTemplateEditor.kt`, `notetype/`, `NoteTypeFieldEditor.kt` |
| import-export | import apkg/CSV, eksport, shared decks | high | N (2,6%) | Ś (33,9%) | N | N | Ś (`AnkiActivity ↔ Import`) | constant | `Import.kt`, `utils/ImportUtils.kt`, `shareddeck/` |
| integrations | ContentProvider + `:api`, JS API, intencje, add-ony | high | N (1,8%) | Ś (28%) | N (17% zamkniętych bez merge = GSoC) | Ś (kontrakt JS API) | Ś (+ konsumenci zewnętrzni: unknown) | seasonal | `api/`, `provider/CardContentProvider.kt`, `IntentHandler.kt`, `AnkiDroidJsAPI.kt` |
| settings | ekrany ustawień, rejestr `Prefs` | medium | Ś (5,4%) | N (20,6%) | N | N | W (`Prefs` 61 zależnych, pętla z `AnkiDroidApp`) | fading | `preferences/`, `settings/Prefs.kt` |
| reminders | przypomnienia o nauce, alarmy, powiadomienia | medium | Ś (3,4%) | N (23,6%) | N | W (`docs/review_reminders`) | Ś (21/23 plików w SCC) | seasonal (Q2–Q3) | `reviewreminders/`, `services/` |
| widgets | widżety ekranu głównego | medium | N (2,4%) | Ś (28%) | N | Ś | N (czysty moduł) | rising | `widgets/` |
| telemetry | analytics opt-in, ACRA, ANR | medium | N (1,4%) | Ś (zawyżone słowem „crash”) | Ś (p90 42 d) | Ś (`docs/analytics`) | Ś (`CrashReportService` 51 zależnych, ale Ce = 0) | seasonal (Q3) | `analytics/`, `AcraCrashReporter.kt`, `common/android/…/crashreporting/` |

\* Tarcie w engine opiera się na małej próbie (113 zmergowanych PR).

Źródła: aktywność i trend `1-history.md:15-35`, `:119-139`; fixy `1-history.md:154-174`; tarcie i plany `2-discussion.md:11-31`, `:47-83`; zasięg `3-structure.md:27-44`, `:98-110`.

Koszyki techniczne (bez rankingu):
- **foundations** (24,7% zmian): motywy (`theme_*.xml`), ogólne katalogi stringów, `AnkiDroidApp`, `AnkiActivity`, `CoroutineHelpers`, Compose UI kit i test fixtures. To ujście zależności (Ca_f 378). Dwa pliki zachowują się jednak jak warstwa wejścia: `AnkiDroidApp` (Ce 72) i `AnkiActivity` (Ce 40).
- **platform** (9,0%): Gradle, CI (emulator, screenshot, publish do Google Play), własne reguły lint, baseline profile.
- **docs** (0,5%): README, proza modułów, fastlane.

Pokrycie: **unmapped 0,0%**, koszyki catch-all razem 34,2% zmian (próg 40%). Znana luka: `CustomStudyDialogTest.kt` (29 commitów) trafia do foundations zamiast do scheduling.

**Gdzie foldery nie pasują do capability:**
- **Jedna capability w wielu folderach:**
  - card-browser leży w `AnkiDroid/…/browser` (27 plików, w tym gorące `CardBrowserFragment`/`ViewModel`), `feature/browse` (12), `anki-common/…/browser` i `CardBrowser.kt`;
  - engine to `libanki/` plus `CollectionManager` w `anki-common`;
  - storage-profiles leży w `multiprofile/`, `preferences/profiles/`, `startup/`, `introduction/`, `ui/windows/permissions/`, `anki-common/…/common/storage` i plikach najwyższego poziomu;
  - sync to `sync/`, `account/`, `worker/`, `anki-common/…/sync` i `Sync.kt`, czyli funkcje rozszerzające `DeckPicker`.
- **Jeden folder dla wielu capability:**
  - `AnkiDroid/src/main/java/com/ichi2/anki/` (76 plików, ~12 capability);
  - `dialogs/` (64 pliki, ~10 capability);
  - `pages/`: deck options, statystyki, IO, import CSV, usuwanie konta;
  - `preferences/`: settings, sync, reminders, profile.

## Realne powiązania

**Runtime (jdeps, `3-structure.md`):**
- **deck-picker → storage-profiles / sync / import-export.** Krawędzie: 24 do storage-profiles, 14 do sync, 7 do import-export. Do tego dochodzą pętle 2-plikowe:
  - `DeckPicker ↔ Sync`, `↔ SyncErrorDialog`;
  - `↔ DatabaseCheck`, `↔ IntroductionActivity`, `↔ BackupPromptDialog`, `↔ DatabaseErrorDialog`, `↔ EmptyCardsDialogFragment`;
  - `↔ Import`.

  Sync i sprawdzanie bazy są zaimplementowane jako funkcje rozszerzające `DeckPicker` (`3-structure.md:103`, `:144-146`). Co-change to potwierdza: deck-picker + sync ma najwyższą confidence (0,27), a deck-picker + storage ma support 49 (`1-history.md:201`, `:211`). **Ręcznie utrzymywany kontrakt, niemechaniczny.**
- **review ↔ settings** (33/33 krawędzie). Wspólny model sterowania (`ViewerAction`, `Binding`, `Gesture`, `CardSide`) mieszka w review, a `Prefs` w settings (`3-structure.md:154`). Co-change: support 56 (`1-history.md:198`). Ręczny.
- **review → note-editor** (23). Reviewer używa `NoteService`, `SoundUtils`, `LanguageHintService` i tagów, więc dziedzina „notatka” rozlewa się na dwie capability (`3-structure.md:105`). Co-change: support 55. Ręczny.
- **review ↔ integrations**: pętla `Reviewer/AbstractFlashcardViewer ↔ AnkiDroidJsAPI`, bo JS API sprawdza `activity is Reviewer` (`3-structure.md:143`).
- **foundations → funkcje (pod prąd).** `AnkiDroidApp` sięga do 23 plików funkcji. Klasa bazowa `AnkiActivity` zna `DeckPicker`, `Import`, `ExportReady*`, więc każda aktywność ciągnie za sobą import i eksport (`3-structure.md:163`, `:109`). Pętla `AnkiDroidApp ↔ Prefs` wciąga 60 użytkowników `Prefs` do dużego SCC (`3-structure.md:142`).
- **engine → storage-profiles**: `CollectionManager` zna `CollectionHelper`, `StorageDecision` i wyjątki storage (`3-structure.md:164`).
- **Przeciekająca fasada engine**: 23 pliki w 12 capability wołają `net.ankiweb.rsdroid.Backend` bezpośrednio, z pominięciem libanki. W sync to 5 plików (`3-structure.md:165`).
- **Duży SCC**: 254 pliki `:AnkiDroid` (36% modułu) z 15 capability. Gdy usunąć `AnkiDroidApp`, `AnkiActivity`, `DialogHandler` i `DeckPicker`, zostaje rdzeń 46 plików: review, card-browser, note-editor, note-types (`3-structure.md:120-136`). Graf modułów Gradle jest acykliczny i wymuszany przez build.

**Tylko co-change (bez dominującej krawędzi runtime):**
- storage-profiles + sync, confidence 0,23: `DatabaseErrorDialog`, `MediaCheckFragment` ↔ `Sync`, `SyncWorker`;
- integrations + storage-profiles, confidence 0,22: `IntentHandler` ↔ `StartupGuards`, czyli routing intencji przed gotowym storage (`1-history.md:213-214`).

**Kontrakty:**
- `CollectionManager.kt` (180 zależnych) i `Collection.kt` (155) to nośne kontrakty;
- `CrashReportService` (51, Ce = 0) to stabilny kontrakt;
- `Prefs` (61) to rejestr z pętlą;
- JS API to kontrakt tylko przez stringi: 67 nazw w `js-api.js` i 68 gałęzi w `AnkiDroidJsAPI.kt`. Dodatkowa gałąź to `init`, którą `js-api.js` woła bezpośrednio w konstruktorze, więc obie strony się zgadzają; kompilator tego jednak nie pilnuje;
- `:api`/ContentProvider: stałe `const val` nie zostawiają krawędzi, konsumenci są `unknown (external)` (`3-structure.md:246-251`).

**Mechaniczne (tańsze niż ręczne kontrakty):**
- korytarz i18n (katalogi stringów + `SentenceCase*` + `TranslationTest`, strzeżony przez lint);
- settings + telemetry 0,24: rejestr ustawień raportowanych do analytics, sprawdzany przez `PreferencesAnalyticsTest`;
- tabela tras `Destination` (SCC 13 plików, config-as-code);
- 114 krawędzi wyłącznie z inline (3,5%);
- `build.gradle.kts`/manifest;
- ViewBinding/`R` (`1-history.md:234-235`, `3-structure.md:229-239`).

**Sprzeczności, czyli pytania:**
- **note-types** ma krytyczność high (zmiany schematu wymuszają full sync), a w grafie jest prawie liściem (I_f 0,96). `CardTemplateEditor.kt` (1851 linii) ma niski zasięg statyczny, ale semantyka zmian jest groźna. Czy test pokrywa mapowanie ordinali? (`1-history.md:76`, `3-structure.md:106`)
- **engine** ma największy zasięg i jest krytyczny, a zmienia się mało i niesie go jedna osoba (73%). Kto poza nią rozumie cykl życia kolekcji?
- **integrations**: publiczny kontrakt z zewnętrznymi konsumentami, a buzz w repo jest niski. Nie wiadomo, kto korzysta z JS API i ContentProvidera poza repo.
- **sync** ma najwyższy udział fixów i jest krytyczny, ale nie ma dokumentu planistycznego, a 5 jego plików omija libanki.

## Strefy ryzyka

Kwalifikacja: krytyczność high i co najmniej dwie niezależne rodziny buzz na poziomie W. Odrzucone sygnały mechaniczne są w „Wygląda gorąco, nie jest”.

Każda strefa ma linię **„Dziś w kodzie”**: co z sygnału widać w obecnym kodzie, a co jest tylko w historii. Sprawdzone 2026-12-03 na `694a1ffaef` (kod aplikacji w forku się od tego czasu nie zmienił), a stan issues odczytany z `gh` tego samego dnia.

1. **Sesja nauki (`review`): dwa ekrany nauki naraz, najwięcej bólu użytkowników.**
   - Krytyczność: high (rdzeń wartości, zapis odpowiedzi).
   - **Dziś w kodzie: potwierdzone.** Oba ekrany nauki działają obok siebie: stary `Reviewer.kt` (2237 linii) i nowy `ReviewerFragment.kt` (786 linii). Wybiera między nimi `Prefs.isNewStudyScreenEnabled`, domyślnie wyłączony (`Prefs.kt:462`), a rozgałęzia się na nim 12 plików (m.in. `IntentHandler.kt:201`, `Reviewer.kt:2174`, ekrany ustawień). Liczby bugów to dane z okna historii.
   - Zmiana W: 498 commitów, 9,2% zmian (`1-history.md:18`).
   - Tarcie W: 61 bugów użytkowników (najwięcej), w tym 32 o nowym study screenie; cherry-pick do stable 8,5% (najwięcej) (`2-discussion.md:13`, `:56-57`).
   - Zasięg W: 36 plików w dużym SCC i 19 w jego rdzeniu; eksportuje `Flag`/`Binding`/`Gesture` do settings i card-browser (`3-structure.md:102`, `:136`).
   - Wspólna przyczyna zmiany i tarcia to budowa nowego study screena. Bugi zgłaszają jednak użytkownicy, a nie git, więc to niezależny pomiar.
   - Pliki: `AnkiDroid/src/main/java/com/ichi2/anki/ui/windows/reviewer/ReviewerFragment.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/ui/windows/reviewer/ReviewerViewModel.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/Reviewer.kt` (2237 linii), `AnkiDroid/src/main/java/com/ichi2/anki/AbstractFlashcardViewer.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/AnkiDroidJsAPI.kt`.

2. **Ekran talii (`deck-picker`): ekran-węzeł zrośnięty z synchronizacją, plikami kolekcji i importem.**
   - Krytyczność: high (tworzenie i usuwanie talii, wejście do nauki).
   - **Dziś w kodzie: potwierdzone.** `DeckPicker.kt` ma 2692 linie i 230 importów. `Sync.kt` to dalej funkcje rozszerzające `DeckPicker`, a `DatabaseCheck.kt` też zna ten ekran. Seria fixów `restore …` to historia: czy problem z odtwarzaniem ekranu wciąż występuje, nie sprawdzałem w działającej aplikacji.
   - Zmiana W: `DeckPicker.kt` ma 178 zmian i 64 fixy (`1-history.md:47`).
   - Tarcie W: seria 7 fixów `restore …` po odtworzeniu ekranu (2026-06..11) to prawdziwe drugie podejścia; CR 23% (`2-discussion.md:15`, `:54`).
   - Zasięg W: największy fan-out w repo (Ce_f 177, `DeckPicker.kt` Ce 128) i 8 pętli 2-plikowych z sync, storage i importem (`3-structure.md:103`, `:144-147`).
   - 475 par re-fix na tym pliku to głównie koncentracja zmian w jednym pliku, więc liczą się tylko jako jedna seria.
   - Pliki: `AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/deckpicker/DeckPickerViewModel.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/DatabaseCheck.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/HomeScreenNavigation.kt`.

3. **Edytor notatek (`note-editor`): niezamknięty epizod image occlusion i najstarsze otwarte bugi.**
   - Krytyczność: high (tworzy notatki i media).
   - **Dziś w kodzie: potwierdzone, z jedną niewiadomą.** Edytor ma 2928 linii i 7 rozgałęzień `currentNotetypeIsImageOcclusion()`. UI image occlusion wycofane revertami z 2025-12-04 nie wróciło: od tamtej pory edytora dotknęły tylko 2 małe poprawki IO (`dd4ad5f8ad`, `6b08bc4d68`). #19678 i #19679 są dalej otwarte. Niewiadoma: czy to UI wróci, czy zastąpi je migracja do „New Anki Editor” (#21353, otwarte).
   - Zmiana W: 410 commitów, 7,1% zmian (`1-history.md:21`).
   - Fixy W: 35,6% (`1-history.md:157`).
   - Tarcie W: jeden PR #19680 z 7 revertami UI image occlusion, bez ponownego wdrożenia; #19678 i #19679 otwarte od 360 dni; 15 otwartych bugów (najwięcej) (`2-discussion.md:17`, `:50`, `:58`). Reverty liczę raz: fixy i tarcie dzielą ten sam epizod.
   - Uwaga W: 5 issues planistycznych, m.in. migracja do „New Anki Editor” (#21353) i przepisanie nagrywarki (#20570) (`2-discussion.md:73`).
   - Pliki: `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt` (2928 linii), `AnkiDroid/src/main/java/com/ichi2/anki/pages/ImageOcclusion.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/dialogs/tags/TagsDialog.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/servicelayer/NoteService.kt`.

4. **Dostęp do kolekcji (`engine`): nośny kontrakt, który niesie jedna osoba, z przeciekającą fasadą.**
   - Krytyczność: high (przez engine płyną wszystkie dane użytkownika).
   - **Dziś w kodzie: potwierdzone.** `CollectionManager` pojawia się w 187 plikach produkcyjnych (`git grep -l`). 11 plików poza `libanki` i `CollectionManager` importuje `net.ankiweb.rsdroid.Backend` wprost; jdeps liczy 23, bo widzi też użycia bez importu. Koncentracja autorstwa i revert `defaultsForAdding` to historia.
   - Zasięg W: `CollectionManager` ma 180 zależnych plików, `Collection` 155; zasięg przechodni obejmuje 44% kodu; 23 pliki w 12 capability omijają libanki (`3-structure.md:100`, `:165`).
   - Tarcie W\*: revert `defaultsForAdding` bez ponownego wdrożenia; najwyższy udział `CHANGES_REQUESTED` (24%); p90 do merge 32 dni (`2-discussion.md:27`, `:51`). Próba jest mała (113 PR).
   - Uwaga W: nowy `libanki/README.md`, 3 issues migracyjne (#19956 edytor szablonów na backend, #21204) (`2-discussion.md:72`).
   - Koncentracja autorstwa jest dodatkowym kontekstem, nie rodziną buzz: 73% wobec baseline 57%, druga osoba ma 4% (`4-people.md:118`).
   - Pliki: `anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt`, `libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt`, `libanki/README.md`.

5. **Pliki kolekcji i profile (`storage-profiles`): nowe multi-profile pod całą aplikacją.**
   - Krytyczność: high (pliki kolekcji, backupy, uprawnienia; zależy od niej 15/15 capability).
   - **Dziś w kodzie: potwierdzone, ale ukryte przed użytkownikiem.** `ProfileManager` startuje przy każdym uruchomieniu aplikacji (`AnkiDroidApp.kt:152`), więc jego błąd dotyczy wszystkich. Ekran zmiany profilu jest domyślnie schowany (`Prefs.switchProfileEnabled`, `Prefs.kt:488`), więc większość użytkowników jeszcze go nie widzi.
   - Zmiana W (rising) i uwaga W (`docs/multiprofile/README.md` z 2026-05; etykieta `Multi Profile`: 20 PR + 17 issues) mają wspólną przyczynę, bo to nowy podsystem w budowie (reguła 4). Liczę je raz (`1-history.md:129`, `2-discussion.md:68`).
   - Zasięg W, niezależny: `Permissions.kt`, `StartupGuards.kt` i `CollectionHelper.kt` używane w 7–8 capability; 27/51 plików w SCC; pętle z `DeckPicker` (`3-structure.md:101`).
   - Fixy rosną z 19% (Q2) do 39% (Q4) (`1-history.md:182`). 45 issues `code-scan` to kampania skanowania, nie bugi (mechaniczne).
   - Pliki: `AnkiDroid/src/main/java/com/ichi2/anki/multiprofile/ProfileManager.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/preferences/profiles/SwitchProfilesFragment.kt`, `anki-common/src/main/kotlin/com/ichi2/anki/startup/StartupGuards.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/InitialActivity.kt`, `AnkiDroid/src/main/java/com/ichi2/utils/Permissions.kt`.

6. **Przeglądarka kart (`card-browser`): w połowie migracji, z falą fixów w Q4.**
   - Krytyczność: high (masowe zmiany i usuwanie danych).
   - **Dziś w kodzie: potwierdzone.** Przeglądarka ma trzy miejsca naraz: osobny ekran `CardBrowser.kt` (widok dzielony na tablecie tylko za flagą deweloperską, `Prefs.kt:465`), zakładkę Browse na ekranie głównym (`HomeScreenNavigation.kt:183`) i 12 plików w `:feature:browse`. W zakładce Browse fragment nie dostaje powiadomień o zmianach, bo `ChangeManager` subskrybuje tylko `CardBrowser.kt:144`, a `DeckPicker.opExecuted` reaguje tylko na `studyQueues` (`DeckPicker.kt:2639`). ANR #19737 jest dalej otwarty.
   - Zmiana W i fixy W liczę jako jeden sygnał (wspólna kampania „nowe wyszukiwanie / zakładka Browse / `:feature:browse`”): 8,9% zmian, udział fixów 19% (Q2) → 45% (Q4) (`1-history.md:125`, `:162`, `:182`).
   - Tarcie W, niezależne: 31 bugów zespołu (8 otwartych), ANR w Split Browser otwarty od 353 dni (#19737), p90 do merge 29 dni, najwyższa gęstość markerów długu (1,88/1k) (`2-discussion.md:16`, `:58`, `:91`).
   - Koncentracja autorstwa: 72% ponad baseline, stabilnie w obu połówkach roku (`4-people.md:119`).
   - Pliki: `AnkiDroid/src/main/java/com/ichi2/anki/browser/CardBrowserFragment.kt` (2163 linie), `AnkiDroid/src/main/java/com/ichi2/anki/browser/CardBrowserViewModel.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/CardBrowser.kt`, `feature/browse/src/main/java/com/ichi2/anki/browser/`.

**Watch** (tuż pod progiem):
- **Synchronizacja z AnkiWeb** (`sync`) ma najwyższy udział fixów: 38,5%, w Q4 52% (logowanie, workery, metered) (`1-history.md:156`). Tarcie (p90 33 d) i zasięg (pętla z `DeckPicker`, 5 plików z bezpośrednim `Backend`) są średnie. Krytyczność high: konto AnkiWeb i dane poza urządzeniem.
- **Planowanie powtórek** (`scheduling`) ma Q4 46% fixów (custom study po process death), ale zasięg niski, bo logika żyje w Rust (`1-history.md:161`, `3-structure.md:107`).

**Wygląda gorąco, nie jest** (mechaniczne):
- **Fala 2026Q4 (718 commitów/mies., 360 PR/mies.):** kampania jednego maintainera, w 91% `Assisted-by` (reguły 4 i 7). Etykiety trendu liczono z udziałów (`1-history.md:117`, `:266`).
- **platform, 20% fixów:** w 73% to iteracja CI, testów i buildu (reguła 5). Koncentracja platform 69% wynika z tego, że jedna osoba prowadzi CI (`1-history.md:261`, `4-people.md:120`).
- **foundations, 364 fixy:** 120 z nich to polerowanie motywów i Compose (reguła 5). Hub katalogów stringów to korytarz strzeżony przez lint i testy (reguła 3) (`1-history.md:262`, `:268`).
- **7 revertów w note-editor:** to jedno zdarzenie. Revert libanki to spillover w 5 innych capability (reguła 12) (`1-history.md:264`).
- **Huby z commitów-sweepów:** `CardTemplateEditor`, `InsertFieldDialog`, `HelpDialog`, `ImportUtils`, `CustomStudyDialog`, widżety. Po odrzuceniu sweepów tracą 65–90% partnerów (`1-history.md:267`).
- **475 par re-fix w deck-picker:** 427 z nich to koncentracja w `DeckPicker.kt` (`2-discussion.md:118`).
- **349 issues `code-scan` (2026-11):** zautomatyzowany przegląd maintainerów. Pokazują, gdzie skierowano skan, nie gdzie są problemy użytkowników (`2-discussion.md:120`).
- **Zamknięte bez merge w sync i integrations (15–17%):** duplikaty PR od nowych osób w sezonie GSoC 2026Q1 (`2-discussion.md:119`).
- **„Stabilność” w telemetry:** zawyżona słowem „crash” w zakresie `crash-reporting` (`1-history.md:265`).
- **Pętla `Destination` (13 plików), krawędzie wyłącznie z inline, `@Preview`:** config-as-code i artefakty kompilatora (`3-structure.md:229-239`).
- **David Allison jako top-1 we wszystkich 17 obszarach:** to cecha całego zespołu (baseline), nie ryzyko pojedynczej capability (`4-people.md:114`).

## Kogo zapytać

Baseline: 113 osób w oknie, top-1 ma 57% commitów, 3 osoby pokrywają 80%, efektywnie to 2,8 autora. W ostatnich 90 dniach aktywnych było 45 osób. Faktyczna grupa maintainerów (recenzja + merge) to David Allison, Ashish Yadav, Brayan Oliveira, Mike Hardy i SanjaySargam (`4-people.md:5-7`, `:164`). 97,8% zmergowanych PR ma recenzję człowieka innego niż autor (`2-discussion.md:33`).

| Strefa | Zapytaj | Dlaczego (w stosunku do baseline) | Do przeczytania |
| --- | --- | --- | --- |
| Sesja nauki (`review`) | **Brayan Oliveira** (nowy study screen, przyciski odpowiedzi, previewery); **David Allison** (legacy `Reviewer`, TTS, whiteboard, congrats) | para: 32% i 48%, Brayan ×3 swojego udziału w zespole | PR #23317 |
| Ekran talii (`deck-picker`) | **David Allison** (`DeckPickerViewModel`, auto-sync, błędy startu); **Ashish Yadav** (crash → komunikat, dialogi storage) | 55% (baseline), 15% | seria `fix(deck-picker)` z Q4 |
| Edytor notatek (`note-editor`) | **David Allison** (tagi, IO, `NoteEditorFragment`); **Ashish Yadav** (media, nagrywanie, wyścigi przy zapisie) | 60% (baseline), 16% | seria `fix(note-editor)` 2026-11-21, PR #19680 (revert IO) |
| Dostęp do kolekcji (`engine`) | **David Allison** (praktycznie jedyny autor); **Ashish Yadav** (główny recenzent engine; zdublowane subskrypcje `ChangeManager`) | **73%, ponad baseline**, druga osoba ma 4% | `libanki/README.md` |
| Pliki kolekcji i profile (`storage-profiles`) | **Ashish Yadav** (multi-profile, przełączanie, MetaDB per profil); **David Allison** (start, decyzja o storage) | para: 30% i 48% | PR #22872, PR #22759, `docs/multiprofile/README.md` |
| Przeglądarka kart (`card-browser`) | **David Allison** (wyszukiwanie, `:feature:browse`); **Ashish Yadav** (search view, process death) | **72%, ponad baseline** | seria `fix(browser)` 2026-11-25 |
| *watch* Synchronizacja z AnkiWeb (`sync`) | David Allison (worker, metered); Brayan Oliveira (logowanie) | 56% (baseline) | PR #22273 |

Wszystkie numery PR pochodzą z `4-people.md:166-185`. Osoby od węższych tematów (bottom nav, find & replace, typowany `Deck`, uprawnienia powiadomień) są w pełnej tabeli `4-people.md:38-106`.

## Pierwszy dzień

1. `anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt`, a potem `libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt`: jak każdy ekran dostaje kolekcję. Najważniejszy kontrakt w repo.
2. `AnkiDroid/src/main/java/com/ichi2/anki/AnkiDroidApp.kt` i `AnkiDroid/src/main/java/com/ichi2/anki/AnkiActivity.kt`: korzeń kompozycji i klasa bazowa. To one spinają duży SCC, więc warto je znać przed każdą zmianą przekrojową.
3. `AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt` z `AnkiDroid/src/main/java/com/ichi2/anki/deckpicker/DeckPickerViewModel.kt` i `AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt`: wejście do aplikacji. Tu widać, jak sync, sprawdzanie bazy i import są przyklejone do ekranu.
4. `AnkiDroid/src/main/java/com/ichi2/anki/ui/windows/reviewer/ReviewerFragment.kt` (nowy) obok `AnkiDroid/src/main/java/com/ichi2/anki/Reviewer.kt` i `AnkiDroid/src/main/java/com/ichi2/anki/AbstractFlashcardViewer.kt` (stary): sesja nauki w dwóch wersjach. JS API to `AnkiDroid/src/main/java/com/ichi2/anki/AnkiDroidJsAPI.kt` + `AnkiDroid/src/main/assets/scripts/js-api.js`.
5. `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt`: tworzenie danych. Jako fragment osadzają go tylko `NoteEditorActivity` i panel przeglądarki na tablecie (`CardBrowser.kt:417`); sesja nauki, podgląd, ekran talii i intencje otwierają go jako osobny ekran przez `NoteEditorDestination` (poprawione po analizie L3).
6. `AnkiDroid/src/main/java/com/ichi2/anki/browser/CardBrowserFragment.kt` + `AnkiDroid/src/main/java/com/ichi2/anki/browser/CardBrowserViewModel.kt`, potem `feature/browse/`: przeglądarka i to, dokąd zmierza modularyzacja.
7. `anki-common/src/main/kotlin/com/ichi2/anki/startup/StartupGuards.kt` + `AnkiDroid/src/main/java/com/ichi2/anki/multiprofile/ProfileManager.kt` + `docs/multiprofile/README.md`: storage i profile, od których zależy reszta.
8. `AnkiDroid/src/main/java/com/ichi2/anki/settings/Prefs.kt`: rejestr ustawień z pętlą do `AnkiDroidApp`. Przez niego przechodzi współpraca review ↔ settings.

## Ograniczenia

- **Okno:** 12 miesięcy po dacie commita, efektywnie 2025-11-29..2026-11-27, 3498 policzonych commitów. Wyłączone: 185 commitów botów, 43 podbicia wersji, 16 commitów masowych (SPDX, KDoc, przenosiny) i commit kursu `61a970d4b0`.
- **Porównywalność w czasie:** `Assisted-by` rośnie z 0% do 91% na kwartał, a tempo z ~143 do ~700 commitów/mies., więc liczby commitów i PR między kwartałami nie są porównywalne. Historia i dyskusja używały udziałów.
- **Źródła:** git oraz `gh` tylko do odczytu na `ankidroid/Anki-Android`: 100% PR (2670) i issues (1486) z okna.
  - Treści PR i issues nie czytano, więc związki przyczynowe są `inference`: revert IO ↔ #19678/#19679 oraz seria `restore` ↔ przebudowa bottom nav.
  - 27% issues i 67 PR pozostało bez przypisania; liczby issues per capability to górne granice.
- **Pokrycie grafu:**
  - Kotlin/Java: jdeps poziom 2, wysoka pewność, 990/990 plików produkcyjnych, klasy świeże względem HEAD;
  - moduły Gradle: poziom 1;
  - JS card viewera: poziom 4, niska pewność;
  - brak grafu dla `lint-rules`, `buildSrc`, `baselineprofile`, shell/Python i workflowów.
- **Pokrycie capability:**
  - unmapped 0,0%, catch-all 34,2%;
  - znana luka: `CustomStudyDialogTest.kt` przypisany do foundations;
  - foundations obejmuje `AnkiDroidApp`/`AnkiActivity`/`DialogHandler`, które strukturalnie są warstwą wejścia, więc wnioski o warstwach dla foundations to `inference`;
  - część przenosin git zapisał jako D+A, więc licznik zmian tych plików jest zaniżony.
- **Sub-agenci:** wszyscy czterej zakończyli pracę, bez luk.
- **Czego mapa NIE mówi:**
  - jak często aplikacja pada w produkcji (ACRA na `ankidroid.org/acra`, GA4: poza zasięgiem);
  - jak zachowuje się backend Rust (osobne repo, 12 podbić wersji w oknie; 156 plików używa `rsdroid`), w tym strony webowe deck options, statystyk i card info dostarczane przez backend do `pages/`;
  - churn tłumaczeń per locale (wyjście Crowdin wyłączone celowo jako szum);
  - kto konsumuje `:api`, ContentProvider, intencje i JS API (`unknown (external)`);
  - co się dzieje poza GitHubem (forum, Discord, Play Store);
  - historia gałęzi stable/release;
  - które recenzje przygotowano z AI na kontach ludzi;
  - kto nadal jest aktywny (lukstbit od 2026-10-05, Hari Srinivasan od 2026-08-11);
  - formalna własność: brak `CODEOWNERS`, `MAINTAINERS` i `.mailmap`; tożsamości scalono tylko dla 7 par o wspólnym e-mailu;
  - recenzenci per capability: próba 150 PR z 18 dni.
- **Sprzężenia runtime niewidoczne w grafie:**
  - manifest: 46 komponentów, 13 exported;
  - WorkManager: 10 plików;
  - BroadcastReceivers i alarmy;
  - klucze `setFragmentResult`: 30 plików;
  - szyna `ChangeManager`/`OpChangesNotifier`: 12 plików;
  - refleksja: 8 plików, plus `SingleFragmentActivity` tworzący fragmenty z nazwy klasy;
  - stałe `const val`;
  - 55 plików bez zależnych statycznie (`Ca = 0`): nie wiadomo, czy to martwy kod, czy wejście przez manifest lub refleksję.
- **Warte osobnego dochodzenia:**
  1. wydzielenie sync, sprawdzania bazy i importu z `DeckPicker` (funkcje rozszerzające, 8 pętli);
  2. 23 pliki z bezpośrednim `net.ankiweb.rsdroid.Backend`: czy fasada libanki ma być jedyną drogą;
  3. kontrakt JS API (kontrakt tylko przez stringi, bez testu zgodności nazw) i jego zewnętrzni konsumenci;
  4. plan wygaszenia starego `Reviewer` wobec nowego study screena;
  5. stan image occlusion po revercie i bugi #19678/#19679;
  6. bezpieczeństwo zmian schematu w `CardTemplateEditor` (krytyczny liść grafu).
- **Narzędzia warte instalacji** (nie instalowano):
  - Konsist lub ArchUnit: reguły warstw w `:AnkiDroid`, np. „`AnkiActivity` nie zna ekranów” i „tylko engine używa `Backend`”;
  - `modules-graph-assert`: acykliczność modułów w CI;
  - `code-maat`: coupling w oknie przesuwnym przy odświeżaniu mapy.
