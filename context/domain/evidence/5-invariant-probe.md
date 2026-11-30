---
title: "Dowód: sonda zachowania backendu przy dodawaniu i edycji notatki"
created: 2026-11-30
type: evidence
for: context/domain/02-invariant-aggregate-refactor.md
backend: "anki-backend-android 0.1.77-anki26.09.4 (gradle/libs.versions.toml:78)"
code_state: 694a1ffaef (kod produktu), HEAD 924810ff64
---

# Sonda: dodanie i edycja notatki na prawdziwym backendzie

**Cel.** Rozstrzygnąć w runtime, a nie wnioskiem z kodu, trzy pytania z planu 02:
czy backend sam odrzuca notatkę, której edytor by nie przyjął (Q-01 z `01-domain-distillation.md`);
czy dodanie hurtowe przez ContentProvider jest atomowe;
czy edycja ze zmianą talii jest jedną operacją (P-17 z `context/changes/refactor-opportunities/research.md`).

**Jak.** Dwa tymczasowe testy Robolectric w `AnkiDroid/src/test/java/com/ichi2/anki/provider/`
(`ZzInvariantProbeTest`, `ZzInvariantProbe2Test`), uruchomione 2026-11-30 poleceniem
`./gradlew :AnkiDroid:testFullDebugUnitTest --tests '<klasa>' --offline`. Testy niczego nie asercjonują,
tylko wypisują wynik. **Po odczycie oba pliki usunięto**; kod produkcyjny nie był zmieniany.
Źródła są niżej, więc sondę da się odtworzyć.

## Wynik (dosłownie z `system-out` raportu JUnit)

```
PROBE| P1 basic empty-first: ACCEPTED nid=1796036696825 notes+1 cards+1 fieldsCheck=EMPTY
PROBE| P2 basic all-empty: ACCEPTED nid=1796036696838 notes+1 cards+1 fieldsCheck=EMPTY
PROBE| P3 cloze missing-cloze: ACCEPTED nid=1796036696839 notes+1 cards+1 fieldsCheck=MISSING_CLOZE
PROBE| P4 basic cloze-outside-cloze-notetype: ACCEPTED nid=1796036696840 notes+1 cards+1 fieldsCheck=NOTETYPE_NOT_CLOZE
PROBE| P4b basic whitespace-first: ACCEPTED nid=1796036696841 notes+1 cards+1 fieldsCheck=EMPTY
PROBE| P5 pre-add fieldsCheck=EMPTY
PROBE| P5 col.addNote empty-first: ACCEPTED cards=1
PROBE| P6 bulkInsert: THREW IllegalArgumentException: Incorrect flds argument : only-one-field; notes+2 persisted
PROBE| P7 after setDeck undo label=Change Deck
PROBE| P7 after updateNote undo label=Update Note
PROBE| P7 after ONE undo: card did==target? true, field0='edit-front', next undo label=Change Deck
PROBE| P7 sibling card did==target? false
PROBE| P8 updateNote with 3 fields: REJECTED BackendInvalidInputException: note has 3 fields, expected 2
PROBE| P8 card deck after failed update: moved=true (orig=1 new=1796036696864)
PROBE2| Q1 addNotes(valid, 3-field): REJECTED BackendInvalidInputException: note has 3 fields, expected 2; notes+0
PROBE2| Q1b addNotes(empty-first): ACCEPTED notes+1
PROBE2| Q2 addNote(filtered): ACCEPTED card.did==filtered? false did=1 odid=0
PROBE2| Q3 after add+setDeck+merge undo label=Add Note
PROBE2| Q3 after ONE undo: note exists=false, next undo label=Add Note
PROBE2| Q4 after setDeck+updateNote+merge undo label=Change Deck
PROBE2| Q4 after ONE undo: deck restored=true, field restored=true
```

## Mapowanie na identyfikatory używane w planie 02

