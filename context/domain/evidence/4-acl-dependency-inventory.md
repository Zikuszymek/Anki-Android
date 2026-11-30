---
title: "Inwentarz przeciekających zależności (dowód do 03-anti-corruption-layer.md)"
created: 2026-11-30
type: evidence
head: c3ffc7cc79
generated_by: "grep -rnE '^import <prefiks>' (pierwsza linia importu w pliku); skrypt w opisie sekcji"
path_alias: "app/ = AnkiDroid/src/main/java/com/ichi2/anki/ · lib/ = libanki/src/main/java/com/ichi2/anki/libanki/ · ac/ = anki-common/src/main/kotlin/com/ichi2/anki/ · browse/ = feature/browse/src/main/java/com/ichi2/anki/ · widgets/ = widgets/src/main/java/com/ichi2/ · common/ = common/src/main/java/com/ichi2/anki/common/"
---

# Inwentarz: kto dziś „zna” zależność zewnętrzną

Każdy wiersz to `plik:linia` pierwszego importu z danego pakietu, tylko kod produkcyjny (`src/main`).
Pliki testowe są policzone, a pełna lista jest tylko dla wybranego przecieku #1.
Pliki, które znają typ bez importu (wnioskowanie typu), są dopisane ręcznie w raporcie, sekcja 3.

Zapytanie dla prefiksu `P`:

```bash
grep -rnE "^import P" --include='*.kt' --include='*.java' AnkiDroid anki-common libanki common compat feature widgets api note-editor vbpd | grep -v /build/ | grep /src/main/
```

## K1. Backend Anki — protobuf `anki.*` (całość)

Prefiks: `anki\.` · pliki main: 105 · pliki testowe: 89

```text
ac/CollectionManager.kt:9
ac/CoroutineHelpers.kt:24
ac/common/utils/ConfigProperty.kt:5
ac/common/utils/ext/Config.kt:5
ac/dialogs/DeckSelectionDialog.kt:25
ac/model/FullDeckName.kt:5
ac/observability/ChangeManager.kt:21
ac/observability/OpChangesPublisher.kt:5
ac/sync/SyncAuth.kt:5
ac/ui/internationalization/ComposableTranslations.kt:11
ac/ui/internationalization/SentenceCase.kt:9
app/AbstractFlashcardViewer.kt:70
app/AnkiDroidApp.kt:25
app/AnkiDroidJsAPI.kt:8
app/BackendExporting.kt:5
app/BackendImporting.kt:8
app/CardBrowser.kt:32
app/CardTemplateEditor.kt:54
app/DatabaseCheck.kt:6
app/DayRolloverHandler.kt:33
app/DeckPicker.kt:78
app/Flag.kt:9
app/NoteEditorFragment.kt:73
app/NoteFieldsCheckResult.kt:6
app/Reviewer.kt:69
app/StudyOptionsActivity.kt:22
app/StudyOptionsFragment.kt:43
app/StudyOptionsViewModel.kt:7
app/Sync.kt:9
app/Undo.kt:8
app/browser/BrowserEvent.kt:5
app/browser/BrowserMultiColumnAdapter.kt:24
app/browser/CardBrowserFragment.kt:59
app/browser/CardBrowserViewModel.kt:11
app/browser/ColumnWithSample.kt:6
app/browser/search/AdvancedSearchFieldsTab.kt:5
app/browser/search/SearchRequest.kt:6
app/browser/search/SortOrderBottomSheetFragment.kt:19
app/cardviewer/ViewerRefresh.kt:5
app/deckpicker/DeckDeletion.kt:5
app/deckpicker/DeckPickerViewModel.kt:11
app/dialogs/ChangeNoteTypeViewModel.kt:11
app/dialogs/EmptyCardsDialogFragment.kt:30
app/dialogs/EmptyCardsViewModel.kt:7
app/dialogs/GradeNowDialog.kt:12
app/dialogs/customstudy/CustomStudyDialog.kt:31
app/dialogs/customstudy/CustomStudyViewModel.kt:8
app/dialogs/customstudy/IncludedExcludedTagsAdapter.kt:13
app/export/ExportDialogFragment.kt:20
app/filtered/FilteredDeckOptionsState.kt:6
app/filtered/FilteredDeckOptionsViewModel.kt:8
app/mediacheck/MediaCheckViewModel.kt:8
app/model/SortType.kt:6
app/notetype/AddNewNotesType.kt:13
app/notetype/ManageNoteTypesState.kt:8
app/notetype/ManageNoteTypesViewModel.kt:9
app/notetype/NotetypeUiModel.kt:5
app/pages/CongratsPage.kt:17
app/pages/DeckOptions.kt:15
app/pages/PostRequestHandler.kt:10
app/preferences/ReviewingSettingsFragment.kt:7
app/previewer/PreviewerViewModel.kt:6
app/provider/CardContentProvider.kt:20
app/reviewer/EaseButton.kt:12
app/reviewer/PreviousAnswerIndicator.kt:6
app/study/DeckStudyState.kt:5
app/tags/ManageTagsUndoHistory.kt:5
app/tags/ManageTagsViewModel.kt:9
app/tags/TagName.kt:6
app/tags/TagTreeOperations.kt:5
app/ui/preferences/screens/BackupLimitsPresenter.kt:14
app/ui/windows/reviewer/AnswerArea.kt:37
app/ui/windows/reviewer/AnswerFeedbackView.kt:10
app/ui/windows/reviewer/ReviewerViewModel.kt:7
app/utils/CollectionPreferences.kt:6
app/utils/ext/Collection.kt:6
app/utils/ext/Config.kt:5
app/utils/ext/Scheduler.kt:5
app/worker/SyncAuthWorkData.kt:7
app/worker/SyncMediaWorker.kt:24
app/worker/SyncWorker.kt:20
browse/browser/BrowserColumnKey.kt:6
browse/browser/CardBrowserColumn.kt:6
browse/browser/search/CardState.kt:5
browse/browser/search/SearchString.kt:6
lib/BackendImportExport.kt:6
lib/BackendUndo.kt:8
lib/Collection.kt:32
lib/Config.kt:5
lib/DBCursor.kt:5
lib/Deck.kt:7
lib/Decks.kt:28
lib/LaTeX.kt:8
lib/Media.kt:8
lib/Note.kt:9
lib/NotetypeJson.kt:8
lib/Notetypes.kt:14
lib/SortOrder.kt:5
lib/Sync.kt:6
lib/Tags.kt:10
lib/backend/model/NoteUtil.kt:5
lib/sched/DeckNode.kt:6
lib/sched/DummyScheduler.kt:8
lib/sched/Scheduler.kt:9
widgets/widget/DayRolloverAlarm.kt:13
```

