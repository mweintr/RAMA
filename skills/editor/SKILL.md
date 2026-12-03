---
name: editor
description: The Editor's Desk for RAMA books. Reads a chapter the way a working developmental and line editor does, from a checklist distilled from the Golden Editorial and Alyssa Matesic YouTube channels. Story first (scene edges, scenes that change nothing, stakes, motivation, passive protagonist, backstory dumps and info dumps, dead time, overused twists, missing reactions, chapter endings, chapter one, and the book's ending when the final act is in scope), then character and POV, dialogue punctuation and craft, and the line notes check doesn't cover. Optional romance, omniscient and leading-women modules. compose runs it on every new chapter after check; turbo also runs it on the beats. Can run on beats before compose, and can turn the checklist into Author Rules that beats, compose, check and polish enforce. Applies each change only with the author's OK. Usage /rama:editor 5, /rama:editor 5-7 --only dialogue, /rama:editor 24-26 --only endings, /rama:editor beats 5, /rama:editor rules.
---

# RAMA: Editor's Desk

A developmental-plus-line editor's read of a chapter. `check` makes a chapter
correct against the book's own rules; `polish` makes the prose read well.
The Editor's Desk sits between them and asks what a hired editor asks: does
this scene belong, does it pull, does the reader know why she did that, and
is the dialogue punctuated and pressured the way published books are?

It works from `references/editors-checklist.md`, a checklist distilled from
seventeen craft videos on the Golden Editorial YouTube channel, with
additions from thirty-one videos on Alyssa Matesic's channel, marked (AM)
(sources in `references/sources.md`).

Before starting, read `references/project-files.md`,
`references/survey.md` and `references/editors-checklist.md` in full.

## Where it fits

```
beats → /rama:editor beats N → compose → check → /rama:editor N → polish → compile
```

`compose` runs the chapter read on every fresh chapter, right after check
(see *Called from compose*). `turbo` runs both stops on its own: beats mode
after beats, and the chapter read after check. Run it by hand on chapters
written before, on a range, or with `--only`. Running it on beats is cheap: a
scene that changes nothing is a one-line fix in the beats and a rewrite in
the manuscript.

## Arguments

- `/rama:editor 5`, `/rama:editor 5-7`, `/rama:editor all`: the chapters in
  the manuscript.
- `--only <groups>`: any of `scene` (S), `opening` (O), `pull` (P),
  `endings` (E), `twists` (T), `exposition` (N), `character` (C), `pov` (V), `dialogue` (D and X), `line`
  (L), `romance` (R), `omniscient` (M), `women` (W). Naming a conditional
  group runs it even when its condition isn't met (`--only endings` on
  chapters before the final act, `--only opening` on chapter 2); say so in
  the report. Example: `/rama:editor 24-26 --only endings`.
- `/rama:editor beats 5`: the beat list for chapter 5, before compose (see
  *Beats mode*).
- `/rama:editor rules`: offer checklist items as new Author Rules (see
  *Rules mode*).

No argument: the most recently checked chapter, and say which.

## Called from compose

`compose` runs this skill on a fresh chapter after `check`, before the author
sees it. The chapter is then in its **Chapter Doc** (`<Title> - Chapter <n>`,
or the draft file compose or turbo names), not yet in the manuscript. In that
case:

- Step 1: read the chapter in scope from the Chapter Doc. Read the manuscript
  for the chapter before it, as usual. The Check Report check just wrote
  counts as *already raised*: don't repeat its findings.
- Step 4: apply every approved change to the Chapter Doc. Don't touch the
  manuscript. A story change that needs more than a few paragraphs is noted
  as open for after compose (`/rama:integrate`), not rewritten here.
- Step 5: write the Editor Notes and Check History as usual, but don't save
  the manuscript and don't print the finish line. Hand back to compose with a
  one-line tally: findings (story / line), applied, kept, open.

## The principles it never breaks

