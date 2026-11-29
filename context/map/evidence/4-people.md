# Evidence: people

**Źródło:** autorstwo w historii git, pogrupowane per capability. Okno `commit_date` 2025-11-29..2026-11-27; tylko commity `status == counted` z `.work/commits.tsv` (3498) i tylko wiersze bez szumu z `.work/commit-files.tsv`; capability = kolumna `capability` (atrybucja wspólna, `attribute.py`). Commit liczy się raz dla każdej capability, którą dotyka (bez „dominującej”). Surowe wyniki: `context/map/.work/people-*`.

- **humans_in_window:** 120 nazw `%aN` → **113 osób** po scaleniu 7 oczywistych duplikatów (weryfikacja prywatnie po e-mailu: `ColbyCabrera`/`colbycabrera`, `Shaan Narendran`/`ShaanNarendran`, `SanjaySargam`/`sanjaysargam`, `LUwUcifer`/`luwucifer`, `Ayush Patel`/`Ayush-Patel-56`, `DoomsCoder`/`invo-coder19`, `Vivek Dubey`/`vivek41-glitch`). Repo nie ma śledzonego `.mailmap`, `CODEOWNERS` ani `MAINTAINERS`. `evidence`
- **Baseline zespołu (reguła 6):** duży zespół open source z małym rdzeniem. Najaktywniejszy autor (David Allison) ma 57% commitów, 3 osoby pokrywają 80% (n80 = 3), top 5 to 86%, efektywna liczba autorów (1/HHI) to 2,8. Rozkład: 6 osób ≥ 50 commitów, 9 osób 10–49, 48 osób 2–9, 50 osób z 1 commitem. Poza 6-osobowym rdzeniem jest 437 commitów (12,5%). W ostatnich 90 dniach (od 2026-08-29) aktywnych było 45 osób. `evidence`
- **Udział rośnie w czasie:** top-1 miał 48% w H1 (do 2026-05-31, 1140 commitów) i 62% w H2 (2358 commitów). Tempo wzrosło z ~143 commitów/mies. (2026Q1) do ~700/mies. (2026Q4), równolegle z commitami z trailerem `Assisted-by` (sekcja Agent co-authorship). `evidence`; zatem w H2 liczba commitów gorzej przybliża ilość pracy. `inference`
- **Filtry:** boty, version-bump, commit kursu i commity masowe wykluczono zgodnie z kontraktem. „Focused” = commity dotykające ≤ 3 capabilities; na nich oparto grupy tematów, żeby nie przypisywać kampanii (zmiany nazw `PREF_`/`ARG_`, przenosiny motywów, SPDX) do tematu capability. Commity cross-cutting (> 3 capabilities) są raportowane osobno.
- **Obszary (17):** wszystkie capabilities o krytyczności high/medium; top 5 według zmian (foundations, review, card-browser, platform, note-editor) już się w nich mieści, a `docs` (low) pominięto.
  - high: review (rdzeń wartości, zapis odpowiedzi), scheduling (terminy), deck-picker (tworzenie/usuwanie talii), card-browser (zmiany masowe), note-editor (tworzenie notatek i mediów), note-types (zmiany schematu, full sync), sync (konto AnkiWeb, dane poza urządzeniem), import-export (pliki z zewnątrz), storage-profiles (pliki kolekcji), integrations (publiczne API/JS API), engine (cały przepływ danych), platform (CI, publikacja w Google Play), foundations (wspólne fundamenty).
  - medium: reminders (alarmy/receivery), widgets (eksportowane providery), settings (konfiguracja użytkownika), telemetry (dane poza urządzeniem).

## People per capability

Podsumowanie (wszystkie commity capability; „Aktywni 90 d” = różni autorzy od 2026-08-29):

