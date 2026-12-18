# Task Plan: SPA logic (static/app.js)

**Purpose:** Task 5 of 16 in the mail-web-console work plan: the single-file ES2020 frontend for the mail console — search, folder browser, message list/view, actions with the delete confirmation, status polling, and the 401 login banner — driven by the element-id contract of Task 4's shell.

## Objective

Create `src/mail_keeper/web/static/app.js` in the mail-keeper repo (branch `feat/web-console`; Tasks 1–4 committed) with node-checkable, DOM-stub-testable behavior, plus a boot test proving the full app serves both shell and script.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **Style reference (read first):** `/workspace/Python/autonomous_task_overview/src/autonomous_task/web/static/app.js` — ES2020 vanilla (no frameworks, no build step), module comment header (Purpose/Contract), JSDoc on every function, a `fetchJSON(path, opts)` transport (2xx → decoded JSON; non-2xx → `Error` with `.status` and the server's `error` text), and a `setTransport(fn)` test seam. Copy this shape.
- **DOM-stub test reference (read first):** `/workspace/Python/autonomous_task_overview/tests/test_web_console_tabs.py` — how the fleet stubs the DOM under node for app.js assertions (read its harness and mirror the approach; adapt to mail).
- **Element-id contract:** from Task 4's `index.html` (normative list: `status-strip, st-total, st-unread, st-flagged, st-index-age, st-newest-mail, st-lock, sync-now, sync-note, folder-browser, search-bar, search-q, search-from, search-folder, search-year, search-go, search-reset, message-list, message-table, list-count, message-view, mv-subject, mv-headers, mv-body-note, mv-body, act-read, act-unread, act-flag, act-unflag, act-delete, mv-thread-link, mv-back, mv-status, login-banner, error-banner`; rows `tr.message-row[data-id]`, folder rows `.folder-row[data-folder]`). Re-open the actual `index.html` before writing a selector — it is the source of truth if this list and the file ever drift.
- **API contract (Tasks 2/3):** as in Task 4's context note. Auth: **cookies only** — same-origin `fetch` carries the login cookie; NEVER set an Authorization header. On ANY 401: show `#login-banner` (unhide), stop further calls, show a link to `/` (the server login form).
- **Behavior spec (implement exactly):**
  1. `init()` (on DOMContentLoaded): hide `#boot-msg`; `loadStatus()` + `loadFolders()` + `loadMessages(defaultFilter)` in parallel; wire listeners (search form submit → `e.preventDefault()`, reset, folder-row click via event delegation on `#folder-browser`, message-row click via delegation on `#message-table`, action buttons, `#mv-thread-link`, `#mv-back`, `#sync-now`); start a 5 s `setInterval` that calls `loadStatus()` only (status strip refresh; do not re-fetch the list — the user's scroll position matters).
  2. `loadStatus()` → `#st-total/#st-unread/#st-flagged` text; `#st-index-age` = "N s ago" (or "n/a"); `#st-newest-mail` = localized time or "n/a"; `#st-lock` badge: `idle` → text "sync: idle", class `badge-success`; `held` → "sync: in progress", class `badge-pending`, and `#sync-now` `disabled = true` + `#sync-note` = "in progress…"; when it flips back to idle re-enable the button.
  3. `loadFolders()` → render `#folder-browser`: one `h3` per account + a `.folder-row` per folder (`data-folder="<account>/<path>"`, name, unread bold when > 0, total); also fill `#search-folder` options (`value="<account>/<path>"`, label `account: path`), defaulting the selection to the first account's `INBOX`.
  4. `loadMessages(filter)` → build query string from `{q, from, folder, year, thread, limit: 50}` (omit empty params; `folder` from `#search-folder` or the last folder-row click); render `#message-table` rows (date as `YYYY-MM-DD HH:MM`, escaped from/subject via `escapeHtml`, folder, badges only when set); `#list-count` = "N shown"; empty result → a single `td colspan=4` "no messages match".
  5. Message row click → `loadMessage(id)` → `#message-view` unhide + `#message-list` kept (two-pane: view panel replaces nothing — it is its own section); `#mv-subject`, `#mv-headers` (one `div.mv-header` per header entry: `dt` = header name, `dd` = first value, monospace, values escaped), `#mv-body` = `body.text` (pre-wrap; null → "(no body)"), `#mv-body-note` unhide iff `body.kind === "html-extracted"` (text = `body.note`); action buttons enabled state: `#act-read` disabled iff the message is already read; `#act-unread`/`#act-flag`/`#act-unflag` enabled per the inverse state; `#mv-thread-link` text "show thread: <tid>" (click → `loadMessages({...filter, thread: tid, folder: "", q:"", from:"", year:""})` — thread expansion, clear the other filters).
  6. Action buttons → `postAction(id, action)`: `POST /api/message/<id>/action` `{"action"}`; 200 → `#mv-status` = response message (delete → append the API's `warning` text verbatim) + re-fetch `loadMessage(id)` (delete: the message is gone from the file system but may still be in the index — on 404 re-fetch, show `#mv-status` = "deleted locally — it will disappear from the index on the next index cycle" and re-run `loadMessages(filter)`); 423 → `#mv-status`/`#error-banner` = "busy — sync/index/agent in progress; retry shortly" (no state change); 409 → "index busy; retry later"; 401 → login banner; 502/500 → server error text.
  7. `#act-delete` → FIRST `window.confirm("Delete this message locally only? The server copy is untouched and the message will be re-downloaded on the next mbsync pull.")` — proceed only on `true`.
  8. `#sync-now` click → `POST /api/sync` (no body) → 200 → `#sync-note` = "requested " + local time + (lock === "held" ? " (in progress)" : " (waiting for next wake)"); the 5 s poll then reflects progress/completion via the lock state; 423-equivalent never happens (the endpoint always queues).
  9. `escapeHtml(s)` (pure), `fmtAge(s)` (pure), `fmtDate(ts)` (pure) — all exported via the module's test surface (the node harness reads them the same way the autotask tests do).
  10. Never `console.log` in production paths; no external URLs; no `eval`; `strict mode` via the module header.
- **Test seam requirements (normative for the stub tests):** `setTransport(fn)`, the pure helpers above, and every renderer taking `(container, data)` so stubs can call them directly; `document`/`window` access must be behind the DOM so the node harness can stub it (mirror the autotask pattern exactly).

## Tasks

### Task 1: `src/mail_keeper/web/static/app.js` (create)
- **Do:** implement the behavior spec; target ≤ ~900 lines; JSDoc on every function; module header documenting the contract (endpoints, auth-by-cookie, the 401 banner rule, the delete confirm text).
- **Notes:** no dependencies; no top-level await; must run on node for the stub tests (guard `window`/`document` access per the autotask pattern).

### Task 2: `tests/test_web_static_js.py` (create)
- **Do:**
  1. `node --check src/mail_keeper/web/static/app.js` → exit 0 (subprocess, test skips cleanly if node is absent — it is present on this machine).
  2. DOM-stub harness under node (mirror autotask `test_web_console_tabs.py`): stub `document` (getElementById returning elements with textContent/innerHTML/classList/setAttribute/hidden/disabled/dataset + addEventListener + a querySelectorAll returning canned rows), `window` (confirm → true/false, setInterval → no-op), a scripted transport via `setTransport`; then assert:
      - `init()` flow: `fetch` calls hit `/api/status`, `/api/folders`, `/api/messages` with the default `folder` param (first account's INBOX);
      - search submit: transport receives `/api/messages?q=foo&from=bar&folder=a%40x%2FINBOX&year=2026` (param building + order-independent equality of the parsed query);
      - message row click → `/api/message/<id>` fetched; `renderMessage` puts the subject, every header, and the body text into the stub DOM; `body.kind === "html-extracted"` → `#mv-body-note` unhidden with the note text; plain → hidden;
      - `#act-read` click → transport receives `POST /api/message/<id>/action` body `{"action":"mark-read"}`; 200 → re-fetch of the message happens; 423 → the busy text lands in `#mv-status` and NO re-fetch;
      - `#act-delete` with `window.confirm` stubbed `false` → **no** POST at all; stubbed `true` → POST `{"action":"delete"}`; 200 → `#mv-status` contains the API warning text (assert the substring "re-downloaded");
      - any call returning 401 → `#login-banner` unhidden;
      - `#mv-thread-link` click → `/api/messages?thread=<tid>` with the other filters cleared.
  3. Pure-helper unit tests (node or python-invoked node): `escapeHtml("<b>&'\"")` correct; `fmtAge(0/42/3700)`; `fmtDate` round-trip for a known ts.
  4. Full boot: pytest TestClient on the assembled app (both routers, real static dir, loopback, tiny fixture index): `GET /` 200 (shell) AND `GET /static/app.js` 200 with `content-type` js and length > 1 KB.
- **Acceptance:**
  1. `pytest tests/test_web_static_js.py -v` all pass.
  2. `pytest tests/ -q` (whole mail-keeper suite) green.
  3. `node --check` passes (also reported from the test).
  4. Diff shows exactly your two files.

## Out of Scope
- Virtualization/pagination beyond the 50-row view (the API cap is 100; documented), keyboard navigation, drag & drop, a separate login JS (the login page is server-rendered, Task 1), any framework.

## Notes
- If the DOM-stub approach in autotask's tests differs from what is feasible here, keep the SAME test file name and report the adaptation — the behavioral assertions above are the contract.
- Result file: `planning/mail-web-console/dev_task_5_web_static_js.md` (task number 5).
