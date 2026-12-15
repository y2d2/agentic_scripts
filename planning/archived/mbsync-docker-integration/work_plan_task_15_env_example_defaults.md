# Task Plan: .env.example data layout (task 15/19)

**Purpose:** Make `.env.example` document the new external data layout for the reader-side overrides (plan Task 2).

## Objective

`.env.example`'s `MAIL_INDEX_DB`/`MAIL_MAIL_ROOT` documented defaults follow the `MBSYNC_DATA_DIR` layout (`~/mail-backup/{notmuch,backup}`), with a clear note that uncommented values must be absolute paths (dotenv does not expand `~`) and that the code defaults already implement the same layout.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. Current file (5 lines):
  ```
  # Mail-keeper workflow (defaults shown; uncomment to override)
  # MAIL_INDEX_DB=/workspace/docker/mbsync/notmuch
  # MAIL_MAIL_ROOT=/workspace/docker/mbsync/backup
  # MAIL_OWNER_ADDRESS=yuri.durodie@vub.be
  # MAIL_PROCESSED_LOG=/workspace/Obsidian/config/email-processing-log.jsonl
  ```
- The code defaults (Tasks 13/14) are `Path.home() / "mail-backup" / ...` — i.e. `~/mail-backup/...` expanded. `.env` values are loaded by python-dotenv, which does **not** expand `~` — so the example must warn to use absolute paths.
- No test reads `.env.example` (verified by grep) — the suite must simply stay green.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 15: Rewrite `.env.example` defaults
- **Files:** `.env.example` (modify)
- **Do:** Replace the file content with:
  ```
  # Mail-keeper workflow (defaults shown; uncomment to override)
  # The index/mail-root defaults follow the mbsync data layout: $MBSYNC_DATA_DIR
  # (default ~/mail-backup — see mbsync/). If you uncomment a value below, write an
  # ABSOLUTE path (dotenv does not expand ~); as root that is /root/mail-backup/…
  # MAIL_INDEX_DB=/root/mail-backup/notmuch
  # MAIL_MAIL_ROOT=/root/mail-backup/backup
  # MAIL_OWNER_ADDRESS=yuri.durodie@vub.be
  # MAIL_PROCESSED_LOG=/workspace/Obsidian/config/email-processing-log.jsonl
  ```
- **Acceptance:**
  1. `grep -q 'mail-backup/notmuch' .env.example && grep -q 'mail-backup/backup' .env.example` → both match.
  2. `! grep -q 'docker/mbsync' .env.example` → no old path remains.
  3. `grep -q 'MBSYNC_DATA_DIR' .env.example` → the layout knob is documented.
  4. Full suite green: `uv run pytest -q`.
  5. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Update .env.example`.
- **Do:** (commit) `git add .env.example && git commit -m "OC: Update .env.example to the mail-backup data layout (MBSYNC_DATA_DIR)" && git push`

## Out of Scope

- `MAIL_OWNER_ADDRESS` / `MAIL_PROCESSED_LOG` values (unchanged); creating a real `.env` (setup.sh's job on a deployment host).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_15_env_example_defaults.md` (standard format; quote grep outputs + pytest tail).
