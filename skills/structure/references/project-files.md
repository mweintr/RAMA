# RAMA project files

Every RAMA skill works from the same small set of files. This page says what
they are, how to find them, and how to write back to them. Read it before you
touch a project.

## Where the project lives

Look in this order and use the first place that has project files:

1. The folder the author named in the request.
2. The current working directory (Claude Code / Cowork).
3. `/mnt/project/` (a claude.ai Project), then `/mnt/user-data/uploads/`.

**Read-only projects.** Files in a claude.ai Project (`/mnt/project/`) cannot
be changed in place. When a skill needs to update one of them, write the full
updated file to `/mnt/user-data/outputs/` under **the same filename**. Then tell
the author which Project file to replace, one line per file. Never hand over a
partial file as a "patch": the author replaces the whole file.

## The files

`<Title>` is the book title exactly as the author writes it (e.g. *The Shape of
the Sea*). Filenames vary between books, so match on the role word and don't
require the exact punctuation. `The Shape of the Sea — Outline.md`,
`The Shape of the Sea - Outline.md` and `Outline.md` are all the outline. When
two files could fill the same role, ask which one is canonical, and record the
answer in the RAMA Log.

| Role | Typical name | Required | Notes |
|---|---|---|---|
| Synopsis | `<Title> — Synopsis.md` | yes | 500–750 words. Often **not a separate file**: look for a `## Synopsis` section in the outline or the story bible first. |
| Outline | `<Title> — Outline.md` | yes | Full chapter outline. Each chapter is a heading (`### Chapter V. In Which…`) with its beats, notes and tracking underneath. |
| Style guide | `<Title> Style Guide.md` | yes | Language, POV, voice, banned constructions, chapter-head form, section-break mark, revision checklist. **This document governs the prose.** |
| Story bible | `<Title> — Story Bible.md` | if series or complex | Characters, setting, timeline, mythology, open questions. |
| Manuscript | `<Title>.md` | once writing starts | **One file** holding every written chapter in order. RAMA's compose skill adds to it. |
| Beats | `<Title> — Beats.md` | created by beats | One section per chapter: `## Chapter 5 — <chapter head>`. |
| RAMA Log | `<Title> — RAMA Log.md` | created by config | Project state and RAMA's memory (see below). |
| Chapter Docs | `<Title> - Chapter <n>` | created by compose | One Claude Doc per composed chapter, the working copy compose drafts in and check fixes. The manuscript holds the final text. The RAMA Log records each Doc's link. |
| Glyphs | `glyphs/` folder | for compile | `Chapter_head.png`, `divider.png` (optional per-break `divider<TAG>.png`). |
| Characters | `characters/<Name>.md` | optional | Deep profiles from `character-interview`. |
| Corrections | `<Title> — Corrections.md` | optional | Queue used by `corrections`. |
| Concept | `<Title> — Concept.md` | created by brainstorm | The approved story concept a new book starts from. `config` builds the synopsis from it; once the synopsis exists, the synopsis wins. |
| Blueprint | `<Title> — Blueprint.md` | optional, created by blueprint | The whole-book story plan tested against storytelling fundamentals: the filled-in sentences (hook, essence, spine), the plot map with turn positions as percentages, the suspense ledger (open questions and planted guns, IDs `SL1`, `SL2`…, each with its planned payoff), the POV plan, the structure choice, and the findings with their outcomes. `beats`, `structure` and `editor` read it. |
| Author Rules | `Author Rules.md` | optional, created by config | Rules for **every book the author writes** (tense, banned words, banned character names). Rule IDs `U1`, `U2`…. See *Author Rules* below. |
| Research | `## Research` section in the story bible | created by research | Sourced, dated facts about the period, place, trades and objects the book needs. Entry IDs `R1`, `R2`…. See *Research* below. |
| Series Bible | `<Series> - Series Bible.md` | book 2 onward, created by config | What earlier books in the series established: characters, continuity, threads carried forward, Author Rules. See *Series* below. |
| Matter | `<Title> - Matter.md` | created by compile | Front and back matter (dedication, epigraph, author's note, historical note, acknowledgments, About the Author). Kept out of the manuscript so chapter numbering never shifts; compile sets it into the .docx and .epub. |
| Editor Notes | `<Title> - Editor Notes.md` | created by editor | The Editor's Desk findings (story and line), its scene list worksheets, and a *Kept on purpose* list later runs respect. compose and turbo write it on every new chapter. |
| Structure Report | `<Title> - Structure Report.md` | created by structure | Whole-book report; the interactive version is published as an artifact. |
| Pitch | `<Title> - Pitch.md` | created by pitch | Synopsis for agents, back-cover blurb, logline, comparable titles. |

## Author Rules

`Author Rules.md` holds the rules that apply to **every book the author
writes**. It is not tied to one title, so look for it in the project folder
first, then in the folder above it (Claude Code / Cowork, where an author
keeps one copy for all their books), then at the path the RAMA Log records.
In claude.ai, the author adds the same file to every book's Project.

Each rule has an ID (`U1`, `U2`…) so findings can cite it. `config` creates
the file from this seed when it is missing, then interviews the author for
more:

```markdown
# Author Rules

Rules for every book I write. They sit above any single book's style guide,
unless that guide explicitly overrides one by its ID ("Overrides U1: this book
is told in present tense").

## Prose
- **U1 · Past tense.** Narrative prose is in the past tense unless the book's
  style guide or the author says otherwise.
- **U2 · No filter words.** Don't filter the scene through a character's
  perception: give the thing perceived, not the act of perceiving. Banned as
  filters in narration: saw, heard, felt, noticed, realized, watched, smelled,
  tasted, sensed, wondered, knew, thought, could see, could hear.
  ("She heard the gate bang" → "The gate banged.") Dialogue is exempt.

## Names
- **U3 · Banned character names.** Never give a character any of these names,
  as a first name, surname or nickname, or an obvious respelling of one:
  Elara, Alara, Volkov, Priya.
```

**Precedence for the prose**, highest first:

1. A Decision in the RAMA Log that names the Author Rule it sets aside.
2. A line in the book's style guide that explicitly overrides an Author Rule
   (by ID or by naming the rule).
3. Author Rules.
4. The rest of the style guide.

`U1` governs the book's narrative prose (the manuscript). Market documents
such as a synopsis or blurb follow their own conventions (see `pitch`).

## Research

`/rama:research` adds a `## Research` section to the end of the story bible
(creating the bible if the book has none). Entries are grouped by topic, and
each fact carries its source and the date it was checked:

```markdown
## Research

### Lighthouse keeping on the Maine coast, 1880s
*Researched 2026-11-29 for ch 5, 7.*
- **R1** · Keepers trimmed wicks and logged the light at set watches through
  the night. — *Source:* U.S. Lighthouse Board, *Instructions to Light-Keepers*
  (1881), §12; https://… · checked 2026-11-29 · **confirmed** (2 sources)
- **R2** · … · **single source** / **disputed** (sources disagree: …)
```

Every entry is a fact the book can rely on, stated plainly, with dates checked
against the book's own period. `beats` and `check` read this section, and
`check` treats a fact Research confirms as verified.

## Series

For book 2 onward, the RAMA Log's **Series** section names the series, this
book's place in it, and where the previous book's files are. `config` builds
`<Series> - Series Bible.md` from the earlier books:

```markdown
# The Keeper's Light - Series Bible

## Books
| # | Title | Files | Imported |
|---|---|---|---|
| 1 | The Shape of the Sea | ../The Shape of the Sea/ | 2026-11-29 |

## Author Rules
Copied from `Author Rules.md` on 2026-11-29. The Author Rules file is canonical.

## Characters
### Harold Mace
Profile from book 1 (`characters/Harold Mace.md`), then what changed by its end:
- B1 ch 25 · lost the sight of his left eye.

## Continuity
### Book 1: The Shape of the Sea
- B1 ch 3 · the shed door opens seaward, latch on the outside.

## Threads Carried Forward
- B1 ch 12 · who sent the second key? · open
```

Earlier books are cited as `B1 ch 3`. `beats`, `compose` and `check` read the
Series Bible, and `check` flags a contradiction with it as continuity (`K`).

Other `.md` files in the folder (old style guides, research notes, sample
chapters, earlier drafts) are **reference material**. Read them when they are
relevant, but never treat them as canonical unless the RAMA Log says so.

## Chapter numbering

Authors call chapters by **ordinal number**: `5` means the fifth chapter in the
outline, counting continuously through Parts and whatever the numbering style
(`Chapter V`, `Chapter Five`, `5`). Prologue/epilogue: ask how to number them
the first time, then record the rule in the RAMA Log.

Accept `5`, `V`, `ch5`, `chapter 5`. A range is `5-7`. `all` means every chapter
in the manuscript.

## The manuscript format

The manuscript is a single Markdown file in the shape the compile step
(`manuscript-docx`) expects:

```markdown
Title: The Shape of the Sea
Author: Michael Weintraub

# Part One: The Letter and the Rescue

## Chapter I: In Which a Key Falls upon My Table

First paragraph…

* * *

Next scene…
```

- **Every chapter is a level-2 heading** with the form `## <Designation>: <Chapter head>`.
  The designation (`Chapter I`, `Chapter One`, `Chapter 1`) and the chapter-head
  style follow the style guide. The colon splits the designation from the
  chapter head in the .docx, so use a colon even when the style guide prints a
  period (`CHAPTER VII. In Which…`), and record that choice in the RAMA Log.
- Part headings, if the book has Parts, are level-1 (`# Part One: …`) and sit
  directly before the first chapter of the Part. Frame passages and other text
  that opens a Part go under the Part heading, before the chapter heading.
- A scene break is the mark the style guide names (default `* * *`) alone on a
  line. The first scene of a chapter takes no break.
- Epigraphs and quoted documents (letters, notices, Scripture) go in
  `> blockquote` so they set as Quoted Text.
- No word counts, notes, beats, logs or HTML comments in the manuscript. It
  must compile as-is at any moment.

When you find a chapter in the manuscript, match the heading text, and use the
chapter's position among the level-2 headings as its number.

### Paragraph IDs

Findings and corrections cite places as `ch.para`, e.g. `5.12`. The chapter
is the ordinal number. Paragraphs are the blank-line-separated blocks after
the chapter heading, counted from 1. Skip headings and scene-break lines, and
count each blockquote (an epigraph, a letter) as a paragraph. Text that opens a
Part, before its first chapter, is cited `P2.3` (Part 2, paragraph 3). The
`corrections` skill's review PDF numbers paragraphs exactly this way, so IDs
match between a check report and a printed review copy.

## The RAMA Log

`<Title> — RAMA Log.md` is RAMA's memory. Every skill reads it first and updates
it last. Keep it short and factual. Sections, in order:

```markdown
# <Title> — RAMA Log

## Project
- Title / Author
- Files: role → filename, one per line (canonical choices), including
  Author Rules (path, or `none`)
- Chapter heading form: `## Chapter I: In Which…` (roman / words / digits)
- Part headings: yes/no and form
- Scene break mark: `* * *`
- Target length: total words; per-chapter targets if the outline gives them
- Platform notes (e.g. claude.ai Project, read-only files)

## Series
Only if the book is part of a series:
- Series: <Series> · book N of M (M may be `?`)
- Previous book: its folder path (Claude Code / Cowork) or its Project name (claude.ai)
- Series Bible: `<Series> - Series Bible.md` · last imported <date>

## Decisions
Dated one-liners for every answer the author gave in a survey that changes
the book: `2026-11-16 · ch 5 · Sharp learns of the key from Keziah, not Harold.`
Decisions here override the outline and story bible until those files are
updated, and every skill must respect them.

## Chapter Status
| # | Chapter head | Beats | Draft | Words | Last check | Doc |
|---|---|---|---|---|---|---|

## Continuity Ledger
Concrete facts established in the written text that later chapters must keep:
`ch 3 · the shed door opens seaward, latch on the outside.` Add to it every
time a chapter is composed or a fix is applied.

## Open Threads
Promises, setups and questions the text has raised and not yet paid off,
with the chapter that raised them and the chapter the outline pays them off in.
`blueprint` adds its suspense-ledger items here, tagged `(blueprint B27)`.

## Names
Every name RAMA invented (a minor character, a boat, a street, an inn), with
the chapter and the skill: `ch 5 · Ruth · Sharp's skiff · compose`. `check`
reads this list against the Author Rules' banned names and for clashes
(two names too alike to tell apart). Names the author supplied don't go here.

## Front and Back Matter
| Piece | Wanted | Placement | Status |
|---|---|---|---|
| Dedication | yes | front | approved 2026-12-02 |
| Historical note | yes | back | drafted |

Kept in `<Title> - Matter.md`. Status is `wanted`, `drafted`, `approved` or
`not needed`. Written by `compile`.

## Check History
`2026-11-20 · check 5-7 · 14 findings, 12 fixed, 2 kept as intentional.`
`blueprint`, `editor`, `polish` and `ripple` log here too.
```

## Writing back

- Change only what the skill is responsible for. Never rewrite the author's
  outline, style guide or bible as a side effect. When a survey answer
  contradicts one of them, log it under **Decisions** and offer to update the
  source file, one change at a time.
- Keep the author's filenames, headings and formatting conventions.
- After a write in a writable folder, say which files changed in one line.
