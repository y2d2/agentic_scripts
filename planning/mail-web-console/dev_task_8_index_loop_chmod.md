# dev Output — Task: index-loop xapian g+w (chmod after `notmuch new`)

**Task:** #8    **Session:** ses_d7b427b86ffej283WK2zw08x09    **Date:** 2026-12-17

**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, coding-standards, git-workflow

## Summary

Modified `docker/index-loop.sh` (mail-keeper, branch `feat/web-console`, starting from clean tip `f26a79d`) so that after each **successful** `notmuch new` — still under the sync lock — the Xapian DB dir (`config path=` + `/xapian`) gets group write, completing the 2770/g+w permission chain for the web console's `notmuch tag`/write path (global plan finding 5). Details:

- **`grant_xapian_gw()`** (new function, documented header in the script's comment style): resolves `db_dir` from `$NOTMUCH_CONFIG` (`sed -n 's/^path=//p' | head -n1`, trailing whitespace trimmed); if `db_dir/xapian` exists → `chmod g+w`, failure → `log "warning: could not grant group write on xapian (permissions)"`; dir absent (fresh/empty index) → silent skip; the function **always returns 0** — a failed grant never fails the cycle.
- **`cycle()`:** the subshell now runs `notmuch new || exit $?` (explicit failure propagation, since a command now follows — a failed cycle can no longer be masked) and then `grant_xapian_gw`, i.e. the chmod **rides the successful cycle only** and executes while the lock is held.
- **`LOCK_FILE`** made env-overridable with the existing hardcoded default (`LOCK_FILE="${LOCK_FILE:-/mail/run/sync.lock}"`), mirroring the Task 7 `sync-loop.sh` convention; documented in the ENV header as dry-run-only (the dock never sets it).
- **Header docblock updated:** CYCLE section documents the chmod step (order, silent-skip, warning-only); SECURITY MODEL gains the "group write on the xapian DB dir … enables the web console's tag/remove writes — see the dock README 10b" line; ENV documents `LOCK_FILE`.
- **Unchanged (per plan):** lock protocol, `MAIL_INDEX_INTERVAL`, `once` mode, TERM/INT handling, `NOTMUCH_CONFIG` handling, the `notmuch new` invocation itself. `docker/sync-loop.sh` untouched (verified: `git diff` empty for it).
- Created `tests/test_index_loop_chmod.sh`, a hermetic bash harness mirroring `tests/test_sync_loop_wake.sh` conventions (`set -uo pipefail` no `-e`, `ROOT` from file location, `mktemp -d` + EXIT trap, `pass/fail/die`, `count()`, per-case sections): stubbed `notmuch` (creates `xapian/` 0750 + postlist file, `NOTMUCH_STUB_EMPTY=1` creates nothing), `notmuch-config` with `path=` in the scratch dir, `LOCK_FILE` override, real `flock` holder for the busy case.

## Files

| File | Action | Why |
|---|---|---|
| `docker/index-loop.sh` (mail-keeper) | modify | `g+w` on `xapian/` after a successful locked `notmuch new`; `LOCK_FILE` env override; header docblock (CYCLE + SECURITY MODEL + ENV) |
| `tests/test_index_loop_chmod.sh` (mail-keeper) | create | bash harness: happy path, idempotency, busy-path (no chmod), no-index-yet, chmod-failure (root-skip), static checks |

## Build / Tests

- `bash -n docker/index-loop.sh`: PASS
- `shellcheck docker/index-loop.sh` (v0.9.0): PASS
- `shellcheck tests/test_index_loop_chmod.sh` (harness self-lint): PASS
- `bash tests/test_index_loop_chmod.sh` (pre-commit): PASS — 19 PASS lines, 1 documented SKIP (t5, root), exit 0, real 3.6 s
- `bash tests/test_index_loop_chmod.sh` (post-commit re-run): PASS — same, real 3.3 s
- Harness case detail: t1 happy path 0750→770 g+w (5 assertions); t2 idempotent second run (3); t3 busy lock — exit 0, skip logged, no cycle start, stub never invoked, xapian left 0750 (5); t4 no index — exit 0, silent skip, no warning/crash (4); t5 chmod-failure — **SKIP** (root, see below); t6 bash -n + shellcheck (2)
- Git: committed only the two files, `OC:` prefix, pushed `f26a79d..8eca5a3` to `origin/feat/web-console`; tree clean after. Own commit referenced by message: `OC: mail-web-console: index-loop xapian g+w (chmod after notmuch new, under lock) + bash harness`

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_index_loop_chmod.sh` → all PASS (or documented root-skip), exit 0 | PASS | 19 PASS lines + one documented SKIP (t5), exit 0 — verified twice (pre- and post-commit) |
| 2. | Runtime < ~30 s; no network/docker/live-mirror access | PASS | 3.6 s / 3.3 s; harness is fully hermetic — stubbed `notmuch`, `mktemp -d` scratch, local `flock` only; no network/docker/live-mirror |
| 3. | Whole-repo diff = exactly your two files | PASS | `git status --porcelain` pre-commit showed exactly `M docker/index-loop.sh` + `?? tests/test_index_loop_chmod.sh`; commit touched exactly those two files (`2 files changed, 368 insertions(+), 4 deletions(-)`); tree clean after; `docker/sync-loop.sh` diff empty |

Task 2 sub-criterion 6 (`bash -n` + shellcheck clean; `git diff` shows only the chmod/override/header changes): PASS — both static checks clean (harness t6 + Build/Tests); `git diff docker/index-loop.sh` inspected and contains only the header (SECURITY MODEL/CYCLE/ENV) lines, the `LOCK_FILE` override, the `grant_xapian_gw` function, and the two `cycle()` subshell lines (`notmuch new || exit $?`, `grant_xapian_gw`).

## Blockers

None. One documented deviation per the plan's own rule: **t5 (chmod failure tolerated) is SKIPPED with a printed reason because the test user is root (`id -u` = 0)** — root bypasses permission checks, so a chmod failure cannot be induced. The harness implements the non-root variant (stage `xapian/` with owner `nobody` via `chown`, assert warning + exit 0 + unchanged mode) and a second skip-with-reason fallback if a non-root user lacks chown privilege, so the case self-activates on a non-root machine.

## Next Steps

- For the orchestrator: Task 8 done; `feat/web-console` tip is now the commit `OC: mail-web-console: index-loop xapian g+w (chmod after notmuch new, under lock) + bash harness` (was `f26a79d`; pushed).
- The xapian g+w piece of the 2770/g+w chain is now complete on the indexer side; the paired dock-side piece remains dock Task 12 (`init_mail` creating the `notmuch/` parent at 2770) — out of scope here, unchanged.
- Optional (non-blocking): if CI ever runs the harness as a non-root user, t5 will self-activate; no action needed now.
