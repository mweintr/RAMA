# RAMA

A ghost-writing workflow for Claude, built for novels written from a
**synopsis, outline, style guide and story bible**. RAMA reads those files,
asks you what they don't settle, and writes chapters that follow your style
guide to the letter. It then checks every chapter against the guide, the
outline and the rest of the book, and builds the finished book as `.md`,
`.docx` and `.epub`.

Every question RAMA asks is a **survey**: three concrete answers drawn from
your book, plus a write-in.

RAMA is a fork of [claude-ghost-writer](https://github.com/simonediroma/claude-ghost-writer)
by Simone Di Roma (MIT). Several of its editorial skills are adapted here.

## The workflow

| Command | What it does |
|---|---|
| `/rama:brainstorm` | Starting from nothing, or from a seed? RAMA offers a spread of premises, you star, strike and combine until one holds, then it saves the **Concept** file for config to build on. |
| `/rama:config` | Finds and checks the project files and asks about gaps and contradictions. Builds any missing file by interview, or adapts an old style guide. Creates your **Author Rules** if you have none. For book 2 of a series onward, imports the earlier books into a **Series Bible**. Writes the **RAMA Log**. |
| `/rama:blueprint` · `--draft` · `engine` · `pivot "change"` | Tests the whole story plan before any chapter is beaten: premise, engine (want, stakes, obstacle), shape, conflict, how it's told (POV, structure, twists, and a suspense ledger built on the Zeigarnik effect) and package (length, series, title). 31 items distilled from Alyssa Matesic's storytelling-fundamentals playlist. Fills in each item's sentence from your files and surveys you for the rest; fixes go into the outline one at a time with your OK. `--draft` reverse-outlines a written draft first (for pantsers); `pivot` plans what to plant earlier when you change direction mid-draft. Writes *Title — Blueprint.md*, which beats, structure and editor read. |
| `/rama:research 5` · `"topic"` | Researches the period, place, trade or objects chapter 5 needs, on the web, before beats. Saves sourced, date-checked facts to the story bible's **Research** section and asks about any conflict with what the bible already says. |
| `/rama:beats 5` | Story beats for chapter 5, built on the outline **and** on what chapters 1–4 actually established. Surveys you first, then saves to the Beats file. Choose **Approve and compose** to go straight on to compose. |
| `/rama:compose 5` | Writes chapter 5 from its beats, to the style guide, into its own Claude Doc (*Title - Chapter 5*). Self-checks it, runs `/rama:check 5` and the Editor's Desk (`/rama:editor 5`) on it, then presents the Doc and adds the chapter to the manuscript. |
| `/rama:turbo 3-5` | Autopilot for chapters 3–5: beats, the Editor's Desk on the beats, compose, check and the Editor's Desk on the chapter, in a row. RAMA answers its own questions with its best judgment, logs every call, and stops only for a major question. Each chapter lands in its own `.md` file and the manuscript. Add `--polish` to run polish on each chapter after the Editor's Desk. |
| `/rama:check 5` · `5-7` · `all` | Style guide, Author Rules, outline/beats, continuity (including earlier books in a series), timeline, characters, period accuracy (verified against Research), copy, repeated words and rhythm, and craft. Ranked report, then fixes one at a time with your OK. |
| `/rama:editor 5` · `5-7` · `--only endings` · `beats 5` · `rules` | The **Editor's Desk**: a developmental-plus-line editor's read, from a checklist distilled from the Golden Editorial and Alyssa Matesic YouTube channels. Story first (scene edges, scenes that change nothing, stakes, motivation, passive protagonist, backstory and info dumps, dead time, overused twists, missing reactions, chapter endings, and the book's ending when the final act is in scope), then character and POV, dialogue punctuation and craft, and the line notes check doesn't cover. Optional romance, omniscient and leading-women modules. compose and turbo run it on every new chapter; `beats 5` reads a beat list before compose; `rules` turns checklist items into Author Rules. Writes *Title - Editor Notes.md*. |
| `/rama:polish 5` · `5-7` · `all` | Runs **linetriage**, then **lineedit** on the chapters that need it (style guide plus Author Rules), hands check's open `verify` items to **fact-check**, and runs **humanizer** for AI tells. Each change with your OK; logged in Check History. |
| `/rama:compile` | Drafts the front and back matter with you (dedication, epigraph, author's note, historical note, acknowledgments, About the Author), then builds `.md` + `.docx` (via **manuscript-docx**) + `.epub` (via **manuscript-epub**). Uses the chapter-head and divider glyphs in `glyphs/`, and offers to draw them if they're missing. |
| `/rama:pitch` | One-page synopsis for agents, back-cover blurb, logline and verified comparable titles, in the book's voice. Saved to *Title - Pitch.md*. No query letter. |

### Whole-book tools

| Command | What it does |
|---|---|
| `/rama:structure` | Whole-book report, published as an interactive artifact you can share: tension and pacing per chapter, chapter lengths against targets, POV distribution, every Open Thread with its setup and payoff, and scenes that repeat a function. Ends with ranked suggestions; changes nothing without your OK. |
| `/rama:ripple "change"` | A Decision changed mid-book? Finds every affected place in the beats, manuscript, Continuity Ledger, Open Threads and bible, and proposes fixes one at a time, in check's current/proposed format. Logs the Decision. |

### Editorial extras (adapted from ghost-writer)

| Command | What it does |
|---|---|
| `/rama:resume` | Where you left off, and the one next step. |
| `/rama:help` | Every command by stage, with usage, and the next step for your book. |
| `/rama:demolish 5` | Hostile read for story logic, motivation, stakes and POV cheats, one criticism at a time. |
| `/rama:review 5 editor` / `all` | Persona reads: editor, target reader, hostile reader, period expert, out-of-target. |
| `/rama:integrate 5` | Turns your answers from demolish/review into approved text changes. |
| `/rama:retune 5` | "This isn't my voice." Realigns the voice to a rough sample from you. |
| `/rama:freeflow 7` | Brain-dump mode, which turns the dump into beats or decisions. |
| `/rama:character-interview Name` / `character-check 5 Name` | Deep character profiles and consistency checks. |
| `/rama:corrections` | Review PDF with paragraph IDs, then imports your annotations, notes or photos and applies them. |

## A RAMA project

```
The Shape of the Sea/
├── The Shape of the Sea — Concept.md        # written by brainstorm, for a new book
├── The Shape of the Sea — Outline.md        # with ## Synopsis, or a separate Synopsis file
├── The Shape of the Sea Style Guide.md
├── The Shape of the Sea — Story Bible.md    # if a series or complex; research adds ## Research
├── The Shape of the Sea.md                  # the manuscript: every chapter, one file
├── The Shape of the Sea — Blueprint.md      # written by blueprint (optional)
├── The Shape of the Sea — Beats.md          # written by beats
├── The Shape of the Sea — RAMA Log.md       # written by config; RAMA's memory
├── The Shape of the Sea — Check Report.md   # written by check (and polish)
├── The Shape of the Sea - Editor Notes.md   # written by editor
├── The Shape of the Sea - Matter.md         # front and back matter, written by compile
├── The Shape of the Sea - Structure Report.md  # written by structure
├── The Shape of the Sea - Pitch.md          # written by pitch
├── The Keeper's Light - Series Bible.md     # book 2 onward, written by config
├── Author Rules.md                          # your rules for every book (or one folder up)
├── glyphs/Chapter_head.png, divider.png     # for compile
└── build/                                   # compile output
```

### Author Rules

`Author Rules.md` holds the rules you want in **every** book: past tense
unless told otherwise, no filter words (*saw, heard, felt, noticed,
realized…*), and character names you never want to see. They rank above
any single book's style guide unless that guide explicitly overrides one.
config seeds it and interviews you for more, and `/rama:editor rules` can add
rules from its checklist; beats, compose, check, turbo,
polish and character-interview all read it, and check flags breaks under
`U`. Keep one copy in the folder above your books and every project finds it
(in claude.ai, add it to each book's Project). Every name RAMA invents is
logged in the RAMA Log's **Names** list so check can test it.

### Series

For book 2 onward, the RAMA Log's **Series** section records the book's place
in the series and where the previous book's files are. config imports the
previous book's Continuity Ledger, open threads, character profiles and
Author Rules into *Series - Series Bible.md*. beats, compose and check read
it, and check flags contradictions with earlier books as continuity (`K`).

File names are matched by role, so `Outline.md` works too. The full contract
(manuscript heading format, paragraph IDs, RAMA Log sections) is in
[`shared/project-files.md`](shared/project-files.md). The survey rules are in
[`shared/survey.md`](shared/survey.md).

## Install

### Claude Code / Cowork (plugin, slash commands)

```bash
claude plugin marketplace add mweintr/RAMA
claude plugin install rama@mweintr-rama
```

Or, for a local checkout: `claude plugin marketplace add /path/to/RAMA`.

Open your book folder and run `/rama:config`.

### claude.ai (Projects)

Plugins aren't available in claude.ai chat, so RAMA ships each skill as an
uploadable zip in [`dist/claude-ai/`](dist/claude-ai/). Upload each one under
**Settings → Capabilities → Skills**. In claude.ai the skills are named
`rama-config`, `rama-beats` and so on. Ask for them by name ("run rama-beats
for chapter 5"), or with `/` where your client supports skill commands.

Put the book's files in a Project. Project files are read-only, so when RAMA
updates the manuscript, log or beats, it gives you the full new file to
download and tells you which Project file to replace.

### Companion skills

`/rama:compile` needs the **manuscript-docx** and **manuscript-epub** skills
installed. `/rama:polish` uses **linetriage**, **lineedit**, **fact-check**
and **humanizer**, and skips any that aren't installed. `check` can hand
claims it can't verify to **fact-check** too. `/rama:research` and
`/rama:pitch` (for comps) need web search.

## Developing

Edit skills in `skills/<name>/SKILL.md` and shared rules in `shared/`. Then run:

```bash
python3 scripts/build.py
```

This copies `shared/*.md` into every skill's `references/` folder and rebuilds
the claude.ai zips in `dist/claude-ai/`. Commit the results.

## License

MIT. See [LICENSE](LICENSE). Original work © Simone Di Roma; RAMA
modifications © Michael Weintraub.
