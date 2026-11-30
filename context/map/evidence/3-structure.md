# Evidence: structure

Źródło: statyczny graf zależności HEAD `61a970d4b0` (kod = `694a1ffaef`, commit kursowy nie dotyka kodu), przypisany do capabilities wyłącznie przez `context/map/.work/capabilities.tsv` (`graph-metrics.mjs --modules` i `attribute.py cap`). Surowe dane: `context/map/.work/` (`edges-kotlin-java.csv`, `edges-js.csv`, `edges-ts.csv`, `cap-analysis.txt`, `scc-probe.txt`, `inline-check-all.tsv`, `manifest-components.tsv`, `ext-coupling.tsv`). Graf **objaśnia** capabilities, nie ustala rankingu.

## Graph sources

| Język / warstwa | Źródło | Poziom | Pewność | Pokrycie | Ślepe punkty |
| --- | --- | --- | --- | --- | --- |
| Gradle, poziom modułów (13 modułów) | `settings.gradle.kts` + `dependencies {}` w każdym `build.gradle.kts` | 1 (granice wymuszane przez build) | wysoka | 13/13 modułów | tylko poziom modułu; `testFixtures`/`lintChecks`/`baselineProfile` to krawędzie testowe/build |
| Kotlin/Java, poziom plików (11 modułów runtime) | `jdeps 25.0.4` (JBR z Android Studio) `-verbose:class -filter:none` na skompilowanych klasach `fullDebug`/`debug` + własny parser `.class` (atrybut `SourceFile` klasy zewnętrznej → plik w `git ls-files`) | 2 (toolchain) | wysoka | **990/990** plików produkcyjnych `src/main` (100%); 5 264 klasy, 5 052 zmapowane (5 049 po katalogu pakietu, 3 po nazwie pliku — klasy obejściowe w `androidx.*` i `com.google.android.material.snackbar`) | refleksja, manifest, stringi (intencje, fragment results, JS API), `const val` wklejane przez kompilator, kod Rust |
| JavaScript (card viewer: 6 plików `assets/scripts` + `card_template.html`) | `git grep` ścieżek assetów i endpointów (`fetch("ankidroid/…")`, `postMessage`) | 4 (fallback) | **niska** | 14 krawędzi | brak `import` — skrypty to globalne `<script src>`; wywołania przez `evaluateJavascript` i stringowe endpointy nie są importami |
| TypeScript (`tools/localization/src`, 5 plików) | relatywne `import … from "./…"` | 4 | średnia (mały, prosty kod) | 8 krawędzi, wszystkie `build` | to narzędzie Crowdin (platform), nie produkt |
| Nieobjęte grafem | `lint-rules` (39 plików), `buildSrc` (24), `baselineprofile` (3) — brak skompilowanych klas lokalnie; testy (803 unit + 107 androidTest/testFixtures) — wyłączone z grafu runtime, użyte tylko w „Test risks”; shell/Python w `tools/`, `.github/` | — | — | — | patrz Unknowns |

Świeżość klas (`evidence`): wszystkie katalogi klas zbudowane 2026-11-28 14:25–14:31, czyli **po** ostatnim commicie z kodem (`694a1ffaef`, 2026-11-27 20:53 UTC) i przed commitem kursowym (14:51, tylko `.agents/`, `.claude/`, `context/`); drzewo robocze czyste. Spójność: każdy z 990 plików ma klasy i żadna klasa nie wskazuje nieistniejącego pliku → klasy odpowiadają HEAD. Pokryty tylko wariant `fullDebug` (flavor `play` nie ma własnego kodu).

Normalizacja (`evidence`): wyłączone klasy generowane — 203 ViewBinding (`*.databinding.*`), 4 `BuildConfig`, 5 AIDL (`android.content.pm.IPackageStatsObserver*`), klasy `R` (jdeps: „not found”); pakiety zewnętrzne usunięte. Klasy zagnieżdżone, lambdy i 505 kopii `$$inlined$` mapowane do pliku klasy zewnętrznej (nie do własnego `SourceFile`, który dla inline potrafi wskazywać plik androidx). Wynik: **4 978 krawędzi plik→plik**, `runtime` 4 970, `type` 8 (tylko adnotacje Compose `@Preview`), krawędzie w obrębie jednego pliku (9 502 pary klas) pominięte.

Kontrola artefaktów inline (`evidence`, `inline_check.py`): Kotlin numeruje kod wklejonych funkcji inline powyżej ostatniej linii pliku wywołującego; dla wszystkich **3 271 krawędzi między capabilities** sprawdzono numery linii referencji w `javap -c -l`. Wynik: 3 064 `real`, **114 inline-only (3,5%)**, 93 nierozstrzygnięte (referencje tylko w tabelach wyjątków/zmiennych lokalnych — np. `catch (e: StorageAccessException)`). 112 ze 114 artefaktów trafia do foundations (`DialogOutline.kt` 49, `FragmentViewBindings`/`ActivityViewBindings` (vbpd) 48, `Compat.kt`/`CompatHelper.kt` 14) — zawyżają one Ca foundations i **nie tworzą żadnego cyklu**: wśród 299 krawędzi „pod prąd” i z cykli 2-plikowych nie ma ani jednej inline-only. Zostawione jako `runtime` (bajtkod naprawdę je ładuje), opisane w Mechanical signals.

Zgodność poziomów (`evidence`): wszystkie 28 krawędzi moduł→moduł widocznych w bajtkodzie są zadeklarowane w Gradle; graf modułów jest acykliczny i wymuszany przez build. Wszystkie cykle opisane niżej żyją **wewnątrz jednego modułu** (`:AnkiDroid`, `:libanki`, `:anki-common`). Jedyna zadeklarowana zależność niemal bez krawędzi: `:AnkiDroid → :api` = 2 krawędzie plikowe (`CardContentProvider.kt` → `FlashCardsContract.kt`, `api/Flag.kt`), bo kontrakt providera to głównie stałe `const val` wklejane przez kompilator.

