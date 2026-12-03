---
name: blueprint
description: Tests a RAMA book's whole story plan against storytelling fundamentals before chapters are beaten and written. Reads the Concept, synopsis, outline, story bible, style guide and Author Rules (with --draft, reverse-outlines the manuscript first) and runs 31 items distilled from Alyssa Matesic's storytelling-fundamentals playlist, in six parts - premise, engine (want, stakes, obstacle), shape, conflict, how it's told (POV, structure, twists, and a suspense ledger built on the Zeigarnik effect) and package (length, series, title). Fills in each item's sentence from the files, asks a survey for the ones they don't answer, ranks the findings, and applies each change only with the author's OK. Writes the Blueprint file, which beats, structure and editor read. Runs after config and before beats; pantsers run --draft on a written draft. Usage /rama:blueprint, /rama:blueprint --draft, /rama:blueprint engine, /rama:blueprint pivot "the sister was driving".
---

# RAMA: Blueprint

Tests the whole story plan before a chapter is beaten or written. `config`
checks that the synopsis and outline exist and are complete; `blueprint`
asks whether the story in them works: is the idea a book, what does the
protagonist want and what stands in the way, where are the turns, does the
conflict escalate, whose eyes is it told through, and what keeps the reader
turning pages. Most structural rewrites trace back to five or six decisions
made before chapter one. This is where they get made on purpose.

It works from `references/blueprint-items.md`: items B1–B31, distilled from
Alyssa Matesic's 44-video storytelling-fundamentals playlist (sources in
`references/sources.md`).

Before starting, read `references/project-files.md`,
`references/survey.md` and `references/blueprint-items.md` in full.

## Where it fits

```
brainstorm → config → blueprint → beats → compose → check → editor → polish
                         ↑
     blueprint --draft (pantsers: reverse-outlines a written draft, then runs the same tests)
```

- **Plotters** run it on the outline, after `config` and before the first
  `beats`. A fix here is a line in the outline; the same fix after drafting
  is a rewrite.
- **Pantsers** write first, then run `--draft`. It reverse-outlines the
  manuscript scene by scene and runs the same tests, which catches "two
  novels in one" and a second half that drifts away from the first.

The blueprint asks each question once, for the whole book. The Editor's Desk
asks the chapter-sized version again as each chapter comes up (`S11`, `S12`,
`C10`, the `E` group), and cites the Blueprint when it does.

## Arguments

- `/rama:blueprint`: the full test on the Concept, synopsis and outline.
- `/rama:blueprint --draft`: reverse outline of the manuscript first, then
  the full test, on the book as written.
- `/rama:blueprint <part>`: one part only, where `<part>` is one of:

  | Part | Items | Asks |
  |---|---|---|
  | `premise` | B1–B5 | Is the idea a book? |
  | `engine` | B6–B9 | Want, stakes, obstacle, misbelief, agency |
  | `shape` | B10–B17 | Feeling, plot family, spine, turns, climax, clock, ending |
  | `conflict` | B18–B22 | External and internal, believable, escalating, earned |
  | `telling` | B23–B28 | POV, structure, reveals, suspense ledger, subplots |
  | `package` | B29–B31 | Length, series or standalone, title |

  A part can be combined with `--draft` (`/rama:blueprint --draft shape`).
  A one-part run updates only that part's sections of the Blueprint file.
- `/rama:blueprint pivot "<new direction>"`: for a change of direction
  mid-draft. Lists what must be planted earlier so the change doesn't read
  as a curveball (see *Pivot mode*).

No argument and a Blueprint file already exists: rerun the full test,
compare it with the last run, and say what changed.

## The working rules

1. **Find and decide.** Every finding is a question for the author. Apply
   nothing without their OK.
2. **Precedence.** A Decision in the RAMA Log, then the style guide, then
   Author Rules, then the blueprint items. Never flag what the guide
   mandates or a Decision settles. The items are an editor's advice, not a
   rule of the book.
