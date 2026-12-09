---
title: Scannable docs
order: 2
---

A reader should find any fact in a few seconds, and nothing on the page should be filler. Form follows the shape of the content: data goes in tables, discrete items in lists, reasoning in short paragraphs.

These rules are for specs, schemas, READMEs, project notes, reference notes, comparisons, and how-tos. They are not for writing that has its own voice: essays, personal notes, narrative memos, or letters.

## Choosing the form

| Content | Form | Test |
|:--------|:-----|:-----|
| Items that share attributes: fields, options, commands, comparisons | Table | Can you name the columns? |
| Discrete items with nothing in common to tabulate: caveats, open items | Bulleted list | Would they read naturally as a list aloud? |
| Steps where order matters | Numbered list | Does step 3 fail if done before step 2? |
| Context, reasoning, transitions | Paragraph of 1–3 short sentences | Does each sentence depend on the one before? |
| Flow, dependency, hierarchy | Diagram, top-down | Are there arrows in your head? |
| Exact syntax someone will copy | Code block | Would anyone paste it? |

When content fits two forms, prefer the denser one that still reads without effort. Three trivial label-value bullets are a sentence, not a table.

## Tables

- Left-align every column.
- Make the first column the key (name, term, field), and put rows in a meaningful order: by sequence, by importance, or alphabetical.
- Use descriptive nouns for column headers: "Command", not "Syntax"; "Meaning", not "Info".
- Make every cell carry information. Drop a column that is mostly blank, a dash, or a restatement of the first column.
- Keep cells to phrases. A cell that needs two sentences means the content wants prose or its own section.
- Split a table past about 12 rows, or one that mixes kinds of rows, into several tables under subheadings. Parallel tables use identical headers.
- Set identifiers, paths, and values in code style. Don't bold anything inside cells.

## Lists

- Use parallel grammar: every item starts the same way (all verbs, or all nouns).
- Nest one level at most. Deeper nesting is a table or a new section.
- Don't start an item with a bold label ("**Speed:** fast"). If items have labels, they have attributes: make a table. Otherwise write the item as a plain sentence.

## Headings

- Don't skip levels: a second-level heading is followed by a third-level one, never a fourth.
- Don't use a wrapper heading with only one child. Remove the intermediate level.
- Give parallel sections the same heading level and the same internal structure.
- Name the content with a noun phrase: "Dates", "Layer types", "Open decisions". Not "Overview", "Details", or "Key takeaways".
- Don't let a bold line stand in for a heading ("**Usage:**" alone on a line). Use a real heading, or fold it into the sentence that follows.

## Prose

- Write short sentences, one idea each.
- Describe mechanisms and measurable facts, not quality: what it does, not how impressive it is.
- Use the same term for the same thing everywhere. Define a term once, at first use.
- Skip the opening paragraph that restates the title, and the closing summary. The document is the summary.
- Cut signposting ("It's worth noting", "Let's look at"), stacked hedges ("may potentially"), and rhythm triplets ("fast, simple, and reliable") unless each item is measured.
- Avoid jargon: leverage, utilize, robust, seamless, powerful, elegant, sophisticated, innovative, comprehensive.
- Don't string three clauses together with dashes; split them into sentences.

## Diagrams

- Draw pipelines, data flow, and relationships as boxes and arrows, top-down.
- Label an arrow with the relation's name when it isn't obvious.
- Keep a diagram under about 20 lines. A larger one is two diagrams.

## Code and examples

- Turn several commands into a table: Task, Command, Result.
- Keep a full example whole when it is the substance, such as a complete schema record. Don't trim it to fit a table.
- Use one code block per language per example, with the language labeled.

## Docs about a codebase

- Open with one paragraph on what it does and for whom.
- Mention supporting files (sample data, fixtures) in context, not as top-level sections.

## Restyling

Restyling changes form, not facts. Don't drop information to make a table fit; add a column or a section.

Project conventions win where they conflict with these rules: a repo's own style guide, a site's link rules, a house diagram direction.

## Examples

### Bold-label bullets to a table

<div class="example">
<div class="before">

- **Plain scrolling:** 60 to 75 characters per line, 18 to 20px type
- **Short pages:** one chapter per page
- **Saved position:** scroll offset per chapter in localStorage

</div>
<div class="after">

| Technique | Setting |
|:----------|:--------|
| Plain scrolling | 60–75 characters per line, 18–20px type |
| Short pages | One chapter per page |
| Saved position | Scroll offset per chapter in `localStorage` |

</div>
</div>

### Trivial bullets to a sentence

<div class="example">
<div class="before">

#### Dependencies

- **Runtime**: Node.js (built-in modules only)
- **Modules**: `fs`, `path`
- **External**: None

</div>
<div class="after">

#### Dependencies

Plain Node.js with no external dependencies; uses only the built-in `fs` and `path` modules.

</div>
</div>

### Repeated code blocks to a task table

<div class="example">
<div class="before">

#### Generate the report

```bash
node analyze-history.js history.txt
```

#### Find Docker usage

```bash
node query-history.js history.txt search "docker"
```

</div>
<div class="after">

| Task | Command | Result |
|:-----|:--------|:-------|
| Generate the report | `node analyze-history.js history.txt` | Writes `history-analysis.md` |
| Find Docker usage | `node query-history.js history.txt search "docker"` | Lists every command containing "docker" |

</div>
</div>

### Decisions as a table

<div class="example">
<div class="before">

- **Record types:** one `event` type with a `kind` field, because evidence and narratives share date handling.
- **Relations:** top-level properties, because Obsidian only tracks top-level wikilinks.

</div>
<div class="after">

| Decision | Choice | Reason |
|:---------|:-------|:-------|
| Record types | One `event` type with a `kind` field | Evidence and narratives share date handling |
| Relations | Top-level properties, one per type | Obsidian tracks wikilinks only in top-level properties |

</div>
</div>

### Step list to a diagram

<div class="example">
<div class="before">

1. Notes are read by the build script
2. The script validates them
3. It writes derived fields back
4. It emits JSON for the site and the Base reads the notes

</div>
<div class="after">

```
      notes (Markdown + frontmatter)
                  │
                  ▼
       build script: validate
                  │
                  ▼
   build script: write derived fields
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   Obsidian Base       events.json → site
```

</div>
</div>


## The skill version

The same rules are packaged as an agent skill that an AI coding agent can load: [`SKILL.md`](/skills/scannable-docs/SKILL.md), with [before-and-after examples](/skills/scannable-docs/references/examples.md) and a [checker script](/skills/scannable-docs/scripts/scannable_check.py) that reports bold-label bullets, pseudo-headings, unaligned tables, skipped heading levels, emoji, and jargon in a Markdown file.

Adapted from [Technical Documentation Principles](https://gist.github.com/pborenstein/80b6e1a9011b4a02ad13dfbc06874141).
