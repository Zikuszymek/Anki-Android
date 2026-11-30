# Evidence: rules guarded in the code — grupa `engine`

**Zakres przeszukany:** `lib/` (cały libanki), `anki-common/src/main/`, `common/src/main/`, `api/src/main/`, `app/provider/`, `app/AnkiDroidJsAPI.kt` + `app/AnkiDroidJsAPIConstants.kt` + `app/security/AppPermissions.kt`, `app/IntentHandler.kt`, `app/servicelayer/`, `app/backend/`, `app/worker/`, `app/services/`, `app/receiver/`, `app/reviewreminders/`, `app/multiprofile/`, `app/sync/` + `app/Sync.kt`, `app/scheduling/`, `app/account/`, `app/BackupManager.kt`, `app/BackendBackups.kt`, `app/BackendImporting.kt`, `widgets/src/main/`, manifesty `AnkiDroid/src/main/AndroidManifest.xml` i `widgets/src/main/AndroidManifest.xml`; testy w `*/src/test/` i `AnkiDroid/src/androidTest/` jako dowód asercji. Pojedyncze odczyty poza grupą (tylko do rozstrzygnięcia reguły): `app/DeckPicker.kt`, `app/deckpicker/DeckPickerViewModel.kt`, `app/AnkiDroidApp.kt`, `app/Reviewer.kt`, `app/AbstractFlashcardViewer.kt`, `app/preferences/SyncSettingsFragment.kt`, `app/preferences/profiles/SwitchProfilesViewModel.kt`, `app/ui/preferences/screens/BackupLimitsPresenter.kt`, `app/noteeditor/NoteEditorMultimediaController.kt`, `app/MediaRegistration.kt`, `app/InitialActivity.kt`.

**Warstwy:** brak schematu/migracji w repo — magazyn danych (SQLite kolekcji) jest własnością backendu Rust (`net.ankiweb.rsdroid`, poza repo). „Hard (data)" można tylko wywnioskować z typowanych wyjątków backendu, które Kotlin łapie/dokumentuje → oznaczone **backend, poza repo**. Pozostałe warstwy: bramka dostępu do kolekcji (`CollectionManager`), libanki (fasada), punkty wejścia (ContentProvider, JS API, Intenty, receivery, WorkManager), SharedPreferences (przypomnienia, profile, logowanie).

**Wzorce:** `require(`, `check(`, `throw `, `catch (… Backend…Exception)`, `db.execute`/`executeScript`/literały `update|insert|delete`, `getColUnsafe`, `withCol`/`withColExclusive`/`tryWithCol`, `undoableOp`, `modSchema`/`ConfirmModSchemaException`, `checkCallingPermission`, `requirePermission`, `MeteredSyncPolicy`, `isLoggedIn`/`hkey`, `setWindow`/`setRepeating`, `enqueueUniqueWork`, `intent-filter`.

**Nie objęte (druga grupa / brak czasu):** ekrany UI (edytor notatek, przeglądarka, reviewer, deck picker, edytory typów notatek i szablonów, `ChangeNoteType*`, dialogi talii filtrowanych) — cytowane tylko tam, gdzie są jedynym pisarzem reguły. `app/MetaDB.kt` (osobna baza aplikacji, nie kolekcja) — tylko odnotowany.

Etykiety: **evidence** = odczytane w tej sesji pod podanym `path:line`; **inference** = mój wniosek z kodu; **unknown** = nie dało się ustalić w zakresie.

---

## Guarded rules

### A. Dostęp do kolekcji i serializacja operacji

| reguła (inferencja) | strzeżona w (warstwa: path:line) | ścieżki objęte | ścisłość | obsługa błędu | etykieta |
|---|---|---|---|---|---|
| Operacje na kolekcji wykonują się szeregowo w jednej kolejce, żeby kolekcja nie została zamknięta/zmieniona w trakcie. | app-logic: `anki-common/.../CollectionManager.kt:85` (`Dispatchers.IO.limitedParallelism(1)`), `:129-144` (`withQueue`), `:160-182` (`withCol`) | wszystko przez `withCol`, `undoableOp` (`anki-common/.../observability/OpChangesNotifier.kt:24-40`), `withColExclusive`, `tryWithCol` | **soft** — kod sam mówi: „This guarantee does not hold if legacy code calls [getColUnsafe]" (`CollectionManager.kt:153`). `getColUnsafe()` (`:477-483`) wchodzi do kolejki tylko po referencję i zwraca ją poza kolejkę. | — | evidence |
| Obejście: 103 wywołania `getColUnsafe` w 16 plikach produkcyjnych; m.in. **wszystkie** zapisy ContentProvidera (`app/provider/CardContentProvider.kt:267-274`), JS API (`app/AnkiDroidJsAPI.kt:66-67`, `:450-453`), `IntentHandler.kt:208`, `services/BootService.kt:118`, `worker/SyncMediaWorker.kt` (`getColUnsafe().backend`). | — | — | — | — | evidence (liczba z `rg -c`) |
| Długie operacje (sync, pełny download/upload) publikują „lease"; krótkie zapytania (`tryWithCol`) są w tym czasie pomijane. | `CollectionManager.kt:208-221`, `:237-243`; użycie: `app/Sync.kt:192-197`, `:272-296`, `:320-335` | tylko synchronizacja na pierwszym planie | soft — synchronizacja w tle `SyncWorker` używa zwykłego `withCol` (`worker/SyncWorker.kt:143`), więc nie publikuje lease (inference) | `tryWithCol` zwraca `null` | evidence + inference |
| Zablokowana baza (np. drugi proces) daje nazwany błąd. | `CollectionManager.kt:421-425` → `CollectionLockedException`; konsument `app/InitialActivity.kt:94-96` | każde otwarcie (`ensureOpenInner`) | backend, poza repo (`BackendDbLockedException`) | named error | evidence |