## K2. Backend Anki — `net.ankiweb.rsdroid` (całość)

Prefiks: `net\.ankiweb\.rsdroid` · pliki main: 57 · pliki testowe: 62

```text
AnkiDroid/src/main/java/com/ichi2/utils/LanguageUtil.kt:18
ac/CollectionLease.kt:8
ac/CollectionLeaseManager.kt:13
ac/CollectionManager.kt:45
ac/CoroutineHelpers.kt:72
ac/LaunchCatching.kt:13
ac/backend/BackendDatabase.kt:9
ac/backend/BackendLocales.kt:7
ac/common/destinations/CardInfoDestination.kt:6
ac/dialogs/CreateDeckDialog.kt:30
ac/exception/CollectionLockedException.kt:5
ac/sync/SyncAuth.kt:8
app/BackendBackups.kt:14
app/BackendExporting.kt:13
app/CardTemplateEditor.kt:125
app/DeckPicker.kt:241
app/InitialActivity.kt:45
app/NoteEditorFragment.kt:199
app/Sync.kt:40
app/account/LoginViewModel.kt:27
app/android/input/Shortcut.kt:11
app/backend/BackendDBUtils.kt:11
app/browser/BrowserMultiColumnAdapter.kt:38
app/browser/CardBrowserFragment.kt:173
app/browser/CardBrowserViewModel.kt:95
app/deckpicker/DeckPickerViewModel.kt:66
app/dialogs/customstudy/CustomStudyDialog.kt:88
app/notetype/ManageNoteTypesViewModel.kt:41
app/preferences/AboutFragment.kt:40
app/progress/BackendProgressExt.kt:9
app/provider/CardContentProvider.kt:54
app/scheduling/Fsrs.kt:5
app/servicelayer/DebugInfoService.kt:17
app/servicelayer/NoteService.kt:27
app/servicelayer/ThrowableFilterService.kt:12
app/services/NotificationService.kt:44
app/utils/ext/Translations.kt:5
app/widgets/DeckAdapter.kt:28
app/worker/SyncMediaWorker.kt:44
browse/browser/search/SearchString.kt:13
lib/BackendImportExport.kt:8
lib/BackendUndo.kt:7
lib/Card.kt:14
lib/CardTemplate.kt:9
lib/Collection.kt:80
lib/Config.kt:10
lib/DB.kt:11
lib/DBCursor.kt:9
lib/Deck.kt:15
lib/Decks.kt:47
lib/Field.kt:11
lib/LibAnki.kt:5
lib/Media.kt:15
lib/Notetypes.kt:38
lib/Storage.kt:9
lib/TemplateManager.kt:29
lib/sched/Scheduler.kt:47
```

