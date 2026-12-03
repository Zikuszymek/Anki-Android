# Artefakt 2 — Struktura: zależności, punkty wejścia, cykle i lokalne centra

> **Źródła:** graf modułów z plików Gradle oraz `jdeps` (JDK 21.0.5) na już skompilowanych klasach. Kodu źródłowego nie czytano. Wyjątki to liczniki `grep -c` (tylko do wyceny niewiadomych) i `javap` (retencja adnotacji, hierarchia klas).
> **Data analizy:** 2026-11-28. **Kod:** `main` @ `694a1ffaef`. Klasy skompilowano 2026-11-28 o 14:25–14:32. Późniejsze commity gałęzi `10xdevs-m4` dotyczą tylko plików kursu, a żaden plik `src/main` nie jest nowszy od klas.
> **Surowe wyniki i skrypty:** `build/m4l2/` (katalog ignorowany przez git; jak odtworzyć, opisuje sekcja „Reprodukowalność”).
> **Skrót:** `~` = `com.ichi2.anki`.

## Podsumowanie sesji

**Zakres sesji:**
- Graf modułów zbudowany z `settings.gradle.kts` i zależności `project(...)`.
- Graf klas, pakietów i plików z jdeps dla 11 modułów: `:AnkiDroid` (wariant `fullDebug`) i 10 modułów, od których zależy.
- Dodatkowo jdeps na 709 skompilowanych plikach testów jednostkowych `:AnkiDroid`.
- Cykle, granice warstw i testowalność sprawdzono dla 6 najaktywniejszych obszarów z artefaktu 1 (`artifact-1-territory.md`).

### Najważniejsze ustalenia

1. **Granice modułów trzymają, granice wewnątrz `:AnkiDroid` nie.**
   - 28 zależności zadeklarowanych w Gradle to dokładnie te same 28, które widać w bajtkodzie. Między modułami nie ma cykli.
   - `:libanki` i `:common` mają 0 referencji do `android.*`/`androidx.*`.
   - W `:AnkiDroid` jedna pętla obejmuje **254 z 990 plików**, a na poziomie pakietów **65 z 91 pakietów**. Należą do niej pliki z każdego z 6 najaktywniejszych obszarów.
2. **Duże cykle pakietów biorą się z małych pętli plików.**
   - W 5 z 6 obszarów najmniejsza realna pętla ma **2 pliki**. Tylko nowy ekran nauki ma najkrótszą pętlę z 5 plików, a edytor wchodzi do cyklu pętlą z 4 plików.
   - 7 pętli 2-plikowych łączy bezpośrednio dwa różne aktywne obszary. Wszystkie przechodzą przez szkielet aplikacji albo listę talii.
3. **`DeckPicker.kt` jest lokalnym centrum.**
   - Ma pętle 2-plikowe z 16 plikami: import, synchronizacja, sprawdzanie bazy, dialogi i nawigacja.
   - Używa 157 innych klas, najwięcej w repo.
   - Warstwa danych wskazuje na niego w górę: `Sync.kt → DeckPicker` to 14 referencji.
4. **Klasy bazowe znają swoje podklasy.**
   - Hierarchia w bajtkodzie: `DeckPicker` i `CardBrowser` → `NavigationDrawerActivity` → `AnkiActivity`.
   - Mimo to obie klasy bazowe odwołują się do `DeckPicker`, a `AnkiDroidApp` odwołuje się do `CardBrowser`.
5. **Stary ekran nauki jest przyspawany do JS API szablonów.**
   - `AnkiDroidJsAPI` używają tylko `AbstractFlashcardViewer` i `Reviewer`. Z nowym ekranem nauki nie ma ani jednej krawędzi w żadną stronę.
   - Do tego `AnkiDroidJsAPI → AbstractFlashcardViewer` to 12 referencji.
6. **Testy są integracyjne z konieczności.**
   - 69 ze 148 plików w obszarach (47%) sięga przechodnio do co najmniej 900 z 990 plików.
   - 62% testów jednostkowych uruchamia Robolectric. Testy działają na prawdziwym backendzie w Ruście.
   - Testy dzielą globalny stan: `CollectionManager`, `CoroutineHelpersKt`, `Prefs`, `AnkiDroidApp`.
7. **Duża część importów to rejestry, czyli efekt projektu, a nie łamanie granic.**
   - Ustawienia (`Prefs` + `SharedPrefs`) importuje 87 plików, nawigację (`Destination`/`Navigator`) 46, a stringi backendu (`Translations`) 98.
   - Rejestru flag funkcji po nazwach klas nie znaleziono.

### Strefy ryzyka do Mapy projektu

