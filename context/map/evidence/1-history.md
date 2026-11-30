# Evidence: history

- **Okno:** `--since='12 months ago'`..HEAD po dacie commita (committer date): efektywnie 2025-11-29 .. 2026-11-27 (ostatni liczony commit `694a1ffaef`; HEAD `61a970d4b0` to commit kursu, wyłączony).
- **Kubełki:** kwartały `commit_date` (kolumna `bucket`). 2025Q4 obejmuje ~1,08 mies. (33 dni), 2026Q4 ~1,9 mies. (58 dni), więc trend liczę na miesiąc i jako udział w kubełku.
- **Commity:** 3743 w oknie, **3498 liczonych** (3494 z co najmniej jednym plikiem bez szumu), **12 115** zmian plików bez szumu.
- **Wyłączone (z kontraktu):** 185 botów (Crowdin 145, dependabot 40), 43 podbicia wersji, 1 commit kursu i 16 masowych (SPDX, KDoc, copyright, przenosiny pakietów, `16b54ff6f2`).
- **Zachowany, ale traktowany jako spillover:** `ac2fd53b4c` (218 plików), reguła 12.
- **Atrybucja:** wyłącznie kolumna `capability` z `.work/commit-files.tsv` (`attribute.py`). Zmiany nazw zwijam łańcuchem `R` z `git-log.txt` tylko na potrzeby list plików, a capability się przy tym nie zmienia.
- Surowe wyniki są w `context/map/.work/history/`.

## Activity per capability

`evidence`. Commit liczony raz dla każdej capability, której dotyka, więc udziały commitów sumują się do ponad 100%.

| capability | zmiany | % zmian | commity | % commitów | commity z trailerem agenta |
| --- | ---: | ---: | ---: | ---: | ---: |
| foundations (kubeł) | 2996 | 24,7% | 1285 | 36,8% | 1 |
| review | 1110 | 9,2% | 498 | 14,3% | 1 |
| platform (kubeł) | 1106 | 9,1% | 508 | 14,5% | 2 |
| card-browser | 1077 | 8,9% | 447 | 12,8% | 0 |
| note-editor | 860 | 7,1% | 410 | 11,7% | 0 |
| deck-picker | 725 | 6,0% | 398 | 11,4% | 1 |
| settings | 653 | 5,4% | 330 | 9,4% | 0 |
| storage-profiles | 635 | 5,2% | 287 | 8,2% | 1 |
| note-types | 462 | 3,8% | 227 | 6,5% | 0 |
| scheduling | 453 | 3,7% | 259 | 7,4% | 1 |
| reminders | 412 | 3,4% | 203 | 5,8% | 0 |
| engine | 347 | 2,9% | 159 | 4,6% | 0 |
| import-export | 316 | 2,6% | 177 | 5,1% | 0 |
| widgets | 294 | 2,4% | 131 | 3,7% | 0 |
| sync | 225 | 1,9% | 117 | 3,3% | 0 |
| integrations | 216 | 1,8% | 131 | 3,7% | 1 |
| telemetry | 172 | 1,4% | 91 | 2,6% | 0 |
| docs (kubeł) | 56 | 0,5% | 49 | 1,4% | 0 |
| **unmapped** | **0** | **0,0%** | 0 | 0,0% | – |

- **Udział agentów:** 0 commitów autorstwa agenta. Tylko **2 z 3494 (0,06%)** ludzkich commitów ma trailer `Co-authored-by: Cursor` (`b4a63d6996` build(lint), `c9e21898d7` test Robolectric). Obu nie wykluczono, bo to aktywność ludzi. Ta liczba dotyczy tylko `Co-authored-by`. Trailer `Assisted-by`, którego wymaga `AI_POLICY.md`, ma 59% liczonych commitów, a w 2026Q4 91% (`4-people.md:142-143`). Kolumna „commity z trailerem agenta” w tabeli wyżej też liczy tylko `Co-authored-by`.
- **Kubły catch-all:** foundations, platform i docs to razem 34,3% zmian.
- **Rdzeń produktu:** review, card-browser, note-editor i deck-picker dają razem 31,2% zmian i są najaktywniejszymi capability biznesowymi.

## Top files in top capabilities

`evidence`. Ścieżki pokazuję po zwinięciu zmian nazw (obecna nazwa). Kolumna „fix” to liczba commitów z heurystyką fix, które dotknęły pliku. Liczba zmian równa się liczbie commitów, bo plik występuje raz na commit.

