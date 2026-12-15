# Dev Agent Output - Task: mail-search mail-root default (task 13/19)

**Source Agent:** dev (subagent of planner-enhanced, "mbsync-docker-integration" work plan)
**Session:** ses_d8945e04cffeMaBkwfIfOWLwQk
**Date:** 2026-12-14
**Skills:** dev-agent-base, user-interaction-protocol

## Summary

Updated `_DEFAULT_MAIL_ROOT` in `src/mail_keeper/mail/mail_search.py` (branch `feat/mbsync-docker-port`) so the `mail-search` CLI's mail-root default resolves to `<home>/mail-backup/backup` — `str(Path.home() / "mail-backup" / "backup")` — matching the shell side's `MBSYNC_DATA_DIR` default `$HOME/mail-backup`, per the task plan's exact replacement text. The two-line change is line 84 (`_DEFAULT_MAIL_ROOT = "/workspace/docker/mbsync/backup"` → `str(Path.home() / "mail-backup" / "backup")`) plus its adjacent comment (the original 1-line comment gained 2 lines documenting that the default follows the mbsync data layout outside the repo). `Path` was already imported (line 65), so no import change was needed; no other edit was made in the file. Import-safety is preserved (no side effects on import — `Path.home()` is resolved at import time only into a plain string default, same pattern as before). The `MAIL_INDEX_DB` resolution contract (env or `--index`, exit 1 when unset) is preserved verbatim (contract string verified present at line 138 after the +2 line shift). The hermetic suite, which never relies on this default (every test sets `MAIL_MAIL_ROOT` to a tmp path), stays green: 179 passed. Committed with the plan's exact `OC:` message and pushed to `origin/feat/mbsync-docker-port`.

## Files

| File | Change |
|---|---|
| `/workspace/Python/mail-keeper/src/mail_keeper/mail/mail_search.py` | Modified — line 84 `_DEFAULT_MAIL_ROOT` re-pointed from the in-repo `/workspace/docker/mbsync/backup` to `str(Path.home() / "mail-backup" / "backup")`; adjacent comment extended by 2 lines documenting the mbsync data-layout rationale. Diff: 1 file changed, 3 insertions(+), 1 deletion(-). No other edits. |

Commit (referenced by message per dispatch constraint): `OC: Point mail-search mail-root default at the mail-backup data layout` — 1 file changed, 3 insertions(+), 1 deletion(-); pushed `feat/mbsync-docker-port` to `github.com:y2d2/mail-keeper.git`.

## Build / Tests

| Test / action | Result |
|---|---|
| AC1 — `uv run python -c "... assert mail_search._DEFAULT_MAIL_ROOT == str(Path.home() / 'mail-backup' / 'backup') ...; print('default OK')"` | PASS — printed `default OK` |
| AC2 — `uv run python -c "... assert 'index DB path unset (pass --index or set MAIL_INDEX_DB)' in src; print('contract OK')"` | PASS — printed `contract OK` |
| AC3 — full hermetic suite `uv run pytest -q` from repo root | PASS — `179 passed in 30.66s` |
| AC4 — `git status --porcelain` after commit+push | PASS — empty |
| AC4 — `git log --oneline -1` starts with `OC: Point mail-search mail-root default` | PASS — latest commit message: `OC: Point mail-search mail-root default at the mail-backup data layout` |
| Guardrail: tree clean at task start | PASS — `git status --porcelain` empty before the edit; branch `feat/mbsync-docker-port` confirmed |
| Guardrail: no rebase/amend/reset/clean | PASS — single ordinary commit + push only |
| Guardrail: import-safety + contract untouched | PASS — no import change (`Path` pre-existing at line 65); `MAIL_INDEX_DB` resolution code unmodified, contract string present; module docstring and everything below line 85 unchanged |

## Acceptance Verification

1. **Criterion (verbatim):** `uv run python -c "from mail_keeper.mail import mail_search; from pathlib import Path; assert mail_search._DEFAULT_MAIL_ROOT == str(Path.home() / 'mail-backup' / 'backup'), mail_search._DEFAULT_MAIL_ROOT; print('default OK')"` → prints `default OK`.
   **Output:**
   ```
   default OK
   ```
   **Result: PASS** — assertion held and `default OK` was printed.

2. **Criterion (verbatim):** Contract preserved: `uv run python -c "from mail_keeper.mail import mail_search; import inspect; src = inspect.getsource(mail_search); assert 'index DB path unset (pass --index or set MAIL_INDEX_DB)' in src; print('contract OK')"` → prints `contract OK`.
   **Output:**
   ```
   contract OK
   ```
   **Result: PASS** — the `MAIL_INDEX_DB` resolution contract (env or `--index`, exit 1 when unset) is present in the module source, unchanged by this edit.

3. **Criterion (verbatim):** Full suite green: `uv run pytest -q` (baseline at `8a47e49` was green).
   **Output (tail):**
   ```
   ........................................................................ [ 40%]
   ........................................................................ [ 80%]
   ...................................                                      [100%]
   179 passed in 30.66s
   ```
   **Result: PASS** — 179 passed, 0 failed, no skips/errors; suite stayed green.

4. **Criterion (verbatim):** `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Point mail-search mail-root default`.
   **Output:**
   ```
   (git status --porcelain: empty)
   OC: Point mail-search mail-root default at the mail-backup data layout
   ```
   **Result: PASS** — working tree clean after commit and push; latest commit message starts with the required `OC:` prefix text.

## Blockers

None.

## Next Steps (optional)

- Tasks 14–19 of the "mbsync-docker-integration" plan can proceed. Task 15 (`.env.example`) should document that env-var values are not `expanduser()`-ed — operators should write absolute paths for `MAIL_MAIL_ROOT` (the new default itself is a resolved absolute path, so fresh deployments work out of the box). No follow-up needed from this task.
