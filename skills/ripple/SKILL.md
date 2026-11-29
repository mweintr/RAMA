---
name: ripple
description: Carry a changed decision through a RAMA book. When a Decision changes mid-book (a name, who knows what when, a date, an object's whereabouts), finds every affected place in the beats, manuscript, Continuity Ledger, Open Threads and story bible, then proposes the fixes one at a time in check's current and proposed format, applying each only with the author's OK, and logs the Decision. Usage /rama:ripple "Sharp learns of the key from Keziah, not Harold".
---

# RAMA: Ripple

A change made in chapter 12 can break chapters 3, 7 and 9. Ripple finds every
place the change touches and walks the author through fixing each one, so the
book stays consistent with itself.

Before starting, read `references/project-files.md` and `references/survey.md`.

## Arguments

`/rama:ripple "<change>"`: the new decision in the author's words, e.g.
`"Keziah's brother is Amos, not Eli"`, `"the wreck happens in March, not
November"`, `"Sharp never sees the key until ch 14"`.

No argument: ask what changed, with a survey built from the most recent
Decisions in the RAMA Log, plus a write-in.

## Step 1: Pin down the change

Say right away: `Ripple: "<change>". Reading the project…`

Read the RAMA Log (Decisions, Continuity Ledger, Open Threads, Names), the
style guide, `Author Rules.md`, and the outline.

State the change back as one precise Decision, with what it replaces and
where it takes effect:

```
Old: Sharp learns of the key from Harold (ch 9; Decision 2026-11-16)
New: Sharp learns of the key from Keziah (ch 9)
Takes effect: from ch 9 on; ch 1–8 unaffected
```

If anything is unclear (where it takes effect, whether an earlier Decision is
overturned, a renamed character's new name), ask it in a survey first. A new
name must pass the Author Rules' banned list and not clash with the Names
list or the Series Bible.

Log the Decision in the RAMA Log now, marked as overturning the old one
(`2026-11-29 · ch 9 · Sharp learns of the key from Keziah, not Harold
(replaces 2026-11-16)`), so every skill respects it from here on.

## Step 2: Find every affected place

Search, don't skim. Look for the names, objects, places, dates and phrases the
change touches, and for what follows from them (who knows what, and when;
what a character could no longer say; a later scene that depended on the old
version). Search in:

1. **Manuscript**: every chapter. Cite places as `ch.para`.
2. **Chapter Docs or chapter files** the RAMA Log records as not yet in the
   manuscript.
3. **Beats**: every chapter's beats, written and unwritten.
4. **RAMA Log**: Continuity Ledger lines, Open Threads, Names, and earlier
   Decisions the change contradicts.
5. **Story bible**: character entries, timeline, Research entries.
6. **Outline and synopsis**: these are the author's files. List what they say
   that the change contradicts, and offer to update them, never as a side
   effect.
7. **Series Bible**, `characters/` profiles, and the Check Report's open
   findings.

Show an impact map before fixing anything:

```
Ripple map · 11 places
Manuscript: 9.14, 9.22, 11.3, 14.8
Beats: ch 9 scene 2, ch 15 scene 1
Ledger: ch 9 · Harold tells Sharp of the key at the boathouse
Open Threads: "will Harold forgive himself for telling Sharp?" (ch 9 → 20)
Bible: Harold, "the one who told"
Outline: ch 9 beat 4; ch 20 Ends on
```

## Step 3: Fix, one at a time

Ask: **Go through fixes one at a time (Recommended) / Apply the Ledger, Names
and Beats changes at once, then the text one at a time / Stop here.**

Work in book order, manuscript first. Number each fix `D1`, `D2`… and show it
in check's format:

```
D1 · 9.14
Current:  Harold put the key on the table between them and said its name.
Proposed: Keziah put the key on the table between them and said its name.
Why: "Sharp learns of the key from Keziah, not Harold" (2026-11-29).
```

Ask: **Apply / Apply with my change / Keep as is / Skip for now.**

- Change only what the change requires, and what that span needs to read
  cleanly. Don't rewrite the scene around it, and never change the voice.
- Every replacement must pass the style guide and the Author Rules.
- A fix can open new knock-on effects (a later line now has nobody to
  answer). Add each to the queue as the next `D` item.
- For a place where a line fix can't carry the change (a whole scene now
  has no reason to exist), say so, and offer `/rama:beats <n>` to re-beat the
  chapter instead of patching it.
- For the outline, synopsis and bible: show each change in the same format,
  and apply it only with approval.
- **Keep as is** means the place stays as written on purpose (a character
  lying, say). Note why in the Decision.

## Step 4: Save and log

1. Save every changed file: manuscript, Beats, story bible, outline. Where a
   Chapter Doc mirrors a changed chapter, make the same change there, or say
   that it no longer matches. In a read-only claude.ai Project, write the full
   updated files to outputs and say which Project files to replace.
2. RAMA Log:
   - **Decisions** → the Decision from Step 1, plus any exceptions kept.
   - **Continuity Ledger**, **Open Threads**, **Names** → updated to match.
   - **Check History** → `<date> · ripple "<change>" · 11 places, 9 fixed, 1 kept, 1 skipped`.

Finish with:

> Ripple complete: "<change>" carried through [F] of [N] places ([K] kept, [S] open).
> Next: `/rama:check <chapters touched>` to read the changed passages in context.
