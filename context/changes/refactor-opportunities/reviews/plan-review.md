<!-- PLAN-REVIEW-REPORT -->
# Plan Review: K1: jedno strzeżone wejście zapisu w edytorze

- **Plan**: context/changes/refactor-opportunities/plan.md
- **Mode**: Deep
- **Date**: 2026-11-29
- **Verdict**: REVISE (before triage) → SOUND (after fixes)
- **Findings**: 1 critical, 2 warnings, 3 observations

## Verdicts

| Dimension | Verdict |
|-----------|---------|
| End-State Alignment | PASS |
| Lean Execution | PASS |
| Architectural Fitness | PASS |
| Blind Spots | FAIL |
| Plan Completeness | WARNING |

## Grounding

- 11/11 paths ✓, 12/12 symbols ✓, line refs ✓, brief↔plan ✓.
- Progress 5/5 phases and 31/31 rows ✓ (34/34 after triage).
- ✗ The cited spy precedent (`EmptyCardsViewModelTest:20-26`) is a relaxed `mockk<Collection>`, not a spy.
- Deep checks:
  - P-01 crash confirmed: `withProgress` and `undoableOp` have no catch.
  - The inline add changes none of the 34 direct `saveNote()` test calls, which all run under `runTest` with Unconfined Main.

## Findings

### F1 — The latch test setup hangs instead of failing

- **Severity**: ❌ CRITICAL
- **Impact**: 🔬 HIGH — architectural stakes; think carefully before deciding
- **Dimension**: Blind Spots
- **Location**: Phase 3 §1 (P-03), Phase 5 §1 (all cases), Key Discoveries
- **Detail**:
  - With `setTestDispatcher(executor, useReentrantLock = false)`, `getColUnsafe` becomes `runBlocking { withQueue }` (`CollectionManager.kt:451-460`, `:477-483`). It queues behind the blocked spy.
  - The main thread calls it during the hold:
    - `allowSaveAction()` in add mode;
    - `hasUnsavedChanges()` (`NEF:1227-1228`);
    - `hasTag(getColUnsafe)` (`NEF:1404`);
    - `reloadNoteFromCollection()` (`NEF:1267`).
  - The test thread is the main thread, so nothing can release the latch: deadlock.
  - `withBrowser` is private (`CardBrowserTest:2189`) and runs in `runTest` with Unconfined Main (`AnkiTest.kt:406-407`).
  - No test spies a real `Collection` today.
- **Fix A ⭐ Recommended**: Virtual collection queue: `withCollectionAccessOn(StandardTestDispatcher)`.
  - Strength: No thread to release. The save is held before the `withCol` block runs, which is where today's code loses edits.
  - Tradeoff: Models "save queued" rather than "backend mid-call".
  - Confidence: MED — never used with NoteEditorFragment.
  - Blind spot: Behavior of the helper with `getColUnsafe`.
- **Fix B**: Real-thread latch released from a helper thread, `await(timeout)` in the spy, an event log and a per-test timeout.
  - Strength: Models the backend actually mid-call.
  - Tradeoff: Thread-state polling and timeouts can be flaky in CI.
  - Confidence: MED.
  - Blind spot: Robolectric's looper while the main thread is blocked in `runBlocking`.