| capability | plik (obecna ścieżka) | zmiany | fix |
| --- | --- | ---: | ---: |
| deck-picker | `AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt` | 178 | 64 |
| deck-picker | `AnkiDroid/src/test/java/com/ichi2/anki/DeckPickerTest.kt` | 72 | 33 |
| deck-picker | `…/anki/deckpicker/DeckPickerViewModel.kt` | 47 | 15 |
| deck-picker | `…/anki/DeckPickerFloatingActionMenu.kt` | 28 | 10 |
| card-browser | `…/anki/browser/CardBrowserFragment.kt` | 141 | 47 |
| card-browser | `…/anki/CardBrowser.kt` | 104 | 28 |
| card-browser | `…/anki/browser/CardBrowserViewModel.kt` | 88 | 31 |
| card-browser | `…/test/…/browser/CardBrowserViewModelTest.kt` | 72 | 27 |
| card-browser | `…/anki/browser/search/StandardSearchFragment.kt` | 30 | 6 |
| note-editor | `…/anki/NoteEditorFragment.kt` | 127 | 45 |
| note-editor | `…/anki/dialogs/tags/TagsDialog.kt` | 39 | 16 |
| note-editor | `…/anki/tags/ManageTagsViewModel.kt` (+ test 34) | 31 | 17 |
| note-editor | `…/anki/noteeditor/NoteEditorDestination.kt` (dawniej `NoteEditorLauncher.kt`) | 23 | 5 |
| review | `…/anki/ui/windows/reviewer/ReviewerFragment.kt` | 63 | 24 |
| review | `…/anki/Reviewer.kt` | 51 | 18 |
| review | `…/anki/AbstractFlashcardViewer.kt` | 48 | 12 |
| review | `…/anki/ui/windows/reviewer/ReviewerViewModel.kt` | 44 | 10 |
| review | `…/anki/previewer/CardViewerFragment.kt` | 29 | 15 |
| review | `…/reviewer/whiteboard/WhiteboardFragment.kt` | 25 | 11 |
| settings | `…/anki/settings/Prefs.kt` | 52 | 5 |
| settings | `common/android/src/main/res/values/10-preferences.xml` | 42 | 11 |
| settings | `AnkiDroid/src/main/res/values/preferences.xml` | 23 | 2 |
| storage-profiles | `…/anki/multiprofile/ProfileManager.kt` (+ test 25) | 30 | 11 |
| storage-profiles | `…/anki/InitialActivity.kt` | 29 | 3 |
| storage-profiles | `AnkiDroid/src/main/java/com/ichi2/utils/Permissions.kt` | 26 | 5 |
| storage-profiles | `…/anki/dialogs/DatabaseErrorDialog.kt` | 23 | 7 |
| scheduling | `…/anki/dialogs/customstudy/CustomStudyDialog.kt` | 53 | 19 |
| scheduling | `…/anki/StudyOptionsFragment.kt` | 34 | 12 |
| scheduling | `…/anki/scheduling/SetDueDateDialog.kt` | 26 | 7 |
| note-types | `…/anki/CardTemplateEditor.kt` | 64 | 16 |
| note-types | `…/anki/dialogs/ChangeNoteTypeDialog.kt` | 26 | 12 |
| reminders | `…/anki/reviewreminders/ScheduleRemindersFragment.kt` | 39 | 11 |
| reminders | `…/anki/services/NotificationService.kt` | 33 | 12 |
| reminders | `…/reviewreminders/ReminderTroubleshootingFragment.kt` | 29 | 4 |
| import-export | `AnkiDroid/src/main/java/com/ichi2/utils/ImportUtils.kt` | 39 | 13 |
| import-export | `…/anki/shareddeck/SharedDecksDownloadFragment.kt` | 34 | 13 |
| engine | `anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt` | 24 | 4 |
| engine | `libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt` | 24 | 4 |
| widgets | `widgets/src/main/java/com/ichi2/widget/deckpicker/DeckPickerWidget.kt` | 25 | 8 |
| widgets | `widgets/…/cardanalysis/CardAnalysisWidget.kt` | 24 | 8 |
| sync | `…/anki/Sync.kt` | 25 | 10 |
| sync | `…/anki/worker/SyncWorker.kt` / `SyncMediaWorker.kt` | 16 / 16 | 7 / 4 |
| integrations | `…/anki/IntentHandler.kt` | 39 | 8 |
| integrations | `…/anki/provider/CardContentProvider.kt` | 26 | 10 |
| telemetry | `…/anki/analytics/AnkiDroidUsageAnalytics.kt` | 16 | 5 |
| telemetry | `…/anki/AcraCrashReporter.kt` (dawniej `CrashReportService.kt`) | 14 | 5 |
| foundations | `…/anki/AnkiDroidApp.kt` | 97 | 21 |
| foundations | `anki-common/src/main/kotlin/com/ichi2/anki/CoroutineHelpers.kt` | 54 | 21 |
| foundations | `…/anki/AnkiActivity.kt` | 52 | 13 |
| foundations | `common/android/src/main/res/values/theme_ankidroid.xml` | 52 | 12 |
| foundations | `common/android/src/main/res/values/02-strings.xml` | 45 | 10 |
| platform | `AnkiDroid/build.gradle.kts` (+ dawny `build.gradle`) | 93 | 10 |
| platform | `gradle/libs.versions.toml` | 46 | 2 |
| platform | `.github/workflows/tests_emulator.yml` | 42 | 9 |

`…/anki/` = `AnkiDroid/src/main/java/com/ichi2/anki/`.

