# Decisions

One heading per decision. Grep for `DEC-` to list them.

### DEC-001: Use eleventy-pamphlet as the base (2026-12-09)

**Status**: Active

**Context**: The site needs a base, but look and site structure are not decided yet.

**Decision**: Build on eleventy-pamphlet. Content goes in `content/chapters/`, one page per section, ordered by `order` front matter. Style changes are made as needed rather than up front.

**Alternatives considered**: Designing structure first; choosing another template.

**Consequences**: Some template defaults remain (About page, "Chapter N" headers, dated TOC) until structure is decided.

### DEC-002: Keep content general (2026-12-09)

**Status**: Active

**Context**: The first pages came from advice written for one organization. The repo and site will probably be public.

**Decision**: No references to the original organization, its people, its industry, or its tools. Compliance-specific material is out. Examples use generic roles and tasks.

**Alternatives considered**: Publishing the advice as a case study.

**Consequences**: Pages that only made sense for that organization were dropped (the procedure template, the open question about its previous tool).

### DEC-003: No source attributions on principles (2026-12-09)

**Status**: Active

**Context**: The draft tagged each principle by source: Philip's own or common advice.

**Decision**: Drop the tags and the sentence that explained them.

**Alternatives considered**: Keeping the tags.

**Consequences**: Principles read as the site's own advice.

### DEC-004: Site is named documentation.rodeo (2026-12-09)

**Status**: Active

**Context**: The site starts with one set of advice, but is meant to grow beyond it.

**Decision**: Site title is "documentation.rodeo"; the first pages are the first content, not the site's identity.

**Alternatives considered**: Naming the site after the first set of pages.

**Consequences**: Home page and structure should eventually frame the first pages as one section among others.

### DEC-005: No bold leads; use headings (2026-12-09)

**Status**: Active

**Context**: The draft used bold lead-ins on list items ("**Write by role, not by name.** The procedure...").

**Decision**: If it's a heading, make it a heading. Bold leads become h2s with the rest as a paragraph. Headings are unnumbered unless the order matters.

**Alternatives considered**: Bold lead plus line break.

**Consequences**: Lead fragments were turned into sentences where the heading split them (e.g. "Not the ideal version.").