## K1.1 Kanał: ocena odpowiedzi `anki.scheduler.CardAnswer` (wybrany #1)

Prefiks: `anki\.scheduler\.[cC]ardAnswer` · pliki main: 13 · pliki testowe: 21

```text
app/AbstractFlashcardViewer.kt:71
app/AnkiDroidJsAPI.kt:8
app/Reviewer.kt:70
app/dialogs/GradeNowDialog.kt:12
app/provider/CardContentProvider.kt:20
app/reviewer/EaseButton.kt:12
app/reviewer/PreviousAnswerIndicator.kt:6
app/ui/windows/reviewer/AnswerArea.kt:37
app/ui/windows/reviewer/AnswerFeedbackView.kt:10
app/ui/windows/reviewer/ReviewerViewModel.kt:9
app/utils/ext/Scheduler.kt:5
lib/sched/DummyScheduler.kt:8
lib/sched/Scheduler.kt:19
```

### K1.1 — pliki testowe

```text
AnkiDroid/androidTest/…/pages/CardInfoTest.kt:6
AnkiDroid/test/…/AbstractFlashcardViewerTest.kt:15
AnkiDroid/test/…/DeckPickerTest.kt:46
AnkiDroid/test/…/ReviewCompletionTest.kt:8
AnkiDroid/test/…/ReviewerKeyboardInputTest.kt:19
AnkiDroid/test/…/ReviewerNoParamTest.kt:12
AnkiDroid/test/…/ReviewerTest.kt:22
AnkiDroid/test/…/StudyOptionsViewModelTest.kt:6
AnkiDroid/test/…/dialogs/CustomStudyDialogTest.kt:33
AnkiDroid/test/…/dialogs/ForgottenCardsEligibilityTest.kt:8
AnkiDroid/test/…/pages/CongratsPageScreenshotTest.kt:6
AnkiDroid/test/…/services/NotificationServiceTest.kt:17
AnkiDroid/test/…/study/DeckStudyStateTest.kt:5
AnkiDroid/test/…/ui/windows/reviewer/AnswerAreaTest.kt:15
AnkiDroid/test/…/ui/windows/reviewer/AnswerFeedbackViewTest.kt:8
AnkiDroid/test/…/ui/windows/reviewer/ReviewerFragmentTest.kt:16
AnkiDroid/test/…/ui/windows/reviewer/ReviewerViewModelTest.kt:9
libanki/test/…/AbstractSchedTest.kt:5
libanki/test/…/CardTest.kt:6
libanki/test/…/FinderTest.kt:5
libanki/test/…/SchedulerTest.kt:5
```

## K1.2 Kanał: wyszukiwanie `anki.search.SearchNode`

Prefiks: `anki\.search\.([sS]earchNode|SearchNodeKt)` · pliki main: 11 · pliki testowe: 5

```text
ac/model/FullDeckName.kt:5
app/BackendImporting.kt:10
app/Flag.kt:9
app/browser/search/AdvancedSearchFieldsTab.kt:5
app/browser/search/SearchRequest.kt:6
app/dialogs/customstudy/CustomStudyDialog.kt:36
app/filtered/FilteredDeckOptionsViewModel.kt:14
app/utils/ext/Collection.kt:7
browse/browser/search/CardState.kt:5
browse/browser/search/SearchString.kt:6
lib/Collection.kt:53
```

## K1.3 Kanał: powiadomienia o zmianach `anki.collection.OpChanges`

Prefiks: `anki\.collection\.(OpChanges|opChanges)` · pliki main: 39 · pliki testowe: 15

