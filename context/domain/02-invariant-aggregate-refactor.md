---
title: "Niezmiennik i agregat-strażnik: notatka powstaje tylko po sprawdzeniu pól"
created: 2026-11-30
type: refactor-plan
artifact: invariant-aggregate-refactor
repo_root: .
head: 924810ff64
code_state: "694a1ffaef (commity kursu od 61a970d4b0 dotykają tylko context/, .agents/, .claude/)"
backend: "anki-backend-android 0.1.77-anki26.09.4 (gradle/libs.versions.toml:78)"
path_alias: "app/ = AnkiDroid/src/main/java/com/ichi2/anki/ · lib/ = libanki/src/main/java/com/ichi2/anki/libanki/ · ac/ = anki-common/src/main/kotlin/com/ichi2/anki/ · api/ = api/src/main/java/com/ichi2/anki/ · test/ = AnkiDroid/src/test/java/com/ichi2/anki/ · lint/ = lint-rules/src/main/java/com/ichi2/anki/lint/"
evidence: context/domain/evidence/5-invariant-probe.md
glossary: context/domain/glossary.md
previous: context/domain/01-domain-distillation.md
related: "context/changes/refactor-opportunities/research.md (K1, K2), context/changes/refactor-opportunities/plan.md (K1)"
---

# Niezmiennik i agregat-strażnik: notatka powstaje tylko po sprawdzeniu pól

To jest plan refaktoru, bez zmian w kodzie produkcyjnym. Oznaczenia: **[E]** fakt sprawdzony w kodzie albo w runtime, **[I]** wniosek niesprawdzony w runtime, **[U]** nieznane. **backend, poza repo** oznacza regułę wykonywaną w Rust (`anki-backend-android`), którego źródeł nie ma w repozytorium.

**P1–P13** to wyniki sondy z 2026-11-30. Dwa tymczasowe testy Robolectric z prawdziwym backendem wypisały, co robi backend, i zostały potem usunięte. Źródła i dosłowny wynik są w [evidence/5-invariant-probe.md](evidence/5-invariant-probe.md). Nazwy pojęć pochodzą z [glossary.md](glossary.md).

## Podsumowanie

**Niezmiennik #1 (N-01):** *notatka powstaje w kolekcji tylko wtedy, gdy przeszła sprawdzenie pól (note fields check)*. Pierwsze pole musi być niepuste, a składnia cloze może się pojawić tylko w typie cloze i tylko w polu cloze. Brak clozy w notatce cloze przechodzi wyłącznie po jawnej zgodzie na tę konkretną treść.

