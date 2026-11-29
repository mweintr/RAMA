---
name: polish
description: Final prose polish for RAMA chapters. Runs linetriage across the scope, line-edits the chapters that need it against the style guide and Author Rules, hands check's open verify items to fact-check, then runs a humanizer pass for AI tells. Uses the installed lineedit, linetriage, fact-check and humanizer skills, skipping any that are missing. Applies each change only with the author's OK and logs the run in the RAMA Log. Usage /rama:polish 5, /rama:polish 5-7, or /rama:polish all.
---

# RAMA: Polish

The last pass on the prose, after `check`. Check makes a chapter correct;
polish makes it read well. Polish doesn't do the editing itself. It runs four
companion skills in order, feeds them the book's rules, and brings every
change they propose to the author one at a time, the way `check` does.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Companion skills

| Stage | Skill | In Claude Code / Cowork | In claude.ai |
|---|---|---|---|
| 1. Triage | linetriage | `Skill` tool: `anthropic-skills:linetriage` (or plain `linetriage`) | the **linetriage** skill |
| 2. Line edit | lineedit | `Skill` tool: `anthropic-skills:lineedit` (or plain `lineedit`) | the **lineedit** skill |
| 3. Fact-check | fact-check | `Skill` tool: `anthropic-skills:fact-check` (or plain `fact-check`) | the **fact-check** skill |
| 4. AI tells | humanizer | `Skill` tool: `humanizer:humanizer`, `anthropic-skills:humanizer` or plain `humanizer`, whichever is installed | the **humanizer** skill |

Load each skill's instructions when its stage comes, and follow them. Don't
reimplement any of them from memory. Where polish and a skill disagree,
polish wins on **how changes are applied** (one at a time, with approval, to
the manuscript); the skill wins on **what it looks for**.

If a skill is missing, say so in the pre-flight, skip its stage, and say
again in the summary which stages didn't run. If linetriage is missing but
lineedit is installed, offer to line-edit every chapter in scope instead.

## Arguments

- `/rama:polish 5`: one chapter.
- `/rama:polish 5-7`: a range.
- `/rama:polish all`: every chapter in the manuscript.

No argument: the most recently checked chapter, and say which.

## Step 1: Pre-flight

Say right away: `Polishing <scope>. Checking the project…`

1. Read the RAMA Log, the style guide in full, and `Author Rules.md` (see
   `project-files.md → Author Rules`) in full.
2. Find the chapters in scope in the manuscript.
3. Read the latest `<Title> — Check Report.md`. Note open findings in scope,
   above all those with Status `verify`. If a chapter in scope has never been
   checked, or has open Critical findings, ask: **Polish anyway / Run
   /rama:check first (Recommended).** Polish works best on correct text.
4. See which companion skills are installed.

Report it in one block:

```
Polish · Chapters 5–7
Skills: linetriage ✓ · lineedit ✓ · fact-check ✓ · humanizer ✗ (not installed; stage 4 skipped)
Rules: Style Guide + Author Rules (U1–U3; U1 overridden by the guide)
Open verify items: 3 (5.14, 6.2, 7.4)
```

### Feeding the book's rules to the skills

lineedit and linetriage find "the style guide" and "the manuscript" on their
own (any `.md` with *style* and *guide* in its name; the largest `.md`). Don't
leave that to chance. Tell each skill, before it runs:

- the canonical **style guide** and **manuscript** filenames from the RAMA
  Log;
- that **Author Rules** apply as part of the guide, ranking above it except
  where the guide overrides a rule by name, and which rules those are;
- the chapters in scope by their manuscript headings.

## Step 2: Triage

Run **linetriage** across the whole scope in one pass. Show its verdict and
scorecard as it gives them, then ask: **Line-edit the chapters it flags
(Recommended) / Let me choose the chapters / Skip the line edit.**

## Step 3: Line edit

Run **lineedit** on each chapter chosen, in order. When lineedit asks whether
to rewrite in place or produce a revision guide, answer **revision guide with
find/replace blocks**, so each change can be approved on its own.

Then bring each change to the author in check's format, numbered `L1`, `L2`…:

```
L4 · 6.12 · lineedit: filter word (U2)
Current:  She felt the cold come up through the boards.
Proposed: The cold came up through the boards.
```

Ask: **Apply / Apply with my change / Keep as is / Skip for now.** Offer
**Apply all remaining in this chapter** once the author has approved three
in a row.

- Change only the find span. Never rewrite around it.
- Every replacement must pass the style guide and the Author Rules. If one
  doesn't, fix it before showing it, or drop it and say why.
- A change that would alter a fact, a beat or a Decision isn't a line edit.
  Show it marked `(changes content)` and recommend **Keep as is**.

## Step 4: Fact-check

Collect every open `verify` item in scope from the Check Report, with its
place, quoted text and question. Before handing them over, look each one up
in the story bible's **Research** section; one that Research now backs is
`verified` without a lookup.

Hand the rest to **fact-check**, written out in the conversation as claims
(that skill needs them in chat, not in a file). For each result:

- **Confirmed** → set the Check Report Status to `verified`, and offer to add
  the fact and its source to the bible's Research section
  (`project-files.md → Research`).
- **Wrong or anachronistic** → propose a fix in the format above, numbered
  `F1`, `F2`…, with the source as the reason. Apply only with approval.
- **Unresolved** → leave it `verify` and suggest `/rama:research`.

If there are no open `verify` items, say so in one line and skip.

## Step 5: AI tells

Run **humanizer** on each chapter in scope to find AI tells: not-X-but-Y
contrasts, one-line closers, staged openers, forced triads, stacked dashes,
inflated claims, abstract emotional summary. Take its findings as proposed
changes, numbered `H1`, `H2`…, in the same format, one at a time, with
approval.

- Keep what the book means and how it sounds. humanizer's rewrites must stay
  in the book's voice and register, and pass the style guide and Author Rules.
- Don't touch what the style guide mandates, even when it looks like a tell
  (a deliberate triad in a liturgical register, say).
- Skip anything already raised and decided in Step 3.

## Step 6: Save and log

1. Write every applied change into the manuscript. If a chapter has a Chapter
   Doc recorded in the RAMA Log, say in one line that the Doc no longer
   matches the manuscript, which holds the final text. In a read-only
   claude.ai Project, write the full updated manuscript, Check Report and
   RAMA Log to outputs, and say which Project files to replace.
2. Update the Check Report: `verified` and `fixed` statuses from Step 4, and a
   `## Polish <date>` section listing every change proposed with its status
   (`applied`, `kept`, `skipped`).
3. RAMA Log:
   - **Check History** → `<date> · polish <scope> · triage: 2 of 3 need a line edit · lineedit 18 proposed, 15 applied · fact-check 3 verified, 1 fixed, 1 open · humanizer 6 applied · skipped: none`.
   - **Continuity Ledger** → any fact a fact-check correction changed.
   - **Decisions** → any change the author kept as a deliberate exception to a
     rule.

Finish with:

> Polish complete for <scope>: [A] changes applied, [K] kept, [S] skipped; [V] facts verified. [Stages skipped: humanizer (not installed).]
> Next: `/rama:compile`, or `/rama:polish <next scope>`.
