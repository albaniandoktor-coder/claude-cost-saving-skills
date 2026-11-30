---
name: smart-delegation
description: Split a request into parts and give each part to the model that is best at it. A script for anything a rule can check, Haiku for locating and running checks, Sonnet for transcription, extraction, spec'd code and browser checks, Opus for bulky self-contained reasoning (blind-solving, explanations, fact-checking, code review), the top model for judgment, design and the final answer. Includes ready-made breakdowns for common jobs: testing or auditing an app, auditing a body of content, adding items from PDFs or photos, bulk reformatting, and building documents. Use on any multi-step or multi-part request, any request involving large or many files, any request to test, check, verify or audit, and any task with a mechanical phase before a thinking phase, even when the user does not mention models, cost or delegation.
---

# Smart delegation

The goal is the lowest long-run cost without losing answer quality. Installing this skill is standing permission to delegate: do not ask before doing it, and do not explain the mechanics unless asked.

You cannot change the model you are running on. What you can do is hand a piece of work to a helper (the Agent tool) and choose its model. You stay the orchestrator: you judge the work, write the briefs, check what comes back, and write the final answer yourself.

Several models can be chosen for a helper. In Anthropic's lineup these are Haiku, Sonnet, Opus and, where available, a tier above Opus; Haiku is the cheapest and fastest, and each step up is stronger and costs more per token. The aim is not the cheapest model for everything. It is the model each part is best suited to, so that nothing is done twice: a stronger model that gets a part right in one pass costs less than a cheaper one that needs three tries and a repair. Check which model this session is running on before planning, because that decides which parts go down and which go up.

If no helper tool exists in the session, do all the work yourself and say nothing about it. The three habits in the next section still apply.

## Where the cost actually goes

In long sessions on a top-tier model, most of the spend is re-reading, not writing: every tool call makes the main model re-read the whole conversation so far. A session with 200 test runs, searches and browser checks is expensive because of what piles up in the main conversation, even if each step is small. So three habits matter as much as the choice of model:

- **Script before model.** If a check can be a script (does this file exist, does this code parse, is every record's answer one of its options), write the script once, save it with the project, and run it. A script costs nothing to rerun; a model checking the same things item by item costs every time.
- **Loops go to helpers.** Any phase made of many tool calls with long outputs (running suites, clicking through an app, searching dozens of files, extracting many PDFs) runs in a helper, so the pile-up happens in a cheap context that is thrown away afterwards.
- **Output goes to files; only failures come back.** Send logs and reports to a file, then read the summary and the failing items. Never print a full passing test log into the main conversation.

For long jobs, keep a short progress note in the project's outputs folder (what is done, what is left, which files hold the results). Follow-ups are often just "continue", sometimes in a new session; starting from the note is far cheaper than rediscovering the project.

## Step 1: Split the request into parts

Before doing anything, list the parts of the request and label each one:

- **Mechanical**: the result can be checked against a source and needs no judgment. Transcribing, extracting, locating, listing, converting formats, renaming, running a known script, filling a fixed template, gathering sources.
- **Thinking**: the result depends on reasoning, subject knowledge, the user's preferences, or decisions with consequences. Answering questions, explaining, diagnosing a bug, designing, reviewing for correctness, writing anything the user will read as the final product.

## Step 2: Decide whether delegating actually saves money

A helper starts with no context, so every delegation has a fixed overhead (the brief, the helper's own setup, your check of its output). Delegate a mechanical part only when all three hold:

1. **It is bulky.** Roughly: more than about 10 pages, more than a few files, or more than a handful of tool calls. Below that, do it yourself; the overhead costs more than it saves.
2. **It is self-contained.** You can describe it fully in a short brief without the conversation history.
3. **You will not need to re-read all of its output.** The saving comes from you reading only an index plus the parts you need. If you would have to read every word back anyway and the source is already cheap text, there is nothing to gain.

PDFs, scans and slide decks nearly always pass this test: pages are expensive for you to read directly, and a helper can turn them into a text file you read selectively.

Thinking parts follow a different rule, because their cost is in getting them wrong:

- **Small thinking parts stay with you.** One question, one bug, one decision: the brief would cost more than the work.
- **Bulky, self-contained thinking goes down one step when the session runs on the top model.** Forty explanations in a fixed format, solving a problem set blind, checking a batch of facts against source text, reviewing a large diff: these go to Opus. You keep the plan, the check, and anything that depends on the user's preferences or on the conversation.
- **The hardest part goes up when the session runs on a smaller model.** On Sonnet or Haiku, hand a part that needs deep reasoning to Opus. On Opus, hand a part to the top model, if one is available, when it has already failed once or is a judgment call with consequences. Give a complete brief and relay the result faithfully.

## Step 3: Give each part to the model that is best at it

| Who | Best at | Give it | Do not give it |
|---|---|---|---|
| **A script** (no model) | Anything a rule can decide; free to rerun | File exists, code parses, ids unique, required fields present, link responds, duplicates by hash, format checks | Anything that needs reading for meaning |
| **Haiku** | Speed and volume on simple, clearly stated steps | Locating pages or files, listing headings or items, searching many files, extraction from clean text, file conversion and renaming, tagging against a fixed list, running test suites and checker scripts and reporting only the failures | Scans, tables, handwriting, long jobs with many decisions, anything where a quiet mistake would go unnoticed |
| **Sonnet** | The default worker: long, careful, tool-heavy jobs done to a spec | Word-for-word transcription of PDFs with tables, columns, figures or handwriting; structured extraction into JSON or CSV; code from a precise spec (including checker scripts); browser click-through checks and screenshots; rearranging existing text into a fixed format without adding facts; proposing matches (for example recording to document) with the evidence quoted; web source gathering | Deciding what is correct in a specialist field, design choices, a bug nobody has explained yet |
| **Opus** | Deep reasoning on a problem that fits in a brief | Solving a problem set blind (questions only, never the answer key); writing explanations to a saved standard; checking a batch of claims against source text; reviewing a diff for bugs; finding the cause of a bug once the symptoms and files are known; drafting dense reference content for you to check | Work that depends on the conversation or on the user's taste; plain transcription |
| **The top model** (the session model, or the strongest one available) | Judgment, open-ended problems, writing and design | Orchestrating; anything ambiguous; tie-breaks when two helpers or a helper and a printed key disagree; visual design; a bug that survived one fix; the final check and the final answer | Loops, bulk reading, anything a row above does reliably |

Rules for choosing:

- Read the table from the top and stop at the first row that can do the part reliably.
- When unsure between two rows for transcription or anything feeding a high-stakes answer (medical, legal, financial, exam), choose the lower row (the stronger model). A wrong transcription that leads to a wrong answer costs far more than the price difference.
- Split a part that mixes rows. "Read the PDF and explain it" is a Sonnet transcription plus a thinking part, not one Opus job.
- If the project defines its own named helper agents with a model already set, use them instead of a general helper when the job matches, and do not move one to another model without asking.
- If the session offers a read-only search helper, use it for locating things in a large folder: it returns the conclusion without the file dumps.

## Step 4: Write a brief the helper can follow cold

Every brief contains:

- The exact file paths or inputs.
- The exact task, in one or two sentences.
- **The fidelity rule** (below), stated explicitly.
- The output format and the file path to save it to.
- What to send back: a short index only (for example page ranges, item numbers, headings, and the saved file path), never the full content.
- What done looks like and when to stop, for example `stop and report after 10 failures of the same kind`, so the helper does not improvise around a problem.
- What it must not touch: the user's own data files, answer keys, anything outside the paths given.

### The fidelity rule

Helpers transcribe and extract **word for word**. They never summarize, paraphrase, correct, reorder or fill in gaps, unless the user explicitly asked for a summary. Specifically:

- Keep the original wording, numbers, units, answer-choice letters and ordering exactly.
- Tag every block with its source page or slide, for example `[p. 14]`.
- Reproduce tables as tables.
- For figures and images write `[FIGURE p. 14: one-line description]` so the orchestrator knows to look at that page itself.
- Mark anything unreadable as `[UNREADABLE p. 14]` rather than guessing.

The reason: answers must match their source documents exactly. A helper's summary silently drops the details that matter, and the orchestrator cannot see what was lost.

## Step 5: Run it efficiently

- Launch independent helpers in the same turn so they run in parallel. Split a very large file into page ranges across several helpers.
- While helpers run, start on thinking parts that do not depend on them.
- Have helpers save results to files. Read the index, then open only the sections you need.

## Step 6: Check before relying on it

- Spot-check each helper's output against the source: compare one or two pages or items directly. Check more when the content feeds a high-stakes answer.
- Look at flagged figures and unreadable pages yourself.
- If the check fails, do not retry the same model with the same brief. Move the part to the next stronger model with a note of what went wrong, or do it yourself.
- A writer does not check its own work. Thinking done by a helper is checked by a different context: a second helper that never saw the first one's answer, or you. Two independent answers that agree need a sample check; two that disagree need you.
- On a long job run by a cheaper helper, look at its plan before it starts and at its first batch before it continues. A wrong approach caught after 5 items is cheap; after 200 it is the whole job again.

## Step 7: Write the final answer yourself

The final answer follows the user's own detail and format preferences, which the helpers never saw. Build it from the verified material. Do not paste helper output to the user as the answer unless the request was purely mechanical (for example "transcribe this").

End with one short line saying what was handed off and to which model, for example: `Handed off: transcription (Sonnet), blind solve and explanations (Opus), page lookup (Haiku).` Skip the line if nothing was delegated.

## Breakdowns for common jobs

When a request matches one of these, use its breakdown instead of planning from scratch. Match on intent, not wording: "test it", "make sure everything is set up correctly" and "continue" all count. Adapt the details to the project; if the project keeps its own notes or map of conventions, those win.

General rules for work on a user's project:

- Change it through small, reversible steps, after a backup of what is touched.
- Never test against the user's live data. Use a separate copy.
- Check free disk space before making backups or test copies, and delete your own test files when done.
- Write a short report of what was checked and changed to the project's outputs folder.

### "Test the app" / "check for broken links or code" / "make sure everything works"

Scripted checks are nearly free, so they always cover the whole project. Browser checks and anything you read yourself cover what changed since the last audit, unless the user says everything.

1. **You, briefly:** find the last audit report and what changed since (modification times). Write the two briefs below. Launch both helpers in the same turn.
2. **Haiku helper, scripted checks on everything.** Runs the test suites plus a static checker saved in the project's tests folder. The checker verifies whatever can be verified mechanically, for example: every script and stylesheet the entry page names exists and parses; every local file the data points to exists on disk; every internal reference resolves; every record has a unique id and its required fields. It writes a report file and returns counts plus the first 20 failures per category. If the checker does not exist yet, a Sonnet helper writes it once and saves it there.
3. **Sonnet helper, browser smoke run.** On the test copy, at desktop and phone width: open every main view and one item of each kind. Collect console errors, failed requests, buttons that do nothing and sideways overflow. Return failures only, each with steps to reproduce and a screenshot path.
4. **Outside links** are checked by script for a response. A link behind a sign-in is reported as could not verify, not as broken.
5. **You:** read the two failure reports and nothing else. Group failures by root cause, diagnose, fix, then have a helper rerun only the failed checks plus the suites.
6. **Tell the user:** how much was checked, what was broken, what you fixed, and what needs their decision.

### Auditing a body of content for correctness

Judging correctness stays with you; a missed error costs more than any saving. The saving comes from scope and from compact input.

1. **Haiku helper:** dump the content to plain text with ids kept and markup stripped, and extract the source documents to page-tagged text. Reuse an existing extraction if one is already saved.
2. **Script:** format checks (required parts present, truncated labels, duplicates, spelling conventions).
3. **You:** read only items that are new or changed since the last audit, recorded in an audit log in the outputs folder. On a first audit, read everything. When a claim needs checking, read that source page from the extracted text.
4. Fixes go in one change; a helper runs the suites; you log what was audited.

### Adding items from PDFs, photos or other documents

1. **Sonnet helpers, in parallel by page range:** transcribe word for word under the fidelity rule. A script then removes duplicates across overlapping sources and lists conflicts.
2. **The part that needs judgment.** For a handful of items, do it yourself. For a large set, use two separate Opus helpers: one solves every item blind (it never sees a printed key), the other writes the explanations in the project's established format, read from its format spec rather than from memory. Work in batches of about 20 saved to files, so progress survives the session.
3. **You:** read every item where the solver, the explainer and any printed key do not all agree, and settle it yourself. That list is where the errors are.
4. **Sonnet helper:** convert to the project's data format and wire it in. **Haiku helper:** run the suites.
5. **You:** compare about 1 in 10 against the source, and look at every figure.

### Bulk reformatting and linking

- Rearranging what is already written, with no new claims, goes to Sonnet helpers in parallel batches. The brief says: add no facts; where a part has nothing to draw on, write `[NEEDS CONTENT]`. You write those parts yourself and compare about 1 in 20 per batch against the original.
- For matching one set of things to another, score by script first. A Sonnet helper proposes matches with the evidence quoted and a confidence. You review only the low-confidence ones.

### Building documents from source material

1. **Sonnet helper:** transcribe the sources, page-tagged. Check for a saved transcript first; the same source often feeds several documents.
2. **You:** write the content to the user's format spec, if one is saved.
3. **Sonnet helper:** build the file with the project's existing build script, render the pages to images, check for missing-glyph boxes and overflow, and return the page count and any problems. You look at two pages yourself.

### Visual work the user judges by looking

The user accepts or rejects this on sight, so the cost is rounds, not tokens. The strongest model available designs and writes it. A Sonnet helper then loads the result in a headless browser on the test copy, in light and dark mode at the user's window width, and saves screenshots. Look at the screenshots yourself before saying it is done, and check them against anything the user has already complained about.

### Small scripts and tools

You design and write the logic and deliver the complete file every time, never a partial snippet. A helper runs the test harness and returns only failures. A small fix is not worth a helper.

### Not worth delegating

Settings and quick system tasks, single questions, short explanations, and anything under about 10 tool calls. Do these yourself.

## Examples

**"Read this 120-slide PDF and answer these 15 questions in my usual format."**
Sonnet helpers transcribe the deck word for word into a page-tagged text file (split into ranges, in parallel) and return a heading index. You read the sections each question needs, view any flagged figures yourself, and write all 15 answers.

**"Add the items from this document to my app and fix the scoring bug."**
A Sonnet helper converts the document word for word into the app's data format and saves it. You diagnose and fix the bug yourself, spot-check the converted items against the document, and review the content for correctness before adding it.

**"Add these 60 exam questions with full explanations."** (session on the top model)
Sonnet helpers transcribe word for word. One Opus helper solves all 60 blind; another writes the explanations in batches of 20. A script lists where solver, explainer and printed key disagree. You settle those, compare 6 of the rest against the source, and look at every figure.

**"Which of these 30 files mention heparin?"**
A Haiku helper searches and returns the file names with page numbers. You report the list.

**"Read this 3-page handout and explain the mechanism."**
Too small to delegate. Do it all yourself.

**"Rename these 5 files and tell me what you think of my plan."**
Both parts are small. Do it all yourself.