## Capability graph

Gęstość (`evidence`): 153 z 240 możliwych par skierowanych ma ≥ 1 krawędź runtime; `graph-metrics` widzi jeden cykl obejmujący wszystkie 16 capabilities, 0 punktów wejścia i 0 liści. Na poziomie „czy jest krawędź” graf jest prawie pełny, więc strukturę czyta się z **wag** (liczby krawędzi plik→plik) i kierunku większościowego.

| Capability | Pliki prod. | Moduły (pliki) | Ca / Ce (capabilities, graph-metrics) | I | Ca_f (pliki spoza, które z niej korzystają) | Ce_f (pliki spoza, których używa) | I_f | Zasięg przechodni wstecz | Pliki `:AnkiDroid` w dużym SCC |
| --- | --: | --- | --: | --: | --: | --: | --: | --: | --: |
| foundations | 341 | AnkiDroid 193, common:android 59, anki-common 35, common 31, compat 17, vbpd 6 | 15 / 14 | 0.48 | 378 | 119 | 0.24 | 49% | 34/193 |
| engine | 68 | libanki 52, anki-common 10, AnkiDroid 6 | 15 / 4 | 0.21 | 236 | 23 | **0.09** | 44% | 0/6 |
| telemetry | 31 | AnkiDroid 25, common:android 3, common 3 | 15 / 4 | 0.21 | 84 | 21 | 0.20 | 36% | 3/25 |
| settings | 68 | AnkiDroid 60, common:android 6, common 2 | 15 / 13 | 0.46 | 103 | 119 | 0.54 | 40% | 22/60 |
| storage-profiles | 64 | AnkiDroid 51, anki-common 11, common:android 2 | 15 / 10 | 0.40 | 59 | 96 | 0.62 | 36% | 27/51 |
| review | 103 | AnkiDroid 103 | 9 / 10 | 0.53 | 51 | 167 | 0.77 | 25% | 36/103 |
| note-editor | 81 | AnkiDroid 78, note-editor 3 | 8 / 10 | 0.56 | 21 | 160 | 0.88 | 25% | 19/78 |
| card-browser | 47 | AnkiDroid 33, feature:browse 12, anki-common 2 | 8 / 12 | 0.60 | 14 | 125 | 0.90 | 27% | 19/33 |
| deck-picker | 24 | AnkiDroid 22, anki-common 2 | 10 / 15 | 0.60 | 23 | 177 | 0.89 | 26% | 13/22 |
| scheduling | 27 | AnkiDroid 27 | 6 / 11 | 0.65 | 13 | 93 | 0.88 | 25% | 13/27 |
| note-types | 23 | AnkiDroid 23 | 3 / 8 | 0.73 | 4 | 100 | **0.96** | 25% | 14/23 |
| sync | 22 | AnkiDroid 20, anki-common 2 | 6 / 8 | 0.57 | 14 | 58 | 0.81 | 25% | 14/20 |
| import-export | 20 | AnkiDroid 20 | 6 / 8 | 0.57 | 13 | 69 | 0.84 | 25% | 13/20 |
| integrations | 26 | AnkiDroid 18, api 8 | 9 / 13 | 0.59 | 17 | 87 | 0.84 | 26% | 5/18 |
| reminders | 23 | AnkiDroid 23 | 7 / 8 | 0.53 | 16 | 60 | 0.79 | 25% | **21/23** |
| widgets | 22 | widgets 21, AnkiDroid 1 | 6 / 5 | 0.45 | 8 | 50 | 0.86 | 27% | 1/1 |

Niezmapowane: **0 plików** (graph-metrics `Unmapped: 0`). „Zasięg przechodni wstecz” = odsetek 990 plików, które przechodnio zależą od dowolnego pliku capability (górna granica). Prawie identyczne ~25% dla wszystkich funkcji to skutek dużego SCC (patrz Cycles): każdy jego członek „dosięga” wszystkiego, co od SCC zależy.

Wszyscy płyną do dwóch ujść (`evidence`, krawędzie plikowe): do foundations — review 276, note-editor 265, card-browser 184, deck-picker 147, note-types 136, storage-profiles 135, settings 126, scheduling 109, import-export 92, sync 68, reminders 67, widgets 58, integrations 40, engine 47, telemetry 18; do engine — review 150, note-editor 98, scheduling 78, foundations 75, card-browser 73, note-types 64, deck-picker 45, integrations 41, storage-profiles 32, settings 29, reminders 26, sync 25, widgets 21, import-export 18. Diagram poniżej pomija te ujścia i pokazuje strukturę między funkcjami (krawędzie ≥ 10 plików; linia przerywana = krawędź **wychodząca z** foundations, czyli pod prąd warstw). Pełny wariant: `context/map/.work/cap-graph-full.mmd` (graph-metrics, 153 krawędzie) i `cap-graph-weighted.mmd` (wagi ≥ 20).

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

(import-export, integrations i engine nie mają krawędzi ≥ 10 poza ujściami: import-export → telemetry 8, integrations → review 9, engine → storage-profiles 5.)

## Blast radius per capability

Capabilities o krytyczności **high** wg scan contract. „Kontrakty” = pliki capability najczęściej używane przez inne capabilities (liczba plików-klientów, liczba capabilities). Wszystkie liczby `evidence` z `cap-analysis.txt`.