| Strefa | Sygnał ze struktury (ten artefakt) | Sygnał z historii (artefakt 1) |
|---|---|---|
| **Lista talii: `AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt`** | Pętle 2-plikowe z 16 plikami. Odwołują się do niego warstwy danych i logiki: `Sync.kt` (14 ref.), `DatabaseCheck.kt`, `Import.kt`, `contextmenu/DeckPickerMenuContentProvider.kt`, `dialogs/DialogHandler.kt`. Ma 31 singletonów, 14 klas z mutowalnym stanem statycznym i 60 testów bezpośrednich. | 168 commitów, 36% poprawek. Współzmienia się z 48 obszarami. Para z importem i synchronizacją to 43 commity. |
| **Splątany rdzeń `:AnkiDroid` (pakiet główny `~`)** | Pętla 254 plików i 65 z 91 pakietów. Pakiet `~` ma 76 plików we wszystkich 5 warstwach i sięga do 129 pakietów. | Kubełek „pozostałe pliki pakietu głównego” to 438 commitów. 4 z 7 produkcyjnych plików z TOP 10 leżą w `~`. |
| **Stary ekran nauki i JS API: `AnkiDroid/src/main/java/com/ichi2/anki/AnkiDroidJsAPI.kt`, `AbstractFlashcardViewer.kt`** | Do `AbstractFlashcardViewer` odwołuje się 5 plików z niższych warstw (JS API, `CardMediaPlayer`, `ReadText`/TTS, `OnRenderProcessGoneDelegate`, `EaseButton`). Z nowym ekranem: 0 krawędzi. | Stary ekran nauki „rośnie”, a nowy „wygasa”. PR-y z nowym JS API i z nowym ekranem jako domyślnym zamknięto bez merge'a 2026-11-11. |
| **Globalny stan współdzielony przez testy: `anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt`, `CoroutineHelpers.kt`, `AnkiDroid/src/main/java/com/ichi2/anki/settings/Prefs.kt`** | Korzysta z nich odpowiednio 44, 25 i 29 plików z obszarów. Baza `RobolectricTest` odwołuje się do `CollectionManager`, `CoroutineHelpersKt`, `SharedPrefs`, `TimeManager` i `ChangeManager`. | 180 commitów infrastruktury testów, m.in. „fix(tests): reset ioDispatcher after each test”. `CoroutineHelpers.kt` ma 51 commitów. |
| **Przeglądarka kart przed wydzieleniem do `:feature:browse`** | Kod przeglądarki w `:AnkiDroid` zależy od 72 klas z 19 innych pakietów `:AnkiDroid`. `CardBrowserViewModel` odwołuje się do 4 plików UI i ma 20 klas libanki. Jest pętla `browser/CardBrowserFragment.kt ↔ HomeScreenNavigation.kt`. | Obszar #1 (371 commitów). Artefakt 1 zalecał dalsze wydzielanie. Redesign i 19 nowych zgłoszeń z XI'26. |
| **Obejście libanki** | 9 plików UI/VM woła `rsdroid.Backend` bezpośrednio. `:AnkiDroid` ma 209 krawędzi do API rsdroid, a `:libanki` tylko 37. | Podbicia backendu („upgrade to Anki 26.09.3”). Kategoria „Dane” to 8% commitów. |

**Wygląda groźnie, ale nie jest:**
- Rejestry `Prefs`, `Destination` i `Translations` mają duży fan-in, ale wynika to z projektu.
- Pakiet `~.preferences` sięga do 53 pakietów, ale wyłącznie w dół.
- Pakiety narzędziowe (`utils`) mają tylko 3 krawędzie do UI.
- Moduły poza `:AnkiDroid` mają ograniczony zasięg zależności: najwyżej 179 plików w `:widgets` i najwyżej 144 w pozostałych. Pliki z wielkiej pętli w `:AnkiDroid` sięgają do 905.

### Odpowiedzi na pytania z artefaktu 1

- **Czy sprzężenia z historii odpowiadają zależnościom w kodzie?**
  - Lista talii ↔ import, sync i start: **tak**, jako pętle 2-plikowe `DeckPicker` ↔ `Import`, `Sync`, `DatabaseCheck`, `AnkiActivity`, `NavigationDrawerActivity` i `HomeScreenNavigation`.
  - Przeglądarka ↔ edytor: **tylko w jedną stronę** (`CardBrowser → NoteEditorFragment`, 4 ref.). Pętla zamyka się dopiero przez `Prefs` i `AnkiDroidApp` (4 pliki).
  - Ustawienia ↔ nowy ekran nauki: kod to potwierdza. `ui/windows/reviewer/ReviewerMenu.kt` odwołuje się do `preferences/reviewer/ReviewerMenuView.kt` (10 ref.).
- **Jakie są punkty wejścia i cykle wokół `DeckPicker` i `AnkiDroidApp`?** Opisują je sekcje „Punkty wejścia”, „Cykle” i podgraf na końcu.
- **Czy `TranslationTest.kt` to ręcznie utrzymywana lista?** **Nie sprawdzono.** jdeps tego nie rozstrzyga, a odpowiedź wymaga lektury testu. Pytanie zostaje otwarte.