| id w 02 | linia wyniku | co pokazuje |
|---|---|---|
| P1 | `P1 basic empty-first` | `CardContentProvider.insert` przyjmuje notatkę z pustym pierwszym polem; `fieldsCheck` po zapisie = `EMPTY` |
| P2 | `P2 basic all-empty` | j.w. dla wszystkich pól pustych; powstaje 1 karta |
| P3 | `P3 cloze missing-cloze` | provider przyjmuje notatkę cloze bez clozy (`MISSING_CLOZE`) bez żadnej zgody |
| P4 | `P4 basic cloze-outside-cloze-notetype` | provider przyjmuje składnię cloze w typie Basic (`NOTETYPE_NOT_CLOZE`) |
| P4b | `P4b basic whitespace-first` | pierwsze pole z samą spacją backend klasyfikuje jako `EMPTY`; provider przyjmuje |
| P5 | `P5 …` | `Collection.addNote` (libanki → backend) przyjmuje notatkę, dla której ten sam backend zwraca `EMPTY` |
| P6 | `P6 bulkInsert` | `bulkInsert` rzuca na 3. elemencie, ale 2 wcześniejsze notatki (w tym pusta) zostały zapisane |
| P7 | `P7 …` | `setDeck` + `updateNote` to dwa wpisy cofania („Change Deck”, „Update Note”); jedno cofnięcie zostawia talię zmienioną |
| P8 | `P8 …` | gdy `updateNote` po `setDeck` się nie uda, przeniesienie karty zostaje (brak wycofania) |
| P9 | `Q1 addNotes(valid, 3-field)` | `Collection.addNotes` z jedną błędną notatką odrzuca całą partię, nic nie zostaje zapisane |
| P10 | `Q1b addNotes(empty-first)` | `addNotes` też nie sprawdza pierwszego pola |
| P11 | `Q2 addNote(filtered)` | `addNote` do talii filtrowanej nie rzuca, tylko **po cichu** kładzie kartę w talii o id 1 (Default) |
| P12 | `Q3 …` | `addNote` + `setDeck` + `mergeUndoEntries` = jeden krok cofania „Add Note”; jedno cofnięcie usuwa notatkę |
| P13 | `Q4 …` | `setDeck` + `updateNote` + `mergeUndoEntries` = jeden krok cofania; jedno cofnięcie przywraca talię i pole |

Ograniczenia: Robolectric z prawdziwą biblioteką backendu (JVM), nie urządzenie. Sonda nie sprawdzała
strony image occlusion (JS, poza JVM) ani wywołań z innego procesu (Binder).

## Źródło sondy 1