```text
ac/dialogs/DeckSelectionDialog.kt:25
ac/observability/ChangeManager.kt:21
ac/observability/OpChangesPublisher.kt:5
app/AbstractFlashcardViewer.kt:70
app/AnkiDroidApp.kt:25
app/BackendImporting.kt:8
app/CardBrowser.kt:32
app/DayRolloverHandler.kt:33
app/DeckPicker.kt:78
app/StudyOptionsActivity.kt:22
app/StudyOptionsFragment.kt:43
app/StudyOptionsViewModel.kt:7
app/Undo.kt:8
app/browser/BrowserEvent.kt:5
app/browser/CardBrowserFragment.kt:59
app/browser/CardBrowserViewModel.kt:11
app/cardviewer/ViewerRefresh.kt:5
app/deckpicker/DeckDeletion.kt:5
app/deckpicker/DeckPickerViewModel.kt:12
app/dialogs/ChangeNoteTypeViewModel.kt:11
app/dialogs/customstudy/CustomStudyDialog.kt:31
app/filtered/FilteredDeckOptionsViewModel.kt:8
app/notetype/ManageNoteTypesViewModel.kt:9
app/pages/CongratsPage.kt:17
app/pages/DeckOptions.kt:16
app/pages/PostRequestHandler.kt:10
app/previewer/PreviewerViewModel.kt:6
app/tags/ManageTagsUndoHistory.kt:5
app/tags/ManageTagsViewModel.kt:9
app/tags/TagName.kt:6
app/tags/TagTreeOperations.kt:5
app/ui/windows/reviewer/ReviewerViewModel.kt:7
app/utils/ext/Collection.kt:6
lib/Collection.kt:33
lib/Decks.kt:28
lib/Notetypes.kt:14
lib/Tags.kt:10
lib/sched/Scheduler.kt:9
widgets/widget/DayRolloverAlarm.kt:13
```

## K1.4 Kanał: błędy backendu `net.ankiweb.rsdroid.BackendException` / `exceptions`

Prefiks: `net\.ankiweb\.rsdroid\.(BackendException|exceptions)` · pliki main: 26 · pliki testowe: 36

```text
ac/CollectionManager.kt:46
ac/CoroutineHelpers.kt:73
ac/LaunchCatching.kt:13
ac/backend/BackendLocales.kt:8
ac/dialogs/CreateDeckDialog.kt:30
ac/exception/CollectionLockedException.kt:5
app/BackendBackups.kt:14
app/BackendExporting.kt:13
app/CardTemplateEditor.kt:126
app/InitialActivity.kt:45
app/Sync.kt:41
app/account/LoginViewModel.kt:27
app/browser/BrowserMultiColumnAdapter.kt:38
app/browser/CardBrowserViewModel.kt:95
app/deckpicker/DeckPickerViewModel.kt:66
app/dialogs/customstudy/CustomStudyDialog.kt:88
app/notetype/ManageNoteTypesViewModel.kt:41
app/provider/CardContentProvider.kt:54
app/servicelayer/ThrowableFilterService.kt:12
app/services/NotificationService.kt:44
browse/browser/search/SearchString.kt:13
lib/Collection.kt:81
lib/Config.kt:11
lib/Decks.kt:48
lib/Notetypes.kt:39
lib/TemplateManager.kt:29
```

## K1.5 Kanał: klucze konfiguracji `anki.config.ConfigKey`

Prefiks: `anki\.config\.ConfigKey` · pliki main: 7 · pliki testowe: 3

```text
ac/common/utils/ConfigProperty.kt:5
ac/common/utils/ext/Config.kt:5
app/utils/ext/Config.kt:5
lib/Collection.kt:36
lib/Config.kt:5
lib/LaTeX.kt:9
lib/sched/Scheduler.kt:11
```

## K3. `org.json`

Prefiks: `org\.json` · pliki main: 28 · pliki testowe: 28

```text
ac/backend/BackendLocales.kt:9
ac/common/utils/ext/Config.kt:20
app/AnkiDroidJsAPI.kt:49
app/CardTemplateEditor.kt:127
app/Flag.kt:24
app/NoteEditorFragment.kt:200
app/NoteTypeFieldEditor.kt:72
app/multiprofile/ProfileManager.kt:24
app/pages/viewmodel/ImageOcclusionViewModel.kt:21
app/preferences/DeveloperOptionsFragment.kt:34
app/provider/CardContentProvider.kt:57
app/servicelayer/NoteService.kt:28
app/utils/ext/JsonReader.kt:8
app/utils/ext/JsonWriter.kt:6
common/json/JSONContainer.kt:9
common/utils/ext/JSONArray.kt:45
common/utils/ext/JSONObject.kt:47
lib/CardTemplate.kt:10
lib/CardTemplates.kt:7
lib/Config.kt:12
lib/Deck.kt:17
lib/DeckConfig.kt:15
lib/Field.kt:12
lib/Fields.kt:6
lib/NotetypeJson.kt:21
lib/Notetypes.kt:42
lib/backend/BackendUtils.kt:10
lib/utils/PythonExtensions.kt:10
```

## K4. ACRA `org.acra`

Prefiks: `org\.acra` · pliki main: 6 · pliki testowe: 5

