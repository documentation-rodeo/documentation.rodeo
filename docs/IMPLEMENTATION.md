# Implementation

documentation.rodeo: a site of practical documentation advice, built on the eleventy-pamphlet template. The first content is working principles for documenting procedures without a documentation person, plus the scannable-docs rules.

## Phase Overview

| Phase | Name | Status |
|-------|------|--------|
| 0 | Foundation | 🔵 Current |
| 1 | Look and structure | Planned |
| 2 | Publish | Planned |

## Phase 0: Foundation

Template applied, tracking set up, first pages written and published.

### Completed

- [x] Repo created from eleventy-pamphlet via mimeo template manifest (2026-12-09)
- [x] Project tracking files in `docs/` (2026-12-09)
- [x] Placeholder chapters removed
- [x] First chapters in `content/chapters/`: Principles, Scannable docs, First steps, Tool directions
- [x] First steps and Tool directions marked `draft: true` (shown in dev server, left out of builds)
- [x] Content made general: no client, industry or tool references; no source attributions (DEC-002, DEC-003)
- [x] Scannable-docs skill published as raw files under `skills/scannable-docs/`
- [x] Index retitled "Documentation basics" with a one-line intro
- [x] Verified on local server, port 8086

### Open

- [x] Philip reviewed the pages
- [x] First commit (37cfbd3)
- [x] Pushed and deployed (fad16ae)

## Phase 1: Look and structure

Changes made so far:

- [x] Site named documentation.rodeo; description and author set in `metadata.js` (DEC-004)
- [x] Feed metadata reads from `metadata.js`
- [x] Measure widened from 48ch to 56ch
- [x] Fonts: Georgia (body), Gill Sans (headings); Adobe Fonts removed
- [x] List items get the same 1.6em line-height as paragraphs
- [x] Table first column no longer bold; h3/h4 restyled plain (Gill Sans, no italic, no em-dash decorations)
- [x] Before/after example panels (`.example`, `.before`, `.after`)

Still undecided:

- Home page: titled "Documentation basics" (the first set of pages); should become a site-level home as the site grows
- About page (still template text)
- Whether "chapters" is the right model, or URLs/labels should change ("Chapter N" header)
- Index TOC shows a date per chapter; may not fit reference content
- Light-mode background is warm off-white (`#fffff8`)

## Phase 2: Publish

- [x] Host: GitHub Pages via the template's workflow; deploys on push to main
- [x] Domain: https://documentation.rodeo/ serves the site
- [x] First deploy (2026-12-09): Principles, Scannable docs, skill files; drafts excluded
- netlify.toml and vercel.json from the template are unused; remove or keep
