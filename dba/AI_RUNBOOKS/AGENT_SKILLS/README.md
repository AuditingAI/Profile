# Agent skills pack · Claude Code, Codex, Antigravity

**Built 21 December 2026.** One set of instructions, three agents. The repo is the source of truth;
Codex installs this pack into the FIU OneDrive at the start of every harness, so the agents on the Mac
always run the latest version.

## What gets installed where

| File in this folder | Installed to (Mac) | Read by |
|---|---|---|
| `AGENTS.md` | OneDrive root | Codex and Antigravity, automatically, every session |
| `.agents/skills/scholar-sweep/` | OneDrive root `.agents/skills/` | Antigravity |
| `.agents/skills/onedrive-filing/` (with `TARGET_TREE.md`) | same | Codex |
| `.agents/skills/harness-run/` | same | Codex |
| `.agents/workflows/scholar-sweep.md` | OneDrive root `.agents/workflows/` | Antigravity, as the `/scholar-sweep` command |

Claude Code reads its own skills from `.claude/skills/` in this repo. The `research` skill there now
picks up Antigravity's sweep files from the private Drive folder (Step 1b).

Format: each skill is a folder with a `SKILL.md` carrying `name` and `description` frontmatter, the
shared Agent Skills format that Claude Code, Codex and Antigravity all read. Antigravity loads
workspace rules from `AGENTS.md` and skills from `.agents/skills/` per its documentation
(antigravity.google/docs/rules and /docs/skills).

## The loop

```
Claude writes harness + TOPICS  →  private Drive folder
Codex installs this pack, files the harness, runs the runbook  →  OneDrive
Antigravity runs /scholar-sweep  →  OneDrive Scholar_Sweeps + Drive copy
Claude triages the sweep (research skill), updates the reading list, writes the next harness
Every agent ends with a done note  →  FIU/05_Agents/Logs + Drive
```

## How the pack gets better

| When | Who | What |
|---|---|---|
| An agent gets something wrong twice | Claude | Adds the rule to the skill that covers it, commits `[scholar]` |
| A query returns mostly noise for two sweeps | Claude | Rewrites it in the next harness `TOPICS` |
| A new kind of task appears | Claude | Writes a new skill folder here, Codex installs it next harness |
| Every harness | Codex | Reports the commit hash it installed, so drift is visible |

## Public and private

This folder is public. **Nothing private goes in it**: no Panther ID, contact details, loan or tuition
figures, unpublished research lanes, or names of faculty collaborators on unpublished work. Those live
in the harness `TOPICS` file and the private Drive folder only.