- `inference`: w deck-picker, card-browser i note-editor zmiany skupiają się w jednym dużym pliku-ekranie: `DeckPicker.kt` (25% zmian capability), `CardBrowserFragment.kt` + `CardBrowser.kt` (23%) i `NoteEditorFragment.kt` (15%).
- `inference`: review rozkłada się na stary `Reviewer`/`AbstractFlashcardViewer` i nowy `ReviewerFragment`/`ReviewerViewModel`. Oba ekrany nauki zmieniają się równolegle.

## Trend

`evidence`: commity na miesiąc i udział w commitach kubełka.

**Reguła etykiet:**
- **seasonal** (sprawdzane najpierw): szczyt udziału w pełnym kwartale 2026Q1–Q3, co najmniej 1,7× mediany pozostałych, a ostatni kubełek ≤ 0,7× szczytu.
- **rising**: średni udział (2026Q3, 2026Q4) ≥ 1,3× średniej (2025Q4, 2026Q1).
- **fading**: ten sam stosunek ≤ 0,7.
- **constant**: w pozostałych przypadkach.

Etykiety opierają się na **udziale**, nie na liczbach bezwzględnych. Całe repo przyspiesza z 143–276 do **718 commitów/mies.** w 2026Q4 (reguła 4: wspólna przyczyna). Fala Q4 to w głównej mierze praca jednego maintainera (David Allison: 537 z 809 commitów w 2026-10). Szczegóły należą do agenta people.

| capability | 25Q4 | 26Q1 | 26Q2 | 26Q3 | 26Q4 | etykieta | kampania (z tematów commitów) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *wszystkie* | 185/mies. | 143 | 222 | 276 | 718 | – | – |
| foundations | 49 · 26% | 43 · 30% | 92 · 41% | 95 · 35% | 285 · 40% | rising | Q2: modularizacja (`refactor()` 76, przenosiny do `:common`/`:anki-common`). Q4: motywy i Compose (`refactor(theme)` 45, `fix(compose)` 24, `fix(theme)` 16, porządki w WebView). |
| platform | 18 · 10% | 11 · 8% | 44 · 20% | 34 · 12% | 116 · 16% | rising | Q2: `build`/`build(ci)` i lint dla nowych modułów. Q4: `fix(ci)` 19, `ci(emulator)` 11, coverage/JaCoCo, CI uruchamiane per moduł. |
| review | 52 · 28% | 29 · 20% | 30 · 14% | 39 · 14% | 77 · 11% | fading (udział; liczby bezwzględne rosną) | 2025-12: nowy study-screen (`fix/feat(study-screen)`). Q3: `fix(reviewer)` 20, `test(reviewer)` 10. |
| card-browser | 14 · 8% | 31 · 22% | 42 · 19% | 23 · 8% | 75 · 10% | seasonal | Q1–Q2: `refactor/feat(card-browser)` (wydzielenie fragmentu, stringi backendu, 2026-03: 59 commitów). Q4: `fix(browser)` 46 (nowe wyszukiwanie / zakładka Browse, przenosiny do `:feature:browse`). |
| note-editor | 40 · 21% | 16 · 11% | 22 · 10% | 31 · 11% | 85 · 12% | constant | 2025-12: image occlusion i seria revertów. Q4: tagi (`fix(tags)` 22, `feat(tags)` 8, `refactor(tags)` 8). |
| deck-picker | 15 · 8% | 14 · 10% | 29 · 13% | 29 · 11% | 86 · 12% | constant | Q2: `arch(navigation)`, refaktory. Q4: `fix(deck-picker)` 28. |
| settings | 24 · 13% | 16 · 11% | 26 · 12% | 26 · 9% | 53 · 7% | fading | Q4: `refactor(theme)`/`refactor(prefs)`. |
| storage-profiles | 10 · 6% | 8 · 5% | 21 · 9% | 29 · 11% | 55 · 8% | rising | Q3: `refactor(permissions)`. Q4: multi-profile (`fix(profiles)` 13, `feat(profiles)` 10, `refactor(startup)` 9). |
| scheduling | 16 · 9% | 10 · 7% | 19 · 8% | 25 · 9% | 42 · 6% | constant | Q3–Q4: custom study (`feat` 6, `fix(custom-study)` 13). |
| note-types | 11 · 6% | 15 · 11% | 17 · 8% | 17 · 6% | 35 · 5% | seasonal | Q1: nowy ChangeNoteType dialog, insert-field, refaktory. |
| reminders | 2 · 1% | 4 · 3% | 15 · 7% | 32 · 12% | 25 · 4% | seasonal | Q2–Q3: review reminders (`feat(reminders)` 11 w Q2; `test(reminders)` 21 i `refactor(reminders)` 11 w Q3; 2026-09: 62 commity, ekran troubleshooting). |
| import-export | 11 · 6% | 4 · 3% | 12 · 5% | 15 · 5% | 39 · 6% | constant | Q3–Q4: shared decks (`refactor` 7, `fix(shared-decks)` 12), import. |
| engine | 9 · 5% | 8 · 6% | 11 · 5% | 16 · 6% | 23 · 3% | constant | Q1: `refactor/docs(libanki)`. Q3–Q4: upgrade backendu do Anki 26.05 i 26.09.3 (12 podbić backendu w oknie). |
| integrations | 6 · 3% | 2 · 2% | 7 · 3% | 18 · 7% | 23 · 3% | seasonal | Q3: add-ony (`fix/refactor(addons)`), `feat(api)` (domyślne kolumny i projekcje, 2026-09). |
| widgets | 2 · 1% | 1 · 1% | 11 · 5% | 12 · 4% | 30 · 4% | rising | Q2–Q3: przeniesienie do modułu `:widgets` i destinations. Q4: `refactor(widgets)` 18, `fix(widgets)` 10. |
| sync | 4 · 2% | 6 · 4% | 8 · 4% | 8 · 3% | 25 · 4% | constant | Q4: `fix(sync)` 7, `fix(login)` 6. |
| telemetry | 2 · 1% | 2 · 1% | 7 · 3% | 11 · 4% | 16 · 2% | seasonal | Q3: typowane zdarzenia analytics / GA4 (w 2026-08 21 z 24 commitów ma „analytics” w temacie). Q4: `fix(crash-reporting)`, raportowanie ANR. |
| docs | 3 · 2% | 2 · 1% | 5 · 2% | 1 · 1% | 11 · 2% | fading | proza (reguła 8), nie rankować |

