# Raport architektoniczny: moduł 4 (10xArchitect)

Źródła to wyłącznie artefakty L2–L5 z `context/`. **[I]** oznacza wniosek, którego artefakt nie sprawdził w runtime. Plany z L4 i L5 nie są jeszcze zrealizowane: ich sekcje Progress są puste.

## 1. Opisane projekty

Wszystkie wejścia powstały na **jednym repozytorium: AnkiDroid**, forku `Zikuszymek/Anki-Android` repozytorium `ankidroid/Anki-Android`, gałąź `10xdevs-m4`. Commity kursu dotykają tylko `context/`, `.agents/` i `.claude/`, więc kod produktu jest wszędzie identyczny z `694a1ffaef`.

- **Stack:** Kotlin (+ trochę Javy), Android, Gradle multi-module. Reguły domeny wykonuje backend Rust (`anki-backend-android` 0.1.77) wołany przez JNI i protobuf, opakowany przez `libanki`, port `pylib` 1:1.
- **Skala (L2):** 990 plików produkcyjnych, 15 capability, 3498 commitów w 12 miesięcy, 113 autorów.

| Lekcja | Artefakt | HEAD przy powstaniu |
|---|---|---|
| L2 | [repo-map.md](map/repo-map.md) | historia do `694a1ffaef` |
| L3 | [note-save-flow/research.md](changes/note-save-flow/research.md) | `ef822ce159` |
| L4 | [research.md](changes/refactor-opportunities/research.md) §3, [plan.md](changes/refactor-opportunities/plan.md), [plan-review.md](changes/refactor-opportunities/reviews/plan-review.md) | `72bb646394` |
| L5 | [01-domain-distillation.md](domain/01-domain-distillation.md), [03-anti-corruption-layer.md](domain/03-anti-corruption-layer.md) | `c3ffc7cc79` |
| L5 | [02-invariant-aggregate-refactor.md](domain/02-invariant-aggregate-refactor.md) z sondą [5-invariant-probe.md](domain/evidence/5-invariant-probe.md) | `924810ff64` |

## 2. Mapa projektu (L2)

1. **Strefy ryzyka:** review, deck-picker, note-editor, engine, storage-profiles, card-browser. Cztery ekrany rdzenia mają razem 31% zmian.
2. **Lokalne centra:**
   - `CollectionManager` (180 zależnych) i `Collection` (155) obejmują przechodnio 44% kodu, a 23 pliki omijają `libanki` i wołają `Backend` bezpośrednio. W capability engine (`libanki` + `CollectionManager`) jedna osoba ma 73% autorstwa.
   - `DeckPicker.kt` (2692 linie, fan-out 177) tworzy 8 pętli z sync, storage i importem.
3. **Entry pointy:** `AnkiDroidApp` i `AnkiActivity` strukturalnie są warstwą wejścia, choć leżą w foundations. Na zewnątrz: ContentProvider i `:api`, JS API (kontrakt tylko przez stringi, 59 nazw wobec 60 gałęzi) oraz intencje.
4. **Unknowns:** backend Rust, zewnętrzni konsumenci `:api` i JS API, crashe w produkcji, 55 plików bez zależnych statycznie, sprzężenia niewidoczne dla jdeps (`ChangeManager`, `const val`, refleksja).

## 3. Analiza ficzera (L3)

**Przepływ:** zapis notatki, od `NoteEditorFragment.saveNote()` do granicy backendu Rust. Wybrany, bo note-editor to strefa ryzyka nr 3 (35,6% fixów, 7 revertów image occlusion). Dotyka też strefy engine i powiązania review → note-editor.

**Feature overview:**
- **Wejście:** użytkownik zapisuje w edytorze (2928 linii) przez menu Save, Ctrl+Enter albo dialog clozy lub panelu przeglądarki. `NoteEditorCaller` wybiera tryb dodawania albo edycji.
- **Zmiana stanu:** dodawanie robi backendowy fields check, potem `undoableOp { addNote }`; edycja robi `undoableOp { updateNote }` bez walidacji. Blok idzie przez szeregową kolejkę `CollectionManager.withCol`, `libanki` i JNI do Rust.
- **Powrót:** `OpChanges` trafiają do subskrybentów `ChangeManager`. Host dostaje `setResult` z `EXTRA_*` albo reset pól ze snackbarem „dodano N kart”.

