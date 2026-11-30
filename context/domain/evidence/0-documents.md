# Sources: documents

- documents: 0 requirements, 6 narrative (4 read in full or by section; 2 change.md identities), 8 reference (incl. 1 external manual and 1 diagram), 6 engineering
- **No requirements document exists** (no `prd.md`, no `context/foundation/*` content beyond a README, no spec, no user stories). The product language rests on the README, the store listing, the user manual, feature READMEs under `docs/`, and the code. Every invariant will rest on reference documents and code naming — a limitation, not a failure.

## Domain documents

| path | kind | what it is about |
| ---- | ---- | ---------------- |
| `README.md` | reference | product one-liner and feature list |
| `fastlane/metadata/android/en-US/full_description.txt`, `short_description.txt` | reference | current store listing (what the product is for, key features, opt-in data-sharing statements) |
| `docs/marketing/localized_description/marketdescription.txt` | reference | older English store description (differs from fastlane copy) |
| https://docs.ankidroid.org/ (user manual, single page with sections) | reference (external) | end-user manual: study, collection organisation, editing, sync, settings, backups |
| `docs/anki-entity-relationships.png` (+ `.mwb` source) | reference (diagram) | data-model diagram; note on it says it is incomplete |
| `docs/review_reminders/README.md` | reference / engineering | feature design doc with a glossary, functionality, persistence and alarm handling |
| `docs/multiprofile/README.md` | reference / engineering | feature design doc with a glossary, storage layout, lifecycle; states it is not the source of truth |
| `docs/analytics/README.md` | reference / engineering | what usage data is sent and when consent applies |
| `AnkiDroid/src/main/assets/changelog.html` | narrative | user-facing changelog per release (6,600 lines; newest at top, line ~464 onward) |
| `context/map/repo-map.md` (+ `context/map/evidence/`) | narrative | project map dated 2026-11-29: capabilities, risk zones, history |
| `context/changes/note-save-flow/research.md` (+ `change.md`) | narrative | research of how a note is saved from the editor down to the backend |
| `context/changes/refactor-opportunities/research.md`, `plan.md`, `plan-brief.md` (+ `change.md`, `reviews/plan-review.md`) | narrative | ranking of refactor candidates from the save-flow research and the plan for #1 |
| `AnkiDroid/src/main/java/com/ichi2/anki/backend/README.md` | engineering | layering rule between the backend facade and the app |
| `anki-common/README.md`, `common/README.md`, `common/android/README.md`, `baselineprofile/README.md`, `buildSrc/README.md` | engineering | module purpose statements |
| `docs/ankidroid/sdk-version-history.md`, `docs/development/*.md`, `docs/contributing/*.md` | engineering | platform/SDK and development notes — rules only |
| `AGENTS.md`, `AI_POLICY.md`, `CONTRIBUTING.md` | engineering | contributor/agent process rules — not product rules |
| GitHub `ankidroid/Anki-Android` issues and PRs (read-only via `gh --repo ankidroid/Anki-Android`) | narrative (external) | upstream decisions; use only to date or confirm a specific decision |

## Product goals

- `README.md:17` — "An official port of the open source [Anki](https://apps.ankiweb.net/index.html) spaced repetition flashcard system to Android. Memorize anything with AnkiDroid!"
- `fastlane/metadata/android/en-US/full_description.txt:1` — "AnkiDroid lets you learn flashcards very efficiently by showing them just before you will forget. It is fully compatible with the spaced repetition software Anki (including synchronization), which is available for Windows, Linux and macOS."
- `fastlane/metadata/android/en-US/full_description.txt:3` — "Study all sorts of things wherever and whenever you want."
- `fastlane/metadata/android/en-US/full_description.txt:5` — "Create your own flashcard decks or download free decks compiled for many languages and topics"
- `fastlane/metadata/android/en-US/full_description.txt:7` — "Add material through the desktop application Anki or directly through AnkiDroid. The application even supports adding material automatically from a dictionary!"
- `README.md:33` — "Spaced repetition (AI-optimized [FSRS algorithm](https://github.com/open-spaced-repetition))"
- `fastlane/metadata/android/en-US/full_description.txt:38` — "Opt-in synchronization uses the non-libre AnkiWeb service by default, but this can be changed in the settings"
- `fastlane/metadata/android/en-US/full_description.txt:40` — "Opt-in / off-by-default crash reporting will send data to a private / AnkiDroid open source team controlled crash reporting server if enabled."
- `fastlane/metadata/android/en-US/full_description.txt:42` — "Opt-in / off-by-default analytics will send data to Google Analytics via an an open-source implementation of the analytics API if enabled."
- No success criteria, no non-goals, no target-user statement beyond the above.

## Change goals

Not used to judge the Core.

- `context/changes/note-save-flow/change.md:12` — research of the note save path from the editor to the backend boundary.
- `context/changes/refactor-opportunities/change.md:12-16` — decide which of the documented debts to fix, in what shape and order; plan for "K1: jedno strzeżone wejście zapisu w edytorze" (`context/changes/refactor-opportunities/plan.md:1`).

## Limitations

- No requirements, no ADRs, no product glossary. Feature READMEs (review reminders, multi-profile, analytics) are the closest thing to a model; multi-profile explicitly disclaims being the source of truth (`docs/multiprofile/README.md:3-6`).
- The data-model diagram is a legacy, admittedly incomplete picture.
- The business engine is a dependency outside the repository; its own documentation (Anki desktop manual, Rust source) is not part of this inventory except where the AnkiDroid manual quotes or links it.
- `context/` narrative was written in the same course run (2026-11-29); it describes code, it does not decide product rules.
