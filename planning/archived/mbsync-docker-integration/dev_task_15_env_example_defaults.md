# dev Output — Task: .env.example data layout (task 15/19)

**Task:** #15    **Session:** ses_d88faf558ffePHB1EP87owWL23    **Date:** 2026-12-15

**Skills:** dev-agent-base, user-interaction-protocol, install-policy, python-dev-loop

## Summary

Rewrote `/workspace/Python/mail-keeper/.env.example` with exactly the content specified in the task plan: the `MAIL_INDEX_DB`/`MAIL_MAIL_ROOT` documented defaults now follow the mbsync data layout (`/root/mail-backup/notmuch`, `/root/mail-backup/backup` — the `MBSYNC_DATA_DIR` layout from Tasks 13/14's code defaults), with a comment block documenting the `$MBSYNC_DATA_DIR` knob (default `~/mail-backup`) and the ABSOLUTE-path warning (python-dotenv does not expand `~`). All lines remain commented out (example file, never a live `.env`); `MAIL_OWNER_ADDRESS` and `MAIL_PROCESSED_LOG` are byte-identical in value to before; the old `/workspace/docker/mbsync/…` paths are fully gone. Full suite stayed green (179 passed, matching baseline). Committed on `feat/mbsync-docker-port` (commit message: `OC: Update .env.example to the mail-backup data layout (MBSYNC_DATA_DIR)`) and pushed.

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/Python/mail-keeper/.env.example` | modify | Document the new external data layout (`$MBSYNC_DATA_DIR`, default `~/mail-backup`) for the reader-side overrides, with an absolute-path warning for dotenv |

`git diff` confirmed the change is exactly: −2 lines (the two old `docker/mbsync` defaults), +5 lines (the 3-line comment block + 2 new default lines); no other file touched.

## Build / Tests

- `grep -n 'mail-backup/notmuch' .env.example`: PASS — `5:# MAIL_INDEX_DB=/root/mail-backup/notmuch` (rc=0)
- `grep -n 'mail-backup/backup' .env.example`: PASS — `6:# MAIL_MAIL_ROOT=/root/mail-backup/backup` (rc=0)
- `grep -n 'docker/mbsync' .env.example`: PASS — no output, rc=1 (no old path remains)
- `grep -n 'MBSYNC_DATA_DIR' .env.example`: PASS — `2:# The index/mail-root defaults follow the mbsync data layout: $MBSYNC_DATA_DIR` (rc=0)
- Full suite `uv run pytest -q` (repo root): PASS — tail:
  ```
  ........................................................................ [ 40%]
  ........................................................................ [ 80%]
  ...................................                                      [100%]
  179 passed in 28.64s
  ```
  (baseline was 179 passed; no regressions — consistent with the plan's note that no test reads `.env.example`)
- `git status --porcelain` after commit: PASS — empty (clean tree)
- Push: PASS — pushed to `github.com:y2d2/mail-keeper.git`, branch `feat/mbsync-docker-port` (pushed after commit; no rebase/amend/reset/clean used)

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `grep -q 'mail-backup/notmuch' .env.example && grep -q 'mail-backup/backup' .env.example` → both match. | PASS | Both match: line 5 (`# MAIL_INDEX_DB=/root/mail-backup/notmuch`) and line 6 (`# MAIL_MAIL_ROOT=/root/mail-backup/backup`) |
| 2. | `! grep -q 'docker/mbsync' .env.example` → no old path remains. | PASS | Zero matches (grep rc=1) |
| 3. | `grep -q 'MBSYNC_DATA_DIR' .env.example` → the layout knob is documented. | PASS | Matches line 2 of the new comment block |
| 4. | Full suite green: `uv run pytest -q`. | PASS | `179 passed in 28.64s` — identical to the 179-passed baseline |
| 5. | `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Update .env.example`. | PASS | `git status --porcelain` output empty; HEAD message: `OC: Update .env.example to the mail-backup data layout (MBSYNC_DATA_DIR)` (referred to by message, not SHA, per house rules) |

## Blockers

None. Pre-flight checks were clean: tree was empty and on `feat/mbsync-docker-port` before starting; only the in-scope file was modified; no real `.env` was created; no file outside the task's scope (incl. `opencode.jsonc` / agent definitions) was touched.

## Next Steps

- Task 16 (`setup.sh`) and tasks 17–19 of the "mbsync-docker-integration" work plan can proceed; `setup.sh` should create the real `.env` from this example on deployment hosts (per the plan's Out of Scope note).
- A fresh deployment's precheck/canary can now rely on the documented `~/mail-backup/…` layout without overrides.
