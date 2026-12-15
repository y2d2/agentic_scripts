# Task Plan: Merge, key-hygiene, submodule bump (task 18/19)

**Purpose:** Land the finished feature branch on `main`, record the key-hygiene verification evidence (plan Task 4), and advance the parent `agentic_scripts` submodule pointer (high-level plan Task 1 acceptance: "submodule pointer in `agentic_scripts` is updated and pushed").

## Objective

`origin/main` of `y2d2/mail-keeper` contains all 17 feature commits behind a merge commit; the verification evidence (clean `git status`, no tracked data paths, tracked `mbsync/` file list) is quoted in the result report; the parent repo's `repos/mail-keeper` gitlink points at the new `main` SHA, committed and pushed.

## Context

- **Mail-keeper repo:** `/workspace/Python/mail-keeper`. Feature branch `feat/mbsync-docker-port` holds Tasks 1–17 (17 commits). `main` should still be at `8a47e49` (verify; if `origin/main` advanced in the meantime, `git pull --ff-only` on main first and note it in the report).
- **Parent repo:** `/workspace/Python/agentic_scripts` on branch `feature/roadmap-dev-workflow` (clean — verify). Its submodule worktree is `/workspace/Python/agentic_scripts/repos/mail-keeper` (currently `8a47e49`, `heads/main`).
- **Do not run any destructive git command** (`reset`/`clean`/`rebase`/`amend`); `git branch -d` on the locally-merged feature branch is the only deletion and is safe (merged into main).
- Leave the REMOTE feature branch in place (no `--delete`); the user may want to inspect it.
- No file changes in this task — git operations + verification only.

## Tasks

### Task 18: Merge + verify + bump
- **Files:** (none — git operations on both repos)
- **Do:**
  1. In `/workspace/Python/mail-keeper`: `git status --porcelain` → must be empty; record `git rev-parse feat/mbsync-docker-port` (call it `<FEAT_SHA>` — quote it in the report).
  2. **Key-hygiene verification** (quote every output verbatim in the report — this is the plan Task 4 evidence):
     - `git status --porcelain` → expected empty
     - `git ls-files | grep -E '(^|/)(tokens|backup|notmuch)/' || echo NO-DATA-PATHS-TRACKED` → expected `NO-DATA-PATHS-TRACKED`
     - `git ls-files mbsync/` → the 10 ported files + `setup.sh` (11 lines, no data files)
     - `git log --oneline origin/main..feat/mbsync-docker-port` → the 17 commits
  3. **Merge + push:**
     ```bash
     git checkout main && git pull --ff-only
     git merge --no-ff feat/mbsync-docker-port -m "OC: Merge feat/mbsync-docker-port — mbsync docker pipeline (code-only, data external)"
     git push origin main
     git branch -d feat/mbsync-docker-port
     ```
  4. **Verify main:** `git rev-parse main` equals `git ls-remote origin main` (one line each, quote both); `git branch -r --contains <FEAT_SHA>` → includes `origin/main`.
  5. **Bump the parent submodule:**
     ```bash
     git -C /workspace/Python/agentic_scripts/repos/mail-keeper fetch origin
     git -C /workspace/Python/agentic_scripts/repos/mail-keeper checkout main
     git -C /workspace/Python/agentic_scripts/repos/mail-keeper pull --ff-only
     git -C /workspace/Python/agentic_scripts add repos/mail-keeper
     git -C /workspace/Python/agentic_scripts commit -m "OC: Bump mail-keeper submodule (mbsync docker port)"
     git -C /workspace/Python/agentic_scripts push
     ```
  6. **Verify parent:** `git -C /workspace/Python/agentic_scripts status --porcelain` → empty; `git -C /workspace/Python/agentic_scripts diff HEAD~1 HEAD -- repos/mail-keeper` → gitlink changed to the new mail-keeper main SHA (quote it).
- **Acceptance:**
  1. `origin/main` of mail-keeper advanced to the merge commit and contains `<FEAT_SHA>` (evidence quoted).
  2. Key-hygiene evidence quoted: empty `git status`, `NO-DATA-PATHS-TRACKED`, 11 tracked `mbsync/` files, 17 feature commits listed.
  3. Parent gitlink bumped + committed + pushed; parent `git status` clean; diff of the bump quoted.
  4. No destructive git operation used (the report lists the exact commands run).

## Out of Scope

- Editing any file in either repo; deleting the remote feature branch; merging `feature/roadmap-dev-workflow` into the parent's `main` (that is the user's); the GitHub archive (operator O2).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_18_merge_key_hygiene_bump.md` (standard format — this report carries the plan Task 4 verification evidence; quote ALL outputs).