```text
app/AcraCrashReporter.kt:28
app/analytics/AcraAnalyticsInteraction.kt:10
app/analytics/AnkiDroidCrashReportDialog.kt:19
app/exception/SanitizedReportCollector.kt:6
app/multimediacard/impl/MultimediaEditableNote.kt:20
app/servicelayer/DebugInfoService.kt:15
```

## K5. WorkManager `androidx.work`

Prefiks: `androidx\.work` · pliki main: 10 · pliki testowe: 14

```text
app/DeckPicker.kt:75
app/IntentHandler.kt:15
app/Sync.kt:8
app/multiprofile/AppRestart.kt:10
app/sync/MeteredSyncPolicy.kt:5
app/utils/ext/CoroutineWorker.kt:5
app/worker/SyncAuthWorkData.kt:5
app/worker/SyncMediaWorker.kt:14
app/worker/SyncWorker.kt:11
app/worker/WithLockUnlessSwitching.kt:6
```

## K6. Media3 `androidx.media3`

Prefiks: `androidx\.media3` · pliki main: 5 · pliki testowe: 4

```text
app/cardviewer/SoundTagPlayer.kt:13
app/multimedia/AudioVideoFragment.kt:17
app/noteeditor/AudioRecordingViewModel.kt:8
app/recorder/VoicePlayer.kt:9
app/ui/windows/reviewer/audiorecord/CheckPronunciationViewModel.kt:7
```

## K7. Seismic `com.squareup.seismic`

Prefiks: `com\.squareup\.seismic` · pliki main: 4 · pliki testowe: 0

```text
AnkiDroid/src/main/java/com/ichi2/ui/GesturePicker.kt:21
app/AbstractFlashcardViewer.kt:169
app/android/AnkiShakeDetector.kt:9
app/ui/windows/reviewer/ReviewerFragment.kt:86
```

## Pozostałe (jeden adapter albo jedna warstwa; bez przecieku między warstwami)

```text
# okhttp3
app/preferences/CustomSyncServerSettingsFragment.kt:16
app/web/HttpFetcher.kt:11
# org\.jsoup
app/TtsParser.kt:7
app/multimediacard/fields/ImageField.kt:14
# org\.apache\.commons
app/analytics/AnrTrace.kt:5
app/jsaddons/TgzPackageExtract.kt:41
app/multimedia/ExternalImageEditor.kt:23
common/utils/UniqueArrayList.kt:12
# com\.google\.protobuf
ac/backend/BackendLocales.kt:5
lib/Collection.kt:66
lib/Config.kt:6
lib/Media.kt:9
lib/Notetypes.kt:24
lib/backend/BackendUtils.kt:7
# org\.slf4j
app/logging/TimberServiceProvider.kt:7
browse/browser/IdSnapshotFile.kt:6
common/utils/TestUtils.kt:5
lib/Collection.kt:89
lib/DB.kt:12
lib/DeckConfig.kt:16
lib/Media.kt:16
lib/Notetypes.kt:44
lib/Utils.kt:10
lib/exception/ConfirmModSchemaException.kt:6
lib/sched/Scheduler.kt:48
# com\.bytehamster
app/preferences/ControlsSettingsFragment.kt:13
app/preferences/HeaderFragment.kt:11
app/preferences/Preferences.kt:28
# com\.drakeet
app/AbstractFlashcardViewer.kt:72
app/workarounds/FullDraggableContainerFix.kt:9
# com\.github\.zafarkhaja
app/AnkiDroidJsAPI.kt:9
# com\.jakewharton\.processphoenix
app/multiprofile/AppRestart.kt:21
# com\.canhub
AnkiDroid/src/main/java/com/ichi2/imagecropper/ImageCropper.kt:25
# com\.skydoves
app/ui/windows/reviewer/whiteboard/ColorPickerDialog.kt:20
# kotlinx\.serialization
app/AnkiDroidJsAPI.kt:46
app/Flag.kt:17
app/browser/SearchHistory.kt:12
app/jsaddons/AddonData.kt:12
app/previewer/CardViewerViewModel.kt:24
app/reviewreminders/ReviewReminder.kt:17
app/reviewreminders/ReviewReminderGroup.kt:6
app/reviewreminders/ReviewReminderSchema.kt:10
app/reviewreminders/ReviewRemindersDatabase.kt:19
browse/browser/search/CardState.kt:8
lib/Config.kt:8
```

## Wykluczone

- `timber.log` — 316 plików main w 8 modułach. Timber to fasada logowania, nie typ domenowy; nie oceniam go jako przecieku domeny.