```kotlin
// SPDX-License-Identifier: GPL-3.0-or-later
// TEMPORARY PROBE (context/domain/02): records backend behaviour, asserts nothing. Delete after reading output.

package com.ichi2.anki.provider

import android.content.ContentValues
import android.os.Process
import androidx.core.net.toUri
import androidx.test.ext.junit.runners.AndroidJUnit4
import com.ichi2.anki.BuildConfig
import com.ichi2.anki.CollectionManager
import com.ichi2.anki.EmptyApplicationCategory
import com.ichi2.anki.FlashCardsContract
import com.ichi2.anki.RobolectricTest
import com.ichi2.anki.libanki.Utils
import com.ichi2.testutils.EmptyApplication
import com.ichi2.testutils.grantPermissions
import org.junit.Before
import org.junit.Test
import org.junit.experimental.categories.Category
import org.junit.runner.RunWith
import org.robolectric.Robolectric
import org.robolectric.annotation.Config
import org.robolectric.shadows.ShadowBinder

@RunWith(AndroidJUnit4::class)
@Config(application = EmptyApplication::class)
@Category(EmptyApplicationCategory::class)
class ZzInvariantProbeTest : RobolectricTest() {
    private lateinit var provider: CardContentProvider
    private val authority = "${BuildConfig.APPLICATION_ID}.flashcards"

    @Before
    fun setUpProvider() {
        CollectionManager.setColForTests(col)
        grantPermissions("${BuildConfig.APPLICATION_ID}.permission.READ_WRITE_DATABASE")
        provider = Robolectric.buildContentProvider(CardContentProvider::class.java).create(authority).get()
        ShadowBinder.setCallingPid(Process.myPid() + 1)
    }

    private fun out(msg: String) = println("PROBE| $msg")

    private fun insert(
        label: String,
        noteTypeName: String,
        vararg fields: String,
    ) {
        val nt = col.notetypes.byName(noteTypeName)!!
        val values =
            ContentValues().apply {
                put(FlashCardsContract.Note.MID, nt.id)
                put(FlashCardsContract.Note.FLDS, Utils.joinFields(arrayOf(*fields)))
            }
        val notesBefore = col.noteCount()
        val cardsBefore = col.cardCount()
        try {
            val uri = provider.insert("content://$authority/notes".toUri(), values)
            val nid = uri!!.lastPathSegment!!.toLong()
            val note = col.getNote(nid)
            out(
                "$label: ACCEPTED nid=$nid notes+${col.noteCount() - notesBefore} cards+${col.cardCount() - cardsBefore} " +
                    "fieldsCheck=${note.fieldsCheck(col)}",
            )
        } catch (e: Exception) {
            out("$label: REJECTED ${e.javaClass.simpleName}: ${e.message} notes+${col.noteCount() - notesBefore}")
        }
    }

    @Test
    fun probe() {
        // 1. provider.insert: channels without fields check
        insert("P1 basic empty-first", "Basic", "", "back")
        insert("P2 basic all-empty", "Basic", "", "")
        insert("P3 cloze missing-cloze", "Cloze", "plain text", "")
        insert("P4 basic cloze-outside-cloze-notetype", "Basic", "{{c1::x}}", "b")
        insert("P4b basic whitespace-first", "Basic", " ", "b")

        // 2. libanki addNote directly (same backend RPC as editors use after their check)
        run {
            val n = col.newNote(col.notetypes.byName("Basic")!!)
            n.setField(0, "")
            n.setField(1, "back")
            out("P5 pre-add fieldsCheck=${n.fieldsCheck(col)}")
            try {
                val res = col.addNote(n, 1L)
                out("P5 col.addNote empty-first: ACCEPTED cards=${res.count}")
            } catch (e: Exception) {
                out("P5 col.addNote empty-first: REJECTED ${e.javaClass.simpleName}: ${e.message}")
            }
        }

        // 3. bulkInsert atomicity: valid, empty-first, then wrong field count
        run {
            val nt = col.notetypes.byName("Basic")!!
            fun cv(vararg f: String) =
                ContentValues().apply {
                    put(FlashCardsContract.Note.MID, nt.id)
                    put(FlashCardsContract.Note.FLDS, Utils.joinFields(arrayOf(*f)))
                }
            val before = col.noteCount()
            try {
                val n =
                    provider.bulkInsert(
                        "content://$authority/notes?deckId=1".toUri(),
                        arrayOf(cv("bulk-ok", "b"), cv("", "b"), cv("only-one-field")),
                    )
                out("P6 bulkInsert: returned $n, notes+${col.noteCount() - before}")
            } catch (e: Exception) {
                out("P6 bulkInsert: THREW ${e.javaClass.simpleName}: ${e.message}; notes+${col.noteCount() - before} persisted")
            }
        }

        // 4. NoteEditorFragment edit sequence: setDeck (op 1) then updateNote (op 2)
        run {
            val note = addBasicAndReversedNote("edit-front", "edit-back")
            val cards = note.cards(col)
            val newDid = col.decks.id("Target")
            val c0 = cards[0]
            col.setDeck(listOf(c0.id), newDid)
            out("P7 after setDeck undo label=${col.undoStatus().undo}")
            note.setField(0, "edited")
            col.updateNote(note)
            out("P7 after updateNote undo label=${col.undoStatus().undo}")
            col.undo()
            val reloadedCard = col.getCard(c0.id)
            val reloadedNote = col.getNote(note.id)
            out(
                "P7 after ONE undo: card did==target? ${reloadedCard.did == newDid}, " +
                    "field0='${reloadedNote.fields[0]}', next undo label=${col.undoStatus().undo}",
            )
            out("P7 sibling card did==target? ${col.getCard(cards[1].id).did == newDid}")
        }

        // 5. failure after setDeck: updateNote rejected -> is the deck move rolled back?
        run {
            val note = addBasicNote("fail-front", "fail-back")
            val cid = note.cards(col)[0].id
            val origDid = col.getCard(cid).did
            val newDid = col.decks.id("Target2")
            col.setDeck(listOf(cid), newDid)
            note.fields.add("third field that does not exist in note type")
            try {
                col.updateNote(note)
                out("P8 updateNote with 3 fields: ACCEPTED")
            } catch (e: Exception) {
                out("P8 updateNote with 3 fields: REJECTED ${e.javaClass.simpleName}: ${e.message}")
            }
            val did = col.getCard(cid).did
            out("P8 card deck after failed update: moved=${did == newDid} (orig=$origDid new=$newDid)")
        }
    }
}
```

