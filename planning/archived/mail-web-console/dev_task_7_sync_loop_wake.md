# dev Output — Task: sync-loop wake (trigger file + chunked wait)

**Task:** #7    **Session:** ses_d7b6dfd5bffeoIcuEzUsc6CsdS    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol

## Summary

Implemented the wake contract in `/workspace/Python/mail-keeper` (`docker/sync-loop.sh`, branch `feat/web-console`): (a) the single `sleep $MAIL_SYNC_INTERVAL & wait` is replaced by `chunked_wait` — `MAIL_SYNC_INTERVAL` in `MAIL_SYNC_WAKE_INTERVAL` chunks (default 5, validated: unset → silently 5, set-but-invalid/empty → one warning line + 5), each chunk using the same `sleep N & wait $!` pattern so TERM stays responsive, with `handle_trigger` after every chunk; (b) trigger consumption is in-memory (`HANDLED` = last consumed mtime via `stat -c %Y`, `SUPPRESS` = per-interval busy-skip suppression, both reset at process start) — busy-skip → trigger stays pending and is re-evaluated from the next interval (never lost, never doubled, no concurrent cycles); the loop never deletes `run/sync.trigger` (ro mount); (c) `cycle` reworked without the subshell to report `CYCLE_RAN` (1 ran / 0 skipped) while keeping the exact lock protocol (ro `exec 9<` + `flock -n 9`, explicit `exec 9>&-` close, busy = exit 0, same log lines); (d) `fix_group_read` extended with `find "$BACKUP_DIR" -type d ! -perm -g=w -exec chmod g+w {} +` (existing two lines untouched); (e) `LOCK_FILE`/`TRIGGER_FILE` became env-overridable with the old hardcoded defaults (dock never sets them); (f) header spec updated (CYCLE steps 1/5, new WAKE section, MODES loop line, ENV section). Created `tests/test_sync_loop_wake.sh` — an 8-scenario, 37-assertion local bash harness (stubbed `mbsync`, local `flock` holders, no network/docker/live mirror) proving all four lifecycle cases plus the permission fix, invalid-interval fallback, TERM latency, and `once`/`check` regressions. Three consecutive full harness runs: 37/37 PASS, exit 0, 44–45 s each. Both files shellcheck-clean (0.9.0) and `bash -n`-clean. Committed (message: `OC: mail-web-console: sync-loop wake (run/sync.trigger + chunked wait) + fix_group_read g+w on Maildir dirs`) and pushed to `origin/feat/web-console`; working tree clean.

