# Evidence: discussion
Źródła: `gh` (tylko odczyt) na **ankidroid/Anki-Android** (fork `origin` nie ma PR/issues) + git. Okno forge: utworzone **2025-11-29..2026-11-29**; okno git: kontrakt (commit_date 2025-11-29..2026-11-27, 3498 commitów `counted`). Pobrano: **2670 PR** (100% wg `search/issues` total_count = 2670) + 26 PR utworzonych wcześniej, ale zmergowanych w oknie (tylko do granic zakresów), **1486 issues** (100%, total_count = 1486), 114 etykiet. Limity: strony po 100, tygodnie/doby; jedno chwilowe `unexpected end of JSON` ponowione z sukcesem; **bez list plików per PR i bez treści PR/issues** (tylko tytuły, etykiety, recenzje, komentarze).

**Jak PR → capability (evidence):** numery PR są tylko w 10 tematach commitów, więc dopasowanie po `(#123)` nie działa. Zamiast tego: `mergeCommit.oid` z forge'a → pozycja w liniowej historii `main` (0 merge commitów) → PR „posiada” commity od swojego `mergeCommit` w dół do `mergeCommit` poprzedniego PR (rebase-merge) → pliki z `commit-files.tsv` → kolumna `capability`. Wynik: **3498/3498** commitów `counted` przypisanych do jakiegoś PR; 1254 PR = 1 commit, maks. 18. Ograniczenie (inference): bezpośredni push bez PR zostałby wchłonięty przez następny PR.
**Pokrycie:** 2166 PR ludzkich (po odjęciu 350 `app/dependabot`, 153 `mikehardy-machineaccount` = Crowdin, 1 `nightduck-bot`) → 1743 przez git, 20 tylko-szum (commity bot/mass/version-bump; pominięte), **336 przez słownictwo tytułu / scope / etykietę** (240 zamkniętych bez merge, 83 otwarte, 13 zmergowanych — nie mają commitów na `main`), **67 bez przypisania** (58 zamkniętych, 7 otwartych, 2 zmergowane). Issues: 131 przez etykietę, 960 przez tytuł/scope, **395 (27%) bez przypisania**. Słownik i mapa etykiet: skrypt `vocab.py` w scratchpadzie, wynik w `.work/discussion-*.{json,tsv}`. PR i issues dotykające kilku capability liczą się dla każdej (235 zmergowanych PR dotyka > 3 capability).

## Buzz per capability

Kolumny: PR ludzkie (merged / zamknięte bez merge / otwarte); % zamkniętych bez merge (z merged+closed); review = mediana recenzji ludzkich innych niż autor na zmergowany PR · % zmergowanych z ≥1 `CHANGES_REQUESTED`; czas do merge (mediana / p90, dni); cherry-pick do gałęzi stable (etykieta, % merged); reverty w git (commity; zdarzenia); fixy z namierzoną regresją (treść commita: „introduced in / regressed / This reverts”); bugi użytkowników = autor spoza zespołu + sygnał błędu (formularz bug → `Needs Triage`, etykiety, słownictwo) — zgłoszone (otwarte); bugi zespołu (MEMBER/OWNER/COLLABORATOR + criticalAY) — zgłoszone (otwarte); `code-scan` otwarte (osobno, nie bugi użytkowników); plany = docs/README (zmienione w oknie) + issues planistyczne; markery = TODO/FIXME/HACK/XXX na 1000 linii po korekcie (sekcja Debt markers). Wszystko `evidence`.