| Capability | Kryt. | Commity | w tym > 3 cap. | Autorzy | Top-1 | Top-2 | n80 | Aktywni 90 d |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| review | high | 498 | 97 | 40 | David Allison 48% | Brayan Oliveira 32% | 3 | 14 |
| scheduling | high | 259 | 84 | 26 | David Allison 58% | lukstbit 10%, Ashish Yadav 10% | 4 | 14 |
| deck-picker | high | 398 | 108 | 34 | David Allison 55% | Ashish Yadav 15% | 4 | 15 |
| card-browser | high | 447 | 87 | 33 | David Allison 72% | Ashish Yadav 7% | 3 | 11 |
| note-editor | high | 410 | 101 | 37 | David Allison 60% | Ashish Yadav 16% | 3 | 13 |
| note-types | high | 227 | 78 | 25 | David Allison 50% | Ashish Yadav 14%, Brayan Oliveira 14% | 4 | 10 |
| sync | high | 117 | 39 | 19 | David Allison 56% | Brayan Oliveira 10% | 4 | 8 |
| import-export | high | 177 | 53 | 28 | David Allison 54% | Ashish Yadav 19% | 4 | 15 |
| storage-profiles | high | 287 | 84 | 19 | David Allison 48% | Ashish Yadav 30% | 3 | 11 |
| integrations | high | 131 | 39 | 20 | David Allison 66% | Ashish Yadav 9% | 3 | 9 |
| engine | high | 159 | 39 | 24 | David Allison 73% | Arthur Milchior 4%, Ashish Yadav 4% | 3 | 11 |
| platform | high | 508 | 40 | 31 | David Allison 69% | Ashish Yadav 13% | 2 | 15 |
| foundations | high | 1285 | 188 | 64 | David Allison 59% | Brayan Oliveira 13% | 3 | 22 |
| reminders | medium | 203 | 58 | 13 | David Allison 49% | Song Eric Yu Li 34% | 2 | 8 |
| widgets | medium | 131 | 42 | 12 | David Allison 46% | Ashish Yadav 38% | 2 | 6 |
| settings | medium | 330 | 88 | 24 | David Allison 43% | Brayan Oliveira 28% | 4 | 12 |
| telemetry | medium | 91 | 28 | 7 | David Allison 53% | Ashish Yadav 37% | 2 | 5 |

Osoby i grupy tematów (z tematów commitów i dotykanych ścieżek; okres = pierwszy–ostatni miesiąc w danej capability). `evidence` dla liczb, `inference` dla etykiet grup:

| Capability | Osoba | Commity (udział) | Okres | Grupy tematów |
| --- | --- | --- | --- | --- |
| review | David Allison | 241 (48%) | 2025-12–2026-11 | legacy `Reviewer`/`AbstractFlashcardViewer` (edge-to-edge, gesty potrząśnięcia, MathJax pod Anki 26.09, rozróżnienie błędów JS API i błędów mediów), wykrywanie głosów TTS, ekran congrats przeniesiony do ViewModel (2026-11), whiteboard (gładkie krzywe, migotanie na Samsung/OnePlus), niestabilne testy previewera; lider w H2 (65%) |
| review | Brayan Oliveira | 157 (32%) | 2025-11–2026-11 | nowy study screen (`ui/windows/reviewer`, scope `study-screen` ×45): type-in answer, timer, keep screen on, przyciski odpowiedzi (`AnswerAreaView` w Compose, kolory motywu), previewery (template previewer, zmienne CSS motywu), menu whiteboard, `AnkiServer` → `PostRequestBridge`; lider w H1 (57%) |
| review | Ashish Yadav | 38 (8%) | 2026-03–2026-11 | głównie poprawki (45% fix): whiteboard (potrząśnięcie, kolor pędzla), głosy TTS (kody locale, wiele silników), audio i ostrzeżenia mediów w previewerze, wycieki nagrań check-pronunciation, custom study po process death |
| review | Arthur Milchior | 6 (1%) | 2026-10–2026-11 | model skrótów klawiszowych (`Binding`, walidacja Unicode) |
| scheduling | David Allison | 150 (58%) | 2025-12–2026-11 | custom study (walidacja, asynchroniczne menu, stan ładowania, puste i ukryte talie), study options, deck options (czekanie na zapis przed zamknięciem), set due date, sprawdzanie bazy dla niespójnych kolekcji |
| scheduling | lukstbit | 26 (10%) | 2025-12–2026-10 | nowy ekran opcji filtered deck (2026-03/04: implementacja, walidacja nazwy i limitu, discard changes, „Show excluded cards”), `CustomStudyDialog` na ViewBinding, `DeckSelectionDialog` na fragment result API, edge-to-edge; w H1 27% capability |
| scheduling | Ashish Yadav | 25 (10%) | 2026-04–2026-11 | `StudyOptionsViewModel`, akcje panelu study options na właściwej talii, stan custom study po recreation/process death, screen views w analytics dla dialogów |
| scheduling | Brayan Oliveira | 15 (6%) | 2025-12–2026-11 | strony deck options, statistics, card info (`PageFragment`, destynacje), host set due date, motyw |
| deck-picker | David Allison | 219 (55%) | 2025-11–2026-11 | logika `DeckPicker` przeniesiona do `DeckPickerViewModel` (automatyczny sync, filtry talii), odporność na błędy (context menu, odczyt filtrów), potwierdzenia importu w DeckPicker, błędy startu, przeniesienie testów na JVM |
| deck-picker | Ashish Yadav | 59 (15%) | 2025-12–2026-11 | crash zamieniony na komunikat (wybór talii, empty cards, tworzenie talii), zachowanie zwinięcia, opróżnianie filtered deck, piętrzące się dialogi „storage full”, przenosiny dialogów do `:anki-common`/`:common:android` |
| deck-picker | Brayan Oliveira | 24 (6%) | 2025-12–2026-11 | motyw (DayNight, E-ink), bottom nav (wyszukiwanie, ikony), FAB extended, screenshot test |
| deck-picker | Shaan Narendran | 18 (5%) | 2025-12–2026-11 | bottom navigation (`BottomNavActivity`/`BottomNavController`, „More”, skróty klawiszowe, insets, chowanie przy scrollu), linie drzewa talii |
| card-browser | David Allison | 322 (72%) | 2025-12–2026-11 | wyszukiwanie (historia, retry, callbacki przy starcie), podgląd notatek, kolumny, `IdsFile`, przeniesienie do modułu `:feature:browse` (2026-11, w toku), screenshoty, testy na JVM |
| card-browser | Ashish Yadav | 32 (7%) | 2026-05–2026-11 | search view (wyszukiwanie bez końca po starcie, process death, RTL zapisanych wyszukiwań), postęp kolumn i find/replace, szerokość panelu edytora na tablecie, scrollbar |
| card-browser | lukstbit | 20 (4%) | 2025-12–2026-10 | dialog find & replace (włączony produkcyjnie 2026-05), ikony menu multi-select, edge-to-edge edytora wyglądu |
| card-browser | Shaan Narendran | 11 (2%) | 2025-12–2026-11 | wydzielenie `CardBrowserFragment` (2026-05), browser osadzony w bottom nav |
| note-editor | David Allison | 245 (60%) | 2025-11–2026-11 | tagi (dialog, zmiana nazwy, wejście Unicode: grecki, japoński, odświeżanie), `NoteEditorFragment`, image occlusion, multimedia, manage tags |
| note-editor | Ashish Yadav | 64 (16%) | 2025-12–2026-11 | nagrywanie audio (`AudioRecordingViewModel`, inline recorder card, porządki w nagraniach), wklejanie mediów (animowane obrazy, audio, wideo, SVG), wyścigi przy zapisie (czekanie na import mediów, blokada podwójnego Save), instant editor |
| note-editor | Brayan Oliveira | 26 (6%) | 2025-12–2026-11 | motyw edytora (E-ink, kolory toolbara), wydajność widoków audio |
| note-editor | Hari Srinivasan | 8 (2%) | 2025-12–2026-03 | UI `NoteEditor` |
| note-types | David Allison | 113 (50%) | 2025-12–2026-11 | card template editor (mapowanie usunięć na ordinale w bazie, podgląd usunięć, zachowanie stanu przy błędzie zapisu, zmiana kolejności card types), cykl życia insert field, change note type, testy na JVM |
| note-types | Ashish Yadav | 32 (14%) | 2025-12–2026-11 | zapis zmian card types jednym update, liczenie kart tworzonych przez nowy card type, dialog pól po recreation, manage note types w ViewModel z postępem, układ change note type |
| note-types | Brayan Oliveira | 32 (14%) | 2025-11–2026-11 | template previewer (fallback i puste karty cloze), manage notetypes (material app bar, FAB), screenshot testy |
| note-types | lukstbit | 11 (5%) | 2026-04–2026-10 | edge-to-edge `CardTemplateEditor`/`NoteTypeFieldEditor`/`ManageNotetypes`, RTL |
| sync | David Allison | 66 (56%) | 2025-12–2026-10 | worker synchronizacji (pełny upload/download w tle, powtórzone próby, rate limit), sieci z limitem danych (media, one-way sync), intent `DO_SYNC`, dialogi błędów |
| sync | Brayan Oliveira | 12 (10%) | 2026-05–2026-11 | ekran logowania (postęp z ViewModel, anulowanie, zachowanie wyników) |
| sync | Ashish Yadav | 9 (8%) | 2026-04–2026-11 | ekran konta (`AccountActivity`, edge-to-edge), blokada profilu dla pracy w tle, podsumowanie sprawdzania bazy |
| sync | Soumya Ranjan Nanda | 5 (4%) | 2026-10 | dialog „collection too large” (lokalizowane błędy) |
| import-export | David Allison | 96 (54%) | 2025-11–2026-11 | przepływ importu (podpowiedzi MIME kontra nazwa pliku, wątek w tle, wspólna obsługa importu plików, zachowanie i odtwarzanie dialogów), pobieranie shared decks (duplikaty, nakładające się pobrania), eksport |
| import-export | Ashish Yadav | 33 (19%) | 2026-04–2026-11 | ekran pobierania shared decks (ViewModel, Compose, prędkość i czas do końca, logowanie AnkiWeb, fallback DownloadManager), wybór talii przy eksporcie, import bez dostępu do External Storage |
| import-export | lukstbit | 7 (4%) | 2025-12–2026-10 | eksport (asynchroniczny ExportReady, udostępnianie eksportu tekstowego), metody wyszukiwania backendu |
| import-export | SanjaySargam | 6 (3%) | 2025-12–2026-10 | shared decks: rate limit prowadzi do logowania AnkiWeb, `DownloadOutcome` |
| storage-profiles | David Allison | 139 (48%) | 2025-11–2026-11 | start aplikacji (`StartupErrors`, `FatalInitializationError`, odroczona decyzja o storage, gdy publiczny storage jest niedostępny), uprawnienia, manage space, media check, backupy, obejścia |
| storage-profiles | Ashish Yadav | 87 (30%) | 2025-12–2026-11 | wiele profili (przełączanie, przygotowanie profilu przed przełączeniem, przypomnienia i MetaDB per profil, katalogi profili), ekran introduction, sprawdzanie bazy, układ ekranu uprawnień |
| storage-profiles | Song Eric Yu Li | 25 (9%) | 2026-01–2026-09 | uprawnienie do powiadomień (przed Androidem 13, ustawienia systemu), `PermissionsBottomSheet` |
| storage-profiles | Brayan Oliveira | 11 (4%) | 2026-08–2026-11 | edge-to-edge (uprawnienia, preferencje), usunięcie flavoru „amazon” |
| integrations | David Allison | 87 (66%) | 2025-11–2026-11 | `IntentHandler` (import z intentów), ContentProvider i biblioteka `api` (`Card.getContentUri`, ponowne użycie mediów przy imporcie), add-ony (rozpakowanie archiwów), JS API |
| integrations | Ashish Yadav | 12 (9%) | 2026-05–2026-11 | poprawki API (`apiHostSpecVersion`, opis talii przy insert), kierowanie storage do aktywnego profilu |
| integrations | Song Eric Yu Li | 7 (5%) | 2026-07–2026-09 | receiver schowka |
| integrations | mixelas | 4 (3%) | 2026-10 | JS API: tryb pełnoekranowy reviewera |
| engine | David Allison | 116 (73%) | 2025-12–2026-11 | API libanki (undo/redo available, testy tagów Unicode, powiadomienia `ChangeManager` przy anulowaniu), `CollectionManager`/`CollectionLease`, `withClosedCollection`, backend, observability, testutils |
| engine | Arthur Milchior | 7 (4%) | 2026-04–2026-11 | typowany `Deck` (wrapper JSONObject, legacy deck options) |
| engine | Ashish Yadav | 7 (4%) | 2025-12–2026-11 | zdublowane subskrypcje `ChangeManager`, przeniesienie `DeckUtils` |
| engine | lukstbit | 3 (2%) | 2025-12–2026-10 | `tr()` dla stringów backendu w Compose, metody wyszukiwania |
| platform | David Allison | 351 (69%) | 2025-12–2026-11 | workflowy CI, Gradle/AGP/targetSdk, własne reguły lint, JaCoCo i coverage, podbicia backendu, `release.sh` |
| platform | Ashish Yadav | 64 (13%) | 2026-03–2026-11 | CI emulatora i smoke test wydania, włączenie Compose, screenshot-diff, przenosiny modułów |
| platform | Mike Hardy | 33 (6%) | 2025-12–2026-10 | proces wydań (serie alpha, `release.sh`, changelog), aktualizacje zależności, AGP 9, hooki pre-commit, sprawdzanie urządzenia przed connected tests |
| platform | Brayan Oliveira | 18 (4%) | 2026-01–2026-11 | narzędzia do screenshot testów |
| foundations | David Allison | 756 (59%) | 2025-11–2026-11 | wspólne utils i test fixtures, `AnkiDroidApp`, Compose UI kit, dialogi, kampania modularyzacji (`:common:android`, `:anki-common`) |
| foundations | Brayan Oliveira | 168 (13%) | 2025-12–2026-11 | system motywów (`theme_*.xml`, scalenie Light/Dark w DayNight, E-ink), WebView i lokalny serwer |
| foundations | Ashish Yadav | 148 (12%) | 2025-12–2026-11 | `AnkiDroidApp`/`AnkiActivity`/`CoroutineHelpers`, dialogi postępu, dialogi Compose, wydzielenia do `:common:android` |
| foundations | lukstbit | 37 (3%) | 2025-12–2026-10 | dialogi, edge-to-edge, i18n |
| reminders | David Allison | 99 (49%) | 2025-12–2026-11 | testy przypomnień (zmiana dnia, logi, coverage), cykl życia UI, `Config.rolloverHour` |
| reminders | Song Eric Yu Li | 70 (34%) | 2026-01–2026-11 | funkcja review reminders: threshold filters i migracja schematu, receivery powiadomień (`BadParcelableException`), RTL, wydzielenie stringów, ekran troubleshooting, `docs/review_reminders` |
| reminders | Ashish Yadav | 13 (6%) | 2026-05–2026-11 | `AlarmManagement` przeniesiony do `:common:android`, czyszczenie przypomnień przy zmianie profilu |
| reminders | Brayan Oliveira | 9 (4%) | 2026-08–2026-11 | E-ink w dialogach |
| widgets | David Allison | 60 (46%) | 2025-12–2026-11 | przenosiny kodu, zasobów i testów do modułu `:widgets`, null-safety `AppWidgetManager` (lint) |
| widgets | Ashish Yadav | 50 (38%) | 2026-05–2026-11 | widżety Card Analysis i listy talii (dopasowanie do rozmiarów, narożniki, RemoteViews per rozmiar, screenshoty), ekrany konfiguracji przeniesione do `:widgets`, analytics widżetów; top-1 wśród commitów focused (43%) |
| widgets | lukstbit | 8 (6%) | 2026-05–2026-10 | edge-to-edge w konfiguracji widżetów, wyrównanie liczników |
| widgets | DoomsCoder | 3 (2%) | 2026-04 | zdarzenia zmiany rozmiaru, przywracanie alarmów po starcie |
| settings | David Allison | 141 (43%) | 2025-11–2026-11 | ekrany preferencji, przenosiny helperów do modułów common, developer options (search tools), źródła ikon (docs), testy na JVM |
| settings | Brayan Oliveira | 93 (28%) | 2025-12–2026-11 | typowane API `Prefs` (enumPref, delegaty, hook testowy), controls (AxisPicker, bindingi), ustawienia reviewera w Compose (przyciski odpowiedzi), motywy (E-ink, opcja deweloperska Material You); lider w H1 (42%) |
| settings | Song Eric Yu Li | 20 (6%) | 2026-01–2026-10 | wejście do przypomnień z ustawień, wydzielenie stringów |
| settings | Ratnesh5 | 16 (5%) | 2026-09–2026-11 | ekran timebox (stepper w Compose, zapis limitu), `PreferenceCards` |
| telemetry | David Allison | 48 (53%) | 2025-12–2026-11 | crash reporting (usuwanie PII, błędy fatalne, format ANR trace, cykliczne przyczyny), dialog zgody na analytics |
| telemetry | Ashish Yadav | 34 (37%) | 2026-04–2026-10 | analytics (typowane eventy, kategorie, install id poza polem action, kategoria Widget), logowanie SLF4J, `runCatchingWithLog` |