**Technical debt:**
1. **TD-1, waga wysoka:** dodanie biegnie w `addNoteJob` (`RunOnlyOnce`, czyli gołe `lifecycleScope.launch`) poza `launchCatchingTask`. Wyjątek backendu kończy się więc prawdopodobnie crashem zamiast dialogu **[I]**. Żaden test tego nie pokrywa, a w `androidTest` nie ma ani jednego zapisu.
2. **TD-6, cztery ścieżki zapisu:** edytor, Instant Editor, image occlusion i ContentProvider mają różną semantykę. ast-grep potwierdził, że provider ma 0× `undoableOp` i 0× fields check (zera sprawdzone grepem).
3. **TD-15, znalezione ast-grepem:** `CardBrowserFragment` nadpisuje `opExecuted`, ale nigdy się nie subskrybuje, więc ta metoda jest martwa.

## 4. Plan refaktoryzacji (L4)

**Ranking:** 1. K1, jedno wejście zapisu; 2. K3, odświeżanie przez op-changes; 3. K6, kontrakt hosta kontrolera multimediów. Odrzucone: K2 (wymaga decyzji o pojęciach biznesowych; wraca w L5 jako N-01), K4 (ekran do wymiany, koszt L), K5 i K7.

**Wybrane: K1.**
- **Dziś:** 5 wejść zapisu, 3 mechanizmy pojedynczego wykonania i 3 granice błędu.
- **Docelowo:** jedna ścieżka `suspend` pod guardem `saveNoteJob`, z `launchCatchingTask` jako jedyną granicą błędu. Dodanie biegnie inline, bez `RunOnlyOnce`. Ochrona #17375 przed podwójnym dodaniem zostaje, a panel przeglądarki czeka na trwający zapis. Przy okazji dwa bugfixy z testami regresji.

**Świadomie NIE robimy:** K2–K7, `getColUnsafe` → `withCol`, zapisu image occlusion, kontraktu hosta (kody wyniku, extras, `NoteEditorCaller`), P-17 (dwa kroki undo) ani PR do upstreamu.

| Faza | Co | Weryfikacja |
|---|---|---|
| 1 | Testy charakteryzujące trybu dodawania (podwójne dodanie, dialog clozy) | auto: testy, `git show --stat`; ręcznie: przegląd testów |
| 2 | Bugfix P-01: granica błędu dla dodania | auto: test czerwony → zielony; ręcznie: dodanie z DeckPickera i przeglądarki |
| 3 | Spike harnessu wyścigów, dodanie inline, dialog clozy przez guard | auto: testy P-03 i clozy, grep `RunOnlyOnce` = 0; ręcznie: 3 scenariusze |
| 4 | Bugfix: wycofanie `editorNote` po nieudanym `updateNote` | auto: test czerwony → zielony; ręcznie: zwykła edycja |
| 5 | Panel przeglądarki czeka na zapis; wygrywa najnowsza komenda | auto: `CardBrowserPaneSaveTest`, pełne JVM, `lintAll ktlintCheck`; ręcznie: tablet |

Przegląd planu dał werdykt REVISE, a po poprawkach SOUND. Znalazł 1 problem krytyczny, 2 ostrzeżenia i 3 obserwacje; wszystkie poprawiono.

## 5. Domena wg DDD (L5)

**Ubiquitous language (`01`):**
- **Słownik:** 64 terminy, tylko 2 bez nazwy w kodzie. Problemem jest nadmiar nazw.
- **Kluczowe pojęcia:** note, card, note type (m.in. `NotetypeJson`, `Model`, `mid`), rating (`CardAnswer.Rating` i przestarzały `Ease`), deck.
- **Rozjazdy:** „card type” to stan karty albo szablon; „ease” to ocena albo współczynnik łatwości; w UI „card” znaczy notatkę. **D-01:** podręcznik mówi, że zmiana talii dotyczy wybranej karty, a kod przenosi wszystkie karty od wywołującego. AnkiDroid jest wobec Anki *conformistem*.

