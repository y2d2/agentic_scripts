# Task Plan: Push old repo's master (task 19/19)

**Purpose:** Push the single unpushed `master` commit of the old `y2d2/docker_mbsync` repo so that archiving it later cannot lose work (high-level plan Task 6, local half).

## Objective

`origin/master` of `y2d2/docker_mbsync` advances from `d5822c7` to `f8141a3`; `git log origin/master..master` is empty; the local working setup at `/workspace/docker/mbsync` (working tree, data, nothing else) is byte-for-byte untouched. The GitHub **archive** action itself is NOT part of this task — it is the user's O2, after the operator verifies the new setup.

## Context

- **Repo:** `/workspace/docker/mbsync` — remote `origin git@github.com:y2d2/docker_mbsync.git`. Currently on branch `feat/notmuch-index-and-corn…` (pushed, clean); local `master @ f8141a3` is ahead of `origin/master @ d5822c7` by exactly one commit.
- Verified during planning: `f8141a3` IS contained in the pushed `origin/feat/notmuch-index-and-cron` branch (`git merge-base --is-ancestor f8141a3 origin/feat/notmuch-index-and-cron` → true), so the push loses nothing and no merge work is needed.
- **This is the LIVE working setup's clone** — the only permitted action is `git push origin master` + `git fetch` + status/log checks. NO checkout, NO file edits, NO cron changes, NO `reset`/`clean`/`rebase`/`amend`.
- The mbsync crontab entry lives on the **docker host** (a different machine) — not verifiable from here; the push changes no local files, so the local setup is untouched by construction (prove with before/after `git status`).

## Tasks

### Task 19: Push `master` on the old repo
- **Files:** (none — git operations only in `/workspace/docker/mbsync`)
- **Do:**
  1. Baseline (quote in report): `git -C /workspace/docker/mbsync status --porcelain` → empty; `git -C /workspace/docker/mbsync log --oneline -1 origin/master` → `d5822c7…`; `git -C /workspace/docker/mbsync log --oneline origin/master..master` → the one unpushed commit `f8141a3`.
  2. `git -C /workspace/docker/mbsync push origin master`
  3. `git -C /workspace/docker/mbsync fetch origin`
  4. Post-state (quote in report): `git -C /workspace/docker/mbsync log --oneline origin/master..master` → EMPTY; `git -C /workspace/docker/mbsync rev-parse origin/master` → starts with `f8141a3`; `git -C /workspace/docker/mbsync status --porcelain` → still empty.
- **Acceptance:**
  1. The push succeeded (remote ref output quoted: `d5822c7..f8141a3 master -> master`).
  2. `git log origin/master..master --oneline` → empty.
  3. `git status --porcelain` before AND after → empty (working setup untouched).
  4. No checkout occurred: `git branch --show-current` is still `feat/notmuch-index-and-cron`.

## Out of Scope

- The GitHub archive action (user, O2); merging feature-branch content into `master` (unnecessary — commit already contained); any file or cron modification; touching the mail-keeper repo.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_19_push_old_repo_master.md` (standard format; quote all four command outputs).
