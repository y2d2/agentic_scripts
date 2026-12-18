# Task Plan: Web write API (sync trigger + mail actions)

**Purpose:** Task 3 of 16 in the mail-web-console work plan: the state-changing `/api` surface — `POST /api/sync` (file trigger that wakes `mail-sync`) and `POST /api/message/{id}/action` (mark-read/unread, flag/unflag, local-only delete) under the dock's `run/sync.lock` protocol.

## Objective

Create `src/mail_keeper/web/api_write.py` in the mail-keeper repo (branch `feat/web-console`; Tasks 1–2 committed) implementing the trigger write and the five actions with the empirically-verified notmuch 0.38.3 write semantics, plus a hermetic test suite covering: flag renames, the delete flow (file gone → entry lazily removed by `notmuch new` → re-download restores it), the busy-lock 423 path, the defensive notmuch timeout, and post-action verification.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **READ FIRST — the verified write-path KB entry:** `/workspace/Research/containers-security/notmuch-0.38-3-write-path-semantics.md` (empirical, exact dock stack). Key facts you must code against (they OVERRULE the architect plan's `notmuch remove` decision):
  1. **`notmuch remove` does not exist in 0.38.3** (exit 1, "Unknown command 'remove'"). Delete = unlink the Maildir file, then `notmuch tag -all id:X` (best-effort; the entry is cleaned lazily by the next `notmuch new` — "Removed 1 message", ≤ index-interval lag).
  2. **Xapian lock = blocking wait, no fail-fast in this build** (`retry_lock` xapian; `F_OFD_SETLKW`, no timeout): a `notmuch tag` while the DB is held blocks until release, then succeeds. The normal loop-vs-web path never contends because the index loop runs `notmuch new` **under** `run/sync.lock` and your actions take the **same lock** — but an external holder (manual notmuch on the host) can block → wrap every notmuch invocation in a **60 s subprocess timeout** (config seam `WebConfig.notmuch_timeout`; tests use 2 s) → on timeout: 409 `{"error": "index busy (notmuch lock wait exceeded); retry later"}`.
  3. **`synchronize_flags` semantics (verified):** the writer config must set `synchronize_flags=true`. `tag -unread` on `new/<f>` → file moves to `cur/<f>:2,S`; `tag +unread` on `cur/<f>:2,S` → `S` cleared, file **stays in `cur/`** (never back to `new/`); `+flagged`/`-flagged` ↔ `F` flag; flags ASCII-ordered.
  4. **`notmuch tag` on a zero-match id exits 0 silently** → every action verifies with a follow-up `reader.count(...)` (or file-existence check for delete) and 500s with detail on mismatch.
  5. Re-downloaded file + `notmuch new` → searchable again with fresh tags `{unread, inbox}` and a **new thread id** (this is the documented delete-resurrection behavior).
- **Lock protocol (dock):** `run/sync.lock` (0640, created by `dock init`, never by containers) is opened **read-only** and `flock -n`'d by mail-sync, mail-index, and the mail-keeper agent. Your action handler: `open(run_dir/"sync.lock", os.O_RDONLY)` + `fcntl.flock(fd, LOCK_EX | LOCK_NB)`; `BlockingIOError` → **423** `{"error": "busy — sync/index/agent run in progress; retry shortly"}` with NO changes made (the lock is taken before any notmuch/file mutation). Release in `finally`.
- **Trigger file contract (shared with Task 7's sync-loop change — exact names, do not rename):** `<run_dir>/sync.trigger`; the web writes it on `POST /api/sync` with content `"<ISO-8601 UTC timestamp>\n"` (informational; identity = mtime); the sync loop consumes it (its marker is in-memory; `run/` stays ro for mail-sync). Stale cleanup: on EVERY `POST /api/sync` and on the read-side `/api/status` poll (Task 2 already reports presence/age), delete `sync.trigger` if its mtime is older than **600 s** (the web has rw on `run/`; this keeps a restart-surviving trigger from lingering — at most one extra idempotent cycle per the plan's staleness decision).
- **Writer config:** generate `<work_dir>/notmuch-writer-config` (0600, once at app assembly in your handler module's helper, or lazily per app via `app.state`): body `[database]\npath=<index>\nmail_root=<mailroot>\n[maildir]\nsynchronize_flags=true\n` — i.e. the reader template with `synchronize_flags` flipped. Every notmuch call runs with `env = {**os.environ, "NOTMUCH_CONFIG": <that path>}` and `timeout=cfg.notmuch_timeout`.
- **App state (from Task 1):** `request.app.state.web_config` (WebConfig: `index_path, mail_root, run_dir, work_dir, notmuch_bin, notmuch_timeout`) and `request.app.state.reader` (the read-only `NotmuchReader`). Your notmuch writer invocations go through a local `_notmuch(cfg, args, timeout)` subprocess helper (NOT the reader — the reader is read-only by contract).
- **Error/status conventions:** 200 success (JSON per endpoint below), 400 bad action/param, 404 message not found, 409 timeout-busy, 423 lock-busy, 502 notmuch non-zero exit (include stderr tail ≤ 500 chars), 500 verification mismatch.

## Tasks

### Task 1: `src/mail_keeper/web/api_write.py` (create)
- **Do:**
  1. `router = APIRouter()`:
     - `POST /api/sync` (no body): stale-cleanup the trigger (age > 600 s → unlink); write the new trigger (0644, `O_CREAT|O_WRONLY` — parent dir is 2770 group-writable in production; in tests the tmp dir); probe the lock (non-blocking flock, same helper as Task 2) → 200 `{"state": "queued", "lock": "held"|"idle", "trigger_mtime": <int epoch s>}`. Writing while the lock is held is BY DESIGN (the loop consumes it on the next wake — never refuse).
     - `POST /api/message/{message_id}/action` body `{"action": "mark-read"|"mark-unread"|"flag"|"unflag"|"delete"}` (unknown → 400):
       1. `reader.show(id)` → primary + `filename[0]` (resolve against `mail_root` if relative — Task 2 pins the form); not-found → 404.
       2. Take the sync lock (ro + `LOCK_EX|LOCK_NB`) → busy → 423 (nothing changed).
       3. Under the lock:
          - `mark-read` → `_notmuch(["tag", "-unread", f"id:{id}"])`; `mark-unread` → `["tag", "+unread", ...]`; `flag` → `["tag", "+flagged", ...]`; `unflag` → `["tag", "-flagged", ...]`.
          - `delete` → **unlink the file first**, then `_notmuch(["tag", "-all", f"id:{id}"])` best-effort (its failure → include in the response as `index_note`, not an error — the next `notmuch new` cleans the entry).
       4. Verify under the lock: mark-read → `reader.count(f"id:{id} and tag:unread") == 0`; mark-unread → `== 1`; flag → `count("id:{id} and tag:flagged") == 1`; unflag → `== 0`; delete → file no longer exists. Mismatch → 500 with the observed value.
       5. 200 responses: flag ops → `{"state": "updated", "action": <a>, "id": <id>}`; delete → `{"state": "deleted", "id": <id>, "warning": "Deleted locally only — the server copy is untouched and the message will be re-downloaded on the next mbsync pull. The index entry disappears on the next index cycle."}`.
     - Timeout anywhere in step 3/4 → 409 per the KB entry; non-zero notmuch exit → 502 with stderr tail.
  2. Helpers (pure/testable where possible): `_take_sync_lock(run_dir) -> fd` (raises `BlockingIOError`), `_release(fd)`, `_notmuch(cfg, args) -> (rc, stdout, stderr)` with env injection + timeout, `_writer_config_path(cfg) -> Path` (idempotent write, 0600), `_stale_trigger_cleanup(run_dir, max_age_s=600) -> bool`.
  3. Docstrings per repo convention; module docstring cites the KB entry path and summarizes the five semantics above.
- **Notes:** idempotence: re-issuing a satisfied action (e.g. mark-read on a read message) succeeds (tag op is a no-op, verification passes) — document.

### Task 2: `tests/test_web_api_write.py` (create)
- **Do:** hermetic module-scoped fixture like Task 2's (own fresh maildir+index under `tmp_path`; 3 messages: m1 unread in `new/` (INBOX, acct `a@x`), m2 read `cur/…:2,S`, m3 flagged `cur/…:2,FS`; `run_dir` with a pre-created `sync.lock` 0640 + `notmuch` on PATH = system 0.38.3). App assembled with both routers (`api_read.router`, `api_write.router`) + `WebConfig(..., notmuch_timeout=2 for the timeout test app)` + TestClient (loopback).
  1. **mark-read:** POST action on m1 → 200; the file is now in `cur/` with an `S` flag in its name (assert exact new path pattern, original path gone); `reader.count("id:m1 and tag:unread") == 0`; re-POST mark-read → 200 again (idempotent).
  2. **mark-unread:** on m2 (`cur/…:2,S`) → `S` removed from the name, **file still in `cur/`** (KB fact 3 — assert it is NOT in `new/`), `count("id:m2 and tag:unread") == 1`.
  3. **flag/unflag:** m3 → unflag removes `F` (name `:2,`… per ASCII order the remainder after clearing F; assert `F` gone + `count flagged == 0`); flag puts it back (`:2,FS` if S also present — m3 has S → expect `:2,FS` or `:2,FS`… assert F present and count 1; pin the exact name the build produces).
  4. **delete flow (the KB sequence, exact):** capture m1's file path; POST delete → 200 with the re-download warning text; file gone; `reader.count("id:m1")` still `1` (entry lags — assert + document); run `notmuch new` (subprocess, writer config env) → stdout contains "Removed" or count `id:m1 == 0`; then copy the saved raw bytes back to the SAME path (re-download simulation) + `notmuch new` → `count("id:m1") == 1` again, `show`'s tags include `unread` (fresh), and the thread id differs from the original (KB fact 5 — assert if the original thread id was captured).
  5. **busy lock:** start a `python3 -c` subprocess holding `fcntl.flock(LOCK_EX)` on `run_dir/sync.lock` (sleep 4 s); POST mark-read → **423** with the busy message; assert the DB/file state unchanged (count + file path); POST /api/sync during the hold → still 200 `{"lock": "held"}` and the trigger file is written (no-lost-trigger precondition).
  6. **timeout:** separate app with `notmuch_timeout=2`; prepend a stub dir to PATH containing a `notmuch` shim script: `if [ "$1" = "tag" ]; then sleep 5; exit 0; fi; exec /usr/bin/notmuch "$@"`; POST mark-read → **409** with the index-busy message; DB/file unchanged; (the shim proves the wrapper timeout, not the real blocking).
  7. **notmuch failure:** PATH shim that exits 3 with stderr "boom-tag" for `tag` → POST flag → **502**, error includes "boom-tag".
  8. **stale trigger cleanup:** write `sync.trigger` with `os.utime` mtime = now − 700 s → POST /api/sync → the old file is replaced (new mtime ≈ now, response `trigger_mtime` ≥ now−5); a fresh trigger (now − 10 s) → also replaced on POST (new write always wins) but NOT deleted by the cleanup alone.
  9. **unknown action** → 400; **delete of unknown id** → 404 (show fails before the lock — assert the lock file was never touched? just the 404).
  10. **full-app boot:** `GET /api/status` 200 with `lock` field (integration with Task 2's read router in one app) + `GET /` 200 (static mount from the tmp dir) — proves both routers coexist.
- **Acceptance:**
  1. `pytest tests/test_web_api_write.py -v` all pass.
  2. `pytest tests/ -q` (the whole mail-keeper suite) — no regressions (the fixture is hermetic; never touches `/workspace/docker/mbsync/`).
  3. `ruff check` clean on your two files.
  4. Diff shows exactly your two files.

## Out of Scope
- The sync-loop side of the trigger (Task 7 — different file, same contract: `run/sync.trigger`), the `2770` permission changes (Tasks 7/8/12), rendered-HTML view, server-side expunge, any `reader.py` change.

## Notes
- The delete test mutates ONLY its fixture maildir — the KB entry's warning applies: never run these against `/workspace/docker/mbsync/`.
- If `show`'s `filename[0]` form differs from Task 2's pinned observation, align with Task 2 (report the discrepancy — both must match).
- Result file: `planning/mail-web-console/dev_task_3_web_api_write.md` (task number 3).