To reguła rdzenia (Tworzenie treści), zgodna z zachowaniem Anki desktop (ankidroid/Anki-Android#5893). Dziś pilnuje jej tylko UI: sprawdzenie poprzedza 2 z 5 wywołań `addNote` w Kotlinie, a w obu ekranach istnieje ścieżka, która je omija.

Sonda pokazała [E], że ani `libanki`, ani backend tej reguły nie egzekwują:
- `Collection.addNote` i ContentProvider przyjmują notatkę z pustym pierwszym polem, notatkę cloze bez clozy i składnię cloze w typie Basic (P1–P5);
- `bulkInsert` zapisuje część partii i dopiero potem rzuca wyjątek (P6).

**Projekt.** Agregat `NewNote` ma metodę `admit()`, która jako jedyna wydaje dowód `AdmittedNote`. `NoteRepository` przyjmuje tylko ten dowód i zapisuje go jedną operacją backendu: `addNote` albo atomowym `addNotes` (P9). Błędy nazwane w `NoteAdditionError` dziedziczą po `IllegalArgumentException`, więc przez Binder dochodzą do aplikacji zewnętrznej tak samo jak dzisiejszy błąd „Incorrect flds argument”. Całość zamyka reguła lint `DirectCollectionAddNoteUsage`.

**Związek z wcześniejszą pracą.** N-01 to kandydat **K2** z `refactor-opportunities`, zatrzymany tam na „przeprojektowaniu pojęć biznesowych”. Ten plan jest tą odłożoną analizą. Nie projektuje od nowa **K1**, tylko podpina agregat pod jedno wejście zapisu, które K1 wprowadza w edytorze. Wybór zgadza się z #1 rankingu `01` („Notatka z kartami”), ale zawęża go do jednej reguły (R-01, D-02). Drugi niezmiennik tego agregatu to N-02: edycja ze zmianą talii jest dziś dwiema operacjami (P7, P8). Pójdzie jako następny, bo zależy od decyzji Q-03.

## 0. Kontekst (krok 0)

### Dokumenty

- Repo nie ma `prd.md`, `tech-stack.md` ani success criteria. Cele produktu biorę z opisu w sklepie i z README:
  - „Create your own flashcard decks” (`fastlane/metadata/android/en-US/full_description.txt:5`);
  - „Add material … directly through AnkiDroid. The application even supports adding material automatically from a dictionary!” (`:7`);
  - „add cards by intent from other applications like dictionaries” (`:27`, `README.md:35`).
- Reguła w dokumentach:
  - „Blokują: EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE i UNRECOGNIZED.” (`context/changes/note-save-flow/research.md:63-64`);
  - ankidroid/Anki-Android#5893 (2020): „desktop prevents adding notes with an empty first field … Ankidroid should also warn”;
  - ankidroid/Anki-Android#14664 (2023, „Can't edit a note with empty first field”): reguła dotyczy **dodania**, nie edycji. Przypomina o tym `@NeedsTest("14664: …")` w `app/NoteEditorFragment.kt:1334`.
- Wcześniejsze artefakty: [01-domain-distillation.md](01-domain-distillation.md) (R-01…R-35, Q-01…Q-09), [03-anti-corruption-layer.md](03-anti-corruption-layer.md), [refactor-opportunities/research.md](../changes/refactor-opportunities/research.md) (K1–K7) i [plan.md](../changes/refactor-opportunities/plan.md) (K1, Progress: nic nie zrealizowano).

### Stack i warstwy, w których żyje dodawanie notatki

Kotlin + Android, Gradle multi-module. Repo nie ma własnej warstwy domenowej: `:libanki` to „a 1:1 port of Anki's `pylib`” (`libanki/README.md:3`), a logika aplikacji siedzi w ekranach, ViewModelach i punktach wejścia.

| warstwa (odpowiednik „API/serwis/domena/UI/persystencja”) | miejsce | rola w dodaniu notatki |
|---|---|---|
| UI: Fragment / Activity | `app/NoteEditorFragment.kt`, `app/instantnoteeditor/InstantNoteEditorActivity.kt` | walidacja, dialog „brak clozy”, zapis |
| ViewModel | `app/instantnoteeditor/InstantEditorViewModel.kt` | walidacja i zapis w Instant Editorze |
| pomocnik UI | `app/NoteFieldsCheckResult.kt` | stan backendu → zlokalizowany komunikat |
| API dla innych aplikacji (ContentProvider) | `app/provider/CardContentProvider.kt` | `insert`, `bulkInsert` notatek |
| biblioteka klienta (`:api`, LGPL) | `api/api/AddContentApi.kt`, `api/FlashCardsContract.kt` | publiczny kontrakt dodawania |
| strona WebView | `app/pages/PostRequestHandler.kt` | image occlusion: zapis robi JS strony i backend (poza repo) |
| narzędzia deweloperskie | `app/preferences/DeveloperOptionsFragment.kt` | generator notatek testowych |
| fasada (port `pylib`) | `lib/Collection.kt`, `lib/Note.kt` | `addNote`, `addNotes`, `fieldsCheck` |
| dostęp do kolekcji | `ac/CollectionManager.kt`, `ac/observability/OpChangesNotifier.kt` | `withCol`, `getColUnsafe`, `undoableOp` |
| persystencja | backend, poza repo | `add_note`, `note_fields_check`, cofanie |

JS API kart nie dodaje notatek (w `app/AnkiDroidJsAPI.kt` nie ma wywołań `addNote`), więc nie jest kanałem tej reguły.

Precedens domenowej operacji w tym repo to funkcja na `Collection` z `context(col: Collection)`, która scala kroki cofania. Przykłady: `removeDeckAndSelectAdjacent` (`app/deckpicker/DeckDeletion.kt:13-50`, KDoc `:20-21`: „a single Undo restores both”) i zmiana nazwy drzewa tagów (`app/tags/TagTreeOperations.kt:35-37`). Projekt w kroku 4 trzyma się tego stylu.

### Semantyka transakcji: „jeden `withCol`” to nie jedna transakcja

| mechanizm | co daje | czego nie daje | dowód |
|---|---|---|---|
| `withCol` | serializację bloków na jednowątkowej kolejce | transakcji bazy; nie obejmuje `getColUnsafe` | `ac/CollectionManager.kt:85`, `:146-153` („This guarantee does not hold if legacy code calls [getColUnsafe]”) |
| `getColUnsafe` | czeka na kolejkę, potem oddaje kolekcję do użycia **poza** kolejką | serializacji kolejnych wywołań | `ac/CollectionManager.kt:451-460`, `:477-483`; provider `app/provider/CardContentProvider.kt:267-274` |
| `undoableOp` | `withCol` + powiadomienie `ChangeManager` | scalania operacji ani wycofania | `ac/observability/OpChangesNotifier.kt:24-41` |
| jedno RPC backendu | jedną operację i jeden wpis cofania | wycofania wcześniejszych RPC, gdy późniejsze się nie uda | P7 (dwa wpisy: „Change Deck”, „Update Note”), P8 (po błędzie `updateNote` talia zostaje zmieniona) |
| `Collection.addNotes` | jedną operację dla całej partii: błąd jednej notatki = nic nie zapisane | — | KDoc `lib/Collection.kt:727-734`; P9 |
| `mergeUndoEntries` | jeden krok cofania dla użytkownika | rollbacku przy błędzie | `lib/Collection.kt:1248-1257`; P12, P13 |

Wniosek: atomowość w sensie bazy daje tylko pojedyncze RPC backendu, a `mergeUndoEntries` daje atomowość tylko w sensie cofania. Projekt mówi wprost, z którego mechanizmu korzysta w każdym miejscu.

## 1. Niezmienniki (krok 1)

Dla reguł, których dokumentowe źródła zweryfikowało już `01`, podaję ID z `01` zamiast ponownego cytatu. Linie kodu sprawdziłem w tej sesji.

| id | niezmiennik („zawsze prawda”) | źródło | gdzie żyje w kodzie | ↔ `01` |
|---|---|---|---|---|
| **N-01** | Notatka powstaje tylko po przejściu note fields check. Blokują: EMPTY, NOTETYPE_NOT_CLOZE, FIELD_NOT_CLOZE, UNRECOGNIZED. MISSING_CLOZE wymaga zgody na tę treść. Duplikat jest dozwolony. | `context/changes/note-save-flow/research.md:63-64`; #5893; `libanki/src/test/java/com/ichi2/anki/libanki/CollectionTest.kt:214` („empty first field should not be permitted either”) | `app/NoteEditorFragment.kt:1361-1367`, `app/instantnoteeditor/InstantEditorViewModel.kt:139-142` | R-01, D-02, Q-01 |
| N-02 | Edycja notatki (pola, tagi, talia) jest jedną operacją: zmienia się wszystko albo nic, w jednym kroku cofania | reguła z kodu (P-17 w `refactor-opportunities/research.md`) | `app/NoteEditorFragment.kt:1374-1420` | „reguły tylko w kodzie” `01`, P-17 |
| N-03 | Zmiana talii w edytorze dotyczy wybranej karty | podręcznik § „Edit Note Screen” (wg `01`) | `app/NoteEditorFragment.kt:1437-1444`; `app/browser/CardBrowserViewModel.kt:382-397` | R-02, D-01, Q-03 |
| N-04 | Nowa notatka nie trafia do talii filtrowanej | `01` R-04 | `app/NoteEditorFragment.kt:801-804`; `app/instantnoteeditor/InstantEditorViewModel.kt:95-103`; `app/provider/CardContentProvider.kt:903-905`; backend po cichu kładzie kartę w Default (P11) | R-04 |
| N-05 | Karty nie przenosi się do talii filtrowanej | reguła z kodu | `app/provider/CardContentProvider.kt:610`; `app/browser/CardBrowserFragment.kt:1677` (tylko wybór w dialogu) | „reguły tylko w kodzie” |
| N-06 | Zmiana schematu typu notatki wymaga zgody na pełny sync | `01` R-11 | `lib/Collection.kt:388-400`; `app/provider/CardContentProvider.kt:1087-1088`, `:1110-1111` | R-11, D-04, Q-02 |
| N-07 | Operacja na karcie z API (ocena, zakopanie, zawieszenie) albo się wykonuje, albo zgłasza błąd | reguła z kodu (kontrakt zwraca liczbę zmienionych wierszy) | `app/provider/CardContentProvider.kt:772-781`, `:1299-1309`, `:1317-1330` | „reguły tylko w kodzie” |
| N-08 | Reset progress ma jedno zachowanie domyślne | `01` R-08 | `app/scheduling/ForgetCardsDialog.kt:77`, `:82` vs `app/servicelayer/SchedulerService.kt:27-31` | R-08, D-06 |
| N-09 | Nie usuwa się ostatniego typu notatki | reguła z kodu | `app/notetype/ManageNoteTypesViewModel.kt:188-193` (tylko `delete`); `:300` (`deleteSelectedNoteTypes`) | „reguły tylko w kodzie”, Q-08 |
| N-10 | Edycja przypomnienia zostawia dokładnie jedną wersję | `01` R-15 | `app/reviewreminders/ScheduleRemindersFragment.kt:483-495` | R-15, D-08 |
| N-11 | Profil znika z rejestru dopiero po usunięciu plików | `01` R-24 | `app/multiprofile/ProfileManager.kt:423-424`, `:439`, `:536` | R-24, D-09 |
| N-12 | Usunięcie talii cofa się jednym krokiem | `01` R-13 | `app/deckpicker/DeckDeletion.kt:20-21`, `:36`, `:49` | R-13 |

## 2. Klasyfikacja i wybór #1 (krok 2)

Osie oceny:
- **(a) rdzeniowość:** 3 = Core i wprost cel produktu (cytat z sekcji 0); 2 = Core pośrednio; 1 = Supporting.
- **(b) rozsmarowanie:** liczba plików produkcyjnych i warstw, w których reguła żyje albo powinna żyć.
- **(c) egzekwowanie:** **E** = egzekwowany na każdej ścieżce; **D** = deklarowany albo egzekwowany częściowo; **N** = naruszalny, z dowodem naruszenia; **B** = backend, poza repo.

| id | (a) | (b) pliki / warstwy | (c) | uzasadnienie (c) |
|---|---|---|---|---|
| **N-01** | **3** | **11 plików / 7 warstw**: 9 w `:AnkiDroid` i `:api` (edytor, Instant Editor ×2, pomocnik UI, ContentProvider, `AddContentApi`, `FlashCardsContract`, strona IO, opcje deweloperskie) + 2 w `:libanki` (tylko zapytanie); warstwy: UI, ViewModel, pomocnik UI, ContentProvider, biblioteka `:api`, strona WebView, fasada | **N** | [E] P1–P6, P10: provider, `addNote` i `addNotes` przyjmują to, co edytor odrzuca |
| N-02 | 2 | 1 / 1 | N | [E] P7, P8 |
| N-03 | 2 | 2 / 2 | sprzeczny z dokumentem | decyzja produktowa Q-03 |
| N-04 | 2 | 3 + backend / 3 | E | backend po cichu poprawia (P11); fail-fast jest tylko w `bulkInsert` |
| N-05 | 1 | 2 / 2 | D | przeglądarka pilnuje tylko w dialogu; provider rzuca; backend [U] |
| N-06 | 2 | ≥ 4 / 3 | D | zgodę omija API; samo oznaczenie `scm`: backend, poza repo (Q-02) |
| N-07 | 2 | 1 / 1 | N | [E] w kodzie: `catch` + `updated++` |
| N-08 | 2 | 2 / 2 | D | dwie różne wartości domyślne |
| N-09 | 1 | 1 / 1 | D | jedna z dwóch ścieżek usuwania |
| N-10 | 1 | 2 / 2 | D | dwa osobne zapisy |
| N-11 | 1 | 1 / 1 | N | wg `01` D-09 |
| N-12 | 1 | 1 / 1 | E | test `DeckDeletionTest` (wg `01`) |

**Wybór: N-01.** Jako jedyny ma najwyższą rdzeniowość, status **N** z dowodem runtime i największe rozsmarowanie. Słabość ma też charakter strukturalny: warstwa domenowa (`libanki`) i persystencja (backend) w ogóle nie znają tej reguły (P5), a z kanałów zapisu pilnuje jej tylko UI. Naruszenie przechodzi przez publiczny kontrakt dla aplikacji zewnętrznych, czyli dokładnie przez kanał, który produkt reklamuje („add cards by intent … dictionaries”).

**Dlaczego nie inne:**
- **N-02** jest blisko: Core, naruszalny [E], ale żyje w jednym pliku, a jego zakres (które karty) to decyzja Q-03. Projektuję go jako następną metodę tego samego agregatu (sekcja 4.8).
- **N-07** jest naruszalny, ale wąski. Należy do portu `CardAnswering` z planu ACL (`03`, faza 6), więc go tam przekazuję.
- **N-06** ma ważny skutek, ale strona integralności (`scm`) leży w backendzie, poza repo. Do ominięcia jest tylko zgoda użytkownika, a to pozycja #2 rankingu `01`.
- **N-03** (R-02, zmiana talii) to powód, dla którego `01` dało agregatowi status contradicted i miejsce #1. Tu nie wchodzi, bo nie wiadomo, które zachowanie jest poprawne: podręcznik czy kod. To decyzja produktowa Q-03, a reguła żyje tylko w 2 plikach i 2 warstwach.

**Pokrycie z K1–K7.** N-01 to **K2** („Równoległe ścieżki zapisu notatki”, P-06) z `context/changes/refactor-opportunities/research.md:219-254`. Research zatrzymał K2 słowami „STOP: przeprojektowanie pojęć biznesowych” (`:249`). Brakowało decyzji, jakie reguły walidacji obowiązują aplikacje zewnętrzne (`:250`), i ten plan ją proponuje.

Plan **nie** projektuje od nowa **K1**. K1 daje edytorowi jedno strzeżone wejście zapisu, przepuszcza „Save” z dialogu clozy przez guard (P-02) i naprawia P-01 ([plan.md](../changes/refactor-opportunities/plan.md), fazy 1–3). Agregat wchodzi w to jedno wejście, więc faza F3 tego planu czeka na K1. P-17, wykluczone z K1, to tutaj N-02.

## 3. Diagnoza N-01 (krok 3)

### 3.1 Gdzie dziś żyje reguła

| warstwa | miejsce | co robi | egzekwuje? |
|---|---|---|---|
| backend, poza repo | RPC `noteFieldsCheck` przez `lib/Note.kt:258` | klasyfikuje notatkę (zapytanie) | **nie**: `add_note` przyjmuje notatkę, którą sam klasyfikuje jako EMPTY (P5, P10) |
| `libanki` | `lib/Collection.kt:702-725` (`addNote`), `:727-751` (`addNotes`) | zapis | **nie**; KDoc wymienia jako błędy tylko brak typu, złą liczbę pól i brak talii Default (`:712-715`) |
| test `libanki` | `libanki/src/test/java/com/ichi2/anki/libanki/CollectionTest.kt:214-216` | komentarz „should not be permitted” | tylko deklaracja: asercja dotyczy wyniku zapytania, nie odmowy zapisu |
| pomocnik UI | `app/NoteFieldsCheckResult.kt:36-62` | stan → `Failure(localizedMessage)` | zaciera typ: MISSING_CLOZE (`:51-52`) jest takim samym `Failure` jak EMPTY (`:44-49`) |
| edytor | `app/NoteEditorFragment.kt:1361-1367` | sprawdza przed `saveNoteWithProgress()` | **tak** (w gałęzi głównej) |
| edytor: dialog clozy | `app/NoteEditorFragment.kt:494-503`, `:505-515` | rozpoznaje MISSING_CLOZE po tekście (`:498`); „Save” woła `saveNoteWithProgress()` bez sprawdzenia (`:508-512`) | **obejście** |
| edytor: zapis | `app/NoteEditorFragment.kt:1309-1317` | `undoableOp { addNote(...) }` (`:1314-1316`) | — |
| edytor: podgląd duplikatu | `app/NoteEditorFragment.kt:2194-2212` | `fieldsCheck` przez `getColUnsafe` przy każdej zmianie pierwszego pola (`:2203`) | tylko podpowiedź UI |
| Instant Editor (ViewModel) | `app/instantnoteeditor/InstantEditorViewModel.kt:132-146` | sprawdza (`:139-142`); `skipClozeCheck` pomija **całe** sprawdzenie (`:134-136`) | **tak / obejście** |
| Instant Editor (Activity) | `app/instantnoteeditor/InstantNoteEditorActivity.kt:493-502`, `:527-535` | rozpoznaje MISSING_CLOZE po tekście (`:500`); zgoda = `skipClozeCheck = true` (`:531`) | obejście |
| ContentProvider `insert` | `app/provider/CardContentProvider.kt:946-987` | sprawdza tylko liczbę pól (`:971-973`), potem `addNote` (`:984`) | **nie** (P1–P4b) |
| ContentProvider `bulkInsert` | `app/provider/CardContentProvider.kt:895-944` | talia niefiltrowana (`:903-905`), liczba pól (`:923-925`), `addNote` po jednej (`:935`), potem przeniesienie kart (`:936-939`) | **nie**, a do tego nieatomowo (P6) |
| kontrakt `:api` | `api/FlashCardsContract.kt:270-271` (`ALLOW_EMPTY`, `@Suppress("unused")`); `app/provider/CardContentProvider.kt:912`, `:965` (odczyt zakomentowany) | polityka pustych notatek istniała w kontrakcie (`0e28ebd64c`, 2020-09-24) i wyparowała | — |
| biblioteka klienta `:api` | `api/api/AddContentApi.kt:40-48` („No duplicate checking”, „@return note id or null if the note could not be added”), `:74-91` | `insert`, potem osobne `update` każdej karty | nie; dwa etapy |
| strona IO | `app/pages/PostRequestHandler.kt:168-172` → `addImageOcclusionNoteRaw` | zapis surowym protobufem | walidacja w JS strony i backendzie, poza repo (Q-13) |
| narzędzia deweloperskie | `app/preferences/DeveloperOptionsFragment.kt:241-247` | `addNote` w pętli | nie |
| testy | `test/NoteEditorTest.kt:125-135`, `:188-197`, `:228-238`; `test/instanteditor/InstantEditorViewModelTest.kt:81-98` | pilnują komunikatów w UI | żaden test providera nie dotyka pustych pól (`test/provider/CardContentProviderTest.kt:47-55` dodaje „front”/„back”) |

**Wywołania `addNote` w Kotlinie: 5.** Są to `app/NoteEditorFragment.kt:1315`, `app/instantnoteeditor/InstantEditorViewModel.kt:158`, `app/preferences/DeveloperOptionsFragment.kt:243`, `app/provider/CardContentProvider.kt:935` i `:984`. Sprawdzenie poprzedza 2 z nich i w obu istnieje ścieżka, która je pomija.

### 3.2 Warstwy, które nie egzekwują

- **Persystencja i domena.** Backend i `libanki` przyjmują notatkę z pustym pierwszym polem, także z pierwszym polem złożonym z samych spacji, oraz cloze bez clozy i składnię cloze w Basic: P1–P5 i P10 [E]. Reguła istnieje tam tylko jako zapytanie (`lib/Note.kt:258`).
- **Publiczne API.** Obie ścieżki ContentProvidera dodają bez sprawdzenia (P1–P4b, P6). Klient `:api` niczego nie sprawdza i wprost mówi o tym przy duplikatach (`api/api/AddContentApi.kt:42`).
- **Opcje deweloperskie:** `app/preferences/DeveloperOptionsFragment.kt:243`.

### 3.3 Egzekwowanie niespójne

- **MISSING_CLOZE.** Typ stanu ginie w `Failure(localizedMessage)` (`app/NoteFieldsCheckResult.kt:25-27`), więc oba ekrany odtwarzają go porównaniem zlokalizowanego tekstu `TR.addingYouHaveAClozeDeletionNote()` (`app/NoteEditorFragment.kt:498`, `app/instantnoteeditor/InstantNoteEditorActivity.kt:500`). Zgoda nie jest związana z treścią:
  - edytor zapisuje z pominięciem sprawdzenia (`app/NoteEditorFragment.kt:508-512`);
  - Instant Editor wyłącza całe sprawdzenie, nie tylko clozę (`app/instantnoteeditor/InstantEditorViewModel.kt:134-136`).

  Jeśli treść zmieni się między dialogiem a zapisem, przejdzie także EMPTY [I: dialog jest modalny, okno jest wąskie].
- **Talia docelowa (N-04 jako warunek wstępny dodania):**
  - edytory przed zapisem wybierają legalną talię (`app/NoteEditorFragment.kt:801-804`, `app/instantnoteeditor/InstantEditorViewModel.kt:95-103`);
  - `bulkInsert` rzuca wyjątek (`app/provider/CardContentProvider.kt:903-905`);
  - `insert` bierze `notetype.did` bez sprawdzenia (`:984`);
  - backend dla talii filtrowanej nie zgłasza błędu, tylko **po cichu** kładzie kartę w talii Default (P11).
- **Rozmieszczenie kart:**
  - edytor woła `addNote(note, deckId)`, a talię kart z deck override szablonu wybiera backend [U];
  - API przenosi karty do wskazanej talii osobnym zapisem (`app/provider/CardContentProvider.kt:936-939`, `api/api/AddContentApi.kt:79-89`). Ten kształt pochodzi z 2016 r. (`7d110c5367`), sprzed czasu, gdy backend przyjmował talię w `addNote`.
- **Duplikaty** są dozwolone wszędzie (`app/NoteFieldsCheckResult.kt:40-42`, `api/api/AddContentApi.kt:42`). Tu reguła jest spójna i zostaje.

### 3.4 UI jako jedyny strażnik

Regułę wykonują wyłącznie `NoteEditorFragment` oraz para `InstantEditorViewModel`/`InstantNoteEditorActivity`. Testy chronią tylko komunikaty tych ekranów (3.1, wiersz „testy”). Żadna warstwa poniżej UI nie zatrzyma zapisu, więc każdy nowy kanał (nowy edytor z #21353, nowe wejście API) startuje bez reguły.

### 3.5 Błędy połykane albo „log-and-continue”

| miejsce | zachowanie |
|---|---|
| `app/instantnoteeditor/InstantEditorViewModel.kt:161-167` | każdy wyjątek zamienia na `SaveNoteResult.Failure()` i raport awarii; błędu domenowego nie da się odróżnić od awarii |
| `app/provider/CardContentProvider.kt:911`, `:914-917` | brak `FLDS` albo zły `MID` kończy się `continue` i samym `Timber.d`; wynik jest mniejszy bez informacji, które pozycje odpadły |
| `app/provider/CardContentProvider.kt:923-925` | wyjątek dopiero po zapisaniu wcześniejszych pozycji: częściowy commit (P6) |
| backend | talia filtrowana → Default bez błędu (P11) |
| `app/NoteEditorFragment.kt:1361-1370` | odwrotny problem: wyjątek z `addNoteJob` wymyka się granicy błędu (P-01, [I]); naprawia go K1, faza 2 |
| poza N-01: `app/provider/CardContentProvider.kt:772-781`, `:1306-1309`, `:1327-1330` | ocena, zakopanie i zawieszenie karty łapią wyjątek, a i tak liczą sukces (N-07) |

### 3.6 Sonda: skrót

| id | operacja | wynik [E] |
|---|---|---|
| P1, P2, P4b | `insert` Basic z pustym / pustymi / spacją w pierwszym polu | przyjęte, powstaje 1 karta, `fieldsCheck` = EMPTY |
| P3 | `insert` Cloze bez clozy | przyjęte, MISSING_CLOZE, bez zgody |
| P4 | `insert` Basic z `{{c1::x}}` | przyjęte, NOTETYPE_NOT_CLOZE |
| P5, P10 | `Collection.addNote` / `addNotes` z pustym pierwszym polem | przyjęte |
| P6 | `bulkInsert` [ok, pusta, zła liczba pól] | wyjątek przy 3., ale 2 notatki zapisane |
| P7 | `setDeck` + `updateNote` | dwa wpisy cofania; jedno cofnięcie zostawia talię zmienioną |
| P8 | `setDeck`, potem nieudane `updateNote` | talia zmieniona mimo błędu |
| P9 | `addNotes` [ok, zła liczba pól] | odrzucona cała partia, 0 zapisanych |
| P11 | `addNote` do talii filtrowanej | bez błędu, karta w Default (`did=1`) |
| P12 | `addNote` + `setDeck` + `mergeUndoEntries` | jeden krok „Add Note”, jedno cofnięcie usuwa notatkę |
| P13 | `setDeck` + `updateNote` + `mergeUndoEntries` | jedno cofnięcie przywraca talię i pole |

## 4. Projekt agregatu-strażnika (krok 4)

### 4.1 Granice i rozmieszczenie

- **Agregat:** `NewNote`, czyli notatka przed dodaniem, jej talia docelowa i sposób rozmieszczenia kart. Granica to jedna notatka i karty, które z niej powstaną. Cykl życia agregatu kończy się dodaniem; dalej żyje `Note` z `libanki`. Pilnuje N-01 i, jako warunku wstępnego, N-04.
- **Moduł:** `:AnkiDroid`, nowy pakiet `com.ichi2.anki.notes` (dziś nie istnieje). Uzasadnienie:
  - „Feature-specific business logic should be in `:AnkiDroid`” (`anki-common/README.md:13`);
  - wszystkie kanały dodawania są w `:AnkiDroid`;
  - `:libanki` ma zostać 1:1 z `pylib` (`anki-common/README.md:18`).
- **Pliki:**

| plik | zawartość |
|---|---|
| `app/notes/NewNote.kt` | root `NewNote`, dowód `AdmittedNote`, `MissingClozeConfirmation`, `CardPlacement` |
| `app/notes/NoteAdditionError.kt` | nazwane błędy domenowe |
| `app/notes/NoteRepository.kt` | **jedyne** wywołania `Collection.addNote` / `addNotes` w kodzie aplikacji |
| `app/notes/AddNotes.kt` | przypadki użycia `addNewNote`, `addNewNotes` |
| `lint/rules/DirectCollectionAddNoteUsage.kt` + test | strażnik „jedynego miejsca” |

`app/NoteFieldsCheckResult.kt` znika: mapowanie na komunikat przechodzi do `NoteAdditionError.userMessage()` po stronie UI.

### 4.2 Błędy domenowe

```kotlin
/**
 * Illegal note addition. Extends IllegalArgumentException on purpose: Parcel.writeException
 * carries it with its message to the calling app, like today's "Incorrect flds argument"
 * (app/provider/CardContentProvider.kt:971-973). [code] is a stable, machine-readable reason.
 */
sealed class NoteAdditionError(val code: String, message: String) :
    IllegalArgumentException("$code: $message") {
    class NoteTypeMissing(val noteTypeId: NoteTypeId) : NoteAdditionError("NOTE_TYPE_MISSING", "…")
    class FieldCountMismatch(val expected: Int, val actual: Int) : NoteAdditionError("FIELD_COUNT_MISMATCH", "…")
    class TargetDeckMissing(val deckId: DeckId) : NoteAdditionError("TARGET_DECK_MISSING", "…")
    class TargetDeckFiltered(val deckId: DeckId) : NoteAdditionError("TARGET_DECK_FILTERED", "…")
    class FirstFieldEmpty(val isImageOcclusion: Boolean) : NoteAdditionError("FIRST_FIELD_EMPTY", "…")
    class ClozeOutsideClozeNoteType : NoteAdditionError("CLOZE_OUTSIDE_CLOZE_NOTE_TYPE", "…")
    class ClozeOutsideClozeField : NoteAdditionError("CLOZE_OUTSIDE_CLOZE_FIELD", "…")
    class MissingCloze(val confirmation: MissingClozeConfirmation) : NoteAdditionError("MISSING_CLOZE", "…")
    class UnrecognizedFieldsCheck(val state: NoteFieldsCheckResponse.State) : NoteAdditionError("FIELDS_CHECK_UNRECOGNIZED", "…")
    class AlreadyAdded(val noteId: NoteId) : NoteAdditionError("ALREADY_ADDED", "…")
    class BatchRejected(val index: Int, override val cause: NoteAdditionError) :
        NoteAdditionError("BATCH_REJECTED", "item $index: ${cause.code}")
}
```

### 4.3 Root `NewNote`: preconditions i jedyny strażnik

```kotlin
/** A note that is not in the collection yet. The only road to a NoteRepository write is admit(). */
class NewNote internal constructor(
    internal val note: Note,          // note.id == 0
    val targetDeckId: DeckId,
    val placement: CardPlacement,
) {
    fun setField(index: Int, value: String) = note.setField(index, value)

    context(col: Collection)
    fun setTags(tags: String) = note.setTagsFromStr(col, tags)

    /** Query for live UI hints (duplicate styling, app/NoteEditorFragment.kt:2203). Never throws, never writes. */
    context(col: Collection)
    fun fieldsState(): NoteFieldsCheckResponse.State = note.fieldsCheck(col)

    /**
     * Enforces N-01 (and N-04 as a precondition). Throws a named error; never corrects input.
     * Duplicates are legal (app/NoteFieldsCheckResult.kt:40-42, api/api/AddContentApi.kt:42).
     */
    context(col: Collection)
    fun admit(confirmation: MissingClozeConfirmation? = null): AdmittedNote {
        if (note.id != 0L) throw NoteAdditionError.AlreadyAdded(note.id)
        requireNormalDeck(targetDeckId)   // before the backend's silent fallback to Default (P11)
        when (val state = note.fieldsCheck(col)) {
            NORMAL, DUPLICATE -> Unit
            EMPTY -> throw NoteAdditionError.FirstFieldEmpty(note.notetype.isImageOcclusion)
            NOTETYPE_NOT_CLOZE -> throw NoteAdditionError.ClozeOutsideClozeNoteType()
            FIELD_NOT_CLOZE -> throw NoteAdditionError.ClozeOutsideClozeField()
            MISSING_CLOZE ->
                if (confirmation?.matches(note) != true) {
                    throw NoteAdditionError.MissingCloze(MissingClozeConfirmation.of(note))
                }
            UNRECOGNIZED -> throw NoteAdditionError.UnrecognizedFieldsCheck(state)
        }
        return AdmittedNote(this, snapshot = NoteSnapshot.of(note))
    }
}

/** Proof that admit() passed for exactly this content. Only NewNote.admit can create it. */
class AdmittedNote internal constructor(val newNote: NewNote, private val snapshot: NoteSnapshot) {
    fun isCurrent(): Boolean = snapshot == NoteSnapshot.of(newNote.note)   // fields + tags
}

/** The user's consent to add *this* content without a cloze. Replaces skipClozeCheck and text matching. */
@JvmInline value class MissingClozeConfirmation private constructor(private val fields: List<String>) {
    fun matches(note: Note) = note.fields == fields
    companion object { fun of(note: Note) = MissingClozeConfirmation(note.fields.toList()) }
}

enum class CardPlacement {
    /** Backend decides, incl. a template's deck override [U]. Editors today. */
    NoteTypeDefaults,
    /** Every card lands in targetDeckId: "the deck the cards should be stored in" (api/api/AddContentApi.kt:44). */
    AllCardsInTargetDeck,
}
```

### 4.4 Repozytorium: jeden zapis, jedna transakcja

Dziś zapytania są rozsiane: `Note.fromNotetypeId` + `setField` + `setTagsFromStr` + `addNote` + `cards()` + `updateCard` (`app/provider/CardContentProvider.kt:920-939`, `:967-984`; `app/instantnoteeditor/InstantEditorViewModel.kt:119`, `:158`). Repozytorium zastępuje je jednym miejscem.

```kotlin
/** The only caller of Collection.addNote / addNotes in app code (lint: DirectCollectionAddNoteUsage). */
object NoteRepository {
    /** Loads the aggregate. Preconditions: note type exists, deck exists and is not filtered. */
    context(col: Collection)
    fun newNote(
        noteTypeId: NoteTypeId,
        targetDeckId: DeckId,
        placement: CardPlacement = CardPlacement.NoteTypeDefaults,
    ): NewNote

    /** For untrusted input (ContentProvider): also checks the field count before any backend call. */
    context(col: Collection)
    fun newNote(
        noteTypeId: NoteTypeId,
        targetDeckId: DeckId,
        fields: List<String>,
        tags: String?,
        placement: CardPlacement,
    ): NewNote   // throws NoteTypeMissing, FieldCountMismatch, TargetDeckMissing, TargetDeckFiltered

    /** ONE backend operation = one backend transaction, one undo step "Add Note". */
    context(col: Collection)
    fun add(admitted: AdmittedNote): OpChangesWithCount {
        check(admitted.isCurrent()) { "note changed after admit()" }  // programming error, not domain
        val n = admitted.newNote
        val changes = col.addNote(n.note, n.targetDeckId)
        if (n.placement == CardPlacement.AllCardsInTargetDeck) moveStrayCards(listOf(n.note), n.targetDeckId)
        return changes
    }

    /** ONE backend operation for the whole batch: all or nothing (lib/Collection.kt:727-734, P9). */
    context(col: Collection)
    fun addAll(batch: List<AdmittedNote>): OpChanges {
        check(batch.all { it.isCurrent() })
        val changes = col.addNotes(batch.map { AddNoteRequest(it.newNote.note, it.newNote.targetDeckId) })
        batch.filter { it.newNote.placement == CardPlacement.AllCardsInTargetDeck }
            .groupBy { it.newNote.targetDeckId }
            .forEach { (deckId, items) -> moveStrayCards(items.map { it.newNote.note }, deckId) }
        return changes
    }

    /** Keeps today's API semantics (app/provider/CardContentProvider.kt:936-939) inside the add's undo step (P12). */
    context(col: Collection)
    private fun moveStrayCards(notes: List<Note>, deckId: DeckId) {
        val stray = notes.flatMap { it.cards(col) }.filter { it.did != deckId }.map { it.id }
        if (stray.isEmpty()) return                       // the usual case: no deck override → one operation
        val addStep = col.undoStatus().lastStep
        col.setDeck(stray, deckId)
        col.mergeUndoEntries(addStep)
    }
}
```

**Atomowość, co dokładnie gwarantujemy:**

| własność | mechanizm | siła |
|---|---|---|
| żaden zapis bez przejścia N-01 | `add`/`addAll` przyjmują tylko `AdmittedNote` (konstruktor `internal`), lint zabrania `Collection.addNote` poza repozytorium | strukturalna (kompilator + lint) |
| zapis jednej notatki | jedno RPC `addNote` | jedna transakcja backendu |
| zapis partii | jedno RPC `addNotes`, walidacja wszystkich pozycji **przed** zapisem | jedna transakcja backendu (P9) |
| sprawdzenie i zapis bez wtrącenia innej operacji | cały przypadek użycia w jednym `undoableOp { … }` w kanałach UI | serializacja `withCol` (`ac/CollectionManager.kt:146-153`); w providerze tylko `getColUnsafe`, jak dziś (słaba, `:151-153`) |
| `AllCardsInTargetDeck` przy deck override | `addNote` + `setDeck` + `mergeUndoEntries` | **jeden krok cofania, nie jedna transakcja**; jedyny znany błąd (talia brak/filtrowana) sprawdzony przed pierwszym zapisem; reszta ryzyka nazwana (Q-12) |

### 4.5 Przypadki użycia

```kotlin
context(col: Collection)
fun addNewNote(note: NewNote, confirmation: MissingClozeConfirmation? = null): OpChangesWithCount =
    NoteRepository.add(note.admit(confirmation))

/** All items are admitted before the first write; any illegal item rejects the whole batch. */
context(col: Collection)
fun addNewNotes(notes: List<NewNote>): OpChanges {
    val admitted = notes.mapIndexed { i, n ->
        try { n.admit() } catch (e: NoteAdditionError) { throw NoteAdditionError.BatchRejected(i, e) }
    }
    return NoteRepository.addAll(admitted)
}
```

### 4.6 Cienkie punkty wejścia: parse → agregat → mapowanie błędu

W Androidzie „route” to Activity/Fragment, ViewModel, ContentProvider i strona WebView. Egzekucja przenosi się z UI do warstwy domenowej pod **każdym** wejściem. Dla aplikacji zewnętrznych „serwerem” jest ContentProvider.

| wejście | parse | wywołanie | mapowanie błędu |
|---|---|---|---|
| `NoteEditorFragment`, po K1: jedno `launchSaveNote()` → `saveNote()` | pola z `editFields`, tagi, `deckId` (wybór talii w UI zostaje: `app/NoteEditorFragment.kt:786-804` wybiera legalną wartość, niczego nie poprawia w zapisie) | `undoableOp { addNewNote(newNote, confirmation) }` | `MissingCloze` → dialog, którego „Save” woła `launchSaveNote(confirmation = e.confirmation)`; inne `NoteAdditionError` → snackbar `e.userMessage()`; pozostałe wyjątki → granica błędu z K1 |
| `InstantEditorViewModel.checkAndSaveNote(confirmation)` | `editorNote`, `deckId` | jak wyżej | `SaveNoteResult.Warning(error: NoteAdditionError)`, typ zamiast tekstu; `catch (e: Exception)` tylko dla błędów spoza domeny |
| `InstantNoteEditorActivity` | — | — | reaguje na `is MissingCloze`, nie na tekst (dziś `:500`); „Save” przekazuje `error.confirmation` (dziś `:531`) |
| `CardContentProvider.insert` (NOTES) | `MID`, `FLDS`, `TAGS` z `ContentValues`; talia `notetype.did` jak dziś (`:984`) | `addNewNote(NoteRepository.newNote(..., NoteTypeDefaults))` | `NoteAdditionError` idzie przez Binder jako `IllegalArgumentException` z `code`; nic nie jest zapisane; MISSING_CLOZE odrzucone, bo API nie ma kanału zgody (Q-01) |
| `CardContentProvider.bulkInsert` (NOTES + `deckId`) | wszystkie `ContentValues`; pusty `FLDS` pomijany zgodnie z KDoc (`:853`) | `addNewNotes(drafts)` z `AllCardsInTargetDeck` | `BatchRejected(index)`; nic nie jest zapisane (Q-11) |
| `AddContentApi.addNote` (biblioteka klienta) | bez zmian w F4; w F6: jedna notatka przez `bulkInsert` z `?deckId=`, gdy provider to obsługuje (wzorzec sprawdzania wersji z `7d110c5367`) | — | dokumentowane `null` dla nieudanego dodania (`api/api/AddContentApi.kt:47`) |
| `DeveloperOptionsFragment` | numer notatki | `addNewNote` | generator wybiera typ Basic, bo przy cloze `MissingCloze` byłby prawidłowy |
| strona IO (`PostRequestHandler`) | bez zmian | — | świadomy wyjątek: walidacja w JS strony i backendzie, poza repo (Q-13) |

### 4.7 Strażnik „jedynego miejsca”

- **Typ:** `AdmittedNote` ma konstruktor `internal`, a jedyną funkcją, która go woła, jest `NewNote.admit`.
- **Lint:** reguła `DirectCollectionAddNoteUsage` (severity error) zgłasza wywołania `com.ichi2.anki.libanki.Collection.addNote` i `addNotes` w kodzie aplikacji poza `NoteRepository`.
  - Wzorzec: `lint/rules/DirectToastMakeTextUsage.kt:47-58` (`getApplicableMethodNames` + `LintUtils.isAnAllowedClass`).
  - Rejestracja: `lint/IssueRegistry.kt:55`.
  - Testy obok istniejących w `lint-rules/src/test/java/com/ichi2/anki/lint/rules/`.
- **Jedna klasyfikacja:** po usunięciu `app/NoteFieldsCheckResult.kt` stan backendu tłumaczy na decyzję tylko `admit()`.

### 4.8 Następny niezmiennik agregatu (N-02): tylko szkic

Edycja nie podlega N-01 (#14664), więc `admit()` jej nie dotyczy. Szkic na później: `ExistingNote.edit(fields, tags, deckChange: DeckChange?)` w jednym `undoableOp`. Kolejność kroków:
1. `updateNote`, czyli operacja, która waliduje (P8);
2. `setDeck`;
3. `mergeUndoEntries` (P13).

Daje to jeden krok cofania. Błąd walidacji niczego wtedy nie zmienia (dziś zostawia przeniesioną talię, P8). Zakres `DeckChange` (wybrana karta, rodzeństwo czy zaznaczenie) to Q-03.

## 5. Before/after, plan faz, testy (krok 5)

### 5.1 Before/after

| miejsce dziś | before | after |
|---|---|---|
| `app/NoteEditorFragment.kt:1361-1370` | `addNoteJob.launch { checkNoteFieldsResponse(...); saveNoteWithProgress() }` | po K1: `undoableOp { addNewNote(draft, confirmation) }` w jednym wejściu zapisu |
| `app/NoteEditorFragment.kt:494-515` | MISSING_CLOZE rozpoznany po tekście; „Save” omija sprawdzenie | `catch (e: MissingCloze)` → dialog → `launchSaveNote(e.confirmation)`; zgoda ważna tylko dla tej treści |
| `app/NoteEditorFragment.kt:1309-1317` | `undoableOp { addNote(editorNote!!, deckId) }` | usunięte; zapis robi `NoteRepository.add` |
| `app/NoteEditorFragment.kt:2203` | `editorNote!!.fieldsCheck(getColUnsafe)` | `newNote.fieldsState()` (tylko podpowiedź; zmiana dostępu do kolekcji poza zakresem, jak w K1) |
| `app/instantnoteeditor/InstantEditorViewModel.kt:132-168` | `skipClozeCheck` pomija całe sprawdzenie; catch-all | `checkAndSaveNote(confirmation)`; typowany `Warning`; catch-all tylko spoza domeny |
| `app/instantnoteeditor/InstantNoteEditorActivity.kt:493-502`, `:527-541` | `when (errorMessage) { TR.addingYouHaveAClozeDeletionNote() -> … }` | `when (error) { is MissingCloze -> … }` |
| `app/NoteFieldsCheckResult.kt:21-62` | klasyfikacja + komunikat w jednym, typ się gubi | usunięty; komunikaty w `NoteAdditionError.userMessage()` (te same `TR.*`) |
| `app/provider/CardContentProvider.kt:946-987` | buduje notatkę i dodaje bez sprawdzenia (P1–P4b) | parse → `NoteRepository.newNote(...)` → `addNewNote` → wyjątek domenowy przez Binder |
| `app/provider/CardContentProvider.kt:895-944` | pętla `addNote` + `updateCard`; `continue` przy złym `MID`; częściowy zapis (P6) | parse wszystkich → `addNewNotes` (jedno `addNotes`) → wszystko albo nic |
| `api/FlashCardsContract.kt:270-271` | `ALLOW_EMPTY` nieużywane | `@Deprecated` z KDoc „puste notatki są odrzucane, kody błędów: …” (stała zostaje, bo kontrakt jest publiczny) |
| `api/api/AddContentApi.kt:74-91` | `insert` + `update` każdej karty | F6: jedno wywołanie przez `bulkInsert(?deckId=)`, gdy provider to wspiera |
| `app/preferences/DeveloperOptionsFragment.kt:241-247` | `addNote` bez sprawdzenia | `addNewNote` na typie Basic |
| `app/pages/PostRequestHandler.kt:168-172` | zapis IO przez backend | bez zmian (Q-13) |
| `libanki/src/test/java/com/ichi2/anki/libanki/CollectionTest.kt:214-216` | „should not be permitted”, asercja na zapytaniu | bez zmian (`libanki` = `pylib`); obietnicę spełnia test agregatu X1 |

### 5.2 Plan faz

Test-first według `AGENTS.md`: poprawka błędu wymaga testu regresji, który najpierw pada z oczekiwanego powodu. Runner to testy JVM (Robolectric) w `AnkiDroid/src/test`, `./gradlew :AnkiDroid:testPlayDebugUnitTest --tests …`. Każda faza to jeden commit przy liniowej historii; na koniec fazy `ktlintCheck` (po F5 także `lintAll`).

| faza | co | test-first? | zależy od |
|---|---|---|---|
| **F0** Decyzje | Q-01 (API odrzuca to, co edytor), Q-10 (rozmieszczenie kart w API), Q-11 (partia wszystko-albo-nic, zły `MID`) | — | maintainerzy edytora i `:api` |
| **F1** Testy charakteryzujące | W `test/provider/CardContentProviderTest.kt` przypiąć dzisiejsze P1, P3, P4, P6 (nazwy „currently …”), bez zmian produkcyjnych. Commit dotyka tylko `AnkiDroid/src/test/`. | **tak** (charakteryzacja) | — |
| **F2** Agregat | `app/notes/*` bez podpinania kanałów; `test/notes/NewNoteTest.kt` z przypadkami L1–L6 i X1–X12 napisanymi **przed** implementacją | **tak** | — |
| **F3** Edytory | `NoteEditorFragment`, `InstantEditorViewModel`, `InstantNoteEditorActivity` → agregat; usunięcie `NoteFieldsCheckResult.kt`. Najpierw test regresji X16 (czerwony dziś), potem zmiana. Strażnicy bez zmian treści: `test/NoteEditorTest.kt:125-135`, `:188-197`, `:228-238`; `test/instanteditor/InstantEditorViewModelTest.kt:81-98` | **tak** (X16 to błąd) | K1 fazy 1–3; kolizje z otwartymi PR na `NoteEditorFragment` (#23078, #22885, #23226 wg `refactor-opportunities/research.md`) |
| **F4** ContentProvider | Najpierw X13 i X14, czerwone dziś (P1, P6); potem podpięcie `insert` i `bulkInsert`; odwrócenie testów z F1; KDoc kodów błędów w `FlashCardsContract`; `ALLOW_EMPTY` → `@Deprecated`. Pomiar `bulkInsert` 2000 notatek przed i po (dodatkowe RPC `fieldsCheck` na pozycję). | **tak** (błąd) | F0: Q-01, Q-10, Q-11 |
| **F5** Strażnik | `DirectCollectionAddNoteUsage` + test lint (najpierw test z naruszeniem); `DeveloperOptionsFragment` przez `addNewNote`; wiersze w słowniku | **tak** (test reguły lint) | F3, F4 (inaczej lint zgłosi wywołania, których jeszcze nie przeniesiono) |
| **F6** (opcja) | `AddContentApi.addNote` jednym wywołaniem | nie (zmiana biblioteki klienta) | F4 |

### 5.3 Przypadki testowe niezmiennika

**Poziom agregatu (`test/notes/NewNoteTest.kt`, Robolectric z prawdziwym backendem):**

| id | operacja | oczekiwane |
|---|---|---|
| L1 | Basic „front”/„back” → `addNewNote` | 1 notatka, 1 karta, `undoStatus().undo == "Add Note"`, jeden krok cofania |
| L2 | Basic z pierwszym polem równym istniejącemu (DUPLICATE) | dodana (duplikaty są legalne) |
| L3 | Cloze `{{c1::x}}` | dodana |
| L4 | Cloze bez clozy + `MissingClozeConfirmation.of(note)` dla tej treści | dodana |
| L5 | Partia 3 poprawnych → `addNewNotes` | 3 notatki, jedna operacja |
| L6 | Typ z szablonem z deck override, `AllCardsInTargetDeck` | wszystkie karty w talii docelowej; jedno cofnięcie usuwa notatkę (P12) |
| L7 | Edycja istniejącej notatki z pustym pierwszym polem (`updateNote`) | dozwolona; agregat nie bierze udziału (#14664) |
| X1 | Basic z pustym pierwszym polem | `FirstFieldEmpty`; `noteCount` bez zmian; brak nowego wpisu cofania |
| X2 | pierwsze pole `" "` | `FirstFieldEmpty` (backend klasyfikuje jako EMPTY, P4b) |
| X3 | Basic z `{{c1::x}}` | `ClozeOutsideClozeNoteType` |
| X4 | Cloze z clozą w polu „Back Extra” | `ClozeOutsideClozeField` |
| X5 | Cloze bez clozy, bez zgody | `MissingCloze`, z `confirmation` w błędzie |
| X6 | Cloze bez clozy, zgoda wydana dla innej treści | `MissingCloze` |
| X7 | `newNote(..., fields)` ze złą liczbą pól | `FieldCountMismatch`, zanim backend zostanie wywołany |
| X8 | talia docelowa filtrowana | `TargetDeckFiltered` (dziś backend po cichu wybiera Default, P11) |
| X9 | talia docelowa nie istnieje | `TargetDeckMissing` |
| X10 | typ notatki nie istnieje | `NoteTypeMissing` |
| X11 | `admit()` na notatce już dodanej | `AlreadyAdded` |
| X12 | partia [ok, pusta, ok] | `BatchRejected(index = 1)`; `noteCount` bez zmian |

**Poziom kanałów:**

| id | kanał | oczekiwane | dziś |
|---|---|---|---|
| X13 | `CardContentProvider.insert` z pustym pierwszym polem | `IllegalArgumentException` z kodem `FIRST_FIELD_EMPTY`; `noteCount` bez zmian | czerwony: przyjęte (P1) |
| X14 | `bulkInsert` [ok, pusta, ok] | wyjątek z `BATCH_REJECTED`; `noteCount` bez zmian | czerwony: częściowy zapis (P6) |
| X15 | lint: `col.addNote(...)` w klasie aplikacji poza `NoteRepository` | błąd `DirectCollectionAddNoteUsage` | brak reguły |
| X16 | edytor: MISSING_CLOZE → zmiana treści na pustą → „Save” w dialogu | brak dodania, komunikat `TR.addingTheFirstFieldIsEmpty()` | [I] czerwony: „Save” omija sprawdzenie (`app/NoteEditorFragment.kt:508-512`) |
| M1 | edytor: pusty pierwszy element | snackbar `TR.addingTheFirstFieldIsEmpty()` | zielony dziś, ma zostać (`test/NoteEditorTest.kt:125-135`) |
| M2 | Instant Editor: brak clozy | `Warning` z tekstem `TR.addingYouHaveAClozeDeletionNote()` | zielony dziś, ma zostać (`test/instanteditor/InstantEditorViewModelTest.kt:81-88`) |
| M3 | edytor IO z EMPTY | `TR.notetypesNoOcclusionCreated2()` (`app/NoteFieldsCheckResult.kt:45-46`) | mapowanie ma przetrwać przeniesienie |

„Gotowe, gdy” z rankingu `01` (#1) w zawężonej wersji: jeden test parametryzowany po kanałach (edytor, Instant Editor, `insert`, `bulkInsert`) przechodzi z tą samą asercją dla notatki z pustym pierwszym polem (brak dodania, `noteCount` bez zmian). Część o zmianie talii (Q-03) przechodzi na N-02.

### 5.4 Nowe nazwy „load-bearing”

Projekt nie prowadzi formalnego rejestru kontraktów. Szukałem `load-bearing`, `contract registry` i `rejestr kontrakt` w `context/`, `docs/` i `AGENTS.md`. Najbliższe odpowiedniki to słownik [glossary.md](glossary.md), `lint/IssueRegistry.kt` i KDoc publicznego `api/FlashCardsContract.kt`. Tam proponuję rejestrację.

| nazwa | rodzaj | gdzie zarejestrować |
|---|---|---|
| `NewNote` | agregat (root): notatka przed dodaniem | słownik: nowy termin „new note” w „Tworzenie treści” |
| `admit()` / `AdmittedNote` | jedyne przejście „szkic → zapis” i jego dowód | słownik (operacja „admit”) |
| `NoteAdditionError` + 11 podtypów | błędy domenowe | KDoc `NoteAdditionError` |
| kody `FIRST_FIELD_EMPTY`, `CLOZE_OUTSIDE_CLOZE_NOTE_TYPE`, `CLOZE_OUTSIDE_CLOZE_FIELD`, `MISSING_CLOZE`, `FIELDS_CHECK_UNRECOGNIZED`, `FIELD_COUNT_MISMATCH`, `TARGET_DECK_MISSING`, `TARGET_DECK_FILTERED`, `NOTE_TYPE_MISSING`, `ALREADY_ADDED`, `BATCH_REJECTED` | **publiczny kontrakt** dla aplikacji zewnętrznych (prefiks komunikatu wyjątku) | KDoc `FlashCardsContract.Note` + changelog; po wydaniu nie zmieniać |
| `MissingClozeConfirmation` | zgoda użytkownika związana z treścią | słownik (przy „cloze”) |
| `CardPlacement.NoteTypeDefaults` / `AllCardsInTargetDeck` | polityka rozmieszczenia kart przy dodaniu | słownik; KDoc `AddContentApi` |
| `NoteRepository` | jedyny zapis nowych notatek | KDoc + allowlist reguły lint |
| `addNewNote` / `addNewNotes` | przypadki użycia | KDoc |
| `DirectCollectionAddNoteUsage` | identyfikator reguły lint | `lint/IssueRegistry.kt` |
| `ALLOW_EMPTY` | wycofywana stała kontraktu | `@Deprecated` w `api/FlashCardsContract.kt` |

## 6. Pytania, ryzyka, czego nie robimy

### Pytania

Q-01 i Q-03 pochodzą z `01`. Nowe pytania kontynuują jego numerację.

| id | pytanie | kto | odblokowuje |
|---|---|---|---|
| Q-01 | Czy ContentProvider i `:api` mają odrzucać to, co odrzuca edytor? Plan proponuje „tak”, bo inaczej N-01 nie byłby niezmiennikiem. Backend sam nie odrzuca (P5): rozstrzygnięte [E]. | maintainer edytora + maintainer `:api` | F4 |
| Q-10 | Czy w API karty mają zawsze trafiać do talii wskazanej przez wywołującego, także wbrew deck override szablonu? Tak jest dziś (`app/provider/CardContentProvider.kt:936-939`, `api/api/AddContentApi.kt:79-89`), ale to kształt z 2016 r. (`7d110c5367`) i może być przypadkowy. | maintainer `:api` | `CardPlacement` w F4 |
| Q-11 | `bulkInsert`: wszystko albo nic (propozycja) czy częściowo jak dziś (P6)? Zły `MID`: odrzucić partię czy pomijać jak dziś (`:914-917`)? | maintainer `:api` | F4 |
| Q-12 | Czy backend może dostać RPC „dodaj z wymuszoną talią kart” albo „dodaj ze sprawdzeniem pól”? Wtedy `AllCardsInTargetDeck` i sprawdzenie byłyby jedną transakcją, a nie tylko jednym krokiem cofania. | maintainer `anki-backend-android` / upstream | ryzyko z 4.4 |
| Q-13 | Czy JS strony IO zawsze blokuje notatkę bez zasłon (odpowiednik EMPTY, `app/NoteFieldsCheckResult.kt:45-46`), skoro Kotlin tego nie sprawdza? | maintainer image occlusion | wyjątek IO w 4.6 |
| Q-03 | Zmiana talii w edytorze: wybrana karta, rodzeństwo czy zaznaczenie? | product owner / maintainer przeglądarki | N-02 |

### Ryzyka

- **Aplikacje zewnętrzne, które dziś dodają puste notatki, dostaną wyjątek.** To ten sam typ, który już dostają za złą liczbę pól (`app/provider/CardContentProvider.kt:971-973`). `AddContentApi` w dokumentacji obiecuje `null` dla nieudanego dodania (`api/api/AddContentApi.kt:47`). Ograniczenie ryzyka: wpis w changelogu, kody błędów w KDoc i decyzja Q-01 przed F4.
- **Zależność od K1 i kolizje na `NoteEditorFragment`.** F3 rusza dopiero po fazach 1–3 K1. Do tego czasu F1, F2 i F4 są od edytora niezależne.
- **Słaba serializacja w providerze (`getColUnsafe`) zostaje.** Sprawdzenie i zapis biegną po sobie na tym samym wątku. Równoległa zmiana typu notatki między nimi skończy się błędem liczby pól z backendu (P8, P9), a nie cichym zapisem [I].
- **Wydajność `bulkInsert`:** dochodzi jedno RPC `fieldsCheck` na każdą pozycję. Pomiar w F4; historyczny punkt odniesienia to opis z `7d110c5367`.
- **`AllCardsInTargetDeck`** to dwie operacje przy deck override (jeden krok cofania, nie jedna transakcja); Q-12.

### Czego nie robimy

- N-02 (edycja jako jedna operacja; szkic w 4.8) i N-03 (decyzja Q-03).
- N-06 (pozycja #2 `01`) i N-07, które przekazuję do portu `CardAnswering` w `03`.
- Zapisu strony IO. Powiadamiania `ChangeManager` z providera (ankidroid/Anki-Android#20907, „infeasible … due to Android limitations” wg `refactor-opportunities/research.md`).
- Zamiany `getColUnsafe` → `withCol` i zmian w `libanki`, która ma zostać 1:1 z `pylib`.
- PR do upstreamu.

## 7. Progress

> Konwencja jak w `refactor-opportunities/plan.md`: `- [ ]` do zrobienia, `- [x]` zrobione, po zrobieniu dopisać ` — <sha>`.

### F0: Decyzje
- [ ] Q-01, Q-10, Q-11 rozstrzygnięte i wpisane do tego planu

### F1: Testy charakteryzujące
- [ ] P1, P3, P4, P6 przypięte w `CardContentProviderTest`, zielone na niezmienionym kodzie
- [ ] Commit dotyka tylko `AnkiDroid/src/test/`

### F2: Agregat
- [ ] L1–L6 i X1–X12 napisane przed implementacją, czerwone
- [ ] `app/notes/*` dodane; L1–L6 i X1–X12 zielone; żaden kanał jeszcze nie podpięty

### F3: Edytory
- [ ] X16 czerwony przed zmianą z opisanego powodu
- [ ] Edytor i Instant Editor przez `addNewNote`; X16 zielony; M1–M3 i istniejące testy edytorów zielone
- [ ] `NoteFieldsCheckResult.kt` usunięty; `rg 'addingYouHaveAClozeDeletionNote\(\) ->' AnkiDroid/src/main` = 0

### F4: ContentProvider
- [ ] X13, X14 czerwone przed zmianą (P1, P6)
- [ ] `insert`, `bulkInsert` przez agregat; X13, X14 zielone; testy z F1 odwrócone
- [ ] KDoc kodów błędów; `ALLOW_EMPTY` `@Deprecated`; pomiar `bulkInsert` zapisany

### F5: Strażnik
- [ ] Test reguły lint czerwony, potem `DirectCollectionAddNoteUsage` zielony
- [ ] `rg -n '\baddNotes?\(' AnkiDroid/src/main` pokazuje wywołania `Collection` tylko w `app/notes/NoteRepository.kt`
- [ ] Słownik uzupełniony o nazwy z 5.4

### F6 (opcja): `AddContentApi` jednym wywołaniem
- [ ] decyzja, czy robić