Uwagi:
- lukstbit nie używa prefiksów conventional commits, więc typ jego commitów to „other”. Jego grupy tematów pochodzą z tematów commitów i ścieżek. Część jego commitów to kampania licencji i nagłówków (SPDX, cross-cutting). `evidence`
- Ashish Yadav ma wysoki udział poprawek w kilku capabilities (card-browser 53%, note-types 50%, scheduling 48%, review 45%, deck-picker 42%). Wynika to z serii „crash → komunikat”, „stan po process death/recreation”. `evidence`; wskazuje to na wiedzę o przypadkach brzegowych cyklu życia. `inference`

## Concentration

**Baseline:** 113 osób, top-1 = 57% wszystkich commitów, efektywnie 2,8 autora. Skoro David Allison jest top-1 we wszystkich 17 obszarach (w widgets tylko wśród wszystkich commitów), „zależność od jednej osoby” jest cechą całego repo. To wspólna przyczyna (reguła 4), a nie ryzyko pojedynczej capability. **Kryterium koncentracji:** top-1 > 50% commitów capability **i** ≥ 10 pp ponad jego udział w całym zespole (≥ 67%, ×1,17).

| Capability | Top-1 | × vs 57% | 2. osoba | Efekt. autorzy | Top-1 H1 → H2 | Ocena |
| --- | --- | --- | --- | --- | --- | --- |
| engine | 73% | 1,28 | 4% | 1,9 | 58% → 80% | **skoncentrowana** `evidence`; drugiej osoby z wiedzą o cyklu życia kolekcji brak (≤ 7 commitów) |
| card-browser | 72% | 1,26 | 7% | 1,9 | 73% → 71% | **skoncentrowana**, stabilnie w obu połówkach, więc nie jest to artefakt tempa w H2 `evidence` |
| platform | 69% | 1,21 | 13% | 2,0 | 67% → 70% | skoncentrowana, ale **mechaniczna** (reguła 4: CI, lint i build prowadzi jedna osoba; część to podbicia zależności i backendu); proces wydań ma osobną osobę (Mike Hardy) |
| integrations | 66% | 1,16 | 9% | 2,2 | 39% → 72% | na granicy (+9 pp); w H2 rośnie `evidence` |
| note-editor, foundations, scheduling, sync, deck-picker, import-export | 54–60% | 0,95–1,05 | 10–19% | 2,6–3,0 | — | na poziomie baseline |
| telemetry | 53% | 0,92 | 37% | 2,4 | 59% → 51% | baseline dla top-1, ale tylko 7 autorów; 2 osoby = 90% |
| note-types | 50% | 0,87 | 14% + 14% | 3,4 | 45% → 53% | szerzej niż baseline |
| reminders | 49% | 0,86 | 34% | 2,8 | 42% → 51% | **para**: David Allison + Song Eric Yu Li = 83%; 13 autorów; poza rdzeniem tylko 3% commitów |
| review | 48% | 0,85 | 32% | 2,9 | 24% → 65% (top-1 w H1: Brayan Oliveira 57%) | para; wiodący autor zmienił się między połówkami |
| storage-profiles | 48% | 0,85 | 30% | 3,0 | 38% → 52% | para: David Allison + Ashish Yadav = 78% |
| widgets | 46% | 0,80 | 38% | 2,8 | 33% → 49% | para: 84%; wśród commitów focused top-1 to Ashish Yadav (43%) |
| settings | 43% | 0,75 | 28% | 3,7 | Brayan Oliveira 42% w H1 → David Allison 50% w H2 | najszerzej rozłożona |