| capability | PR m / c / o | % c | review med · %CR | TTM med / p90 | cherry-pick | reverty | regresje | bugi użytk. | bugi zespołu | code-scan | plany | markery/1k |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| review | 329 / 36 / 6 | 10% | 2 · 18% | 1.2 / 17.0 | **28 (8.5%)** | 1 spillover | 5 | **61 (3)** | 26 (4) | 14 | 0+1 | 0.71 |
| scheduling | 180 / 8 / 4 | 4% | 2 · 20% | 1.4 / 19.4 | 8 (4.4%) | 0 | 1 | 17 (1) | 19 (4) | 10 | 0+0 | 1.72 |
| deck-picker | 293 / 16 / 12 | 5% | 2 · 23% | 1.4 / 20.9 | 15 (5.1%) | 0 | 3 | 10 (3) | 15 (2) | 21 | 0+0 | 1.32 |
| card-browser | 279 / 17 / 11 | 6% | 2 · 20% | 1.7 / 29.1 | 13 (4.7%) | 0 | 4 | 11 (3) | **31 (8)** | **44** | 0+1 | **1.88** |
| note-editor | 260 / 22 / 9 | 8% | 2 · 18% | 1.4 / 20.7 | 15 (5.8%) | **6; 1 zdarzenie** (+1 spillover) | 10 (7 = to samo zdarzenie) | 25 (4) | **33 (11)** | **44** | 0+5 | 0.73 |
| note-types | 163 / 10 / 2 | 6% | 2 · 22% | 1.1 / 13.8 | 7 (4.3%) | 0 | 2 | 15 (1) | 19 (0) | 7 | 0+2 | 0.48 |
| sync | 81 / 14 / 4 | **15%** | 2 · 17% | 1.1 / 32.8 | 5 (6.2%) | 0 | 1 | 11 (1) | 13 (2) | 4 | 0+1 | 1.09 |
| import-export | 121 / 7 / 5 | 5% | 2 · 23% | 1.7 / 16.8 | 7 (5.8%) | 0 | 1 | 9 (1) | 8 (0) | 18 | 0+0 | 0.37 |
| storage-profiles | 195 / 17 / 9 | 8% | 2 · 18% | 1.0 / 16.8 | 6 (3.1%) | 0 | 1 | 4 (1) | 14 (2) | **45** | 1(+1 usunięty)+1 | 1.41 |
| reminders | 109 / 6 / 3 | 5% | 2 · 15% | 1.0 / 18.5 | 0 (0%) | 0 | 0 | 6 (0) | 7 (0) | 5 | 1+2 | 0.54 |
| widgets | 96 / 8 / 1 | 8% | 2 · 20% | 0.7 / 17.5 | 5 (5.2%) | 0 | 0 | 2 (0) | 1 (0) | 2 | 1+1 | 1.30 |
| settings | 215 / 11 / 4 | 5% | 2 · 16% | 0.9 / 19.3 | 4 (1.9%) | 1 spillover | 2 | 3 (0) | 3 (3) | 6 | 0+2 | 0.75 |
| integrations | 79 / 16 / 3 | **17%** | 2 · 16% | 1.8 / 22.9 | 2 (2.5%) | 1 spillover | 1 | 9 (1) | 3 (0) | 0 | 0+3 | 0.83 |
| telemetry | 68 / 6 / 0 | 8% | 2 · 19% | 0.8 / **42.4** | 2 (2.9%) | 0 | 0 | 1 (0) | 13 (2) | 5 | 1+0 | 0.60 |
| engine | 113 / 3 / 1 | 3% | 2 · **24%** | 1.3 / 32.3 | 4 (3.5%) | **1; 1 zdarzenie** | 2 | 6 (1) | 6 (2) | 31 | 1+3 | 1.59 |
| platform | 346 / 32 / 5 | 8% | 2 · 14% | 1.0 / 21.0 | 10 (2.9%) | 1; 1 zdarzenie (+2 tylko na forge) | 3 | 2 (0) | 24 (2) | 1 | 6+1 | 0.51 |
| foundations | 737 / 68 / 9 | 8% | 2 · 23% | 1.6 / 25.9 | 36 (4.9%) | 1 spillover | 11 | 31 (6) | 38 (6) | 32 | 5+5 | 0.79 |
| docs | 42 / 4 / 1 | 9% | 2 · 14% | 1.6 / 43.9 | 1 | 0 | 0 | 2 (0) | 0 (0) | 0 | proces: 4 | 0.24 |
| (bez przypisania) | 2 / 58 / 7 | 97% | – | – | 0 | 0 | 0 | 59 (8) | 77 (9) | 101 | 0+7 | – |