- **Decision**: FIXED (Fix A, with the user's clarifications)
  - The user pointed out that `withCollectionAccessOn` sets `useReentrantLock = false` (`CollectionManagerTestUtils.kt:14`). The virtual queue therefore deadlocks the same way (`CollectionManager.kt:448-460`). With `StandardTestDispatcher` this likely happens even with nothing on hold (`setTagsFromStr`, `NEF:1352`).
  - Plan changes:
    1. A harness spike is the first step of Phase 3. It calls `getColUnsafe` on the test thread during a hold and with no hold.
    2. Every race test has a timeout that works from outside the test. A coroutine `withTimeout` cannot interrupt `runBlocking`.
    3. If the spike hangs, each affected test either switches to Fix B or moves to manual verification. The decision is recorded in Phase 3 §1, and a moved case gets a new Manual row.
  - Progress row 3.9 added.

### F2 — Phase 5 "fails today" predictions for cases 2 and 3 are wrong

- **Severity**: ⚠️ WARNING
- **Impact**: 🔎 MEDIUM — real tradeoff; pause to reason through it
- **Dimension**: Plan Completeness
- **Location**: Phase 5 §1 cases 1–3, criterion 5.1
- **Detail**:
  - **Case 2.** The `updateNote` argument is the old cached note, already edited, and it is evaluated before the spy blocks. The DB gets the edit, and the `NOTE_EDITOR` refresh (`CB:660-672`, `CBVM:844-859`) restores it in the fields. The test passes today.
  - **Case 3.** The second `saveNote()` hits `!modified` and calls a no-op `closeNoteEditor()` (`NEF:1801-1803`). `updateNote` runs once, not twice. "Dialog open → menu Save" can't happen in the UI, because the dialog is modal.
  - **Unnamed loss path.** Tapping a row before `withCol` starts cancels the save, so the write never runs (`OpChangesNotifier.kt:17`).
- **Fix**: Restate the expected red for each case and use the real case 3 sequence.
- **Decision**: FIXED
  - Cases 1–4 rewritten with expected reds for both harnesses.
  - The cancellation loss path added to Current State Analysis.
  - The "join" behavior of `saveNoteFromHost()` is tested by a direct call during a held save.

### F3 — Queued LoadInPane commands resume together and read a stale fragment

- **Severity**: ⚠️ WARNING
- **Impact**: 🔎 MEDIUM — real tradeoff; pause to reason through it
- **Dimension**: Blind Spots
- **Location**: Phase 5 §3, Critical Implementation Details
- **Detail**:
  - The `MutableSharedFlow` drops nothing (`CBVM:190`), each command runs in its own task (`CB:508`), and `commit` is async (`CB:415-421`).
  - Sequence: saving A, tap B, tap A. The pane ends up on B while row A is selected.
- **Fix A ⭐ Recommended**: The newest pane command wins: cancel the older command while it is still waiting, and add case 5.
  - Strength: About 5 lines, and transaction timing is unchanged.
  - Tradeoff: Cancel only while waiting.
  - Confidence: HIGH.
  - Blind spot: LaunchActivity/HidePane arriving between pending commands.
- **Fix B**: A Mutex around commands plus `commitNow()`.
  - Strength: Strict ordering.
  - Tradeoff: Changes pane-load timing (#19737).
  - Confidence: MED.
  - Blind spot: State-saved checks.
- **Decision**: FIXED (Fix A)
  - Desired End State, Phase 5 Overview and §3 updated.
  - Critical Implementation Details now explain the async commit.
  - Case 5 added as a guard, with Progress row 5.9.

### F4 — Cloze "save anyway" isn't 1:1, and a backend error there isn't covered by a test

- **Severity**: 👁 OBSERVATION
- **Impact**: 🏃 LOW — quick decision; fix is obvious and narrowly scoped
- **Dimension**: Plan Completeness
- **Location**: Phase 2 §2, Phase 3 §4
- **Detail**:
  - The new path reruns the `saveNote()` preparation. Today the dialog calls only `saveNoteWithProgress()` (`NEF:505-510`).
  - The dialog path is a second plain `lifecycleScope.launch` with the P-01 crash, and no test covers it.
- **Fix**: Reword the §4 contract and add a cloze case to the P-01 regression test in Phase 3.
- **Decision**: FIXED
  - §4 contract reworded and the regression test added.
  - Phase 2 Overview names the path it leaves for Phase 3.
  - Progress row 3.10 added.

### F5 — awaitRunningSave() result undefined for a skipped or cancelled save

- **Severity**: 👁 OBSERVATION
- **Impact**: 🏃 LOW — quick decision; fix is obvious and narrowly scoped
- **Dimension**: Blind Spots
- **Location**: Phase 5 §2
- **Detail**: `launchCatchingTask` can skip its block (`CoroutineHelpers.kt:259-273`), and cancellation is rethrown. The Job then ends with neither success nor failure.
- **Fix**: Set the success flag only after `saveNote()` returns. A skipped or cancelled save counts as `false`.
- **Decision**: FIXED

### F6 — The P-01 expected red will include an assertion failure

- **Severity**: 👁 OBSERVATION
- **Impact**: 🏃 LOW — quick decision; fix is obvious and narrowly scoped
- **Dimension**: Plan Completeness
- **Location**: Phase 2 §1
- **Detail**: `FailOnUnhandledExceptionRule` puts the uncaught exception and the assertion failures into one `MultipleFailureException`.
- **Fix**: Expected red = `MultipleFailureException` with "unhandled exception" caused by the backend error, plus the missing-dialog assertion.
- **Decision**: FIXED