Drugie osoby wyraźnie ponad swój udział w zespole. Ich wiedza tematyczna jest skupiona, choć nie są top-1 `evidence`:
- Song Eric Yu Li: 3,1% całości, 34% reminders (×11).
- Brayan Oliveira: 10,5% całości, 32% review i 28% settings (×3,0 i ×2,7).
- Ashish Yadav: 13,2% całości, 38% widgets, 37% telemetry i 30% storage-profiles (×2,3–2,9).
- lukstbit: 2,3% całości, 27% scheduling w H1 (nowy ekran filtered deck).

Udział osób spoza 6-osobowego rdzenia: najwyższy w deck-picker i sync (19%), engine (18%), import-export (17%), najniższy w telemetry i reminders (3%), platform (6%), widgets i storage-profiles (7%). `evidence`

## Agent co-authorship

- **Trailery agentów `Co-authored-by` (definicja kontraktu):** 2 policzone commity (`Cursor`, oba od Mike Hardy: `b4a63d6996` w platform, `c9e21898d7` w 7 capabilities). W każdej capability to ≤ 1% (platform 2/508, a deck-picker, foundations, integrations, review, scheduling, storage-profiles po 1). Commity zostają przypisane do człowieka. `evidence`
- **Trailer `Assisted-by:` (dodatkowy przebieg git log; wymagany przez `AI_POLICY.md`, sekcja Disclosure):** **2062 z 3498 (59%)** policzonych commitów. Rodziny narzędzi: GPT/Codex 1088, Claude 1015, Gemini 4, Copilot 1 (część commitów ma oba). Trailer stosuje 27 autorów. `evidence`
- Trend per kwartał: 2025Q4 0/201, 2026Q1 8/429 (2%), 2026Q2 213/670 (32%), 2026Q3 594/829 (72%), 2026Q4 1247/1369 (91%). `evidence`
- Per autor: David Allison 75%, Ashish Yadav 60%, Brayan Oliveira 41%, Song Eric Yu Li 39%, Arthur Milchior 90%, Mike Hardy 25%, lukstbit 0%. `evidence`