## Fix pressure

**Heurystyka (z kontraktu, tylko temat commita):** `\b(fix|fixes|fixed|bug|hotfix|revert|regression|broken|incident|crash)\b` bez rozróżniania wielkości liter (obejmuje też `fix(...)`).

- **Reverty:** temat zaczyna się od `Revert "`, `revert:` lub `revert(`.
- **Liczenie:** commit liczy się dla każdej dotkniętej capability. Cross-cutting = commit dotykający więcej niż 3 capability (211 takich commitów w całym zbiorze).
- **Rodzaj fixa** (moja klasyfikacja tematów do reguły 5, `inference`, regex w `.work/history/analyze.py`), stosowana kolejno:
  - test/infra (ci, lint, test, flaky, gradle, coverage…);
  - stabilność (crash, ANR, exception, leak, lifecycle, recreate/restore, cancel…);
  - UI-polish (padding, color, layout, theme, edge-to-edge, dialog, compose, string…);
  - funkcjonalne (cała reszta).
- **Brak etykiet bug:** odwołanie do issue `#NNNN` ma tylko 8 tematów fixów. Etykiet bug na forge nie sprawdzałem (zakres agenta discussion).

| capability | commity | fix | % fix | fix Q4'26 | fix cross-cut | reverty | fix tylko w testach tej cap. | rodzaj: test-infra / stabilność / UI / funkcj. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| sync | 117 | 45 | **38,5%** | 52% | 5 | 0 | 7 | 3 / 9 / 7 / 26 |
| note-editor | 410 | 146 | **35,6%** | 39% | 16 | **7** | 6 | 7 / 23 / 31 / 85 |
| telemetry | 91 | 31 | 34,1% | 33% | 2 | 0 | 5 | 3 / 16* / 0 / 12 |
| import-export | 177 | 60 | 33,9% | 39% | 6 | 0 | 4 | 2 / 10 / 13 / 35 |
| review | 498 | **165** | 33,1% | 32% | 10 | 1 | 15 | 10 / 24 / 28 / 103 |
| scheduling | 259 | 84 | 32,4% | **46%** | 11 | 0 | 10 | 7 / 16 / 12 / 49 |
| card-browser | 447 | 142 | 31,8% | **45%** | 13 | 0 | 14 | 9 / 22 / 36 / 75 |
| deck-picker | 398 | 125 | 31,4% | 39% | 10 | 0 | 21 | 12 / 28 / 29 / 56 |
| note-types | 227 | 67 | 29,5% | 31% | 9 | 0 | 4 | 5 / 20 / 13 / 29 |
| foundations | 1285 | 364 | 28,3% | 32% | 23 | 1 | 79 | 36 / 70 / **120** / 138 |
| integrations | 131 | 37 | 28,2% | 33% | 5 | 1 | 3 | 3 / 7 / 3 / 24 |
| widgets | 131 | 37 | 28,2% | 35% | 6 | 0 | 6 | 2 / 6 / 6 / 23 |
| storage-profiles | 287 | 77 | 26,8% | 39% | 12 | 0 | 12 | 7 / 16 / 9 / 45 |
| reminders | 203 | 48 | 23,6% | 33% | 5 | 0 | 6 | 7 / 7 / 15 / 19 |
| settings | 330 | 68 | 20,6% | 15% | 9 | 1 | 5 | 10 / 6 / 21 / 31 |
| platform | 508 | 103 | 20,3% | 19% | 5 | 1 | 1 | **75** / 2 / 2 / 24 |
| engine | 159 | 32 | 20,1% | 30% | 7 | 1 | 7 | 9 / 4 / 2 / 17 |
| docs | 49 | 3 | 6,1% | 10% | 0 | 0 | 0 | 0 / 0 / 0 / 3 |
| **całość** | 3494 | 1183 | 33,9% | 38% | 26 | 8 | – | 166 / 211 / 263 / 543 |