### Otwarte pytania do kolejnych artefaktów

- **Artefakt 3 (kontrybutorzy):**
  - kto decyduje o krawędziach w centrum (`DeckPicker`, `AnkiActivity`, `~.dialogs`), które warto przeciąć;
  - kto może rozstrzygnąć przeniesienie JS API z `AbstractFlashcardViewer` na nowy ekran nauki;
  - kto opiekuje się globalnym stanem testów (`CollectionManager`, `CoroutineHelpers`, baza `RobolectricTest`);
  - kto zna granicę z backendem. Biblioteka ma `groupId` `io.github.david-allison` (`gradle/libs.versions.toml`, wersja `0.1.77-anki26.09.4`).
- **Artefakt 4 (synteza):** dla każdej strefy sprawdzić pojedyncze referencje powrotne przez `javap -c`, czyli czy to sam typ, czy wywołanie.

## Narzędzia i metoda

**Istniejące narzędzia w repo.** Nie ma pluginu grafu ani reguł granic: dependency-analysis, ArchUnit, Konsist, detekt ani walidatora API.
- `lint-rules` (39 detektorów) sprawdza tylko użycie API i nazewnictwo. Część reguł tworzy celowe punkty podmiany w testach, np. `DirectSystemCurrentTimeMillisUsage` i `DirectDateInstantiation`.
- Jedynym konsumentem grafu jest `selectAffectedTestModules` (`buildSrc/src/main/kotlin/com/ichi2/anki/gradle/RegisterTestModuleSelection.kt`), używany w `tests_unit.yml`. Wybiera moduły do testów w CI i niczego nie wymusza.

**Poprawki konieczne, żeby graf był pełny:**

| Problem | Skutek bez poprawki | Poprawka |
|---|---|---|
| Filtr `-e 'com\.ichi2\..*'` | `:vbpd` (`dev.androidbroadcast.vbpd`) traci wszystkie krawędzie: 0 zamiast 290. Wypadają też 3 klasy-obejścia w pakietach `androidx.*` i `com.google.android.material.snackbar`. | Regex obejmujący wszystkie własne pakiety. |
| Domyślny `-filter:package` | Ukrywa krawędzie w obrębie jednej nazwy pakietu. W repo jest 29 dzielonych pakietów (np. `~` w 4 modułach), a pętle w `~` mają w przebiegu z poleceniem 0 trafień. | `-filter:none`. |
| Niejednoznaczne nazwy archiwów (`classes`, `main`) | Nie wiadomo, z którego modułu pochodzi klasa. | Moduł ustalany po lokalizacji pliku `.class`. |
| `not found` w `com.ichi2.*` | 39 klas `R` leży w `R.jar`, poza podanymi katalogami. | Przypisanie do modułu po `namespace`. |
| Klasy z wklejonych funkcji inline mają `SourceFile` miejsca deklaracji funkcji (czasem pliku z androidx) | Fałszywe pętle, np. `NoteEditorFragment ↔ FragmentViewModelLazy.kt`. | 497 klas zagnieżdżonych przypisanych do pliku klasy zewnętrznej. |

**Pominięte generaty:** `R`, `BuildConfig` (4), view binding (203), stub AIDL (5). KSP i kapt w repo nie występują.

## Zebrany graf

| Poziom | Liczba |
|---|---|
| Moduły w `settings.gradle.kts` | 13. jdeps analizował 11; `:baselineprofile` i `:lint-rules` są tylko w grafie Gradle. |
| Krawędzie Gradle | 61: 28 produkcyjnych, 21 testowych, 12 narzędziowych |
| Klasy | 5264 (5052 pisanych ręcznie) |
| Pakiety | 137 nazw; 175 par moduł/pakiet (29 dzielonych pakietów) |
| Krawędzie między pakietami | 1096 między nazwami; 1333 między parami moduł/pakiet (529 wewnątrz modułu, 804 między modułami) |
| Krawędzie między klasami (sam kod) | 19 553 (7232 między pakietami); do tego 1506 kod → `R` i 106 view binding → kod |
| Pliki źródłowe (węzły grafu cykli) | 990 plików, 4978 krawędzi |
| Krawędzie do backendu (`net.ankiweb.*`, `anki.*`) | 1341 z 5 modułów: `:AnkiDroid` 839, `:libanki` 308, `:anki-common` 172, `:feature:browse` 13, `:widgets` 9 |

**Czy jakiś moduł wypadł z grafu?** Po poprawkach żaden. Najcieńsze połączenia mają `:note-editor` (6 klas, 5 krawędzi z `:AnkiDroid`) i `:api` (11 krawędzi).

## Moduły Gradle