Całość (evidence): 1778 zmergowanych PR ludzkich, **1739 (97,8%) z ≥1 recenzją człowieka innego niż autor**, mediana 2 recenzje, 340 (19%) z `CHANGES_REQUESTED`, czas do merge mediana 1,1 d / p90 18,7 d. 21 recenzentów; **david-allison 44% recenzji i 45% zmergowanych PR**, top-5 (david-allison, mikehardy, BrayanDSO, criticalAY, lukstbit) = 96% recenzji; 233 PR (13%) z david-allison jako jedynym recenzentem. 39 PR zmergowanych bez recenzji innej osoby (25 david-allison, 12 mikehardy; głównie platform/foundations). Etykieta `Needs Second Approval` na 35 PR (inference: reguła dwóch akceptacji dla części PR). Wykluczone z recenzji: `github-actions` 880, `welcome` 93, `dependabot` 62, `copilot-pull-request-reviewer` 47.

Trend (evidence, normalizacja na miesiąc; 2025Q4 ≈ 1,1 mies., 2026Q4 ≈ 1,95 mies.):

| kwartał | PR/mies. | zamknięte bez merge | med. recenzji | % CR | TTM med (d) | issues/mies. (bez code-scan) | bugi użytk./mies. | code-scan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025Q4 | 177 | 33 | 2 | 28% | 1.7 | 107 | 41 | 0 |
| 2026Q1 | 129 | **119** | 2 | 21% | 2.7 | 49 | 19 | 0 |
| 2026Q2 | 130 | 46 | 2 | 17% | 1.0 | 61 | 9 | 0 |
| 2026Q3 | 159 | 49 | 2 | 16% | 1.0 | 91 | 15 | 0 |
| 2026Q4 | **360** | 51 | 2 | 20% | 0.8 | **209** | 25 | **349** |

Inference: skok PR w 2026Q4 pokrywa się z falą trailerów `Assisted-by` z kontraktu (91% commitów w Q4) — więcej, drobniejszych PR; głębokość review (mediana 2) się nie zmieniła. Porównywać udziały, nie surowe liczby między kwartałami.

## Friction