1. **Precedence.** A Decision in the RAMA Log, then the style guide, then
   Author Rules, then this checklist. Never flag what the guide mandates or a
   Decision allows. The checklist is an editor's advice, not a rule of the
   book.
2. **Find and decide.** Every hit is a question. Before proposing any cut,
   ask "if this goes, what breaks?" and say the answer in the finding.
3. **Structure before sentences.** Story findings are settled first, so no
   one polishes a paragraph in a scene that is about to be cut.
4. **Don't duplicate RAMA.** Skip what `check` already owns: tense slips,
   continuity, dates (Timeline), repeated words within 200 words,
   sentence-opening and length runs, filter words where an Author Rule bans
   them. Skip anything marked intentional in the Check Report or in earlier
   Editor Notes.
5. **The author's voice wins.** A proposed line must pass the style guide and
   Author Rules, and sound like the book. If it can't, describe the problem
   and don't propose wording.

## Step 1: Read

Say right away: `Editor's Desk · <scope>. Reading…`

1. RAMA Log (Decisions, Continuity Ledger, Open Threads, Check History),
   the style guide in full, `Author Rules.md` in full.
2. The outline and beats for the chapters in scope, and the story bible's
   theme, characters and (if present) `characters/` profiles.
3. The chapters in scope **in full**, plus the chapter before (for P2, the
   thread pick-up) and the chapter after if it exists.
4. The latest Check Report and `<Title> - Editor Notes.md`, for findings
   already raised or kept on purpose.
5. `<Title> — Blueprint.md`, if present: its sentences (essence, stakes,
   misbelief, central question, target feeling), the POV plan and the
   suspense ledger, so a finding can be measured against the plan the
   author already approved.

Then decide which groups run:

| Group | Runs when |
|---|---|
| S scene, P pull, T twists, N exposition, C character, V POV, D dialogue punctuation, X dialogue craft, L line | always (unless `--only`) |
| O opening | chapter 1 is in scope |
| E endings | the book's last chapters are in scope: the outline's final act (the climax onward, through any epilogue). If the outline doesn't mark acts, the climax chapter and every chapter after it. In beats mode, a chapter in the outline's final act. |
| R romance | the outline, synopsis or style guide puts a romance at the center (main plot or a central subplot) |
| M omniscient | the style guide calls for an omniscient narrator. Otherwise V1 treats any narration outside the POV character as head hopping. |
| W leading women | the protagonist or a POV character is a woman |

Report it in one block:

```
Editor's Desk · Chapters 5–7
Groups: scene · pull · character · POV · dialogue · line · women
Skipped: L (filter words, owned by U2) · endings (not the final act) · romance (not central) · omniscient (close third per guide)
Style guide overrides: long paragraphs in the sermon scenes (guide §IV)
```

## Step 2: Read like an editor

Work the groups in this order: **S, O, P, E, T, N, C, V, R/M/W, then X, D,
L.** Endings, twists and exposition are story-level, so E, T and N run with
S and P, before anything at the line. For each item in the checklist, do
what its *Find* or *Check* line says. Where a check is mechanical, measure
instead of guessing:

- Search the chapter text for the patterns the checklist names (`," she`,
  `." He`, `ly `, *seemed*, *started to*, *as you know*, *mirror*, *little
  did*, emotion words, tags other than said/asked, the S13 time-skip
  patterns, V6's sentence-opening adverbs, `!`, *like a*) and count the hits.
- For S3, write the one-line scene list with its P/C/T letters.
- For S11, write the stakes sentence; for S12, the book's central question.
- For S8 and W5, write the decision list and the want sentences.
- For C10, write the five sentences for the protagonist. A blank, or a
  "feel" in sentence 3, is a finding.
- For T4, list every twist in scope beside the five overused ones; for N6,
  list each revelation with the line that follows it.
- For E2 and E8, list the twist's clues and the open conflicts, each with its
  chapter.
- For R2, list the attraction moments with their letters.
- For O1, O4 and O7, write the reader's question, "they are trying to ___",
  and the start/end sentences.

Put these worksheets in the report: they are what lets the author see the
pattern, and some (the scene list) are worth keeping.

**Citing the Blueprint.** When a Blueprint exists and a finding's item
asks the chapter-sized version of a Blueprint question, cite the Blueprint
item in the finding ("see Blueprint B20") and quote the Blueprint's sentence
when the chapter departs from it. The pairs:

| Editor item | Blueprint item |
|---|---|
| S11, C10 | B6 essence sentence |
| C2, C3 | B8 misbelief and arc |
| S8 | B9 agency |
| O6, E7 | B10 target feeling |
| R8, E3 | B16 beat-sheet map (romance) |
| E group | B17 the ending against the opening |
| V1, M1 | B23 POV choice |
| E2, T4, T5 | B26 reveal order and twists |
| S12, P1, P6 | B27 suspense ledger |
| E9 | B30 series or standalone |

A chapter that escalates nothing (it repeats an earlier fight) also cites
B20, and a chapter whose ending closes every open loop cites B27, even
though no editor item names them yet. Don't re-argue a Blueprint finding the
author kept on purpose.

Locate every finding as `ch.para` (see `project-files.md → Paragraph IDs`)
and quote the shortest span that shows it.

### Two kinds of finding

- **Story findings** (S, O, P, E, T, N, C, R, M, W, and X7): the fix changes what
  happens, when, or why. These don't get a find/replace. They get a short
  diagnosis, what breaks if left, and two or three concrete directions drawn
  from the book.
- **Line findings** (V, D, X1–X6, X12, L): a find/replace on the shortest
  span.

Grade each one:

- **Major**: a reader or agent would feel it (a scene that changes nothing,
  a head hop, a chapter that ends at rest, a comma-before-action pattern
  across the chapter).
- **Minor**: an editor would mark it; a reader would mostly slide past.
- **Note**: worth knowing, not worth changing now (a pattern to watch in
  later chapters).

## Step 3: The notes

Write `<Title> - Editor Notes.md` (it replaces the previous one, but carries
its *Kept on purpose* list forward) and show it in chat:

```markdown
# Editor Notes: Chapters 5–7 · 2026-12-01
Groups: scene · pull · character · POV · dialogue · line
Findings: 11 (Major 4 · Minor 6 · Note 1)
Counts: comma-before-action 5 · tags other than said/asked 7 · named emotions 9 · "seemed" in own POV 2 · started/began to 4

## Scene list
| Scene | Where | Decides | Jobs | Front edge | Back edge |
|---|---|---|---|---|---|
| 5a | 5.1–5.18 | refuses Harold's offer | P C | arrives at the quay ✗ | the unsigned paper ✓ |

## Story
| ID | Sev | Where | Problem | What breaks if left | Directions | Status |
|---|---|---|---|---|---|---|
| E-S1 | Major | 5.1–5.4 | Opens on the walk to the quay; the scene starts at 5.5 | Reader meets Keziah in transit, not in conflict | A. Start at 5.5 · B. Fold the walk into one clause · C. Keep, if the walk carries the dread (it doesn't yet) | open |

## Line
| ID | Sev | Where | Text | Problem | Proposed | Status |
|---|---|---|---|---|---|---|
| E-D1 | Minor | 6.12 | "Come in," she smiled. | Comma before an action | "Come in." She smiled. | open |

## Kept on purpose
- E-L7 · 7.3 · long sermon paragraph · style guide §IV
```

Then three lines: the biggest story problem, the main pattern, and whether
the chapters are ready for `/rama:polish`.

## Step 4: Fix, with the author's OK

**Story findings first**, one at a time, as a survey (`survey.md`): the
diagnosis in one sentence, the directions as the three options, **Keep as
is** available through the write-in. Recommend one when there's a reason.

- On a choice, draft the change at the smallest scale that works (often one
  added line of motivation, a cut front edge, a new last line) and show it
  as current text against proposed text. Apply only on **Apply**.
- If it changes a beat, an outline promise or a Decision, say so, log the
  Decision, and offer `/rama:ripple` for the knock-ons. If it needs a rewrite
  bigger than a few paragraphs, offer `/rama:integrate` with the author's
  answer instead of rewriting here.
- Once story findings are settled, drop any line finding inside a passage
  that was cut or rewritten.

**Then line findings**, in check's format:

```
E-D1 · 6.12 · Dialogue: comma before an action
Current:  "Come in," she smiled.
Proposed: "Come in." She smiled.
```

Ask: **Apply / Apply with my change / Keep as is / Skip for now.** Offer
**Apply all remaining of this kind** after three approvals of the same item
(the D items are often a dozen identical fixes). Change only the span.

**Keep as is** moves a finding to *Kept on purpose*. If the author keeps the
same item three or more times across a run, ask once whether it should be a
standing exception, and if so log it as a Decision so no RAMA skill raises it
again.

## Step 5: Save and log

1. Write every applied change into the manuscript. If a chapter has a
   Chapter Doc, say in one line that the Doc no longer matches the
   manuscript, which holds the final text. In a read-only claude.ai Project,
   write the full updated manuscript, Editor Notes and RAMA Log to outputs
   and say which Project files to replace.
2. Update the Editor Notes statuses (`applied`, `kept`, `skipped`).
3. RAMA Log:
   - **Check History** → `<date> · editor <scope> · 11 findings (story 4, line 7) · 8 applied · 2 kept · 1 skipped`.
   - **Decisions** → every story change that altered a beat or the
     outline, and every standing exception.
   - **Continuity Ledger** and **Open Threads** → any fact or setup a story
     change added or removed.

Finish with:

> Editor's Desk complete for <scope>: [A] applied, [K] kept, [S] skipped.
> Patterns to watch in the next chapters: <one or two>.
> Next: `/rama:polish <scope>`.

If the same pattern turned up in two or more chapters, add one line offering
`/rama:editor rules` for it.

## Beats mode

`/rama:editor beats 5` runs only the groups that work on a plan: S1–S3,
S5–S9, S11–S13, P2, P6–P7, T4–T5, C2–C5, C7 and C10, O1–O9 for chapter 1, and
E1–E10 for a chapter in the outline's final act (plus R, M or W as they
apply). Read the beats for the chapter and the chapters before it, the outline
entry and the theme. For E, also read the outline's whole final act and the
Open Threads, so E2's clues and E8's conflicts can be traced to the chapters
that set them up.

