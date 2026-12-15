# Task Plan: workflow index/mail-root defaults (task 14/19)

**Purpose:** Point the mail-keeper workflow's reader-side defaults at the new external data layout — `<home>/mail-backup/notmuch` (index) and `<home>/mail-backup/backup` (maildir) — so a fresh deployment's precheck/canary pass without overrides (plan Task 2).

## Objective

`src/mail_keeper/workflows/mail_keeper.py`'s `_DEFAULT_INDEX_DB` and `_DEFAULT_MAIL_ROOT` resolve via `Path.home()` to the `mail-backup` layout, and the module docstring's env section documents the new defaults. No behavior change: env still wins over defaults, and all other constants (`_DEFAULT_OWNER`, `_DEFAULT_PROCESSED_LOG`) stay as-is.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. Edits: lines 115–116 (the two constants) and lines 39–40 (module docstring env section). `Path` is already imported (line 66).
- The hermetic test suite never relies on these defaults (every test sets `MAIL_INDEX_DB`/`MAIL_MAIL_ROOT` to tmp paths — verified by grep), so the suite must simply stay green.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 14: Update workflow defaults in `mail_keeper.py`
- **Files:** `src/mail_keeper/workflows/mail_keeper.py` (modify)
- **Do:**
  1. Replace:
     ```python
     #: Defaults for the env-overridable paths (env wins; see module docstring).
     _DEFAULT_INDEX_DB = "/workspace/docker/mbsync/notmuch"
     _DEFAULT_MAIL_ROOT = "/workspace/docker/mbsync/backup"
     ```
     with:
     ```python
     #: Defaults for the env-overridable paths (env wins; see module docstring). The
     #: index/mail-root defaults follow the mbsync data layout: all host-side data lives
     #: outside the repo under MBSYNC_DATA_DIR (default ~/mail-backup; see mbsync/).
     _DEFAULT_INDEX_DB = str(Path.home() / "mail-backup" / "notmuch")
     _DEFAULT_MAIL_ROOT = str(Path.home() / "mail-backup" / "backup")
     ```
  2. Update the module docstring env section (lines 39–40) to the new defaults:
     ```
         MAIL_INDEX_DB       notmuch index dir   (default ~/mail-backup/notmuch)
         MAIL_MAIL_ROOT      maildir root        (default ~/mail-backup/backup)
     ```
     (keep the alignment of the following lines' columns as close as possible; a trailing comment `# follows the mbsync MBSYNC_DATA_DIR layout` is fine on one line if it fits).
  3. No other edit in this file.
  4. `git add src/mail_keeper/workflows/mail_keeper.py && git commit -m "OC: Point workflow index/mail-root defaults at the mail-backup data layout" && git push`
- **Acceptance:**
  1. `uv run python -c "from mail_keeper.workflows import mail_keeper as m; from pathlib import Path; assert m._DEFAULT_INDEX_DB == str(Path.home() / 'mail-backup' / 'notmuch'); assert m._DEFAULT_MAIL_ROOT == str(Path.home() / 'mail-backup' / 'backup'); print('defaults OK')"` → prints `defaults OK`.
  2. `! grep -n 'docker/mbsync' src/mail_keeper/workflows/mail_keeper.py` → no matches.
  3. Full suite green: `uv run pytest -q`.
  4. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Point workflow index/mail-root defaults`.

## Out of Scope

- `_DEFAULT_OWNER`, `_DEFAULT_PROCESSED_LOG`; the canary/detection logic; tests (no changes expected — if a test fails because of this change, STOP and report).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_14_workflow_defaults.md` (standard format; quote the assertion outputs + pytest tail).
