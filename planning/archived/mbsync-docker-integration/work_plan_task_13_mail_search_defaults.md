# Task Plan: mail-search mail-root default (task 13/19)

**Purpose:** Point the `mail-search` CLI's mail-root default at the new external data layout — `<home>/mail-backup/backup` — so a fresh deployment works without hand-written overrides (plan Task 2).

## Objective

`src/mail_keeper/mail/mail_search.py`'s `_DEFAULT_MAIL_ROOT` resolves to `Path.home() / "mail-backup" / "backup"` (matching the shell side's `MBSYNC_DATA_DIR` default `$HOME/mail-backup`). Nothing else in the module changes — in particular the `MAIL_INDEX_DB` resolution contract (env or `--index`, exit 1 when unset) is preserved verbatim per the global skill contract.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. The file is 679 lines; only line 84 (`_DEFAULT_MAIL_ROOT = "/workspace/docker/mbsync/backup"`) and its adjacent comment (lines 83–85) change. `Path` is already imported (line 65).
- The hermetic test suite never relies on this default (every test sets `MAIL_MAIL_ROOT` to a tmp path — verified by grep), so the suite must simply stay green.
- Env-var values are NOT `expanduser()`-ed (existing behavior; operators writing `.env` use absolute paths — documented in `.env.example`, Task 15).
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 13: Update `_DEFAULT_MAIL_ROOT` in `mail_search.py`
- **Files:** `src/mail_keeper/mail/mail_search.py` (modify)
- **Do:**
  1. Replace:
     ```python
     # Default maildir root and owner address (overridable via env; see the module docstring).
     _DEFAULT_MAIL_ROOT = "/workspace/docker/mbsync/backup"
     ```
     with:
     ```python
     # Default maildir root and owner address (overridable via env; see the module docstring).
     # The mail-root default follows the mbsync data layout: all host-side data lives
     # outside the repo under MBSYNC_DATA_DIR (default ~/mail-backup; see mbsync/).
     _DEFAULT_MAIL_ROOT = str(Path.home() / "mail-backup" / "backup")
     ```
  2. No other edit in this file.
  3. `git add src/mail_keeper/mail/mail_search.py && git commit -m "OC: Point mail-search mail-root default at the mail-backup data layout" && git push`
- **Acceptance:**
  1. `uv run python -c "from mail_keeper.mail import mail_search; from pathlib import Path; assert mail_search._DEFAULT_MAIL_ROOT == str(Path.home() / 'mail-backup' / 'backup'), mail_search._DEFAULT_MAIL_ROOT; print('default OK')"` → prints `default OK`.
  2. Contract preserved: `uv run python -c "from mail_keeper.mail import mail_search; import inspect; src = inspect.getsource(mail_search); assert 'index DB path unset (pass --index or set MAIL_INDEX_DB)' in src; print('contract OK')"` → prints `contract OK`.
  3. Full suite green: `uv run pytest -q` (baseline at `8a47e49` was green).
  4. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Point mail-search mail-root default`.

## Out of Scope

- `MAIL_INDEX_DB` defaulting (intentionally stays env-only per the skill contract); `reader.py`; `canary.py`; tests (no test changes expected — if a test fails because of this change, STOP and report rather than force it).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_13_mail_search_defaults.md` (standard format; quote the assertion outputs + pytest tail).