### B. Wybór lokalizacji magazynu przed otwarciem kolekcji

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Kolekcji nie wolno otworzyć, dopóki użytkownik nie wybrał lokalizacji (brak „cichego domyślnego"). | domain: `anki-common/.../common/storage/StorageDecision.kt:5-17`; `common/storage/CollectionHelper.kt:153-160`; app-logic: `CollectionManager.kt:391-409` (`throw CollectionHelper.systemStorageFailure ?: StorageNotConfiguredException()`); entry: `anki-common/.../startup/StartupGuards.kt:33-58`; `IntentHandler.kt:156-171`; provider: `CardContentProvider.kt:267-274` (przepakowuje na `IllegalStateException`) | wszystkie otwarcia idą przez `ensureOpenInner` (`withColInternal` `:175-182`, `withColExclusive` `:215-216`, `getColUnsafe` `:479-481`) | **hard (app)** | named error (`StorageNotConfiguredException`/`SystemStorageException`) | evidence; testy: `AnkiDroid/src/test/.../StorageDecisionGateTest.kt:58` („opening the collection throws when storage is undecided"), `provider/CardContentProviderStartupTest.kt:66` |
| Katalog AnkiDroid musi dać się utworzyć i zapisać. | `CollectionHelper.kt:59-73` (`StorageAccessException`) | otwarcie kolekcji, przygotowanie profilu (`multiprofile/ProfileManager.kt:196-201`) | hard (app) | named error | evidence |

