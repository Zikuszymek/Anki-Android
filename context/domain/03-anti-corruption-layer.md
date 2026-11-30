---
title: "Anti-Corruption Layer: ocena odpowiedzi (rating) nad backendem Anki"
created: 2026-11-30
type: refactor-plan
artifact: anti-corruption-layer
repo_root: .
head: c3ffc7cc79
library: "io.github.david-allison:anki-backend-android / anki-backend-core 0.1.77-anki26.09.4 (gradle/libs.versions.toml:78, :197-199); pakiety anki.* (protobuf) i net.ankiweb.rsdroid"
path_alias: "app/ = AnkiDroid/src/main/java/com/ichi2/anki/ · lib/ = libanki/src/main/java/com/ichi2/anki/libanki/ · ac/ = anki-common/src/main/kotlin/com/ichi2/anki/ · browse/ = feature/browse/src/main/java/com/ichi2/anki/ · api/ = api/src/main/java/com/ichi2/anki/ · gen/ = anki-backend-core-0.1.77-anki26.09.4-sources.jar!/"
evidence: context/domain/evidence/4-acl-dependency-inventory.md
glossary: context/domain/glossary.md
previous: context/domain/01-domain-distillation.md
---

# Anti-Corruption Layer: ocena odpowiedzi (rating)

Plan refaktoru. Kod produkcyjny nie jest zmieniany. Oznaczenia: **[E]** fakt sprawdzony w kodzie lub w źródle, **[I]** wniosek, którego nie sprawdzono w runtime. Cytaty upstream (`ankitects/anki`, gałąź `main`) przeczytano 2026-11-30. AnkiDroid używa backendu `anki26.09.4`, więc upstream `main` może się od niego różnić w szczegółach.

## Podsumowanie

Najgorzej przeciekającą zależnością jest **backend Anki** (`anki-backend-android`, pakiety `anki.*` i `net.ankiweb.rsdroid`). Znają go 135 pliki produkcyjne w 5 modułach i 115 plików testowych [E]. Całego backendu nie da się schować w jednym kroku: `libanki` celowo go odzwierciedla, a 1:1 z `pylib` to deklarowany cel. Dlatego plan dzieli przeciek na kanały i wybiera najgorszy: **ocenę odpowiedzi** (`anki.scheduler.CardAnswer.Rating`).

