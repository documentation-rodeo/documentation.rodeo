# Phase 0: Foundation

## Entry 1: Tracking and first content (2026-12-09)

**What**: Set up project tracking and turned a private draft of documentation advice into the site's first pages. Local build only.

**Why**: Start documentation.rodeo with advice already written.

**How**:

- Removed the template's placeholder chapters
- One chapter per section of the draft, ordered by `order`
- Dropped compliance-specific material and draft-only framing
- Index retitled "Documentation basics" with a one-line intro

**Decisions**:

- DEC-001: Use eleventy-pamphlet as the base

**Files**: `content/chapters/*.md`, `content/index.md`, `docs/`

## Entry 2: Name, type and spacing (2026-12-09)

**What**: Named the site, widened the measure, switched to system fonts, fixed list spacing.

**Why**: The site is meant to grow beyond its first pages; 48ch was too narrow; the look should stay plain, not precious.

**How**:

- `metadata.js`: title, description ("Practical documentation advice"), author; feed reads from it
- `--measure` 48ch → 56ch
- Georgia (body), Gill Sans (headings); Typekit link removed; drop cap removed from index
- `p, li { line-height: 1.6em }`

**Decisions**:

- DEC-004: Site is named documentation.rodeo

**Files**: `content/_data/metadata.js`, `eleventy.config.js`, `css/style.css`, `_includes/layouts/base.njk`, `content/about.md`

## Entry 3: Headings, scannable docs, cleanup for public (2026-12-09)

**What**: Bold leads became headings; added the scannable-docs page and skill; removed anything specific to the draft's original audience.

**Why**: Headings should be headings. The repo will probably be public.

**How**:

- Bold leads → unnumbered h2s
- `skills/scannable-docs/`: SKILL.md, examples, checker, served raw via passthrough copy; checker's personal `IGNORED_MARKS` emptied
- `content/chapters/scannable-docs.md` (order 2): the rules without skill machinery; examples render live in framed Before/After panels
- h3/h4 restyled plain; table first column no longer bold; basic `pre` styling
- Procedure template and "Still open" pages removed; client, industry and tool references and principle attributions removed

**Decisions**:

- DEC-002: Keep content general
- DEC-003: No source attributions on principles
- DEC-005: No bold leads; use headings

**Files**: `content/`, `skills/`, `css/style.css`, `eleventy.config.js`

## Entry 4: Drafts and first deploy (2026-12-09)

**What**: Marked First steps and Tool directions as drafts, then pushed; the site went live at https://documentation.rodeo/.

**Why**: Those two pages aren't ready; Principles and Scannable docs are.

**How**:

- `draft: true` on both pages: shown with "(draft)" on `npm start`, excluded from builds
- Index intro no longer mentions the drafts
- Pushed 4 commits to main; the template's GitHub Pages workflow built and deployed (run 48411316417)
- Checked live: `/`, Principles, Scannable docs and `/skills/scannable-docs/` return 200; `/chapters/first-steps/` returns 404

**Files**: `content/chapters/first-steps.md`, `content/chapters/tool-directions.md`, `content/index.md`