| Capability | Assisted-by | Capability | Assisted-by |
| --- | --- | --- | --- |
| platform | 67% (339/508) | sync | 60% (70/117) |
| widgets | 67% (88/131) | engine | 59% (94/159) |
| integrations | 66% (87/131) | scheduling | 59% (152/259) |
| deck-picker | 64% (256/398) | storage-profiles | 59% (168/287) |
| foundations | 64% (823/1285) | note-editor | 57% (232/410) |
| reminders | 64% (130/203) | telemetry | 57% (52/91) |
| import-export | 63% (112/177) | card-browser | 54% (243/447) |
| note-types | 50% (114/227) | review | 53% (263/498) |
| settings | 48% (160/330) | docs | 45% (22/49) |

- Interpretacja: według briefu i reguły 7 to commity ludzi, którzy sterowali zmianą, więc nie filtrujemy ich. Gwałtowny wzrost od 2026Q2 zbiega się jednak ze wzrostem tempa i udziału top-1, więc liczby commitów z H2 są „drobniejsze” niż z H1. `inference`
- `Assisted-by` to deklaracja autora. 0% u danej osoby nie dowodzi, że nie używała narzędzi AI. `unknown`
- Ludzkie `Co-authored-by`: 92 policzone commity, w tym David Allison jako współautor w 65 commitach innych osób (np. kończenie PR kontrybutorów); vinay-singh-dev w 6 (głównie note-types). `evidence`; charakter współpracy (pairing, przejęcie, poprawki przy squash) jest `unknown`.