Układ jest potwierdzony w plikach `build.gradle.kts`. Opis z polecenia wymagał kilku uzupełnień:
- `:anki-common` zależy także od `:common` i `:common:android`;
- `:feature:browse` także od `:libanki`, `:common` i `:common:android`;
- `:widgets` także od `:compat`, `:libanki`, `:vbpd`, `:common` i `:common:android`;
- `:api` i `:vbpd` to moduły-liście bez zależności;
- `:AnkiDroid` zależy od wszystkich 10 modułów, a od `:api` przez `api()`.

Diagram pokazuje redukcję przechodnią: 14 z 28 zadeklarowanych krawędzi, które wystarczą do zachowania kierunków.

```mermaid
flowchart BT
  common[":common (JVM)"]
  cand[":common:android"] --> common
  compat[":compat"] --> common
  libanki[":libanki (JVM)"] --> common
  ac[":anki-common"] --> cand
  ac --> compat
  ac --> libanki
  fb[":feature:browse"] --> ac
  widgets[":widgets"] --> ac
  widgets --> vbpd[":vbpd"]
  ne[":note-editor"] --> cand
  app[":AnkiDroid"] --> fb
  app --> widgets
  app --> ne
  app --> api[":api"]
```

**Stabilność modułów:** I = Ce/(Ca+Ce), gdzie Ce to liczba modułów, których moduł używa, a Ca liczba modułów, które używają jego. 0 oznacza „tylko używany”, 1 „tylko używa”.
- `:common` 0;
- `:common:android` 0,17;
- `:libanki` 0,20;
- `:compat` 0,25;
- `:anki-common` 0,57;
- `:feature:browse` 0,80;
- `:widgets` 0,86;
- `:AnkiDroid` 1,0.

Kierunek zgadza się ze stabilnością modułów.

## Punkty wejścia

- **Manifest:** 38 komponentów w `AnkiDroid/src/main/AndroidManifest.xml` i 8 w `widgets/src/main/AndroidManifest.xml`. System je startuje, więc w grafie nie mają krawędzi przychodzących.
- **Wykryte w bajtkodzie (po nadtypach):**
  - aplikacja: `AnkiDroidApp`;
  - publiczne API: `provider/CardContentProvider.kt`;
  - WorkManager: `worker/SyncWorker.kt`, `worker/SyncMediaWorker.kt`;
  - odbiorniki: `services/BootService.kt`, `services/NotificationService.kt`, `services/SnoozeService.kt`, `DayRolloverHandler.kt`, `receiver/SdCardReceiver.kt`, `receiver/CopyToClipboardReceiver.kt`, `receiver/ExportSharedReceiver.kt`;
  - usługa: `com.ichi2.compat.customtabs.KeepAliveService` (`AnkiDroid/src/main/java/com/ichi2/compat/customtabs/KeepAliveService.kt`).
- **Intencje z zewnątrz:** `IntentHandler.kt` (Activity). Prowadzi do `DeckPicker`, `Import`, `Sync` i `ReviewerFragment`.
- **Start:** `InitialActivity.kt`. To logika startu bez klasy Activity, odwołuje się do 5 fragmentów uprawnień.
- **Mosty z WebView:** `AnkiDroidJsAPI.kt` (JS API szablonów) i `pages/PostRequestBridge.kt`. Krawędzie od strony JS są niewidoczne (sekcja „Niewiadome”).

## Cykle w najaktywniejszych obszarach

Pętle podaję na poziomie plików, bo cykl dwóch plików potrafi na poziomie pakietów rozrosnąć się do kilkudziesięciu węzłów. Czy krawędź to sam typ, czy wywołanie: **unknown**.

| Obszar (artefakt 1) | Pliki | Najmniejsza pętla poza obszar | Inne ustalenia |
|---|---|---|---|
| 1. Przeglądarka kart | 42 (`:AnkiDroid` 28, `:feature:browse` 12, `:anki-common` 2) | **2 pliki:** `browser/CardBrowserFragment.kt ↔ HomeScreenNavigation.kt` | Także `CardBrowser.kt ↔ AnkiDroidApp.kt` i `CardBrowser.kt ↔ dialogs/SaveBrowserSearchDialogFragment.kt`. Pętla wewnętrzna: `browser.search/StandardSearchFragment.kt ↔ browser/CardBrowserFragment.kt`. Części w `:feature:browse` i `:anki-common` są poza cyklami. |
| 2. Lista talii | 7 | **2 pliki:** `deckpicker/BackgroundImage.kt ↔ preferences/AppearanceSettingsFragment.kt` | `DeckPicker.kt` ma pętle 2-plikowe z 16 plikami. |
| 3. Ustawienia | 70 | **2 pliki:** `settings/Prefs.kt ↔ AnkiDroidApp.kt` | Najwięcej zależnych spoza obszaru (73 pliki). Mała pętla w `:common:android`: `DayTheme.kt ↔ NightTheme.kt`. |
| 4. Szkielet aplikacji | 5 | **2 pliki**, np. `AnkiActivity.kt ↔ android/input/Shortcut.kt` | 18 pętli 2-plikowych z 16 plikami, m.in. `InitialActivity.kt ↔ startup/SetupStorage.kt` i `InitialActivity.kt ↔ com.ichi2.utils.Permissions`. |
| 5. Nowy ekran nauki | 31 | **5 plików:** `whiteboard/WhiteboardFragment.kt → AnkiDroidApp.kt → services/NotificationService.kt → IntentHandler.kt → reviewer/ReviewerFragment.kt` | Najlepiej odizolowany obszar: 0 pętli 2-plikowych z zewnątrz. Pętle wewnętrzne: `WhiteboardRepository ↔ WhiteboardViewModel` i trzy pliki w `autoadvance/`. |
| 6. Edytor notatek | 16 (`:AnkiDroid` 13, `:note-editor` 3) | **4 pliki:** `NoteEditorFragment.kt → settings/Prefs.kt → AnkiDroidApp.kt → CardBrowser.kt` | Pętla wewnętrzna: `noteeditor/FieldState.kt ↔ NoteEditorFragment.kt`. `:note-editor` jest poza cyklami. |

