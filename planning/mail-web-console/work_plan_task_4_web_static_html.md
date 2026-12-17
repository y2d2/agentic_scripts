# Task Plan: SPA shell (static/index.html)

**Purpose:** Task 4 of 16 in the mail-web-console work plan: the single-file HTML shell of the mail web console — same visual language as the autotask console (GitHub-flavored light theme), all the DOM ids the Task 5 JS drives, no external assets.

## Objective

Create `src/mail_keeper/web/static/index.html` in the mail-keeper repo (branch `feat/web-console`; Tasks 1–3 committed) plus a boot test proving the full app (both routers + real static dir) serves it. End state: `GET /` on the assembled app returns the shell with every required element id, and the page references only local assets.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **Visual language (read first):** `/workspace/Python/autonomous_task_overview/src/autonomous_task/web/static/index.html` (148 lines) — copy its `<style>` block conventions: `:root { color-scheme: light; }`, body `background:#f6f8fa; color:#1f2328`, system font stack, white `section` cards (`border:1px solid #d0d7de; border-radius:8px`), `.badge` pills with state variants, monospace stack for ids/headers, tables with `#eaeef2` row borders. Reuse that CSS vocabulary (adapt names/sections to mail); do NOT import any external CSS/JS/fonts — the container has **no egress at all**, so every byte must be local.
- **Layout (fixed element contract — Task 5's JS binds exactly these ids; do not rename):**
  - `#app` wrapper (max-width 1400px, like the template).
  - Header: `<h1>mail web console</h1>` + `#status-strip` section containing: `#st-total`, `#st-unread`, `#st-flagged` (badges), `#st-index-age`, `#st-newest-mail`, `#st-lock` (badge: idle → `badge-success`-style, held → `badge-pending`-style), `#sync-now` button (initially enabled), `#sync-note` (small text line, e.g. "requested 12:03:44" / "in progress…").
  - Two-column body: `#folder-browser` (aside) — per-account blocks: `h3` with the account, rows `div.folder-row` with `data-folder="<account>/<path>"`, containing `span.folder-name`, `span.folder-unread` (bold when > 0), `span.folder-total`; `#search-bar` section: `input#search-q`, `input#search-from`, `select#search-folder` (options `value="<account>/<path>"`), `select#search-year` (`value=""` = all years, then `2020`..current year descending), `button#search-go`, `button#search-reset`.
  - `#message-list` section: `table#message-table` with `thead` (date, from, subject, folder) and `tbody` rows `tr.message-row` with `data-id="<msgid>"` and cells `td.msg-date`, `td.msg-from`, `td.msg-subject`, `td.msg-folder`, `span.badge.msg-unread` (only when unread), `span.badge.msg-flagged` (only when flagged); `#list-count` small text ("N shown" — N = the array length; the API has no total-count field).
  - `#message-view` section (hidden until a message is selected, `hidden` attribute): `h2#mv-subject`, `dl#mv-headers` (monospace; one `div.mv-header` per header with `dt` name / `dd` value), `#mv-body-note` (banner, `hidden` unless `body.kind == "html-extracted"`, exact text: "HTML-only — showing extracted text"), `pre#mv-body`, action row: `button#act-read`, `button#act-unread`, `button#act-flag`, `button#act-unflag`, `button#act-delete` (danger style), `#mv-thread-link` (link-styled button "show thread: <tid>"), `#mv-back` ("← back to list"), `#mv-status` (inline message line for success/errors).
  - `#login-banner` section, `hidden`: text "Session expired — open / to sign in with the console token." + `a href="/"`.
  - `#error-banner` (top, `hidden`): generic error line (401s, 409s, 423s surface here or in `#mv-status`).
  - Last element before `</body>`: `<script src="/static/app.js"></script>` (defer NOT required — end of body).
  - `<title>mail web console</title>`, `<meta charset="utf-8">`, `<meta name="viewport" …>`, `<link rel="icon" href="data:,">` (like the template).
  - Inline `<style>` only (no separate CSS file).
- **API contract the shell anticipates (the Task 2/3 responses as actually implemented — the JS in Task 5 consumes these verbatim):** `/api/status` → `{total, unread, flagged, index_age_s, newest_mail_ts, lock: "idle"|"held", lock_error, trigger:{present,age_s}, version}`; `/api/folders` → `{accounts:[{account, folders:[{path,name,total,unread,flagged}]}]}`; `/api/messages` (query `q,from,folder,year,thread,limit`) → **a bare JSON array** of rows `[{id, subject, from, date (ISO-8601), ts (int), unread, flagged, thread, folder}, …]` (NO wrapper object, NO count field — pinned by Task 2's implementation + tests; 400s carry `{"error": str}`); `/api/message/<id>` → `{id, subject, date, ts, from, to, cc, headers:{…}, tags, thread, filename, folder, body:{kind, text, note}}`; `POST /api/message/<id>/action` `{"action": …}` → 200/404/409/423/502.
- **No token handling in the HTML:** auth is the login cookie (set via `POST /login` on the server-rendered login page, Task 1) — the shell must NOT contain `MAIL_WEB_TOKEN`, a token input, or any JS that fetches with an Authorization header.

## Tasks

### Task 1: `src/mail_keeper/web/static/index.html` (create)
- **Do:** implement the full shell per the layout contract above; CSS adapted from the autotask template's visual language (light GitHub theme; a `.danger` badge/button style for delete; `.folder-row:hover` highlight; `.message-row:hover` + `cursor:pointer`); all dynamic values rendered by JS (server-side none) — start with placeholder/empty containers + a `#boot-msg` ("loading…") that Task 5's init removes.
- **Notes:** keep the file self-contained and < ~200 lines of HTML + ~120 lines of CSS; no inline event handlers (JS binds in Task 5); no `console.log`.

### Task 2: `tests/test_web_static_html.py` (create)
- **Do:** pytest, full app assembly (both routers from Tasks 2/3, `WebConfig` + a small hermetic fixture index like the other web tests, `static_dir=None` → the REAL package `static/` dir, loopback):
  1. `GET /` → 200, `content-type: text/html`, body contains: `<title>mail web console</title>`, `<script src="/static/app.js"></script>`, and every id in the contract list: `status-strip, st-total, st-unread, st-flagged, st-index-age, st-newest-mail, st-lock, sync-now, sync-note, folder-browser, search-bar, search-q, search-from, search-folder, search-year, search-go, search-reset, message-list, message-table, list-count, message-view, mv-subject, mv-headers, mv-body-note, mv-body, act-read, act-unread, act-flag, act-unflag, act-delete, mv-thread-link, mv-back, mv-status, login-banner, error-banner`.
  2. No external references: no `http://` or `https://` substring in the whole document (the `data:,` favicon is the only non-local thing — assert no `src="http` / `href="http` / `@import`).
  3. No token surface: the document does not contain `MAIL_WEB_TOKEN`, `Bearer`, or `<input type="password"`.
  4. Well-formedness sanity: parse with `html.parser` (stdlib) — no exception; every opened tag in the `div/section/span/table` set is closed (a lenient tag-balance check; do not over-engineer).
  5. `GET /static/app.js` → may 404 at this task (app.js is Task 5) — do NOT assert on it here (keep this test green standalone); assert only the index.
- **Acceptance:**
  1. `pytest tests/test_web_static_html.py -v` all pass.
  2. `pytest tests/test_web_app.py tests/test_web_api_read.py tests/test_web_api_write.py -q` still green (no regression).
  3. Diff shows exactly your two files.

## Out of Scope
- The JS behavior (Task 5), any server change, separate CSS/JS assets, i18n, dark mode.

## Notes
- The element-id contract above is normative for Task 5 — if you must add an element, append (never rename) and note it in the report.
- Result file: `planning/mail-web-console/dev_task_4_web_static_html.md` (task number 4).
