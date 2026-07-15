# KOS-47: Translate the repository to English

**Status:** Done (v1.7, PR #4)

## Description

The public repo should be entirely in English; development communication with Oskar stays in Czech. Same approach as KOS-29 in `borg-xs20` and KOS-28/KOS-30 in `borg-xr09`.

Scope:
- Translate README.md, CHANGELOG.md, and CLAUDE.md to English
- Translate all task files in `tasks/` (kos-40 through kos-46)
- Translate all Czech code comments in `index.html` (73 comments: studio shell, CX-4 console, XR-09 engine, CSS section headers) — comments only, no behavior changes
- Add a language policy section to CLAUDE.md: repo content in English, conversation in Czech
- Going forward, new task files and changelog entries are written in English

Technical notes:
- The instrument UI was already in English — no UI changes
- Commit messages were already in English by convention
- Verified: zero Czech diacritics left in `*.md` and `index.html` (historical snapshots in `versions/` intentionally untouched)
