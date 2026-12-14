# Task Plan: Parent hygiene — track plans, discard stale results (Task 1)

**Purpose:** Clean the parent working tree of untracked artifacts from earlier sessions before
the spin-out work starts.

## Objective

In `/workspace/Python/agentic_scripts` (branch `feature/roadmap-dev-workflow`, currently up to
date with origin), make the working tree fully clean by (a) committing the pending PLAN files
from the `agent-model-slot` run and (b) deleting the stale dev RESULT reports, per the user's
explicit decision of 2026-12-03: *"the plans need to be tracked. The results can be discarded."*

## Context

- Repo: `/workspace/Python/agentic_scripts`. Do NOT touch any other file, directory, or repo.
- Current untracked files (verified 2026-12-03):
  - `planning/archived/agent-model-slot/work_plan.md` — **PLAN → track (git add)**
  - `planning/archived/agent-model-slot/work_plan_task_1_unpin_model.md` — **PLAN → track**
  - `planning/archived/agent-model-slot/work_plan_task_2_live_verify.md` — **PLAN → track**
  - `planning/archived/agent-model-slot/lightweight_dev_task_1_unpin_model.md` — **RESULT → delete**
  - `planning/archived/agent-model-slot/lightweight_dev_task_2_live_verify.md` — **RESULT → delete**
  - `planning/mail-keeper-pruning/lightweight_dev_task_1_prune_module.md` — **RESULT → delete**
  - `planning/mail-keeper-pruning/lightweight_dev_task_2_runner_hook.md` — **RESULT → delete**
  - `planning/mail-keeper-pruning/lightweight_dev_task_3_skill_doc.md` — **RESULT → delete**
  - (The five `work_plan*.md` files already in `planning/mail-keeper-pruning/` are tracked —
    leave them.)
- This repo tracks `planning/` content by convention (194 tracked files include many planning
  docs). Committing plan files is normal repo maintenance, not a task deliverable.
- Git conventions (skill: git-workflow): `OC:` commit prefix; push after commit; no destructive
  git operations (the deletions here are of untracked files the user explicitly approved for
  discarding — a plain `rm`, not a git reset/checkout/clean).

## Tasks

### Task 1: Commit pending plans, delete stale results
- **Files:** the 8 files listed above (add 3, delete 5)
- **Do:**
  1. `cd /workspace/Python/agentic_scripts && git status` — confirm the untracked set matches the
     list above. If there are OTHER untracked/modified files, STOP and report them in Blockers
     instead of proceeding.
  2. `git add planning/archived/agent-model-slot/work_plan.md planning/archived/agent-model-slot/work_plan_task_1_unpin_model.md planning/archived/agent-model-slot/work_plan_task_2_live_verify.md`
  3. `rm planning/archived/agent-model-slot/lightweight_dev_task_1_unpin_model.md planning/archived/agent-model-slot/lightweight_dev_task_2_live_verify.md planning/mail-keeper-pruning/lightweight_dev_task_1_prune_module.md planning/mail-keeper-pruning/lightweight_dev_task_2_runner_hook.md planning/mail-keeper-pruning/lightweight_dev_task_3_skill_doc.md`
  4. `git commit -m "OC: Track agent-model-slot plan; discard stale dev result reports"`
  5. `git push`
- **Notes:** Nothing else in the tree may change. Do not `git add -A`. Do not rebase/checkout/
  reset.
- **Acceptance:**
  1. `git status` output is `nothing added to commit but ... untracked files: (none)` — i.e. a
     fully clean working tree (no untracked, no modified).
  2. `git log -1 --format=%s` equals the commit message above; `git push` exited 0.
  3. `planning/archived/agent-model-slot/` now contains exactly the 3 `work_plan*.md` files.

## Out of Scope

- Any content editing of the plan files. Any other cleanup (logs, sandbox, state).

## Notes

- The 3 deleted result files are sub-agent result reports (format per skill:
  sub-agent-communication) — they were already superseded by their archived run; deletion is
  user-approved. If `git status` at step 1 shows an unexpected extra untracked file, report it
  as a Blocker (do not delete or add anything beyond the listed 8 files).