## Implications

**Kto recenzuje** (opcjonalnie, `gh` tylko do odczytu na `ankidroid/Anki-Android`; próbka 150 ostatnich zmergowanych PR, scalonych 2026-11-10..2026-11-28): 126 PR od ludzi z 10 autorów, **każdy** z co najmniej jedną recenzją osoby innej niż autor, 60 z dwiema i 4 z trzema. Recenzują: David Allison (86 PR), Ashish Yadav (56), Brayan Oliveira (48), Mike Hardy (20). Merge robią: David Allison 63, Brayan Oliveira 42, Ashish Yadav 33, Mike Hardy 5, SanjaySargam 4. `evidence`; ta piątka to faktyczna grupa maintainerów. `inference`

| Przed zmianą typu… | Zapytaj (wiedza z commitów) | Recenzent w próbce gh | Do przeczytania |
| --- | --- | --- | --- |
| nowy study screen, przyciski odpowiedzi, previewery | Brayan Oliveira | David Allison, Ashish Yadav | PR #23317 (przyciski odpowiedzi w Compose) |
| legacy Reviewer, TTS, whiteboard, congrats | David Allison; przypadki brzegowe whiteboard/TTS/mediów: Ashish Yadav | David Allison | seria `refactor(congrats)` z 2026-11-22 (np. `55dc4e1b3c`) |
| custom study, study options, deck options | David Allison; `StudyOptionsViewModel` i process death: Ashish Yadav | David Allison | seria `fix(custom-study)` z 2026-10-25 |
| ekran opcji filtered deck | lukstbit (autor nowej implementacji) | — | PR #19669 |
| wyszukiwanie w card browser, moduł `:feature:browse` | David Allison (migracja w toku 2026-11); find & replace: lukstbit | David Allison, Ashish Yadav, Brayan Oliveira | seria `fix(browser)` z 2026-11-25 |
| tagi w edytorze notatek | David Allison | Ashish Yadav, David Allison | seria `fix(tags)` z 2026-11-24 |
| media, nagrywanie, zapis notatki | Ashish Yadav | Ashish Yadav, David Allison | seria `fix(note-editor)` z 2026-11-21 |
| card templates, schemat note type | David Allison (usunięcia i ordinale), Ashish Yadav (zapis), Brayan Oliveira (previewer) | David Allison | PR #22681 |
| worker sync, sieci z limitem danych | David Allison; logowanie: Brayan Oliveira | David Allison | PR #22273 |
| import plików, shared decks | David Allison (import), Ashish Yadav i SanjaySargam (shared decks) | David Allison | seria `fix(import)` z 2026-10-29 |
| profile, decyzja o storage przy starcie | Ashish Yadav (profile), David Allison (start i storage) | David Allison, Brayan Oliveira | PR #22872, PR #22759 |
| review reminders (w tym schemat) | Song Eric Yu Li | David Allison | PR #19156 (threshold filters i migracja schematu) |
| widżety | Ashish Yadav; struktura modułu `:widgets`: David Allison | David Allison | seria `fix(widgets)` z 2026-11-13..21 |
| ustawienia i API `Prefs` | Brayan Oliveira; timebox: Ratnesh5 | David Allison, Ashish Yadav | seria `refactor(prefs)` z 2026-11-11 |
| crash reporting (PII), analytics | David Allison (crash, PII), Ashish Yadav (analytics) | Ashish Yadav, David Allison | PR #22683 |
| engine i cykl życia kolekcji | David Allison (praktycznie jedyny); typowany `Deck`: Arthur Milchior | Ashish Yadav, Brayan Oliveira | — |
| wydanie, zależności, CI | Mike Hardy (wydania, zależności), David Allison (CI, lint), Ashish Yadav (CI emulatora) | Ashish Yadav, David Allison | — |
| publiczne API i JS API | David Allison; tryb pełnoekranowy JS API: mixelas | — | — |