| Capability | Kto zależy (incoming, krawędzie plikowe) | Od czego zależy poza foundations/engine (outgoing) | Kontrakty importowane przez innych | Odczyt |
| --- | --- | --- | --- | --- |
| engine | review 150, note-editor 98, scheduling 78, foundations 75, card-browser 73, note-types 64, deck-picker 45, integrations 41 … (Ca_f 236, 15/15 capabilities) | storage-profiles 5, telemetry 2, settings 1 (+ foundations 47) | `CollectionManager.kt` (176 plików, 15 cap.), `libanki/Collection.kt` (134, 15), `Decks.kt` (50, 12), `sched/Scheduler.kt` (31, 8), `observability/OpChangesNotifier.kt` (28, 10) | `evidence`: najbardziej stabilny rdzeń (I_f 0.09), w osobnych modułach, poza dużym SCC. Zmiana sygnatury `CollectionManager`/`Collection` sięga 44% kodu. |
| storage-profiles | foundations 29, deck-picker 24, reminders 14, review 11, settings 10, integrations 8, sync 6, widgets 5 | settings 14, deck-picker 7, telemetry 7, sync 7, import-export 4, reminders 4 | `utils/Permissions.kt` (16, 7), `StartupGuards.kt` (13, 7), `common/storage/CollectionHelper.kt` (12, 8), `StorageDecision.kt` (4, 4) | `evidence`: jedyna capability biznesowa o krytyczności high (poza engine), od której zależy wszystkie 15 pozostałych; 27/51 plików `:AnkiDroid` w dużym SCC. Zwrotnie zależy od deck-picker (`EmptyCardsDialogFragment`, `DatabaseCheck`, `IntroductionActivity`, `BackupPromptDialog` → `DeckPicker.kt`). |
| review | settings 33, foundations 18, note-types 11, card-browser 11, integrations 9 | settings 33, note-editor 23, storage-profiles 11, scheduling 10, integrations 5 | `Flag.kt` (14, 4 — card-browser używa go 9×), `CardSide.kt` (8, 4), `Gesture.kt` (8, 2), `reviewer/Binding.kt` (8, 2), `MappableBinding.kt` (6, 1) | `inference`: review eksportuje model sterowania (gesty, bindingi, flagi), który współdzielą settings i card-browser — kontrakt leży w funkcji, nie w foundations. |
| deck-picker | storage-profiles 7, foundations 6, card-browser 3, sync 3 (Ca_f 23) | storage-profiles 24, sync 14, scheduling 11, settings 11, telemetry 9, card-browser 7, import-export 7, reminders 6, integrations 5 | `DeckPicker.kt` (15 plików, 7 cap.), `NavigationDrawerActivity.kt` (3, 2), `HomeScreenNavigation.kt` (2, 2) | `evidence`: największy fan-out w repo (Ce_f 177; sam `DeckPicker.kt` 2 692 linie, Ce = 128). Kontraktem jest **cała klasa ekranu**: `Sync.kt` i `DatabaseCheck.kt` to funkcje rozszerzające `DeckPicker` (`fun DeckPicker.handleNewSync`, `fun DeckPicker.handleDatabaseCheck`). |
| card-browser | deck-picker 7, foundations 6, integrations 3, settings 3 | settings 11, review 11, note-editor 7, scheduling 4, deck-picker 3 | `browser/IdsFile.kt` (6 plików, 6 cap.), `CardBrowser.kt` (3, 3), `LastDeckIdRepository.kt` (2, 2) | `evidence`: wydzielony `:feature:browse` (12 plików) jest czysty (zależy tylko od anki-common/common/libanki); reszta (33 pliki w `:AnkiDroid`) w dużym SCC 19/33. |
| note-editor | review 23, card-browser 7 | settings 15, note-types 8, telemetry 7, storage-profiles 5 | `TagsDialog.kt` (5, 3), `TagsDialogFactory.kt`/`TagsDialogListener.kt` (4, 2), `SoundUtils.kt` (4, 1), `servicelayer/NoteService.kt`/`LanguageHintService.kt` (4, 2) | `inference`: review → note-editor 23 to współdzielone usługi notatek/mediów (`NoteService`, `SoundUtils`, `LanguageHintService`, tagi) używane przez reviewer — dziedzina „notatka” rozlana na dwie capabilities. Moduł `:note-editor` ma tylko 3 pliki. |
| note-types | note-editor 8, card-browser 1, deck-picker 1 (Ca_f 4) | review 11, telemetry 10, storage-profiles 3, sync 2 | `CardTemplateNotetype.kt`, `TemplatePreviewerViewModel.kt`, `ChangeNoteTypeDialog.kt` (po 2 pliki) | `evidence`: najbardziej niestabilna (I_f 0.96) — liść funkcjonalny; zmiana tu prawie nie promieniuje statycznie. Zależy od review przez `TemplatePreviewer*` → `CardViewerViewModel`/`CardViewerFragment`. |
| scheduling | deck-picker 11, review 10, card-browser 4 | telemetry 7, settings 5, widgets 2, reminders 2, card-browser 2, review 2 | `ForgetCardsDialog.kt` (4, 2), `SetDueDateDialog.kt` (3, 2), `StudyCompletionUi.kt`, `CustomStudyDialog.kt` (2, 2) | `inference`: logika planowania jest w Rust/libanki (`Scheduler.kt` należy do engine, 31 plików-klientów); capability scheduling to głównie ekrany i dialogi. |
| sync | deck-picker 14, storage-profiles 7, integrations 4, settings 4 | settings 14, storage-profiles 6, deck-picker 3, reminders 3 | `Sync.kt` (5, 3), `worker/SyncWorker.kt` (4, 3), `MeteredSyncPolicy.kt`, `SchemaChanges.kt` (3, 2) | `evidence`: 2-plikowy cykl `Sync.kt ↔ DeckPicker.kt`; 5 plików sync woła `net.ankiweb.rsdroid.Backend` bezpośrednio (Ext. coupling). |
| import-export | foundations 7, deck-picker 7, storage-profiles 4 | telemetry 8, storage-profiles 2 | `Import.kt` (5, 4), `utils/ImportUtils.kt` (5, 4), `ExportDialogFragment.kt` (3, 2) | `evidence`: `AnkiActivity.kt` (bazowa klasa aktywności, foundations) zależy od `Import.kt`, `ExportReadyDialog`, `ExportReadyViewModel`, `ExportSharedReceiver` — każda aktywność „ciągnie” import/eksport. |
| integrations | review 5, deck-picker 5, foundations 2, settings 2 | review 9, storage-profiles 8, sync 4, card-browser 3 | `IntentHandler.kt` (6, 5), `provider/CardContentProvider.kt` (3, 2), `AnkiDroidJsAPI.kt` (2, 1) | `evidence`: wejścia zewnętrzne (provider 1 546 linii, Ce 39, exported; `IntentHandler` 530 linii, Ce 36, exported). Konsumenci `:api`, providera i JS API są **poza repo** → `unknown (external)`. |