**Niezmiennik #1 (`02`), N-01:** *notatka powstaje w kolekcji tylko po przejściu sprawdzenia pól*: niepuste pierwsze pole, cloze tylko w typie i polu cloze, brak clozy tylko po zgodzie na tę konkretną treść.
- **Agregat:** nowy root `NewNote` (notatka przed dodaniem, talia docelowa, rozmieszczenie kart). To kandydat #1 z `01` („Notatka z kartami”, Core, contradicted), zawężony do reguły R-01.
- **Wybór:** z 12 niezmienników tylko N-01 łączy najwyższą rdzeniowość, naruszenie dowiedzione w runtime i największe rozsmarowanie (11 plików, 7 warstw). Drugi był N-02 (po nieudanym `updateNote` zmiana talii zostaje, P8), ale żyje w jednym pliku i czeka na Q-03.
- **Dziś pilnuje tylko UI:** sprawdzenie poprzedza 2 z 5 wywołań `addNote` i w obu ekranach istnieje obejście. Sonda z prawdziwym backendem pokazała, że `libanki` i backend reguły nie egzekwują: ContentProvider i `Collection.addNote` przyjmują puste pierwsze pole i błędną clozę (P1–P5), a `bulkInsert` zapisuje część partii przed wyjątkiem (P6).
- **Projekt:** tylko `NewNote.admit()` wydaje dowód `AdmittedNote`, a `NoteRepository` zapisuje wyłącznie ten dowód jednym RPC (`addNote` albo atomowe `addNotes`). Lint `DirectCollectionAddNoteUsage` zabrania `Collection.addNote` poza repozytorium.
**Anti-Corruption Layer (`03`):**
- **Przeciekająca zależność:** backend Anki (`anki.*`, `net.ankiweb.rsdroid`), znany 135 plikom produkcyjnym w 5 modułach.
- **Wybrany kanał:** ocena `CardAnswer.Rating`, która ma 10 reprezentacji i 4 polityki dla `UNRECOGNIZED`.
- **Głębokość przecieku:** 5 warstw: libanki, ViewModel, widoki (View i Compose), dialog oraz dwa publiczne kontrakty (AnkiDroid API, JS API).
- **Projekt:** `Rating` w `:anki-common`, port `CardAnswering` i adapter `BackendCardAnswering`. Grep po `CardAnswer` w modułach aplikacji ma spaść z 11 plików do 1.

## 6. Decyzje, które należą do mnie

1. Pracowałem w dwóch sesjach AI: jedna uruchamiała skille i pisała artefakty, a druga sprawdzała w kodzie każde pytanie planera i przeglądu, zanim odpowiedziałem.
2. Prawie wszystkie moje odpowiedzi zaproponowała ta druga sesja: osobny bugfix P-01 wbrew rekomendacji planera, kryterium „po nieudanym zapisie `hasUnsavedChanges()` znów zwraca `true`”, testy charakteryzujące przed bugfixem i zakleszczenie przy `useReentrantLock = false` w F1 przeglądu (`plan-review.md` zapisuje je jako moją uwagę, bo to ja je przekazałem).
3. Ja decydowałem, czy te propozycje przyjąć. Zakres „tylko K1” wziąłem z rekomendacji planera, a całą pracę trzymam w forku, bez PR do upstreamu, bo `AI_POLICY.md` AnkiDroid na to nie pozwala.
4. W dwóch miejscach wybrałem inaczej, niż radziło AI: mapę z L2 zbudowałem skillem `/10x-repo-map` zamiast ręcznych promptów, a znaleziska przeglądu planu rozstrzygałem od razu, zamiast najpierw zapisać raport.
5. K2 odpadł w L4 jako decyzja o pojęciach biznesowych, a w L5 analiza DDD wybrała tę samą regułę jako niezmiennik #1 (N-01); pytania produktowe, od których zależą plany `02` i `03` (Q-01, Q-03, Q-10, Q-11 oraz Q-1 z ACL), zostawiam maintainerom.