Wnioski:
- W engine i card-browser warto zaplanować przegląd wiedzy z David Allison przed większą zmianą. Tylko tam koncentracja jest wyraźnie ponad baseline, a druga osoba ma ≤ 7%. W pozostałych obszarach wiedza jest rozłożona jak w całym zespole lub szerzej (pary). `inference`
- Recenzja jest rozłożona szerzej niż autorstwo: w engine recenzowali głównie Ashish Yadav i Brayan Oliveira, choć commity są niemal wyłącznie Davida Allisona. To łagodzi ryzyko koncentracji autorstwa. `evidence` (mała próbka: 7 PR) / `inference`

## Unknowns

- **Kto nadal jest w zespole:** ostatni commit lukstbit to 2026-10-05 (ekran filtered deck, find & replace), Hari Srinivasan 2026-08-11, Mike Hardy 2026-10-28 (aktywny jednak jako recenzent: 20 PR w próbce). Song Eric Yu Li ma ostatni commit 2026-11-10. Dostępność tych osób jest `unknown`.
- **Formalna własność:** brak `CODEOWNERS`/`MAINTAINERS`. Grupę maintainerów wnioskujemy tylko z merge i recenzji w 18-dniowej próbce gh. Uprawnienia w organizacji GitHub są `unknown`.
- **Recenzje starsze niż 2026-11-10** nie były próbkowane. Rozkład recenzentów per capability opiera się na 3–45 PR na capability. `unknown`/słaba próbka.
- **Commity jako miara pracy w H2:** wzrost `Assisted-by` (do 91% w 2026Q4) i tempa (~700 commitów/mies.) może zawyżać udział autorów, którzy dzielą pracę na drobne commity. Miary opartej na linii kodu nie liczono. `unknown`
- **Konsumenci zewnętrzni** biblioteki `api` i JS API (reguła 10): osoby po stronie aplikacji trzecich są `unknown (external)`.
- **Scalanie tożsamości:** scalono tylko 7 par z tym samym e-mailem. Inne osoby z kilkoma e-mailami i różnymi nazwami mogły zostać niewykryte. `unknown`

**Komendy (ta sesja):**
- `python3 -I` skrypty w scratchpad nad `.work/commits.tsv`, `.work/commit-files.tsv`, `.work/git-log.txt` (duplikaty tożsamości, udziały per capability, focused ≤ 3 cap., H1/H2, ostatnie 90 dni, long tail); wyniki w `.work/people-per-cap.tsv`, `people-detail.tsv`, `people-focused.tsv`, `people-period.tsv`, `people-subjects*.txt`, `people-tail.txt`, `people-global.tsv`
- `git -c core.quotepath=off log --since='12 months ago' --no-merges --format='%H%x09%(trailers:key=Assisted-by,…)%x09%(trailers:key=Generated-by,…)'` → `.work/people-assisted-by.tsv`, `.work/people-assisted.tsv`
- `grep` w `AI_POLICY.md` (reguła disclosure); `git ls-files | grep` (CODEOWNERS/MAINTAINERS/.mailmap: brak)
- `gh pr list --repo ankidroid/Anki-Android --state merged --limit 150 --json number,author,mergedBy,reviews,files,mergedAt` → `.work/people-gh-prs.json`, `people-gh-reviewers.tsv` (pliki przypisane przez `attribute.py cap -`)
- `gh api repos/ankidroid/Anki-Android/commits/<sha>/pulls` dla 8 kluczowych commitów → `.work/people-gh-keyprs.tsv`