Średnia krytyczność (`evidence`): telemetry — `CrashReportService.kt` ma 47 klientów w 15 capabilities przy Ce = 0 (stabilny kontrakt); settings — `settings/Prefs.kt` 47 klientów w 10 cap., `common/preferences/SharedPrefs.kt` 38 w 12; reminders — `NotificationChannel.kt` 9 klientów w 5 cap., 21/23 plików w dużym SCC; widgets — moduł `:widgets` czysty, ale `AnkiDroidApp.kt` sięga do 9 jego plików.

## Cycles

Tylko krawędzie `runtime`. Poziom modułów: **brak cykli** (Gradle). Poziom capabilities: jeden cykl przez wszystkie 16 (graph-metrics) — nieinformacyjny bez wag. Poziom plików: **15 SCC** (rozmiary 254, 15, 13, 3, 3, 2×10).

| SCC | Rozmiar | Skład | Ocena |
| --- | --: | --- | --- |
| #1 `:AnkiDroid` | **254 pliki** (36% z 703 plików `:AnkiDroid`) | review 36, foundations 34, storage-profiles 27, settings 22, reminders 21, note-editor 19, card-browser 19, sync 14, note-types 14, import-export 13, scheduling 13, deck-picker 13, integrations 5, telemetry 3, widgets 1 | `evidence`: realny splot runtime 15 capabilities; patrz niżej |
| #2 `:libanki` | 15 | `Collection`, `Card`, `Note`, `Decks`, `Notetypes`, `Media`, `Tags`, `Storage`, `Scheduler`, `DummyScheduler`, `BackendUndo`, `LaTeX`, `Sound`, `TemplateManager`, `NoteUtil` | `inference`: referencje zwrotne agregatu (`Card`/`Note` trzymają `Collection`) — wewnątrz engine, oczekiwane |
| #3 `:anki-common` | 13 | `Destination.kt` + 12 `*Destination.kt` | mechaniczne: zamknięta (sealed) tabela tras — config-as-code (false-signal 2) |
| pozostałe | 2–3 | review 3, note-editor 3, 10 par 2-plikowych | wewnątrz capabilities |

Szkielet SCC #1 (`evidence`, `scc_probe.py` — stopnie wewnątrz SCC i eksperymenty z usunięciem węzła):

| Węzeł (capability) | in / out w SCC | Największy SCC po usunięciu |
| --- | --: | --: |
| `AnkiDroidApp.kt` (foundations) | 28 / 17 | **166** (13 cap.) |
| `settings/Prefs.kt` (settings) | 60 / 1 | 202 |
| `DeckPicker.kt` (deck-picker) | 21 / 56 | 231 |
| `AnkiActivity.kt` (foundations) | 49 / 15 | 238 |
| `AnkiDroidApp` + `AnkiActivity` | — | 131 |
| + `dialogs/DialogHandler.kt` + `DeckPicker.kt` | — | **46** (7 cap.) |

Po usunięciu tych czterech węzłów zostaje rdzeń 46 plików: review 19, card-browser 13, note-types 4, note-editor 4, integrations 3, deck-picker 2, scheduling 1 (`AbstractFlashcardViewer`, `Reviewer`, `ReviewerFragment`/`ReviewerViewModel`, `CardViewer*`, `Previewer*`, `TemplatePreviewer*`, `CardBrowser*`, `NoteEditorFragment`/`NoteEditorActivity`, `CardTemplateEditor`, `NavigationDrawerActivity`, `HomeScreenNavigation`, `IntentHandler`, `AnkiDroidJsAPI`, `Statistics`).

Najmniejsze realne pętle między capabilities — **28 cykli 2-plikowych** (`evidence`; żaden nie jest artefaktem inline). Najważniejsze:

| Pętla | Capabilities | Uwagi |
| --- | --- | --- |
| `AnkiDroidApp.kt ↔ settings/Prefs.kt` | foundations ↔ settings | `object Prefs : PrefsRepository(AnkiDroidApp.sharedPreferencesProvider, …)` — rejestr preferencji czyta singleton aplikacji; przez to 60 użytkowników `Prefs` wpada do SCC |
| `Reviewer.kt ↔ AnkiDroidJsAPI.kt`, `AbstractFlashcardViewer.kt ↔ AnkiDroidJsAPI.kt` | review ↔ integrations | JS API sprawdza `activity is Reviewer` |
| `DeckPicker.kt ↔ Sync.kt`, `↔ dialogs/SyncErrorDialog.kt` | deck-picker ↔ sync | synchronizacja zaimplementowana jako rozszerzenia `DeckPicker` |
| `DeckPicker.kt ↔ DatabaseCheck.kt`, `↔ IntroductionActivity.kt`, `↔ BackupPromptDialog.kt`, `↔ DatabaseErrorDialog.kt`, `↔ EmptyCardsDialogFragment.kt` | deck-picker ↔ storage-profiles | 5 pętli |
| `DeckPicker.kt ↔ Import.kt`, `AnkiActivity.kt ↔ Import.kt`, `AnkiActivity.kt ↔ ExportReadyDialog.kt`, `DialogHandler.kt ↔ ImportUtils.kt`, `ImportResolution.kt ↔ ImportUtils.kt` | deck-picker/foundations ↔ import-export | |
| `AnkiActivity.kt ↔ DeckPicker.kt`, `AnkiActivity.kt ↔ DatabaseErrorDialog.kt` | foundations ↔ deck-picker/storage-profiles | klasa bazowa wszystkich aktywności zna ekran główny |
| `AnkiDroidApp.kt ↔ CardBrowser.kt`, `AnkiDroidApp.kt ↔ AcraCrashReporter.kt`, `↔ PreviousAnrReporter.kt` | foundations ↔ card-browser/telemetry | |
| `HomeScreenNavigation.kt ↔ browser/CardBrowserFragment.kt`, `↔ pages/Statistics.kt` | deck-picker ↔ card-browser/scheduling | nawigacja dolna ↔ ekrany docelowe |
| `IntentHandler.kt ↔ dialogs/DialogHandler.kt`, `DialogHandler.kt ↔ DeckPicker.kt` | integrations/deck-picker ↔ foundations | |
| `pages/DeckOptions.kt ↔ pages/PostRequestHandler.kt` | scheduling ↔ foundations | |
| `deckpicker/BackgroundImage.kt ↔ preferences/AppearanceSettingsFragment.kt` | deck-picker ↔ settings | |

