# FIU OneDrive · target layout (v2, 21 Dec 2026)

Replaces the September blueprint (`dba/FIU_Folder_Reorg_Blueprint.md`, built for the GEB 7913 term).
Proposed, not yet applied. Codex inventories first; the layout is adjusted to what is actually there.

```
OneDrive - Florida International University/
│
├── AGENTS.md                      ← installed from the repo; Codex and Antigravity read it
├── .agents/                       ← installed skills and workflows (hidden folder)
│
├── FIU/
│   ├── TODO/                      ← the inbox. Every agent writes finished output here first
│   │     <COURSE>/WORKING/        drafts Yasir is still editing
│   │
│   ├── 00_READ_FIRST/             ← what Yasir opens daily: this week's harness status board,
│   │                                open deadlines, the current calendar
│   │
│   ├── 01_Coursework/
│   │     2026_Fall/               MAN7275 · GEB7911 · GEB7915 · GEB7365
│   │     2027_Spring/             created when the Spring courses are known
│   │     2027_Summer/
│   │     Earlier_Terms/           one folder per earlier term, moved as-is, read-only
│   │
│   ├── 02_Research/
│   │     Dissertation/            anchoring, sycophancy and convergence (the three-link chain)
│   │       Data_PRIVATE/          study exports. Never uploaded, never shared
│   │     P1_Feasibility_Note/     AIB-LAC 2027 paper and session materials
│   │     Course_Papers/           proposals that may grow into papers (for example MAN 7275)
│   │     Other_Projects/          side lanes; names stay private
│   │     Scholar_Sweeps/          Antigravity captures, one file per sweep
│   │     Reading_Library/         PDFs and NotebookLM sources, by topic
│   │
│   ├── 03_Program_Admin/
│   │     Calendar_and_Syllabi/
│   │     IRB/
│   │     Finance_PRIVATE/         tuition, financial aid, loans. Never in the public repo
│   │     Correspondence/          saved emails with faculty and the program office
│   │
│   ├── 04_Academic_Career/        academic CV, teaching statement, references, adjunct applications
│   │
│   └── 05_Agents/
│         Harness/                 one dated folder per planning period
│         Logs/                    done notes from every agent
│         Reorg/                   inventory, proposal and move logs
│
├── _UNSORTED_REVIEW/              ← anything not classified with confidence
├── _TO_BE_DELETED_REVIEW/         ← duplicates and superseded copies. Yasir empties after 30 days
└── _OUT_OF_LANE_INDUSTRY/         ← industry resumes or applications found here. Yasir moves them out
```

## Why this shape

| Choice | Reason |
|---|---|
| `FIU/TODO/` kept as is | It is the official home set on 27 Nov 2026. Every work order already points to it |
| Courses by term | A term closes as a unit; `Earlier_Terms` becomes read-only history |
| `Data_PRIVATE` and `Finance_PRIVATE` named loudly | A folder name is the cheapest guard against uploading the wrong thing |
| `05_Agents` separate from the work | Agent logs never clutter course or research folders |
| Three review folders at the top | Nothing is lost, and everything uncertain is visible in one place |
