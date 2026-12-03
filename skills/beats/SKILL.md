---
name: beats
description: Create the story beats for one chapter of a RAMA book. Reads the outline entry, synopsis, story bible (with its Research section), style guide, Author Rules, Series Bible, Blueprint, the RAMA Log and every chapter already written, asks the author survey questions about anything unresolved, then writes a numbered beat list and saves it to the Beats file, with the option to go straight on to compose. Usage /rama:beats 5 (beats for the fifth chapter). Run before /rama:compose.
---

# RAMA: Beats

Turns the outline's entry for one chapter into a scene-by-scene beat list,
built on what the written chapters actually established, not just what the
outline planned.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Arguments

`/rama:beats <n>`, where `<n>` is the chapter's ordinal number (see
`project-files.md → Chapter numbering`). With no number, use the first chapter
that has no beats in the RAMA Log's Chapter Status table, and say which one you
chose.

If no RAMA Log exists, say so and suggest `/rama:config` first. If the author
wants to go ahead anyway, work from the files you can find.

## Step 1: Read

Say right away: `Building beats for Chapter <n>: <chapter head>. Reading…`

Then read, in order:

1. **RAMA Log**: in full, especially the Decisions, Continuity Ledger and
   Open Threads.
2. **Outline**: the whole entry for chapter `n`, the entries for `n−1` and
   `n+1`, the Part overview this chapter sits in, and any Tracking tables that
   mention it (calendar, objects, evasions, custody).
3. **Synopsis**: in full.
4. **Story bible**: characters and places that appear in this chapter, the
   timeline around its dates, and its Open questions. Read its **Research**
   section for every topic this chapter touches (trades, objects, places,
   customs), and build beats on those facts.
5. **Style guide**: POV, tense, register, structure and pacing rules,
   chapter-length and chapter-ending rules.
6. **Author Rules** (if present): in full. They rank above the style guide
   unless the guide overrides one by name (`project-files.md → Author Rules`).
   Note the banned names.
7. **Series Bible** (book 2 onward): characters who appear in this chapter,
   Continuity lines about them and the places used, and Threads Carried
   Forward.
8. **Manuscript**: the **full text of chapter `n−1`**, and of `n−2` if the two
   are in one continuous sequence. For earlier chapters, read the opening and
   closing pages, and search for every character, object and place this
   chapter will use, reading each passage where it last appeared. If chapter
   `n` itself already exists, read it too and ask whether to re-beat it.
9. **Beats file**: earlier chapters' beats, so the structure doesn't repeat
   itself.
10. **Blueprint** (`<Title> — Blueprint.md`, if present): the essence
    sentence, the plot map, the POV plan and the suspense ledger (B27). Find
    every ledger item (`SL1`, `SL2`…) this chapter is planned to open or pay
    off, the guns already planted that are still waiting, and the chapter's
    line in the ledger's *Ends on* table. A Decision or a change to the
    outline made since the Blueprint ran wins over it.

If earlier chapters are missing (beats for 5 with only 1–3 written), say so,
and work from the outline for the gap. Mark any beat that depends on the
unwritten chapter with `[DEPENDS ON CH 4]`.

## Step 2: Find what is unresolved

Before writing beats, list for yourself what the files don't settle for this
chapter:

- Outline beats the written chapters have since overtaken (a character who
  already knows something the outline has them learn here, or an object
  already moved).
- Open Threads due in this chapter or earlier and not yet paid off.
- Decisions the outline left open for this chapter ("decide in drafting").
- Choices with more than one good answer: whose scene opens the chapter,
  what's dramatized versus summarized, what's held back, how it ends.
- Facts the beats need that no file states (a date, a distance, a name).
  If the chapter rests on period, place or trade facts that neither the
  bible's Research section nor any other file covers, suggest
  `/rama:research <n>` in one line. Don't block on it.
- Series threads (Threads Carried Forward) that this chapter could touch, and
  anything the outline plans that contradicts an earlier book.
