# Task Plan: index-loop xapian g+w (chmod after `notmuch new`)

**Purpose:** Task 8 of 16 in the mail-web-console work plan: make the `notmuch/xapian` directory group-writable after each index cycle, so the web console's `notmuch tag`/write path (a different uid in the same mail group) can update the Xapian DB for actions — the last piece of the 2770/g+w permission chain (global plan finding 5).

## Objective

Modify `docker/index-loop.sh` in the mail-keeper repo (branch `feat/web-console`; Tasks 1–7 committed) to grant group write on the xapian DB directory after a successful `notmuch new`, plus a bash harness proving it (idempotent, safe when the index does not exist yet, no-op on the busy path).

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **READ FIRST — the current script:** `docker/index-loop.sh` (72 lines). Structure: `set -euo pipefail`, `umask 027`; `LOCK_FILE="/mail/run/sync.lock"` (hardcoded); `NOTMUCH_CONFIG` env (default `/etc/notmuch-config`, the mounted reader-style config whose `path=` line names the DB dir, in the dock `/notmuch`); `cycle()` = lock check (ro open + `flock -n`, busy → log + exit 0, missing → log error) then `notmuch new` inside a `( … )` subshell; final loop `cycle || true; sleep $MAIL_INDEX_INTERVAL & wait $!`; mode `once`; TERM/INT trap; `HOME=/tmp`.
- **Why:** notmuch creates `xapian/` with the umask (0750, group `MAIL_GID`, **no group write**) — the web uid cannot create/replace Xapian files there, and `notmuch tag` (the web's action write) needs exactly that. `xapian/` is a flat file store (no subdirs) — chmod on the one directory suffices. The dock's `init_mail` creates the parent `notmuch/` at 2770 (dock Task 12); this task fixes the one dir the indexer itself creates.
- **Implementation (decided):** after a SUCCESSFUL `notmuch new` inside `cycle` (still under the lock): resolve the DB dir from the config — `db_dir=$(sed -n 's/^path=//p' "$NOTMUCH_CONFIG" | head -n1)` (trim trailing whitespace); if `db_dir/xapian` exists → `chmod g+w "$db_dir/xapian" || log "warning: could not grant group write on xapian (permissions)"`. When the dir does not exist (fresh/empty index — `notmuch new` on an empty `/notmuch` creates the DB on first mail; nothing to fix) → silently skip. Failure must never fail the cycle (warning log only) — the loop's contract is "a failed cycle is logged and never kills the loop".
  - Also make `LOCK_FILE` env-overridable with the current hardcoded default (`LOCK_FILE="${LOCK_FILE:-/mail/run/sync.lock}"`) — needed for the hermetic harness, mirrors the sync-loop convention; the dock never sets it.
  - Update the header docblock (CYCLE section: the chmod step; add a SECURITY MODEL line: group write on xapian enables the web console's tag/remove writes — see the dock README 10b).
- **Do NOT change:** the lock protocol, interval, `once` mode, signal handling, `NOTMUCH_CONFIG` handling, or the `notmuch new` invocation itself.

## Tasks

### Task 1: `docker/index-loop.sh` (modify)
- **Do:** per the context spec (chmod step inside the locked cycle after a successful `notmuch new`, `LOCK_FILE` override, header update).
- **Notes:** keep the script's comment style; shellcheck-clean.

### Task 2: `tests/test_index_loop_chmod.sh` (create)
- **Do:** bash harness (same conventions as `tests/test_sync_loop_wake.sh` — `mktemp -d`, trap, PASS/FAIL, bounded waits, no network/docker): stub env — `NOTMUCH_CONFIG=$T/notmuch-config` (content: `[database]\npath=$T/notmuch\nmail_root=$T/backup\n[maildir]\nsynchronize_flags=false\n`), a stub `notmuch` executable on PATH: for subcommand `new` → `mkdir -p "$dbdir/xapian"` with explicit `chmod 0750` (mimic umask-027 creation) + `touch "$dbdir/xapian/0000000000000000.postlist"`; `LOCK_FILE=$T/run/sync.lock` (pre-created). Run `docker/index-loop.sh once` (the loop is not needed for the happy path).
  1. **Happy path:** before: `stat -c %a $T/notmuch/xapian` group bits = `5` (0750); after `once`: group bits include `w` (e.g. `2770` or `0770` — assert the `g+w` bit via `stat -c %a` arithmetic, not the exact mode); exit 0.
  2. **Idempotent second run:** run `once` again → still g+w, exit 0, no error lines.
  3. **Busy path:** a `flock -x "$LOCK_FILE" sleep 3 &` holder; run `once` → exit 0, "skip: sync lock busy" in the log, and (when xapian was pre-created 0750 and the holder blocked the cycle) the chmod was NOT executed this time — assert the dir is still 0750 after the blocked run (proves chmod rides the successful cycle only).
  4. **No index yet:** fresh `$T/notmuch` (empty dir, no xapian), stub `notmuch new` that creates nothing (an `--empty` variant or a flag file) → `once` exits 0, no warning, no crash (`set -e` safe).
  5. **Chmod failure tolerated:** pre-create `xapian` owned by nobody with mode 0750 and run as the test user? (root on this machine would bypass — instead simulate: make `db_dir/xapian` a FILE → `chmod g+w` on a file succeeds… use a different failure: `db_dir` absent entirely + stub `new` creating nothing + assert the "could not grant" warning path is only for the exists-but-unwritable case — on a root test machine chmod cannot fail; accept and SKIP this case with a printed reason when `id -u` = 0.)
  6. `bash -n` + shellcheck (if available) clean; `git diff` shows only the chmod/override/header changes.
- **Acceptance:**
  1. `bash tests/test_index_loop_chmod.sh` → all PASS (or documented root-skip), exit 0.
  2. Runtime < ~30 s; no network/docker/live-mirror access.
  3. Whole-repo diff = exactly your two files.

## Out of Scope
- The sync-loop `fix_group_read` change (Task 7), `init_mail` 2770 (dock Task 12), any notmuch config change (the dock's `notmuch-config` stays as-is — `path=` is already there).

## Notes
- The chmod runs as uid `MAIL_UID` (the indexer is the owner of the tree) — ownership is why `g+w` can be granted there; the web uid then uses it. This pairing is the whole design; do not "simplify" it away.
- Result file: `planning/mail-web-console/dev_task_8_index_loop_chmod.md` (task number 8).
