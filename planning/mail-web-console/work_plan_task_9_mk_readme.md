# Task Plan: mail-keeper README (web console section)

**Purpose:** Task 9 of 16 in the mail-web-console work plan: document the new `mail_keeper.web` package, the `oc-mail-web` image, the sync-loop wake contract, and the action/write semantics in the mail-keeper repo's README — the maintainer-facing half of the docs (the operator-facing half is dock Task 14).

## Objective

Add a "Web console" section (and the needed cross-references) to `/workspace/Python/mail-keeper/README.md` on branch `feat/web-console` (Tasks 1–8 committed), with a grep test, so a maintainer can find the package, its env, the trigger protocol, and the verified notmuch write semantics without reading the code.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **READ FIRST:** the existing `README.md` (structure + tone — short sections, tables where useful, `MBSYNC_DATA_DIR`/dock-mode references) so the new section matches its voice. Also skim `src/mail_keeper/web/__init__.py`, `api_read.py`, `api_write.py`, `docker/Dockerfile.web`, `docker/sync-loop.sh` (headers) — document what they actually do; when in doubt the code wins over this brief.
- **KB entry to cite:** `/workspace/Research/containers-security/notmuch-0.38-3-write-path-semantics.md` — the README must cite it for the write semantics (it is the evidence base).
- **Content contract (normative sections, in this order, one `##`/`###` per — match the existing heading levels):**
  1. `## Web console (mail_keeper.web)` — 2–3 sentence purpose (token-authenticated read/search/sync-now/action console over the notmuch index + Maildir; serves the dock mail profile as `oc-mail-web`; the SPA is a single `index.html` + `app.js` in `web/static/`).
  2. `### Endpoints` — table: `GET /api/status` (total/unread/flagged, index age, newest mail, lock state, trigger state), `GET /api/folders` (Maildir tree with per-folder counts from filenames), `GET /api/messages` (params `q, from, folder, year, thread, limit≤100`; query built from the reader's `q_*` builders — unsupported forms like `after:`/`before:`/`last:` cannot be expressed; year-prefix dates only), `GET /api/message/{id}` (headers + body; HTML-only messages show the extracted text with a visible label — no rendered HTML in v1), `POST /api/sync` (writes `run/sync.trigger`), `POST /api/message/{id}/action` (`mark-read|mark-unread|flag|unflag|delete`).
  3. `### Auth` — loopback: no auth; non-loopback: bearer header **or** the login cookie (`GET /` login form → `POST /login` → `mailweb_session` cookie, `HttpOnly`, `SameSite=Lax`, 12 h; derived from `MAIL_WEB_TOKEN`, stateless); fail-closed start (exit 2) when non-loopback without a token.
  4. `### Environment` — table: `MAIL_WEB_HOST` (default 127.0.0.1), `MAIL_WEB_PORT` (8766), `MAIL_WEB_TOKEN` (required beyond loopback), `MAIL_INDEX_DB` (/mail/notmuch), `MAIL_MAIL_ROOT` (/backup), `MAIL_RUN_DIR` (/mail/run); the token is env-only, never argv, never logged.
  5. `### Image (oc-mail-web)` — `docker/Dockerfile.web`: ubuntu:24.04, apt notmuch with the **0.38.3 build gate** (the Xapian DB format must match the indexer — see `Dockerfile.index`), venv `fastapi`/`uvicorn` (latest stable at build, unpinned), package baked to `/app/src`, non-root `mailweb` user in the mail group (`MAIL_WEB_UID`/`MAIL_GID` args with the collision guard), no secrets in the image (token at runtime), no egress network in the dock (internal `mailweb_net` only).
  6. `### Sync trigger ("sync now")` — the web writes `<MAIL_RUN_DIR>/sync.trigger` (mtime = identity); `docker/sync-loop.sh` wakes every `MAIL_SYNC_WAKE_INTERVAL` (default 5 s, env-overridable, dock never sets it); the trigger is consumed only when a cycle actually ran the lock-guarded mbsync (busy-skip → suppressed for the current interval, retried from the next — no lost trigger, no concurrent cycles); the last-handled marker is in-memory, so a trigger surviving a container restart causes at most one extra idempotent cycle (mbsync transfers only new/changed mail); the loop never deletes the file (`run/` is ro for mail-sync) and the web stale-cleans triggers older than 600 s.
  7. `### Mail actions (write semantics)` — actions run `notmuch tag` under the `run/sync.lock` protocol (busy → HTTP 423, no changes); the writer config sets `synchronize_flags=true` so tags and Maildir filenames move together (`-unread`: `new/→cur/…:2,S`; `+unread`: `S` cleared, file stays in `cur/`; `±flagged`: `F`); **`notmuch remove` does not exist in 0.38.3** — delete = unlink the file + `notmuch tag -all`, the DB entry is removed lazily by the next `notmuch new` ("Removed 1 message"), and a re-downloaded file returns with fresh tags and a new thread id (local-only delete; the server copy is untouched — `Sync Pull`); every action verifies with a follow-up `notmuch count` (a zero-match tag exits 0 silently); notmuch invocations carry a 60 s timeout (in this xapian build a contended `tag` BLOCKS on the DB lock rather than failing — the sync-lock protocol is what serializes against the index loop). Cite the KB entry.
  8. One line pointing to the dock README section 10b ("Web console" subsection) for operator-facing enablement/publish/verify.
  - Update any existing package/file listing in the README to include `src/mail_keeper/web/` + `docker/Dockerfile.web` + the two new `docker/*-loop.sh` behaviors (only if such a listing exists — otherwise skip).
- **Do NOT** rewrite existing sections; additive changes + the minimal cross-reference edits.

## Tasks

### Task 1: `README.md` (modify)
- **Do:** implement the content contract; keep the existing tone/length discipline (aim ≤ ~90 lines added).

### Task 2: `tests/test_readme_web.sh` (create)
- **Do:** bash grep harness (PASS/FAIL, exit non-zero on failure): the heading `Web console (mail_keeper.web)` exists; each subsection heading exists (`Endpoints`, `Auth`, `Environment`, `Image (oc-mail-web)`, `Sync trigger`, `Mail actions`); key strings present: `sync.trigger`, `MAIL_WEB_TOKEN`, `MAIL_WEB_WAKE`… no — `MAIL_SYNC_WAKE_INTERVAL`, `0.38.3`, `synchronize_flags=true`, `notmuch remove`, `notmuch new`, `re-downloaded`, `423`, `mailweb_session`, `12 h`; the KB entry path is cited; `## Web console` appears exactly once; no `TODO`/`FIXME` introduced in the diff (grep the diff hunk region is too fiddly — instead: `git diff README.md | grep -c '^+.*TODO'` = 0).
- **Acceptance:**
  1. `bash tests/test_readme_web.sh` → all PASS, exit 0.
  2. `git diff --stat` = exactly `README.md` (+ your test file); no other repo file touched.
  3. The README renders as valid markdown (heading levels consistent with the file — no `###` before the new `##`).

## Out of Scope
- The dock README (dock Task 14), .env.example (dock Task 13), any code change (if the code contradicts the brief, FIX THE REPORT not the code — flag it in your result's Blockers).

## Notes
- This is the last code-repo task before the branch is pushed for the dock pin (Task 16 depends on the push).
- Result file: `planning/mail-web-console/dev_task_9_mk_readme.md` (task number 9).