**Pętle 2-plikowe łączące dwa aktywne obszary:**
- `AnkiActivity ↔ DeckPicker`;
- `NavigationDrawerActivity ↔ DeckPicker`;
- `HomeScreenNavigation ↔ DeckPicker`;
- `AnkiDroidApp ↔ CardBrowser`;
- `HomeScreenNavigation ↔ CardBrowserFragment`;
- `AnkiDroidApp ↔ Prefs`;
- `BackgroundImage ↔ AppearanceSettingsFragment`.

W wielu z nich jeden kierunek to pojedyncza referencja, czyli najtańsze miejsce do przecięcia pętli.

**Poza aktywnymi obszarami** są jeszcze cykle pakietów w `:anki-common` (8 z 23), `:libanki` (4 z 8) i `:widgets` (3 z 4).

## Granice warstw w `:AnkiDroid`

**Warstwy z bajtkodu.** Warstwę każdego z 703 plików ustaliłem z nadtypów klas i użycia `Composer`:
- UI-ekran: 250;
- UI-VM (ViewModel): 38;
- Logika: 290;
- Dane: 109 (odwołania do libanki, backendu, `CollectionManager`);
- Wejście: 16 (Application, Service, Receiver, Provider, Worker).

| Sprawdzana granica | Wynik |
|---|---|
| Kierunek UI → VM → logika i dane | W większości przewidywalny. W górę idzie **82 z 2018 krawędzi (4%)**; 36 z nich wychodzi z plików bez żadnego API UI. 16 krawędzi trafia tylko w typy danych zadeklarowane w plikach UI (np. `FindReplaceResult`, `EraserMode`). |
| Logika i dane → `DeckPicker` | `Sync.kt` (14 ref.), `DeckPickerMenuContentProvider` (4), `DialogHandler` (3), `DatabaseCheck.kt` (2), `BackupPromptDialog` (2), `Import.kt` (1). |
| Dane → stary ekran nauki | `AnkiDroidJsAPI → AbstractFlashcardViewer` (12 ref.). JS API nie ma żadnej krawędzi z nowym ekranem. |
| ViewModel → ekran | 10 par plików, m.in. `CardBrowserViewModel` → 4 pliki UI, `InstantEditorViewModel → InstantNoteEditorActivity` (8), `AddEditReminderDialogViewModel → AddEditReminderDialog`. |
| UI → libanki i backend | Nie ma warstwy repozytoriów. 67 z 288 plików UI/VM używa libanki wprost, 103 używa `CollectionManager`, a 9 woła `rsdroid.Backend`. Dla UI `net.ankiweb.*` to głównie `Translations` (69 z 72 plików), czyli stringi, a nie dane. |
| Pakiety sięgające wszędzie | `~`: 76 plików we wszystkich warstwach, 129 pakietów docelowych, 19 krawędzi w górę. `~.dialogs`: 48 plików, 52 pakiety. `~.noteeditor`: 11 plików, 10 krawędzi w górę. `~.multimedia`: 7 w górę. |
| Narzędzia (`utils`) → UI | Prawie czysto: `ImportUtils → ImportDialog`, `Permissions → PermissionsBottomSheet` i `ConfigAwareSingleFragmentActivity → SingleFragmentActivity`. |
| Inne zaskoczenia | `InitialActivity.kt` (logika startu) zna 5 fragmentów uprawnień. `ReviewerMenu.kt` (nowy ekran nauki) używa `ReviewerMenuView` z pakietu ustawień. |

**Rejestry i konfiguracja w kodzie** (liczone osobno, nie jako złamania):