### C. Zmiana schematu wymaga zgody na jednokierunkową (pełną) synchronizację

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Zmiana schematu, gdy schemat nie był jeszcze zmieniony od ostatniej synchronizacji, wymaga zgody użytkownika (następny sync będzie pełny). | lib: `Collection.kt:388-400` (`modSchema(check)` → `throw ConfirmModSchemaException()`), `:405` (`schemaChanged(): Boolean = scm > lastSync`); app: `sync/SchemaChanges.kt:29-47`, `:54-74`, `:82-99`; `Scheduler.kt:222-226` (`upgradeToV2` → `modSchema(check = true)`); asercja: `Notetypes.kt:427`, `:437` (`check(col.schemaChanged()) { "Mod was assumed to be already changed, but is not" }`) | UI edytorów (`NoteTypeFieldEditor`, `CardTemplateEditor` — grupa UI), upgrade schedulera, ustawienia | **soft** | named error `ConfirmModSchemaException` → dialog | evidence |
| Obejście w ContentProviderze: dodanie pola/szablonu do istniejącego typu notatki nie przechodzi przez `modSchema`. `addFieldLegacy`/`addTemplate` wołają tylko `save()` (`Notetypes.kt:381-390`, `:495-503`, `:71-78`), a `save` → `update(..., skipChecks = preserveUsnAndMtime)` (`Notetypes.kt:233-246`, `skipChecks=true`). Provider łapie `ConfirmModSchemaException` (`CardContentProvider.kt:1087-1088`, `:1110-1111`: „Unable to add template without user requesting/accepting full-sync"), ale na tej ścieżce Kotlin go nie rzuca → catch martwy. | provider `CardContentProvider.kt:1064-1116` | — | czy backend sam oznacza `scm` przy dodaniu pola: **backend, poza repo** | — | evidence (kod) + inference (martwy catch); test `androidTest/.../ContentProviderTest.kt:1267-1299` (`testInsertField`) dodaje pole bez zgody i przechodzi |
| Provider odmawia zmiany nazw pól (bo wymagałoby pełnej synchronizacji). | `CardContentProvider.kt:644-647` („Field names cannot be changed via provider") | provider `update` NOTE_TYPES_ID | hard (app) na tej ścieżce | named error (`IllegalArgumentException`) | evidence |
| Wymuszenie pełnej synchronizacji na żądanie. | `preferences/SyncSettingsFragment.kt:51-63` → `withCol { modSchema(check = false) }` po dialogu | ustawienia | client-only (świadoma zgoda w UI) | — | evidence |

### D. ContentProvider (API dla aplikacji zewnętrznych)

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Każde wywołanie providera wymaga uprawnienia `READ_WRITE_DATABASE` (nadawanego przez użytkownika). | manifest: `AndroidManifest.xml:45-49` (`protectionLevel="dangerous"`), provider eksportowany bez `android:permission` `:553-561`; kod: `CardContentProvider.kt:283-285` (query), `:547-549` (update), `:820-822` (delete), `:860-862` (bulkInsert), `:950-952` (insert); `hasReadWritePermission` `:1488-1493` (w DEBUG dopuszcza wywołanie przez siebie) | wszystkie 5 metod providera | **hard (app)** | named error `SecurityException` (`:1470-1477`) | evidence. `shouldEnforceQueryOrInsertSecurity()`/`shouldEnforceUpdateSecurity()` zawsze `true` (`:252`, `:258`); `knownRogueClient()` (`:1497`) nieużywane poza KDoc — martwy kod (inference) |
| Lista operacji odrzucanych: bulk update notatek/typów/szablonów/talii, wstawianie z konkretnym ID, wstawianie kart bezpośrednio, insert na `schedule`/`selected_deck`, delete poza `notes/#` i `models/*/empty_cards`; aktualizacja karty tylko `DECK_ID` i `FLAGS`; `mid`/`ord` szablonu tylko do odczytu. | `CardContentProvider.kt:557`, `:600`, `:632`, `:637`, `:692`, `:702-704`, `:792-793`, `:826-838`, `:988-991`, `:1063`, `:1094`, `:1117`, `:1141-1142` | provider | hard (app) | named error (`IllegalArgumentException`/`UnsupportedOperationException`) | evidence; test `ContentProviderTest.kt:1746` (`testUnsupportedOperations`) |
| Liczba pól musi zgadzać się z typem notatki. | `CardContentProvider.kt:574` (update), `:970-973` (insert), `:922-925` (bulkInsert) | provider | hard (app) na providerze; dodatkowo **backend, poza repo**: `Collection.kt:713-715` („the number of fields does not match the note type" → `BackendInvalidInputException`) | named error | evidence |
| Flaga karty w zakresie `Flag.MIN_CODE..MAX_CODE`; w libanki 0..7. | `CardContentProvider.kt:619-623`; `lib/Card.kt:384` (`require(flag in 0..7)`) | provider, wszystkie `setUserFlag` przez `setFlagInInt` | hard (app) | named error | evidence |
| Nowa talia przez provider: nazwa unikalna i niepusta. | `CardContentProvider.kt:1121-1127`; `lib/Decks.kt:741` (`isValidDeckName` = `trim().isNotEmpty()`) | provider `insert DECKS` | soft (inne ścieżki tworzenia talii: `anki-common/.../dialogs/CreateDeckDialog.kt:213` przez `decks.id` — tworzy lub zwraca istniejącą) | named error | evidence |
| Wybór talii przez provider tylko dla istniejącej talii. | `CardContentProvider.kt:1395-1409` (`selectDeckWithCheck`) | provider | soft — `IntentHandler.kt:197-208` robi `decks.select(deckId)` z `getLongExtra(EXTRA_DECK_ID, 0)` bez sprawdzenia | logs and continues (zwraca 0 aktualizacji) | evidence |
| Provider nie sprawdza duplikatów notatek; to obowiązek klienta. | `api/.../AddContentApi.kt:42`, `:95` („No duplicate checking is performed") | provider `insert`/`bulkInsert` | brak strażnika (client-only w bibliotece API: `findDuplicateNotes` `:197-219`) | — | evidence |

### E. Talia filtrowana nie może być celem kart ani domyślną talią

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Kart nie przenosi się do talii filtrowanej, a talia filtrowana nie może być domyślną talią typu notatki ani celem `bulkInsert`. | provider: `CardContentProvider.kt:610` („Cards cannot be moved to a filtered deck"), `:664-667`, `:1007-1009`, `:903-905` | provider | soft (inne ścieżki — UI — poza grupą) | named error | evidence |
| Nie można utworzyć talii pod talią filtrowaną. | **backend, poza repo**: `BackendDeckIsFilteredException` dokumentowane w `lib/Decks.kt:74-76`; łapane w `CardContentProvider.kt:1128-1132` (`filteredSubdeck`) i `CreateDeckDialog.kt:216` (`filteredAncestor`) | wszystkie `decks.id`/`decks.save` | hard (data) — backend | named error | evidence (obsługa), reguła backendu nieczytelna |
| Generowanie kart wymaga talii zapasowej; błąd, gdy Default brakuje lub jest filtrowana. | **backend, poza repo**: `lib/Collection.kt:713-715` (KDoc `addNote`) | `addNote` | hard (data) | named error `BackendInvalidInputException` | evidence (KDoc) |
| Luka: `Decks.isFiltered` zwraca `false` dla nieistniejącej talii (`lib/Decks.kt:675`), więc przeniesienie karty providerem do nieistniejącego `did` nie jest blokowane w Kotlinie (`CardContentProvider.kt:608-614`). | — | — | unknown (czy backend odrzuci) | — | inference |

### F. JS API dla szablonów kart

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Wywołania JS API działają tylko przy zgodnej wersji kontraktu i tylko w klasycznym `Reviewer`. | `AnkiDroidJsAPIConstants.kt:23-24` (`CURRENT_JS_API_VERSION = "0.0.3"`, `MINIMUM_JS_API_VERSION = "0.0.3"` → efektywnie tylko dokładna wersja); `AnkiDroidJsAPI.kt:151-191` (`requireApiVersion`), `:211-213` (`!apiContract.isValid or returnDefaultValues` → `-1`); `Reviewer.kt:1970-1975` (`returnDefaultValues = false`), `AbstractFlashcardViewer.kt:2770-2775` (`true`) | wszystkie metody JS API | hard (app) | wartość domyślna `-1` + snackbar | evidence. Nowy ekran nauki: w `AnkiDroid/src/main/java` nie znaleziono innego routingu `jsApiMethodName` (zakres: `rg jsApiMethodName`) |
| Operacje „sięgające poza bieżącą kartę" wymagają opt-in użytkownika (domyślnie wyłączone): `searchCardWithCallback` (`QUERY_COLLECTION`) i `addTagToNote` dla innej notatki niż bieżąca (`MODIFY_TAGS`). | `security/AppPermissions.kt:20-26`, `:80-89` (pref `pref_allow_dangerous_js_api`, default `false`); `AnkiDroidJsAPI.kt:446-448`, `:575` | JS API | hard (app) na JS API | named error `DangerousJsPermissionDeniedException` → `false` (`AnkiDroidJsAPI.kt:546-548`) | evidence; testy `AnkiDroidJsAPITest.kt:407`, `:427`, `:451` |
| Uruchamianie zewnętrznych aplikacji z karty (nie-http) wymaga opt-in. | `AppPermissions.kt:47-66` | linki w kartach | hard (app) | snackbar (limit 2/proces), `null` | evidence |
| Mutacje bieżącej karty dostępne bez dodatkowej zgody (tylko wersja): flaga, mark, bury/suspend karty i notatki, `setCardDue` (dni 0..9999), `resetProgress`, `answerEase1..4`, `setNoteTags` (bez spacji w tagach). | `AnkiDroidJsAPI.kt:229-307`, `:283`, `:422-440`, `:457-479`, `:465-467` | JS API | hard (app) zakres dni/tagi | `false` + snackbar / `IllegalArgumentException` | evidence |

### G. Synchronizacja — warunki wstępne

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Synchronizacja wymaga zalogowania (klucz `hkey`). | `app/Sync.kt:57-72` (`syncAuth()` = null bez `hkey`), `:90` (`isLoggedIn`), `:100` (`syncAuth() ?: return`); `DeckPicker.kt:2162-2168` (dialog `DIALOG_USER_NOT_LOGGED_IN_SYNC`); `DeckPickerViewModel.kt:633`; `IntentHandler.kt:463`, `:497-501` | ręczny, auto, intent Tasker `DO_SYNC` | hard (app) | dialog / log i pominięcie | evidence |
| Bez zgody nie synchronizuj na połączeniu taryfowym (metered); ograniczenie zapisane w ograniczeniach WorkManagera. | `sync/MeteredSyncPolicy.kt:17`, `:23-31`, `:47-61`; `DeckPicker.kt:2177-2190`; `DeckPickerViewModel.kt:630`; `IntentHandler.kt:493-496`; `SyncWorker.kt:265-269`; `SyncMediaWorker.kt:209-221` | auto, intent, worker, media | **soft** — synchronizacja kolekcji na pierwszym planie sprawdza sieć tylko raz przed startem (`MeteredSyncPolicy.confirmThen`) i biegnie w procesie bez ograniczenia WorkManagera (`Sync.kt:174-198`); sam kod mówi, że „Checking only the current connection is insufficient" (`MeteredSyncPolicy.kt:20-22`) | dialog `MeteredSyncDialog` / log | evidence + inference; testy `sync/MeteredSyncPolicyTest.kt:34-78`, `worker/SyncNetworkConstraintsTest.kt:30-58` |
| Konflikt wymagający wyboru kierunku: na pierwszym planie pyta użytkownika, w tle jest pomijany; kierunek wskazany przez serwer wykonywany automatycznie. | `Sync.kt:226-238`; `SyncWorker.kt:155-162` | oba | hard (app) | dialog / pominięcie | evidence; test `SyncWorkerFullSyncTest.kt:91`, `:130` |
| Przed pełnym pobraniem (nadpisaniem lokalnej kolekcji) robiona jest wymuszona kopia zapasowa; błąd kopii przerywa pobieranie. | `Sync.kt:276-285`; `SyncWorker.kt:185-195` | oba znalezione pisarze pełnego downloadu | hard (app) | named error (wyjątek backendu propaguje) | evidence; test `SyncWorkerFullSyncTest.kt:119` („backup failure prevents full download") |
| Nieudana autoryzacja wylogowuje. | `Sync.kt:115-118` | tylko pierwszy plan | **soft** — `SyncWorker.kt:101-110` łapie `Throwable`, pokazuje powiadomienie, nie czyści `hkey` | named error / logs and continues | evidence |
| Zegar urządzenia rozjechany / kolekcja za duża → nazwany dialog. | `Sync.kt:119-134`, `:147-159` (rozpoznanie przez porównanie z przetłumaczonym komunikatem `TR.syncClockOff()` i regex na treści) | pierwszy plan | backend, poza repo (`BackendSyncException`) | named error (kruche dopasowanie tekstu — inference) | evidence |
| Tylko jedna synchronizacja kolekcji naraz; intent `DO_SYNC` ignorowany, gdy sync trwa/oczekuje; limit 2 min między próbami z intentu. | `SyncWorker.kt:285-287` (`ExistingWorkPolicy.KEEP`); `IntentHandler.kt:224-233`; `:461-462`, `:512-516` (`INTENT_SYNC_MIN_INTERVAL` = 2 min); auto-sync: `DeckPickerViewModel.kt:632` | intent, worker | hard (app) | log + powiadomienie | evidence |
| Odpowiedź `NORMAL_SYNC`/`UNRECOGNIZED` uznana za niemożliwą. | `Sync.kt:240-245`, `SyncWorker.kt:163-166` (`TODO("should never happen")`) | oba | — | generic error (`NotImplementedError`) | evidence |

### H. Kopie zapasowe i retencja

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Jedna kopia zapasowa w tle naraz (lock obejmuje też drugą fazę po zwolnieniu kolekcji). | `app/BackendBackups.kt:58-79` (`backupLock`) | `performBackupInBackground` | soft — kopie przed pełnym downloadem (`Sync.kt:278`, `SyncWorker.kt:187`) nie biorą `backupLock` (inference) | — | evidence |
| Minimalny odstęp między kopiami i retencja (dzienne/tygodniowe/miesięczne) egzekwowane przez backend; `force` omija odstęp, kolekcja niezmieniona jest pomijana. | **backend, poza repo**: `lib/Collection.kt:414-424` (KDoc „Backups are automatically expired according to the user's settings"), `:425-438` (wyjątki) | `createBackup` | hard (data) — backend | named error / `false` | evidence (KDoc) |
| Wartości limitów: odstęp ≥ 5 min, liczby kopii ≥ 0. | UI: `AnkiDroid/src/main/res/xml/preferences_backup_limits.xml:17`, `:25`, `:33`, `:41`; zapis `BackupLimitsPresenter.kt:75-87` (`backend.setPreferences`) | ekran ustawień | **client-only** (walidacja w backendzie: unknown) | — | evidence |
| Usuwać wolno tylko pliki rozpoznane jako kopie zapasowe. | `app/BackupManager.kt:191-202` | `ManageSpaceFragment.kt:132` | hard (app) | named error `IllegalArgumentException("Not backup files: …")` | evidence |
| Ostrzeżenie o braku miejsca (< 10 MB). | `BackupManager.kt:23`, `:51`; `DeckPicker.kt:1976-1978` | start DeckPicker | client-only (tylko ostrzeżenie) | dialog | evidence |

### I. Przypomnienia o powtórkach (nowy system, `Prefs.newReviewRemindersEnabled`)

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Powiadomienie wychodzi tylko, gdy przypomnienie istnieje, jest włączone, jeszcze nie dostarczone dla ostatniego terminu, talia jest dostępna, (opcjonalnie) dziś nie było powtórek w zakresie i liczba branych pod uwagę kart ≥ próg. | `services/NotificationService.kt:108-163`, `:174-253`, `:319-359`; deduplikacja `reviewreminders/ReviewRemindersDatabase.kt:402-447` + `ReviewReminder.kt:288-305` (`latestNotifDelivered`); dostępność talii `anki-common/.../DeckUtils.kt:41-45` | jedyny handler odpalający | hard (app) | logs and continues („skip: …") | evidence; testy `services/NotificationServiceTest.kt:102-496` |
| Godzina 0..23, minuta 0..59, próg ≥ 0. | `ReviewReminder.kt:54-57`, `:96-98` | konstrukcja modelu (także deserializacja) | hard (app) | named error `IllegalArgumentException` | evidence |
| Przy przełączaniu profilu wszystkie alarmy przypomnień są anulowane (i przywracane, jeśli restart się nie uda). | `multiprofile/AppRestart.kt:42-53`; `ReviewReminderAlarmManager.kt:206-233` | `safeRestartApp` | hard (app) | rethrow po przywróceniu | evidence |
| Izolacja magazynu przypomnień per profil. | `ReviewRemindersDatabase.kt:36-50` (`PROFILE_ID: Int = 0` na sztywno, komentarz „make sure this value is dynamically set"); faktyczna izolacja przez przestrzeń nazw SharedPreferences aplikacji: `AnkiDroidApp.kt:155-158` → `multiprofile/ProfileContextWrapper.kt:112-126` (`profile_<id>_`) | wszystkie odczyty/zapisy | hard (app) przez wrapper | — | evidence + inference (komentarz `PROFILE_ID` nieaktualny) |
| Uszkodzony JSON przypomnień → usunięcie klucza i pusta grupa (błąd zapisany i pokazany później). | `ReviewRemindersDatabase.kt:234-253` (`remindersSharedPrefs.edit { remove(jsonStringKey) }` `:250`) | każdy odczyt | — | **silently corrects** (kasuje dane; log + crash report + dialog przy następnym otwarciu `:450-461`) | evidence; testy `ReviewRemindersDatabaseTest.kt:296-367` |

### J. Profile

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Nazwa profilu unikalna (bez rozróżniania wielkości liter), przycięta, ≤ 50 znaków. | `multiprofile/ProfileManager.kt:101-102`, `:370`; `ProfileName.kt:26`, `:29`, `:43-47` | create, rename | hard (app) | named error | evidence |
| Nie można usunąć aktywnego ani jedynego profilu. | `ProfileManager.kt:403-411` | `deleteProfile` | hard (app), ale bez synchronizacji (TODO `:396-402`) | named error | evidence. UI usuwania to zaślepka: `preferences/profiles/SwitchProfilesViewModel.kt:140-143` („TODO: implement profile deletion") |
| Przełączenie profilu blokowane, gdy trwa sync w tle, sync mediów lub backup; użytkownik może pominąć powód; bezpieczeństwo zapewniają locki trzymane do śmierci procesu. | `ProfileSwitchGuard.kt:54-72`; `ProfileSwitchChecks.kt:19-39`; `AppRestart.kt:33-57`; `worker/WithLockUnlessSwitching.kt:14-23` | `SwitchProfilesViewModel.kt:156` | hard (app) dla locków; `COLLECTION_BUSY` nie ma checku (`ProfileSwitchGuard.kt:35-42`) | `Result.Blocked`; praca w tle odrzucana `Result.failure()` | evidence; test `worker/SyncWorkerLockTest.kt:46-50` |
| Katalog profilu musi leżeć w prywatnym magazynie aplikacji (ochrona przed path traversal). | `ProfileContextWrapper.kt:190-207`, `:62`, `:109` | tworzenie wrappera | hard (app) | named error | evidence |

### K. Media

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Pusty plik nie jest dodawany do mediów. | `lib/Media.kt:71` (`EmptyMediaException`) | każdy `addFile` | hard (app) | named error; provider: logs and continues → `null` (`CardContentProvider.kt:1204-1207`) | evidence |
| Pojedynczy plik ≤ limit AnkiWeb (`Backend.MAX_INDIVIDUAL_MEDIA_FILE_SIZE`). | `servicelayer/NoteService.kt:117-132` (TODO „Move this check to the backend") | edytor notatek | **soft** — `skipSizeCheck` (użytkownik może wymusić: `noteeditor/NoteEditorMultimediaController.kt:311`); provider `insertMediaFile` (`CardContentProvider.kt:1157-1208`) i `MediaRegistration.kt:373-379` dodają bez tego limitu (`MediaRegistration` ma własny 5 MB: `:77`, `:142`) | named error `MediaSizeLimitExceededException` | evidence |

### L. Harmonogram powtórek

| reguła | strzeżona w | ścieżki | ścisłość | obsługa | etykieta |
|---|---|---|---|---|---|
| Czas odpowiedzi przycinany do `maxTaken` z opcji talii. | `lib/Card.kt:254-267` (`min(total, timeLimit(col))`) | `Scheduler.buildAnswer` (`lib/sched/Scheduler.kt:158-170`) — reviewer i provider (`TIME_TAKEN`) | hard (app) | **silently corrects** | evidence |
| Przy FSRS ustawienie terminu musi też ustawić interwał. | UI: `scheduling/SetDueDateViewModel.kt:103-108`; JS API i serwis zawsze z `!`: `lib/sched/Scheduler.kt:346-350` (`"$imin-$imax!"`) | dialog, JS API `setCardDue` | hard (app) na znalezionych ścieżkach | named error (`UnsupportedOperationException`) | evidence |
| Obsługiwany tylko scheduler v2/v3; v3 wymaga v2; v1 → `DummyScheduler` rzuca. | `lib/Collection.kt:218-228`, `:258-262`; `lib/sched/DummyScheduler.kt:20` | ładowanie schedulera | hard (app) | generic error (`RuntimeException`) | evidence |
| Odpowiedź przez provider może dotyczyć dowolnej karty (nie tylko szczytu kolejki); używa ścieżki opisanej jako „Legacy path, used by tests". | `lib/sched/Scheduler.kt:140-152`; `CardContentProvider.kt:1293-1310` | provider `update SCHEDULE` | unknown — walidacja stanu w backendzie poza repo | — | evidence + unknown |

### M. Surowe SQL piszące do kolekcji (z pominięciem metod backendu)

| pisarz | path:line | efekt uboczny | etykieta |
|---|---|---|---|
| `DB.execute` — każde nie-`SELECT` „discards the undo and study queues" | `lib/DB.kt:98-112`, `executeScript` `:119-127` | czyści undo | evidence |
| `setSchemaModified`: `update col set scm=?, mod=?` (komentarz `@RustCleanup("Anki only sets scm, not mod")`) | `lib/Collection.kt:366-373` | czyści undo; odbiega od upstreamu | evidence |
| `createDB`: `update col set crt = ?` (tylko nowa baza; „required for testing") | `lib/Storage.kt:57-63` | — | evidence |
| `optimize`: `vacuum`, `analyze` | `lib/Collection.kt:1335-1339` | — | evidence |
| Poza tym w kodzie produkcyjnym nie znaleziono zapisów surowym SQL do kolekcji (zakres: `rg '\.execute\(\|executeScript\|"(update\|insert\|delete\|replace) '` po wszystkich modułach produkcyjnych). Zapisy `INSERT/UPDATE/DELETE` w `app/MetaDB.kt:253-679` dotyczą osobnej bazy aplikacji. Testy masowo piszą surowym SQL (np. `libanki/src/test/.../SchedulerTest.kt:171`). | — | — | evidence (zakres) |
| Odczyt: provider `NOTES_V2` wkleja `selection` klienta do SQL (`CardContentProvider.kt:291-296`) | — | czy backendowy proxy odrzuci nie-`SELECT`: unknown | evidence + unknown |

---

## Soft and client-only rules

- **Serializacja dostępu** — soft; obejście: każdy zapis providera po `getColUnsafe()` (`CardContentProvider.kt:267-274`, np. `:598`, `:935-939`) wykonuje się poza kolejką, równolegle do `withCol` (inference).
- **Zgoda na pełny sync przy zmianie schematu** — soft; obejście: provider `insert models/*/fields` i `models/*/templates` (`CardContentProvider.kt:1095-1116`, `:1064-1093`) przez `Notetypes.addFieldLegacy`/`addTemplate` bez `modSchema`.
- **Metered** — soft; obejście: ręczna synchronizacja kolekcji na pierwszym planie bez ograniczenia sieci po potwierdzeniu (`Sync.kt:174-198`).
- **Wylogowanie przy błędnym auth** — soft; obejście: `SyncWorker.kt:101-110`.
- **Limit rozmiaru mediów** — soft; obejścia: `NoteEditorMultimediaController.kt:311`, `CardContentProvider.kt:1192`.
- **Istnienie talii przy wyborze** — soft; obejście: `IntentHandler.kt:197-208` (domyślnie `0`).
- **Limity kopii zapasowych** — client-only (`preferences_backup_limits.xml:17-41`).
- **Ostrzeżenie o braku miejsca** — client-only (`DeckPicker.kt:1976-1978`).
- **Duplikaty notatek przez API** — client-only w bibliotece klienckiej (`AddContentApi.kt:42`, `:197-219`).
- **Zastąpienie kolekcji przy imporcie `.colpkg`** — potwierdzenie tylko w UI (`dialogs/ImportDialog.kt:60-64`); `CollectionManager.importColpkg` (`CollectionManager.kt:563-579`) nie sprawdza zgody.

## Writers that work against a guard

- `Notetypes.save` zawsze z `skipChecks = true` (`lib/Notetypes.kt:71-78`, `:233-246`) — ścieżka legacy pomija walidację backendu, której nazwa sugeruje kontrolę (inference; znaczenie `skipChecks` po stronie backendu: poza repo).
- `IntentHandler.onCreate` anuluje trwającą synchronizację w tle przy każdym intencie wymagającym kolekcji (import, review, udostępniony tekst, przeglądarka): `IntentHandler.kt:87-95` (`SyncWorker.cancel(this)`, „TODO block the UI … instead of cancelling the sync work").
- `LoggedInViewModel.onLogout` czyści `hkey`, ale nie anuluje zakolejkowanych `SyncWorker`/`SyncMediaWorker`, które niosą klucz w `inputData` (`account/LoggedInViewModel.kt:16-25`; `SyncWorker.kt:90`; jedyne anulowania: `AppRestart.kt:36-39`, `IntentHandler.kt:91`) — zakolejkowany sync może wykonać się po wylogowaniu (inference).
- `ProfileSwitchGuard` pozwala użytkownikowi pominąć powody blokady (`ProfileSwitchGuard.kt:56-63`) — bezpieczeństwo zapewniają wtedy tylko locki w `safeRestartApp` (`AppRestart.kt:35-41`).
- `SyncSettingsFragment` wymusza `modSchema(check = false)` na żądanie (`SyncSettingsFragment.kt:58-60`) — świadome, za zgodą.

## Failure handling

| miejsce | zachowanie | klasyfikacja |
|---|---|---|
| Provider `answerCard`/`buryOrSuspendCard` (`CardContentProvider.kt:1293-1330`) łapią `RuntimeException`, logują i wysyłają crash report, a `update` i tak liczy `updated++` (`:781`) i zwraca sukces | klient dostaje „1 zaktualizowano" mimo porażki | **logs and continues** (finding) |
| Provider `update NOTE_TYPES_ID` — `JSONException` tylko logowany (`CardContentProvider.kt:688-690`) | zwraca liczbę zmian przed błędem | logs and continues |
| Provider `insert NOTE_TYPES` — `JSONException` → log, `null` (`:1058-1061`) | klient dostaje `null` bez przyczyny | logs and continues |
| Provider `insertMediaFile` — `IOException`/`EmptyMediaException`/`OutOfMemoryError` → `null` (`:1199-1207`) | — | logs and continues |
| Provider `selectDeckWithCheck` — brak talii → `Timber.e`, 0 (`:1395-1409`) | — | logs and continues |
| Provider `SCHEDULE` bez `EASE` → `ease!!` (`:779`) | `NullPointerException` | generic error |
| `ReviewRemindersDatabase.decodeJson` — kasuje uszkodzone dane (`:234-253`) | — | **silently corrects** (z logiem i późniejszym dialogiem) |
| `Card.timeTaken` — przycięcie do `maxTaken` (`lib/Card.kt:263-267`) | — | silently corrects |
| `NotificationService.onReceiveBroadcast` — brak `action`/`extras` → `return` bez logu (`NotificationService.kt:504-505`) | m.in. alarm legacy po włączeniu nowych przypomnień | **swallowed silently** |
| `NotificationService.handleReviewReminderNotification` — `BackendException` podczas wysyłki tylko logowany (`:151-156`) | kolejny alarm już zaplanowany wcześniej (`:140-148`) | logs and continues (świadome) |
| `SyncWorker` — każdy `Throwable` → powiadomienie, `Result.failure()` (`SyncWorker.kt:101-110`) | brak wylogowania przy błędnym auth | logs and continues |
| `withLockUnlessSwitching` — praca odrzucana podczas przełączania profilu (`WithLockUnlessSwitching.kt:14-18`) | bez ponowienia | logs and continues (świadome) |
| `BootService` — brak uprawnień do magazynu → nie planuje przypomnień, tylko `Timber.w` (`BootService.kt:59-62`) | przypomnienia czekają do startu aplikacji | logs and continues |
| `AnkiDroidJsAPI.requireApiVersion` — wyjątek parsowania wersji → `false` (`AnkiDroidJsAPI.kt:187-190`) | — | logs and continues |

## Atomicity

| operacja | zapisy | jedna transakcja? | etykieta |
|---|---|---|---|
| Provider `bulkInsert` notatek (`CardContentProvider.kt:909-943`) | per notatka `addNote` + `updateCard` per karta; `IllegalArgumentException` dla późniejszej pozycji (`:922-925`) zostawia wcześniejsze notatki | **nie** — częściowe zapisy przy błędzie (finding). Istnieje atomowa alternatywa `Collection.addNotes` („The batch is rolled back", `lib/Collection.kt:727-748`), nieużywana przez provider | evidence |
| Provider `bulkInsert` — `addNote(newNote, deckId)` po czym ponowne `card.did = deckId; updateCard` (`:935-939`) | 1 + N zapisów na notatkę | nie | evidence |
| Provider `update notes/#/cards/#` z `DECK_ID` i `FLAGS` | dwa osobne `updateCard` (`:611-628`) | nie | evidence |
| Provider `insert DECKS` | `decks.id(name)` tworzy talię, potem `decks.save(deck)` z opisem (`:1129-1137`) | nie | evidence |
| Provider `insert models/*/templates` | `addTemplate` (zapis) + `notetypes.update` (drugi zapis) (`:1083-1084`) | nie | evidence |
| Provider `insert models` | model budowany w pamięci, jeden `notetypes.add` na końcu (`:1010-1056`) | tak (jeden zapis) | evidence |
| Pełny download/upload | backup → `close` → transfer → `reopen` w `finally`, w jednym `withColExclusive`/`withCol` (`Sync.kt:272-296`, `:320-335`; `SyncWorker.kt:143-169`, `:179-203`) | serializowane w kolejce, nie transakcyjne; przy błędzie kolekcja jest ponownie otwierana | evidence; test `SyncWorkerFullSyncTest.kt:107` |
| Import `.colpkg` | `ensureClosedInner` → `importCollectionPackage` → przy błędzie `ensureOpenInner` oryginału (`CollectionManager.kt:563-579`) | w kolejce; atomowość podmiany pliku: backend, poza repo | evidence |
| Import `.apkg`/CSV | operacja backendu w `withCol`, potem `undoableOp { output.changes }` tylko do powiadomień (`BackendImporting.kt:21-38`) | jedna operacja backendu | evidence |
| `undoableOp` | jeden blok `withCol`; brak własnej transakcji — atomowość zależy od pojedynczego wywołania backendu (`OpChangesNotifier.kt:24-40`) | — | evidence + inference |
| Edycja przypomnienia | `deleteReminder` i `insertReminder` w dwóch osobnych sekcjach mutexu (`ScheduleRemindersFragment.kt:483-495`; `ReviewRemindersDatabase.kt:373-389`) | **nie** — awaria między nimi gubi przypomnienie (finding) | evidence + inference |
| Przełączenie przypomnienia | zapis do bazy asynchronicznie (`ScheduleRemindersFragment.kt:583-588`), alarm zmieniany od razu (`:594-603`) | nie | evidence |
| Przydział ID przypomnienia | odczyt + zapis `Prefs.reviewReminderNextFreeId` bez blokady (`ReviewReminder.kt:36-41`) | nie | evidence |
| Usunięcie profilu | najpierw pliki, potem wpis w rejestrze („the registry entry remains so the user can retry", `ProfileManager.kt:392-395`, `:420-441`) | nie, ale z możliwością ponowienia | evidence |
| Restart przy przełączeniu profilu | anulowanie alarmów → `cancelAll` → rebirth; przy wyjątku ponowne planowanie (`AppRestart.kt:42-53`) | kompensacja | evidence |

## Scheduled and asynchronous work

| praca | trigger (konfiguracja) | handler | dociera? | etykieta |
|---|---|---|---|---|
| Cykliczne przypomnienie | `AlarmManager.setWindow` (`ReviewReminderAlarmManager.kt:148-163`), PendingIntent na `NotificationService` z akcją `ACTION_SCHEDULE_REMINDER_NOTIFICATIONS` (`NotificationService.kt:451-461`, `:486`); receiver w manifeście `AndroidManifest.xml:486-489` | `NotificationService.onReceiveBroadcast` → `handleReviewReminderNotification` (`:498-524`, `:108-163`) | tak; po każdym odpaleniu planuje następne przed wysyłką (`:140-148`) | evidence; test `NotificationServiceTest.kt:124`, `:496` |
| Drzemka | `SnoozeService` PendingIntent (`SnoozeService.kt` `getIntent`/`getPendingIntent`; manifest `:490-494`) → `scheduleSnoozedNotification` (`ReviewReminderAlarmManager.kt:285-326`) | `NotificationService` z akcją `ACTION_SNOOZE_REMINDER_NOTIFICATION` (`NotificationService.kt:492`) | tak | evidence |
| Odtworzenie alarmów | `BOOT_COMPLETED` (`AndroidManifest.xml:495-503`) → `BootService` (`BootService.kt:47-86`); start procesu `AnkiDroidApp.kt:505-512` → `scheduleAllNotifications` (`NotificationScheduling.kt:15-18`) | `scheduleAllEnabledReviewReminderNotifications` (`ReviewReminderAlarmManager.kt:260-271`) | tak; BootService wymaga uprawnień magazynu (`BootService.kt:59-62`) | evidence |
| Uszkodzone extras alarmu (#23084) | `BadParcelableException` w `NotificationService.kt:540-559` | pełne przeplanowanie | tak | evidence; test `androidTest/.../ReviewRemindersServiceCorruptExtrasTest.kt` (istnieje) |
| Zmiana strefy czasowej / czasu dla przypomnień | **nie znaleziono** receivera `TIMEZONE_CHANGED`/`TIME_SET` dla przypomnień (zakres: oba manifesty); tylko `DayRolloverAlarm` (`widgets/src/main/AndroidManifest.xml:22-28`) | — | trigger brak → alarm przypomnienia pozostaje na czasie absolutnym policzonym przy planowaniu (`ReviewReminderAlarmManager.kt:137-146`) do kolejnego odpalenia/startu aplikacji (inference) | evidence (zakres) + inference |
| Aktualizacja aplikacji | nie znaleziono `MY_PACKAGE_REPLACED` (zakres: oba manifesty); kod deklaruje fallback „whenever the application process is started" (`ReviewReminderAlarmManager.kt:79-81`) | — | unknown (zależy od zachowania OS) | unknown |
| Legacy powiadomienia | `BootService.scheduleNotification` → `setRepeating` z intentem bez akcji (`BootService.kt:143-181`) | `NotificationService.triggerNotificationFor` tylko gdy flaga wyłączona (`NotificationService.kt:502-524`) | gdy flaga włączona: alarm legacy dochodzi, ale handler cicho go porzuca (`:504`) — nie znaleziono anulowania alarmu legacy przy przełączeniu flagi (zakres: `rg newReviewRemindersEnabled AnkiDroid/src/main/java`) | evidence + inference |
| Odświeżenie po rollover dnia | `DayRolloverAlarm.scheduleNext` (`DayRolloverAlarm.kt:65-90`), wołane z `BootService.kt:84`, widgetów | `DayRolloverAlarm.onReceiveBroadcast` (`:38-53`), także `TIMEZONE_CHANGED`/`TIME_SET` | tak | evidence |
| Synchronizacja w tle | `SyncWorker.start` (`SyncWorker.kt:260-288`) z `DeckPicker.kt:1733` (auto) i `IntentHandler.kt:506` (Tasker) | `SyncWorker.doWork` (`:82-119`) | tak; ponowień WorkManagera brak (`Result.failure()`), retry tylko przez `lastSyncTime` (`Sync.kt:433-436`, `SyncWorker.kt:111-113`) | evidence; test `SyncWorkerTest.kt:93` |
| Synchronizacja mediów | `SyncMediaWorker.start` (`SyncMediaWorker.kt:232-245`) z `Sync.kt:222`, `:299`, `:338`, `SyncWorker.kt:207`, `DeckPicker.kt:1725` | `SyncMediaWorker.doWork` | tak | evidence; test `SyncMediaSchedulingTest.kt:81-115` |
| Automatyczna kopia zapasowa | odświeżenie listy talii (`DeckPickerViewModel.kt:486-489`), nie timer (`@RustCleanup("backup with 5 minute timer, instead of deck list refresh")` `:466`) | `performBackupInBackground` (`BackendBackups.kt:27-32`) | tak, ale tylko gdy użytkownik otwiera listę talii (inference) | evidence + inference |

## Unknowns

- Czy backend przy `addOrUpdateNotetype(skipChecks = true)` sam oznacza zmianę schematu (`scm`) dla dodanych przez provider pól/szablonów — backend, poza repo.
- Czy backendowy proxy SQL (`DBCursor`/`SQLHandler`) odrzuca nie-`SELECT` w `selection` providera `NOTES_V2` (`CardContentProvider.kt:294`).
- Czy backend odrzuca przeniesienie karty do nieistniejącej talii (provider) i `decks.select(0)`/nieistniejącej talii (`IntentHandler.kt:208`).
- Czy backend waliduje stan dowolnej karty przy `answerCard` z providera (`Scheduler.kt:141-152`).
- Walidacja limitów kopii zapasowych i retencja — w całości backend.
- Czy import `.colpkg` tworzy kopię zapasową oryginału — w Kotlinie nie znaleziono (`CollectionManager.kt:563-579`); backend poza repo.
- Losy alarmów przypomnień po aktualizacji aplikacji / force-stop (brak receivera; kod opiera się na starcie procesu).
- Dlaczego klasyfikacja błędów sync opiera się na tekście przetłumaczonym (`Sync.kt:147-159`) — czy backend nie daje typu (poza repo).
- Ścieżki UI (edytory typów notatek, szablonów, `ChangeNoteType`, przeglądarka) nie przeszukane głęboko — należą do drugiej grupy.

## Commands run

- `git ls-files` (moduły w zakresie; filtr `rg -i 'backup|import|export|storage|collection|media|JsAPI|IntentHandler|Sync'`)
- `rg -n -i '\.execute\(|executeMany|db\.insert|db\.update|db\.delete'` i `rg -n -i '"(update|insert|delete|replace) '` (kod produkcyjny), `rg -n 'executeScript|\.db\.execute|db\.execute'` (z testami)
- `rg -n 'modSchema\(|setSchemaModified\(|ConfirmModSchemaException|schemaChanged\(\)'`
- `rg -n 'throw |require\(|check\(|…'` na `CardContentProvider.kt`, `Notetypes.kt`, `libanki/src/main`, `CollectionManager.kt`, `ProfileManager.kt`, `ReviewRemindersDatabase.kt`, `AddContentApi.kt`, `widgets/src/main/java`, `scheduling/`
- `rg -l` / `rg -c 'getColUnsafe'` (pliki produkcyjne), `rg -n 'catch \(\w+: (Backend…)\)'`
- `rg -n 'MeteredSyncPolicy\.|handleNewSync\(|SyncWorker\.start|SyncMediaWorker\.start|isLoggedIn\(\)'`, `rg -n 'SyncWorker\.cancel|cancelUniqueWork'`
- `rg -n 'BootService|scheduleAllNotifications|restoreRecurringAlarms'`, `rg -n 'ReviewRemindersDatabase\.(insert|delete|toggle)…'`, `rg -n 'newReviewRemindersEnabled'`
- `rg -n 'skipSizeCheck|MAX_INDIVIDUAL_MEDIA_FILE_SIZE|\.addFile\('`, `rg -n 'jsApiMethodName|jsapi'`, `rg -n 'knownRogueClient'`
- `rg -n 'permission|provider|exported|…'` na `AnkiDroid/src/main/AndroidManifest.xml`; `sed -n` na `widgets/src/main/AndroidManifest.xml`
- `sed -n`/`cat -n` do odczytu cytowanych fragmentów; `rg -n 'fun `|@Test'` w plikach testów (provider, JS API, sync, przypomnienia, magazyn, profile)
