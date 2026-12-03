---
name: structure
description: Whole-book structure report for a RAMA book, published as an interactive artifact the author can share. Charts tension and pacing per chapter, chapter-length balance against the targets, POV distribution, every Open Thread with where it was set up and paid off (or not), and scenes that repeat a function, plus where the draft has drifted from the Blueprint's plot map and suspense ledger if one exists, then ends with ranked suggestions. Read-only; changes nothing in the book without the author's approval. Usage /rama:structure.
---

# RAMA: Structure

Steps back from the sentences and looks at the shape of the whole book. It
measures what can be measured, judges what can't with reasons, and shows it
all on one page the author can read, explore and share with an editor or a
writing partner.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Arguments

`/rama:structure`. Optional `--written` to leave unwritten chapters out
(by default they appear from the outline and beats, marked *planned*).

## Step 1: Read

Say right away: `Structure report for <Title>. Reading the whole book…`

1. **RAMA Log**: in full, above all Chapter Status, Decisions and Open Threads.
2. **Outline**: every chapter entry, Part overviews, word targets and Tracking
   tables.
3. **Style guide**: POV and narrator rules, chapter-length and pacing rules,
   anything it says about structure (alternating POV, a frame).
4. **Beats**: every chapter's scenes and functions.
5. **Manuscript**: every written chapter, in full.
6. **Series Bible** (book 2 onward): Threads Carried Forward.
7. **Blueprint** (`<Title> — Blueprint.md`, if present): the sentences, the
   plot map, the suspense ledger, the POV plan and the structure choice.

This is a long read. On a big book, work Part by Part and keep running notes
rather than holding every chapter in mind at once.

## Step 2: Measure and judge

Work out, chapter by chapter (and scene by scene where the beats or scene
breaks mark scenes):

**Tension and pacing.**
- *Tension*, 1–10, for each scene and chapter, judged on what's at stake, how
  open the outcome is, and how close the threat is. Give a one-line reason
  for every chapter score, so the author can disagree with it.
- *Pacing*, measured: words per scene, the share of dialogue, average
  sentence length, and the balance of dramatized scene to summary. Name the
  chapters where the pace stalls (long summary, low tension, several in a
  row) or never rests.

**Chapter length.** Words per chapter against the outline's or RAMA Log's
target, with the variance. Flag chapters more than 20% off target, and Parts
whose totals drift from plan.

**POV distribution.** Whose point of view carries each scene and chapter,
the share of words per POV character, the longest stretch without each one,
and any break of the style guide's POV rules.

**Open Threads.** Every thread from the RAMA Log's Open Threads, the outline's
Tracking tables, the Series Bible and the text itself (a question raised, an
object planted, a promise made). For each: where it was set up (`ch.para`),
where it pays off (`ch.para`) or where the outline plans to, and its state:
**paid off**, **planned** (payoff in an unwritten chapter), **overdue**
(the planned chapter is written and doesn't pay it off), or **dropped** (no
payoff anywhere).

**Drift from the Blueprint** (only if a Blueprint exists). Compare the
drafted book with the plan, and flag where they part:
- *Plot map:* each turn's planned chapter and position against where the
  draft puts it. Flag a turn more than 5 points of the book away from plan,
  or missing.
- *Suspense ledger:* each `SL` item's state in the draft: paid off where
  planned, paid off elsewhere, **overdue**, or **dropped**; any gun that
  fires without a plant; and any stretch of written chapters where every
  loop is closed at once.
- *Sentences:* whether the draft still delivers the essence sentence (B6),
  the conflict at 25, 50 and 75% (B20), the climax (B14) and the POV plan
  (B24). A second half that drifts from the first is the main thing to
  catch.

Drift isn't wrong in itself: the draft may have found a better book. Each
item says which way to resolve it: update the Blueprint (`/rama:blueprint
--draft`) or bring the draft back to the plan (`/rama:ripple`).

**Repeated functions.** Give each scene a function in a few words (*reveals
the key*, *Harold refuses help*, *arrival by sea*). Flag scenes that do the
same job as an earlier one without raising the stakes, and runs of scenes
built the same way (three chapters in a row opening on arrival, say).

## Step 3: Suggestions

Rank suggestions by how much they would improve the book against the work
they'd take. Each one names the chapters, the problem, the evidence from
Step 2, and the fix, with the RAMA command that would carry it out:

1. **Pay off the second key (set up 4.18, never paid off).** The outline
   plans it for ch 12, which is written without it. Add a beat to ch 12 →
   `/rama:ripple "Harold finds the second key in ch 12"`.
2. **Chapters 8–10 sit at tension 3–4 for 11,000 words.** Ch 9 repeats ch 6's
   function (Keziah warns Harold). Cut or merge it → `/rama:beats 9`.

Keep it to the suggestions that matter, ten at most.

## Step 4: Publish the report

Publish the report as an **interactive artifact** the author can share:

- **Claude Code / Cowork:** the `Artifact` tool. Load the `artifact-design`
  skill first (and `dataviz` for the charts, if it's installed) and follow
  its page contract. In claude.ai: an HTML artifact. If neither is available,
  write a self-contained `<Title> - Structure Report.html` to the project
  folder (or outputs) instead.
- Title: `<Title>: Structure`.
- Contents, in this order: a summary strip (chapters, words against target,
  threads open and dropped, the top suggestion); the tension and pacing chart
  across the book, with Part boundaries and *planned* chapters shown
  differently; chapter lengths against target; POV distribution; the Open
  Threads table with set-up and payoff places and state, filterable by state;
  drift from the Blueprint, if one exists (the plot map's planned against
  actual positions on the tension chart); repeated functions; the ranked
  suggestions.
- Make it explorable: hover or tap a chapter in any chart to see its scores,
  reasons and scenes, and filter the threads table. Keep it readable on a
  phone.
- Put the book's own data in the page. Don't include anything else from the
  author's files (no full chapter text).

Artifacts start private. Tell the author they can share the link when they
choose.

Also write `<Title> - Structure Report.md` to the project folder (outputs in
a read-only Project) with the same findings in plain Markdown, so later runs
and other skills can read it.

## Step 5: Act on it, with approval

This skill changes nothing in the book on its own. After the report, ask:
**Go through the suggestions one at a time (Recommended) / Log the threads
and stop / Stop here.**

For each suggestion the author takes up, either hand it to the command it
names (`ripple`, `beats`, `check`), or make the small change it needs (an
Open Thread's state in the RAMA Log, a Decision) with approval. Log each
taken suggestion as a Decision.

Update the RAMA Log's **Open Threads** with any threads the report found that
the log lacked, marked `(found by structure)`, only after the author approves
the list.

Finish with:

> Structure report published: [link]. [N] chapters · tension peaks at ch [x] · [T] threads open, [D] dropped · [S] suggestions.
> Next: [the command for the top suggestion].
