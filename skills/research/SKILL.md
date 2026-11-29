---
name: research
description: Research the period, place, trade, customs or objects a RAMA chapter or topic needs, on the web, before beats. Saves sourced facts with citations and checked dates to a Research section in the story bible, and raises any conflict with facts the bible already holds as a survey. beats and check read the Research section, and check counts a fact as verified when Research backs it. Usage /rama:research 5 (what chapter 5 needs), or /rama:research "lighthouse lamps in the 1880s".
---

# RAMA: Research

Finds out what the book needs to know before a chapter is planned, and keeps
it where every other skill will find it: the story bible's `## Research`
section, one sourced fact per entry.

Before starting, read `references/project-files.md` (above all *Research*)
and `references/survey.md`.

## Arguments

- `/rama:research 5`: work out what chapter 5 needs from its outline entry,
  beats (if any) and the bible, then research it.
- `/rama:research "<topic>"`: research one topic for the whole book.

No argument: the next chapter without beats, and say which.

## Tools

Use web search and page fetching: `WebSearch` and `WebFetch` (or the
web-fetch agent) in Claude Code / Cowork, web search in claude.ai. If no web
tool is available, say so, and offer to record the questions as an open list
under Research so the author can answer them or run this again where search
works. Never fill a Research entry from memory alone.

For a large topic that needs many sources (a whole trade, a war, a city over
decades), the `deep-research` skill can run the search if it's installed.
Offer it; don't require it.

## Step 1: Work out the questions

Say right away: `Researching <chapter n: head | topic>. Reading the project…`

Read the RAMA Log (Project, Decisions, Continuity Ledger), the story bible in
full including any existing Research section, the style guide's period and
terminology rules, and for a chapter: its outline entry, its beats, and the
chapters on either side.

List the concrete questions the chapter or topic raises that no file answers
yet. Good questions are checkable and specific to the book's time and place:

- *What did a lighthouse keeper's night watch involve on the Maine coast in
  1882?* (a trade)
- *Was the Portland–Rockland steamer running in November 1882, and how long
  did the passage take?* (a place, a date)
- *What would a coastal shopkeeper have called a kerosene lamp in 1882?*
  (an object, its word)
- *How was a drowning recorded by a county coroner in Maine then?* (a custom)

Skip what the Research section already answers. Show the list in one block
and ask: **Research all of these (Recommended) / Let me cut or add / Cancel.**

## Step 2: Search

For each question:

1. Search, then read the sources themselves rather than search snippets.
2. Prefer, in order: primary sources of the period (official records, period
   manuals, newspapers, directories), scholarly and museum sources, then
   reputable general references. Note what kind each source is.
3. **Check the dates.** Make sure each fact holds for the book's year and
   place, not just "the 19th century": when a thing was introduced, renamed,
   banned or went out of use. A fact true in 1890 and wrong in 1882 is wrong
   for the book.
4. Look for a second source for anything the plot leans on. Record how sure
   the fact is:
   - **confirmed**: two independent sources agree, or one primary source;
   - **single source**: one secondary source;
   - **disputed**: sources disagree; give both sides.
5. Write each fact as one plain sentence the book can use, with the detail a
   scene needs (names, numbers, words of the period).

## Step 3: Conflicts with the bible

Compare every new fact with the story bible, the Continuity Ledger, Decisions
and the written chapters. For each conflict, ask in a survey:

> **The bible says the Gannet Ledge light was a fixed white light. Two sources
> (R7) say it showed fixed red until 1902. Which stands?**
> - **Take the research; update the bible (Recommended)**: the sources are primary.
> - **Keep the bible; it's a deliberate departure**: logged as a Decision, and the historical note can mention it.
> - **Keep both for now; flag it for later**: marked *disputed* under Research.

Recommend the research when its sources are strong, and say so. A departure
the author keeps on purpose is a Decision (`2026-11-29 · ch 5 · Gannet
Ledge light stays white; deliberate departure from R7`), which `check` will
respect, and which `compile`'s historical note can draw on.

If a conflict touches chapters already written, say which ones, and offer
`/rama:ripple` to carry the change through.

## Step 4: Save

Show the new entries, then save them:

- Add them to the story bible's `## Research` section in the format in
  `project-files.md → Research`: grouped under a topic heading with the date
  and the chapters it serves, numbered on from the last `R` ID, each with its
  source (author or body, title, date, section or page, URL), the date it was
  checked, and its confidence.
- Change existing bible facts only where the author chose to in Step 3, one
  change at a time.
- If the book has no story bible, create `<Title> — Story Bible.md` with just
  the Research section, and add it to the Files list in the RAMA Log.
- RAMA Log: add Decisions from Step 3, and add facts that will bind later
  chapters to the Continuity Ledger only once the text uses them (`compose`
  does that).

In a read-only claude.ai Project, write the full updated story bible to
outputs and say which Project file to replace.

Finish with:

> Research saved: [N] facts under [T] topics ([C] confirmed, [S] single source, [D] disputed); [X] conflicts settled.
> Next: `/rama:beats <n>`.