**Harness interpretation note (for orchestrator review):** the plan fixes the final loop as `while :; do cycle || true; chunked_wait; done`, i.e. a top-of-loop cycle runs at the start of **every** interval — so the plan's literal "exactly ONE 'cycle start' total" (t2) / "exactly ONE new 'cycle start'" (t4) wordings are unsatisfiable as written. The harness asserts the equivalent intent, documented in the harness header: t2 expects 2 then 3 total starts (one EXTRA for the two rapid triggers + the background interval cycles); t4 expects 2 after restart (the fresh process's own initial cycle + exactly one extra for the stale trigger); t3 proves the pending trigger was (not) consumed by counting starts inside a window where no interval cycle is due (derived from the stub's 1 s lower bound per cycle). t4's "none after one more interval" (60 s) is asserted over a 2.5 s no-re-fire window to keep the harness under budget. All other plan assertions (wake ≤ 2.5 s at 1 s chunks, busy-skip ≤ 3 s, trigger consumed ≤ ~3 s after release, warning line count, TERM ≤ 1.5 s with exit 0, `once`/`check` contracts) are implemented verbatim.

## Files

| File | Action | Why |
|---|---|---|
| `docker/sync-loop.sh` | modify | Wake contract (chunked wait + `run/sync.trigger` + in-memory `HANDLED`/`SUPPRESS`/`CYCLE_RAN`), `fix_group_read` g+w on Maildir dirs, `LOCK_FILE`/`TRIGGER_FILE` env overrides, header spec updates |
| `tests/test_sync_loop_wake.sh` | create | 8-scenario local lifecycle harness (37 assertions, stubbed mbsync, `flock` holders, no network/docker) proving the wake contract, coalescing, busy-suppression, restart-staleness, g+w fix, fallback, TERM, and `once`/`check` regressions |

## Build / Tests

- `bash -n docker/sync-loop.sh`: PASS
- `shellcheck docker/sync-loop.sh` (ShellCheck 0.9.0): PASS — clean, zero findings
- `shellcheck tests/test_sync_loop_wake.sh` (ShellCheck 0.9.0): PASS — clean (file-level `disable=SC2317` for the EXIT-trap cleanup idiom, info-level false positive)
- `bash tests/test_sync_loop_wake.sh`, run 1 (from repo root): PASS — 37/37 assertions PASS, 0 FAIL, exit 0, 44.5 s
- `bash tests/test_sync_loop_wake.sh`, run 2: PASS — exit 0, ALL PASS, ~44 s
- `bash tests/test_sync_loop_wake.sh`, run 3: PASS — 37/37 PASS, 0 FAIL, exit 0, ~44 s
- Notable measurements: t7 TERM during a chunk → exit 0 in 3 ms with `signal received - exiting` logged; t3 busy window → 6 `skip: sync lock busy` lines, zero cycle starts while held, trigger consumed ~0.3–2.5 s after release; t1 idle window → zero cycle starts, trigger wake well inside 2.5 s at 1 s chunks
- Commit + push (dispatch-gated: no runner owns git → dev commits): PASS — commit message `OC: mail-web-console: sync-loop wake (run/sync.trigger + chunked wait) + fix_group_read g+w on Maildir dirs` on `feat/web-console`, pushed to `origin/feat/web-console` (base `61afe79`); `git status` clean afterwards

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_sync_loop_wake.sh` → all PASS, exit 0 (run from the repo root; the harness references the script by path `docker/sync-loop.sh`). | PASS | 3 consecutive runs, 37/37 assertions, exit 0; harness derives the repo root from its own location, so it also works when run exactly as `bash tests/test_sync_loop_wake.sh` from the repo root |
| 2. | The harness never needs network, docker, or the live mirror; total runtime < ~60 s. | PASS | mbsync is stubbed (1 s per sync, instant `-l`), lock holders are local util-linux `flock`; runs at 44.5 s / ~44 s / ~44 s — no network, no docker |
| 3. | `git diff` on `docker/sync-loop.sh` shows ONLY the wake/trigger/`fix_group_read`/overrides/header changes (report the diff stat; anything else is a defect). | PASS | Diff stat: `docker/sync-loop.sh \| 131 +++++++++++++----- 1 file changed, 112 insertions(+), 19 deletions(-)`. Line-by-line review: changes are confined to the header spec block (CYCLE steps 1/5, new WAKE section, MODES loop line, ENV), the `LOCK_FILE`/`TRIGGER_FILE` override lines, wake state vars + `normalize_wake_interval`, the `fix_group_read` g+w line (+comment), the `cycle` rework (subshell removed, `CYCLE_RAN`), new `handle_trigger`/`chunked_wait`, and the final loop line. Unchanged (byte-identical): ROLE/SECURITY header, `set -euo pipefail`, `umask 027`, `render_isyncrc`, `ensure_store_roots`, `work`, the trap, and the `once`/`check` mode blocks; the lock protocol (ro open + `flock -n`), mbsync invocation, and log contract are preserved |
| 4. | Diff of the whole repo shows exactly your two files. | PASS | `git diff --stat 61afe79..HEAD` → exactly `docker/sync-loop.sh` + `tests/test_sync_loop_wake.sh` (2 files changed, 608 insertions(+), 19 deletions(-)); working tree clean |

## Blockers

None.

## Next Steps

- Task 8 (index-loop chmod) is a different file — no coupling beyond convention; can proceed.
- Dock-host verification of "~10 s on the idle dock" is operator O2 (the harness proves wake at 1 s chunks locally — t1; the dock sets no `MAIL_SYNC_WAKE_INTERVAL`, so its default 5 s chunks apply).
- The web side (Task 3, `src/mail_keeper/web/api_write.py`) writes `<run_dir>/sync.trigger` — that name/contract (mtime identity, 0644, informational ISO-8601 content) is now consumed by the loop; it was not renamed and the loop never deletes it.
- Staleness behavior is live by design: a trigger surviving a container restart fires exactly one extra (idempotent) cycle after restart (t4) — mbsync transfers only new/changed mail.
