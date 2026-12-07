# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single static page (`index.html`) that reads a gradebook CSV export in the browser and shows which assignments to print copies of, which students are failing, and a JSON/YAML download of failing students → missing assignments. See README.md for user-facing settings and the expected CSV format.

There is no build step, package manager, linter or test runner. To try it, open `index.html` in a browser and load `fixtures/gradebook_example.csv`. It's meant to be hosted on GitHub Pages.

## Hard constraints

- **Privacy:** everything runs client-side. Never add network calls, analytics, CDN scripts/fonts or any other external resource. The README promises the page loads no external scripts.
- **No real student data in git.** `*.csv` is git-ignored, with an exception for `fixtures/*.csv`. A raw export may sit untracked in the repo root; never commit it, copy its contents into code/docs, or print student names from it.

## Architecture (all inside the `<script>` in `index.html`)

The pipeline runs top to bottom:

1. `parseCSV`: hand-written RFC-4180-style parser (quotes, `""` escapes, CRLF, BOM). No libraries.
2. `parseGradebook`: finds `First Name` / `Last Name` / `Unique User ID` / `Overall` by exact header name. Assignment columns are detected with `ASSIGNMENT_RE` (`Name (Max Points: N, Due Date: M/D/YY …, Grading Category: X)`; the `Due Date` part is optional, and undated assignments sort by column order). Companion columns such as `(Accommodations Offered/Received)`, `(Count in Grade)`, category-score and term columns are ignored. Duplicate assignment names (e.g. `HW`, `ET`) get labelled with their due date (or `#n` if undated).
3. `analyze(gradebook, settings())`: pure-ish. A cell counts as missing if it is exactly `Missing`, or `Absent` when that setting is on. `Exempt`/blank/numeric never count. Failing means `overall < cutoff`. It returns `copies`, `failing` and `mapping`. Note that it reads the global `gradebook` to look up statuses for `mapping`.
4. `render()` writes the tables and JSON preview. Any `input` event inside `#results` re-runs it. `toYAML` is a hand-rolled emitter that always double-quotes strings.
5. Student reports: `parseGradebook` also reads `<Term> - <Category> - Category Score` columns (`CATEGORY_SCORE_RE`) into `categoryScores`. `renderReports()` builds one `.report` section per student into `#reports`, which is hidden except while printing with `body.print-reports` (set by `printReports()`, cleared on `afterprint`). Reports ignore the Categories filter but follow the Absent setting. `scoreTable()` adds a per-assignment score table for each category checked under "Show scores for". `fitNoteLines()` lays `#reports` out off-screen at 7.5in wide (`.measure`) and adds enough note lines to fill each report's last page; tweak its `PAGE`/`LINE` constants if page fit is off.

## Fixture

`fixtures/gradebook_example.csv` is a real export that was anonymized: fake names (`StudentNN Test`), IDs and usernames, term title renamed to "Term 1", rows shuffled, and ~1/3 of numeric values perturbed. Failing status (cutoff 60) and every `Missing`/`Exempt`/`Absent`/blank cell were preserved, so it reflects real missing-work patterns. Two `M2Test p3` scores exceed max points; that is in the source data, not a bug.
