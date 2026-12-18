# dev Output — Task: web static HTML (SPA shell)

**Task:** #4    **Session:** ses_d7bf44a24ffeluzv88r8AkK1UQ    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol

## Summary

Created the single-file SPA shell `src/mail_keeper/web/static/index.html` for the mail web console — same visual language as the autotask console (GitHub-flavored light theme, white `section` cards, `.badge` pills, monospace stack, `#eaeef2` table row borders), fully self-contained (inline `<style>` only, no external assets, no JS — `app.js` is Task 5) — carrying the complete normative element-id contract that Task 5's JS binds. Also created `tests/test_web_static_html.py`, a hermetic boot test that assembles the FULL app (read + write routers, loopback, `static_dir=None`) and proves the shell is served from the **real package `static/` dir** — the first task that activates Task 1's conditional static mount. The shell was built against the corrected API contract: `/api/messages` returns a **bare JSON array** (no wrapper, no count field), per Task 2's implementation (commit `47c442a`). No element ids were renamed; the contract list in the plan is fully present, plus `#app` and `#boot-msg` which the plan's layout contract itself mandates.

## Files

| File | Action | Why |
|---|---|---|
| `src/mail_keeper/web/static/index.html` | create | The SPA shell: all contracted element ids (`status-strip`/`st-*`/`sync-*`, `folder-browser`, `search-*`, `message-list`/`message-table`/`list-count`, `message-view`/`mv-*`/`act-*`, `login-banner`, `error-banner`, `boot-msg`), CSS adapted from the autotask template's vocabulary + `.danger` delete button, `.folder-row:hover`, `.message-row:hover` + `cursor:pointer`; 168 lines total (68 CSS / ~100 markup), within budget |
| `tests/test_web_static_html.py` | create | Boot test: full app assembly (both routers, one-message hermetic index, `static_dir=None` → package dir, loopback) — GET `/` 200 text/html with title + `app.js` tag + every contracted id; `GET /static/index.html` byte-identical to `GET /` (real mount); no external refs; no token surface; stdlib `html.parser` tag-balance sanity; read-only `/api/status` + `/api/folders` smoke proving both routers are live |

## Build / Tests

- `uv run pytest tests/test_web_static_html.py -v`: **PASS** — 6/6 passed (test_index_serves_shell_with_contract_ids, test_static_mount_serves_real_package_index, test_no_external_references, test_no_token_surface, test_document_is_well_formed, test_full_app_boot_smoke)
- `uv run pytest tests/test_web_app.py tests/test_web_api_read.py tests/test_web_api_write.py -q`: **PASS** — 38/38 passed (no regression; baseline was green before the change)
- `uv run ruff check tests/ src/`: **PASS** — all checks passed (the one `ruff format` complaint on my file is the same pre-existing multi-line `subprocess.run` house style used verbatim in `test_web_api_read.py`/`test_web_app.py`; 5 other repo files are format-dirty pre-change — format is not enforced here)
- Commit & push (dispatch: I own git): committed my two files only — `OC: Add web SPA shell (static/index.html) + boot test over the real static mount` (2 files, +462) — and pushed `8f77724..fc93e45` to `feat/web-console`; working tree clean after

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `pytest tests/test_web_static_html.py -v` all pass. | PASS | 6/6 passed, 0.65 s (run from `/workspace/Python/mail-keeper` via `uv run`) |
| 2. | `pytest tests/test_web_app.py tests/test_web_api_read.py tests/test_web_api_write.py -q` still green (no regression). | PASS | 38/38 passed, 7.38 s |
| 3. | Diff shows exactly your two files. | PASS | `git status --porcelain` showed exactly `src/mail_keeper/web/static/` + `tests/test_web_static_html.py` pre-commit; the commit contains exactly those two files (168 + 294 lines, +462 insertions, 0 deletions); tree clean after |

## Blockers

None.

Notes for the orchestrator (not blockers):

- **Element-id contract: unchanged, no renames.** All ids from the plan's test list are present verbatim, plus `#app` and `#boot-msg` (both mandated by the plan's layout contract — `#boot-msg` carries "loading…" and is removed by Task 5's init). No ids were added beyond the contract.
- **JS-rendered content (Task 5 must populate):** `#folder-browser` account blocks (`h3` + `div.folder-row[data-folder]` with `span.folder-name`/`span.folder-unread`/`span.folder-total`); `#search-folder` options (`value="<account>/<path>"`) and `#search-year` options (`2020`..current year descending — the shell only pre-seeds the static `value=""` "all folders"/"all years" defaults, per "all dynamic values rendered by JS"); `#message-table` `tbody` rows (`tr.message-row[data-id]` + `td.msg-*` cells + conditional `span.badge.msg-unread`/`.msg-flagged`); `#mv-*` view content; all `st-*`/`sync-note` values. The `#message-table` `tbody` has **no id** — Task 5 should select it via `#message-table tbody` (I kept the contract minimal; adding an id there would be an append, say the word and it's a one-line follow-up).
- **CSS classes Task 5 will toggle (defined in the shell's `<style>`):** `.bold` (applied to `.folder-unread` when > 0), `.badge-success` (lock idle) / `.badge-pending` (lock held) / `.badge-unknown` (initial state), `.badge-failure` + `.msg-error`/`.msg-ok`/`.banner banner-error` (error surface: `#error-banner` and `#mv-status`).
- **`#mv-body-note`** ships with the exact static text "HTML-only — showing extracted text" (em dash, matching the API's `body.note`) — Task 5 toggles only the `hidden` attribute.
- **`#login-banner`** text is exactly "Session expired — open / to sign in with the console token." with the `/` wrapped in `a href="/"`.
- Boot test uses `TestClient(app)` with `static_dir=None`; it asserts `GET /` and `GET /static/index.html` return **byte-identical** bodies, which only holds when the package `static/` dir is the mounted one — it fails if someone swaps in a dummy static dir.
- `GET /static/app.js` is intentionally unasserted (404s until Task 5), per the plan's "keep this test green standalone".

## Next Steps

- **Dispatch Task 5** (`work_plan_task_5_web_static_js.md`): the shell is ready; JS binds the contracted ids verbatim and must populate the JS-rendered elements listed under Blockers-notes above. Reminder: build against `/api/messages` → **bare JSON array**; `#list-count` shows the array length (the API has no total-count field); on 401 hide the shell into `#login-banner` (auth is cookie-based — no token handling in JS, no Authorization headers).
- After Task 5 lands, consider a follow-up to assert `GET /static/app.js` 200 in `test_web_static_html.py` (or the JS task's own test).
- Nothing for the user; no PR (per policy).
