# Task Plan: sync-loop wake (trigger file + chunked wait)

**Purpose:** Task 7 of 16 in the mail-web-console work plan: make `mail-sync` wake within ~5 s of the web console's "sync now" trigger, without touching the container's mounts (`run/` stays read-only for mail-sync — the last-handled marker is in-memory) and without weakening the lock protocol.

## Objective

Modify `docker/sync-loop.sh` in the mail-keeper repo (branch `feat/web-console`; Tasks 1–6 committed) to (a) replace the single `sleep $MAIL_SYNC_INTERVAL & wait` with a chunked wait that checks `run/sync.trigger` every chunk, (b) consume the trigger only when a cycle actually ran (busy-skip → retry from the next interval — no lost trigger, no concurrent cycles), and (c) extend `fix_group_read` to also grant group write on Maildir dirs (needed by the web console's action renames — see the global plan finding 5). A bash test harness proves all four lifecycle cases locally.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **READ FIRST — the current script (you will modify it, know every line):** `docker/sync-loop.sh` (138 lines). Key existing structure: `set -euo pipefail`, `umask 027`; `LOCK_FILE="/mail/run/sync.lock"` (hardcoded); `cycle()` renders isyncrc, checks the lock file exists, opens it **read-only** (`exec 9<"$LOCK_FILE"`), `flock -n 9` (busy → log "skip: sync lock busy (mail-keeper run in progress)" and **exit 0** — note: `cycle` currently returns 0 for BOTH "ran" and "busy-skip"), else `log "cycle start"` + `work` (ensure_store_roots, mbsync, `fix_group_read`); the final loop is `while :; do cycle || true; sleep "$MAIL_SYNC_INTERVAL" &; wait $! || true; done`. Modes: `(none)` loop, `once`, `check`; `trap '…exit 0' TERM INT`; env overrides `ISYNCRC`, `RENDERED`, `BACKUP_DIR` exist "only to dry-run outside the container; the dock never sets them".
- **Trigger contract (fixed — the web side is Task 3, the README is Task 9/14; exact names):** `<run>/sync.trigger` where `run` = the directory containing `sync.lock` (in-container `/mail/run`). Identity = **mtime, second resolution** (`stat -c %Y`). The web always writes a fresh mtime; the loop never deletes the file (it cannot — `run/` is ro for mail-sync).
- **Wake contract (decided in the global plan — implement exactly):**
  - New env `MAIL_SYNC_WAKE_INTERVAL` (seconds; default 5; must be an integer ≥ 1 — invalid/empty → log one warning line and use 5; the dock never sets it).
  - In-memory state: `HANDLED=""` (the mtime of the last consumed trigger) and `SUPPRESS=0` (per-interval re-attempt suppression). Both reset at process start — so a trigger surviving a container restart fires exactly one extra (idempotent) cycle after restart (the plan's staleness decision; mbsync transfers only new/changed mail).
  - The chunked wait runs INSTEAD of the single sleep, with the same `sleep N & wait $!` pattern per chunk (keeps the TERM trap responsive — shutdown latency stays ≤ one chunk):
    ```
    chunked_wait() {
      local remaining="$MAIL_SYNC_INTERVAL"
      SUPPRESS=0
      while [ "$remaining" -gt 0 ]; do
        local step="$MAIL_SYNC_WAKE_INTERVAL"
        [ "$step" -lt "$remaining" ] || step="$remaining"
        sleep "$step" & wait $! || true
        remaining=$((remaining - step))
        handle_trigger
      done
    }
    ```
  - `handle_trigger()`: if the trigger file exists → `m=$(stat -c %Y …)` (missing/unreadable → return silently); if `HANDLED` non-empty and `m == HANDLED` → return (consumed); if `SUPPRESS=1` → return (retry next interval); else run `cycle` (with `CYCLE_RAN` from the reworked `cycle` below): if it ran → `HANDLED="$m"`; if busy-skip → `SUPPRESS=1` (the trigger stays pending; it is re-evaluated from the next interval's first chunk — "consumed on the next wake", never lost, never doubled).
  - `cycle` rework (report ran-vs-busy WITHOUT a subshell — the current `( … )` subshell hides the outcome variable): open fd 9 read-only, `flock -n 9`; busy → log + close fd + `CYCLE_RAN=0`, return 0; else `CYCLE_RAN=1`, log "cycle start", run `work`, close fd, return work's status. Set `CYCLE_RAN=0` at `cycle` entry. `once`/`check` modes must keep their exact current behavior (`once` runs `cycle` once — it now also reports via `CYCLE_RAN` but the exit code contract is unchanged: busy = 0).
  - `TRIGGER_FILE` and `LOCK_FILE` become env-overridable with the current hardcoded defaults (`LOCK_FILE="${LOCK_FILE:-/mail/run/sync.lock}"`, `TRIGGER_FILE="${TRIGGER_FILE:-/mail/run/sync.trigger}"`) — mirroring the existing `ISYNCRC`/`BACKUP_DIR` override convention; the dock never sets them.
  - Final loop becomes: `while :; do cycle || true; chunked_wait; done` (the top-of-loop cycle is unchanged).
- **`fix_group_read` extension (permission finding 5):** mbsync creates files 0600 and dirs 0750 (umask 027); the web console's dedicated uid (group `MAIL_GID`) must be able to rename/delete message files inside Maildir dirs for the action endpoints. Add after the existing two `find` lines: `find "$BACKUP_DIR" -type d ! -perm -g=w -exec chmod g+w {} +` (idempotent; parent dirs carry setgid from `dock init`'s 2770 so new subdirs inherit the group). Do not change the existing two lines.
- **Header docblock:** update the CYCLE section (add the trigger-wake steps), the ENV section (`MAIL_SYNC_WAKE_INTERVAL`), and MODES (unchanged) — the script's header is its spec; keep it accurate.
- **Do NOT change:** the lock protocol (ro open + flock -n), isyncrc rendering, `ensure_store_roots`, mbsync invocation, umask, signal handling, or any `once`/`check` observable.

## Tasks

### Task 1: `docker/sync-loop.sh` (modify)
- **Do:** implement the wake contract + `fix_group_read` extension + env overrides + header updates, exactly as specified.
- **Notes:** keep `bash` (not bashism drift — the script is bash, `set -euo pipefail`); every new function gets the script's comment style (`# name - one-line purpose`); shellcheck-clean.

### Task 2: `tests/test_sync_loop_wake.sh` (create)
- **Do:** a self-contained bash harness (mirror the conventions of the dock repo's `tests/update_sandbox.sh`: `set -uo pipefail`, `T=$(mktemp -d)`, `trap 'rm -rf "$T"' EXIT`, PASS/FAIL lines, non-zero exit on any FAIL). Per test: a stub env — `PATH="$T/stub:$PATH"` with a stub `mbsync` executable (logs `"mbsync-stub $(date +%s)"` to `$T/mbsync.log`, `sleep 1`, exits 0), a minimal isyncrc template at `$T/isyncrc` (`IMAPAccount x@y` / `MaildirStore x@y-local` / `Path /backup/x@y/` / `Inbox /backup/x@y/INBOX` / `Channel` … just enough for `ensure_store_roots` + the stub to run), `MAIL_OWNER_ADDRESS=x@y`, `ISYNCRC=$T/isyncrc`, `RENDERED=$T/isyncrc.rendered`, `BACKUP_DIR=$T/backup`, `LOCK_FILE=$T/run/sync.lock` (pre-created `touch` + `chmod 0640`), `TRIGGER_FILE=$T/run/sync.trigger`. Run the loop with `MAIL_SYNC_INTERVAL`/`MAIL_SYNC_WAKE_INTERVAL` per test, backgrounded, logs captured to `$T/loop.log`; a `wait_for <pattern> <timeout_s>` helper (poll grep every 0.2 s) to bound every assertion.
  1. **Wake latency:** interval 60, wake 1 → start; after 1.5 s assert `loop.log` has NO "cycle start"; `touch $TRIGGER_FILE` → "cycle start" appears within 2.5 s (the acceptance's "~10 s on the idle dock" proven locally at 1 s chunks; dock-host verification is operator O2).
  2. **Two rapid triggers → one extra cycle:** interval 3, wake 1 → start; `touch` trigger twice (back-to-back, before the first wake fires); wait 4 s; assert exactly ONE "cycle start" total; then wait one more full interval (3 s) with the (now consumed) trigger still on disk → assert still exactly ONE (no stale re-fire).
  3. **Busy lock → suppressed this interval, consumed next:** interval 2, wake 1 → start; start a holder `flock -x "$LOCK_FILE" sleep 4 &`; `touch` trigger; within ~3 s assert "skip: sync lock busy" in `loop.log` and NO "cycle start"; after the holder exits, "cycle start" appears within the next interval (≤ ~3 s after release) — no lost trigger.
  4. **Restart with stale trigger:** interval 60, wake 1 → start; `touch` trigger; wait for the "cycle start" (consumed); kill the loop (trigger file still on disk); restart the loop fresh; assert exactly ONE new "cycle start" within ~2.5 s (at most one extra idempotent cycle), and none after one more interval.
  5. **`fix_group_read` g+w:** pre-create `$BACKUP_DIR/x@y/INBOX/cur/` (0750) + a 0600 file in it + a 0750 subfolder `$BACKUP_DIR/x@y/Sent Items/cur`; run `docker/sync-loop.sh once` (stub mbsync creates nothing new); assert the file is now `g+r` (existing behavior) AND every dir under `$BACKUP_DIR` is now `g+w` (`find … ! -perm -g=w` returns nothing).
  6. **Invalid wake interval:** `MAIL_SYNC_WAKE_INTERVAL=abc` → the loop starts, one warning line in the log, and behaves with the 5 s default (trigger still fires within ~6 s).
  7. **TERM during a chunk:** start (interval 60, wake 1), `kill -TERM` during the wait → exits within ~1.5 s with the "signal received - exiting" line, exit code 0.
  8. **`bash -n` + shellcheck** (if available; else `bash -n` only) on the modified script → clean; **`once`/`check` regression:** `once` with the holder running → exit 0 + skip log (unchanged contract); `check` with a stub `mbsync` answering `-l` → exit 0 (unchanged contract).
- **Acceptance:**
  1. `bash tests/test_sync_loop_wake.sh` → all PASS, exit 0 (run from the repo root; the harness references the script by path `docker/sync-loop.sh`).
  2. The harness never needs network, docker, or the live mirror; total runtime < ~60 s.
  3. `git diff` on `docker/sync-loop.sh` shows ONLY the wake/trigger/`fix_group_read`/overrides/header changes (report the diff stat; anything else is a defect).
  4. Diff of the whole repo shows exactly your two files.

## Out of Scope
- The index-loop chmod (Task 8 — different file), the web side of the trigger (Task 3), the `2770` init changes (dock Task 12), deleting/consuming the trigger file in the loop (impossible: ro mount), any mbsync/isyncrc behavior change.

## Notes
- The `flock` binary (util-linux) is on this dev machine — the holder uses `flock -x FILE sleep N` (not the python one-liner; keeps the harness simple).
- If `stat -c %Y` granularity ever matters (two triggers in the same second), the contract treats them as one (same mtime = already consumed) — that is the intended coalescing, not a bug.
- Result file: `planning/mail-web-console/dev_task_7_sync_loop_wake.md` (task number 7).