\* Liczbę stabilności w telemetry zawyża słowo „crash” w zakresie `crash-reporting` (mechaniczne).

**Odczyt:**
- `evidence`: udział fixów jest wąsko rozłożony. Capability biznesowe mieszczą się w przedziale 20–39% przy średniej repo 34%, więc sam procent słabo różnicuje.
- `evidence`: w liczbach bezwzględnych dominują rdzeniowe ekrany: review 165, note-editor 146, card-browser 142, deck-picker 125.
- `evidence`: fix pressure rośnie w czasie. Udział fixów wynosi 25% w 2026Q2, 37% w Q3 i 38% w Q4.
- `evidence`: w Q4 najmocniej rosną card-browser (19% w Q2 → 45%), scheduling (20% → 46%, custom study), storage-profiles (19% → 39%, multi-profile) i sync (33% → 52%, login i worker).
- `inference`: tematy fixów z Q4 (próbka z `.work/history/fix-subjects.tsv`) to głównie poprawki odporności: process death, odtwarzanie ekranu, lifecycle, wyścigi w dialogach, ANR. Przykłady: „fix(custom-study): keep sub-dialogs after process death”, „fix(browser): crash: scroll during search refresh”. Bez danych z issues nie da się odróżnić hardeningu inicjowanego przez maintainera od błędów zgłaszanych przez użytkowników.
- `evidence`: **sync** ma najwyższy udział fixów (45/117) przy małej próbie. Fixy dotyczą logowania, workerów sync, ograniczeń sieci i metered sync. To capability wysokiej krytyczności (dane wychodzą poza urządzenie).
- **Reverty (8), z atrybucją do przyczyny (reguła 12):**
  - **note-editor:** 6 z 7 to jeden epizod z 2025-12-04, seria jednoplikowych revertów zmian UI edytora dla notatek image occlusion. Dochodzi do tego niezłapany przez regex „Partial Revert: Hide Note Editor deck selector” (`bb283a8b89`).
  - **`9d40d51c00`** (14 plików, 6 capability) dotyczy **engine** i cofa deprecację `defaultsForAdding()` w libanki. Treść commita mówi, że zepsuło to zmianę typu notatki („Fixes 19751”). Revert przypisany do foundations, integrations, note-editor, review i settings to spillover.
  - **`932dda8454`:** revert obejścia CI (platform).

## Co-change between capabilities

`evidence`. Populacja to 3469 commitów. Odrzucono 25 commitów dotykających więcej niż 9 capability, m.in. `ac2fd53b4c`, `e2ed43bf72`, `b636c56125`, `98958e3fa2`, `9aa3e1646a`, `0cc58e4949` (lista w `.work/history/cochange.tsv`). Confidence = wspólne commity ÷ commity mniej aktywnej strony (w populacji).

**Pary biznesowe, top według support:**

| para | support | confidence | co je łączy (najczęstsze pliki po obu stronach) |
| --- | ---: | ---: | --- |
| review + settings | 56 | 0,18 | `Reviewer.kt`, `ReviewerFragment.kt` ↔ `ViewerAction.kt`, `Prefs.kt` (gesty i skróty w study screen) |
| note-editor + review | 55 | 0,14 | `NoteEditorFragment.kt` ↔ `AbstractFlashcardViewer.kt`, `Reviewer.kt` (edycja z reviewera, nagrywanie audio) |
| card-browser + note-editor | 53 | 0,14 | `CardBrowser.kt`, `CardBrowserFragment.kt` ↔ `NoteEditorFragment.kt`, `TagsDialog.kt` (edytor w panelu przeglądarki) |
| deck-picker + storage-profiles | 49 | 0,19 | `DeckPicker.kt` ↔ `InitialActivity.kt`, `DatabaseErrorDialog.kt`, `Permissions.kt` (start aplikacji) |
| deck-picker + scheduling | 47 | 0,20 | `DeckPicker.kt` ↔ `StudyOptionsFragment.kt`, `SetDueDateDialog.kt` |
| card-browser + deck-picker | 46 | 0,12 | `HomeScreenNavigation.kt`, `activity_homescreen.xml` (bottom nav) |
| note-editor + note-types | 42 | 0,20 | `NoteEditorFragment.kt` ↔ `CardTemplateEditor.kt`, `TemplatePreviewerFragment.kt` |
| card-browser + scheduling | 41 | 0,17 | `FindAndReplaceDialogFragment.kt` ↔ `SetDueDateDialog.kt`, `CustomStudyDialog.kt` |

**Pary biznesowe, top według confidence (support ≥ 10):**