| Rejestr | Pliki, które go importują |
|---|---|
| Ustawienia: `settings/Prefs.kt` i `common/android/.../SharedPrefs.kt` | 87 |
| Nawigacja: `anki-common/.../common/destinations/*` (w tym `Destination.kt` i `Navigator.kt`), 12 plików `*Destination.kt`, `navigation/AnkiDroidNavigator.kt`, `HomeScreenNavigation.kt` | 46 |
| Stringi backendu: `net.ankiweb.rsdroid.Translations` | 98 |
| Flagi funkcji | Rejestru nie znaleziono (unknown) |

## Lokalne centra

| Węzeł | Liczby |
|---|---|
| `DeckPicker.kt` | Używa 157 innych klas (fan-out), używa go 24 klas (fan-in). Pętle 2-plikowe z 16 plikami. |
| `NoteEditorFragment.kt` | Fan-out 111, 18 klas libanki, 20 plików narzędziowych. |
| `browser/CardBrowserFragment.kt` | Fan-out 106. |
| `Reviewer.kt` / `AbstractFlashcardViewer.kt` | Fan-out 97 i 96. |
| `CollectionManager` (`:anki-common`) | **Fan-in 197.** Singleton z mutowalnym stanem. |
| `Collection` (`:libanki`) | Fan-in 175. |
| `CoroutineHelpersKt` (`:anki-common`) | Fan-in 95. Mutowalny stan statyczny. |
| `AnkiActivity` | Fan-in 60. Baza wszystkich aktywności. |
| `Prefs` | Fan-in 59. Rejestr ustawień. |
| `~.dialogs` | Hub wspólnych dialogów. Pętle z `DeckPicker` (58/15 ref.), `AnkiActivity` (18/16) i `CardBrowser`. |

## Ryzyka testowalności (skrót)

**Infrastruktura testów:**
- 709 skompilowanych plików testów jednostkowych. 439 (62%) używa Robolectric: 281 przez `RobolectricTest`, 73 przez `ScreenshotTest`/Roborazzi. 65 dziedziczy po `JvmTest`.
- Mocki ma 134 pliki (MockK 78, Mockito 59).
- Backend działa w testach naprawdę: `testImplementation(libs.ankiBackend.testing)`.
- Do tego 77 plików `androidTest` (Espresso, UIAutomator) i `work-testing`.

**Zasięg przechodni:**
- 69 ze 148 plików w obszarach sięga do co najmniej 900 z 990 plików.
- Mediana zasięgu: `:AnkiDroid` 62, `:anki-common` 38, `:feature:browse` 26, `:libanki` 3, `:common:android` 0.

| Rodzaj ryzyka | Gdzie |
|---|---|
| **Test jednostkowy z wieloma mockami** | <ul><li>`CardBrowserViewModel`: 20 klas libanki, `Backend`, `AnkiDroidApp`, `Prefs`; 18 testów, 12 z nich na Robolectric.</li><li>`DeckPickerViewModel`: 22 z 26 testów na Robolectric.</li><li>`ReviewerViewModel`: 12 klas libanki i tylko 3 testy bezpośrednie.</li><li>`Prefs`: 21 testów z mockami.</li><li>`AnkiDroidApp`: 10 z 26 testów z mockami.</li><li>Globalny stan `CollectionManager` i `CoroutineHelpersKt`.</li></ul> |
| **Test integracyjny (Robolectric + prawdziwa kolekcja)** | <ul><li>`DeckPicker` (60 testów).</li><li>`CardBrowserFragment` i `CardBrowser` (17 i 12).</li><li>`NoteEditorFragment` (18).</li><li>`AnkiActivity` i `InitialActivity` (32 i 25).</li><li>`NavigationDrawerActivity` i `HomeScreenNavigation`: 0 testów bezpośrednich.</li><li>Okna dolne przeglądarki: 0 testów bezpośrednich.</li></ul> |
| **Test na urządzeniu (`androidTest` lub e2e)** | <ul><li>`ReviewerFragment`: WebView i dotyk.</li><li>Tablica do rysowania: rysik, wielodotyk.</li><li>`CheckPronunciationFragment`: mikrofon.</li><li>`NoteEditorGalleryPicker` i `NoteEditorMultimediaController`: kamera, galeria.</li><li>`InitialActivity`: pamięć i uprawnienia (GrapheneOS, `MANAGE_EXTERNAL_STORAGE`).</li><li>ANR w podzielonym widoku przeglądarki.</li></ul> |

`androidTest` przypisałem tylko po nazwach plików, m.in. `DeckPickerTest`, `NoteEditorTest`, `ReviewerFragmentTest`, `PreferencesNavigationTest`, `CardBrowserDeepLinkTest`.

## Podgraf: najmniejsze pętle wokół szkieletu

**Pytanie:** przez które najmniejsze realne pętle 6 najaktywniejszych obszarów splata się w jeden cykl i co jest jego środkiem?

