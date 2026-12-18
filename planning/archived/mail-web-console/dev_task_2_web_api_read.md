# dev Output — Task: web_api_read

**Task:** #2    **Session:** ses_d7c90c525ffeyBEHmRsRlEahpA    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, python-dev-loop, sub-agent-communication

## Summary

Created the read-only `/api` surface of the mail web console in `/workspace/Python/mail-keeper` (branch `feat/web-console`, on top of Task 1's `894ed79`):

- **`src/mail_keeper/web/api_read.py`** (create): module-level `router = APIRouter()` with the four endpoints, all JSON, error shape `{"error": str}` + HTTP status, reading `request.app.state.web_config` / `.reader` (Task 1's exact `create_app` surface):
  - `GET /api/status` → `total`/`unread`/`flagged` via `reader.count("")`/`"tag:unread"`/`"tag:flagged"`; `index_age_s` from the newest mtime under `<index>/xapian` (recursive `os.scandir`, 2000-file cap, `None` if absent); `newest_mail_ts` from the newest mtime of each account's `INBOX` `cur/`+`new/` (ISO-8601 UTC, INBOX approximation documented); `lock` `held`/`idle` via non-blocking `flock` probe of `<run_dir>/sync.lock` (`lock_error: "sync.lock missing"` when absent); `trigger` `{present, age_s}` from `<run_dir>/sync.trigger`; `version: "0.1.0"`.
  - `GET /api/folders` → accounts = top-level dirs under `mail_root` (sorted); folders = subdirs recursively (sorted by path; account root not an entry; `cur`/`new` state dirs excluded as layout); counts from Maildir filenames (no notmuch calls): `total` = files in `new/`+`cur/`, `unread` = `new/` + `cur/` without `S`, `flagged` = `cur/` with `F`; flag parsing = part after the LAST `:`, `2,`-prefixed remainder (realistic multi-colon Maildir names handled).
  - `GET /api/messages` (params `q, from, folder, year, thread, limit`) → clauses composed in the plan's order with the reader's `q_*` builders + `q_and`; no clauses → 400 `"provide at least one of q/from/folder/year/thread"`; `q_and` `NotmuchError` (unsupported prefix `all:`/`after:`/`before:`/`last:` in free text) → 400 with the reader's message (refusal contract documented in module + endpoint docstrings); `limit` int default 25, hard cap 100 (over/invalid → 400; parsed manually so 400, not 422); `folder` split on FIRST `/`, empty account → 400; `year` 4 digits else 400. Then `reader.search(query, limit=10**6)` (search bounds *threads*), thread rows iterated, ids expanded, **stopped at `limit` messages**, one `reader.show(id)` per id (cost model documented); a `show` failure for one id is skipped with a logger warning, never a 500.
  - `GET /api/message/{message_id}` → id/subject/date/ts/from/to/cc/headers (all primary header key-values)/tags/thread/filename/folder + `body` per the reader contract: plain → `kind "text"`; HTML-only raw path → `kind "html-extracted"` via the **reused** `_body_from_raw` (imported from `mail_keeper.mail.mail_search` — private cross-module import accepted for v1, noted in the module docstring) with `note "HTML-only — showing extracted text"`; neither → `kind "none"`. `show` not-found → 404 `{"error": "message not found"}`.
  - Helper `folder_of(filename, mail_root)` (pure, unit-tested): resolves `filename` (absolute **or** mail_root-relative) to `"<account>/<dir>"` (dir relative to the account root; `""` → account only), dropping the trailing `cur/new`+file pair.
- **`tests/test_web_api_read.py`** (create): 19 hermetic tests, module-scoped fixture (`notmuch new` once in setup, everything under `tmp_path_factory`, live mirror never touched): 5 messages across 2 accounts exactly per the plan (alice INBOX: m1 new/ plain unread, m2 new/ HTML-only unread, m3 `cur/:2,S` read 2025; alice "Sent Items": m4 `cur/:2,FS` flagged 2026-03-03; bob INBOX: m5 new/ unread 2026-02-02), app built via `create_app(WebConfig(fixture paths), reader, host="127.0.0.1", static_dir=tmp_static_with_dummy_html, routers=[router])` + TestClient; covers all 10 planned test cases (folder-scoped list with exact row fields, parity invariant for q/from/year re-composed in-test via the same `q_*` builders, thread query, all 400 paths incl. the `q_and` refusal, plain + HTML-fallback + flagged message views, 404, status panel incl. a background `fcntl.flock` holder subprocess for `lock=="held"` and `sync.trigger` touch, folder counts, `folder_of`/flag-parsing unit cases, and the `host="10.0.0.1", token=None` → 401 gate) plus a pin of the `filename[0]` form.

**Result:** committed and pushed as `origin/feat/web-console` (commit "OC: Add web read API (status, folders, messages, message view) with hermetic suite", exactly the two files, 1337 insertions; full-suite commit range `origin/main..HEAD` = Task 1 + Task 2's four files, as expected before any merge). Local `main` untouched. Git conventions per the `git-workflow` rules (OC: prefix, feature branch, push after commit).

## Files

| File | Action | Why |
|---|---|---|
| `src/mail_keeper/web/api_read.py` (mail-keeper) | create | Read-only API router: `/api/status`, `/api/folders`, `/api/messages`, `/api/message/{id}` + pure `folder_of` helper, exclusively on the `NotmuchReader` contract |
| `tests/test_web_api_read.py` (mail-keeper) | create | Hermetic 2-account/5-message fixture + 19 tests: query composition, reader parity, HTML fallback, status panel, lock/trigger, folders, validation 400s, auth-gate 401, pinned build facts |

## Build / Tests

- `uv run pytest tests/test_web_api_read.py -v` (uv env; local notmuch 0.38.3; fixture `notmuch new` ~1 s): **PASS** — 19/19 passed (1.5 s)
- `uv run pytest tests/test_web_app.py tests/test_web_api_read.py`: **PASS** — 26 passed (3.6 s), no Task 1 regression
- `uv run pytest -q` (full repo suite): **PASS** — 235 passed (37.0 s) — was 216 before this task; +19 are exactly the new tests, nothing else moved
- `uv run ruff check src/mail_keeper/web/api_read.py tests/test_web_api_read.py`: **PASS** — clean (ruff 0.17.6, repo config E,F,I,UP,W, line-length 100)
- `git diff --stat HEAD~1..HEAD`: **PASS** — exactly the two task files
- No new dependencies (stdlib `fcntl`/`os`/`time`/`datetime` + the existing fastapi/uvicorn/httpx already in the gitignored `.venv` from Task 1); `pyproject.toml`/`uv.lock` untouched
- Verified notmuch 0.38.3 build facts (empirical probes on throwaway maildirs, pinned in tests + this report; feeds Task 3):
  - `show`'s primary `filename[0]` is **ABSOLUTE** (under the index mail_root; e.g. `<root>/alice@example.com/INBOX/new/m1.eml`) — pinned by `test_show_filename_is_absolute`
  - `show --format=json` document is a **list of message-lists with no thread wrapper** — the thread id for `/api/message/{id}` therefore comes from `reader.search(q_id(...))` (the plan's "thread value from reader.show" is not present in this build's show output; see Blockers note 2)
  - unknown id: `notmuch show` exits 0 with `[]` → `reader.show` raises `NotmuchError(code="not-found")` → the 404 path
  - `folder:"<acct>/<path>"` matches messages in that Maildir folder (also with trailing-slash form)
  - Maildir flag→tag import (`:2,F`→`+flagged`, `:2,S`→`-unread`) happens at `notmuch new` time **only when the setup config has `synchronize_flags=true`**; the reader's own generated config stays `false` (read-only contract untouched), and `notmuch new` with sync=true leaves maildir mtimes/sizes unchanged (verified)
  - notmuch's default tagging adds `+inbox` to every indexed message (harmless: status counts use `tag:unread`/`tag:flagged`; folder counts are Maildir-derived)

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | "pytest tests/test_web_api_read.py -v all pass." | PASS | 19/19 passed, 1.5 s (module fixture built once) |
| 2. | "ruff check src/mail_keeper/web/api_read.py tests/test_web_api_read.py clean." | PASS | 0 findings |
| 3. | "Full suite still green: pytest tests/test_web_app.py tests/test_web_api_read.py (no regressions on Task 1)." | PASS | 26 passed (7 Task 1 + 19 new); full repo suite 235 passed (was 216) |
| 4. | "Diff shows exactly your two files." | PASS | `git diff --stat HEAD~1..HEAD`: `api_read.py` + `test_web_api_read.py` only, 1337 insertions |

## Blockers

None. Three plan assumptions I had to resolve empirically (all resolved, none silently lowered — the plan asked for exactly this pinning):

1. **Fixture index setup uses `synchronize_flags=true`** (documented in the test module docstring). The plan's status expectations (`flagged == 1` for m4) are only satisfiable this way: on notmuch 0.38.3, Maildir F/S flag→tag import at `notmuch new` happens only with sync enabled in the *setup* config. The `NotmuchReader` itself still generates its `synchronize_flags=false` config (read-only contract, unmodified), and `notmuch new` with sync=true was verified not to mutate the maildir (mtimes + sizes). This mirrors the live mirror's writer side (mbsync), which is how the live index maintains `flagged`/`seen` tags. With the reader's sync=false setup config the same fixture yields `flagged == 0` — the plan's criterion would be unverifiable, so the true-flag setup is the intended reading.
2. **Thread id source for `/api/message/{id}`**: the plan's test 3 says "assert membership from reader.show's thread value" — but this build's `show --format=json` document contains no thread wrapper at all (list of message-lists; verified). The endpoint takes the thread id from the verified form `reader.search(q_id(message_id))` (one extra subprocess per message view, within the documented cost model), and the thread test pins `reader.search(q_id(m1))`'s thread value for the query param. Same endpoint contract, different (only available) source.
3. **`/api/messages` returns a bare JSON array** of rows (the plan specifies the row shape, not a wrapper). Task 3's write API and Tasks 4–5's frontend should consume it as an array; the error envelope is `{"error": str}` on 400/404/500.

## Next Steps

- **Task 3 (write API)**: build `api_write.py` with the same module-level `router` pattern and `app.state` reads; it can reuse `folder_of` (delete-by-file: `show`'s `filename[0]` is **absolute** under the resolved mail_root — pinned) and the `_error` shape. `sync.trigger` presence/`age_s` is already exposed by `/api/status` (the Task 3/7 contract file name: `<run_dir>/sync.trigger`; the lock file: `<run_dir>/sync.lock`).
- **Tasks 4–5 (static assets)**: drop `src/mail_keeper/web/static/index.html` (+ assets); the Task 1 conditional mount and `GET /` switch on automatically. The read API to wire up: `GET /api/status`, `/api/folders`, `/api/messages?q|from|folder|year|thread|limit` (limit ≤ 100), `/api/message/{id}` (body kinds `text`/`html-extracted`/`none`).
- **Task 6 (Docker)**: unchanged from Task 1's handoff — install `fastapi`, `uvicorn`, `python-multipart` in the image (they remain venv-only, not in `pyproject.toml`/`uv.lock`); `api_read` adds no new dependencies.
- **Future work (documented in the module docstring)**: batched-`show` optimization for `/api/messages` (one subprocess per message id today).