- Write the scene list from the beats, with P/C/T letters, what the
  protagonist decides, and the want and fear for each scene (C7).
- Fill in the chapter formula (P7): picks up ___, made harder by ___, ends at
  ___, still asking ___. A blank is a finding.
- Write the stakes sentence (S11) for the chapter's main scene.
- Findings are proposed beat edits, one at a time, as surveys. Apply approved
  changes to the Beats file only, and log any that change the outline as
  Decisions.

End with: `Beats ready for /rama:compose 5.`

## Rules mode

`/rama:editor rules` turns checklist items into Author Rules, so every other
RAMA skill enforces them while drafting and checking. Follow
`references/rule-candidates.md`.

1. Read `Author Rules.md` (create it from the seed in `project-files.md` if
   missing) and the current book's style guide. Drop candidates already
   covered or contradicted, and say which in one line each.
2. Ask with `AskUserQuestion`, one group at a time (Dialogue, Prose,
   Structure, Endings), `multiSelect: true`, up to four candidates per
   question. If a group has more than four, ask it in two questions. Put the
   rule text in each option's description. Endings rules go in Author Rules'
   `## Structure` section.
3. Add the chosen rules with the next `U` IDs. Show the new section as it
   will read, then write it.
4. Log it: **Decisions** → `<date> · all books · Author Rules U7–U12 added
   from the Editor's Desk checklist`.

Finish with the IDs added and: `beats, compose, check and polish now apply
these. A book can opt out of one by naming its ID in its style guide.`