**Odpowiedź:** środkiem są `DeckPicker.kt`, klasy bazowe aktywności i `~.dialogs`.

**Legenda:**
- `<-->` to prawdziwa pętla dwóch plików. Etykieta `→a / ←b` podaje liczbę referencji klas w obu kierunkach.
- `-->` domyka dłuższą najmniejszą pętlę edytora (4 pliki) i nowego ekranu nauki (5 plików).
- Czerwona przerywana linia oznacza, że jeden z kierunków to pojedyncza referencja.
- Pominąłem trzy pary wzajemne tylko po zwinięciu do pakietów: `Import ↔ dialogs`, `browser ↔ dialogs`, `preferences ↔ reviewer`.

Źródło: `build/m4l2/structure-subgraph.mmd`.

```mermaid
flowchart LR
  subgraph SZK["Szkielet aplikacji (#4)"]
    AA["AnkiActivity.kt<br/>(baza wszystkich aktywności)"]
    NDA["NavigationDrawerActivity.kt<br/>(baza DeckPicker i CardBrowser)"]
    APP["AnkiDroidApp.kt"]
    HSN["HomeScreenNavigation.kt<br/>(lista zakładek)"]
  end
  subgraph LT["Lista talii (#2)"]
    DP["DeckPicker.kt"]
    DPK["~.deckpicker/*"]
  end
  subgraph LOG["Start, import, sync: logika i dane w pakiecie głównym"]
    SYNC["Sync.kt"]
    IMP["Import.kt"]
    DBC["DatabaseCheck.kt"]
    IH["IntentHandler.kt"]
    SRV["~.services/*"]
  end
  DLG["~.dialogs/*<br/>(wspólne dialogi)"]
  subgraph PK["Przeglądarka kart (#1)"]
    CB["CardBrowser.kt"]
    BR["~.browser/*"]
  end
  subgraph UST["Ustawienia (#3)"]
    PREFS["~.settings/Prefs.kt<br/>(rejestr ustawień)"]
    PREF["~.preferences/*"]
  end
  subgraph ED["Edytor notatek (#6)"]
    NE["NoteEditorFragment.kt"]
  end
  subgraph NN["Nowy ekran nauki (#5)"]
    REV["~.ui.windows.reviewer/*"]
  end

  DP <-->|"→3 / ←1"| AA
  DP <-->|"→1 / ←1"| NDA
  DP <-->|"→2 / ←3"| HSN
  DP <-->|"→3 / ←14"| SYNC
  DP <-->|"→4 / ←1"| IMP
  DP <-->|"→1 / ←2"| DBC
  DP <-->|"→58 / ←15"| DLG
  AA <-->|"→1 / ←5"| IMP
  AA <-->|"→18 / ←16"| DLG
  APP <-->|"→2 / ←2"| CB
  APP <-->|"→2 / ←2"| PREFS
  CB <-->|"→56 / ←5"| BR
  CB <-->|"→2 / ←3"| DLG
  HSN <-->|"→4 / ←1"| BR
  SYNC <-->|"→4 / ←9"| DLG
  IH <-->|"→5 / ←3"| DLG
  DPK <-->|"→1 / ←5"| PREF
  DP -->|"50"| DPK
  PREF -->|"1"| DP
  CB -->|"4"| NE
  NE -->|"1"| PREFS
  REV -->|"2"| APP
  APP -->|"2"| SRV
  SRV -->|"2"| IH
  IH -->|"2"| REV

  linkStyle 0,1,4,5,7,13,16,18,20 stroke:#d33,stroke-width:2px,stroke-dasharray:5 4
  classDef hot fill:#ffe9c7,stroke:#c77700,stroke-width:2px
  classDef up fill:#fde2e2,stroke:#b42318
  class DP,CB,NE hot
  class SYNC,IMP,DBC up
```

## Niewiadome: czego jdeps i graf Gradle nie widzą

To niewiadome w mapie, a nie „brak powiązań”. Liczniki z `grep -c` po `*/src/main` pokazują, ile miejsc jest do sprawdzenia, a nie ile jest prawdziwych powiązań.

