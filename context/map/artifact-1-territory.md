# Artefakt 1 — Terytorium: historia zmian i aktywne obszary

> Źródło: wyłącznie historia gita (bez czytania kodu źródłowego).
> Data analizy: 2026-11-28. Gałąź: `main` @ `694a1ffaef`.
> Okno: ostatnie 12 miesięcy (2025-11-28 → 2026-11-28). Historia repo sięga 2009 r., więc okno 12-miesięczne jest pełne.

## Podsumowanie sesji

**Zakres sesji:**
- Analiza objęła wyłącznie historię gita gałęzi `main` oraz odczyt PR-ów i zgłoszeń z `ankidroid/Anki-Android` przez `gh`. Kodu źródłowego nie czytano, a na GitHubie niczego nie zmieniano.
- Z 3742 commitów w oknie po odfiltrowaniu botów (Crowdin, dependabot, podbicia wersji), masowych zmian (SPDX, KDoc, ktlint, przenosiny pakietów) i plików-szumu zostało **3104 commitów** do analizy.
- Szczegóły każdego kroku są w sekcjach poniżej.

### Najważniejsze ustalenia

1. **Gdzie toczy się praca.** TOP 3 obszary to przeglądarka kart (371 commitów, 12%), lista talii (281) i ustawienia (249). Najczęściej zmieniane pliki to `DeckPicker.kt` (168), `browser/CardBrowserFragment.kt` (137) i `NoteEditorFragment.kt` (120). Wszystkie 10 najaktywniejszych obszarów to kod aplikacji (ekrany i funkcje).
2. **AI i koncentracja pracy.**
   - 58,4% analizowanych commitów ma trailer `Assisted-by:`. Udział rośnie z kwartału na kwartał: 0% → 20% → 55% → 88%. Q1 jest zaniżony, bo polityka AI weszła dopiero 2026-01-06.
   - Ostatni kwartał (IX–XI'26) daje 54% commitów roku. Napędza go David Allison (2007 z 3742 commitów w oknie), a 41% commitów Q4 to poprawki.
3. **Nacisk przesuwał się falami:**
   - Q1–Q2: funkcje ekranów, m.in. przeniesienie przeglądarki kart do fragmentu i ekrany na tablety;
   - Q3: architektura (nawigacja `Destination`, edge-to-edge, wydzielanie `:widgets`);
   - Q4: jakość i stabilizacja z AI oraz kampanie: tagi, motywy E-Ink/DayNight, `PostRequestBridge`, profile, testy CI tylko dla zmienionych modułów.
4. **Stabilność.**
   - Żaden obszar z TOP 5 nie psuje się ciągle. Nie ma w nich ani jednego revertu: wszystkie 7 revertów produktowych dotyczy edytora notatek (seria Image Occlusion, XII'25).
   - Przeglądarka kart jest niestabilna od XI'26 z powodu redesignu (19 nowych zgłoszeń, głównie od testera z zespołu) i ma otwarty od XII'25 [ANR w podzielonym widoku](https://github.com/ankidroid/Anki-Android/issues/19737).
   - Ustawienia są najstabilniejsze (19% poprawek przy średniej 34%).
5. **Sprzężenia.**
   - Lista talii to lokalne centrum: 62% jej commitów dotyka innych obszarów, głównie importu, synchronizacji, startu i nawigacji.
   - Przeglądarka kart jest dość odizolowana. Styka się z edytorem notatek i `DeckSelectionDialog`.
   - Ustawienia są sprzężone prawie wyłącznie z własnymi zasobami XML i stringami.
6. **Wspólne pliki.**
   - Nie ma jednego pliku, który wiąże całe repo. Tłumaczenia są w pełni automatyczne (144 commity Crowdin, 0 ręcznych).
   - Ręczne „wspólne mianowniki” to `DeckPicker.kt` (48 obszarów), `AnkiDroidApp.kt`, `AnkiDroid/build.gradle.kts`, angielskie stringi oraz `TranslationTest.kt` i `SentenceCaseTest.kt`.
   - Wszystkie pliki z tabel istnieją na `main`.
7. **Kategorie.** Kod aplikacji ma 80% commitów, build i CI 12%, dane 8%, integracje 4%, synchronizacja i AnkiWeb 3%, publiczne API 1,4%. Infrastruktura testów (5%) nie pasuje do żadnej kategorii, najbliżej jej do CI.
8. **Migracja ekranu nauki zwolniła.** Nowy ekran nauki wygasa, a stary rośnie. [PR ustawiający nowy ekran jako domyślny](https://github.com/ankidroid/Anki-Android/pull/20865) zamknięto bez merge'a (stale) 2026-11-11.

### Strefy ryzyka do Mapy projektu

- **Lista talii (`DeckPicker.kt`):** najszerzej sprzężony plik i obszar, z poprawkami cyklu życia Androida i przepływów importu.
- **Przeglądarka kart:** trwający redesign M3 / Search tools, powracające poprawki `IdsFile` w X'26 oraz ANR i crashe listy.
- **Ekran nauki w dwóch implementacjach:** migracja zależna od jednego głównego autora (Brayan) i zatrzymana w XI'26.
- **Ręczny koszt zmian tekstów:** `TranslationTest.kt`, `SentenceCaseTest.kt` i `sentence-case.xml` zmieniają się razem ze stringami w wielu obszarach.

### Otwarte pytania do kolejnych artefaktów

- **Artefakt 2 (struktura):**
  - czy sprzężenia z historii (lista talii ↔ import/sync/start, przeglądarka ↔ edytor notatek) odpowiadają zależnościom w kodzie;
  - czy `TranslationTest.kt` to ręcznie utrzymywana lista;
  - jakie są punkty wejścia i cykle wokół `DeckPicker` i `AnkiDroidApp`.
- **Artefakt 3 (kontrybutorzy):**
  - koncentracja pracy na jednej osobie (David Allison, praca wspierana przez AI);
  - zależność nowego ekranu nauki od Brayana;
  - kto stoi za falami przypomnień o powtórkach (Song);
  - jaką rolę mają zgłoszenia z etykietą `code-scan`.
- **Reprodukowalność:** skrypty użyte w analizie były tymczasowe (katalog roboczy sesji) i nie są częścią repo. Wyniki da się odtworzyć według reguł opisanych w sekcjach poniżej.

## Zakres i filtry

| Kategoria | Commity |
|---|---|
| Wszystkie commity w oknie na `main` | 3742 |
| Boty / automaty (odrzucone) | 254 |
| Masowe zmiany: nagłówki, formatowanie (odrzucone) | 67 |
| Masowe zmiany: przenosiny i mechaniczne rename'y (odrzucone) | 25 |
| Commity dotykające wyłącznie plików-szumu (odrzucone) | 292 |
| **Commity w analizie** | **3104** |

- Historia `main` jest liniowa (0 merge commitów, PR-y są squashowane).
- Commit kursu z gałęzi `10xdevs-m4` (`61a970d4b0`) nie należy do `main`, więc nie wchodzi do analizy.
- **Boty i automaty:** autorzy `AnkiDroid Translations` (commity "Updated strings from Crowdin") i `dependabot[bot]` oraz tytuły `Bumped version to…`, `release: prepare…`, `Dependency Updates…`, `build(deps)`.
- **Masowe zmiany:**
  - tytuły o konwersji licencji na SPDX, usuwaniu nagłówków copyright, poprawkach KDoc, ktlint, nieużywanych importach i konwencjach nazw;
  - commity z co najmniej 15 plikami, w których ≥50% to czyste przenosiny, średnio ≤4 linie na plik albo tytuł wskazuje mechaniczny rename lub przeniesienie pakietu (np. prefiksy `ARG_`/`PREF_`/`RESULT_`, wydzielanie do `:common:android`).
  - Duże commity z funkcjami zostają, np. "Introduce ChangeNoteType Dialog" (32 pliki) czy "feat: E-ink theme".
- **Pliki-szum:**
  - tłumaczenia `res/values-<język>/` (kwalifikatory `values-night`, `-v31`, `-sw600dp` itp. zostają);
  - grafiki i `res/drawable*`/`mipmap*`;
  - lockfile'y i dotenvy;
  - configi (`*.gradle(.kts)`, `*.toml`, `*.yml`, `*.properties`, `.github/`, `.idea/`, gradle wrapper);
  - pliki generowane (lint baseline, `*.api`, coverage, screenshoty Roborazzi);
  - licencje oraz katalogi kursu `.agents/`, `.claude/`, `context/`.
- **Czyste przenosiny** (rename z ≤4 zmienionymi liniami) nie liczą się jako modyfikacja pliku.
- **Miara:** liczba commitów dotykających obszaru lub pliku, a nie linie. Procenty się nakładają, bo jeden commit może dotknąć kilku obszarów.
- **Kod produkcyjny i testy** (`main`/`test`/`androidTest`/`testFixtures`) liczone są do jednego obszaru.

## Udział agentów AI

- Żaden commit w oknie nie ma agenta AI jako autora w gicie.
- Repo oznacza udział AI trailerem `Assisted-by:` (głównie modele GPT-6.x i Claude Opus/Fable).
- **1813 z 3104 analizowanych commitów (58,4%) ma trailer `Assisted-by:`.** Liczę je jako normalną aktywność. Udział podaję osobno w tabelach (kolumna AI).

## Moduły (pierwszy poziom: zbyt ogólny)

| Moduł | Commity | AI |
|---|---|---|
| `AnkiDroid` | 2728 | 58% |
| `common/android` | 351 | 66% |
| `anki-common` | 278 | 73% |
| `widgets` | 100 | 66% |
| `libanki` | 77 | 52% |
| `buildSrc` | 51 | 94% |

W samym `AnkiDroid` pakiet główny `com.ichi2.anki` dotknęło 1134 commitów, więc poniżej zszedłem poziom niżej. Obszary to pakiety połączone ponad modułami i source setami, a pakiet główny jest rozbity na rodziny plików.

## a) TOP 10 obszarów (folderów lub modułów)

| # | Obszar | Commity | AI | Udział testów | Najczęstsze pliki | Główni autorzy | Za co odpowiada |
|---|---|---|---|---|---|---|---|
| 1 | Przeglądarka kart: `anki/browser/**` + `CardBrowser*` (AnkiDroid i `:feature:browse`) | 371 (12,0%) | 55% | 57% | CardBrowserFragment 137, CardBrowser 100, CardBrowserViewModel 87 | David 276, Ashish 22, Brayan 13 | Wyszukiwanie, filtrowanie i masowa edycja kart i notatek (kolumny, znajdź/zamień, filtry wyszukiwania). |
| 2 | Lista talii: `anki/deckpicker/**` + `DeckPicker*` | 281 (9,1%) | 65% | 56% | DeckPicker 168, DeckPickerTest 69, DeckPickerViewModel 43 | David 156, Ashish 37, Brayan 17 | Ekran główny z listą talii, od którego zaczyna się nauka, wraz z importem i wyborem miejsca kolekcji. |
| 3 | Ustawienia: `anki/preferences/**` + `anki/settings/**` + `ichi2/preferences/**` | 249 (8,0%) | 47% | 32% | Prefs 50, Preferences 18, PreferencesScreenshotTest 16 | David 88, Brayan 82, Ashish 28 | Ekrany ustawień (nauka, motywy, przyciski odpowiedzi, opcje deweloperskie) oraz warstwa `Prefs`. Trwa migracja na Compose. |
| 4 | Szkielet aplikacji: `AnkiDroidApp*`, `AnkiActivity*`, `InitialActivity*`, `NavigationDrawer*`, `HomeScreenNavigation*`… | 222 (7,2%) | 65% | 22% | AnkiDroidApp 90, AnkiActivity 46, InitialActivity 25 | David 124, Ashish 50, Brayan 15 | Start aplikacji, bazowa aktywność, wybór magazynu i profili oraz nawigacja (szuflada i dolny pasek). |
| 5 | Nowy ekran nauki: `anki/ui/windows/reviewer/**` | 188 (6,1%) | 37% | 35% | ReviewerFragment 60, ReviewerViewModel 41, WhiteboardFragment 23 | Brayan 107, David 54, Ashish 10 | Nowa wersja ekranu powtórek: odpowiadanie na karty, tablica do rysowania (whiteboard), menu, feedback odpowiedzi. |
| 6 | Edytor notatek: `anki/noteeditor/**` + `NoteEditor*` + `:note-editor` | 175 (5,6%) | 51% | 35% | NoteEditorFragment 120, NoteEditorTest 29, NoteEditorDestination 20 | David 99, Ashish 25, Brayan 12 | Dodawanie i edycja notatek: pola, pasek narzędzi, nagrywanie audio, udostępnianie do AnkiDroid. |
| 7 | Przypomnienia o powtórkach: `anki/reviewreminders/**` | 145 (4,7%) | 66% | 52% | ScheduleRemindersFragment 37, ReminderTroubleshootingFragment 27, AddEditReminderDialog 24 | David 72, Song 54, Brayan 7 | Harmonogram przypomnień, alarmy i notyfikacje, baza przypomnień, ekran diagnostyki. |
| 8 | Stary ekran nauki: `Reviewer*`, `AbstractFlashcardViewer*`, `anki/reviewer/**` | 136 (4,4%) | 74% | 51% | Reviewer 42, AbstractFlashcardViewer 42, ReviewerTest 18 | David 91, Brayan 15, Ashish 6 | Dotychczasowy ekran powtórek, utrzymywany równolegle z nowym: gesty, skróty i JS API. |
| 9 | Strony backendu: `anki/pages/**` | 119 (3,8%) | 75% | 55% | CongratsPage 18, DeckOptionsTest 15, ImageOcclusion 15 | David 77, Brayan 24, Ashish 6 | Ekrany backendu Anki w WebView: opcje talii, statystyki, ekran gratulacji, image occlusion. |
| 10 | Tagi: `anki/tags/**` + `anki/dialogs/tags/**` | 110 (3,5%) | 77% | 67% | TagsDialog 35, ManageTagsViewModelTest 33, ManageTagsViewModel 31 | David 87, Ashish 6, Rizos-Vassili 6 | Dialog wyboru tagów i nowy ekran zarządzania nimi (zmiana nazw, zwijanie, cofnij/ponów). |

Tuż za dziesiątką są **podgląd kart** `anki/previewer/**` (109, AI 48%: podgląd kart i szablonów) i **widżety** `:widgets` + `ichi2/widget/**` (100, AI 66%: widżety ekranu głównego Androida).

**Uwaga:** pozycje 5 i 8 to ta sama funkcja produktu, czyli ekran nauki w dwóch implementacjach (nowa i stara). Razem dawałyby jeden z największych obszarów aktywności.

### Duże, ale ogólne kubełki (pominięte w rankingu)

| Kubełek | Commity | Dlaczego pominięty |
|---|---|---|
| Pozostałe pliki pakietu głównego `com.ichi2.anki` | 438 | Mieszanka infrastruktury. Po rozbiciu żadna rodzina nie wchodzi do TOP 10: intencje i import 88, bazowe klasy testów (Robolectric, screenshot) 78, kolekcja, synchronizacja i backup 64, korutyny (`CoroutineHelpers`) 53, uprawnienia 41, content provider i API 38, TTS 33. |
| `AnkiDroid/res/layout` | 231 | Przekrojowe layouty wielu ekranów. |
| `…/dialogs/` (bez podpakietów) | 225 | Zbiór pojedynczych dialogów (DeckSelectionDialog 24, ChangeNoteTypeDialog 22, DatabaseErrorDialog 19). |
| `…/utils/` | 221 | Narzędzia (ImportUtils 35, Permissions 22) rozliczone w rodzinach wyżej. |
| `common/android/res/values` (angielskie stringi UI) | 166 | Przekrojowe teksty interfejsu. |
| `ichi2/testutils/**` | 99 | Infrastruktura testów. |

## b) TOP 10 plików

| # | Plik | Commity | AI | Za co odpowiada |
|---|---|---|---|---|
| 1 | `AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt` | 168 | 64% | Główny ekran listy talii. |
| 2 | `AnkiDroid/src/main/java/com/ichi2/anki/browser/CardBrowserFragment.kt` | 137 | 54% | Interfejs przeglądarki kart. |
| 3 | `AnkiDroid/src/main/java/com/ichi2/anki/NoteEditorFragment.kt` | 120 | 42% | Edytor notatek. |
| 4 | `AnkiDroid/src/main/java/com/ichi2/anki/CardBrowser.kt` | 100 | 43% | Aktywność przeglądarki kart. |
| 5 | `AnkiDroid/src/main/java/com/ichi2/anki/AnkiDroidApp.kt` | 90 | 66% | Klasa aplikacji: start i globalna inicjalizacja. |
| 6 | `AnkiDroid/src/main/java/com/ichi2/anki/browser/CardBrowserViewModel.kt` | 87 | 66% | Stan i logika przeglądarki kart (wyszukiwanie, zaznaczenia, kolumny). |
| 7 | `AnkiDroid/src/test/java/com/ichi2/anki/browser/CardBrowserViewModelTest.kt` | 71 | 76% | Testy logiki przeglądarki kart. |
| 8 | `AnkiDroid/src/test/java/com/ichi2/anki/DeckPickerTest.kt` | 65 | 62% | Testy listy talii. |
| 9 | `AnkiDroid/src/test/java/com/ichi2/anki/CardBrowserTest.kt` | 60 | 45% | Testy przeglądarki kart. |
| 10 | `AnkiDroid/src/main/java/com/ichi2/anki/ui/windows/reviewer/ReviewerFragment.kt` | 60 | 42% | Nowy ekran nauki. |

Następne w kolejce:
- `AnkiDroid/…/anki/CardTemplateEditor.kt` (54): edytor szablonów kart;
- `anki-common/…/anki/CoroutineHelpers.kt` (51): wspólna obsługa zadań w tle;
- `AnkiDroid/…/anki/settings/Prefs.kt` (50): dostęp do ustawień.

## Zmiany nazw i lokalizacji połączone w analizie

Starsze ścieżki są przypisane do obecnych (wykrywanie rename'ów w `git log -M`, łańcuchy rozwijane do ścieżki na HEAD).

- `AnkiDroid/…/anki/browser/**` → `feature/browse/…/anki/browser/**` (10 plików kodu i 12 testów; obszar „Przeglądarka kart” obejmuje oba moduły).
- `AnkiDroid/…/com/ichi2/widget/**` → moduł `widgets/` (plus layouty, `xml` i drawable widżetów).
- `AnkiDroid/…/com/ichi2/compat/**` → `compat/…/com/ichi2/compat/**` → `compat/…/com/ichi2/anki/compat/**`.
- Część `AnkiDroid/src/main/res/values` (i `color`, `layout`) → `common/android/src/main/res/…`.
- `theme_light.xml` → `theme_ankidroid.xml`.
- `ScheduleReminders.kt` → `ScheduleRemindersFragment.kt`.
- `NoteEditorLauncher.kt` → `NoteEditorDestination.kt`.
- `AnkiDroid/…/testutils` → `anki-common`/`common` `testFixtures`; `libanki/testutils` → `libanki/src/testFixtures`.

## Zmiana nacisku w czasie (kwartały)

Kwartały liczone po dacie zmergowania commita (committer date): Q1 = XII'25–II'26 (plus 28–30 XI), Q2 = III–V, Q3 = VI–VIII, Q4 = IX–XI (do 28 XI). Dane i filtry są te same co wyżej.

### Rok w skrócie

| | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| Commity w analizie | 435 | 602 | 380 | **1687** |
| Udział AI (`Assisted-by`) | 0% | 20% | 55% | **88%** |
| `feat` / `fix` | 13% / 23% | 17% / 27% | 18% / 24% | 9% / **41%** |
| Główny nacisk | Card Browser, nowy ekran nauki, tablety | Przeniesienie Card Browsera do fragmentu, stringi z backendu | Architektura: nawigacja `Destination`, edge-to-edge, wydzielanie modułów | Poprawki i testy we wszystkich obszarach, plus tagi, motywy, `PostRequestBridge`, profile |

- **Kampania Q4.** Ostatni kwartał daje 54% analizowanych commitów roku. Stoi za nim David Allison: 340, 463 i 225 commitów w IX, X i XI, z czego około 97% ma `Assisted-by`. To szeroka fala poprawek i testów: 729 commitów `fix` w samym Q4 (najczęstsze zakresy: browser, tests, deck-picker, ci, tags, reviewer) oraz 34 commity `perf(tests)` przenoszące testy na JVM. Dlatego liczby bezwzględne rosną w Q4 prawie wszędzie, a etykiety trendów liczone są z **udziału obszaru w commitach kwartału**.
- **0% AI w Q1 nie oznacza braku AI.** Polityka AI weszła 2026-01-06 (`dc8b432357 docs: introduce AI Policy`) i dopiero od niej repo deklaruje udział AI trailerem.
- **Najsłabsze miesiące to luty (55 commitów) i lipiec (65).**

### Reguły etykiet

H1 = Q1+Q2, H2 = Q3+Q4. Porównuję udziały obszaru w obu połówkach roku.

- **sezonowy:** Q2 lub Q3 ma co najmniej 2× większy udział niż mediana pozostałych kwartałów;
- **rosnący:** udział w H2 jest co najmniej 1,3× większy niż w H1;
- **wygasający:** udział w H2 wynosi najwyżej 0,7 udziału z H1;
- **stały:** pozostałe przypadki.

Wyjątek: przypomnienia o powtórkach oceniłem ręcznie po danych miesięcznych.

### Obszary (udział w kwartale, w nawiasie liczba commitów)

| # | Obszar | Q1 | Q2 | Q3 | Q4 | Trend | Kampania za skokiem |
|---|---|---|---|---|---|---|---|
| 1 | Przeglądarka kart | 9,9% (43) | **22,3% (134)** | 10,0% (38) | 9,2% (156) | **sezonowy** | Q2: przenoszenie funkcji z `CardBrowser` do `CardBrowserFragment` (seria „refactor(card-browser): move … to Fragment”). W marcu to 31% commitów miesiąca. W Q4 nowa, mniejsza fala: Search tools z filter chips i poprawki `fix(browser)`. |
| 2 | Lista talii | 5,7% (25) | 8,8% (53) | 10,3% (39) | 9,7% (164) | **rosnący** | Bez jednego skoku. W Q4: dolna nawigacja, decyzja o ścieżce kolekcji przy starcie, wskaźnik postępu z ViewModelu. |
| 3 | Ustawienia | 10,6% (46) | 8,6% (52) | 9,2% (35) | 6,9% (116) | **stały** | W Q4 profile (multi-profile) i przeniesienie ustawień przycisków odpowiedzi do Compose. |
| 4 | Szkielet aplikacji | 2,8% (12) | 5,3% (32) | **18,9% (72)** | 6,3% (106) | **sezonowy** | Q3: migracja nawigacji na wzorzec `Destination` („arch(navigation): migrate … to Destination”), edge-to-edge na ekranach, typowane zdarzenia analityki. W czerwcu to 24% commitów. |
| 5 | Nowy ekran nauki | **15,6% (68)** | 6,8% (41) | 5,5% (21) | 3,4% (58) | **wygasający** | Q1: whiteboard (ukrywanie paska, przewijanie dwoma palcami), toolbar dla dużych ekranów, wydzielanie repozytorium. Spadek zbiega się z mniejszą aktywnością Brayana, głównego autora, w III–X. |
| 6 | Edytor notatek | 10,1% (44) | 4,8% (29) | 6,6% (25) | 4,6% (77) | **stały** (po skoku w XII) | XII'25 (15% commitów): podgląd split-pane na dużych ekranach i dodawanie notatek w podzielonym widoku przeglądarki. |
| 7 | Przypomnienia o powtórkach | 1,8% (8) | 4,7% (28) | 7,9% (30) | 4,7% (79) | **sezonowy** (fale) | Fale w IV, VII (25% commitów miesiąca) i IX. Lipiec: ekran zależny od hosta i link do systemowych ustawień powiadomień. Wrzesień: teksty do zasobów, dialog optymalizacji baterii, ekran diagnostyki. W listopadzie spada do 1,8%. Reguła kwartalna dałaby „rosnący”. |
| 8 | Stary ekran nauki | 3,9% (17) | 2,5% (15) | 6,8% (26) | 4,6% (78) | **rosnący** | Q4: migracja `AnswerAreaView` do Compose, ujednolicenie motywu przycisków odpowiedzi, przeniesienie testów na JVM. Stary ekran nie wygasa mimo istnienia nowego. |
| 9 | Strony backendu | 3,0% (13) | 2,0% (12) | 3,9% (15) | 4,7% (79) | **rosnący** | Q4: `PostRequestBridge` zamiast `AnkiServer` (wymóg WebView 116) i przeniesienie logiki ekranu gratulacji do ViewModelu. |
| 10 | Tagi | 1,4% (6) | 1,7% (10) | 0,8% (3) | **5,4% (91)** | **rosnący** | Od IX'26 nowy ekran zarządzania tagami: zmiana nazw z klawiatury, cofnij/ponów tylko dla akcji na tagach, wydzielenie `TagTree` (56 commitów z zakresem `tags`). |

Spoza dziesiątki, ale z wyraźnymi kampaniami:

| Obszar | Q1 | Q2 | Q3 | Q4 | Trend | Kampania |
|---|---|---|---|---|---|---|
| Podgląd kart | **8,7%** | 2,0% | 3,9% | 2,6% | wygasający | Q1: porządki w podglądzie szablonów i styl ramki („apply Frame style to previewers”). |
| Widżety | 0,9% | 2,8% | **7,9%** | 2,9% | sezonowy | Q3 (sierpień 10%): wydzielanie modułu `:widgets` („move WidgetAlarm & WidgetUtils to :widgets”). |
| Motywy | 0,9% | 1,2% | 0,8% | **4,1%** | rosnący | XI'26 (10% commitów miesiąca): motyw E-Ink i połączenie Light/Dark w jeden motyw DayNight. |
| i18n / sentence case | 0,2% | **4,0%** | **3,9%** | 0,9% | sezonowy | V–VII: zamiana własnych tekstów na stringi backendu („use backend '…' string”) i sentence case. |
| Infrastruktura testów | 1,1% | 1,7% | 3,9% | **4,1%** | rosnący | Q4: przyspieszanie testów (`perf(tests)`, przenoszenie na JVM), wykrywanie aktywności pozostawionych przez Robolectric. |
| Build logic / CI | 0% | 0,8% | 0,3% | **2,7%** | rosnący | X–XI: CI uruchamia testy tylko dla zmienionych modułów (`selectAffectedTestModules`), pokrycie raportowane per zestaw testów. |

### Pliki

| # | Plik | Q1 | Q2 | Q3 | Q4 | Trend | Dlaczego |
|---|---|---|---|---|---|---|---|
| 1 | `DeckPicker.kt` | 3,9% | 6,8% | 7,6% | 5,0% | **stały** | Stale wśród najczęściej zmienianych plików. |
| 2 | `browser/CardBrowserFragment.kt` | 0,7% | **11,6%** | 3,4% | 3,0% | **sezonowy** | Skok w Q2 przy przenoszeniu funkcji do fragmentu. |
| 3 | `NoteEditorFragment.kt` | **8,0%** | 4,0% | 3,4% | 2,8% | **wygasający** | Szczyt przy split-pane w XII'25. |
| 4 | `CardBrowser.kt` | 3,4% | **9,0%** | 1,3% | 1,5% | **sezonowy** | Logika wyjechała do fragmentu w Q2, potem plik przycicha. |
| 5 | `AnkiDroidApp.kt` | 0,9% | 2,7% | **5,8%** | 2,8% | **sezonowy** | Q3: nawigacja, analityka, wydzielanie modułów. |
| 6 | `browser/CardBrowserViewModel.kt` | 2,3% | **5,0%** | 2,9% | 2,1% | **sezonowy** (słabo) | Ta sama kampania co fragment w Q2. |
| 7 | `CardBrowserViewModelTest.kt` | 1,8% | 3,3% | 1,8% | 2,1% | **stały** | |
| 8 | `DeckPickerTest.kt` | 0,7% | 1,3% | 2,4% | 2,8% | **rosnący** | Fala testów w Q4. |
| 9 | `CardBrowserTest.kt` | 1,1% | **4,5%** | 1,3% | 1,4% | **sezonowy** | Q2, razem z migracją do fragmentu. |
| 10 | `ui/windows/reviewer/ReviewerFragment.kt` | **5,3%** | 1,7% | 0,8% | 1,4% | **wygasający** | Tak jak cały nowy ekran nauki. |

### Wnioski z widoku kwartalnego

- **Nacisk przesuwał się falami:** najpierw funkcje ekranów (Q1–Q2), potem architektura (Q3), na końcu jakość i stabilizacja wspierana przez AI (Q4).
- **Stały rdzeń to lista talii, ustawienia i przeglądarka kart.** Te obszary są w czołówce w każdym kwartale.
- **Nowy ekran nauki wygasa, a stary rośnie.** Wygląda na to, że migracja na nowy ekran zwolniła razem z aktywnością jej głównego autora. Do weryfikacji w artefakcie 3 (kontrybutorzy).
- **Kampanie aktywne teraz (X–XI'26):** tagi, motywy E-Ink/DayNight, selektywne testy w CI, profile.

## Stabilność TOP 5: poprawki, reverty, PR-y i zgłoszenia

**Werdykt:** żaden z 5 najaktywniejszych obszarów nie psuje się ciągle. Wszystkie są ważne, a różni je to, ile mają poprawek i z czego one wynikają. Wyraźnie wybija się tylko przeglądarka kart, i to dopiero od XI'26, przy przebudowie interfejsu.

**Jak liczone:**
- Dane są te same co wyżej: 3104 commity, bez botów i masowych zmian.
- Poprawka to tytuł zaczynający się od `fix`, `bugfix` albo `hotfix`. Revert to tytuł `Revert…`/`Partial Revert` albo treść „This reverts commit”.
- Każdy revert przypisany jest tylko do obszaru, w którym zmienił najwięcej linii.
- Punkt odniesienia: średnio 34% commitów repo to poprawki, a w Q4 41% (fala poprawek wspieranych przez AI).
- PR-y i zgłoszenia pochodzą z `gh --repo ankidroid/Anki-Android` (tylko odczyt, stan na 2026-11-28).

| Obszar | Commity | Poprawki | Poprawki w Q4 | Reverty | Crash/ANR/dane | Otwarte błędy (od użytkowników / z `code-scan`) | PR-y bez merge'a (główny obszar) |
|---|---|---|---|---|---|---|---|
| Przeglądarka kart | 371 | 33% | **47%** | 0 | 10 | **22** (1 / 5), z czego 19 z XI'26 | 26 (12) |
| Lista talii | 281 | 36% | 45% | 0 | **13** | 11 (1 / 7) | 32 (16) |
| Ustawienia | 248 | **19%** | 20% | 0 | 2 | 6 (0 / 3) | 29 (14) |
| Szkielet aplikacji | 222 | 23% | 25% | 0 | 8 | 9 (3–4 / 3) | 21 (8) |
| Nowy ekran nauki | 188 | 32% | 43% | 0 | 5 | 2 + 9 niejasnych (5 od użytkowników) | 22 (14) |

Ustawienia mają tu 248 commitów zamiast 249, bo jeden revert, który ich dotykał, przypisałem do edytora notatek jako głównego obszaru.

**Reverty.** W całym roku jest ich 8 i żaden nie trafia do TOP 5:
- 7 dotyczy edytora notatek (obszar #6). To jedna seria z 2025-12-04 (`cca41d51ff`, `3e89c92c3b`, `52d26155a0`, `c765b37969`, `f6443a8a6f`, `2c13d9c343` oraz częściowy revert `bb283a8b89` „Hide Note Editor deck selector”), która wycofuje zmiany UI dla Image Occlusion.
- 1 dotyczy `libanki` (`9d40d51c00`, wycofana deprecjacja `current()`).
- Revert workaroundu dla Codecov (`932dda8454`) dotyka tylko plików CI, więc wypadł jako szum.
- `a1d431bd82` („Fix(Card Browser): ANR on using Scrollbar”) to poprawka z częściowym wycofaniem wcześniejszej zmiany. Liczę ją jako poprawkę, nie revert.

### Co jest w tematach poprawek

**Przeglądarka kart: ważna, obecnie niestabilna przez przebudowę.**
- Q2 to skutki przenosin do `CardBrowserFragment`: przejścia stanów SearchView, menu, odświeżanie.
- Q4 to głównie dopracowanie nowego designu M3 i Search tools: chipy, historia wyszukiwań, edge-to-edge. To typowe łatanie świeżego kodu.
- Prawdziwe powracające usterki są trzy:
  - seria 7 poprawek `IdsFile` w X'26 (obcięte pliki, serializacja, przeniesienie do cache, profil);
  - ANR i crashe listy (przewijanie podczas odświeżania, podglądy zapisanych wyszukiwań, łamanie linii);
  - przywracanie zaznaczenia po rotacji lub śmierci procesu.
- 19 z 22 otwartych błędów założono w XI'26, w tym 12 od testera z zespołu (seria „Browser: …”). To przegląd QA nowego widoku, a nie lawina zgłoszeń od użytkowników.
- Najstarszy realny problem to [ANR w podzielonym widoku przeglądarki](https://github.com/ankidroid/Anki-Android/issues/19737), otwarty od XII'25. [PR z poprawką](https://github.com/ankidroid/Anki-Android/pull/20177) zamknięto bez merge'a. Podobnie jest z [płynnością przewijania](https://github.com/ankidroid/Anki-Android/issues/20994): [PR z optymalizacją](https://github.com/ankidroid/Anki-Android/pull/21068) porzucono jako stale.

**Lista talii: ważna, wrażliwa na cykl życia Androida, ale systematycznie utwardzana.**
- Q4 to głównie seria „retain/preserve … after recreation” (komunikaty, zaznaczenie, przewinięcie, FAB), czyli planowe utwardzanie, a nie regresje.
- Crashe dotyczą przypadków brzegowych: ukryta talia „Default”, zmiana konfiguracji przed setupem, Browse po śmierci procesu, obsługa uszkodzonej bazy.
- 7 z 11 otwartych błędów to zgłoszenia `code-scan`, czyli automatycznie wykryte przypadki brzegowe w importach i potwierdzeniach. Od użytkowników jest jedno: [DbError po aktualizacji do Androida 16](https://github.com/ankidroid/Anki-Android/issues/21335).

**Ustawienia: ważne i stabilne.**
- Poprawki stanowią 19%, crashe są dwa i nie ma żadnego zgłoszenia od użytkowników.
- Poprawki skupiają się wokół nowych rzeczy: ekran Timebox (poprawki po review), przełączanie profili (XI'26) i konflikty przypisań klawiszy.

**Szkielet aplikacji: stabilny, ale wrażliwy na nietypowe środowiska.**
- Poprawki idą za kampaniami: edge-to-edge w VIII, profile i `IdsFile`/`MetaDB` w X–XI.
- Otwarte błędy od użytkowników dotyczą startu i pamięci na nietypowych konfiguracjach: [crash przy zimnym starcie przez inną aplikację](https://github.com/ankidroid/Anki-Android/issues/22871), [GrapheneOS Storage Scopes](https://github.com/ankidroid/Anki-Android/issues/22844) i [problem z uprawnieniem `MANAGE_EXTERNAL_STORAGE`](https://github.com/ankidroid/Anki-Android/issues/17028).

**Nowy ekran nauki: dojrzewa, nie psuje się.**
- Poprawki to w większości szlif tablicy (gesty, gumka, rysik, potrząśnięcie) i odporność na śmierć procesu. Crashy jest tylko 5.
- Najważniejszy sygnał jest w PR-ach: [„feat: make new study screen the default one”](https://github.com/ankidroid/Anki-Android/pull/20865) zamknięto bez merge'a 2026-11-11 jako stale. Tego samego dnia zamknięto [nowe JS API dla ekranu nauki](https://github.com/ankidroid/Anki-Android/pull/19152) tego samego autora. Nowy ekran nadal jest opcją, co pasuje do etykiety „wygasający” z widoku kwartalnego.

### PR-y bez merge'a i otwarte błędy ogólnie

- **PR-y:** w oknie zamknięto bez merge'a 321 PR-ów, przy 2243 zmergowanych. 53 z nich to boty (dependabot i jeden inny bot). Wśród pozostałych dominują etykiety Needs Review (222), Needs Author Reply (97), New contributor (76), Has Conflicts (64) i Stale (37). To porzucone wkłady nowych kontrybutorów, a nie odrzucenia z powodu psucia. Na obszar przypada ich podobnie dużo (8–16 jako główny obszar), więc nie odróżniają obszarów od siebie.
- **Otwarte błędy:** jest ich 131 (typ Bug albo etykieta Bug), z czego tylko 24 pochodzą od zewnętrznych użytkowników. 53 założył David Allison, wiele z etykietą `code-scan` (automatyczna analiza kodu). Polityka z X'26 dopuszcza zgłoszenia wygenerowane przez AI, więc świeży przyrost błędów to w dużej mierze automatyczny przegląd kodu.
- Przy 9 zgłoszeniach z ekranu nauki nie da się ustalić, czy dotyczą nowego, czy starego ekranu.

## Sprzężenia zmian (pary i trójki obszarów w tych samych commitach)

**Wniosek:** z trójki liderów najsilniej sprzężona jest lista talii, a przeglądarka kart i ustawienia są dość odizolowane. Najczęstsze pary w całym repo dotyczą startu aplikacji, importu i synchronizacji wokół listy talii.

**Jak liczone:**
- Dane są te same co wyżej (3104 commity), na tych samych obszarach (153 obszary).
- Odrzucone zostało 60 commitów (1,9%), które dotykają więcej niż 6 obszarów naraz. Przy ostrzejszym progu (najwyżej 4 obszary) kolejność par prawie się nie zmienia.
- Procent liczony jest od mniej aktywnego obszaru w parze (w nawiasie liczba jego commitów po filtrze).
- „Pozostałe pliki pakietu głównego” to zbiorczy kubełek (`IntentHandler`, `Import`, `CoroutineHelpers`, `Sync`, bazowe klasy testów), więc pary z nim są częściowo efektem grupowania. Przy tych parach podane są pliki, które faktycznie się zmieniają.
- `…/utils/` łączy `com.ichi2.utils` i `com.ichi2.anki.utils`.

### Najczęstsze pary

**Kod z kodem:**

| Para | Razem | % mniej aktywnego | Co je łączy |
|---|---|---|---|
| Lista talii ↔ pozostałe pliki pakietu głównego | 43 | 17% (z 258) | `IntentHandler`, `Import`, `CoroutineHelpers`, `Sync`: import i synchronizacja |
| Szkielet aplikacji ↔ pozostałe pliki pakietu głównego | 42 | 21% (z 200) | Start aplikacji i obsługa intencji |
| `anki/dialogs/` ↔ pozostałe pliki pakietu głównego | 33 | 17% (z 192) | |
| Szkielet aplikacji ↔ lista talii | 32 | 16% (z 200) | `InitialActivity`, `AnkiDroidApp`, `HomeScreenNavigation`: start i ekran główny |
| Lista talii ↔ `anki/dialogs/` | 31 | 16% (z 192) | Tworzenie talii, menu kontekstowe, błąd bazy, dialog importu |
| Przeglądarka kart ↔ `…/utils/` | 25 | 12% (z 206) | Drobne rozszerzenia (`Config`, `Flow`, `RecyclerView`) |
| Lista talii ↔ `…/utils/` | 24 | 12% (z 206) | `ImportUtils`, `Permissions` |
| Stary ↔ nowy ekran nauki | 23 | 20% (ze 117) | Wspólne zmiany obu implementacji |
| Przeglądarka kart ↔ edytor notatek | 19 | 12% (ze 156) | Edycja z przeglądarki, podział ekranu, migracja na `Destination` |
| Szkielet aplikacji ↔ ustawienia | 19 | 10% (z 200) | |

**Kod z zasobami** (sprzężenia oczekiwane, ale liczne):

| Para | Razem | % mniej aktywnego |
|---|---|---|
| Stringi UI ↔ `res/layout` | 33 | 23% (ze 146) |
| Przeglądarka kart ↔ `res/layout` | 30 | 13% (z 225) |
| Ustawienia ↔ stringi UI | 27 | 18% (ze 146) |
| Ustawienia ↔ `res/values` | 26 | 33% (z 78) |
| Ustawienia ↔ `res/xml` | 25 | **69%** (z 36) |
| Stringi UI ↔ i18n / sentence case | 25 | 56% (z 45) |

**Najściślejsze sprzężenia** (co najmniej 10 wspólnych commitów, ranking po %):

| Para | Razem | % mniej aktywnego | Co je łączy |
|---|---|---|---|
| `common/destinations` ↔ `navigation` | 10 | **83%** (z 12) | Wzorzec nawigacji `Destination` |
| Szkielet aplikacji ↔ `startup/` | 11 | 69% (z 16) | |
| `provider/` ↔ testy w `anki/tests/` | 13 | 50% (z 26) | Content provider i jego testy |
| Przypomnienia o powtórkach ↔ `services/` | 14 | 36% (z 39) | `NotificationService` |
| Lista talii ↔ `sync/` | 8 | 57% (z 14) | Poniżej progu 10, ale wyraźne |
| Lista talii ↔ opcje nauki (`StudyOptions*`) | 14 | 29% (z 48) | |

### Trójki

| Trójka | Razem | % najmniej aktywnego |
|---|---|---|
| Ustawienia + `res/values` + `res/xml` | 13 | 36% |
| Ustawienia + stringi UI + `res/xml` | 12 | 33% |
| Przeglądarka kart + stary ekran nauki + edytor notatek | 9 | 8% (ze 117) |
| Pozostałe pliki pakietu głównego + `provider/` + testy | 9 | 35% |
| Szkielet aplikacji + lista talii + ustawienia | 7 | 4% |

### Wnioski dla TOP 3

**1. Przeglądarka kart: dość odizolowana.**
- 45% jej commitów (157 z 347) dotyka też innego obszaru, ale żaden partner nie przekracza 9% jej commitów.
- Najczęściej zmienia się razem z własnymi layoutami w `res/layout` (`fragment_card_browser_searchview.xml`, `fragment_standard_search.xml`), więc to bardziej artefakt podziału kod/zasoby niż prawdziwe sprzężenie.
- Realne zależności zewnętrzne są dwie:
  - **edytor notatek** (19 commitów, 12% edytora): edycja z przeglądarki, podział ekranu, migracja na `Destination`. Ten sam przepływ tworzy trójkę ze starym ekranem nauki (9 commitów: dialog tagów, uruchamianie edytora).
  - **wspólne dialogi**, głównie `DeckSelectionDialog`.
- Wniosek: dobra kandydatka do dalszego wydzielania do `:feature:browse`. Ryzyko leży na styku z edytorem notatek i wspólnymi dialogami.

**2. Lista talii: lokalne centrum, najsilniej sprzężona z trójki.**
- 62% jej commitów (160 z 258) dotyka też innego obszaru.
- Wiąże się z trzema grupami:
  - import i synchronizacja (`IntentHandler`, `Import`, `ImportUtils`, `Sync`, `CoroutineHelpers`): 43 commity;
  - start i nawigacja ekranu głównego (`InitialActivity`, `AnkiDroidApp`, `HomeScreenNavigation`): 32 commity;
  - dialogi (tworzenie talii, menu kontekstowe, błąd bazy, import): 31 commitów.
- Dochodzą do tego opcje nauki (29% ich commitów) i `sync/` (57%).
- Wniosek: zmiany w starcie, imporcie, synchronizacji czy nawigacji wciągają `DeckPicker`. To tłumaczy wysoki udział poprawek i błędy przy odtwarzaniu ekranu (sekcja „Stabilność TOP 5”). Najbardziej ryzykowna strefa z trójki.

**3. Ustawienia: sprzężone prawie wyłącznie z własnymi zasobami.**
- Silne pary to definicje ekranów preferencji w `res/xml` (69%), `res/values` i `10-preferences.xml`. To oczekiwane, bo ustawienia to w dużej mierze XML plus stringi.
- Sprzężenia z kodem są umiarkowane:
  - szkielet aplikacji (`AnkiDroidApp`, `AnkiActivity`, `MoreFragment`): 19 commitów, inicjalizacja preferencji i zakładka „More”;
  - nowy ekran nauki (`ReviewerFragment`): 17 commitów, ustawienia przycisków odpowiedzi i sterowania.
- Wniosek: dobrze odizolowane. Zmiana ustawień ekranu nauki prawie zawsze dotyka też samego ekranu.

## Wspólne pliki i aktualność sprzężeń

**Wniosek:** nie ma jednego pliku w rodzaju tłumaczeń czy configu, który wiązałby całe repo. Tłumaczenia są w pełni automatyczne i nigdy nie zmieniają się razem z pracą deweloperów. Ręcznie utrzymywanymi „wspólnymi mianownikami” są natomiast dwa centralne pliki kodu, główny `build.gradle.kts` i angielskie stringi razem z testami tłumaczeń. Wszystkie pliki, na których opierają się sprzężenia i rankingi, nadal są na `main`.

### Pliki zmieniające się z wieloma obszarami

Tu liczone są także pliki, które wyżej odfiltrowano jako szum (config, stringi, pliki generowane). Commity botów, masowe zmiany i commity dotykające więcej niż 6 obszarów są nadal pominięte. „Obszary” to liczba różnych innych obszarów, z którymi plik zmieniał się w jednym commicie.

| Plik | Obszary | Commity wieloobszarowe / wszystkie | Kto i jak zmienia |
|---|---|---|---|
| `AnkiDroid/…/DeckPicker.kt` | **48** | 102 / 152 | Ręcznie (David 87). Centrum kodu, nie config. |
| `AnkiDroid/…/AnkiDroidApp.kt` | 43 | 55 / 86 | Ręcznie |
| `AnkiDroid/…/NoteEditorFragment.kt` | 40 | 54 / 107 | Ręcznie |
| `AnkiDroid/…/AbstractFlashcardViewer.kt` | 39 | **35 / 39** | Ręcznie. Niemal każda zmiana dotyka też innych obszarów. |
| `AnkiDroid/build.gradle.kts` | 37 | 41 / 81 | **Mieszane**, opis niżej |
| `common/android/res/values/02-strings.xml` | 30 | 34 / 38 | Ręcznie (angielskie źródło) |
| `gradle/libs.versions.toml` | 29 | 17 / 28 | Głównie ręcznie, 9 commitów od dependabota |
| `AnkiDroid/src/main/AndroidManifest.xml` | 27 | 21 / 25 | W 100% ręcznie |
| `AnkiDroid/src/test/…/TranslationTest.kt` | 25 | **26 / 27** | Ręcznie, 92% z AI |
| `anki-common/res/values/sentence-case.xml` | 23 | 24 / 25 | Ręcznie |

Pliki motywów (`theme_ankidroid.xml`, `theme_black.xml` i in.) też mają ponad 20 obszarów, ale to efekt jednej kampanii (E-Ink/DayNight, XI'26), a nie stałego wspólnego mianownika.

**Automatyczne, czyli bez kosztu dla deweloperów:**
- **Tłumaczenia** `res/values-<język>/` zmieniło 144 commity bota Crowdin i ani jeden commit człowieka. Zawsze idą w osobnych commitach, więc niczego ze sobą nie sprzęgają.
- **Podbicia wersji:** 14 jednakowych commitów Mike'a Hardy'ego „Bumped version to…” (+2/−2 w `AnkiDroid/build.gradle.kts` i `AnkiDroid/src/main/assets/changelog.html`). Wygląda to na skrypt wydania.
- **Dependabot:** 9 commitów w `gradle/libs.versions.toml`.
- **Baseline profile** `AnkiDroid/src/main/generated/baselineProfiles/baseline-prof.txt` jest generowany narzędziem i commitowany ręcznie, ale rzadko (3 razy, do +14 tys. linii). Z niczym się nie sprzęga.
- Zrzuty Roborazzi nie są commitowane.

**Ręczne, czyli realny koszt zmiany:**
- **`AnkiDroid/build.gradle.kts`:** 135 commitów w roku. Około 50 to podbicia wersji i paczki zależności, a 83 to ręczne zmiany builda: moduły, flavory, testy. Każde wydzielenie modułu albo nowa zależność przechodzi przez ten plik.
- **Angielskie stringi:** są podzielone na numerowane pliki (`01-core.xml`, `02-strings.xml`, `03-dialogs.xml`, `10-preferences.xml`), więc nie tworzą jednego wspólnego pliku. Edycje są małe (mediana 2 linie).
- **`TranslationTest.kt` i `SentenceCaseTest.kt` razem z `sentence-case.xml`** to ukryty ręczny koszt. Mają drobne edycje (+1/−1) przy każdej zmianie stringów w różnych obszarach. Wygląda na ręcznie utrzymywaną listę, którą trzeba aktualizować przy zmianie tekstów. Do potwierdzenia w kodzie (artefakt 2).
- **Korekta:** `lint-release.xml` był w filtrach zaklasyfikowany jako plik generowany. Historia (6 drobnych ręcznych zmian reguł lint) pokazuje, że to ręcznie utrzymywany config. Wynik analizy się nie zmienia, bo i tak był liczony jako szum.

### Czy sprzężone pliki nadal są w repo

**Wszystkie pliki z tabel sprzężeń, z rankingu TOP 10 i z tabeli wyżej istnieją na `main`.**
- W całej analizie brakuje na HEAD 106 z 4237 plików (238 wystąpień w commitach).
- 24 z nich mają plik o tej samej nazwie gdzie indziej. To przenosiny, których git nie rozpoznał jako zmiany nazwy, bo treść zmieniła się za bardzo.
- **Wpływ na obszary:** najwyżej 4% commitów obszaru dotyczyło wyłącznie usuniętych plików (strony backendu 4%, ustawienia 3%). Przeglądarka kart i edytor notatek mają 0%.
- **Wpływ na sprzężenia:** 10 najczęstszych par kod–kod ma 0% takich commitów. Maksimum to 9% (`anki/dialogs/` ↔ pakiet główny oraz stringi UI ↔ `res/layout`).

**Pliki, które wypadły, a pojawiały się w szczegółach sprzężeń:**

| Plik | Usunięty | Commit | Na co wpływa |
|---|---|---|---|
| `dialogs/CardBrowserOrderDialog.kt` | 2026-08-10 | `8ce1058be3` (nowy bottom sheet sortowania) | 3 z 18 commitów pary przeglądarka kart ↔ dialogi. Para opiera się głównie na `DeckSelectionDialog`, który istnieje. |
| `DeckSpinnerSelection.kt` | 2026-05-24 | `1eb04cd44d` | 2 commity pary przeglądarka kart ↔ pakiet główny |
| `AnkiDroid/src/test/…/utils/ext/ConfigTest.kt` | 2026-10-11 | `7d29ba8abc` | Test jest teraz w `anki-common`, ale git nie połączył historii. Dotyczy 2 commitów pary przeglądarka kart ↔ `…/utils/`. |
| `res/layout-sw720dp/reviewer2.xml` | 2026-01-09 | `f11bda4646` | Katalog `layout-sw720dp` jest na HEAD pusty, więc trójka nowy ekran nauki + `res/layout` + `layout-sw720dp` (7 commitów) to sama historia. Nie ma jej w tabelach. |
| `pages/AnkiServer.kt` (z testem) | 2026-11-04 | `b3471c2933` (zastąpiony przez `PostRequestBridge`) | Historia stron backendu |
| `theme_dark.xml` | 2026-10-27 | `9d3bc91cab` | Przy okazji `theme_black.xml` i `theme_plain.xml` przeniesiono do `common/android` bez rozpoznanej zmiany nazwy, więc historia obszaru motywów jest rozbita na stare i nowe ścieżki (39 wystąpień). |

**Wniosek:** sprzężenia i rankingi dla TOP 3 opierają się na plikach, które istnieją. Jedynie obszar motywów ma historię częściowo pod starymi ścieżkami. Jego udział w widoku kwartalnym może być lekko zaniżony, ale nie zmienia to etykiety „rosnący”.

## Przypisanie obszarów do kategorii

**Wniosek:** wszystkie 10 najaktywniejszych obszarów to kod działający w aplikacji. Dane, synchronizacja, API i integracje są w historii małe (1–8% commitów) i rozproszone, głównie w pakiecie głównym i wokół listy talii. Druga co do wielkości kategoria to build i CI (12%), która w rankingu obszarów wypadała jako config.

**Jak liczone:**
- Każdy plik przypisany jest do jednej kategorii po ścieżce, a commit liczy się w każdej kategorii, której pliki dotknął.
- Tu liczone są też pliki konfiguracyjne (Gradle, `.github`), bo bez nich nie da się ocenić builda i CI. Dlatego podstawą jest 3329 commitów, a nie 3104 jak w rankingu obszarów. Boty i masowe zmiany są nadal pominięte, a ich liczba podana jest osobno.

### Kategorie

| Kategoria | Commity | AI | Główne ścieżki (wystąpienia) | Przykładowe tematy |
|---|---|---|---|---|
| **Kod aplikacji: ekrany i funkcje** | **2652 (80%)** | 57% | `DeckPicker.kt` 171, `browser/CardBrowserFragment.kt` 137, `NoteEditorFragment.kt` 120, `res/` | „fix(browser): submit searches only on explicit actions”, „feat(note-editor): add the inline audio recorder card” |
| **Build i CI** | **400 (12%)** + 80 automatów | 72% | `.github/workflows/` 172 (`tests_emulator.yml` 38, `tests_unit.yml` 24), pliki `build.gradle.kts` 236, `buildSrc/` (`JacocoCoverage.kt` 15), `lint-rules/` 80 | „ci: run unit tests only for affected modules”, „fix(ci): save the unit test cache after timeouts”, „fix(gradle): restrict JaCoCo data to test task outputs” |
| **Dane: kolekcja, libanki, import/eksport, pamięć, migracje** | 274 (8%) | 59% | `libanki/` (`Collection.kt` 23), `utils/ImportUtils.kt` 35, `multiprofile/ProfileManager.kt` 26, `export/ExportDialogFragment.kt` 23, `CollectionManager.kt` 20, `mediacheck/` | „refactor(libanki): build and test on the JVM”, „fix(collection): make `tryWithCol` atomic”, „fix(profiles): keep MetaDB per profile” |
| **Integracje:** inne aplikacje, usługi systemu, usługi zewnętrzne | 126 (4%) | 60% | `IntentHandler.kt` 34 (udostępnianie i deep linki), TTS (`TtsVoices.kt` 14, `ReadText.kt` 9), `analytics/` (`AnkiDroidUsageAnalytics.kt` 13), ACRA (`AcraCrashReporter.kt` 10), Custom Tabs 9 | „feat(crash-reporting): report ANRs”, „feat(analytics): send usage data through GA4”, „fix(custom-tabs): retain connection until unbound” |
| **Synchronizacja i logowanie AnkiWeb** | 84 (3%) | 62% | `Sync.kt` 19, `worker/SyncWorker.kt` i `SyncMediaWorker.kt` po 13, `account/LoginFragment.kt` 12, `SyncErrorDialog.kt` 12, `anki/sync/` | „fix(login): cancelling a login waiting for the collection”, „refactor(sync): strongly type 'MeteredSyncPermission'”, „fix(sync): better one way sync messages” |
| ↳ wspólne talie z AnkiWeb | 51 (2%) | 65% | `shareddeck/` (`SharedDecksDownloadFragment.kt` 30) | „feat(shared-decks): redesign the download screen”, „fix(shared-decks): offer retry when the downloaded file is missing” |
| **Publiczne API:** moduł `api` + ContentProvider | 47 (1,4%) | 66% | `provider/CardContentProvider.kt` 24, `FlashCardsContract.kt` 15, `ContentProviderTest.kt` 21. Sam katalog `api/` ma 31 commitów razem z dokumentacją i nagłówkami licencji. | „fix(api): handle deleted cards”, „feat(api): add helpers for parallel build URIs”, „fix(api): validate column names during query” |
| ↳ JS API dla szablonów kart | 14 | 36% | `AnkiDroidJsAPI.kt` 13 | „feat(js-api): set reviewer fullscreen mode”, „fix(js-api): block addTagToNote” |

**Migracje danych** (część kategorii „Dane”):
- `servicelayer/PreferenceUpgradeService.kt` to migracje ustawień, 23 commity.
- Migracje schematu przypomnień, np. „feat(reminders): threshold filters schema migration” i „fix: review reminders schema v2 migration”.
- Zmiany schematu w `libanki`, np. „refactor(libanki): combine modSchema and modSchemaNoCheck”.
- Podbicia backendu Anki, np. „feat(backend): upgrade to Anki 26.09.3”.

**80 automatycznych commitów w buildzie i CI** to dependabot, zbiorcze „Dependency Updates” i podbicia wersji.

### Przypisanie najaktywniejszych obszarów

| # | Obszar | Kategoria | Dowód |
|---|---|---|---|
| 1 | Przeglądarka kart | Kod aplikacji (przeglądanie kart) | 371 commitów, wszystkie pliki w kodzie i zasobach aplikacji (`anki/browser/`, `feature/browse/`). „feat(browser): add filter chips to Search tools” |
| 2 | Lista talii | Kod aplikacji (ekran główny), ze stykiem z danymi i synchronizacją | `DeckPicker.kt` 168. 43 wspólne commity z `IntentHandler`, `Import` i `Sync`, a z `sync/` 57% sprzężenia. „feat(deck-picker): decide & persist collection path” |
| 3 | Ustawienia | Kod aplikacji (ustawienia) | 249 commitów, `settings/Prefs.kt` 50, `res/xml/preferences_*.xml`. „feat(reviewer-settings): move answer buttons settings to a Compose screen” |
| 4 | Szkielet aplikacji | Kod aplikacji (start, nawigacja), ze stykiem z danymi (wybór pamięci, profile) | `AnkiDroidApp.kt` 90, `InitialActivity.kt` 25. „feat(startup): defer the storage decision if public storage is inaccessible” |
| 5 | Nowy ekran nauki | Kod aplikacji (nauka) | `ui/windows/reviewer/ReviewerFragment.kt` 60, `whiteboard/`. „feat(whiteboard): support stylus button to toggle eraser” |
| 6 | Edytor notatek | Kod aplikacji (edycja notatek) | `NoteEditorFragment.kt` 120. Dodawanie multimediów (`anki/multimedia/`, 55 commitów) też zaliczone tutaj, bo to głównie interfejs. „feat(note-editor): add the inline audio recorder card” |
| 7 | Przypomnienia o powtórkach | Kod aplikacji, z własną warstwą danych | `ReviewRemindersDatabase.kt` 13 commitów i migracje schematu, a do tego powiadomienia systemowe (`services/NotificationService.kt` 30). „feat(reminders): show battery optimization exemption dialog” |
| 8 | Stary ekran nauki | Kod aplikacji (nauka) | `Reviewer.kt` i `AbstractFlashcardViewer.kt` po 42. Stąd korzysta też JS API dla szablonów. |
| 9 | Strony backendu | Kod aplikacji (ekrany backendu Anki w WebView), na styku z integracją z backendem | `pages/` (CongratsPage, DeckOptions, Statistics). „feat: replace AnkiServer with PostRequestBridge”, „feat: require WebView 116” |
| 10 | Tagi | Kod aplikacji (zarządzanie tagami) | `tags/ManageTagsViewModel.kt` 31, `dialogs/tags/TagsDialog.kt` 35. „feat(tags): check whether a tag can be renamed” |

Mniejsze obszary, które wypełniają pozostałe kategorie:

| Kategoria | Obszary (commity) |
|---|---|
| Dane | `libanki` (77), profile (40) |
| Build i CI | `buildSrc` (51), `lint-rules` (34) |
| Synchronizacja i AnkiWeb | `account/` (24), `worker/` (21), wspólne talie (51) |
| API | `provider/` (28), moduł `api` |
| Integracje | `analytics/` (37) |

### Co nie pasuje do żadnej kategorii

- **Infrastruktura testów** (180 commitów, 72% z AI). Główne pliki to `RobolectricTest.kt` 26, `ScreenshotTest.kt` 22 i `AllActivitiesScreenshotTest.kt` 20, a tematy to np. „fix(tests): drain the main looper after closing activities” i „fix(tests): reset ioDispatcher after each test”. To kod testów, a nie build. Najbliżej mu do CI, bo większość zmian dotyczy stabilności i szybkości testów.
- **Pozostałe pliki pakietu głównego** (438 commitów) to kubełek mieszany i jako całość nie da się go przypisać. Plikowo rozkłada się tak:
  - kod aplikacji 47% (`CoroutineHelpers.kt`);
  - integracje 18% (`IntentHandler.kt`);
  - infrastruktura testów 13% (`RobolectricTest.kt`);
  - reszta to dane i synchronizacja (`CollectionManager.kt`, `Import.kt`, `Sync.kt`).
  Te części są policzone w kategoriach wyżej.
- **Reszta** (119 commitów):
  - `AndroidManifest.xml` (45) leży na granicy kodu aplikacji i integracji, bo deklaruje ekrany i filtry intencji;
  - dokumentacja (`README.md`, `CONTRIBUTING.md`, `AI_POLICY.md`);
  - słowniki IDE (`.idea/dictionaries`);
  - `proguard-rules.pro`.

## Ograniczenia

- Klasyfikacja masowych zmian jest heurystyczna: słowa kluczowe w tytule commita plus co najmniej 15 plików z drobnymi lub czysto przenoszącymi zmianami. Pojedyncze mechaniczne commity poniżej progu mogą zostać w danych.
- Granice obszarów w pakiecie głównym `com.ichi2.anki` (rodziny plików po prefiksie nazwy) to interpretacja na podstawie nazw plików, nie kodu.
- Opisy „za co odpowiada” wywnioskowałem ze ścieżek i tytułów commitów (np. zakresy `feat(browser)`, `feat(reminders)`, `feat(tags)`), bez czytania kodu. Wymagają weryfikacji w artefakcie 2.
- `Assisted-by:` jest deklaratywny: mierzy zadeklarowany udział AI, a nie jego zakres w danym commicie.
- Widok kwartalny używa daty zmergowania commita (committer date). 783 commity mają datę autora w innym miesiącu (rebase'y starszych PR-ów), a 107 powstało przed oknem.
- Etykiety trendów wynikają z umownych progów (2×, 1,3×, 0,7×). Kampanie nazwałem na podstawie tytułów i zakresów commitów, bez czytania kodu.
- Kategorie poprawek (UI, zachowanie, crash/dane, testy) przypisałem automatycznie po słowach kluczowych w tytułach. Werdykty stabilności oparłem na przeczytanych tematach poprawek.
- Otwarte błędy przypisałem do obszarów ręcznie po tytułach i etykietach. PR-y bez merge'a przypisałem po zmienionych plikach (z mapowaniem zmian nazw), a główny obszar to ten z największą liczbą zmienionych linii.
- Zakres 3–4 przy szkielecie aplikacji wynika z jednego starego zgłoszenia z etykietą Bug, dla którego nie pobrałem autora.
- Łączenie zmian nazw opiera się na wykrywaniu rename'ów przez `git log -M`. Przenosiny z dużą zmianą treści (24 pliki, m.in. motywy i `ConfigTest.kt`) nie są połączone ze starą ścieżką.
- Ocena „ręcznie czy automatycznie” wynika z historii (autorzy, tytuły, kształt diffów), a nie z lektury skryptów builda.
- Kategorie (kod aplikacji, dane, synchronizacja, API, integracje, build i CI) wynikają ze ścieżek plików, a nie z lektury kodu. Granice są umowne: profile liczone jako dane, multimedia w edytorze jako kod aplikacji, a wspólne talie jako AnkiWeb, choć nie są synchronizacją.
- Sprzężenia zmian pochodzą z historii, a nie z zależności w kodzie. Należy je zweryfikować w artefakcie 2 (struktura). Granice obszarów są takie same jak w artefakcie 1, więc kod i jego layouty to osobne obszary.
