---
name: turbo
description: Autopilot for RAMA. Runs beats, compose, check and the Editor's Desk for one chapter or a range, in order, and answers the skills' own survey questions with its best judgment instead of asking. Stops for the author only on a major question, writes each chapter to its own .md file and the manuscript, logs every call it made, and ends with a summary to review. With --polish, also runs polish on each chapter after check. Usage /rama:turbo 5, /rama:turbo 3-5, or /rama:turbo 3-5 --polish.
---

# RAMA: Turbo

Runs the whole chapter cycle (`beats` → `editor` on the beats → `compose` →
`check` → `editor` on the chapter) on its own, for
one chapter or several in a row. The author gets finished, checked chapters
and a list of every call RAMA made for them.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Arguments

- `/rama:turbo 5`: one chapter.
- `/rama:turbo 3-5`: chapters 3, 4 and 5, in that order.
- `--polish` (optional, with either form): after each chapter's check, run
  `/rama:polish` on it too (line triage and line edit, fact-check of open
  `verify` items, and a humanizer pass).

With no number, take the first chapter that has no draft in the RAMA Log's
Chapter Status, and say which.

## The skills it runs

Load each skill's instructions and follow them for its stage, with the
overrides below. Don't reimplement them from memory.

| Stage | In Claude Code / Cowork | In claude.ai |
|---|---|---|
| Beats | `Skill` tool: `rama:beats` | the **rama-beats** skill |
| Compose | `Skill` tool: `rama:compose` | the **rama-compose** skill |
| Check | `Skill` tool: `rama:check` | the **rama-check** skill |
| Editor's Desk | `Skill` tool: `rama:editor` | the **rama-editor** skill |
| Polish (with `--polish`) | `Skill` tool: `rama:polish` | the **rama-polish** skill |

Where turbo and a skill disagree, turbo wins. Where turbo says nothing, the
skill's rules hold, above all the authority of the author's **Author Rules**
and the style guide over the prose (`project-files.md → Author Rules`). Read
`Author Rules.md` in the pre-flight. Every skill turbo runs reads it too, and
no turbo call may break an Author Rule: invented names stay off the banned
list and go in the RAMA Log's Names list, as beats and compose require.

## The judgment rule

Every survey a skill would ask, turbo answers itself. About 99 times in 100,
there is an answer the files support best. Pick it the way the skill would
mark it **(Recommended)**:

1. A Decision in the RAMA Log settles it.
2. The written chapters settle it (what the text has already established).
3. The Author Rules, then the style guide, settle it.
4. The outline, then the story bible, settle it.
5. Otherwise, the option that keeps the most future choices open and does
   the least to the book beyond this chapter.

Log every answer RAMA chose under **Decisions** in the RAMA Log, tagged
`(turbo)` with its reason in a few words:
`2026-11-29 · ch 4 · (turbo) Keziah opens the chapter, not Harold; ch 3 ended on her.`
The author reviews these in the final summary and can overturn any of them.

### Major questions: the only time to ask

Stop and ask the author only when one of these comes up:

- **Overwriting written text**: a chapter in the range is already in the
  manuscript.
- **A plot-level contradiction** the files don't settle, where either answer
  changes later chapters (the outline and a Decision disagree about who
  survives, say), and no rule above breaks the tie.
- **A hard rule against the plan**: following the outline or beats would break
  a rule the style guide puts in bold, or a Decision.
- **Missing ground**: no outline entry for the chapter, or a required project
  file is gone.

Anything else (scene order, what's dramatized or summarized, a minor name, a
distance, a word choice, which of two good fixes to take) is RAMA's call.
When in doubt, it's RAMA's call. Log it.

Ask major questions with the survey method, all at once where possible, so
the run goes on without further stops. Mid-run, ask only when the question
can't wait, then carry on.

## Step 1: Pre-flight

Say right away: `Turbo: Chapters <range>. Checking the project…`

Read the RAMA Log, the outline and `Author Rules.md` (if present), and scan
the manuscript and Beats file headings. Check that the editor skill is
installed; if it isn't, say so in one line and run without its two stages. With `--polish`, check which of
polish's companion skills are installed (linetriage, lineedit, fact-check,
humanizer) and say in one line which are missing; polish skips those. Then look across the **whole range** for major questions before
writing anything:

- Chapters in the range that are already written. Ask once, for all of them:
  **Skip the written chapters (Recommended) / Revise them against fresh beats
  / Cancel.**
- Chapters in the range that already have beats: use those beats as approved.
  Don't re-beat them.
- A gap before the range (turbo 6-8 with chapter 5 unwritten). Ask: **Start
  from Chapter 5 instead (Recommended) / Go ahead from the outline / Cancel.**
- Any other major question the outline entries already show.

If there are none, say so in one line and begin.

## Step 2: Each chapter, in order

Finish each chapter completely, manuscript included, before starting the next
one. The next chapter's beats depend on what this one actually says.

Post one progress line per stage, and nothing more, so the author can follow
along:

```
Ch 3 · beats ✓ (4 scenes, 3 calls made)
Ch 3 · editor on beats ✓ (3 findings, 2 beat edits)
Ch 3 · draft ✓ (3,580 words)
Ch 3 · check ✓ (11 findings, 10 fixed, 1 left open)
Ch 3 · editor ✓ (7 findings: story 2, line 5 · 6 applied, 1 left open)
Ch 3 · saved to the manuscript
```

### Beats