Inne krótkie pętle (BFS w SCC): `CardTemplateEditor → AnkiActivity → DeckPicker → NavigationDrawerActivity → NoteEditorFragment → CardTemplateEditor` (note-types → foundations → deck-picker → note-editor → note-types); `CardContentProvider → AnkiDroidApp → AnkiDroidNavigator → PreferencesDestination → AdvancedSettingsFragment → CardContentProvider`. Settings ↔ review: 33 krawędzie w każdą stronę (sterowanie: `ViewerAction`, `ControlsSettingsFragment`, `PreferenceUpgradeService` → `Binding`/`MappableBinding`/`ReviewerBinding`/`CardSide`; review → `Prefs`, `ViewerAction`, `DayTheme`). Cykle 2-plikowe wewnątrz capabilities: foundations 19, engine 18, review 12, note-editor 9, card-browser 8, deck-picker 7, pozostałe ≤ 4.

## Broken boundaries

Zamierzone warstwy (`inference` z kierunku większościowego krawędzi i granic modułów):
L0 `foundations` w modułach `:common`, `:common:android`, `:compat`, `:vbpd` + `engine` (`:libanki`, `CollectionManager`) → L1 usługi przekrojowe: `telemetry`, `settings` (`Prefs`), `storage-profiles` → L2 funkcje: review, scheduling, card-browser, note-editor, note-types, sync, import-export, reminders, widgets → L3 wejścia: `deck-picker` (launcher), `integrations` (intencje, provider, JS API) oraz **korzeń kompozycji** `AnkiDroidApp`/`AnkiActivity` (przypisane przez `capabilities.tsv` do foundations, ale zachowujące się jak L3).

| Naruszenie (krawędź pod prąd) | Liczba krawędzi (kierunek większościowy) | Główne pliki | Ocena |
| --- | --: | --- | --- |
| foundations → funkcje L2/L3 | review 18 (vs 276), widgets 10 (vs 58), import-export 7 (vs 92), deck-picker 6 (vs 147), card-browser 6 (vs 184), reminders 5, scheduling 2, note-editor 2, sync 2, integrations 2 | `AnkiDroidApp.kt` → 23 pliki funkcji (widgets 9, reminders 5, card-browser 4, …); `AnkiActivity.kt` → `DeckPicker`, `Import`, `ExportReady*`, `ExportSharedReceiver`, `NotificationChannel`; `DialogHandler.kt` → `DeckPicker`, `IntentHandler`, `SyncErrorDialog`, `ImportUtils`; `com/ichi2/ui/*Picker*`, `AxisSelector`, `OnGestureListener` → `Gesture`/`Binding`/`Axis` (review) | `evidence` krawędzi; `inference`: `AnkiDroidApp` to korzeń kompozycji (L3) — jego fan-out jest oczekiwany, ale razem z `Prefs` tworzy pętlę. `AnkiActivity` (klasa bazowa) znająca konkretne ekrany to realne złamanie warstw. `ui/*Picker*` to UI ustawień sterowania, przypisany do foundations fallbackiem |
| engine → L1 | storage-profiles 5 (vs 32), telemetry 2, settings 1 | `CollectionManager.kt` → `CollectionHelper`, `StorageDecision`, `CollectionLockedException`, `StorageNotConfiguredException`, `SystemStorageException`, `SharedPrefs`; `ChangeManager.kt`, `BackendDBUtils.kt` → `CrashReportService` | `evidence`; `inference`: wszystkie w `:anki-common`/`:AnkiDroid`, nie w `:libanki` — rdzeń libanki jest czysty, warstwa `CollectionManager` zna konfigurację pamięci Androida |
| Obejście fasady libanki | 23 pliki poza engine używają `net.ankiweb.rsdroid.Backend` | sync 5 (`Sync.kt`, `SyncWorker`, `SyncMediaWorker`, `LoginViewModel`, `SyncAuth`), foundations 6 (`CoroutineHelpers.kt`, `PostRequestHandler.kt`, `LanguageUtil.kt`, …), card-browser 3 (`CardBrowserViewModel`, `ColumnWithSample`, `GradeNowDialog`), import-export 2, po 1: deck-picker, scheduling, note-types (`CardTemplateEditor`), note-editor, integrations (`CardContentProvider`), settings, storage-profiles | `evidence` (jdeps); `inference`: kontrakt engine jest „dziurawy” — zmiana API backendu (artefakt `anki-backend-android`) trafia bezpośrednio do 12 capabilities, nie tylko do libanki |
| Funkcje → ekran główny | storage-profiles → deck-picker 7 (vs 24), scheduling 1, import-export 1, reminders 1, integrations 1, settings 2 | `DatabaseCheck.kt`, `EmptyCardsDialogFragment`, `IntroductionActivity`, `BackupPromptDialog` → `DeckPicker.kt`; `Sync.kt` jako rozszerzenia `DeckPicker` | `evidence`; logika sync/database-check/backup przywiązana do jednej aktywności |
| Współdzielony model w funkcji | card-browser → review 11 (vs 1), settings → review 33 | `Flag.kt` (review) używany 9× przez card-browser; `Binding`/`Gesture`/`CardSide` przez settings | `inference`: kontrakty (flagi, bindingi) mieszkają w review zamiast w L0/L1 |
| Funkcja → funkcja | review → note-editor 23 (vs 1), note-types → review 11 (vs 0), integrations → review 9 (vs 5) | `AbstractFlashcardViewer`/`Reviewer` → `NoteService`, `SoundUtils`, `LanguageHintService`, `TagsDialog*`; `TemplatePreviewer*` → `CardViewerViewModel`; `AnkiDroidJsAPI` → `Reviewer`, `ViewerCommand` | `inference`: dopuszczalne kierunkowo, ale razem z SCC zwiększa zasięg zmian |