- With a Blueprint: a ledger item due here that the outline entry doesn't
  pay off, a chapter whose ending would close every loop still open (the
  Zeigarnik rule: close a loop only when another is already open), or beats
  that break the POV plan.

## Step 3: Survey

Ask about the items from Step 2 that change the shape of the chapter, using
the survey method (three grounded options plus a write-in, up to four per
batch, at most three batches). Recommend when the written text or the style
guide points one way. Items that won't change the beats can wait for
`compose`. Note them for it.

If nothing is unresolved, say so in one line and skip the survey.

## Step 4: Write the beats

Write the beats as a numbered list, grouped by scene:

```markdown
## Chapter 5: In Which a Gentleman Comes Across the Bay

*Target ~3,600 words · Register: Dignity → Dread · POV: Harold, retrospective · Moon: two days before full*

**Function.** One or two sentences: what this chapter does for the book, and
what the reader knows at its end that they didn't at its start.

### Scene 1: The landing (≈900 words)
1. Sharp's skiff grounds below the station at the slack before the flood. Harold
   sees the boots first. *(Outline beat 1)*
2. …

### Scene 2: … (≈1,200 words)
…

**Ends on:** the concrete image the chapter closes with.

**Carry-forward**
- Continuity: facts this chapter will establish (for the Ledger).
- Threads opened: … / Threads paid off: …
- Held back: what the narrator withholds here, and where it pays off.
- Suspense ledger (with a Blueprint): opens SL4 (the handoff to Sharp) ·
  pays off SL3 (the second key) · still waiting: SL1, SL2.
- Leaves open: the question, unease or unresolved feeling the last beat
  leaves the reader with.

**For compose:** open questions deferred from the survey, plus [ASSUMED] items.
```

Rules for the beats:
- Each beat is one or two sentences: an action, a turn, a revelation or an
  image. Not prose, and not a summary of feelings.
- Tag beats that come straight from the outline `(Outline)`. Mark beats you
  added or changed `(New)` or `(Changed: <why>)`, so the author sees every
  departure from the outline.
- Respect the style guide's structural rules: no scene break before the first
  scene, the chapter-ending rule, how often the narrator addresses the reader,
  and its frame/tense rules.
- Scene word estimates should add up to the chapter target.
- Every survey answer must show up in a beat.
- With a Blueprint, every ledger item this chapter opens or pays off has a
  beat that does it, tagged `(SL3)`. The **Leaves open** line is never empty:
  if nothing is left open, say so as a finding before the survey and offer a
  last beat that opens something (B27). A new gun or question the beats add
  gets a ledger ID in the Carry-forward, marked `(New)`.
- **Names.** When a beat needs a name no file gives (a minor character, a
  boat, an inn), invent one that fits the period and place, and never one on
  the Author Rules' banned list or a respelling of one. Check it against the
  RAMA Log's Names list and the Series Bible so it doesn't clash with an
  existing name. Mark it `(New name)` in the beat.

## Step 5: Review and save

Show the beats and ask a single survey question: **Approve and compose
(Recommended) / Approve / Rework a scene**. The write-in is for changes the
author describes. Revise until approved.

Then save:
- Add or replace the chapter's section in `<Title> — Beats.md` (create the
  file if needed, with `# <Title> — Beats` as its first line). Keep chapters in
  order.
- In the RAMA Log: set Chapter Status → Beats `✓ <date>`, add new Decisions,
  update Open Threads (marking ledger items opened or paid off here, with
  their `SL` IDs), and add every invented name to **Names**
  (`ch 5 · Ruth · Sharp's skiff · beats`).

Finish with:

> Beats for Chapter <n> saved ([S] scenes, ~[W] words planned). Next: `/rama:compose <n>`.

If the author chose **Approve and compose**, don't stop there: say
`Beats saved. Composing Chapter <n>…` and run `/rama:compose <n>` straight
away (`Skill` tool in Claude Code / Cowork: `rama:compose`; in claude.ai, the
**rama-compose** skill). Compose can skip rereading what this skill just read,
as long as it still reads the style guide in full.