3. **A framework is a test, not a formula.** Map the outline onto a beat
   sheet to see where it sags (B16). Never rewrite the book to fit the
   sheet.
4. **Plot is a rental car.** Don't push twists in to make the plot
   "original". The book's originality comes from its characters and voice.
   No finding asks for a twist the story doesn't need.
5. **Fill in the sentences.** Most items end in a sentence the author fills
   in (the hook, the essence sentence, the spine, the misbelief). If the
   files fill it in, write it down. If they don't, ask. If the author can't
   fill it in, that's the finding.
6. **Leave it unfinished (the Zeigarnik effect).** People remember
   unfinished tasks better than finished ones: Bluma Zeigarnik's waiters
   remembered unpaid orders and forgot them once the bill was paid. A reader
   keeps turning pages for what is still open and lets go once it closes.
   So the plan always keeps something open: an event the book counts down
   to (B15), a question each chapter leaves hanging (B27), and planted guns
   waiting to fire (B27). Close a loop only when another is already open.
   This rule runs through Part 5 and feeds `beats`.

## Step 1: Find the files

Say right away: `Blueprint · <Title> · <mode>. Reading…`

Find the project (see `project-files.md → Where the project lives`) and read:

1. **RAMA Log**: Decisions and Open Threads in full; the Project block for
   target length and Series.
2. **Concept file** (if present).
3. **Synopsis and outline**: in full, with the outline's word targets,
   Parts and Tracking tables.
4. **Story bible** and `characters/` profiles: the protagonist, the
   opposition, every POV character, and the bible's open questions.
5. **Style guide**: POV, narrator, tense, structure rules (timelines, a
   frame, alternating POV).
6. **Author Rules**.
7. **Series Bible** (book 2 onward): Threads Carried Forward.
8. **An earlier Blueprint file** (if present): the last run's sentences,
   ledger and *Kept on purpose* list.
9. **With `--draft`**: the manuscript, in full.

If there is no RAMA Log, say so and suggest `/rama:config` first. If there
is only a Concept file, run Parts 1, 2 and 6 and the parts of 3 that the
Concept's Shape line can answer, and say which items wait for an outline
(B13, B15, B16, B20, B27). If there is no outline and no manuscript, `--draft`
has nothing to read: say so and stop.

Report what you found in one block:

```
Blueprint · The Shape of the Sea · full test
Read: Concept · Outline (25 ch, 89,000 words planned) · Synopsis (in Outline) · Story Bible · Style Guide · Author Rules
Manuscript: 9 chapters drafted (not read; run --draft to test the draft)
Earlier Blueprint: none
```

## Step 2: Reverse outline (`--draft` only)

Read the manuscript scene by scene (scenes are split by the scene-break
mark). For each scene write one line:

```
| Scene | Where | POV | What happens | What changes | Leaves open | Words | Position |
|---|---|---|---|---|---|---|---|
| 5a | 5.1–5.18 | Harold | Sharp lands; Harold refuses the paper | Harold lies to Keziah for the first time | who sent Sharp? | 1,140 | 18% |
```

- *Position* is the scene's midpoint as a share of the book's words so far
  written (or of the target, if the draft is unfinished; say which).
- Then write the essence sentence (B6) for the first half of the draft and
  again for the second half. If they name different objectives, or the
  second half's conflict doesn't trace back to the first, flag **two novels
  in one** (or a second half that drifted) as a Major finding under B6.
- Compare the reverse outline with the outline, if one exists, and list the
  chapters where the draft has left it. Those are not findings in
  themselves; the draft may be right.

From here on, `--draft` runs every item on the reverse outline in place of
the outline, and cites places as `ch.para`.

## Step 3: Run the parts

Work the parts in order: **premise, engine, shape, conflict, telling,
package.** That is the order in which a fix to one part changes the parts
after it, the same logic as "story before line" in the Editor's Desk.

For every item, do what its *Test* lines say and fill in its sentence from
the files. Write the worksheets as you go; they go into the Blueprint file:

- **The sentences.** B2 hook (with its hook type), B4 why this story, B6
  essence sentence, B7 stakes (which of the three levers it uses), B8
  misbelief and the last-page change, B10 target feeling, B11 plot family,
  B14 climax, B15 central event and countdown, B17 the closing image, B18
  internal conflict, S12's central question (for B27). A blank is a finding.
- **The agency list (B9).** The five biggest turns, and who causes each.
- **The spine (B12).** The six-line spine. Mark each "because of that" that
  only comes after the one before it.
- **The plot map (B13, B14, B15, B16, B20).** Each turn with its chapter
  and its position in the book as a percentage, worked out from the
  outline's word targets (a chapter's position is the words before its
  midpoint over the total). With no targets, use chapter count, and say so.
  B16 is optional: run it when the author asks, or when the turns cluster
  or go missing, and name the framework used.
- **The conflict at 25, 50 and 75% (B20).** One line each.
- **The suspense ledger (B27).** See its format under *The Blueprint file*.
  For every chapter, what it ends on and whether that leaves a loop open.
  Then count the open loops after each chapter: a stretch where the count
  hits zero is a finding (rule 6). Every gun has a planned payoff; every
  payoff has a plant.
- **The POV plan (B23, B24).** Each POV character, their chapters, their
  share, and their arc in one line. Run the removal test on each.
- **The structure choice (B25).** Linear, preview, multiple timelines or
  skip-ahead, and the reason for it.
- **The subplot list (B28).** One line per subplot: what it does for the
  main conflict.

Items marked optional or "a prompt" (B3, B4, B16, B22) never produce a Major
finding. B22 runs only when a turn is weak: it is how a finding's
directions get built, not a test of its own.

## Step 4: Survey the unfilled sentences

Each sentence the files don't answer becomes one survey question
(`survey.md`): three answers built from the book's own characters, places
and events, plus the write-in. Ask in part order, up to four questions a
round. After a part's questions, show that part's filled-in sentences before
asking the next part's, so the author never answers more than three rounds
without seeing output.

- Recommend an answer only with a craft reason from the book.
- If the author writes in "I don't know" or can't choose, record the blank.
  That's the finding, and it ranks high: an essence sentence the author
  can't fill in will show in every chapter.
- If the author says "you decide", choose, say so in one line, and log it as
  a Decision marked `(RAMA's call)`.
- Don't ask what an earlier Blueprint or a Decision already settled.

## Step 5: The findings

Write the findings and show them in chat. IDs are `BP-` plus the item
(`BP-B20`); a second finding on the same item is `BP-B20.2`.

Grade each one:

- **Major**: it will show in most chapters, or a later fix means a rewrite
  (no objective, a loop where escalation should be, a climax someone else
  wins, a POV the plot doesn't need, a stretch with every loop closed).
- **Minor**: an editor would mark it; the book works without the fix.
- **Note**: worth knowing, not worth changing now.

Rank them in part order (premise first, package last), Major before Minor
within a part. Each finding gives the evidence (outline chapter, or
`ch.para` with `--draft`), what breaks if it's left, and two or three
concrete directions drawn from the book, built the B22 way: what would not
happen next, the first three ideas set aside, each direction with its craft
reason.

```markdown
## Findings
| ID | Sev | Where | Problem | What breaks if left | Directions | Status |
|---|---|---|---|---|---|---|
| BP-B20 | Major | ch 9, 14, 19 | The same fight with Keziah over the key, three times | The middle loops; the reader stops expecting anything new | A. Let the ch 14 fight end with Keziah taking the key · B. Bring forward the inquest (ch 21) so the fight is about testimony · C. Cut ch 19's fight and give the beat to Sharp | open |
```

Then three lines: the biggest problem, the item that would change the most
parts after it, and whether the plan is ready for `/rama:beats`.

## Step 6: Apply, with the author's OK

Go through the findings one at a time, in rank order, as surveys: the
problem in one sentence, the directions as the three options, **Keep as is**
available through the write-in. Recommend one when there's a reason.

- On a choice, draft the change at the smallest scale that works (a line in
  one outline entry, a new *Ends on:* line, a plant added to an earlier
  chapter) and show it in check's current-and-proposed format:

  ```
  BP-B20 · Outline ch 14 · The fight loops back to ch 9
  Current:  - Keziah and Harold argue over the key; she leaves.
  Proposed: - Keziah and Harold argue over the key; she takes it with her.
  ```

  Ask: **Apply / Apply with my change / Keep as is / Skip for now.** Apply
  only on **Apply**. Change only the outline entry named.
- One outline change at a time. A change to the synopsis, the story bible or
  the style guide is offered the same way, never made as a side effect.
- Log every applied change that alters the plan as a Decision.
- With `--draft`, findings change the plan, not the prose. A change to
  written chapters goes to `/rama:ripple` (one Decision carried through the
  book) or `/rama:integrate` (a rewrite from the author's answer). Offer the
  command; don't rewrite chapters here.
- **Keep as is** moves a finding to *Kept on purpose*. Later runs don't
  raise it again unless the plan around it changes.
- After a fix to an early part, recheck the later parts it touches (a new
  objective in B6 changes B12, B20 and the ledger) before moving on.

## Step 7: Write the Blueprint file and log

1. Show the Blueprint file as it will read (format below), and save it after
   the author approves as `<Title> — Blueprint.md` in the project folder. It
   replaces the previous one, carrying its *Kept on purpose* list forward. In
   a read-only claude.ai Project, write the Blueprint file, the RAMA Log and
   any changed outline in full to `/mnt/user-data/outputs/` and say which
   Project files to replace or add.
2. Ask once: **Add the ledger to Open Threads (Recommended) / Add only the
   guns / Leave Open Threads as they are.** Add the chosen items to the RAMA
   Log's **Open Threads**, each with the chapter that opens it and the
   chapter planned to pay it off, tagged `(blueprint B27)`. Skip any already
   there.
3. RAMA Log:
   - **Files** → `Blueprint: <Title> — Blueprint.md`.
   - **Decisions** → every applied plan change, and every answer that
     settled a sentence the files left open.
   - **Check History** → `<date> · blueprint <mode> · 14 findings (Major 5, Minor 7, Note 2) · 9 applied · 3 kept · 2 skipped`.

Finish with:

> Blueprint saved for *<Title>*: [A] applied, [K] kept, [S] skipped.
> Ledger: [Q] open questions, [G] guns, [O] added to Open Threads.
> Next: `/rama:beats <first chapter without beats>`. beats, structure and
> editor now read the Blueprint.

With `--draft`, the next step is the top finding's command (`ripple`,
`integrate` or `beats` for a chapter to rebuild).

## Pivot mode

`/rama:blueprint pivot "<new direction>"` is for a change of direction
partway through drafting: the villain becomes the ally, the sister was
driving, the book now ends at the trial. A change that arrives from nowhere
in the second half reads as a curveball (B19). The fix is to plant it.

1. Read as in Step 1, plus the manuscript in full if any chapters are
   written. State the change back as one precise Decision and confirm it with
   a survey: **That's it / Narrower: … / Broader: …**.
2. Rerun the items the change touches, at least B6, B12, B14, B19, B20, B26
   and B27, and show the sentences that change, old against new.
3. **The plant list.** Everything the reader must have seen before the turn
   for it to land: a breadcrumb, a motive, a skill, an object, a fear. For
   each, the earliest place it fits (an outline chapter, or `ch.para` in a
   written chapter), what to plant, and why it belongs there. Also list what
   the change orphans: guns that no longer fire, questions no longer asked.
4. Go through the plant list one at a time, as in Step 6. Plants in
   unwritten chapters go into the outline and the ledger. Plants in written
   chapters are logged as guns in the ledger and handed on.
5. Log the Decision, update the Blueprint file's sentences and ledger, and
   finish with:

> Pivot logged: "<change>". [P] plants planned ([W] in written chapters).
> Next: `/rama:ripple "<change>"` carries it through the written chapters,
> the Continuity Ledger and Open Threads.

## The Blueprint file

```markdown
# <Title> — Blueprint
*Run 2026-12-03 · full test · on the outline (25 chapters, 89,000 words planned)*

## The sentences
- **Hook (B2, plot hook).** When Harold Mace finds the key he swore he threw into the sea, …
- **Why this story (B4).** …
- **Essence (B6).** Harold wants … because …, but … is getting in the way. If he fails, …
- **Stakes (B7).** Personal connection · …
- **Misbelief (B8).** Harold believes … On the last page he sees …
- **Target feeling (B10).** Unease that settles into grief.
- **Plot family (B11).** Huddling · Overcoming the Monster, with Tragedy
- **Climax (B14).** …
- **Central event (B15).** The inquest, ch 21. The reader learns of it in ch 3.
- **Internal conflict (B18).** …
- **Central question (S12).** Will Harold tell Keziah what happened on the *Grace*?
- **Closing image (B17).** …

## The spine (B12)
Once upon a time… Every day… One day… Because of that… Because of that… Until finally…

## Plot map
| Turn | Item | Chapter | Position | Note |
|---|---|---|---|---|
| Inciting incident | B13 | 3 | 11% | |
| Midpoint | B16 | 13 | 52% | Save the Cat |
| Climax | B14 | 23 | 91% | |

Conflict at 25% · 50% · 75% (B20): … · … · …

## Suspense ledger (B27)
| # | Kind | Item | Opens | Pays off | State |
|---|---|---|---|---|---|
| SL1 | central question | Will Harold tell Keziah? | ch 2 | ch 24 | planned |
| SL2 | central event | The inquest | ch 3 | ch 21 | planned |
| SL3 | gun | The second key in the tide chest | ch 4 | ch 18 | planned |
| SL4 | handoff | Keziah on the quay; cut to Sharp | ch 7 | ch 8 | planned |

| Ch | Ends on | Loops open after |
|---|---|---|
| 1 | the lamp lit an hour early | 1 |
| 2 | Keziah's question, unanswered | 2 |

## POV plan (B23, B24)
Close third, past · Harold 70% (ch 1–25, arc: …) · Keziah 30% (even chapters from 6, arc: …)

## Structure (B25)
Linear, with a preview: the inquest opens the book, then back to March. Reason: …

## Subplots (B28)
- Keziah's brother's debts · complicates: they make the key worth stealing

## Package (B29–B31)
Length: 89,000 (adult historical, 60–90k) · Standalone with series potential · Title: kept; options …

## Reverse outline
Only with --draft: the scene table from Step 2.

## Findings
The table from Step 5, with each Status updated (`applied`, `kept`, `skipped`, `open`).

## Kept on purpose
- BP-B24 · Sharp's single POV chapter (ch 12) · the author's call, 2026-12-03
```

Ledger IDs (`SL1`, `SL2`…) are the ones `beats` names when a chapter opens or
pays off an item. Keep them stable between runs: a paid-off item keeps its
ID with State `paid off (ch 18)`, and a dropped one is marked `dropped`, not
renumbered.

## What it reads and writes

**Reads:** the RAMA Log (Decisions, Open Threads), the Concept file, the
synopsis and outline, the story bible and `characters/` profiles, the style
guide (POV, narrator, structure rules), Author Rules, the Series Bible, an
earlier Blueprint file, and with `--draft` or `pivot`, the manuscript in
full.

**Writes, only with the author's OK:**

- the Blueprint file (`<Title> — Blueprint.md`);
- Open Threads entries from the ledger;
- outline changes, proposed one at a time in check's current-and-proposed
  format;
- Decisions, logged as usual.

It never edits the manuscript. Changes to written chapters go through
`/rama:ripple` or `/rama:integrate`.

**Read by:** `beats` (each chapter names the ledger items it opens or pays
off, and what its ending leaves open), `structure` (compares the drafted
book with the plot map and ledger, and flags drift), and `editor` (cites the
Blueprint item behind a chapter finding).