Granice wymuszone poprawnie (`evidence`): `:feature:browse`, `:widgets`, `:note-editor`, `:libanki`, `:common*`, `:compat`, `:vbpd` nie mogą zależeć od `:AnkiDroid` (Gradle) i żaden nie jest w cyklu z aplikacją. Po modularyzacji z okna historii (scan contract) card-browser ma 12 plików w `:feature:browse`, a widgets 21 w `:widgets` — te części są poza cyklami; pliki tych capabilities, które zostały w `:AnkiDroid`, są w SCC #1 (card-browser 19/33, widgets 1/1).

## Test risks

Testy przypisane tymi samymi wzorcami `capabilities.tsv`; rodzaj testu z klasy bazowej (`RobolectricTest`, `*ScreenshotTest`, `@RunWith(AndroidJUnit4)` → Robolectric; `JvmTest`/`InMemoryAnkiTest`/`OnDiskJvmTest` → JVM + prawdziwa kolekcja przez backend testowy; reszta → plain). Kolumny „użytkownicy” = pliki produkcyjne z krawędzią runtime do danego globalnego stanu.

| Capability | Pliki prod. | Pliki testów | Robolectric | JVM+kolekcja | plain | `CollectionManager` | `AnkiDroidApp` / `Prefs` | W SCC #1 | Wniosek |
| --- | --: | --: | --: | --: | --: | --: | --: | --: | --- |
| review | 103 | 87 | 54 (62%) | 8 | 25 | 21 | 1 / 8 | 36 | integracja (Robolectric + WebView + JS); `AbstractFlashcardViewer` w SCC — izolacja wymaga ciężkiego mockowania |
| note-editor | 81 | 72 | 45 (62%) | 8 | 19 | 16 | 0 / 1 | 19 | integracja; media/ContentResolver (8 plików) |
| storage-profiles | 64 | 66 | 56 (85%) | 3 | 7 | 12 | 2 / 2 | 27 | prawie wyłącznie Robolectric: system plików, uprawnienia, refleksja (3 pliki) |
| card-browser | 47 | 59 | 35 (59%) | 14 | 10 | 17 | 4 / 7 | 19 | najlepszy podział: `:feature:browse` + `JvmCardBrowserViewModelTestBase` (5) daje testy JVM |
| deck-picker | 24 | 44 | 39 (89%) | 4 | 1 | 11 | 4 / 4 | 13 | integracja/e2e: `DeckPicker` Ce 128, ciągnie sync, storage, import |
| engine | 68 | 39 | 2 (5%) | 24 | 13 | 4 | 0 / 0 | 0 | testowalny w izolacji na JVM (backend testowy); poza SCC |
| settings | 68 | 34 | 22 (65%) | 2 | 10 | 16 | 3 / **14** | 22 | `Prefs` = singleton nad `AnkiDroidApp` → globalny stan w testach |
| note-types | 23 | 29 | 26 (90%) | 2 | 1 | 12 | 0 / 0 | 14 | integracja (edytor szablonów + previewer z review) |
| sync | 22 | 21 | 19 (90%) | 1 | 1 | 11 | 1 / 8 | 14 | integracja; WorkManager (6 plików), sieć i backend `Backend` bezpośrednio → realny sync tylko e2e/ręcznie |
| scheduling | 27 | 19 | 12 (63%) | 5 | 2 | **19** | 0 / 2 | 13 | 19/27 plików sięga do `CollectionManager` — testy wymagają kolekcji |
| integrations | 26 | 20 | 14 (70%) | 0 | 6 | 3 | 2 / 1 | 5 | provider i JS API testowane w aplikacji; konsumenci zewnętrzni nietestowalni w repo |
| import-export | 20 | 17 | 14 (82%) | 0 | 3 | 10 | 2 / 0 | 13 | integracja (pliki, WebView `CsvImporter`) |
| reminders | 23 | 17 | 14 (82%) | 1 | 2 | 7 | 0 / 7 | 21 | Robolectric (AlarmManager 4 pliki, receivers); 21/23 w SCC |
| widgets | 22 | 19 | 16 (84%) | 1 | 2 | 5 | 0 / 0 | 1 | moduł czysty, ale AppWidget/Alarm wymagają Robolectric |
| telemetry | 31 | 20 | 8 (40%) | 1 | 11 | 1 | 2 / 0 | 3 | łatwy w izolacji (plain JVM) |
| foundations | 341 | 237 | 106 (45%) | 11 | 120 | 15 | 7 / 7 | 34 | moduły `:common*` testowalne na JVM; `AnkiActivity`/`AnkiDroidApp` nie |

`evidence`: wszystkich klas testowych dziedziczących po `RobolectricTest` jest 271, `JvmTest` 61, `ScreenshotTest` 54, `InMemoryAnkiTest` 23.

## Centres and thin entry points

Centra (`evidence`, pliki z największą liczbą zależnych plików):

