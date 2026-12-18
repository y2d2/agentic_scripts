# Work Plan: Mail Web Console (token-authenticated web UI for the dock mail profile)

**Purpose:** Refine the architect plan `mail_web_console_plan.md` into dispatch-ready dev tasks: a `mail-web` service + `mail-web-relay` in the dock's mail profile (mirroring the autotask app+relay pair), built in the mail-keeper repo, with sync-now trigger wake and local-only mail actions.

## Objective

Give the dock's mail profile a human-facing surface: full-text search + message read over the notmuch 0.38.3 index and Maildir mirror, "sync now" that wakes `mail-sync` within ~5 s via a file trigger, and per-message actions (read/unread, flag/unflag, local-only delete) — all inside the dock's hardening model (read-only rootfs, cap_drop ALL, no-new-privileges, numeric uid, no secrets in the image, no egress for the web container). Success: on the dock host, `MAIL_WEB_PUBLISH` (default `127.0.0.1:8766`) serves the console behind a bearer token/login cookie; search reflects the live index; "sync now" starts a lock-guarded mbsync cycle within ~10 s; actions update Maildir + index without racing the 5-minute index loop.

## Execution targets & branches (verified 2026-12-15)

| Repo | Path | Base | Work branch |
|---|---|---|---|
| mail-keeper (Lane MK) | `/workspace/Python/mail-keeper` | `origin/main` @ `3c0ae82` (= "Merge pull request #1 from y2d2/feat/dock-integration"; `17fcac6` is now an ancestor of main — **user-confirmed 2026-12-15**) | `feat/web-console` (dev creates from `origin/main` after `git fetch`) |
| oc_docker (Lane DK) | `/workspace/docker/opencode_dock` | `v2` @ `46f0f3a` (== origin/v2) | `feat/mail-web-console` (dev creates from `v2`) |

- **Dock repo dirty state (user-confirmed: leave as-is):** the `autonomous_task_overview` submodule is checked out at `e7c7e25` (an ancestor of the recorded pin `53c639d`) → shows as ` M`. **Every Lane DK commit must `git add` only its task path(s) — never `git add -A`** — so this gitlink is never swept into a commit.
- **mail-keeper local `main` is a rewritten, diverged line** (local `fe333be` vs origin `281af76` pre-merge, same messages — the key-hygiene rewrite). It is NOT touched by this work; the work branch starts from `origin/main` (post-merge). Resolving the divergence is separate repo-management work (out of scope).
- The dock currently pins mail-keeper at `17fcac6`; Task 16 bumps the pin to the pushed Lane-MK tip.

## Research findings (folded into the plan — read before executing)

KB entry: `/workspace/Research/containers-security/notmuch-0.38-3-write-path-semantics.md` (empirically verified on the exact dock stack, notmuch 0.38.3 + xapian 1.4.22, hermetic fixtures, live mirror untouched). Consequences:

