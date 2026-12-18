# dev Output — Task: SPA logic (static/app.js)

**Task:** #5    **Session:** ses_d7be1136effegrimqjOMY55yjA    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, coding-standards, python-dev-loop, git-workflow

## Summary
Created the single-file ES2020 SPA frontend for the mail console and its hermetic
test suite, on `feat/web-console` (base `fc93e45`, clean at start).

- **`src/mail_keeper/web/static/app.js`** (1032 lines): strict-mode module, zero
  dependencies, no top-level await, no `console.log` in production paths, no
  external URLs, no `eval`; JSDoc on every function and a module header documenting
  the API contract. Implements: boot guard (`DOMContentLoaded` when
  `readyState === "loading"`); `init()` = `loadStatus()` + `loadFolders()` in
  parallel (`Promise.allSettled`) then the default-folder list load (first
  account's INBOX — the read API refuses a clause-less query); status strip
  rendering (counts, `N s ago` age, `sync: idle` / `sync: in progress` lock
  badge, `#sync-now` enable/disable, `#sync-note` "requested … (in progress |
  waiting for next wake)"); folder browser rendering (per-account `<h3>` blocks,
  `data-folder="<account>/<path>"` rows, bold unread counts); two-pane message
  list (rows with escaped subject, unread/flagged badges, `data-id`, "N shown");
  message view (raw subject, every header escaped with array values taking their
  FIRST entry, body text, `html-extracted` note, inverse button states from
  tags, "show thread: <tid>" link); search row (go click + Enter in
  `#search-q`/`#search-from`, `buildQuery` order q/from/folder/year/thread +
  fixed `limit=50`, reset); actions via `POST /api/message/<id>/action`
  (mark-read/unread/flag/unflag/delete with the native-`confirm` gate text
  verbatim; 200 re-fetch + derived status text; delete warning verbatim, 404
  re-fetch → index-lag note + list re-run; 423 → plan-pinned busy text in
  `#mv-status` AND `#error-banner`, no re-fetch; 409 → "index busy; retry
  later"; 500/502 → server error text verbatim); `POST /api/sync` from
  `#sync-now`; ANY 401 → `#login-banner` unhidden and all further calls stopped
  (cookies only — never an `Authorization` header); 5 s `setInterval` polling
  `loadStatus` only (the list is never re-polled); `escapeHtml` (all five
  `&<>"'`), `fmtAge` ("N s ago" / "n/a"), `fmtDate` (local `YYYY-MM-DD HH:MM`).
  Test surface exported on `window.__mailweb` / `globalThis.__mailweb`
  (mirrors autotask's `__plansmd`), including `setTransport` for scripted
  harnesses.
- **`tests/test_web_static_js.py`** (19 tests): the `node --check` syntax gate;
  the three pure seams (`escapeHtml` / `fmtAge` / `fmtDate`) exercised through
  app.js's REAL code in Node (one seam per process — autotask's `_seam`
  pattern); 14 DOM-stub scenarios driving the REAL `init()` + listeners against
  a scripted transport (init flow, search param building, row→view render,
  html-extracted note, mark-read POST + re-fetch ordering, 423 no re-fetch,
  delete confirm false/true/404-re-fetch, 401 banner + call stop, thread-link
  expansion, lock-held status, `#sync-now` request note, folder-row click
  delegation); and the full boot over the assembled app (both routers, the REAL
  static dir, loopback, a tiny fixture index) asserting `GET /` serves the shell
  AND `GET /static/app.js` serves the script (javascript content-type, > 1 KB).

Both files committed (message: `OC: Add SPA logic (static/app.js) + node
DOM-stub harness tests`) and pushed to `origin/feat/web-console`.

## Files
| File | Action | Why |
|---|---|---|
| `src/mail_keeper/web/static/app.js` | create | The SPA logic: all console behavior per the task-5 spec, mounted by the task-4 shell's `<script src="/static/app.js">`. |
| `tests/test_web_static_js.py` | create | Hermetic tests: node syntax gate, real-code seam tests, DOM-stub behavioral scenarios, and the full boot test (shell + script served by the assembled app). |

## Build / Tests
- `node --check src/mail_keeper/web/static/app.js`: PASS (also asserted inside the suite by `test_node_check_app_js`).
- `uv run pytest tests/test_web_static_js.py -v`: PASS — 19 passed (5.5 s).
- `uv run pytest tests/ -q`: PASS — 272 passed, 1 warning (46 s). (Plan says `pytest`; the project's runner is `uv run pytest` against the venv — same suite.)
- `uv run ruff check tests/test_web_static_js.py` + `uv run ruff format --check`: PASS (one 101-char fixture line wrapped; file auto-formatted by `ruff format`; re-ran the full suite after reformat — still 272 green).
- `git status` before commit: exactly the two new files untracked; commit `2 files changed, 2064 insertions(+)`; pushed `fc93e45..a60575c` (message above).

## Acceptance Verification
| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `pytest tests/test_web_static_js.py -v` all pass. | PASS | 19/19 passed (`uv run pytest`, the project runner). |
| 2. | `pytest tests/ -q` (whole mail-keeper suite) green. | PASS | 272 passed, 1 warning (a pre-existing starlette TestClient deprecation warning). |
| 3. | `node --check` passes (also reported from the test). | PASS | `node --check src/mail_keeper/web/static/app.js` → OK; `test_node_check_app_js` in the file. |
| 4. | Diff shows exactly your two files. | PASS | `git status --short` before commit: only the two new files; commit = exactly those two (2064 insertions). |

## Blockers
None.

## Notes (reported adaptations & observations)
Harness adaptations (the task plan allows reporting deviations; the behavioral
assertions are the contract):
- **(a) `setTransport` + `DOMContentLoaded` instead of a fetch stub.** The
  autotask harness stubs `fetch` and relies on `readyState === "complete"`.
  Here app.js is loaded with `document.readyState === "loading"` (the real
  boot path) and `init()` is started by firing the CAPTURED
  `DOMContentLoaded` listener AFTER `globalThis.__mailweb.setTransport(...)`
  installs the scripted transport; the stub `fetch` rejects, so any
  transport-bypass fails loudly.
- **(b) Stub element shape.** The renderers take `(container, data)` and read
  their slots via `container.querySelector("#<id>")`, so stub elements carry a
  `querySelector` that resolves the shell's id contract against the shared
  element map; they also carry `value` (search inputs/selects), a `listeners`
  map (the click wiring), `dataset`, `disabled`, `hidden`, `className`,
  `innerHTML`, `textContent`. The stub mirrors the shell's initial state:
  `#error-banner`, `#login-banner`, `#message-view`, `#mv-body-note`,
  `#sync-note`, `#mv-status` start hidden (the shell is the source of truth).
- **(c) No-id `tbody` (task-4 advisory).** `#message-table`'s `tbody` has no
  id, so the harness resolves `document.querySelector("#message-table tbody")`
  and every element's `querySelector("#message-table tbody")` to the shared
  tbody stub.
- **(d) Rule matching on decoded paths.** The app percent-encodes ids (e.g.
  `m1%40example.com`); the scripted transport matches rules by DECODED path +
  optional method / body `action` / per-path call index, and records a
  decoded `pathOnly` per call so the Python matchers compare on decoded ids.
  One scenario can therefore answer the row-click load and the post-action
  re-fetch differently (the delete-404 scenario).
- **(e) One-line script discipline.** The harness is one concatenated line in
  Python, so a `//` line comment once swallowed the whole script (silent exit
  0, empty output); all in-script comments are `/* */` — a regression trap
  documented in the module docstring.

Behavioral deviations/observations (implemented per the plan's spec items):
- The shell's search row has NO `<form>` (the go button is `type="button"`),
  so "submit" = `#search-go` click + Enter in `#search-q`/`#search-from`
  (with `preventDefault`), documented in the module header.
- `fillFolderOptions` DROPS the shell's "all folders" option — selecting it
  would issue the clause-less query the read API refuses with 400; the default
  selection is the first account's INBOX.
- The plan's search-submit expected URL omits `limit`, but spec item 4 fixes
  `limit=50` on every list load; the test asserts BOTH the exact path
  `/api/messages?q=foo&from=bar&folder=a%40x%2FINBOX&year=2026&limit=50` AND
  parsed-query equality.
- The server's 423 body says "…run in progress…"; the plan-pinned UI text is
  "busy — sync/index/agent in progress; retry shortly" — the plan wording is
  the UI contract and is asserted verbatim (app.js replaces the server text
  for 423; 409/500/502 use the server's error text).
- The 401 middleware envelope is `{"detail": "unauthorized"}` (no `error`
  field) — the harness rejects on status code; app.js unhides `#login-banner`
  on any 401 regardless of body.
- `fmtAge(null)` needed an explicit null check in app.js (`Number(null) === 0`
  in JS) — caught by `test_seam_fmt_age`, fixed in the shipped code.
- Out-of-spec observation (NOT implemented, task-4 territory): `#search-year`
  ships only "all years" — no per-year options are generated, so the year
  filter is unusable in a real browser unless its value is set programmatically
  (the test does that, as the spec's search case requires).

## Next Steps
- The `#search-year` options gap above belongs to the task-4 shell — consider
  generating year options there (or accept the select as a manual-advanced
  input).
- Task 6+ per the global plan (e.g. manual browser verification / autotask
  wiring of the console) can build on this commit (message: `OC: Add SPA
  logic (static/app.js) + node DOM-stub harness tests`).
- If a real-browser pass reveals a 423 UX preference for the server's own
  wording, the `BUSY_TEXT` constant in app.js is the single place to change.

## Follow-up
**Date:** 2026-12-17    **Commit:** `b5b9941` (`OC: mail-web-console: shell #search-year options 2020..2026 (year filter contract)`), on `feat/web-console` after `a60575c`, pushed.

What changed (the `#search-year` gap flagged in Notes, now closed per the
Task 4 shell spec — `value=""` "all years" first, then 2020..current-year
descending):
- `src/mail_keeper/web/static/index.html`: `select#search-year` extended with
  static `<option value="YYYY">YYYY</option>` entries `2026, 2025, 2024, 2023,
  2022, 2021, 2020` (descending, build-year 2026 first); "all years"
  (`value=""`) kept first. No other markup changes (+7 lines).
- `tests/test_web_static_html.py`: new `test_search_year_options` — extracts
  the `#search-year` option (value, text) pairs and asserts the sequence
  `["", "2026", …, "2020"]`, the "all years" label on the empty value, and
  label == value for every year option (+18/-3 lines; `import re` added).
  app.js needed no change (it only reads/resets `#search-year`.value —
  verified at lines 636/900; the Task 5 DOM harness stubs the select, so its
  programmatic `set` op is unaffected).

Test results:
- `uv run pytest tests/test_web_static_html.py tests/test_web_static_js.py -v`: PASS — 26 passed (7 html incl. the new test + 19 js).
- `uv run pytest -q`: PASS — 273 passed, 1 warning (272 + 1 new).
- `uv run ruff check` (the two touched files) + `ruff format --check`: PASS. Repo-wide `uv run ruff check` reports 2 pre-existing errors in `mbsync/mutt_oauth2.py` (I001 import order, F401 unused `readline`), committed long ago in `f2583fa` — outside this task's scope and untouched here.
- Diff: exactly the two files (25 insertions, 3 deletions).

Staleness consideration (per spec): the year range is FIXED at
2020..build-year — the top is 2026 as of this build, so years after 2026 will
not be selectable until the shell is rebuilt/released, and mail older than
2020 is still reachable only via text/other filters (the floor is spec-pinned
at 2020). Acceptable per the Task 4 spec; if the range should track the
newest indexed mail instead, that would need app.js to generate the options
from `/api/status` (`newest_mail_ts`) at boot — out of scope here.
