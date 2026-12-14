# Task Plan: mail-keeper — push to user-created remote (Task 4)

**Purpose:** Push the finished standalone `mail-keeper` repo to its GitHub remote.

## Objective

Push branch `main` of `/workspace/Python/mail-keeper` (2 commits on top of the filtered
history; full suite green — verified in Tasks 2/3) to the empty private repo
`git@github.com:y2d2/mail-keeper.git`, which **the user is creating** (the dev agent must NOT
create it). If the remote is not yet available, report blocked — do not create it, do not push
anywhere else.

## Context

- Repo: `/workspace/Python/mail-keeper`, branch `main`. Tasks 2/3 already committed everything;
  the working tree must be clean before pushing (verify first).
- Remote URL: `git@github.com:y2d2/mail-keeper.git` (SSH; the parent repo's origin uses the
  same `git@github.com:y2d2/…` convention — SSH keys are already provisioned on this host).
- The remote is expected to be **empty** (0 refs). If it already contains refs, STOP and
  report (do not force-push).
- **Commit conventions:** no new commits in this task (only `git remote add` + `git push`);
  no destructive operations.
- **Never modify** `/workspace/Python/agentic_scripts`.

## Tasks

### Task 4a: Verify remote, add origin, push
- **Files:** none (git metadata only — `.git/config` of the new repo)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status` → must be fully clean; `git log --oneline
     -3` → expect [domain/README commit, restructure commit, filtered history…]. If the tree is
     dirty or the log is unexpected, STOP and report.
  2. `git ls-remote git@github.com:y2d2/mail-keeper.git; echo "exit=$?"`
     - `exit=0` and empty output → remote exists and is empty → proceed.
     - `exit=0` with refs → remote is NOT empty → STOP, report Blocker (list the refs).
     - `exit≠0` (repo missing / auth failure / DNS) → STOP, report Blocker: "remote
       y2d2/mail-keeper not yet created or unreachable" (the user creates it; include the raw
       error). Do NOT attempt to create the repo.
  3. `git remote add origin git@github.com:y2d2/mail-keeper.git`
  4. `git push -u origin main`
  5. Verify: `git ls-remote origin main` → SHA must equal `git rev-parse HEAD`;
     `git log --oneline origin/main | head -3` matches local.
- **Acceptance:**
  1. `git ls-remote origin main` prints exactly the local `git rev-parse HEAD` SHA.
  2. `git status` still fully clean; `git branch --show-current` = `main` with upstream
     `origin/main`.
  3. Result report includes the pushed SHA (for the parent's submodule pin in Task 8).

## Out of Scope

- Creating the GitHub repo (user-owned). Any commit/branch change. Force-push (never). Changes
  to the parent repo or any other repo.

## Notes

- If step 2 fails because the user has not created the repo yet, the Blocker is expected and
  non-fatal to the overall plan: Task 8 (parent submodules) simply waits; re-run this task after
  the repo exists (it is idempotent — re-check step 2, then steps 3–5; `git remote add` is
  skipped if `origin` already exists).