Run the beats skill with these overrides:
- Answer its survey (Step 3) with the judgment rule.
- Skip its review step's survey (Step 5). The beats are approved as written.
  Save them as the skill says.
- Don't show the beats in chat.

### Editor's Desk on the beats

Run the editor skill in its *Beats mode* (`/rama:editor beats <n>`) on the
beats just saved, with these overrides:
- Decide each proposed beat edit yourself with the judgment rule. Apply it
  when it makes the scene change something, sharpens a want, or fixes an edge
  without touching the outline. Log each applied edit as a `(turbo)` Decision.
- A beat edit that would change an outline promise or a Decision is a major
  question only if it changes later chapters; otherwise leave it **open** for
  the summary and keep the beat as it was.

### Compose

Run the compose skill with these overrides:
- Answer its last questions (Step 2) with the judgment rule.
- **No Claude Doc.** Instead of compose's Step 5, write the draft to its own
  Markdown file, `<Title> - Chapter <n>.md`, in the project folder (in
  outputs, for a read-only Project). This file is the working copy, holding
  the chapter heading and full text in manuscript format.
- Don't show the chapter in chat.

### Check

Compose runs check at its Step 6. Run it with check's *Called from compose*
rules, reading from and fixing the chapter `.md` file instead of a Doc, and
with these overrides:
- Answer check's fix-mode survey as **go through fixes one at a time**, and
  decide each one yourself: apply the proposed fix when it's clearly right and
  passes the style guide. When a fix has two good versions, take the one that
  changes the least.
- Mark a finding **intentional** only when a Decision or the style guide makes
  it so.
- Leave a finding **open** when fixing it would change the plot or contradict
  a Decision. Those go to the author in the final summary, not mid-run.

### Editor's Desk on the chapter

Compose runs the editor skill at its Step 7, after check. Run it with the
editor's *Called from compose* rules, reading from and changing the chapter
`.md` file instead of a Doc, and with these overrides:
- Decide each **line finding** as check's fixes are decided: apply the
  proposed text when it's clearly right and passes the Author Rules and the
  style guide; take the version that changes least.
- Decide each **story finding** with the judgment rule. Apply a direction only
  when it's small (a line of motivation, a trimmed front edge, a new last
  line) and keeps the beats' events and the outline intact. Anything larger,
  or anything that changes what happens, stays **open** for the summary.
- Mark a finding **kept** only when a Decision or the style guide makes it so.



After the Editor's Desk, run the polish skill on the chapter, working on the chapter
`.md` file as check does, with these overrides:
- Skip its scope survey. Line-edit the chapter if linetriage says it needs
  one; otherwise go straight to fact-check and humanizer.
- Decide each proposed change yourself, by the same rules as check's fixes:
  apply it when it's clearly right and passes the Author Rules and the style
  guide, take the version that changes least, and leave it **open** when it
  would change the plot, the voice or a Decision.
- Hand fact-check every open `verify` item for the chapter. Apply a
  correction only when the source is clear; otherwise leave the item open for
  the summary.
- Post one progress line: `Ch 3 · polish ✓ (lineedit 9 applied · 2 verified ·
  humanizer 4 applied · 1 open)`.

### Save

Then finish as compose's Steps 8 and 9 do, with these overrides:
- Insert the chapter, exactly as it stands in the chapter `.md` file, into the
  manuscript in outline order. Keep the chapter file too.
- Skip compose's *Done / Revise / Retune* survey.
- Update the RAMA Log and Beats file as compose says. Record the chapter file
  where compose would record the Doc link.

In a read-only claude.ai Project, write the updated manuscript, RAMA Log,
Beats file, Check Report and Editor Notes to outputs after **each** chapter, so nothing is
lost if the run stops partway.

## Step 3: Summary

When the range is done (or the run stops), show:

```
TURBO · Chapters 3–5 · done
| Ch | Words (target) | Beats changed | Check: fixed / open | Editor: applied / open | Polish: applied / open | Calls made |
|---|---|---|---|---|---|---|
| 3 | 3,580 (3,600) | 1 | 10 / 1 | 6 / 1 | 15 / 1 | 3 |
| 4 | 3,710 (3,600) | 0 | 7 / 0 | 4 / 0 | 6 / 0 | 2 |
| 5 | 3,450 (3,600) | 2 | 12 / 0 | 8 / 1 | 11 / 0 | 4 |
Book total: 18,900 / 89,000

Calls to review (from the RAMA Log's Decisions):
- ch 3 · Keziah opens the chapter, not Harold; ch 3 ended on her.
- …

Left open:
- K2 · 3.18 · the ferry fare; fixing it changes the ch 7 payoff.
- E-S2 · 5.1–5.9 · scene 5a changes nothing; directions in the Editor Notes (`/rama:integrate 5`).
```

Drop the Polish column when the run had no `--polish`. List every `(turbo)`
Decision from this run, one line each, then every open finding (check and
editor) and open polish item. Name the files that changed, in one line.

Finish with:

> Turbo complete: Chapters <range> drafted, checked, edited and in the manuscript ([W] words). Review the calls above; overturn any with a word and I'll revise. Next: `/rama:turbo <n+1>…`, or `/rama:beats <n+1>` to steer the next one yourself.

## Notes

- If the author interrupts, stop at the end of the current stage, save what's
  done, and show the summary so far.
- Long ranges fill the conversation quickly, since every chapter means reading
  the style guide and the chapters before it. Suggest ranges of about three
  chapters, and a fresh chat for the next range.