| Plik | Capability | Zależnych (spoza cap. / innych cap.) | Ce | Odczyt |
| --- | --- | --: | --: | --- |
| `anki-common/…/CollectionManager.kt` | engine | 180 (176 / 15) | 19 | nośny kontrakt: dostęp do kolekcji (globalny `object`) |
| `libanki/…/Collection.kt` | engine | 155 (134 / 15) | 22 | nośny kontrakt modelu danych |
| `anki-common/…/CoroutineHelpers.kt` | foundations | 93 (84 / 14) | 21 | wspólny mechanizm uruchamiania zadań; zna `Backend` |
| `common/android/…/AlertDialogFacade.kt` | foundations | 81 (69 / 12) | 7 | kontrakt UI |
| `common/android/…/snackbar/Snackbars.kt` | foundations | 72 (60 / 14) | 5 | kontrakt UI |
| `AnkiDroid/…/settings/Prefs.kt` | settings | 61 (47 / 10) | 15 | rejestr preferencji (fan-in z założenia, false-signal 2), ale z pętlą do `AnkiDroidApp` |
| `common/android/…/DialogOutline.kt` | foundations | 56 (50 / 11) | 0 | 49 z tych krawędzi to artefakt inline |
| `libanki/…/Decks.kt` | engine | 55 (50 / 12) | 11 | kontrakt |
| `compat/…/CompatHelper.kt` | foundations | 55 (40 / 11) | 11 | kontrakt wersji API Androida |
| `vbpd/…/ViewBindingProperty.kt` | foundations | 53 (47 / 12) | 0 | biblioteka view binding (moduł `:vbpd`) |
| `AnkiDroid/…/AnkiActivity.kt` | foundations | 52 (40 / 11) | **40** | **niestabilny hub**: wysoki Ca i Ce — klasa bazowa zna funkcje |
| `common/android/…/crashreporting/CrashReportService.kt` | telemetry | 51 (47 / 15) | 0 | stabilny kontrakt |
| `AnkiDroid/…/AnkiDroidApp.kt` | foundations | 28 (21 / 9) | **72** | korzeń kompozycji + singleton (najsilniejszy łącznik SCC) |

Stabilne kontrakty z Ce = 0 (`evidence`): `CrashReportService`, `DialogOutline`, `ViewBindingProperty`, `Toast.kt`, `common/time/Time.kt` (43 zależne, 14 cap.), `SharedPrefs.kt` (42, 12), `FixedTextView`, `ApplicationContextInitializer`, `Dp.kt`.

Punkty wejścia (`evidence`, 46 komponentów w manifestach produkcyjnych, 13 exported; `manifest-components.tsv`):

| Typ | Pliki (linie, Ce, Ca) | Ocena |
| --- | --- | --- |
| Cienkie (delegują) | `CardViewerActivity` (29, Ce 1), `ManageSpaceActivity` (19, Ce 2, exported, Ca 0), `AccountActivity` (46, Ce 4), `IntentHandler2` (43, Ce 6, exported alias), `ConfigAwareSingleFragmentActivity` (34, Ce 1), `AllPermissionsExplanationActivity` (52, Ce 2, exported, Ca 0), `CopyToClipboardReceiver` (53), `ExportSharedReceiver` (46), `SdCardReceiver` (45, exported, Ca 0), `AddNoteWidget` (46, exported) | `evidence`: rdzeń jest gdzie indziej |
| Host fragmentów | `SingleFragmentActivity` (145 linii, Ca 20) — tworzy fragment z nazwy klasy w extra `EXTRA_FRAGMENT_NAME` (`FragmentFactoryUtils.instantiate`), 11 plików woła `SingleFragmentActivity.getIntent` | `evidence`; nowy ekran nauki `ReviewerFragment` jest hostowany tak, nie jako własna aktywność |
| Ciężkie (rdzeń w wejściu) | `DeckPicker` (2 692 linie, Ce 128, launcher), `Reviewer` (2 237, Ce 87, exported), `CardTemplateEditor` (1 851, Ce 64), `CardContentProvider` (1 546, Ce 39, exported), `CardBrowser` (755, Ce 54, exported alias), `InstantNoteEditorActivity` (672, Ce 34, exported), `IntentHandler` (530, Ce 36, exported) | `inference`: logika funkcji siedzi w klasach wejścia — kandydaci do wydzielenia, nie „cienkie” fasady |

Pliki bez żadnego zależnego statycznie (Ca = 0): 55 (foundations 27 — głównie adnotacje `NeedsTest`/`KotlinCleanup`/`DuplicatedCode`, podglądy Compose, compat; settings 6; engine 5; integrations 4 — m.in. `api/AddContentApi.kt` dla aplikacji zewnętrznych; storage-profiles 3 — komponenty manifestu; telemetry 3; note-editor 3; po 1: card-browser, reminders, scheduling, sync). Lista w `.work/ca0-files.txt`; osiągalność w runtime = `unknown` (manifest, refleksja, konsument zewnętrzny albo martwy kod — graf tego nie rozstrzyga).

## Mechanical signals

| Sygnał | Liczba | Dlaczego mechaniczny |
| --- | --: | --- |
| Krawędzie `type` (adnotacje) | 8 | tylko `@Preview` Compose → `compose/ui/preview/ThemePreviews.kt`/`DialogPreviews.kt` (false-signal 9); brak cykli typów |
| Krawędzie bajtkodu wyłącznie z funkcji inline | 114 z 3 271 między cap. (3,5%) | 112 do foundations (`DialogOutline` 49, vbpd 48, `Compat*` 14); zawyżają Ca foundations, nie tworzą cykli |
| Fan-in do ujść foundations/engine | foundations Ca_f 378, engine Ca_f 236 | zależność od warstwy bazowej z założenia; ryzyko tylko przez niestabilne huby (`AnkiActivity`, `AnkiDroidApp`) |
| Config-as-code | SCC #3: 13 plików `Destination`; `Prefs` 61 zależnych; XML → kod 342 referencje w 121 plikach `res` (204 layout/custom view, 138 w `res/xml` — fragmenty/klasy preferencji), 177 między capabilities, głównie do foundations (171) i settings (135) | rejestry i deklaracje, łamanie wychwytuje build/lint (false-signal 2) |
| Generowane | 203 klasy ViewBinding (104 pliki produkcyjne je używają), klasy `R` (192 pliki), 4 `BuildConfig`, 5 AIDL | wyłączone z grafu; sprzężenie z layoutami jest w XML |
| Build | `:AnkiDroid → :lint-rules` (`lintChecks`), `:AnkiDroid → :baselineprofile` (`baselineProfile`), 6 modułów z `testFixtures` (AnkiDroid, anki-common, common, common:android, compat, libanki); TS `tools/localization`: 8 krawędzi `build`, w tym cykl `constants.ts ↔ update.ts` | narzędzia budowania/wydania (false-signal 1) |
| Gęstość grafu capabilities | 153/240 par, 1 cykl przez 16 węzłów | artefakt binarnego „jest/nie ma krawędzi”; o strukturze mówią wagi |

