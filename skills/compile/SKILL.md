---
name: compile
description: Compile a RAMA manuscript into .md, .docx and .epub. Checks the manuscript is clean and complete, drafts the front and back matter with the author (dedication, epigraph, author's note, historical note, acknowledgments, About the Author), makes sure chapter-head and scene-break glyphs exist in glyphs/ (and offers to draw them if not), then builds the Word file with the manuscript-docx skill and the ebook with the manuscript-epub skill. Usage /rama:compile, or /rama:compile docx|epub|md to build one format.
---

# RAMA: Compile

Produces the book files from `<Title>.md`. The formatting itself is done by two
companion skills, **manuscript-docx** and **manuscript-epub**. RAMA prepares the
input, settles the glyphs, runs both, and checks the results.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Companion skills

| Output | Skill | In Claude Code / Cowork | In claude.ai |
|---|---|---|---|
| `.docx` | manuscript-docx | `Skill` tool: `anthropic-skills:manuscript-docx` (or plain `manuscript-docx`, whichever is installed) | invoke the **manuscript-docx** skill |
| `.epub` | manuscript-epub | `Skill` tool: `anthropic-skills:manuscript-epub` | invoke the **manuscript-epub** skill |

Load each skill's instructions and follow them for its part. They own trim,
styles, glyph placement, small caps, cover and validation. Don't reimplement
any of it here. If either skill is missing, say so and build only what you can
(`.md` always works).

## Arguments

`/rama:compile` builds all three. `/rama:compile docx`, `epub` or `md` builds
one. `/rama:compile matter` drafts the front and back matter only (Steps 1
and 2) and builds nothing. Options are passed through: `--trim 6x9`, `--no-glyphs` (draft for an
editor).

## Step 1: Pre-flight

Read the RAMA Log and the manuscript. Report, in one block:

- Chapters present versus the outline (`22 of 25`). If the book is incomplete,
  ask: **Compile what exists as a draft (Recommended) / Cancel.**
- Chapters never checked, or with open Critical findings in the Check Report.
  Ask: **Compile anyway / Run /rama:check first.**
- Format problems that would mis-set the book: a chapter heading without the
  colon split, a stray note, an HTML comment or word count, a scene-break mark
  that differs from the style guide's, text before the first heading other
  than `Title:` / `Author:` and front matter. Offer to fix each one in the
  manuscript (with approval), or work around it in the compile copy only.
- `Title:` and `Author:` lines are present. If they're missing, take them
  from the RAMA Log and confirm.
- Front matter already in the manuscript (title page wording, "To the
  Reader"). Leave it where it is and in the right form.
- **Front and back matter.** Read the RAMA Log's Front and Back Matter table
  and `<Title> - Matter.md`. If the table has no rows yet, ask which pieces
  the book needs, with two multi-select questions (recommend what the outline,
  style guide or book calls for: a historical note for a historical novel,
  say):
  - *Front matter:* **Dedication / Epigraph / Author's note**
  - *Back matter:* **Historical note / Acknowledgments / About the Author**

  Record every piece in the table as `wanted` or `not needed`. For an author's
  note, ask whether it goes front or back. Pieces marked `wanted` and not yet
  `approved` are drafted in Step 2.

## Step 2: Front and back matter

Draft each wanted piece with the author, one at a time, in this order:
dedication, epigraph, author's note, historical note, acknowledgments, About
the Author. Skip pieces already `approved`. For each, survey only what the
files don't give, draft it, show it, revise on the author's notes, and mark it
`approved` only when they say so.

- **Dedication.** Ask whom it's for, and offer three short forms in the
  book's register (*For Ruth* / *For Ruth, who knew the sea* / a line of
  the author's own). One to three lines.
- **Epigraph.** Use the author's own choice if they have one. Otherwise offer
  three candidates that fit the book's themes and period, each with its exact
  source (author, work, year). Prefer public-domain sources, check the wording
  against a reliable text with web search where you can, and say plainly that
  a quotation from a work still in copyright needs the rights holder's
  permission for publication.
- **Author's note.** What the author wants to say to the reader before or
  after the story: where the book came from, a content note, a word on
  language. Survey for its purpose, then draft 150–500 words in the author's
  voice, not the narrator's.
- **Historical note.** Built from the story bible's Research section and the
  RAMA Log's Decisions: what is history, what is invented, and each
  deliberate departure from the record (the Decisions marked as departures).
  Show the list of facts and departures first, ask which to include, then
  draft 300–1,000 words.
- **Acknowledgments.** Ask whom to thank (people, institutions, sources) and
  in what tone. Draft from the author's list only. Never invent a person.
- **About the Author.** Ask for the facts (where they live, other books,
  relevant background, website). Draft 50–150 words in the third person,
  from those facts only.

All of them follow the Author Rules' word rules (filter words, banned names).
The narrative-tense rule doesn't bind a dedication or a note in the author's
own voice.

Save the approved pieces to `<Title> - Matter.md`:

```markdown
# <Title> - Matter

## Front

### Dedication
For Ruth, who knew the sea.

### Epigraph
> They that go down to the sea in ships…
> — Psalm 107:23 (King James Version)

## Back

### Historical Note
…

### About the Author
…
```

Update the table in the RAMA Log (`drafted`, `approved`, placement) after
each piece. In a read-only claude.ai Project, write the Matter file and RAMA
Log to outputs and say which Project files to add or replace.

## Step 3: Glyphs

Look in `glyphs/` in the project folder (and any glyph folder the RAMA Log
names) for:

- a **chapter head**: a file whose name contains `chapter` (e.g. `Chapter_head.png`)
- a **scene divider**: a file whose name contains `divider` (e.g. `divider.png`;
  per-break variants like `dividerPOL.png` are fine)

**Both present** → show their names and use them. **Either missing** → ask with
a survey:

> No [chapter-head / divider] glyph in `glyphs/`. What should compile do?
> - **Draw a set for this book (Recommended)**: I'll show you a contact sheet of motifs.
> - **I'll supply art**: I'll wait for you to add files to `glyphs/`.
> - **Compile with text markers**: `* * *` stays as text (fine for an editor's draft).

To draw a set, use manuscript-docx's glyph generator (its `scripts/make_glyph.py`
and `references/glyphs.md`):

1. Render the contact sheet of all motifs and show it.
2. Survey: offer three motifs **chosen for this book**, reading the style guide's
   tone and the story bible's images and objects. (A sea book might get
   `wave`, `key` or `asterism`; a book that wants to feel like an old volume,
   `triple`.) Do this once for the chapter head and once for the divider.
   The author can write in another motif or `rule`.
3. Draw the two chosen glyphs into `glyphs/` as `Chapter_head.png` and
   `divider.png`, show them, and confirm.
4. Record the glyph choice in the RAMA Log under Project.

In a read-only claude.ai Project, draw into `/mnt/user-data/outputs/glyphs/`
and tell the author to add the two PNGs to the Project for next time.

## Step 4: Build

Output folder: `build/` in the project folder (Code), or
`/mnt/user-data/outputs/` (claude.ai). File stem: the book title,
e.g. `The Shape of the Sea`.

1. **.md**: write `build/<Title>.md`: the manuscript exactly as compiled
   (front matter included, nothing RAMA-internal). This is the clean
   distributable Markdown. Set the approved pieces from `<Title> - Matter.md`
   into this build copy only, never into the manuscript itself:
   - **Front** pieces go after the `Title:` / `Author:` lines and before the
     first Part or chapter heading, in the order dedication, epigraph,
     author's note. The dedication and epigraph are set as Centered Text and
     Quoted Text without a heading; an author's note gets a level-2 heading
     (`## Author's Note`).
   - **Back** pieces go after the last chapter, each under its own level-2
     heading, in the order author's note (if placed at the back), historical
     note, acknowledgments, About the Author.
   - Check with manuscript-docx's dry run (below) that the matter sets as
     intended and isn't counted or numbered as chapters. Fix any bad call with
     that skill's options, as it describes.
2. **.docx**: run manuscript-docx on `build/<Title>.md`:
   - Settle **trim** with a survey (**US Letter for an editor / 6x9 / 7x10**),
     unless the RAMA Log already records one or the author passed `--trim`.
     Record the answer.
   - Pass `--glyph-dir glyphs` (or `--no-glyphs`).
   - Do the **dry run first** and read the report. Check the chapter count
     against Step 1, and that every divider and every Quoted Text call is
     right (epigraphs, letters, Scripture). Fix bad calls with `--quote` /
     `--no-quote`, as that skill describes, not by editing the .docx.
   - Note: every heading becomes a chapter section in the .docx, so Part
     headings set as their own section. Confirm with the author that this is
     wanted the first time. If not, record the alternative in the RAMA Log.
   - Convert, render a few pages and look at them, as that skill directs.
3. **.epub**: run manuscript-epub on the **.docx just built** (its preferred
   input, which keeps the small caps and glyphs). Make sure the front and back
   matter come through in the right places for an ebook (that skill keeps the
   front matter that belongs there; About the Author and acknowledgments at
   the back). It will ask for a cover.
   If the author has none, build the interior-only draft it offers and say
   clearly that the file can't be uploaded to a store without one.

## Step 5: Report

```
Compiled The Shape of the Sea · 25 chapters · 89,240 words
  build/The Shape of the Sea.md
  build/The Shape of the Sea.docx   6x9 · glyphs: Chapter_head.png, divider.png · 25/25 recto
  build/The Shape of the Sea.epub   EPUBCheck: pass · cover: yes
  Matter: dedication, epigraph · historical note, acknowledgments, About the Author
```

Give any warnings from either skill in one line each. Add to the RAMA Log:
`<date> · compiled <formats> · <chapters> ch · <words> words`.