| para | support | confidence | co je łączy |
| --- | ---: | ---: | --- |
| deck-picker + sync | 28 | **0,27** | `DeckPicker.kt` ↔ `SyncErrorDialog.kt`, `MeteredSyncPolicy.kt`, `Sync.kt` (sync uruchamiany z ekranu głównego) |
| settings + telemetry | 19 | 0,24 | `preferences.xml`, `Prefs.kt` ↔ `PreferencesAnalyticsTest.kt`, `AnalyticsConstants.kt` (rejestr ustawień raportowanych do analytics) |
| storage-profiles + sync | 24 | 0,23 | `DatabaseErrorDialog.kt`, `MediaCheckFragment.kt` ↔ `Sync.kt`, `SyncWorker.kt` |
| integrations + storage-profiles | 26 | 0,22 | `IntentHandler.kt` ↔ `StartupGuards.kt`, `InitialActivity.kt` (routing intencji przed gotowym storage) |
| deck-picker + import-export | 31 | 0,19 | `DeckPicker.kt`, `DeckPickerImportTest.kt` ↔ `Import.kt`, `ImportUtils.kt` |

**Pary z kubłami:** foundations współzmienia się z każdą capability biznesową z confidence 0,32–0,49. Najwyżej są scheduling (0,49), settings (0,47), deck-picker, widgets, integrations (0,44), sync i storage-profiles (0,43). Najniżej review (0,32). Platform z capability biznesowymi daje 0,03–0,15 (najwyżej telemetry 0,15 i widgets 0,14: klucz analytics w BuildConfig, manifest widgetów).

`inference`: bezpośrednie sprzężenie między capability biznesowymi jest słabe (żadna para nie przekracza 0,27). Historyczne sprzężenie idzie przez foundations (katalogi stringów, motywy, klasy bazowe) i przez kilka dużych plików-ekranów, opisanych niżej.

## Hub files and freshness

**Pliki-huby** (`evidence`): partnerzy to inne capability w tym samym commicie, liczone tylko przy co najmniej 2 wspólnych commitach. Kolumna „bez sweepów” pomija commity dotykające 5 lub więcej capability i służy do testu reguł 4 i 12.

| plik | capability | commity | partnerzy (wszyscy / bez sweepów) | co to jest | ocena |
| --- | --- | ---: | --- | --- | --- |
| `AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt` | deck-picker | 172 | **16 / 13** | aktywność główna: wejście do nauki, sync, importu, profili i przeglądarki | **realny hub** (`inference`), 64 fixy |
| `…/anki/NoteEditorFragment.kt` | note-editor | 122 | 15 / 10 | edytor osadzany w przeglądarce, reviewerze i edytorze szablonów | realny hub, 45 fixów |
| `…/anki/AnkiDroidApp.kt` | foundations | 91 | 14 / 11 | `Application`: init storage, widgetów, przypomnień, analytics | wspólna baza (reguła 4) |
| `…/anki/browser/CardBrowserFragment.kt` | card-browser | 139 | 12 / 10 | ekran przeglądarki | realny hub, 47 fixów |
| `anki-common/…/CoroutineHelpers.kt` (przeniesiony z `AnkiDroid/`) | foundations | 52 | 13 / 10 | `launchCatchingTask`, obsługa błędów | wspólna baza; część to sweep `rename launchCollectionInLifecycleScope` |
| `…/anki/CardBrowser.kt` | card-browser | 100 | 14 / 9 | aktywność-host przeglądarki | realny hub |
| `…/anki/AnkiActivity.kt` | foundations | 47 | 14 / 9 | bazowa aktywność | wspólna baza (reguła 4) |
| `common/android/src/main/res/values/02-strings.xml`, `03-dialogs.xml`, `anki-common/src/main/res/values/sentence-case.xml`, `SentenceCase.kt`, `SentenceCaseTest.kt`, `TranslationTest.kt` | foundations | 34–44 | 11–12 / 9–11 | źródłowe katalogi stringów i testy i18n | **mechaniczne**: korytarz i18n strzeżony przez lint (`DuplicateCrowdInStrings`, `InvalidStringFormatDetector`, `SentenceCaseConventions`, `TranslationTypo`) i testy (reguła 3) |
| `AnkiDroid/build.gradle.kts`, `AnkiDroid/src/main/AndroidManifest.xml` | platform | 92 / 26 | 11 / 9, 12 / 8 | współdzielona konfiguracja buildu i manifest | **mechaniczne** (reguły 4 i 7) |
| `…/anki/IntentHandler.kt` | integrations | 36 | 15 / 7 | router intencji zewnętrznych (deep linki, import, widgety) | częściowo realny; 12 z 36 to sweepy |
| `…/anki/CardTemplateEditor.kt` | note-types | 59 | 15 / **5** | edytor szablonów | **sweepy** (`prefix … ARG_/STATE_`, `uiConfigPrefs`), reguła 12 |
| `…/reviewreminders/ReminderTroubleshootingFragment.kt`, `…/dialogs/DatabaseErrorDialog.kt` | reminders / storage-profiles | 27 / 21 | 13 / 5, 12 / 5 | ekrany diagnostyczne | głównie sweepy |
| `ImportUtils.kt`, `InsertFieldDialog.kt`, `HelpDialog.kt`, `DeveloperOptionsFragment.kt`, `CustomStudyDialog.kt`, `SharedDecksDownloadFragment.kt`, `DeckPickerWidget.kt`, `CardAnalysisWidget.kt`, `common/android/build.gradle.kts` | różne | 11–50 | 10–12 / **1–3** | – | **mechaniczne**: partnerstwo prawie wyłącznie z sweepów (`RESULT_`, `ARG_`, przenosiny helperów `AlertDialog`, `TruncatedString`, ReviewDeckDestination) |

