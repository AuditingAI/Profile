---
name: harness-run
description: Run a dated work harness that Claude wrote for Codex and Antigravity: install the latest skills, follow the runbook task by task, keep the status board current, and finish with a done note. Use when Yasir says "run the harness", "start this week's harness", "what's on the board", or pastes a Codex work order.
---

# Harness run (Codex leads, Antigravity assists)

A harness is a dated folder Claude writes to the private Google Drive folder
"Research Master Plan 2026-11-21 (private)". It always holds:

| File | What it is |
|---|---|
| `README` | The goal of this period in three lines, and the hard limits |
| `MANIFEST` | Every file in the harness: name, purpose, where it goes in OneDrive |
| `RUNBOOK` | The tasks, in order, each with an owner, input, output and "done when" |
| `STATUS_BOARD` | One row per task: `not started` · `in progress` · `done` · `blocked (why)` |
| `TOPICS` | Scholar sweep topics for this period (private; may name unpublished lanes) |
| `DONE_NOTE_TEMPLATE` | The format in `AGENTS.md` section 4 |

## Steps

1. **Install first.** Pull the repo (`git pull --rebase origin claude/scholar-links-review-Plgk6`) and copy
   `dba/AI_RUNBOOKS/AGENT_SKILLS/AGENTS.md` and `dba/AI_RUNBOOKS/AGENT_SKILLS/.agents/` to the OneDrive
   root, overwriting the old copies. Report the commit hash you installed from.
2. **File the harness.** Download the harness folder from Drive to `FIU/05_Agents/Harness/<folder name>/`.
   Put a copy of `STATUS_BOARD` in `FIU/00_READ_FIRST/`.
3. **One task at a time, in runbook order.** Before each task, set it `in progress`. After, set `done`
   with the output path, or `blocked` with the reason. Never mark `done` without the output file existing.
4. **Antigravity tasks:** hand Antigravity the task line and tell it to load the `scholar-sweep` skill.
   Collect its file and done note.
5. **Stop at every "Yasir decides" line.** Do not guess past it.
6. **Close out.** Copy the updated `STATUS_BOARD` and every output to the harness folder on Drive, then
   write your done note.

## Never

- Never skip the install step; stale skills are how agents drift.
- Never edit `RUNBOOK` or `TOPICS`. If a task is wrong, mark it `blocked` and say why. Claude fixes it.
- Never commit anything from the harness to the public repo. The harness is private.