Ta jedna czteroelementowa wartość domenowa ma dziś 10 reprezentacji i 4 różne polityki dla wartości `UNRECOGNIZED`, której domena w ogóle nie zna. Mapowanie liczb robione jest ręcznie (`ease.value - 1`) w publicznym API. Import typu siedzi w 2 modułach Gradle: 11 plików w `:AnkiDroid` i 2 w `:libanki`. Ocena przechodzi przez 5 warstw: libanki, ViewModel, widoki (View i Compose), dialog oraz kod integracji dwóch publicznych kontraktów (ContentProvider dla AnkiDroid API i JS API). Same kontrakty (`:api`, `js-api.js`) typu z backendu nie znają (sekcja 3.6). Ostatnia wymiana typu oceny (ankidroid/Anki-Android#18968) dotknęła 24 pliki.

Projekt: value object `Rating` w `:anki-common` (bez importu z backendu), wąski port `CardAnswering` (5 operacji) i adapter `BackendCardAnswering`, który jako jedyny poza `libanki` importuje `anki.scheduler.CardAnswer`. Po refaktorze `grep` po tym prefiksie w `:AnkiDroid`, `:anki-common`, `:feature:browse` i `:widgets` zwraca tylko plik adaptera. Dziś zwraca 11 plików.

To pierwszy krok, nie pełna izolacja. 5 z tych 11 plików importuje też inne typy backendu, więc po refaktorze backend dalej zna około 79 z dzisiejszych 85 plików produkcyjnych `:AnkiDroid`. Port nadal używa typów `libanki` (`Collection`, `Card`, `CurrentQueueState`), a `CurrentQueueState.states` to protobuf (sekcja 4.4).

## 0. Kontekst (krok 0)

### Stack i warstwy

- Kotlin (+ trochę Javy), Android, Gradle multi-module (`settings.gradle.kts`), katalog wersji `gradle/libs.versions.toml`.
- Silnik domeny to biblioteka Rust w Maven `anki-backend-android` / `anki-backend-core` (`gradle/libs.versions.toml:78`, `:197-199`). Kotlinowy kod klienta jest generowany z `anki:proto`, zgodnie z `libanki/README.md:32-33`.
- Warstwy (moduły i pakiety):

| warstwa | moduł / pakiet | rola |
|---|---|---|
| backend (zewnętrzny) | `anki.*`, `net.ankiweb.rsdroid` | protobuf + RPC, poza repo |
| port upstreamu | `:libanki` (JVM) | „1:1 port of Anki's pylib” (`libanki/README.md:3`) |
| wspólne domenowe | `:anki-common` | typy zależne od `:libanki`, których nie ma w `pylib` (`anki-common/README.md:7`) |
| aplikacja | `:AnkiDroid`: ViewModel (`*ViewModel.kt`), UI (Activity/Fragment/View/Compose), integracje (`app/provider/`, `app/AnkiDroidJsAPI.kt`) | ekrany i punkty wejścia |
| funkcje | `:feature:browse`, `:widgets` | moduły wydzielone z `:AnkiDroid` |
| kontrakt publiczny | `:api` (minSdk 16, LGPL) | `FlashCardsContract`, `AddContentApi` |

### Co dokumenty deklarują o oddzieleniu

Repo nie ma `prd.md` ani `tech-stack.md`. Deklaracje są w README modułów:

| deklaracja | źródło |
|---|---|
| `:libanki` ma definiować typy domenowe i owijać backend Rust: „defining core domain types and wrapping the Rust backend” | `libanki/README.md:3` |
| `:libanki` „defines domain types (`CardId` etc...)” | `anki-common/README.md:18` |
| Pakiet `com.ichi2.anki.backend` istnieje, żeby backend był „more easily consumable by an Android app” | `app/backend/README.md:3` |
| Podział: `libAnki` (logika biznesowa) i `AnkiDroid` (kod Android) | `common/README.md:31-32` |
| `:common` definiuje interfejsy (np. `CrashReportService`, `UsageAnalytics`) inicjalizowane w `AnkiDroid` | `common/README.md:9`, `:15` |
| `org.json` celowo jako `compileOnly` | `libanki/README.md:11` |

Żaden dokument nie mówi wprost „backend ma być wymienialny”. Mówią coś słabszego i dla tej analizy ważniejszego: **backend ma być owinięty, a typy domenowe definiuje warstwa nad nim**. Słownik domeny przypisuje jednak terminowi „rating” typ z protobufu: `CardAnswer.Rating` (`context/domain/glossary.md:21`).

## 1. Identyfikacja przeciekających zależności (krok 1)

Metoda: `grep -rnE '^import <prefiks>'` po `src/main` i `src/test` wszystkich modułów. Pełne listy `plik:linia` są w [evidence/4-acl-dependency-inventory.md](evidence/4-acl-dependency-inventory.md). Typy znane bez importu (przez wnioskowanie typu) dopisuję ręcznie w sekcji 3.

| id | zależność / kanał | pliki main (moduły) | pliki test | sygnały przecieku |
|---|---|---|---|---|
| K1 | backend: `anki.*` ∪ `net.ankiweb.rsdroid` | **135** (app 85, lib 26, ac 19, browse 4, widgets 1) | 115 | typy protobuf w sygnaturach UI, ViewModeli i kontraktów publicznych; to samo RPC wołane przez `libanki` i bezpośrednio z UI; 4 moduły dokładają backend do classpath mimo fasady (sekcja 3.6) |
| K1.1 | ocena odpowiedzi `anki.scheduler.CardAnswer` | 13 (app 11, lib 2) + 1 bez importu | 21 | 10 reprezentacji, 4 polityki `UNRECOGNIZED`, arytmetyka offsetu, kolejność pozycyjna, RPC z dialogu (sekcja 3) |
| K1.2 | wyszukiwanie `anki.search.SearchNode` | 11 (app 7, browse 2, ac 1, lib 1) | 5 | budowa zapytań w UI i ViewModelach; częściowe ACL już jest (`browse/browser/search/SearchString.kt:44`) |
| K1.3 | zmiany `anki.collection.OpChanges` | 39 (app 30, lib 5, ac 3, widgets 1) | 15 | subskrybenci czytają flagi protobufu; dystrybucję pośredniczy `ac/observability/ChangeManager.kt` |
| K1.4 | błędy `net.ankiweb.rsdroid.BackendException` / `exceptions` | 26 (app 14, ac 6, lib 5, browse 1) | 36 | UI łapie typy backendu (`app/InitialActivity.kt:97-103`, `ac/dialogs/CreateDeckDialog.kt:257-261`); **dopasowanie po treści komunikatu** backendu (`ac/CoroutineHelpers.kt:756`, `:901`) |
| K1.5 | konfiguracja `anki.config.ConfigKey` | 7 (lib 4, ac 2, app 1) | 3 | prawie w całości w `lib`/`ac` |
| K3 | `org.json` | 28 (app 12, lib 11, common 3, ac 2) | 28 | typy `libanki` owijają `JSONObject`; celowe (`libanki/README.md:11`), lustro słowników `pylib` |
| K4 | ACRA `org.acra` | 6 (app) | 5 | port zadeklarowany (`common/README.md:15`), adapter jest, ale 2 pliki go omijają: `app/multimediacard/impl/MultimediaEditableNote.kt:20` (`IOUtils`), `app/servicelayer/DebugInfoService.kt:15` (`Installation`) |
| K5 | WorkManager `androidx.work` | 10 (app) | 14 | `NetworkType` w polityce synchronizacji (`app/sync/MeteredSyncPolicy.kt:5`) i w aktywności (`app/DeckPicker.kt:75-77`) |
| K6 | Media3 `androidx.media3` | 5 (app) | 4 | typ `Player` w ViewModelach (`app/noteeditor/AudioRecordingViewModel.kt:8`, `app/ui/windows/reviewer/audiorecord/CheckPronunciationViewModel.kt:7`); 3 osobne konstrukcje `ExoPlayer` |
| K7 | Seismic `com.squareup.seismic` | 4 | 0 | wrapper jest (`app/android/AnkiShakeDetector.kt:9`), ale 3 pliki UI importują `ShakeDetector` bezpośrednio (`AnkiDroid/src/main/java/com/ichi2/ui/GesturePicker.kt:21`, `app/AbstractFlashcardViewer.kt:169`, `app/ui/windows/reviewer/ReviewerFragment.kt:86`) |
| — | Timber `timber.log` | 316 w 8 modułach | 38 | wykluczony: fasada logowania, nie typ domenowy |

Pozostałe biblioteki (OkHttp, jsoup, commons-*, protobuf runtime, slf4j, SearchPreference, drawer, semver, ProcessPhoenix, cropper, colorpicker, kotlinx.serialization) siedzą w jednym adapterze albo w jednej warstwie. Lista jest w pliku dowodowym.

## 2. Klasyfikacja i wybór #1 (krok 2)

Osie: **(a)** zasięg (warstwy, pliki), **(b)** ryzyko i koszt wymiany lub zmiany biblioteki dziś, **(c)** rozjazd z deklaracją w dokumentach. Skala 1–3.

| id | (a) zasięg | (b) ryzyko / koszt | (c) intencja vs kod | suma | uzasadnienie |
|---|---|---|---|---|---|
| **K1.1 rating** | 3: 5 warstw (w tym kod integracji dwóch kontraktów publicznych), 2 moduły | 3: ostatnia wymiana typu = 24 pliki (#18968); ręczny offset w API; 4 polityki dla `UNRECOGNIZED` | 3: termin Core ze słownika ma typ protobufu; `libanki` miał „owijać” backend | **9** | najsilniejszy sygnał zduplikowanej rekonstrukcji (10 reprezentacji, test pilnujący ręcznej synchronizacji enumów); rdzeń domeny |
| K1.4 błędy | 3: 4 moduły, 26 plików | 3: dopasowanie po tekście komunikatu psuje się po cichu przy zmianie brzmienia | 2 | 8 | **#2, następny kanał**. Obsługa jest częściowo scentralizowana (`ac/CoroutineHelpers.kt:184-210`), a mini-ACL już istnieje (`SearchString.kt:44`) |
| K1.3 OpChanges | 3: 39 plików | 2: płytkie odczyty flag; dystrybucję robi `ChangeManager` | 1 | 6 | upstream `aqt` też używa `OpChanges` w GUI; koszt konformizmu akceptowany |
| K1.2 SearchNode | 2 | 2 | 1 | 5 | częściowo zamknięte w `browse/browser/search/` |
| K4 ACRA | 1 | 1 | 3 | 5 | jasny rozjazd z deklaracją portu, ale 2 linie poprawki; to quick win, nie #1 |
| K3 org.json | 3 | 1 | 1 | 5 | celowe i udokumentowane |
| K6 Media3 | 2 | 1 | 1 | 4 | `Player` w ViewModelu to przeciek, ale lokalny |
| K7 Seismic | 1 | 1 | 2 | 4 | wrapper jest i jest omijany |
| K5 WorkManager | 1 | 1 | 1 | 3 | platforma Android, jedna warstwa |

**Wybór: K1.1, ocena odpowiedzi.** Uzasadnienie:

1. **Rdzeń domeny.** „Rating” należy do subdomeny Core „Nauka i harmonogram” (`context/domain/01-domain-distillation.md:46`, T-05). Według DDD ACL chroni najpierw model rdzenia, a dopiero potem infrastrukturę (K1.4).
2. **Duplikacja jest zmierzona, nie domniemana.** Jest 10 reprezentacji (3.1) i test, który istnieje tylko po to, żeby dwa enumy się nie rozjechały (`AnkiDroid/src/test/java/com/ichi2/anki/EaseTest.kt:13-17`).
3. **Przeciek sięga kontraktów publicznych.** Chodzi o AnkiDroid API (`FlashCardsContract.ReviewInfo.EASE`) i JS API (`answerEase1..4`). Zmiana numeracji w protobufie trafiłaby do aplikacji firm trzecich przez ręczne `- 1`.
4. **Koszt wymiany jest zmierzony.** ankidroid/Anki-Android#18968 („refactor: replace Ease enum”, scalony 2025-07-30) zamienił własny enum na `CardAnswer.Rating` w 24 plikach. Autor uzasadnił to tak: „it was redundant to have two classes with the same objective”.
5. **Wycinek jest mały i sprawdzalny.** To 13 plików, z kryterium grep do zera. Dobrze nadaje się na pierwszy ACL, który ustala wzorzec dla K1.4 i K1.2.

**Sygnał przeciwny, który trzeba uszanować.** #18968 to świadoma decyzja maintainerów: domeną ma być typ backendu, a powodem była redundancja. Ten plan nie przywraca więc „drugiej klasy z tym samym celem”. Zastępuje typ backendu w warstwach nad `libanki` jednym typem domenowym. Usuwa też redundancje, których #18968 nie ruszył: przestarzały `Ease` w `libanki`, mapowania pozycyjne, polityki `UNRECOGNIZED`. Po refaktorze liczba typów oceny widocznych w `:AnkiDroid` spada z 3 do 2: domenowy `Rating` i zamrożony publiczny `api.Ease`. To decyzja dla właściciela, opisana w Q-1 (sekcja 8).

## 3. Diagnoza (krok 3)

### 3.1 Dziesięć reprezentacji jednej oceny

| # | reprezentacja | wartości | gdzie | rola |
|---|---|---|---|---|
| 1 | `anki.scheduler.CardAnswer.Rating` | `AGAIN(0)`…`EASY(3)`, `UNRECOGNIZED(-1)` | `gen/anki/scheduler/CardAnswer.java:27-40` | typ backendu, dziś też „domenowy” |
| 2 | `com.ichi2.anki.libanki.sched.Ease` `@Deprecated` | 1..4 | `lib/sched/Ease.kt:11-23` | nadal używany w produkcji przez API: `app/provider/CardContentProvider.kt:745-757`, `:1296` |
| 3 | `com.ichi2.anki.api.Ease` | `EASE_1..4` = 1..4 | `api/api/Ease.kt:11-18` | kontrakt publiczny (`api/FlashCardsContract.kt:1064-1068`, `:1154-1155`) |
| 4 | `AnswerButtons` | `AGAIN`…`EASY` | `app/reviewer/AnswerButtons.kt:19-68` | enum UI z opisem semantyki |
| 5 | `Grade` (prywatny) | 4 wpisy opakowujące #1 | `app/dialogs/GradeNowDialog.kt:109-118` | dialog „Grade now” |
| 6 | `ViewerCommand.ANSWER_*` | 4 | `app/cardviewer/ViewerCommand.kt:20-23` | skróty starego ekranu nauki |
| 7 | `ViewerAction.ANSWER_*` | 4 | `app/preferences/reviewer/ViewerAction.kt:95-98` | skróty nowego ekranu nauki |
| 8 | endpointy JS `answerEase1..4` | 1..4 w nazwie | `AnkiDroid/src/main/assets/scripts/js-api.js:70-73` → `app/AnkiDroidJsAPI.kt:422-440` | kontrakt dla autorów talii |
| 9 | sygnał WebView `ANSWER_ORDINAL_1..4` | 1..4 | `app/AbstractFlashcardViewer.kt:2548-2563` | `card.js` → stary ekran |
| 10 | pozycja na liście `describeNextStates` | indeks 0..3 | `app/Reviewer.kt:1460-1464`, `app/ui/windows/reviewer/AnswerButtonsNextTime.kt:16` | etykiety „następny raz” |

Obok jest jeszcze `AutomaticAnswerAction` / `AnswerAction` (`app/reviewer/AutomaticAnswer.kt:310-322`, `app/ui/windows/reviewer/autoadvance/AnswerAction.kt:8-15`). To dwie ręczne kopie enuma backendu `DeckConfig.Config.AnswerAction`, w którym `GOOD=2`, `HARD=3`, czyli odwrotnie niż w `Rating` (`gen/anki/deck_config/DeckConfig.java:1257-1273`). To osobny kanał (`deck_config`). Wpisuję go w „Czego nie robimy”.

Samo wejście z UI zamienia się na protobufową ocenę w **siedmiu** miejscach, każde z literałami `Rating.AGAIN…EASY`:
- `app/AbstractFlashcardViewer.kt:420-437` (id widoku), `:1677-1692` (`ViewerCommand`), `:2548-2563` (sygnał WebView);
- `app/AnkiDroidJsAPI.kt:422-440` (JS API);
- `app/ui/windows/reviewer/ReviewerViewModel.kt:756-759` (`ViewerAction`);
- `app/ui/windows/reviewer/AnswerArea.kt:77-101` (Compose);
- `app/dialogs/GradeNowDialog.kt:114-117`.

Odwrotnie, z oceny na coś innego, dzieje się to w pięciu miejscach:
- `app/AbstractFlashcardViewer.kt:1872-1876` → przycisk;
- `app/ui/windows/reviewer/ReviewerViewModel.kt:193-197` → `ViewerAction`, czyli w pętli Rating → ViewerAction → Rating w tym samym pliku;
- `app/ui/windows/reviewer/AnswerFeedbackView.kt:43-47` → ikona;
- `app/reviewer/PreviousAnswerIndicator.kt:39-55` → wskaźnik;
- `lib/sched/Scheduler.kt:700-704` → stan harmonogramu.

### 3.2 Cztery polityki dla wartości, której domena nie zna

`UNRECOGNIZED` to artefakt protobufu. Kontrakt biblioteki [E]:
- `getRating()` zwraca `UNRECOGNIZED` dla nieznanej liczby z wire (`gen/anki/scheduler/CardAnswer.java:266-267`);
- `getNumber()` na `UNRECOGNIZED` rzuca `IllegalArgumentException` (`:62-67`);
- `forNumber(int)` zwraca `null` dla liczb spoza zakresu (`:80-88`).

W AnkiDroid oceny nie przychodzą z wire. Powstają tylko z literałów, więc gałąź jest martwa [I]. Kotlin wymusza ją jednak w każdym wyczerpującym `when`. Każdy autor wybrał inną politykę:

| polityka | miejsce |
|---|---|
| nic nie rób | `app/AbstractFlashcardViewer.kt:1876`, `app/reviewer/PreviousAnswerIndicator.kt:55` |
| `return` (cicho zignoruj odpowiedź) | `app/ui/windows/reviewer/ReviewerViewModel.kt:197` |
| `throw IllegalArgumentException("Invalid rating")` | `app/ui/windows/reviewer/AnswerFeedbackView.kt:47` |
| `TODO("invalid ease")` (`NotImplementedError`) | `lib/sched/Scheduler.kt:704` |

To podręcznikowy przeciek kształtu biblioteki: domena ma 4 wartości, a kod UI obsługuje 5.

### 3.3 Arytmetyka offsetu i kolejność pozycyjna

- Publiczne API przyjmuje 1..4, a protobuf ma 0..3. Konwersja przechodzi przez przestarzały enum i ręczne `- 1`: `Ease.fromValue(values.getAsInteger(key))` (`app/provider/CardContentProvider.kt:754-756`), potem `CardAnswer.Rating.forNumber(ease.value - 1)` (`:1304`).
- Dla liczby spoza 1..4 `Ease.fromValue` rzuca `NoSuchElementException` z `entries.first { … }` (`lib/sched/Ease.kt:22`). Tak się dziś dzieje dla wejścia z aplikacji firm trzecich [E w kodzie]. Skutek po drugiej stronie Bindera nie był sprawdzony [I].
- Etykiety dla API powstają w pętli `forNumber(i)` dla `i` w 0..3 (`app/provider/CardContentProvider.kt:424-428`). Pętla zakłada, że numery protobufu są ciągłe od 0. Każde wywołanie `nextIvlStr` osobno pobiera stany z backendu (`lib/sched/Scheduler.kt:208-214`), czyli 4 RPC na kartę.
- Etykiety dla ekranów nauki zakładają, że lista z `describeNextStates` ma kolejność numerów oceny. Stary ekran robi `labels[0]…labels[3]` (`app/Reviewer.kt:1460-1464`), nowy destrukturyzuje `(again, hard, good, easy)` (`app/ui/windows/reviewer/AnswerButtonsNextTime.kt:16`). Kontrakt jest opisany tylko jako „The time labels for the four answer buttons” (`lib/sched/Scheduler.kt:125`).

### 3.4 Cztery ścieżki zapisu oceny, jedna z pominięciem `libanki`

| ścieżka | wywołanie | licznik timeboxa | publikacja zmian |
|---|---|---|---|
| stary ekran nauki | `sched.answerCard(state, rating)` w `undoableOp` (`app/Reviewer.kt:1584-1587`) → `lib/sched/Scheduler.kt:132-138` | w `libanki` | tak |
| nowy ekran nauki | rozszerzenie `Scheduler.answerCard(card, states, rating)` (`app/utils/ext/Scheduler.kt:11-18`, kopia `lib/sched/Scheduler.kt:141-152` bez RPC), potem `undoableOp { sched.answerCard(answer) }` (`app/ui/windows/reviewer/ReviewerViewModel.kt:530-539`) | w rozszerzeniu w `app/` | tak |
| AnkiDroid API i ścieżka testowa starego widoku | `sched.answerCard(card, rating)` (`app/provider/CardContentProvider.kt:1304`, `app/AbstractFlashcardViewer.kt:877-881`) → przeciążenie opisane jako „Legacy path, used by tests.” (`lib/sched/Scheduler.kt:140`), choć używa go produkcyjne API | w `libanki` | nie |
| „Grade now” | `this.backend.gradeNow(ids, grade.rating)` (`app/dialogs/GradeNowDialog.kt:76`): **surowe RPC `net.ankiweb.rsdroid.Backend` z dialogu UI**, `libanki` nie ma opakowania (`:39` odsyła wprost do `Backend.gradeNow`) | — | tak |

To samo SDK jest wołane po obu stronach granicy `libanki`: przez fasadę w ekranach nauki i z jej pominięciem w dialogu.

### 3.5 Rozbieżna reguła pijawki (leech) między ekranami

- Stary ekran: `wasLeech = sched.stateIsLeech(state.states.again)` i komunikat tylko gdy `rating == Rating.AGAIN && wasLeech` (`app/Reviewer.kt:1586`, `:1590`).
- Nowy ekran: `sched.stateIsLeech(answer.newState)` dla każdej oceny (`app/ui/windows/reviewer/ReviewerViewModel.kt:543`). Tak samo robi upstream `aqt`: `if sched.state_is_leech(answer.new_state):` w `qt/aqt/reviewer.py` (`_answerCard` → `after_answer`).
- Backend (upstream `rslib`): `leeched` ustawia tylko `ReviewState::answer_again` (`rslib/src/scheduler/states/review.rs`). `answer_hard`/`good`/`easy` i stany relearning przenoszą flagę przez `..self` bez zerowania (`review.rs`, `relearning.rs`). Hard, Good i Easy ze stanu po pijawce mogą więc zwrócić `leech = true` [E upstream, I dla `anki26.09.4`].
- Wniosek [I]: po pijawce nowy ekran może pokazać komunikat „karta była pijawką” także po Good, a stary nie. To reguła domenowa rozproszona po dwóch ekranach i wyliczana z typu backendu. Pokrewny rozjazd: `isSuspended = card.queue.code < 0` liczy też zakopane karty (`app/ui/windows/reviewer/ReviewerViewModel.kt:546`; raport 01, T-08).

### 3.6 Przeciek przez granice modułów

- `:libanki` deklaruje backend jako `implementation` (`buildSrc/src/main/kotlin/com/ichi2/anki/gradle/BackendDependencies.kt:38`, wywołanie w `libanki/build.gradle.kts:14`), czyli formalnie go nie eksportuje. Jego publiczne ABI ma jednak typy backendu, np. `answerCard(…, rating: Rating)` (`lib/sched/Scheduler.kt:132-134`). Każdy konsument musi więc dołożyć backend do własnego classpath. Robią to `ac` (`anki-common/build.gradle.kts:30`), `:feature:browse` (`feature/browse/build.gradle.kts:29`), `:widgets` (`widgets/build.gradle.kts:23`) i `:AnkiDroid` (`AnkiDroid/build.gradle.kts:811`). `:widgets` dociąga całe AAR backendu dla jednego importu (`widgets/src/main/java/com/ichi2/widget/DayRolloverAlarm.kt:13`). Odpowiednikiem „biblioteki serwerowej w bundlu klienta” jest tu **typ protobufu w Compose i w stanie ViewModelu**:
  - `onRatingClicked: (Rating) -> Unit` w composable (`app/ui/windows/reviewer/AnswerArea.kt:48`);
  - `MutableSharedFlow<Rating>()` jako strumień stanu dla UI (`app/ui/windows/reviewer/ReviewerViewModel.kt:106`), konsumowany przez fragment bez importu typu (`app/ui/windows/reviewer/ReviewerFragment.kt:239-240`, `:407`);
  - parametr `cardOrdinal: Rating` w publicznej metodzie aktywności (`app/AbstractFlashcardViewer.kt:1087`) wołanej z JS API.
- Kontrakty wire są dziś czyste: `:api` nie zna backendu, a `js-api.js` posługuje się nazwami. Mapowanie z kontraktu na protobuf siedzi jednak w kodzie integracji, a nie w jednej warstwie.

### 3.7 Intencja vs kod

| intencja (cytat) | kod |
|---|---|
| `:libanki` „defining core domain types and wrapping the Rust backend” (`libanki/README.md:3`) | `:libanki` nie ma typu oceny. Jego jedyny własny typ (`Ease`) jest `@Deprecated("use CardAnswer.Rating")` (`lib/sched/Ease.kt:11`), a UI używa typu backendu bezpośrednio (11 plików w `app/`) |
| `com.ichi2.anki.backend` ma robić backend „more easily consumable” (`app/backend/README.md:3`) | żadna konwersja oceny nie mieszka w `…/backend/`, a `gradeNow` omija i ten pakiet, i `libanki` |
| słownik: „rating … nie nazywaj tego ease, `Ease` (przestarzałe), EASE_1..4” (`context/domain/glossary.md:21`) | `ease`, `currentEase`, `easeButton1..4`, `answerEase1..4`, `blockBasedOnEase` (`app/reviewer/EaseButton.kt:94`, `:107`), `stateFromEase` (`lib/sched/Scheduler.kt:695`); raport 01, B-02 (`01-domain-distillation.md:135`) |
| oba enumy „should be kept in sync” (`lib/sched/Ease.kt:6`, `api/api/Ease.kt:6`) | synchronizację pilnuje test, nie typ (`EaseTest.kt:13-17`); komentarz w `api/api/Ease.kt:6` wskazuje nieistniejący już `com.ichi2.anki.Ease` |

## 4. Projekt ACL (krok 4)

### 4.1 Rozmieszczenie

```text
:libanki            (bez zmian: konformista wobec pylib; Scheduler nadal przyjmuje CardAnswer.Rating)
   ▲
:anki-common
   com.ichi2.anki.model          ← DOMENA: Rating, NextIntervals, AnswerOutcome, port CardAnswering
   com.ichi2.anki.backend        ← ACL/ADAPTER: BackendCardAnswering (+ internal Rating ↔ BackendRating)
   ▲
:AnkiDroid  (UI, ViewModel, ContentProvider, JS API) — zna tylko com.ichi2.anki.model
:api        (bez zmian: api.Ease = zamrożony kontrakt wire 1..4)
```

Dlaczego `:anki-common`, a nie `:libanki`: README `:libanki` wymaga „strong justification” dla kodu spoza `pylib` (`libanki/README.md:22-24`). `:anki-common` jest przeznaczony dokładnie na „common types … which depend on `:libanki` and are not part of `pylib`” (`anki-common/README.md:7`). Pakiety `model` (`ac/model/FullDeckName.kt`) i `backend` (`ac/backend/BackendLocales.kt`) już tam istnieją. `:libanki` zostaje lustrem `pylib`: upstream `build_answer` też przyjmuje `rating: CardAnswer.Rating.V` (`pylib/anki/scheduler/v3.py`). Granicą ACL jest więc **`libanki` → aplikacja**, tak jak w upstream. Tam GUI Qt zamienia numer przycisku na ocenę w jednym miejscu, `V3CardInfo.rating_from_ease` (`qt/aqt/reviewer.py`).

### 4.2 Value object `Rating` (domena; jedyne miejsce wiedzy o kształcie po stronie domeny)

```kotlin
// ac/model/Rating.kt — NIE importuje niczego z anki.* ani net.ankiweb.rsdroid
package com.ichi2.anki.model

/**
 * Ocena odpowiedzi (słownik: „rating”). Kolejność wpisów = kolejność przycisków.
 * buttonNumber 1..4 to forma trwała i wire:
 *  - AnkiDroid API: FlashCardsContract.ReviewInfo.EASE == api.Ease.value
 *  - JS API: answerEase{buttonNumber}; card.js: ANSWER_ORDINAL_{buttonNumber}
 *  - revlog.ease (1 = Again; lib/sched/Scheduler.kt:583-587), poza tym planem
 */
enum class Rating(val buttonNumber: Int) {
    AGAIN(1), HARD(2), GOOD(3), EASY(4);

    /** Pomyłka (lapse): zwiększa licznik pomyłek karty. */
    val isLapse: Boolean get() = this == AGAIN

    companion object {
        /** null dla wartości spoza 1..4; decyzja, co z tym zrobić, należy do wołającego. */
        fun fromButtonNumber(n: Int): Rating? = entries.firstOrNull { it.buttonNumber == n }
    }
}
```

Nie ma `UNRECOGNIZED` ani `forNumber`. Nie ma też numeracji 0..3: ona należy do backendu i zna ją tylko adapter (4.5).

### 4.3 Dane wynikowe dla UI

```kotlin
// ac/model/NextIntervals.kt
/** Gotowe etykiety „następny raz” dla każdej oceny, np. „10m”, „1.7mo”. */
class NextIntervals(private val labels: Map<Rating, String>) {
    init { require(labels.keys == Rating.entries.toSet()) }
    operator fun get(rating: Rating): String = labels.getValue(rating)
}

// ac/model/AnswerOutcome.kt
data class AnswerOutcome(
    val cardId: CardId,
    val rating: Rating,
    /** null = karta nie jest pijawką po odpowiedzi. Reguła: stan po odpowiedzi (jak upstream aqt). */
    val leech: Leech?,
) {
    /** cardSuspended = queue.buriedOrSuspended() jak dziś (lib/Consts.kt:63); nazewnictwo: raport 01 T-08. */
    data class Leech(val cardSuspended: Boolean)
}
```

### 4.4 Port `CardAnswering` (wąski interfejs domenowy)

```kotlin
// ac/model/CardAnswering.kt
interface CardAnswering {
    // — ekrany nauki: korutyny, kolejka kolekcji, wpis cofania + ChangeManager —
    suspend fun nextIntervals(queue: CurrentQueueState): NextIntervals
    suspend fun answer(queue: CurrentQueueState, rating: Rating, initiator: Any? = null): AnswerOutcome
    suspend fun gradeNow(cardIds: List<CardId>, rating: Rating)

    // — AnkiDroid API (ContentProvider): wątek Bindera, kolekcja w ręku wołającego,
    //   bez publikacji zmian, czyli zachowanie jak dziś —
    fun nextIntervals(col: Collection, card: Card): NextIntervals
    fun answer(col: Collection, card: Card, rating: Rating)

    companion object   // punkt zaczepienia dla fabryki w adapterze
}
```

Dlaczego te 5 metod: to dokładnie operacje, które dziś przekazują ocenę do backendu (sekcja 3.4 plus dwie ścieżki etykiet z 3.3). Sygnatury mają tylko typy domenowe i typy `libanki` (`Card`, `CardId`, `Collection`, `CurrentQueueState`). Te ostatnie są dozwolone, bo `libanki` to warstwa konformisty. `CurrentQueueState.states` nadal jest protobufem (`lib/sched/Scheduler.kt:75-79`). Adapter tylko go przekazuje, a UI nie czyta go w kontekście oceny. Schowanie `SchedulingStates` to osobny kanał (sekcja 7).

### 4.5 Adapter `BackendCardAnswering` (jedyne miejsce wiedzy o kształcie biblioteki)

```kotlin
// ac/backend/BackendCardAnswering.kt
package com.ichi2.anki.backend

import anki.scheduler.CardAnswer.Rating as BackendRating   // jedyny import CardAnswer poza :libanki

internal fun Rating.toBackend(): BackendRating = when (this) {          // wyczerpujący po domenie,
    Rating.AGAIN -> BackendRating.AGAIN                                  // nie może zwrócić UNRECOGNIZED,
    Rating.HARD  -> BackendRating.HARD                                   // więc getNumber() nigdy nie rzuci
    Rating.GOOD  -> BackendRating.GOOD
    Rating.EASY  -> BackendRating.EASY
}

internal fun BackendRating.toDomainOrNull(): Rating? = when (this) {     // jedna polityka dla UNRECOGNIZED
    BackendRating.AGAIN -> Rating.AGAIN; BackendRating.HARD -> Rating.HARD
    BackendRating.GOOD -> Rating.GOOD;   BackendRating.EASY -> Rating.EASY
    BackendRating.UNRECOGNIZED -> null.also { Timber.w("unrecognized backend rating") }
}

/** describeNextStates zwraca etykiety w kolejności numerów BackendRating (0..3). */
private fun List<String>.toNextIntervals(): NextIntervals {
    check(size == BackendRating.entries.size - 1)  // bez UNRECOGNIZED
    return NextIntervals(Rating.entries.associateWith { this[it.toBackend().number] })
}

internal object BackendCardAnswering : CardAnswering {
    override suspend fun nextIntervals(queue) =
        withCol { sched.describeNextStates(queue.states).toNextIntervals() }

    override suspend fun answer(queue, rating, initiator): AnswerOutcome {
        lateinit var answer: CardAnswer
        undoableOp(initiator) {
            answer = sched.buildAnswer(queue.topCard, queue.states, rating.toBackend())
            sched.answerCard(answer).also { sched.numberOfAnswersRecorded += 1 }
        }
        return withCol {
            val leech = if (sched.stateIsLeech(answer.newState)) {
                queue.topCard.load(this)
                AnswerOutcome.Leech(cardSuspended = queue.topCard.queue.buriedOrSuspended())
            } else null
            AnswerOutcome(queue.topCard.id, rating, leech)
        }
    }

    override suspend fun gradeNow(cardIds, rating) {
        undoableOp { backend.gradeNow(cardIds, rating.toBackend()) }
    }

    override fun nextIntervals(col, card) =      // bez zmiany wyniku API: nextIvlStr, a nie describeNextStates
        NextIntervals(Rating.entries.associateWith { col.sched.nextIvlStr(card, it.toBackend()) })

    override fun answer(col, card, rating) = col.sched.answerCard(card, rating.toBackend())
}

fun CardAnswering.Companion.backend(): CardAnswering = BackendCardAnswering
```

Konsumenci dostają port przez parametr z wartością domyślną, np. `class ReviewerViewModel(…, private val answering: CardAnswering = CardAnswering.backend())`. Testy mogą podstawić fałszywą implementację.

### 4.6 Rozważone alternatywy

| opcja | dlaczego nie |
|---|---|
| B. Zostawić `CardAnswer.Rating` jako typ domenowy i dodać pomocnicze mapowania | nie usuwa gałęzi `UNRECOGNIZED` z wyczerpujących `when` w UI (3.2): to wymusza typ, nie pomocnik. Proto dalej siedzi w Compose i w stanie ViewModelu |
| C. Typ domenowy w `:libanki` | sprzeczne z `libanki/README.md:22-24` (kod spoza `pylib` wymaga mocnego uzasadnienia) i z upstream, gdzie `pylib` przyjmuje proto |
| D. `typealias Rating = CardAnswer.Rating` | zmienia tylko import; kształt biblioteki (`UNRECOGNIZED`, 0..3) zostaje |
| E. Przywrócić `libanki.sched.Ease` jako domenę | odwraca #18968 w tym samym miejscu i z tą samą redundancją; `Ease` nie ma właściwego modułu ani nazwy ze słownika |

## 5. Dowód izolacji i before/after (krok 5)

### 5.1 Co dotyka zmiana w bibliotece

| zmiana w backendzie | dziś dotyka | po refaktorze dotyka |
|---|---|---|
| zmiana numeracji `Rating` (np. 1..4) | `CardContentProvider.kt:427`, `:1304` (ciche złe mapowanie w publicznym API) + `lib/sched` | `BackendCardAnswering.kt` (`toBackend`, `toNextIntervals`) + `lib/sched` |
| nowa wartość w `Rating` | każdy wyczerpujący `when`: 4 pliki `app/` (`AbstractFlashcardViewer.kt:1871`, `AnswerFeedbackView.kt:42`, `ReviewerViewModel.kt:192`, `PreviousAnswerIndicator.kt:38`) + `lib/sched/Scheduler.kt:699-705` | `toDomainOrNull` (jedno miejsce decyzji) + `lib/sched` |
| zmiana nazwy pakietu lub typu (`anki.scheduler` → …) | 11 plików `app/` (+1 bez importu) + 17 testów `:AnkiDroid` | 1 plik adaptera + `lib/sched` (+ 4 testy `:libanki`) |
| zmiana kolejności lub długości `describeNextStates` | `Reviewer.kt:1460-1464`, `AnswerButtonsNextTime.kt:16` | `toNextIntervals` (z `check`, które zawiedzie głośno) |
| zmiana sygnatury `Backend.gradeNow` | `GradeNowDialog.kt:76` (warstwa UI) | `BackendCardAnswering.gradeNow` |
| inna reguła pijawki | 2 ekrany z różną logiką | `BackendCardAnswering.answer` |
| podmiana silnika (inny scheduler) | 13 plików main + 21 testów tego kanału + każdy inny kanał K1.x | implementacja `CardAnswering` (dla tego kanału) |

**Czego zmiana nie dotyka nigdy:** tabel (`revlog` należy do backendu), kontraktu `FlashCardsContract.ReviewInfo.EASE` (1..4, `api/FlashCardsContract.kt:1064-1068`), nazw JS API (`js-api.js:70-73`), kluczy skrótów w preferencjach (`ViewerCommand` i `ViewerAction` mapują się na domenowy `Rating`), a także UI i ViewModeli.

### 5.2 Before/after w zduplikowanych miejscach

**Publiczne API (offset i przestarzały enum):**

```kotlin
// BEFORE  app/provider/CardContentProvider.kt:754-756, :1304
ease = com.ichi2.anki.libanki.sched.Ease.fromValue(values.getAsInteger(key))
col.sched.answerCard(cardToAnswer, CardAnswer.Rating.forNumber(ease.value - 1))
// AFTER
rating = Rating.fromButtonNumber(values.getAsInteger(key))
    ?: throw NoSuchElementException(…)        // ten sam typ wyjątku co dziś; zmiana to Q-3
answering.answer(col, cardToAnswer, rating)
```

**Etykiety dla API (pętla po numerach protobufu):**

```kotlin
// BEFORE  :424-428
var i = 0; while (i < buttonCount) { buttonTexts.put(col.sched.nextIvlStr(currentCard, CardAnswer.Rating.forNumber(i))); i++ }
// AFTER
val next = answering.nextIntervals(col, currentCard)
Rating.entries.forEach { buttonTexts.put(next[it]) }
```

**Nowy ekran nauki (pętla Rating → ViewerAction → Rating, gałąź `UNRECOGNIZED -> return`, rozszerzenie-kopia, pijawka):**

```kotlin
// BEFORE  ReviewerViewModel.kt:190-199, :525-547, :756-759 + utils/ext/Scheduler.kt
fun answerCard(rating: Rating) { val action = when (rating) { … Rating.UNRECOGNIZED -> return }; executeAction(action) }
// AFTER  (utils/ext/Scheduler.kt usunięty)
fun answerCard(rating: Rating) = executeAction(rating.toViewerAction())   // UI-owe mapowanie, 4 gałęzie
private suspend fun answerCardInternal(rating: Rating) {
    val outcome = answering.answer(queueState.await() ?: return, rating, initiator = this)
    answerFeedbackFlow.emit(outcome.rating)                               // Flow<com.ichi2.anki.model.Rating>
    outcome.leech?.let { onLeech(it.cardSuspended) }
    updateCurrentCard()
}
```

**Stary ekran nauki (pijawka):**

```kotlin
// BEFORE  Reviewer.kt:1583-1597
undoableOp(this) { sched.answerCard(state, rating).also { wasLeech = sched.stateIsLeech(state.states.again) } }
if (rating == Rating.AGAIN && wasLeech) { … queue.buriedOrSuspended() … }
// AFTER
val outcome = answering.answer(state, rating, initiator = this)
if (outcome.leech != null && rating.isLapse) { … outcome.leech.cardSuspended … }  // dotychczasowa bramka jawnie, Q-2
```

**Etykiety na ekranach nauki (kolejność pozycyjna):**

```kotlin
// BEFORE  Reviewer.kt:1460-1464 / AnswerButtonsNextTime.kt:16
easeButton1!!.nextTime = labels[0] … easeButton4!!.nextTime = labels[3]
val (again, hard, good, easy) = withCol { sched.describeNextStates(state.states) }
// AFTER
val next = answering.nextIntervals(state); easeButtons.forEach { it.nextTime = next[it.rating] }
```

**„Grade now” (surowe RPC z dialogu):**

```kotlin
// BEFORE  GradeNowDialog.kt:76
undoableOp { this.backend.gradeNow(ids, grade.rating) }
// AFTER
answering.gradeNow(ids, grade.rating)       // Grade.rating: com.ichi2.anki.model.Rating
```

**Gałęzie `UNRECOGNIZED` w UI** (`AbstractFlashcardViewer.kt:1876`, `PreviousAnswerIndicator.kt:55`, `AnswerFeedbackView.kt:47`, `ReviewerViewModel.kt:197`) znikają, bo `when` po domenowym `Rating` jest wyczerpujący przy czterech gałęziach.

### 5.3 UI dostaje gotowe dane domenowe

| konsument | dziś dostaje | po refaktorze |
|---|---|---|
| `AnswerArea` (Compose) | `(CardAnswer.Rating) -> Unit` | `(Rating) -> Unit` |
| `ReviewerFragment` / `AnswerFeedbackView` | `Flow<CardAnswer.Rating>` + gałąź `throw` | `Flow<Rating>`, 4 gałęzie |
| przyciski starego ekranu | `List<String>` indeksowana 0..3 | `NextIntervals[rating]` |
| `AnswerButtonsNextTime` | destrukturyzacja listy z backendu | `NextIntervals` |
| komunikat pijawki | wynik `stateIsLeech(SchedulingState)` liczony w UI | `AnswerOutcome.leech` |
| `AnkiDroidJsAPI` / `card.js` | `flipOrAnswerCard(CardAnswer.Rating)` | `flipOrAnswerCard(Rating)` |

### 5.4 Pytania zależne od kontraktu biblioteki: rozstrzygnięcia w ACL

| # | pytanie | kontrakt (źródło) | decyzja, zakodowana w |
|---|---|---|---|
| L-1 | Co z `UNRECOGNIZED`? | `getRating()` zwraca `UNRECOGNIZED` dla nieznanej liczby (`gen/…/CardAnswer.java:266-267`) | `toDomainOrNull()` zwraca `null` + log. Wartość nigdy nie dociera do domeny. Dziś żadna ścieżka nie czyta oceny z wiadomości backendu [E: 0 wywołań `.rating` na `CardAnswer` w `app/`], więc to tylko zabezpieczenie |
| L-2 | Czy `forNumber` jest bezpieczne? | zwraca `null` poza 0..3 (`:80-88`), w Kotlinie jako typ platformowy | `forNumber` nie jest używane poza adapterem; domena ma własne `fromButtonNumber` z jawnym `Rating?` |
| L-3 | Czy konwersja do backendu może rzucić? | `getNumber()` rzuca dla `UNRECOGNIZED` (`:62-67`), a `setRating` woła `getNumber()` (`:280-281`) | `toBackend()` jest wyczerpujące po domenie i nie może zwrócić `UNRECOGNIZED` |
| L-4 | Co znaczy brak oceny w `CardAnswer`? | proto3: wartość domyślna 0 = `AGAIN` (`clearRating()` ustawia 0, `:287-289`) | adapter zawsze ustawia ocenę przez `buildAnswer` (`lib/sched/Scheduler.kt:158-170`) i nigdy nie interpretuje nieustawionej oceny |
| L-5 | Jaka jest kolejność `describeNextStates`? | numer oceny 0..3 (`scheduler.proto`: `AGAIN = 0` … `EASY = 3`); konsumenci zakładają to dziś (3.3) | `toNextIntervals()` mapuje przez `toBackend().number` i sprawdza długość listy |
| L-6 | Kiedy pokazać komunikat pijawki? | upstream: `state_is_leech(answer.new_state)` dla każdej oceny; `leeched` przenoszone przez Hard/Good/Easy (3.5) | `AnswerOutcome.leech` liczone raz, regułą upstream. Węższa bramka starego ekranu (`rating.isLapse`) zostaje jawnie w `Reviewer` do decyzji Q-2 |
| L-7 | Jak przeliczać numer przycisku? | API i JS: 1..4; proto: 0..3 | `Rating.buttonNumber` (forma wire) i `toBackend()` (forma biblioteki); żadnych `± 1` poza tymi dwoma miejscami |

## 6. Weryfikacja i plan faz (krok 6)

### 6.1 Kryteria sukcesu (Kotlin)

Kryterium główne. Po refaktorze zwraca **tylko** `anki-common/src/main/kotlin/com/ichi2/anki/backend/BackendCardAnswering.kt`; dziś zwraca 11 plików:

```bash
grep -rnE '^import anki\.scheduler\.[cC]ardAnswer' --include='*.kt' AnkiDroid/src/main anki-common/src/main feature widgets/src/main
```

Dozwolony wyjątek to lustro `pylib`. Oczekiwane po refaktorze: `lib/sched/Scheduler.kt`, `lib/sched/DummyScheduler.kt`; dziś to samo:

```bash
grep -rnlE '^import anki\.scheduler\.[cC]ardAnswer' --include='*.kt' libanki/src/main
```

Brak wywołań oceny do backendu poza adapterem. Każde zero z ast-grep trzeba potwierdzić grepem:

```bash
ast-grep run --lang kotlin -p 'Rating.UNRECOGNIZED' AnkiDroid/src/main anki-common/src/main
```

```bash
ast-grep run --lang kotlin -p '$S.describeNextStates($$$)' AnkiDroid/src/main
```

```bash
ast-grep run --lang kotlin -p '$S.stateIsLeech($$$)' AnkiDroid/src/main
```

```bash
ast-grep run --lang kotlin -p '$B.gradeNow($$$)' AnkiDroid/src/main
```

```bash
grep -rnE 'Rating\.UNRECOGNIZED|sched\.(describeNextStates|nextIvlStr|stateIsLeech|buildAnswer|answerCard)\(|backend\.gradeNow\(|CardAnswer\.Rating\.forNumber' --include='*.kt' AnkiDroid/src/main
```

Wynik bazowy (stan `c3ffc7cc79`, sprawdzone 2026-11-30):
- `Rating.UNRECOGNIZED`: 4 trafienia;
- `describeNextStates`: 2;
- `stateIsLeech`: 2;
- `gradeNow`: 2 (`GradeNowDialog.kt:64` to wywołanie lokalnej funkcji, `:76` to RPC);
- `forNumber`: 2.

Po refaktorze w `AnkiDroid/src/main` ma zostać 0, z wyjątkiem lokalnej funkcji z `GradeNowDialog.kt:64`, jeśli zostanie.

Przestarzały enum znika:

```bash
grep -rn 'libanki.sched.Ease' --include='*.kt' AnkiDroid libanki anki-common
```

oczekiwane: 0 trafień, plik `lib/sched/Ease.kt` usunięty.

### 6.2 Kto zna zależność: dziś → po refaktorze

| plik | dziś zna `anki.scheduler.CardAnswer` | po |
|---|---|---|
| `app/AbstractFlashcardViewer.kt:71` | tak | nie |
| `app/AnkiDroidJsAPI.kt:8` | tak | nie |
| `app/Reviewer.kt:70` | tak | nie |
| `app/dialogs/GradeNowDialog.kt:12` (+ RPC `:76`) | tak | nie |
| `app/provider/CardContentProvider.kt:20` | tak | nie |
| `app/reviewer/EaseButton.kt:12` | tak | nie |
| `app/reviewer/PreviousAnswerIndicator.kt:6` | tak | nie |
| `app/ui/windows/reviewer/AnswerArea.kt:37` | tak | nie |
| `app/ui/windows/reviewer/AnswerFeedbackView.kt:10` | tak | nie |
| `app/ui/windows/reviewer/ReviewerViewModel.kt:9` | tak | nie |
| `app/ui/windows/reviewer/ReviewerFragment.kt:239-240`, `:407` | tak (bez importu) | nie |
| `app/utils/ext/Scheduler.kt:5-6` | tak | **plik usunięty** |
| `app/ui/windows/reviewer/AnswerButtonsNextTime.kt:16` | pośrednio (kolejność listy) | nie |
| `lib/sched/Scheduler.kt:19`, `lib/sched/DummyScheduler.kt:8` | tak | tak (lustro `pylib`) |
| `ac/backend/BackendCardAnswering.kt` | — | **tak, jedyny w aplikacji** |
| testy: 17 w `:AnkiDroid`, 4 w `:libanki` (lista w pliku dowodowym) | tak | `:AnkiDroid`: nie (używają `com.ichi2.anki.model.Rating`); `:libanki`: tak |

### 6.3 Plan faz

Konwencja jest ta sama co w `context/changes/refactor-opportunities/plan.md`: fazy z Overview / Changes Required / Success Criteria (Automated, Manual) i sekcją Progress. Obowiązują zasady z `AGENTS.md`: zmiany skupione, historia liniowa, a dla błędów najpierw test regresji, który pada z właściwego powodu. Refaktor nie zmienia zachowania. Rozbieżności Q-2 i Q-3 to decyzje produktowe poza tym planem. Każda faza to osobny commit (Conventional Commits) i da się ją wycofać.

#### Faza 1: Testy charakteryzujące (bez zmian w produkcji)

**Overview.** Zamrozić dzisiejsze zachowanie wszystkich ścieżek oceny, zanim ruszy refaktor.

**Changes Required.**
1. AnkiDroid API: `EASE` 1..4 zapisuje właściwą ocenę; `NEXT_REVIEW_TIMES` zwraca 4 etykiety w kolejności przycisków; `EASE = 0` i `5` dają dzisiejszy wyjątek (zapisany w teście, nie poprawiany). Tam, gdzie się da, test JVM (Robolectric) na `CardContentProvider`; dziś pokrycie jest tylko w `androidTest` (`AnkiDroid/src/androidTest/java/com/ichi2/anki/tests/ContentProviderTest.kt:2088-2094`).
2. Reguła pijawki na obu ekranach: karta z progiem pijawki osiąganym przy pierwszej pomyłce, odpowiedź Again, potem Good w relearning. Test zapisuje, że stary ekran pokazuje komunikat tylko po Again, a nowy po obu [I: do potwierdzenia testem].
3. „Grade now”: ocena trafia do backendu i jest cofalna.
4. JS API `answerEase1..4` i sygnał `ANSWER_ORDINAL_1..4` dają właściwą ocenę.

**Success Criteria — Automated.**
- Nowe testy przechodzą na niezmienionym kodzie: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests '*ContentProvider*' --tests '*Reviewer*' --tests '*GradeNow*' --tests '*AnkiDroidJsAPI*'`
- `./gradlew ktlintCheck`

**Success Criteria — Manual.**
- Opis commita wymienia zachowania zamrożone „jak jest” (wyjątek dla złego `EASE`, różnica pijawki), z odnośnikami do Q-2 i Q-3.

#### Faza 2: Value object `Rating` i mapowanie w ACL

**Overview.** Dodać domenę i adapter mapowania, jeszcze bez konsumentów.

**Changes Required.**
1. `ac/model/Rating.kt` (4.2).
2. `ac/backend/BackendRating.kt` (`internal`): `toBackend()`, `toDomainOrNull()` (4.5).
3. Testy w `anki-common/src/test/.../model/` i `…/backend/`:
   - mapowanie jest bijekcją 4↔4;
   - `toDomainOrNull(UNRECOGNIZED) == null`;
   - `fromButtonNumber` zwraca `null` dla 0 i 5;
   - `buttonNumber` równa się `toBackend().number + 1`.
4. Test kontraktu w `:AnkiDroid`, bo tylko tam są oba moduły: `Rating.entries.map { it.buttonNumber } == api.Ease.entries.map { it.value }`. Zastępuje `EaseTest`, który zniknie w fazie 6.

**Success Criteria — Automated.**
- `./gradlew :anki-common:testDebugUnitTest --tests 'com.ichi2.anki.model.*' --tests 'com.ichi2.anki.backend.*'`
- `grep -n '^import anki\.' anki-common/src/main/kotlin/com/ichi2/anki/model/Rating.kt` zwraca 0 trafień.

**Success Criteria — Manual.**
- Review: `Rating.kt` nie ma zależności od backendu ani od Androida.

#### Faza 3: Port `CardAnswering` i adapter `BackendCardAnswering`

**Overview.** Jedna implementacja pięciu operacji (4.4–4.5), testowana na prawdziwym backendzie.

**Changes Required.**
1. `ac/model/{NextIntervals,AnswerOutcome,CardAnswering}.kt`.
2. `ac/backend/BackendCardAnswering.kt` + fabryka `CardAnswering.backend()`.
3. Testy adaptera (kolekcja testowa z fixtures `:anki-common`/`:libanki`):
   - `answer` zapisuje ocenę, zwiększa `numberOfAnswersRecorded` i publikuje zmianę (`TestChangeSubscriber`);
   - `nextIntervals(queue)` równa się `describeNextStates` po kolei;
   - `nextIntervals(col, card)` równa się dzisiejszej pętli `nextIvlStr`;
   - `leech` zgodnie z L-6;
   - `gradeNow` działa i jest cofalne.

**Success Criteria — Automated.**
- `./gradlew :anki-common:testDebugUnitTest`
- `./gradlew :AnkiDroid:testPlayDebugUnitTest` (bez regresji, konsumentów jeszcze nie ma)

**Success Criteria — Manual.**
- Review: każda sygnatura publiczna w `ac/model/` jest wolna od `anki.*` i `net.ankiweb.rsdroid`.

#### Faza 4: Nowy ekran nauki przez port

**Overview.** Najczystszy konsument idzie pierwszy, więc tu powstaje wzorzec dla reszty.

**Changes Required.**
1. `ReviewerViewModel`:
   - port jako parametr konstruktora z wartością domyślną;
   - `answerCardInternal` przez `answering.answer`;
   - `answerFeedbackFlow: Flow<Rating>`;
   - usunięcie gałęzi `UNRECOGNIZED` (`:197`);
   - `ViewerAction` ↔ `Rating` jako jedno mapowanie UI.
2. `AnswerArea`, `AnswerFeedbackView`, `ReviewerFragment`, `AnswerButtonsNextTime` (→ `NextIntervals`).
3. Usunięcie `app/utils/ext/Scheduler.kt`.

**Success Criteria — Automated.**
- Testy z fazy 1 dla nowego ekranu przechodzą bez zmian asercji (zmieniają się tylko importy).
- `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.ui.windows.reviewer.*'`
- `grep -rn '^import anki\.scheduler' AnkiDroid/src/main/java/com/ichi2/anki/ui/windows/reviewer/` zwraca 0 trafień.

**Success Criteria — Manual.**
- Nowy ekran nauki (Settings → włączony „New study screen”): 4 przyciski, etykiety czasu, informacja zwrotna po odpowiedzi, komunikat pijawki.

#### Faza 5: Stary ekran nauki i „Grade now” przez port

**Overview.** Zamiana w ścieżce domyślnej (`Prefs.isNewStudyScreenEnabled` domyślnie `false`, `app/settings/Prefs.kt:462`).

**Changes Required.**
1. `AbstractFlashcardViewer`: siedem mapowań wejścia na domenowy `Rating`; usunięcie `UNRECOGNIZED` (`:1876`); `answerCardInner` przez `answering.answer(col, card, rating)`.
2. `Reviewer`: `answerCardInner` przez `answering.answer(queue, …)`; bramka `rating.isLapse` zostaje jawnie (L-6, Q-2); etykiety przez `NextIntervals`.
3. `EaseButton`, `PreviousAnswerIndicator`, `AnkiDroidJsAPI`.
4. `GradeNowDialog`: `answering.gradeNow`, bez importu `net.ankiweb.rsdroid`.

**Success Criteria — Automated.**
- Testy z fazy 1 przechodzą: `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.Reviewer*' --tests 'com.ichi2.anki.AbstractFlashcardViewerTest' --tests '*GradeNow*'`
- `ast-grep run --lang kotlin -p '$B.gradeNow($$$)' AnkiDroid/src/main` nie zwraca żadnego RPC, co trzeba potwierdzić grepem `backend\.gradeNow\(`.

**Success Criteria — Manual.**
- Domyślny ekran nauki: przyciski, klawisze 1–4, gesty, JS API z talii testowej, „Grade now” z przeglądarki kart z cofnięciem.

#### Faza 6: AnkiDroid API przez port, usunięcie `libanki.sched.Ease`

**Overview.** Zamknięcie ostatniego konsumenta i usunięcie redundancji, której #18968 nie zdjął.

**Changes Required.**
1. `CardContentProvider`: `Rating.fromButtonNumber` zamiast `Ease.fromValue` i `forNumber(ease.value - 1)`; etykiety przez `answering.nextIntervals(col, card)`. Zachowanie przy złym `EASE` bez zmian, jak w fazie 1.
2. Usunięcie `lib/sched/Ease.kt` i `AnkiDroid/src/test/java/com/ichi2/anki/EaseTest.kt`. Kontrakt pilnuje test z fazy 2.4.
3. `ContentProviderTest.kt:2088` → `api.Ease.EASE_4.value`.

**Success Criteria — Automated.**
- Kryteria 6.1: oba polecenia grep i wszystkie zapytania ast-grep dają oczekiwane wyniki.
- `./gradlew :AnkiDroid:testPlayDebugUnitTest :anki-common:testDebugUnitTest :libanki:test`
- `./gradlew lintAll ktlintCheck`

**Success Criteria — Manual.**
- Aplikacja testowa korzystająca z `AddContentApi`/`FlashCardsContract` (np. przykład z dokumentacji `api/FlashCardsContract.kt:1087-1092`) odpowiada na kartę i czyta `NEXT_REVIEW_TIMES`.

#### Faza 7: Strażnik granicy i słownik

**Overview.** Zapobiec powrotowi przecieku.

**Changes Required.**
1. Reguła w `:lint-rules`: import `anki.scheduler.CardAnswer` dozwolony tylko w `:libanki` i w `com.ichi2.anki.backend` modułu `:anki-common`. Wzorzec już istnieje: `CommonPreferenceKeyUsage` (`common/android/README.md:64-65`). Wariant minimum: krok CI z poleceniem grep z 6.1.
2. `context/domain/glossary.md:21`: „rating” → `Rating` (`ac/model/Rating.kt`); „nie nazywaj tego” uzupełnione o `CardAnswer.Rating` (poza `libanki`/ACL).

**Success Criteria — Automated.**
- `./gradlew lintAll lint-rules:test`, a reguła pada na celowo dodanym imporcie w pliku testowym reguły.

**Success Criteria — Manual.**
- Opis PR linkuje ten dokument i wskazuje K1.4 (błędy backendu) jako następny kanał.

### 6.4 Progress

#### Phase 1: Testy charakteryzujące
- [ ] Automated: nowe testy zielone na niezmienionym kodzie
- [ ] Manual: zachowania „jak jest” opisane w commicie

#### Phase 2: Value object `Rating` i mapowanie
- [ ] Automated: testy `model`/`backend` w `:anki-common` + test kontraktu z `api.Ease`
- [ ] Manual: `Rating.kt` bez zależności

#### Phase 3: Port i adapter
- [ ] Automated: testy adaptera na prawdziwym backendzie
- [ ] Manual: sygnatury portu bez `anki.*`

#### Phase 4: Nowy ekran nauki
- [ ] Automated: testy reviewer + grep 0 w `ui/windows/reviewer/`
- [ ] Manual: sprawdzenie ekranu

#### Phase 5: Stary ekran nauki i „Grade now”
- [ ] Automated: testy legacy + brak RPC `gradeNow` w UI
- [ ] Manual: sprawdzenie ekranu, JS API, „Grade now”

#### Phase 6: AnkiDroid API, usunięcie `Ease`
- [ ] Automated: kryteria 6.1 + pełne testy + lint
- [ ] Manual: aplikacja testowa API

#### Phase 7: Strażnik i słownik
- [ ] Automated: reguła lint
- [ ] Manual: PR z odnośnikiem do K1.4

## 7. Czego nie robimy

- **Nie zmieniamy `:libanki`.** Zostaje lustrem `pylib` i przyjmuje `CardAnswer.Rating` (upstream `build_answer`). Jedyny wyjątek to usunięcie przestarzałego `Ease` w fazie 6.
- **Nie zmieniamy kontraktów publicznych:** `api.Ease`, `FlashCardsContract`, nazw JS API.
- **Nie ruszamy innych kanałów backendu:** `SchedulingStates` w `CurrentQueueState`, `OpChanges` (K1.3), błędy (K1.4), `SearchNode` (K1.2), `ConfigKey` (K1.5). Każdy może dostać własny ACL według wzorca z tego planu. Rekomendowana kolejność: K1.4, potem K1.2.
- **Nie konsolidujemy UI-owych enumów** `AnswerButtons`, `ViewerCommand`, `ViewerAction`. To pojęcia wejścia i wyglądu, nie biblioteki. Po refaktorze mapują się na domenowy `Rating`. Ewentualne scalenie `AnswerButtons` z `Rating` to osobna zmiana.
- **Nie ruszamy `AutomaticAnswerAction` / `AnswerAction`** (dwie ręczne kopie `DeckConfig.Config.AnswerAction` z inną kolejnością GOOD/HARD). To osobny kanał `deck_config`, a ACL z tego planu jest dla niego naturalnym miejscem w przyszłości.
- **Nie optymalizujemy 4 RPC na kartę** w `NEXT_REVIEW_TIMES` (3.3). `describeNextStates` mogłoby dać inny format etykiet niż `nextIvlStr`, czyli zmianę wyniku publicznego API.
- **Nie poprawiamy ACRA (K4) ani Seismic (K7).** Każdy to quick win na 1–3 linie, ale osobny commit poza tym planem.

## 8. Ryzyka i pytania do właściciela

| # | pytanie / ryzyko | do kogo | domyślnie w planie |
|---|---|---|---|
| Q-1 | Czy maintainerzy akceptują domenowy `Rating` nad `libanki`, skoro #18968 świadomie wybrał typ backendu? Argument: plan zmniejsza liczbę typów oceny w `:AnkiDroid` (3 → 2) i usuwa martwe gałęzie `UNRECOGNIZED`. Kontrargument: odejście od konformizmu „jak upstream aqt” | maintainerzy `:libanki` / reviewer (autor #18968) | pytanie przed fazą 2; bez zgody plan kończy się na opcji B (4.6) jako częściowej poprawie |
| Q-2 | Komunikat pijawki: tylko po Again (stary ekran) czy po każdej ocenie, gdy stan jest pijawką (nowy ekran i upstream)? | produkt (właściciel ekranu nauki) | zachowanie każdego ekranu bez zmian; reguła upstream w ACL, bramka `isLapse` jawnie w `Reviewer` |
| Q-3 | Jaki wyjątek ma dostać aplikacja trzecia przy `EASE` spoza 1..4? Dziś `NoSuchElementException` (`lib/sched/Ease.kt:22`), którego Binder może nie przenieść [I] | właściciel AnkiDroid API | bez zmian; ewentualna poprawka jako bugfix z testem regresji |
| R-1 | Nowy ekran nauki buduje `CardAnswer` w osobnym `withCol` przed `undoableOp` (`ReviewerViewModel.kt:530-539`). Adapter robi to w jednym bloku, więc `answeredAtMillis` i `millisecondsTaken` liczą się kilka ms później [I] | — | akceptowane; test fazy 3 sprawdza, że czas odpowiedzi jest > 0 i monotoniczny |
| R-2 | `CardAnswering` w `:anki-common` (moduł Android) opóźnia plan z `anki-common/README.md:22-25` (podział JVM/Android) | — | `model/` nie ma zależności Android, więc przeniesie się do połówki JVM bez zmian |

## 9. Referencje

- Dowody: [evidence/4-acl-dependency-inventory.md](evidence/4-acl-dependency-inventory.md) (pełne listy `plik:linia` dla K1–K7).
- Poprzednie artefakty: [01-domain-distillation.md](01-domain-distillation.md) (T-05, T-08, T-11, B-02), [glossary.md](glossary.md), `context/changes/refactor-opportunities/plan.md` (konwencja faz).
- GitHub (tylko odczyt): ankidroid/Anki-Android#18968 „refactor: replace Ease enum” (scalony 2025-07-30, 24 pliki).
- Kod wygenerowany biblioteki: `~/.gradle/caches/modules-2/files-2.1/io.github.david-allison/anki-backend-core/0.1.77-anki26.09.4/…/anki-backend-core-0.1.77-anki26.09.4-sources.jar`, `anki/scheduler/CardAnswer.java` (Protobuf Java 4.31.1, `GeneratedMessageLite`), `anki/deck_config/DeckConfig.java:1252-1273`.
- Upstream `ankitects/anki` (`main`, odczyt 2026-11-30): `pylib/anki/scheduler/v3.py` (`build_answer`, `answer_card`), `qt/aqt/reviewer.py` (`V3CardInfo.rating_from_ease`, `state_is_leech(answer.new_state)`), `proto/anki/scheduler.proto` (`enum Rating`), `proto/anki/deck_config.proto` (`enum AnswerAction`), `rslib/src/scheduler/service/mod.rs`, `rslib/src/scheduler/states/{mod,review,relearning}.rs` (`leeched`).
