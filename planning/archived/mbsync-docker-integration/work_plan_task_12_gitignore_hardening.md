# Task Plan: .gitignore hardening (task 12/19)

**Purpose:** Defense in depth for the "the repo never adds and commits mail or token data" requirement — gitignore the mbsync data-style paths in the new repo (plan Tasks 2 + 4).

## Objective

Any data that ever appears under `mbsync/tokens/`, `mbsync/backup/`, `mbsync/notmuch/` (or the cron log / python bytecode) is untrackable by `git status`-visible means: `git check-ignore` reports it, and a careless `git add -A` cannot stage it.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. You are appending to the root `.gitignore` (current content: `.venv/`, `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.ruff_cache/`, `logs/`, `state/`, `sandbox/`, `.env`, `.env.local`).
- **No in-repo data dirs are created** (deliberate decision — data lives under `MBSYNC_DATA_DIR`, outside the repo; the high-level plan's "no files under tokens/backup/notmuch other than `.gitkeep`" acceptance is satisfied by having zero such files). These ignore rules are purely a guardrail.
- `mbsync/sync-cron.log` is written inside the repo dir by the ported `install-cron.sh` (parity with the old setup, where it is gitignored) — it must stay untracked too.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 12: Harden `.gitignore`
- **Files:** `.gitignore` (modify)
- **Do:** Append this block at the end of `.gitignore`:
  ```
  # mbsync host-side data (OAuth tokens, Maildir backup, notmuch index) — lives in
  # $MBSYNC_DATA_DIR (default ~/mail-backup), OUTSIDE the repo; these guards are
  # defense in depth against a careless `git add` of a local data dir.
  mbsync/tokens/
  mbsync/backup/
  mbsync/notmuch/
  mbsync/sync-cron.log
  mbsync/__pycache__/
  ```
  Then: `git add .gitignore && git commit -m "OC: Ignore mbsync data paths in .gitignore (defense in depth, data lives in MBSYNC_DATA_DIR)" && git push`
- **Acceptance:**
  1. `git check-ignore -v mbsync/tokens/yuri.durodie@vub.be.json mbsync/backup/yuri.durodie@vub.be/INBOX/cur/x mbsync/notmuch/xapian mbsync/sync-cron.log mbsync/__pycache__/foo.pyc` → exit 0, all five paths reported as ignored (`git check-ignore` tests hypothetical paths — it creates nothing).
  2. Nothing tracked under data paths: `! git ls-files | grep -E '(^|/)(tokens|backup|notmuch)/'`.
  3. `git status --porcelain` → empty.
  4. `git log --oneline -1` starts with `OC: Ignore mbsync data paths`.

## Out of Scope

- Creating any data dir or `.gitkeep`; the old repo's `.gitignore`; other ignore rules.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_12_gitignore_hardening.md` (standard format; quote the full `git check-ignore -v` output).
