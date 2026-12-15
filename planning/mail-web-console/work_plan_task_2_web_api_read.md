# Task Plan: Web read API (status, folders, messages, message)

**Purpose:** Task 2 of 16 in the mail-web-console work plan: the read-only `/api` surface of the mail console — status panel, folder browser, search/message list, and full message view — built exclusively on the verified `NotmuchReader` contract.

## Objective

Create `src/mail_keeper/web/api_read.py` in the mail-keeper repo (branch `feat/web-console`, task 1's work already committed) exposing `GET /api/status`, `GET /api/folders`, `GET /api/messages`, `GET /api/message/{id}` with a hermetic test suite proving query composition, reader parity, the HTML-only fallback, and the status panel fields.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (exists from Task 1; verify `git status` clean before starting — the local `main` rewrite stays untouched; commit only your two files; `OC:` prefix; push after commit).
- **Reader contract (READ THIS FILE FIRST — it is the single source of truth):** `/workspace/Python/mail-keeper/src/mail_keeper/mail/reader.py` (721 lines, verified against notmuch 0.38.3):
  - `NotmuchReader(index_path, mail_root, work_dir, logger=None, notmuch_bin="notmuch")` — generates a read-only config (`synchronize_flags=false`); methods: `count(query="")`, `search(query, limit=25)` → thread rows `{thread, subject, authors, timestamp, tags, matched, total, message_ids}`, `message_ids(query)` (dedup, first-seen order), `show(message_id)` → `{"primary": msg, "context": [...], "raw": doc}`, `body_text(message_id)` → `(plain_text, None)` | `(None, raw_file_path)` | `(None, None)`.
  - Query builders: `q_text(term)`, `q_from(value)` → `from:"..."`, `q_folder(account, path)` → `folder:"<acct>/<path>"`, `q_id`, `q_thread`, `q_date_prefix(year)` → `date:<year>*`, `q_and(*clauses)` — **raises `NotmuchError` for empty input and for unsupported prefixes** (`all:`, `field:`, `after:`, `before:`, `last:` — notmuch 0.38.3 silently reinterprets them as free text; this is a load-bearing refusal contract, do not work around it).
  - `show`'s primary message object: keys `{id, match, excluded, filename[], timestamp, date_relative, tags, duplicate, body[], crypto, headers}`; `filename[0]` is the maildir file (how `body_text`'s HTML fallback locates the raw file — resolve it: if not absolute, prefix with `mail_root`; pin the actual behavior with a test).
  - Verified build facts: `search --format=json` returns **threads** (no per-message tags); per-message data needs `show` per id; `text/html` parts carry no body in JSON (only `content-length`) — HTML-only messages MUST go through the raw-file MIME fallback.
- **HTML fallback reuse:** `mail_keeper/mail/mail_search.py` has `_body_from_raw(raw_path: Path) -> str` (stdlib `email` MIME parse; plain parts concatenated; HTML-only → naive regex tag strip, documented best-effort) and `_TAG_RE`. Import `_body_from_raw` from `mail_keeper.mail.mail_search` (reuse, do not reimplement; a private cross-package import is accepted for v1 — note it in your module docstring).
- **App assembly (from Task 1):** `create_app(cfg, reader, *, host, token, static_dir, routers)` — your test builds `app = create_app(WebConfig(fixture paths), reader, host="127.0.0.1", static_dir=tmp_static)` with `routers=[router]` (loopback → no auth, TestClient direct). `WebConfig` fields: `index_path, mail_root, run_dir, work_dir, notmuch_bin, notmuch_timeout`.
- **Status panel data sources (decided — do not add new notmuch forms):**
  - `total` = `reader.count("")`; `unread` = `reader.count("tag:unread")`; `flagged` = `reader.count("tag:flagged")`.
  - `index_age_s` = seconds since the newest mtime of any file under `<index_path>/xapian` (walk with `os.scandir` recursively but stop at 2000 files; `None` if the dir is absent).
  - `newest_mail_ts` = newest mtime of files in each account's `INBOX` dir (`cur/`+`new/` under `<mail_root>/<acct>/INBOX`), ISO-8601 UTC string or `None` (document: INBOX approximation — cheap by design).
  - `lock` = `"held"`/`"idle"` via non-blocking `fcntl.flock(open(run_dir/"sync.lock", O_RDONLY), LOCK_EX|LOCK_NB)` (the file is pre-created by `dock init`; if missing → `"idle"` + `lock_error: "sync.lock missing"`).
  - `trigger` = `{"present": bool, "age_s": int|None}` from `<run_dir>/sync.trigger` (the Task 3/7 contract).
