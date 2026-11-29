---
change_id: note-save-flow
title: Zapis notatki w edytorze: od NoteEditorFragment.saveNote() do backendu Rust
status: preparing
created: 2026-11-29
updated: 2026-11-29
archived_at: null
---

## Notes

Zapis notatki w edytorze: od NoteEditorFragment.saveNote() przez NoteService i CollectionManager do Collection.addNote w libanki i granicy backendu Rust. Mapa wskazuje note-editor jako strefę ryzyka nr 3 (35,6% fixów, NoteEditorFragment.kt ma 2928 linii, niezamknięty revert image occlusion), a edytor jest osadzany w przeglądarce, reviewerze i edytorze szablonów.