- **Reverty w git (evidence):** 8 commitów `Revert "…"` = 3 zdarzenia na `main`.
  - **note-editor / image occlusion:** 6 revertów + „Partial Revert: Hide Note Editor deck selector” w jednym PR #19680 (david-allison, 2025-12-03→04) cofnęły ukrywanie pól/tagów/toolbaru/klawiatury dla notatek IO. Dzień wcześniej (2025-12-03) zewnętrzny użytkownik zgłosił #19678 i #19679 (błędy edytora IO) — **oba nadal otwarte po 360 dniach, najstarsze otwarte bugi w oknie**. Brak ponownego wdrożenia cofniętych zmian w oknie (kolejne commity IO to refaktor/testy/fixy, 2026-08..09). Związek zgłoszeń z revertem: inference (zbieżność dat, treści nie czytano).
  - **engine:** `deprecation(libanki): prefer defaultsForAdding()` (zewn. autor, 2025-12-10) cofnięte następnego dnia (#19752); w oknie tylko `docs(libanki): defaultsForAdding` (2026-09-27), bez ponownego wdrożenia. Revert dotyka 6 capability — przypisany do engine, reszta to spillover (reguła 12).
  - **platform:** obejście błędu podpisów artefaktów codecov wdrożone i cofnięte dzień później (2026-06-07→08). Na forge dodatkowo 2 PR revertujące podbicie Kotlina (#20746 2026-04-15, #21835 2026-09-13), ich merge commity nie leżą na `main` (gałąź docelowa: unknown).
- **Fixy z namierzoną regresją (evidence):** 30 commitów `counted` z treścią wskazującą commit-źródło. Poza zdarzeniem IO: foundations 11 (theme/dialog/edge-to-edge), review 5 (np. `fix(study-screen): type in answer showing suggestions`, `fix(legacy-tts): fix most languages`), card-browser 4 (m.in. `fix(browser): fix deck selection (M3 redesign)` 2026-11-13, ANR przy przewijaniu scrollbarem 2026-02-05 — „Reverted the issue introduced in ca95728”), deck-picker 3.
- **Drugie podejścia (evidence + inference):** seria `fix(...): restore …` po odtworzeniu ekranu w **deck-picker** 2026-06..11 (6 z 7 w 2026-09..11): przewijanie listy talii, stan menu dodawania, wyszukiwanie talii po recreation, podświetlenie wyboru, otwarta zakładka bottom-nav po restore, cross-fading liczników, sterowanie FAB z klawiatury/D-pada (7 fixów). Inference: to skutki przebudowy nawigacji (PR GSoC „bottom nav” 2026-05..06, Shaan Narendran) i edge-to-edge. Brak par revert → ponowne wdrożenie w oknie.
- **Gdzie lądują fix-PR (evidence, pliki źródłowe, zmergowane PR):** `DeckPicker.kt` 81 fix-PR ze 135 PR, które go dotykają (60%), `CardBrowserFragment.kt` 48/83, `NoteEditorFragment.kt` 41/83, `CardBrowserViewModel.kt` 32/57, `CardBrowser.kt` 30/59, `ReviewerFragment.kt` 28/54, `Sync.kt` 12/20. Pary „dwa różne fix-PR na tym samym pliku w ≤ 14 dni”: deck-picker 475 (z czego 427 przez `DeckPicker.kt`), card-browser 243, note-editor 189, review 108 — efekt pliku-węzła, patrz Mechanical signals.
- **Cherry-pick do stable (evidence):** 115 PR z etykietą `Cherry Picked to Stable Branch` (poprawki przeniesione do wydanej wersji). Najwyższy udział: **review 8,5%** zmergowanych (28), sync 6,2%, note-editor i import-export 5,8%; reminders 0%. Inference: review generuje najwięcej poprawek, które trzeba przenieść do wydanej wersji — zgodne z największą liczbą bugów użytkowników.
- **Bugi użytkowników (evidence):** 223 zgłoszone w oknie, **27 otwartych**, mediana zamknięcia 1 dzień (95 COMPLETED, 68 NOT_PLANNED, 33 DUPLICATE). Najwięcej: **review 61** (w tym „new study screen”: 64 issues, z czego 32 bugi użytkowników; 39 z 64 w 2025Q4–2026Q1), foundations 31, note-editor 25, scheduling 17, note-types 15.
- **Długo otwarte bugi (evidence):** 72 otwarte bugi (użytkownicy + zespół, bez code-scan), mediana wieku 42,5 d, **10 > 180 d**, 5 > 270 d. Najstarsze: note-editor #19679/#19678 (360 d, IO), foundations #19726 (354 d, TalkBack czyta przyciski oceny źle), card-browser #19737 (353 d, ANR w Split Browser), note-editor #19962 (334 d, wideo), deck-picker #20435 (263 d, panele na tabletach). note-editor ma najwięcej otwartych bugów (15; 11 zespołu). Otwartych z `Priority-High/Critical`: 0. Poza oknem: 7 starych otwartych issues z etykietą `Bug` (2015–2024).
- **Zamknięte bez merge (evidence):** 298 PR (14% zamkniętych+zmergowanych), 247 od autorów spoza zespołu, 82 z `New contributor`, szczyt **119 w 2026Q1**. Najwyższe udziały: integrations 17%, sync 15%, review 10%. W próbce tytułów widać duplikaty od nowych osób: „help icon in sync conflict dialog” ×4 różnych autorów, `fix(api): joinTags` ×5 jednego autora, JS API fullscreen ×2, CI „Needs Review label” ×4. Inference: to sezon zgłoszeń GSoC (onboarding kontrybutorów), a nie tarcie w samej capability.
- **Ogon czasu do merge (evidence):** p90 telemetry 42 d, sync 33 d, engine 32 d, card-browser 29 d (mediana wszędzie ~1–2 d). `CHANGES_REQUESTED` najczęściej: engine 24%, deck-picker/import-export/foundations 23%, note-types 22%; najrzadziej platform/docs 14%, reminders 15%.

## Planning attention

Brak ADR/RFC/`docs/decisions/`; `context/`, `.agents/`, `.claude/` pominięte (kurs). Planowanie żyje w `docs/<temat>/README.md`, README modułów i w issues (evidence):

| capability | dokumenty (commity w oknie, ostatnia zmiana) | issues planistyczne (tytuł: discussion/architecture/proposal/migration/deprecation/design…) |
| --- | --- | --- |
| storage-profiles | `docs/multiprofile/README.md` (nowy 2026-05-24, 2); `docs/scoped_storage/` usunięty 2026-06-22 | 1; etykieta `Multi Profile`: 20 PR + 17 issues (14 otwartych, głównie code-scan 2026-11) |
| reminders | `docs/review_reminders/README.md` (nowy 2026-10-05, 2) | 2 (#20170 test migracji schematu, #21755 migracja); `Advanced Reminders` 9 issues; PR GSoC (ericli3690) |
| telemetry | `docs/analytics/README.md` (7, do 2026-10-10) | 0 |
| widgets | `widgets/README.md` „module README with plans” (nowy 2026-07-17, 2) | 1 (#23228 wycofać/poprawić widget „Add Note”) |
| engine | `libanki/README.md` (nowy 2026-06-19, 2) | 3 (#19650 deprecacja, #19956 migracja edytora szablonów na backend Rust, #21204 tworzenie kolekcji) |
| note-editor | – | 5 (#20570 przepisanie nagrywarki/odtwarzacza audio, #21353 migracja „New Anki Editor”, #21010 previewer na tablecie, #22082 design wyszukiwania tagów, #19956) |
| note-types | – | 2 (#19956, #21069) |
| integrations | – | 3 (#20695 kontrakt i uprawnienia JS API, #20696 priorytety add-onów, #19863 deprecacja API 30) |
| sync / settings / card-browser / review | – | 1 / 2 / 1 / 1 (#20721 sync z każdej aktywności; #22588 ustawienia per ekran; #19805 focusedRow; #21010) |
| deck-picker | – | 0 issues; 14 PR z etykietą `GSoC` to głównie bottom-nav (deck-picker/card-browser) |
| foundations | `docs/development/compose.md` (2), `theming-modularization.md` (1), `common/android/README.md` (7), `common/README.md`, `anki-common/README.md` (2) | 5 (edge-to-edge, Compose, landscape) |
| platform | `.github/workflows/README.md` (**14**, do 2026-11-27), `buildSrc/README.md` (5), `baselineprofile/`, `lint-rules/` README, `gradle-daemon-jvm.md`, `.oss-scanner/` (threat model, 2026-11-06) | 1 (#20910 przejście na `.gradle.kts`) |
| proces (docs) | `AI_POLICY.md` (6, do 2026-10-25), `CONTRIBUTING.md` (6), `AGENTS.md`/`CLAUDE.md` (2026-05/11), szablon PR („AI usage note”) | – |
| bez przypisania | – | 7 (konwencje nazw, schema change, ekstrakcja modułów #20737, timebox, guardrail architektury #23475, JUnit Vintage) |

Inference: świeże planowanie (2026-05..11) skupia się na **modularyzacji/architekturze** (foundations, platform, engine), **multi-profile** (storage-profiles), **przypomnieniach** (reminders) i **edytorze notatek** (note-editor). Capability rdzeniowe review, scheduling, deck-picker, card-browser, sync, import-export nie mają własnych dokumentów planistycznych w repo; ich „plan” to strumień issues i PR.

## Debt markers

`rg -c 'TODO|FIXME|HACK|XXX'` po plikach śledzonych w HEAD (złączenie z `head-files.tsv`, bez szumu), na 1000 linii. Surowo: 528 wystąpień (465 TODO, 6 FIXME, 16 HACK, 41 XXX); 138 w plikach-szumie (kurs, tłumaczenia). Korekta (evidence): odjęte 38 kotlinowych stubów `TODO("Not yet implemented")` (16 w `VideoPlayerTest.kt`) i wszystkie `XXX` (placeholdery: `G-XXXXXXXXXX`, `mktemp …XXXXX`, `androidx.XXX`).

| capability | linie | surowo | stuby | XXX | po korekcie | /1k |
| --- | --- | --- | --- | --- | --- | --- |
| card-browser | 25 516 | 49 | 1 | 0 | 48 | **1.88** |
| scheduling | 11 054 | 19 | 0 | 0 | 19 | **1.72** |
| engine | 17 015 | 38 | 11 | 0 | 27 | **1.59** |
| storage-profiles | 17 735 | 25 | 0 | 0 | 25 | 1.41 |
| deck-picker | 18 884 | 26 | 1 | 0 | 25 | 1.32 |
| widgets | 6 134 | 8 | 0 | 0 | 8 | 1.30 |
| sync | 6 420 | 9 | 2 | 0 | 7 | 1.09 |
| integrations | 9 627 | 9 | 1 | 0 | 8 | 0.83 |
| foundations | 87 223 | 71 | 2 | 0 | 69 | 0.79 |
| settings | 16 077 | 12 | 0 | 0 | 12 | 0.75 |
| note-editor | 35 532 | 26 | 0 | 0 | 26 | 0.73 |
| review | 39 559 | 44 | 16 | 0 | 28 | 0.71 |
| telemetry | 5 010 | 9 | 1 | 5 | 3 | 0.60 |
| reminders | 11 162 | 6 | 0 | 0 | 6 | 0.54 |
| platform | 27 696 | 23 | 3 | 6 | 14 | 0.51 |
| note-types | 14 577 | 7 | 0 | 0 | 7 | 0.48 |
| import-export | 8 163 | 3 | 0 | 0 | 3 | 0.37 |
| docs | 12 629 | 6 | 0 | 3 | 3 | 0.24 |

Pliki z największą liczbą (evidence, bez czytania treści): `DeckPickerViewModel.kt` 11, `AnkiDroidApp.kt` 9, `DeckPicker.kt` 8, `libanki/.../sched/Scheduler.kt` 7, `CardBrowserViewModelTest.kt` 6, `Decks.kt` 5, `CustomStudyDialog.kt` 5, `CardBrowserViewModel.kt` 5. Gęstość jest niska w całym repo (< 2/1k) — sygnał słaby, przydatny tylko do rozstrzygania remisów (inference).

## Mechanical signals

- **Boty i automaty (reguła 7):** 504 PR wykluczone (dependabot 350, `mikehardy-machineaccount` 153 = synchronizacja Crowdin, `nightduck-bot` 1) i 20 PR ludzkich, których commity są wyłącznie bot/mass/version-bump. Z recenzji/komentarzy wykluczono `github-actions`, `welcome`, `dependabot` i **`copilot-pull-request-reviewer` (47 recenzji AI)**.
- **Spillover jednego reverta (reguła 12):** revert libanki `defaultsForAdding` dotyka engine, foundations, integrations, note-editor, review, settings — liczony jako zdarzenie engine; w pozostałych to spillover. 7 commitów revertu IO to jedno zdarzenie (jeden PR), nie 7.
- **Poprawki wewnątrz jednego PR:** `Fix fullscreen JS API compile regression` + `…branch compile regression` (mixelas, 2026-10-01) to commity-fixupy w jednym PR z niewyczyszczoną historią, nie regresja na `main`.
- **Reverty podbić Kotlina i obejście codecov (reguła 5):** iteracja przy aktualizacji zależności/CI — sposób pracy, nie zepsuta capability.
- **Pary re-fix na plikach-węzłach:** 427 z 475 par deck-picker pochodzi z `DeckPicker.kt` (135 PR dotyka pliku). To głównie koncentracja zmian w jednym pliku, nie dowód 475 drugich podejść; prawdziwe drugie podejścia to wymieniona seria `restore` (7 fixów).
- **Zamknięte bez merge w sync/integrations (reguła 4):** wspólna przyczyna to sezon zgłoszeń GSoC i duplikaty PR dla tych samych „good first issue” (2026Q1: 119 zamkniętych). Nie traktować jako ryzyka capability.
- **Fala `code-scan` (wiedza od użytkownika + evidence):** 349 issues, **wszystkie z 2026-11**, 334 otwarte; autorzy criticalAY 210, david-allison 126, Ratnesh5 13; 192 mają też `Needs Triage` (formularz bug). To wyniki zautomatyzowanego przeglądu/AI, liczone osobno. Rozkład (storage-profiles 45, card-browser 44, note-editor 44, foundations 32, engine 31, deck-picker 21, import-export 18; 103 bez przypisania) pokazuje, **gdzie skierowano kampanię skanowania**, a nie gdzie użytkownicy mają problemy.
- **Edge-to-edge:** 44 issues w 2026Q3 to zadania zespołu przy migracji platformowej (1 bug użytkownika), nie fala błędów.
- **Etykieta `Strings`** (148 PR) oznacza „PR zmienia stringi” — usunięta z mapy etykiet, żeby nie pompować foundations.
- **Wzrost PR w 2026Q4 (reguła 4):** wspólna przyczyna z falą commitów `Assisted-by` (kontrakt) — więcej, drobniejszych PR; liczby PR między kwartałami nie są porównywalne.
- **Słownictwo tytułów** przypisuje issue/PR do kilku capability naraz (np. „dialog/ui/theme” → foundations, „editor” → note-editor) — liczby issues per capability to górna granica (inference). Znana luka kontraktu: `CustomStudyDialogTest.kt` wpada do foundations zamiast scheduling (PR-y scheduling nieco zaniżone).

## Unknowns

- **Błędy produkcyjne (unknown):** aplikacja wysyła raporty ACRA na `https://ankidroid.org/acra/report` (`AnkiDroid/build.gradle.kts:119`) i opcjonalną analitykę GA4 — ich zawartość jest poza zakresem i poza repo; częstotliwość awarii per capability nieznana.
- **Kanały dyskusji poza GitHubem (unknown):** forum, Discord, grupy GSoC, recenzje w Play Store — nie badane. Zewnętrzni konsumenci `api`/JS API (integrations) dyskutują gdzie indziej (reguła 10).
- **Treść PR i issues (unknown):** nie czytano body/komentarzy, więc związek przyczynowy (np. revert IO ↔ #19678/#19679, seria `restore` ↔ bottom nav) to inference.
- **Recenzje wspierane AI (unknown):** `AI_POLICY.md` dopuszcza komentarze review przygotowane z AI na kontach ludzi — nie da się ich odróżnić; liczone jako ludzkie.
- **Gałąź stable (unknown):** cherry-picki i 2 reverty Kotlina trafiają na gałęzie poza `main`; nie analizowano historii gałęzi release.
- **27% issues i 67 PR bez przypisania** (głównie zamknięte PR nowych osób i code-scan o UI/scrollbarze).

Polecenia (wszystkie tylko do odczytu): `gh pr list --repo ankidroid/Anki-Android --state all --search "created:A..B" --limit 100 --json number,title,createdAt,mergedAt,closedAt,state,author,mergeCommit,labels,additions,deletions,changedFiles,reviews,comments,isDraft` (tygodnie, przy ≥100 doby); to samo z `merged:… created:<2025-11-29`; `gh issue list --repo ankidroid/Anki-Android --state all --search "created:A..B" --limit 100 --json number,title,labels,createdAt,closedAt,state,stateReason,author` (2 tygodnie); `gh issue list --state open --label Bug`; `gh api --method GET search/issues` (total_count); `gh api --method GET --paginate repos/ankidroid/Anki-Android/labels`; `git log --since='12 months ago' -i -E --grep='introduced in|regressed|This reverts commit|…'`; `git ls-files`, `git grep -c` (kontrola); `rg -c / rg -o 'TODO|FIXME|HACK|XXX'`, `rg -o 'TODO\('`; `python3 -I` na `.work/commits.tsv`, `commit-files.tsv`, `head-files.tsv`, `attribute.py cap`. Surowe dane: `context/map/.work/gh/`, `context/map/.work/discussion-*`.