**Freshness** (`evidence`): `git cat-file -e HEAD:<path>` uruchomione dla wszystkich 142 plików nazwanych w tej sekcji i w sekcji top files (lista w `.work/history/freshness.tsv`). Wynik: 141 istnieje.
- **Usunięty:** `AnkiDroid/src/main/java/com/ichi2/anki/analytics/UsageAnalytics.kt`. Usunięty w `4782d37a99` („feat(analytics): remove old analytics class”); następca to `AnkiDroidUsageAnalytics.kt`.
- **Przeniesione gorące pliki** (zwinięte, stare ścieżki nie istnieją na HEAD, sprawdzone przez `cat-file`):
  - `CoroutineHelpers.kt` i `CollectionManager.kt`: `AnkiDroid/` → `anki-common/`;
  - `02-strings.xml`, `03-dialogs.xml`, `01-core.xml`, `10-preferences.xml`: `AnkiDroid/src/main/res/values/` → `common/android/…`;
  - `theme_light.xml` → `theme_ankidroid.xml`, a `common/android/…/theme_dark.xml` → `values-night/theme_ankidroid.xml`;
  - widgety: `AnkiDroid/…/com/ichi2/widget/` → `widgets/`;
  - `IdsFile.kt` → `feature/browse/`;
  - `DeckSelectionDialog.kt` i `CreateDeckDialog.kt` → `anki-common/`;
  - zmiany nazw: `NoteEditorLauncher` → `NoteEditorDestination`, `AlarmManagerService` → `ReviewReminderAlarmManager`, `CrashReportService` → `AcraCrashReporter`, `AnkiDroid/build.gradle` → `.kts`.
- **Gorące pliki bez następcy na HEAD (reguła 11, przeszłość):**
  - `AnkiDroid/src/main/res/values/theme_dark.xml` (15), `theme_black.xml` (12), `theme_plain.xml` (9): konsolidacja motywów;
  - `layout-sw720dp/reviewer2.xml` (10);
  - `pages/AnkiServer.kt` (8): zastąpiony przez PostRequestBridge w `b3471c2933`, 2026-11-04;
  - `settings/enums/DayTheme.kt` (8);
  - `widgets/…/WidgetPermissionReceiver.kt` (7).
- `evidence`: kontrakt wspomina przeniesienie `browser/` do `feature/browse`, ale główne gorące pliki przeglądarki (`CardBrowserFragment.kt`, `CardBrowserViewModel.kt`, `CardBrowser.kt`) **nadal są w `AnkiDroid/`** (27 plików w `AnkiDroid/src/main/java/com/ichi2/anki/browser`). W `feature/browse` są modele kolumn i wierszy, `IdsFile`, `SearchString` i testy.

## Mechanical signals