## Unknowns

Sprzężenia runtime, których statyczny graf nie widzi (`unknown`, liczniki z `git grep`/jdeps tylko wskazują skalę):
- **Manifest i system Androida**: 46 komponentów produkcyjnych (13 exported); intencje, aliasy, `intent-filter` — wywołujący spoza aplikacji. BroadcastReceivers: 12 plików z `BroadcastReceiver`, `registerReceiver` w 13 plikach, `sendBroadcast` w 4; `AlarmManager` w 7 (reminders 4, widgets 2).
- **WorkManager**: 10 plików (`androidx.work`), sync 6 — workerzy uruchamiani przez system po nazwie klasy.
- **Most JS ↔ Kotlin**: `js-api.js` deklaruje 67 nazw metod, `AnkiDroidJsAPI.kt` ma 68 gałęzi stringowych; dodatkowa gałąź to `init`, wołana bezpośrednio z konstruktora w `js-api.js`, więc nazwy się zgadzają (poprawione ręcznie po przeglądzie; pierwszy przebieg policzył 59/60) — kontrakt tylko przez stringi; `ankidroid-reviewer.js` → `fetch("ankidroid/…")` → `ReviewerViewModel` (5 gałęzi); `post-request-bridge.js` ↔ `PostRequestBridge.kt` (`postMessage`); `evaluateJavascript` w 14 plikach, `@JavascriptInterface` w 4. Szablony kart użytkowników (zewnętrzne) wołają JS API → `unknown (external)`.
- **Backend Rust** (`net.ankiweb.rsdroid`, artefakt `io.github.david-allison:anki-backend-android`): 156 plików referuje API `rsdroid` (114 przez `Translations`), 158 plików używa wiadomości protobuf `anki.*`; zachowanie (planowanie, sync, import) jest poza repo.
- **Stringowe/zdarzeniowe**: `setFragmentResult` w 30 plikach, `setFragmentResultListener` w 29 (klucze stringowe); subskrypcje `ChangeManager`/`OpChangesNotifier` w 12 plikach (szyna zdarzeń — nadawca nie zna odbiorców).
- **Refleksja**: `java.lang.reflect` w 8 plikach (foundations 4, storage-profiles 3, engine 1); fragmenty z nazwy klasy w `SingleFragmentActivity`; `kotlin.jvm.internal.Reflection` (118 referencji) to tylko `::class`, nie refleksja.
- **Stałe wklejane**: `const val` (np. kontrakt `FlashCardsContract` w `:api`, klucze preferencji) nie zostawiają krawędzi — `:AnkiDroid → :api` ma tylko 2 krawędzie plikowe.
- **Konsumenci zewnętrzni** (false-signal 10): biblioteka `:api` (publikowana), exported `CardContentProvider`, intencje `IntentHandler`/`IntentHandler2`, JS API dla szablonów → `unknown (external)`; nie łączyć z modułami w repo.
- **Bez grafu**: `lint-rules`, `buildSrc`, `baselineprofile` (brak klas — tylko krawędzie modułów), skrypty shell/Python i workflowy `.github`; JS card viewera tylko poziom 4 (`confidence: low`).
- **Atrybucja**: foundations to 341/990 plików (34%), w tym `AnkiDroidApp`/`AnkiActivity`/`DialogHandler`, które strukturalnie są warstwą wejścia; część krawędzi „foundations → review” pochodzi z `com/ichi2/ui/*Picker*` (UI ustawień sterowania). Wnioski o warstwach dla foundations są więc `inference`.
- **Narzędzia warte instalacji** (nie instalowano): Konsist lub ArchUnit — reguły warstw wewnątrz `:AnkiDroid` (np. „`AnkiActivity` nie zależy od ekranów”, „tylko engine używa `net.ankiweb.rsdroid.Backend`”); `modules-graph-assert` / `gradle-dependency-graph-generator` — utrwalenie acykliczności modułów w CI; dla JS (6 plików bez importów) narzędzie grafowe nic nie da.

Polecenia uruchomione w tej sesji (surowe wyniki w `context/map/.work/`):
- `grep project(…)` w `settings.gradle.kts` i każdym `build.gradle.kts`; `BackendDependencies.kt` (backend Rust)
- `find … -name '*.class'` + `stat` (świeżość klas) vs `git log -3`; `git show --name-only 61a970d4b0`
- `python3 -I .work/jvm_edges.py` (parser `.class` + `jdeps -verbose:class -filter:none` → `edges-kotlin-java.csv`, `jvm-classes.tsv`, `jdeps-raw.txt`)
- `python3 -I .work/attribute.py cap -` (pliki produkcyjne i testowe → capabilities)
- `node graph-metrics.mjs edges-kotlin-java.csv --modules capabilities.tsv --kind runtime|type [--emit mermaid]`; to samo dla `edges-js.csv`
- `python3 -I .work/cap_analysis.py`, `.work/scc_probe.py`, `.work/inline_check.py [all]` (`javap -c -l -p`), `.work/manifest_probe.py`, `.work/ext_probe.py`
- `git grep` na: assety JS i endpointy, `@JavascriptInterface`, klasy bazowe testów, `setFragmentResult`, `registerReceiver`, `sendBroadcast`, `enqueue`, `evaluateJavascript`, `ChangeManager`, refleksję, odwołania do klas w `res/**/*.xml`, `FlashCardsContract`
