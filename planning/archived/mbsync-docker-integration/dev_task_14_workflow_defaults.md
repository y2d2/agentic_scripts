# dev Output — Task: workflow index/mail-root defaults (task 14/19)

**Task:** #14    **Session:** ses_d8916d737ffekVuWMPLVOYjFq6    **Date:** 2026-12-14

**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication

## Summary

Updated `src/mail_keeper/workflows/mail_keeper.py` per the task plan: the two reader-side default constants now resolve via `Path.home()` to the external `mail-backup` data layout (`_DEFAULT_INDEX_DB` → `~/mail-backup/notmuch`, `_DEFAULT_MAIL_ROOT` → `~/mail-backup/backup`), the constants' docstring comment was extended to document the mbsync `MBSYNC_DATA_DIR` layout, and the module docstring's env section (lines 39–40) documents the new defaults. No behavior change: env still wins over defaults; `_DEFAULT_OWNER`, `_DEFAULT_PROCESSED_LOG`, and all logic are untouched. Committed on `feat/mbsync-docker-port` (commit message: `OC: Point workflow index/mail-root defaults at the mail-backup data layout`) and pushed.

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/Python/mail-keeper/src/mail_keeper/workflows/mail_keeper.py` | modify | Point the workflow's default notmuch index dir and maildir root at `~/mail-backup/…` (mbsync data layout) and document the new defaults in the constants comment + module docstring env section |

## Build / Tests

- `uv run python -c "…assert m._DEFAULT_INDEX_DB == str(Path.home() / 'mail-backup' / 'notmuch'); …print('defaults OK')"`: PASS — printed `defaults OK`
- `! grep -n 'docker/mbsync' src/mail_keeper/workflows/mail_keeper.py`: PASS — no matches (old `/workspace/docker/mbsync` paths fully gone from the file)
- Full suite `uv run pytest -q` (repo root): PASS — `179 passed in 29.45s` (baseline was 179 passed; no regressions)
- `git status --porcelain` + `git log --oneline -1`: PASS — tree empty; HEAD commit message starts with `OC: Point workflow index/mail-root defaults`
- Push: PASS — `ba48c51..cce0b1d  feat/mbsync-docker-port -> feat/mbsync-docker-port` (pushed after commit; no rebase/amend/reset/clean used)

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `uv run python -c "from mail_keeper.workflows import mail_keeper as m; from pathlib import Path; assert m._DEFAULT_INDEX_DB == str(Path.home() / 'mail-backup' / 'notmuch'); assert m._DEFAULT_MAIL_ROOT == str(Path.home() / 'mail-backup' / 'backup'); print('defaults OK')"` → prints `defaults OK` | PASS | Output: `defaults OK` |
| 2. | `! grep -n 'docker/mbsync' src/mail_keeper/workflows/mail_keeper.py` → no matches | PASS | Zero matches; `git diff` confirms the only changed lines are the two constants (+ their comment) and docstring lines 39–40 |
| 3. | Full suite green: `uv run pytest -q` | PASS | `179 passed in 29.45s` — identical to the 179-passed baseline |
| 4. | `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Point workflow index/mail-root defaults` | PASS | `git status --porcelain` output empty; HEAD: `cce0b1d OC: Point workflow index/mail-root defaults at the mail-backup data layout` (referred to by message, not SHA, per house rules) |

## Blockers

None. Pre-flight checks were clean: tree was clean and on `feat/mbsync-docker-port` before starting; only the in-scope file was modified.

## Next Steps

- Task 15 onward in the "mbsync-docker-integration" work plan can proceed; a fresh deployment's precheck/canary should now pass without overrides (the plan's stated purpose for Task 2's precheck/canary).