1. **Platform: 20% fixów** to w 73% (75 ze 103) iteracja CI, testów i buildu: `fix(ci)` 30, `fix(build)`/`fix(gradle)`/`fix(coverage)`/`fix(lint)`, retry emulatora, timeouty screenshotów. Reguła 5, nie rankować jako ryzyka produktu.
2. **Foundations: 364 fixy**, z czego 120 to UI-polish migracji motywów i Compose w Q4 (`fix(compose)` 24, `fix(theme)` 16: padding, elevation, kolory ról M3). Reguła 5. Do tego dochodzą fixy business capability, które dotykają wspólnych katalogów stringów (147 fixów dotyczy tylko foundations, reszta współdzielona).
3. **Mechaniczne fixy cross-cutting:** `98958e3fa2` (12 capability, „Cleanup: Fix redundant constructs”), `9aa3e1646a` (12, KDoc), `0cc58e4949` (11, SPDX), `56c383f1b5` (9, ktlint) trafiają w regex „fix”. Dokładają najwyżej 4 fixy każdej dotkniętej capability (reguły 7 i 12).
4. **Reverty:** 6 z 7 revertów note-editor to jedna seria z jednego dnia (image occlusion UI). `9d40d51c00` należy do engine, a w 5 innych capability jest spilloverem (reguła 12). Liczba 7 revertów w note-editor opisuje więc **jeden epizod**, nie chroniczną niestabilność.
5. **Telemetry: „stabilność” 16 z 31** jest zawyżona słowem „crash” w zakresie `crash-reporting`.
6. **Fala Q4 2026** (718 commitów/mies.) ma wspólną przyczynę: kampanię jednego maintainera (refaktory motywów, WebView, przeglądarki, tagów, profili oraz hardening lifecycle). Bezwzględny wzrost prawie wszystkich capability w Q4 to ta sama przyczyna liczona wielokrotnie (reguła 4), dlatego etykiety trendu są liczone z udziału.
7. **Huby napędzane sweepami** (sekcja wyżej): `CardTemplateEditor.kt`, `InsertFieldDialog.kt`, `HelpDialog.kt`, `DeveloperOptionsFragment.kt`, `ImportUtils.kt`, `CustomStudyDialog.kt`, `SharedDecksDownloadFragment.kt` i oba widgety tracą 65–90% partnerów po odrzuceniu commitów dotykających 5 lub więcej capability (reguły 4 i 12).
8. **Korytarz i18n** (katalogi stringów, `SentenceCase*`, `TranslationTest`) jest strzeżony przez lint i testy (reguła 3). **Konfiguracja współdzielona** (`build.gradle.kts`, `AndroidManifest.xml`, `libs.versions.toml`) to reguły 4 i 7.
9. **Modularizacja** (przenosiny do `common/`, `anki-common/`, `widgets/`, `feature/browse/`, `compat/`) jest zwinięta przez atrybucję po ścieżce pakietu. 16 masowych commitów przenosin i licencji wyłączono w kontrakcie, a `ac2fd53b4c` odpada z co-change (dotyka więcej niż 9 capability).
10. **docs**: proza (reguła 8), nie rankować.

## Unknowns

- `unknown`: **etykiety bug.** Heurystyka fix działa tylko na tematach commitów. Tylko 8 tematów fixów odwołuje się do `#issue`. Czy Q4 to naprawa zgłoszonych błędów, czy proaktywny hardening, rozstrzygną dopiero dane z forge (agent discussion).
- `unknown`: **pliki przeniesione jako D+A zamiast R.** Wykrywanie zmian nazw w git nie złapało części przenosin, np. `AnkiDroid/src/main/res/values/theme_dark.xml` widnieje jako usunięty. Atrybucja capability nie cierpi (ścieżka pakietu), ale per-plikowe liczniki zmian takich plików mogą być zaniżone.
- `unknown`: **luka atrybucji.** `AnkiDroid/src/test/java/com/ichi2/anki/dialogs/CustomStudyDialogTest.kt` (29 commitów) trafia do foundations, choć testuje `CustomStudyDialog` ze scheduling. Glob `dialogs/customstudy/**` nie obejmuje testu w pakiecie nadrzędnym. Nie przypisywałem go ręcznie; do poprawy w `capabilities.tsv`.
- `unknown`: **bliźniaki, których co-change nie pokaże:**
  - **engine ↔ backend Rust** (`io.github.david-allison:anki-backend-android`, osobne repo): 12 podbić wersji backendu w oknie, a zmiany kontraktu po drugiej stronie są niewidoczne;
  - **integrations ↔ zewnętrzni konsumenci** biblioteki `api` / `CardContentProvider` oraz JS API w szablonach kart i add-onach użytkowników (reguła 10). W repo `FlashCardsContract.kt` i `CardContentProvider.kt` mają 9 wspólnych commitów, a `js-api.js` i `AnkiDroidJsAPI.kt` 2 (oba commity `js-api.js` są wspólne);
  - **scheduling/review ↔ strony webowe** dostarczane przez backend (deck options, statystyki, card info, `pages/`);
  - **tłumaczenia:** wyjście Crowdin wyłączone jako szum, więc churn per locale jest niewidoczny celowo.
- `unknown`: brak narzędzia do coupling z oknem przesuwnym (np. `code-maat`). Użyłem fallbacku w Pythonie na wspólnych tabelach (bez instalacji). Do rozważenia przy odświeżeniu mapy.

**Uruchomione polecenia:**
- `python3 -I context/map/.work/history/analyze.py`: aktywność, top pliki, trend, fix, reverty, co-change, huby, zwijanie nazw, rodzaje fixów, odporność hubów; wyłącznie na `.work/commits.tsv`, `.work/commit-files.tsv` i `.work/head-files.tsv`;
- inline `python3 -I`: etykiety trendu, słowa kluczowe kampanii w szczytach miesięcznych, pary bliźniaków;
- `awk` na `.work/commits.tsv`: commity na miesiąc i autora, typy conventional commits na kwartał;
- `git -c core.quotepath=off cat-file -e HEAD:<path>` dla 142 nazwanych plików i ścieżek przeniesionych;
- `git -c core.quotepath=off log --diff-filter=D` / `-G'^ankiBackend *='` / `show -s` (`9d40d51c00`, usunięcia, podbicia backendu);
- `git -c core.quotepath=off ls-files` (`lint-rules`, `feature/browse`, `AnkiDroid/…/browser`, `.github/workflows`, `api`, `assets/scripts`).