- **Folder counts from Maildir filenames (no notmuch calls — cheap and accurate):** account = each top-level dir under `mail_root`; folders = subdirs recursively (relative path, e.g. `INBOX`, `Sent Items`). For a folder dir: `total` = files in `new/` + `cur/`; `unread` = files in `new/` + `cur/` files **without** an `S` flag; `flagged` = `cur/` files **with** an `F` flag. Flag parsing: take the part after the **last** `:` in the filename; if it starts with `2,`, the remainder is the flag string (flags like `S`, `F`, `SF`, `DRS` — ASCII-ordered). No `:2,` part (or `:1,`… treat as no flags).
- **Message list cost model (accepted):** per-message rows come from `reader.show(id)` (one subprocess each, ~30–80 ms local). Default limit 25, **hard cap 100** — document in the module docstring and the API error for over-cap limits (400).

## Tasks

### Task 1: `src/mail_keeper/web/api_read.py` (create)
- **Do:**
  1. `router = APIRouter()` with the four endpoints (all under `/api`, JSON responses; error shape `{"error": str}` + HTTP status):
     - `GET /api/status` → `{"total", "unread", "flagged", "index_age_s", "newest_mail_ts", "lock", "lock_error" (null when none), "trigger": {"present", "age_s"}, "version": "0.1.0"}`.
     - `GET /api/folders` → `{"accounts": [{"account": str, "folders": [{"path": str, "name": str, "total": int, "unread": int, "flagged": int}]}]}` (sorted: accounts, then folders by path; the account root itself is NOT a folder entry — only subfolders, `INBOX` included as `path: "INBOX"`).
     - `GET /api/messages` params `q, from, folder, year, thread, limit` (all optional; `limit` int default 25, max 100 → over/invalid = 400): compose clauses in this order with `q_and`: `q_text(q)` (when non-empty), `q_from(from)`, `q_folder` (param form `<account>/<subpath>` — split on the FIRST `/`; no `/` → account root, `path=""`; more than the account part → subpath; empty account = 400), `q_date_prefix(year)` (4 digits → int, else 400), `q_thread(thread)`. No clauses at all → 400 `"provide at least one of q/from/folder/year/thread"` (never run a bare all-messages query unasked — the UI's default view passes `folder=<default account>/INBOX`). `NotmuchError` from `q_and` → 400 with its message. Then `reader.search(query, limit=10**6)`… no — `reader.search` bounds *threads*; expand: iterate thread rows, extend with `message_ids`, **stop at `limit` messages**; for each id `reader.show(id)` → row `{"id", "subject", "from", "date" (ISO from timestamp), "ts" (int), "unread" ("unread" in tags), "flagged" ("flagged" in tags), "thread", "folder" (account + relative dir parsed from `filename[0]`, e.g. `"acct/INBOX"")}`. `show` failure for one id (NotmuchError) → skip that id with a logger warning (the index can lag a rename) — never 500 the whole list.
     - `GET /api/message/{message_id}` → `{"id","subject","date","ts","from","to","cc","headers": {<all header dicts from primary.headers>},"tags","thread","filename","folder","body": {"kind": "text"|"html-extracted"|"none", "text": str|None, "note": str|None}}`. Body: `reader.body_text(id)`; plain → `kind "text"`; raw path → `text = _body_from_raw(path)`, `kind "html-extracted"`, `note "HTML-only — showing extracted text"`; neither → `kind "none"`, `text None`. `show` not-found → 404 `{"error": "message not found"}`.
  2. Helper `folder_of(filename: str, mail_root: Path) -> str` (pure, tested directly): resolves `filename[0]` (absolute or mail_root-relative) and returns `"<account>/<dir>"` (dir relative to the account root, `""` → account only, e.g. `"acct"`).
  3. Module + function docstrings per repo convention (Purpose/Args/Returns/Raises/Example); the unsupported-query-form refusal contract documented at the `GET /api/messages` docstring.
- **Notes:** no new dependencies (stdlib `fcntl`, `os`, `email` via the import, `time`); ruff clean.

### Task 2: `tests/test_web_api_read.py` (create)
- **Do:** hermetic module-scoped fixture EXACTLY like `tests/test_mail_reader.py` (`_build_index` pattern: tmp maildir + reader-style config + `notmuch new` in setup; local notmuch 0.38.3). Build 5 messages across 2 accounts/folders so every branch is covered:
  - `acct = "alice@example.com"` (top-level dir), folder `INBOX`: m1 plain-text from "Alice <a@x>", 2026-03-01, unread (file in `new/`); m2 HTML-only from "Bob <b@x>", 2026-03-02, unread (`new/`); m3 plain-text, 2025-11-15, read (file `cur/…:2,S`); m4 plain-text flagged (file `cur/…:2,FS`… use `:2,FS` per ASCII order? F<S → `:2,FS`), 2026-03-03, in folder `Sent Items`.
  - A second account dir `bob@example.com` with one `INBOX` message m5 (2026-02-02) so multi-account walking is exercised.
  - (Write the raw RFC-5322 files by hand like the reader test; run `notmuch new` after placing them — `new/` + `cur/` placement is what makes the Maildir flags real.)
  - App: `create_app(WebConfig(...), reader, host="127.0.0.1", static_dir=tmp_static_with_dummy_html, routers=[router])` + `TestClient`.
  - Test cases:
    1. `GET /api/messages?folder=alice%40example.com/INBOX&limit=25` → rows for m1,m2,m3 (not m4); row fields exact (id set, subjects, from, ts, unread/flagged booleans, folder string).
    2. **Parity invariant:** for `q=alice`, `q=bob`, `from=Alice`, `year=2026` — the endpoint's id set == `set(reader.message_ids(composed_query))` (same composition the endpoint uses — recompute in the test via the same `q_*` builders; assert ORDER-insensitive equality + no id outside the reader's set).
    3. `GET /api/messages?thread=<m1's thread>` → the thread's messages (m1's thread; assert membership from `reader.show`'s thread value).
    4. `GET /api/messages?limit=200` → 400; `?limit=abc` → 400; no params at all → 400 with the "at least one" message; `?year=20` → 400.
    5. `GET /api/message/<m2-id>` → `body.kind == "html-extracted"`, `note` contains "HTML-only", body text contains the HTML's visible words (tag-stripped); `GET /api/message/<m1-id>` → `body.kind == "text"`, text contains the plain body; headers include `from`, `subject`, `date`; m4's `tags` include `flagged`.
    6. `GET /api/message/unknown@nowhere` → 404.
    7. `GET /api/status` → `total == 5`, `unread == 3` (m1,m2,m5), `flagged == 1` (m4), `index_age_s` is a small int ≥ 0, `newest_mail_ts` parses as ISO and matches the newest INBOX file mtime (±5 s), `lock == "idle"`, `trigger.present == False`; then a background `python3 -c` subprocess holding `fcntl.flock(LOCK_EX)` on the fixture's `run_dir/sync.lock` → `lock == "held"` (kill it after); touch `run_dir/sync.trigger` → `trigger.present == True`, `age_s` small.
    8. `GET /api/folders` → accounts `[alice@example.com, bob@example.com]`; alice's folders include `INBOX` (total 3, unread 2, flagged 0) and `Sent Items` (total 1, unread 0, flagged 1); bob's `INBOX` (1/1/0).
    9. `folder_of` unit cases: absolute path under mail_root, mail_root-relative, file in account root dir (`acct/cur/…`? — account root has no cur; use `acct/cur/x` → `"acct"`), `:2,S`/`:2,FS`/no-flags filenames (unread/flagged parsing).
    10. The 401 path is NOT your concern (Task 1's middleware) — but one test: assemble with `host="10.0.0.1"`, `token=None` → `GET /api/status` 401 (documents the endpoint rides the app-level gate).
- **Acceptance:**
  1. `pytest tests/test_web_api_read.py -v` all pass.
  2. `ruff check src/mail_keeper/web/api_read.py tests/test_web_api_read.py` clean.
  3. Full suite still green: `pytest tests/test_web_app.py tests/test_web_api_read.py` (no regressions on Task 1).
  4. Diff shows exactly your two files.

## Out of Scope
- Write endpoints (Task 3), static assets (Tasks 4–5), folder counts via notmuch (decided: Maildir walk), batched `show` optimization (documented future work), any reader.py modification.

## Notes
- `notmuch new` fixture setup can take a few seconds — module scope, built once.
- If `filename[0]` from `show` turns out relative or absolute on this build, pin it in the `folder_of`/`message` tests and note the observed form in the report (it feeds Task 3's delete path).
- Result file: `planning/mail-web-console/dev_task_2_web_api_read.md` (task number 2).