| Ślepy punkt | Skala | Skutek |
|---|---|---|
| Typ czy wywołanie | Dotyczy każdej krawędzi jdeps. | Krawędź znaczy „referencja w bajtkodzie”. Nawet sam typ blokuje jednak wydzielenie modułu. |
| Stałe `const val` | 867 (`:AnkiDroid` 624, `:api` 107) | Wartość jest wkompilowana u wołającego, więc brakuje krawędzi do klasy deklarującej. |
| Funkcje `inline` | 56 `inline fun`, 23 `reified` | Ciało jest kopiowane do wołającego. Klasy lambd niosą `SourceFile` miejsca deklaracji funkcji (poprawione w analizie). |
| Adnotacje `SOURCE` | `@NeedsTest` ma 123 użycia i 0 w bajtkodzie (sprawdzone `javap`); `@KotlinCleanup` 39 | Znaczniki nie dają krawędzi. |
| Refleksja | `Class.forName` 2, `getDeclared*/getMethod/getField` 9, `isAccessible` 4 (razem 6 plików); importy `kotlin.reflect` 21 | Cele refleksji nie są w grafie. |
| ServiceLoader / AutoService | 1 `@AutoService` (`annotationProcessor(libs.auto.service)`) | Rejestracja przez `META-INF/services`. |
| DI i instancjonowanie przez framework | Kontenera DI nie ma, ale klasy tworzy framework: Manifest, `FragmentFactory`/`instantiate` (27 miejsc), WorkManager (2 workery). | Brak krawędzi przychodzących do komponentów. |
| AndroidManifest | 38 + 8 komponentów | Punkty wejścia wyglądają w grafie na „nieużywane”. |
| XML zasobów | 121 plików z FQCN `com.ichi2.*` (72 klasy), 19 `android:fragment=` | Widoczne są tylko layouty z view bindingiem (106 krawędzi). Preferencje, menu, style i motywy nie są widoczne. |
| JavaScript w `AnkiDroid/src/main/assets` | 6 plików `.js` (967 linii) i 2 `.html`. Po stronie Kotlina: `@JavascriptInterface` 5, `addJavascriptInterface` 7, `evaluateJavascript` 30 | Wywołania JS ↔ Kotlin są poza grafem. |
| Zewnętrzny backend `anki-backend` `0.1.77-anki26.09.4` | 1341 krawędzi styku | Logika w Ruście i jej skutki dla kolekcji są niewidoczne. |

## Ograniczenia

- **Zdjęcie jednego commita** (`main` @ `694a1ffaef`), bez historii zmian struktury. Okno 12 miesięcy dotyczy tylko artefaktu 1, z którego pochodzą liczby aktywności.
- **Tylko `src/main`** w wariancie `fullDebug`/`debug`. Testy weszły tylko jako osobna analiza testowalności. `androidTest` nie jest skompilowany, więc przypisano go po nazwach plików. Nie analizowano `buildSrc`, `lint-rules` ani `baselineprofile`.
- **jdeps nie odróżnia samego typu od wywołania w runtime.** Każda krawędź ma status unknown, a pętle mogą obejmować krawędzie, które w runtime nic nie robią.
- **Graf nie widzi:** JavaScriptu w assets, logiki zewnętrznego backendu, zależności z XML i AndroidManifest, refleksji, stałych `const`, ciał funkcji `inline` ani adnotacji `SOURCE` (sekcja „Niewiadome”). Prawdziwych powiązań może więc być więcej.
- **Klasyfikacja warstw jest heurystyczna:** nadtypy klas i użycie `Composer`. Plik z samymi funkcjami rozszerzającymi na `Fragment` trafia do „Logiki”. Z 82 krawędzi w górę 46 wychodzi z plików, które używają API UI.
- **Obszary to te same definicje co w artefakcie 1:** ścieżki przełożone na pakiety i prefiksy nazw plików. Definicje są w zmiennej `AREAS` w `build/m4l2/cycles.py`.
- **„Testy bezpośrednie” to testy, które odwołują się do klas pliku w bajtkodzie.** Nie widać testów przez `Intent`, klasę bazową ani `AllActivitiesScreenshotTest`. Pokrycia (JaCoCo) nie uruchamiano.
- **Brak diagramu SVG:** Graphviz nie jest zainstalowany (niczego nie instalowano), więc podgraf jest w Mermaid.

## Reprodukowalność

Nic nie trzeba instalować ani budować. Potrzebne są skompilowane klasy w `*/build/`, więc wcześniej nie uruchamiać `./gradlew clean`.

```bash
build/m4l2/run-jdeps.sh
```

```bash
python3 -I build/m4l2/analyze.py
```

```bash
python3 -I build/m4l2/cycles.py
```

```bash
python3 -I build/m4l2/layers.py
```

```bash
python3 -I build/m4l2/testability.py
```

```bash
python3 -I build/m4l2/subgraph.py
```

| Plik w `build/m4l2/` | Zawartość |
|---|---|
| `README.md` | Opis wszystkich plików i tabela niewiadomych |
| `summary.json`, `sccs.txt` | Liczby grafu i cykle na każdym poziomie |
| `cycles-active-areas.json` | Cykle i najmniejsze pętle dla 6 obszarów |
| `layers.json`, `layers-files.tsv` | Warstwy plików, kierunki, rejestry |
| `testability.json` | Profil zależności plików i powiązane testy |
| `structure-subgraph.mmd` | Podgraf Mermaid |
| `jdeps-*.txt` | Surowe wyjścia jdeps (`jdeps-package.txt` i `jdeps-class.txt` to przebieg zgodny z poleceniem) |
