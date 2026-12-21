---
name: scholar-sweep
description: Run a Google Scholar sweep for Yasir's DBA research by topic name, capture every hit in the fixed row format with a resolving URL, and save the result where Claude and Codex can read it. Use when Yasir says "run the Scholar sweep", "search Scholar for <topic>", "Antigravity sweep", "find papers on <topic>", or when a harness runbook lists a sweep. Captures and characterises sources only; never synthesises.
---

# Scholar sweep (Antigravity)

**Your job is capture, not judgment.** You find papers, record them in a fixed format, and prove each one
exists. Claude triages them against the research argument. Yasir decides what is read.

## Step 0 · Load the topic list

1. If a harness is running, use its `TOPICS.md` (private, in the harness folder). It names the topics and
   the exact query strings for this period. **Search by topic name, never by a code number.**
2. If no harness names topics, use the standing set below.

| Topic | Query string (paste as-is into scholar.google.com) |
|---|---|
| Algorithm aversion and appreciation | `"algorithm aversion" OR "algorithmic appreciation" expert judgment` |
| LLM sycophancy | `sycophancy OR "sycophantic" "language model"` |
| Model collapse and recursive training | `"model collapse" OR "self-consuming" OR "recursive training" language model` |
| Auditor skepticism and AI reliance | `auditor "professional skepticism" "artificial intelligence" reliance` |
| Human auditor anchoring | `("anchoring bias" OR "audit judgment" OR "auditor judgment") AND (auditor OR audit OR assurance)` |

## Step 1 · Search

For each topic: open `https://scholar.google.com`, paste the query, set **Since 2024** unless the topic says
otherwise, and read the **first two pages** (20 results). Do not log in to anything. Do not download PDFs
behind a paywall.

## Step 2 · Capture each relevant hit as one row

Skip obvious noise (for example "auditing" a machine-learning model for fairness, when the topic is human
auditors). **Count the skips**; the noise ratio is itself a finding.

| Field | Rule |
|---|---|
| `topic` | The topic name from Step 0 |
| `citation` | Authors, year, title, venue, exactly as Scholar shows them |
| `url` | Publisher or DOI page. **Open it.** If it does not load, drop the row |
| `doi` | If shown on the publisher page, else `not reported` |
| `access` | `open` · `FIU library` · `paywalled` |
| `type` | `empirical` · `experiment` · `survey` · `interview` · `review` · `conceptual` · `preprint` |
| `one_line` | One sentence from the abstract, quoted, in quotation marks. Not a paraphrase |
| `read_state` | Always `lead`. Only Yasir changes it |
| `captured` | Today's date and `Antigravity` |

A preprint (arXiv, SSRN, OSF) is allowed but must say `preprint` in `type`.

## Step 3 · Save

File name: `YYYY-MM-DD_scholar_sweep.md`, with this header, then one table per topic:

```
# Scholar sweep · YYYY-MM-DD · Antigravity
Topics run: <n> · Results viewed: <n> · Captured: <n> · Skipped as noise: <n> · Dropped (dead link): <n>
```

Save to OneDrive `FIU/02_Research/Scholar_Sweeps/`. Then copy it to the private Google Drive folder
"Research Master Plan 2026-11-21 (private)" so Claude can triage it. (If you cannot reach Drive, say so
in your done note; Codex will copy it.)

## Step 4 · Done note

Write the done note from `AGENTS.md` section 4. Under **Open**, list any topic where Scholar returned
nothing useful. That tells Claude the query needs rewriting.

## Never

- Never fill a field from memory. `not reported` is a valid value.
- Never write what a paper "shows" or "proves". Quote the abstract, nothing more.
- Never add a paper you did not open.
- Never paste research files, survey data or drafts into Scholar or any other site.
