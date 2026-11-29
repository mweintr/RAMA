---
name: pitch
description: Pitch materials for a RAMA book, drawn from the project files and written in the book's voice. A one-page synopsis for agents, a back-cover blurb, a logline, and suggested comparable titles, each drafted and revised with the author, saved to Title - Pitch.md. No query letter. Usage /rama:pitch, or /rama:pitch blurb for one piece.
---

# RAMA: Pitch

Writes the documents that sell the book. They come from what the book
actually is (its synopsis, outline, bible and, if it exists, its manuscript),
and they sound like it.

Before starting, read `references/project-files.md` and `references/survey.md`.

This skill does **not** write a query letter.

## Arguments

- `/rama:pitch`: all four pieces.
- `/rama:pitch synopsis` · `blurb` · `logline` · `comps`: one piece. The
  others in an existing Pitch file stay as they are.

## Step 1: Read

Say right away: `Pitch for <Title>. Reading the project…`

1. **RAMA Log**: Project, Decisions, Chapter Status (how much is written, and
   the word count).
2. **Synopsis** and **Concept**, in full.
3. **Outline**: every chapter, for the turns and the ending.
4. **Story bible** and `characters/` profiles: the protagonist's want and
   wound, the antagonist, the setting.
5. **Style guide**: register, voice, and the register samples. These set the
   pitch's voice.
6. **Manuscript**: the opening chapter in full, and the climax and ending if
   written. Lines in the pitch should sound like the book, and may borrow an
   image from it.
7. **Author Rules**: in full. Their word rules (filter words, banned names)
   hold for the pitch too. `U1` (past tense) governs the book's prose; pitch
   documents use their market convention, the present tense, unless the
   author says otherwise.
8. An existing `<Title> - Pitch.md`, if there is one.

## Step 2: Survey

Ask only what the files don't settle, in one or two batches:

- **Category and genre**, as an agent would shelve it (e.g. *upper-literary
  historical fiction / book-club historical / historical suspense*).
- **Readership**: who buys it, framed from the book's register and subject.
- **Word count to quote**: the actual count rounded, or the target if the
  book isn't finished.
- **What the blurb may reveal**: how far into the plot it goes.
- **Comps**: any titles the author already has in mind, or wants to avoid.

## Step 3: Draft

Write each piece in the book's voice, but in its own form:

**Logline.** One sentence, 35 words at most: protagonist, want, obstacle,
stakes, and the setting when it's part of the hook. Offer three versions and
let the author pick or combine.

**Synopsis (one page, for agents).** 500–600 words, present tense, third
person even if the book is in first person. Tells the whole story in order,
**including the ending**: the main turns, the climax, how it resolves, and
how the protagonist has changed. Name only the characters the story can't
do without, and set each name in capitals at its first mention. The prose
should carry some of the book's flavor, but clarity comes first.

**Back-cover blurb.** 150–200 words. Opens on the protagonist and the world,
turns on the inciting trouble, rises to the central question, and stops
without the ending. The voice should be the book's at its most inviting.
Avoid the stock blurb phrases (*in a world where*, *must confront*, *a
journey of*, *everything changes*) and the AI tells check looks for.

**Comparable titles.** Three to five, with a line each on what this book
shares with it (readership, register, subject, structure), and one
"X meets Y" line if it fits. Prefer books published in the last five years
or so, in the same category, that sold well without being outliers. **Verify
every comp with web search** (that it exists, its author, year and
category). If no web tool is available, mark each `unverified` and say so.
Never invent a title.

## Step 4: Review and save

Show the four pieces together. For each, ask: **Approve / Revise (I'll say
how) / Give me another version.** Revise until the author approves.

Save `<Title> - Pitch.md` in the project folder (outputs in a read-only
claude.ai Project):

```markdown
# <Title> - Pitch
*<Category> · <word count> words · <date>*

## Logline
…

## Synopsis
…

## Back-cover blurb
…

## Comparable titles
- *Title* by Author (year): what it shares.
```

Add one line to the RAMA Log's Decisions: `<date> · pitch · category <x>,
comps <titles>`, and the Pitch file under Files.

Finish with:

> Pitch saved to <Title> - Pitch.md: logline, synopsis ([W] words), blurb ([B] words), [C] comps (verified).