1. **`notmuch remove` does not exist in 0.38.3** (exit 1, "Unknown command"). Delete = unlink the Maildir file + `notmuch tag -all id:X`; the DB entry is cleaned lazily by the next `notmuch new` ("Removed 1 message", ≤ `MAIL_INDEX_INTERVAL` lag). Re-download + `notmuch new` → searchable again with fresh tags `{unread, inbox}` and a new thread id. (Replaces the plan's `notmuch remove` decision.)
2. **Xapian lock: block, don't fail-fast.** `notmuch tag` while another process holds the DB blocks on the kernel OFD lock (no timeout in this build) then succeeds. The fail-fast error path is unreachable in this build. Since the index loop runs `notmuch new` *under* `run/sync.lock` and web actions take the same lock, loop-vs-web contention cannot happen in the normal path — the "one retry on Xapian contention" design simplifies to: **hold `sync.lock` for the whole action + wrap notmuch invocations in a defensive 60 s subprocess timeout** (test seam `notmuch_timeout`).
3. **`synchronize_flags=true` (verified):** `tag -unread` on `new/<f>` → moves to `cur/<f>:2,S`; `tag +unread` clears `S` but the file **stays in `cur/`** (never moved back to `new/`); `F` flag ↔ `+flagged`/`-flagged`; flags written ASCII-ordered. Writer config must set `synchronize_flags=true` (the reader's generated config sets `false` — readers never flag).
4. **`notmuch tag` on a zero-match id exits 0 silently** → every action verifies with a follow-up `notmuch count`.

Other planning findings (this review):

5. **Permission gap (plan premise corrected):** `dock init_mail` creates `backup/`, `notmuch/`, `run/` at mode **2750** (group `r-x`, *not* group-writable), and `fix_group_read` grants only `g+r`/`g+rx` — so a group-member web uid cannot write the trigger or actions. Required changes (all in existing mail-profile code, Tasks 7/8/12 + README table in Task 14): `run/`, `backup/`, `notmuch/` → **2770** in `init_mail`; Maildir dirs get `g+w` via extended `fix_group_read`; `notmuch/xapian` dir gets `g+w` via a post-`new` chmod in the index loop. No existing container's behavior changes (keeper mounts these ro; only the new web container gains effective write scope — consistent with the plan's actions-mounts trust decision).
6. **Browser auth:** the autotask SPA sends no auth header (its LAN flow is curl/tunnel; RUNBOOK proves it via curl). The mail console must work **in a browser** (plan Task 4 acceptance) → add the login-cookie flow the dock relay template comment already anticipates ("bearer token / /login cookie"): unauthenticated `GET /` serves a login form; `POST /login` validates the token and sets a stateless derived session cookie (`HttpOnly`, `SameSite=Lax`, 12 h); middleware accepts bearer header OR cookie. (Task 1; SPA depends on the cookie in Task 5.)
7. **Trigger semantics (refined contract):** web writes `run/sync.trigger` (identity = mtime, second resolution); sync loop's idle sleep becomes chunked (`MAIL_SYNC_WAKE_INTERVAL`, default 5 s); a trigger is consumed only when the cycle actually ran (lock acquired); a busy-skip suppresses re-attempts for the current interval and retries from the next one (no lost trigger, no concurrent cycles, at most one extra idempotent cycle after a restart). `run/` stays **ro for mail-sync** (marker is in-memory — matches the plan's staleness decision).
8. **Healthchecks use `python3 -c` urllib** (mail images have no curl — verified by verify check 14k's comment).
9. **Date filter is year-prefix only** (`date:YYYY*`) — `after:`/`before:`/`last:` are silently misread as free text in this notmuch build and the reader's `q_and` refuses them; the API exposes only `q/from/folder/year/thread` so broken forms cannot be constructed (Task 2/5, documented in README Task 14).
10. **Dev machine has notmuch 0.38.3 installed** (exact dock version) + Python 3.12.3 + node — all hermetic fixture tests run locally; no docker CLI here, so image/compose acceptance is static-grep + operator dock-host steps.

## Task table (16 tasks, two parallel lanes)

| # | Lane | Task | File(s) (1 source + 1 test per task) | Depends on |
|---|---|---|---|---|
| 1 | MK | Web app core (create_app/serve, bearer + login cookie, /login, /logout) | `src/mail_keeper/web/__init__.py`, `tests/test_web_app.py` | — |
| 2 | MK | Read API (status/folders/messages/message) | `src/mail_keeper/web/api_read.py`, `tests/test_web_api_read.py` | 1 |
| 3 | MK | Write API (POST /api/sync trigger; action endpoints, flock, notmuch writer) | `src/mail_keeper/web/api_write.py`, `tests/test_web_api_write.py` | 1, 2 |
| 4 | MK | SPA shell (index.html) | `src/mail_keeper/web/static/index.html`, `tests/test_web_static_html.py` | 1 |
| 5 | MK | SPA logic (app.js) | `src/mail_keeper/web/static/app.js`, `tests/test_web_static_js.py` | 4 |
| 6 | MK | Image `oc-mail-web` (Dockerfile.web, notmuch 0.38.3 gate, venv fastapi/uvicorn) | `docker/Dockerfile.web`, `tests/test_dockerfile_web.py` | 1–5 |
| 7 | MK | sync-loop wake (chunked wait, trigger protocol, `fix_group_read` g+w) | `docker/sync-loop.sh`, `tests/test_sync_loop_wake.sh` | — (parallel-safe with 1–6: different files) |
| 8 | MK | index-loop xapian g+w chmod | `docker/index-loop.sh`, `tests/test_index_loop_chmod.sh` | — (parallel-safe) |
| 9 | MK | mail-keeper README (web console section) | `README.md`, `tests/test_readme_web.sh` | 1–8 |
| 10 | DK | Relay template (mail/relay-web/default.conf.template) | `mail/relay-web/default.conf.template`, `tests/test_relay_template.sh` | — |
| 11 | DK | Compose services (mail-web, mail-web-relay, mailweb_net, mail_pub) | `docker-compose.yml`, `tests/test_compose_mail_web.py` | 10 |
| 12 | DK | Dock CLI (preflight web checks, `wx` helper, verify 14m–14p, mail-logs allowlist) | `dock`, `tests/test_dock_web.sh` | — (parallel-safe with 10/11) |
| 13 | DK | .env.example (mail web block) | `.env.example`, `tests/test_env_example.sh` | — (parallel-safe) |
| 14 | DK | Dock README §10b (services/data/lock/env tables, Web console subsection, 2770 modes, [14a]–[14p]) | `README.md`, `tests/test_readme_mail_web.sh` | 11, 12 |
| 15 | DK | Mermaid (docs/architecture/mail.mmd — mirrors Task 14's inline block) | `docs/architecture/mail.mmd`, `tests/test_mail_mmd.sh` | 14 |
| 16 | DK | Submodule pin bump (gitlink only) | mail-keeper gitlink commit | 9 (Lane MK pushed) |

**Scheduling:** two background dev dispatches run in parallel — one per lane (different repos ⇒ no conflicts). Within a lane tasks are **consecutive** (same repo/branch: each dispatch after the previous task's result is verified). Same-repo tasks are never concurrent, even on different files. Dispatch loop per task: dispatch → await idle notification → read `dev_task_<N>_<desc>.md` → verify acceptance → next.

**Dispatch order:** start T1 (MK) ∥ T10 (DK) simultaneously; then follow the dependency chains. T16 dispatches only after T9 completes and `feat/web-console` is pushed to origin.

## Global conventions for all dev tasks

- **Git (per `git-workflow`):** clean tree check first (Lane MK: `main` rewrite left in place, untouched; Lane DK: autotask gitlink ` M` left in place — never `git add -A`, commit only the task's paths); feature branches pushed with `-u` on creation; commits prefixed `OC: <summary>`; push after each task commit. No destructive operations, ever.
- **Python style:** match repo conventions exactly — Google-style docstrings with the repo's `Purpose:`/`Rationale:`/`Args:`/`Returns:`/`Example:` headers (mirror `src/mail_keeper/mail/reader.py`), `from __future__ import annotations`, ruff clean (`E,F,I,UP,W`, line 100, py312). Tests hermetic under `tmp_path` (never touch `/workspace/docker/mbsync/`); bash harnesses `set -uo pipefail` + `mktemp -d` + `trap rm -rf`, printing PASS/FAIL lines and a non-zero exit on failure (mirror `tests/update_sandbox.sh` / `tests/test_mail_reader.py` fixture pattern).
- **JS:** ES2020 vanilla, JSDoc on every function (mirror autotask `static/app.js`), `node --check` must pass, DOM-stub tests under node (mirror autotask `tests/test_web_console_tabs.py`).
- **Docs:** every new shell script keeps its header docblock updated (CYCLE/ENV/SECURITY MODEL sections); shellcheck-clean where available.
- **Result reports:** one file per task at `planning/mail-web-console/dev_task_<N>_<desc>.md` per `skill: sub-agent-communication` (verbatim acceptance table, files table, test results, blockers).

## Out of scope

- Server-side delete (IMAP expunge) — local-only delete + documented re-download (plan alternative 7).
- Rendered HTML message view (needs sanitizer + XSS review) — extracted-text fallback with visible label (plan alternative 6).
- TLS for the console (cleartext HTTP on the internal LAN, same posture as autotask — documented residual risk).
- Finer date-range queries (`after:`/`before:`/`last:` refused by this notmuch build) — year prefix only.
- Mail-keeper agent changes (the open `oc_config` rewrite issue) — untouched.
- Resolving the mail-keeper local-`main` rewrite divergence — separate repo-management decision.
- Changing `mail-sync`'s `run:` mount (stays `:ro`; trigger marker is in-memory).

## Operator steps (dock host — no docker CLI on this dev machine)

- **O1 — deploy:** merge/checkout the dock feature branch per your PR flow; `git submodule update --init mail-keeper` (Task 16 pin); `sudo ./dock init` (re-applies 2770 modes to the existing `MAIL_DATA_DIR` — idempotent, existing content untouched); `sudo ./dock build` (builds `oc-mail-web`, notmuch gate); `sudo ./dock up`; `sudo ./dock verify` (checks [14a]–[14p] green).
- **O2 — acceptance on the live dock:** browser at `MAIL_WEB_PUBLISH` (LAN IP) → login form → token; search spot-check parity with `mail-search`; "sync now" → "cycle start" in `./dock mail logs mail-sync` within ~10 s; mark-read + flag on a live message (verify via `mail-search`); delete a disposable message → observe re-download on the next pull (documented behavior).
- **O3 — repo management:** merge mail-keeper `feat/web-console` → `main`, then re-bump the dock pin (or `./dock update`, which pins submodules to origin/main).

## Risks & assumptions

- **[Assumption — user-confirmed 2026-12-15]** base branches per the table above ("it is already merged. Check again" — verified: `origin/main` = `3c0ae82`).
- **[Assumption — user-confirmed 2026-12-15]** dock autotask submodule checkout left as-is; Lane DK commits avoid it.
- **[Risk — web uid write scope]** 2770/g+w chain makes `backup/`, `notmuch/xapian`, `run/` group-writable; only the new `mail-web` container has both the group and rw mounts (keeper ro). Accepted by the plan's actions-mounts decision; Task 14 documents it; Task 12 verify [14p] probes it non-destructively.
- **[Risk — notmuch tag blocking]** if an external process (manual `notmuch` on the host) holds the Xapian DB, a web action can block up to the 60 s timeout → 409 "index busy". Normal loop-vs-web path is fully serialized by `sync.lock`.
- **[Risk — index lag after delete]** the id may still match search for ≤ `MAIL_INDEX_INTERVAL` after delete; UI/API state this explicitly.
- **[Note — dev machine]** no docker CLI: image build, compose up, and all dock-host acceptance are operator steps O1/O2.

## Status

- [x] work_plan.md (this file) — written
- [x] 16 task files `work_plan_task_<N>_<desc>.md` — written
- [x] Approval gate — APPROVED (user chose "Approve — dispatch tasks", 2026-12-17)
- [x] Dispatch wave 1: T1 ∥ T10
- [x] Lanes MK (1→9) and DK (10→16) — all 16 tasks dispatched, verified, committed + pushed
- [x] Final report + completion question

### Completion summary (2026-12-17)

| # | Task | Result | Commit(s) | Result file |
|---|---|---|---|---|
| 1 | Web app core | PASS (11/12 verbatim; #7 PASS* — uvicorn 0.55/0.58 re-raise SIGTERM → 143 after graceful shutdown, documented) | `894ed79` | `dev_task_1_web_app_core.md` |
| 2 | Read API | PASS (filename[0]=absolute pinned; no show-thread-wrapper in this build) | `a47fc57` | `dev_task_2_web_api_read.md` |
| 3 | Write API | PASS (+ follow-up: `/api/status` stale-trigger cleanup) | `a54744c`, `8f77724` | `dev_task_3_web_api_write.md` |
| 4 | SPA shell | PASS (+ follow-up: `#search-year` 2020–2026 options) | `fc93e45`, `b5b9941` | `dev_task_4_web_static_html.md` |
| 5 | SPA logic | PASS (node DOM-stub harness; fmtAge(null) bug caught+fixed) | `a60575c` (+T4 follow-up) | `dev_task_5_web_static_js.md` |
| 6 | Image `oc-mail-web` | PASS (python-dotenv added — startup chain needs it) | `61afe79` | `dev_task_6_dockerfile_web.md` |
| 7 | sync-loop wake | PASS (literal cycle-count assertions unsatisfiable under the fixed top-of-loop cycle → intent asserted, documented) | `f26a79d` | `dev_task_7_sync_loop_wake.md` |
| 8 | index-loop xapian g+w | PASS (t5 SKIP — root bypasses permission checks, per plan rule) | `8eca5a3` | `dev_task_8_index_loop_chmod.md` |
| 9 | mail-keeper README | PASS (pushed tip = T16 pin) | `af52e7c` | `dev_task_9_mk_readme.md` |
| 10 | Relay template | PASS (base was 1 commit behind origin/v2 → merged, no force-push) | `d0a8533`, merge `c2bad36` | `dev_task_10_relay_template.md` |
| 11 | Compose services | PASS (#4 operator-side: `docker compose config` = O1) | `51f40be` | `dev_task_11_compose_services.md` |
| 12 | Dock CLI | PASS (case-9 "no FAIL" unreachable with no-docker stub → stated intent asserted) | `67ac1bc` | `dev_task_12_dock_cli.md` |
| 13 | .env.example | PASS | `c267c14` | `dev_task_13_env_example.md` |
| 14 | Dock README §10b | PASS (inline mermaid parse-verified mermaid 11.17.2) | `080357b` | `dev_task_14_dock_readme.md` |
| 15 | Mermaid `.mmd` | PASS (+ follow-up: DOCK edge label `[14a]-[14p]`) | `6fbbaf6`, `ece96ab` | `dev_task_15_mail_mmd.md` |
| 16 | Submodule pin | PASS (pin → `af52e7c208ccfb803ce6c2cd266a211bd4617020`; pre-task pin was `3c0ae82`, not `17fcac6` — forward move, no criterion affected) | `1431b22` | `dev_task_16_submodule_pin.md` |

**End state:**
- Lane MK — `feat/web-console` in mail-keeper: tip `af52e7c208ccfb803ce6c2cd266a211bd4617020` pushed to origin; suite 273+ passed, ruff clean; local `main` (rewritten diverged line) untouched.
- Lane DK — `feat/mail-web-console` in oc_docker: tip `1431b22` pushed; base synced with origin/v2; `mail-keeper` gitlink = `af52e7c…`; only the user-decided ` M autonomous_task_overview` checkout remains.
- Operator steps (dock host): **O1** build + `docker compose --profile mail config` + bring-up; **O2** `./dock verify` (14m–14p) + real `notmuch tag` acceptance + browser/console smoke; **O3** merge `feat/web-console` → mail-keeper `main` and re-pin (or `./dock update`).
