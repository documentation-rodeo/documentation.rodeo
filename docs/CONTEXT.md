---
phase: 0
phase_name: Foundation
updated: 2026-12-09
last_commit: fad16ae
last_entry: 4
---

## Current Focus

Site is live at https://documentation.rodeo/ with Principles and Scannable docs. Next is site structure.

## Active Tasks

- [ ] Decide home page framing (currently "Documentation basics")
- [ ] Decide whether "chapters" fits; About page still template text

## Blockers

None.

## Context

- Content stays general: no client, industry or tool references (DEC-002)
- Site is documentation.rodeo and meant to grow (DEC-004)
- Look stays plain: Georgia + Gill Sans, 56ch measure, no web fonts
- No bold leads, no numbering for unordered items (DEC-005)
- First steps and Tool directions are drafts: visible on `npm start`, excluded from `npm run build`
- Every push to main deploys via GitHub Pages (`.github/workflows/pages.yml`); the repo is public

## Next Session

Start Phase 1 decisions: home page, chapter model, About page.
