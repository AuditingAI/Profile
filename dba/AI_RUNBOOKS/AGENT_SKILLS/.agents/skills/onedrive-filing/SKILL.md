---
name: onedrive-filing
description: Organise Yasir's FIU OneDrive into the target folder layout safely, by inventory, proposal, dry run and approved move, never deleting anything. Use when Yasir or a harness says "organise my OneDrive", "file this", "clean up the FIU folders", "arrange my files", or when new files land in FIU/TODO and need a home.
---

# OneDrive filing (Codex)

**Move, never delete. Propose before moving. Log every move.** OneDrive keeps version history, so a
move is recoverable; a delete may not be.

Mac path, confirm on first run: `~/Library/CloudStorage/OneDrive-FloridaInternationalUniversity/`.
Target layout: `TARGET_TREE.md` in this folder.

## Phase 1 · Inventory (read-only)

Walk the whole OneDrive. Write `FIU/05_Agents/Reorg/inventory_YYYY-MM-DD.csv` with one row per file:

`path, name, extension, size_kb, modified, sha256, duplicate_of`

`duplicate_of` is the path of an identical file (same sha256), else blank. Skip `.DS_Store` and
`~$` temp files but count them. Copy the CSV to the private Google Drive folder for Claude.

**Stop here on the first run.** Report: total files, total size, top-level folders with counts,
duplicate groups, files over 100 MB.

## Phase 2 · Proposal

Write `FIU/05_Agents/Reorg/proposal_YYYY-MM-DD.csv`:

`current_path, proposed_path, rule, confidence`

| Rule | Goes to |
|---|---|
| Course code in name or folder (MAN, GEB, QMB, ISM...) | `01_Coursework/<term>/<code>/` |
| Proposal, manuscript, dissertation, chapter, instrument, survey, codebook | `02_Research/<project>/` |
| Reading PDF, article, book chapter, NotebookLM source | `02_Research/Reading_Library/` |
| Tuition, fees, financial aid, loan, FAFSA, payment, receipt | `03_Program_Admin/Finance_PRIVATE/` |
| IRB, consent, protocol, approval letter | `03_Program_Admin/IRB/` |
| Academic CV, teaching statement, reference letter, adjunct application | `04_Academic_Career/` |
| Industry resume, cover letter, job application | `_OUT_OF_LANE_INDUSTRY/` (Yasir moves it out) |
| Identical copy of another file (same sha256) | `_TO_BE_DELETED_REVIEW/duplicates/` |
| Name has `old`, `copy`, `backup`, `superseded`, or an older `vN` beside a newer one | `_TO_BE_DELETED_REVIEW/superseded/` |
| Anything you are not sure of | `_UNSORTED_REVIEW/` |

`confidence` is `high`, `medium` or `low`. Every `low` goes to `_UNSORTED_REVIEW/`, never a guess.
Data files with participant responses (Qualtrics, Prolific, CSV exports from the study) go to
`02_Research/<project>/Data_PRIVATE/` and are never copied anywhere else.

Copy the proposal to the private Drive folder. Claude reviews it and marks changes. **Wait for Yasir's
"apply" before Phase 3.**

## Phase 3 · Apply (only after Yasir says apply)

1. Create the target folders.
2. Move files exactly as the approved proposal says. Plain move, same OneDrive account, no copies.
3. Write `FIU/05_Agents/Reorg/moves_YYYY-MM-DD.csv`: `from, to, status` (`moved` or the error).
4. Never move a file that is open, locked or still syncing. Mark it `skipped` and say why.
5. Never rename a file except to resolve a name collision, by adding ` (2)`.

## Phase 4 · Verify and report

Re-run the inventory. Report: files moved, skipped, left in `_UNSORTED_REVIEW/`, now in
`_TO_BE_DELETED_REVIEW/`, and any file count that changed (it must not drop). Write the done note.

## Ongoing filing

Each harness: anything new in `FIU/TODO/` older than 7 days and marked final gets filed by the same
rules. Working drafts stay in `FIU/TODO/<COURSE>/WORKING` until Yasir says they are final.
