---
name: turbo
description: Autopilot for RAMA. Runs beats, compose and check for one chapter or a range, in order, and answers the skills' own survey questions with its best judgment instead of asking. Stops for the author only on a major question, writes each chapter to its own .md file and the manuscript, logs every call it made, and ends with a summary to review. Usage /rama:turbo 5, or /rama:turbo 3-5.
---

# RAMA: Turbo

Runs the whole chapter cycle (`beats` → `compose` → `check`) on its own, for
one chapter or several in a row. The author gets finished, checked chapters
and a list of every call RAMA made for them.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Arguments

- `/rama:turbo 5`: one chapter.
- `/rama:turbo 3-5`: chapters 3, 4 and 5, in that order.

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

Where turbo and a skill disagree, turbo wins. Where turbo says nothing, the
skill's rules hold, above all the style guide's authority over the prose.

## The judgment rule

Every survey a skill would ask, turbo answers itself. About 99 times in 100,
there is an answer the files support best. Pick it the way the skill would
mark it **(Recommended)**:

1. A Decision in the RAMA Log settles it.
2. The written chapters settle it (what the text has already established).
3. The style guide settles it.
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

Read the RAMA Log and the outline, and scan the manuscript and Beats file
headings. Then look across the **whole range** for major questions before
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
Ch 3 · draft ✓ (3,580 words)
Ch 3 · check ✓ (11 findings, 10 fixed, 1 left open)
Ch 3 · saved to the manuscript
```

### Beats

Run the beats skill with these overrides:
- Answer its survey (Step 3) with the judgment rule.
- Skip its review step's survey (Step 5). The beats are approved as written.
  Save them as the skill says.
- Don't show the beats in chat.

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

### Save

Then finish as compose's Steps 7 and 8 do, with these overrides:
- Insert the chapter, exactly as it stands in the chapter `.md` file, into the
  manuscript in outline order. Keep the chapter file too.
- Skip compose's *Done / Revise / Retune* survey.
- Update the RAMA Log and Beats file as compose says. Record the chapter file
  where compose would record the Doc link.

In a read-only claude.ai Project, write the updated manuscript, RAMA Log,
Beats file and Check Report to outputs after **each** chapter, so nothing is
lost if the run stops partway.

## Step 3: Summary

When the range is done (or the run stops), show:

```
TURBO · Chapters 3–5 · done
| Ch | Words (target) | Beats changed | Check: fixed / open | Calls made |
|---|---|---|---|---|
| 3 | 3,580 (3,600) | 1 | 10 / 1 | 3 |
| 4 | 3,710 (3,600) | 0 | 7 / 0 | 2 |
| 5 | 3,450 (3,600) | 2 | 12 / 0 | 4 |
Book total: 18,900 / 89,000

Calls to review (from the RAMA Log's Decisions):
- ch 3 · Keziah opens the chapter, not Harold; ch 3 ended on her.
- …

Left open:
- K2 · 3.18 · the ferry fare; fixing it changes the ch 7 payoff.
```

List every `(turbo)` Decision from this run, one line each, then every open
finding. Name the files that changed, in one line.

Finish with:

> Turbo complete: Chapters <range> drafted, checked and in the manuscript ([W] words). Review the calls above; overturn any with a word and I'll revise. Next: `/rama:turbo <n+1>…`, or `/rama:beats <n+1>` to steer the next one yourself.

## Notes

- If the author interrupts, stop at the end of the current stage, save what's
  done, and show the summary so far.
- Long ranges fill the conversation quickly, since every chapter means reading
  the style guide and the chapters before it. Suggest ranges of about three
  chapters, and a fresh chat for the next range.