## Źródło sondy 2

```kotlin
// SPDX-License-Identifier: GPL-3.0-or-later
// TEMPORARY PROBE (context/domain/02): records backend behaviour, asserts nothing. Delete after reading output.

package com.ichi2.anki.provider

import androidx.test.ext.junit.runners.AndroidJUnit4
import com.ichi2.anki.RobolectricTest
import com.ichi2.anki.libanki.AddNoteRequest
import org.junit.Test
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class ZzInvariantProbe2Test : RobolectricTest() {
    private fun out(msg: String) = println("PROBE2| $msg")

    @Test
    fun probe() {
        val basic = col.notetypes.byName("Basic")!!

        // Q1: addNotes batch with one invalid note -> rolled back?
        run {
            val ok = col.newNote(basic).apply { setField(0, "batch-ok"); setField(1, "b") }
            val bad = col.newNote(basic).apply { fields.add("extra") }
            val before = col.noteCount()
            try {
                col.addNotes(listOf(AddNoteRequest(ok, 1L), AddNoteRequest(bad, 1L)))
                out("Q1 addNotes(valid, 3-field): ACCEPTED notes+${col.noteCount() - before}")
            } catch (e: Exception) {
                out("Q1 addNotes(valid, 3-field): REJECTED ${e.javaClass.simpleName}: ${e.message}; notes+${col.noteCount() - before}")
            }
            val empty = col.newNote(basic).apply { setField(0, ""); setField(1, "b") }
            val before2 = col.noteCount()
            try {
                col.addNotes(listOf(AddNoteRequest(empty, 1L)))
                out("Q1b addNotes(empty-first): ACCEPTED notes+${col.noteCount() - before2}")
            } catch (e: Exception) {
                out("Q1b addNotes(empty-first): REJECTED ${e.javaClass.simpleName}: ${e.message}")
            }
        }

        // Q2: addNote into a filtered deck
        run {
            addBasicNote("seed", "seed")
            val filtered = col.decks.newFiltered("Filtered probe")
            val n = col.newNote(basic).apply { setField(0, "to-filtered"); setField(1, "b") }
            try {
                col.addNote(n, filtered)
                val card = n.cards(col)[0]
                out("Q2 addNote(filtered): ACCEPTED card.did==filtered? ${card.did == filtered} did=${card.did} odid=${card.oDid}")
            } catch (e: Exception) {
                out("Q2 addNote(filtered): REJECTED ${e.javaClass.simpleName}: ${e.message}")
            }
        }

        // Q3: add + setDeck merged into one undo step
        run {
            val n = col.newNote(basic).apply { setField(0, "merge-add"); setField(1, "b") }
            col.addNote(n, 1L)
            val step = col.undoStatus().lastStep
            val target = col.decks.id("Merge target")
            col.setDeck(n.cardIds(col), target)
            col.mergeUndoEntries(step)
            out("Q3 after add+setDeck+merge undo label=${col.undoStatus().undo}")
            col.undo()
            val exists = col.db.queryLongScalar("select count() from notes where id = ?", n.id)
            out("Q3 after ONE undo: note exists=${exists > 0}, next undo label=${col.undoStatus().undo}")
        }

        // Q4: setDeck + updateNote merged into one undo step
        run {
            val n = addBasicAndReversedNote("merge-edit", "b")
            val cid = n.cardIds(col)[0]
            val origDid = col.getCard(cid).did
            val target = col.decks.id("Merge target 2")
            col.setDeck(listOf(cid), target)
            val step = col.undoStatus().lastStep
            n.setField(0, "merge-edit-changed")
            col.updateNote(n)
            col.mergeUndoEntries(step)
            out("Q4 after setDeck+updateNote+merge undo label=${col.undoStatus().undo}")
            col.undo()
            out(
                "Q4 after ONE undo: deck restored=${col.getCard(cid).did == origDid}, " +
                    "field restored=${col.getNote(n.id).fields[0] == "merge-edit"}",
            )
        }
    }
}
```
