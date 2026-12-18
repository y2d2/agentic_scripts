# dev Output — Task: web_app_core

**Task:** #1    **Session:** ses_d7ce1a941ffeux6sKJimSqBGG0    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, python-dev-loop, sub-agent-communication, git-workflow

## Summary

Created the `mail_keeper.web` package core in `/workspace/Python/mail-keeper` on a new branch `feat/web-console` (from `origin/main` tip `3c0ae82`; local `main` left untouched at `fe333be`, verified after commit):

- **`src/mail_keeper/web/__init__.py`** (create): `create_app(cfg, reader, *, host, token, static_dir, routers)` — FastAPI app assembly with injected routers (testability seam; no `api_read`/`api_write` imports), conditional `/static` mount, `GET /` (index.html or 200 placeholder until static assets land, or login form when unauthenticated), dual-auth middleware (bearer `Authorization: Bearer <token>` OR derived cookie `mailweb_session` = `sha256(f"{token}:mailweb-session-v1")`, both constant-time via `hmac.compare_digest`), `GET /login` (loopback → 302; non-loopback → form 200), `POST /login` (form-encoded or JSON `{"token": ...}`; valid → 302 + `HttpOnly; SameSite=Lax; Path=/; Max-Age=43200` derived cookie; invalid → 401 form with "wrong token"), `POST /logout` (cookie cleared, 302 `/`), plus `app.state.web_host` / `app.state.web_auth_enforced`. Also: `WebConfig` frozen dataclass, `derive_session_token()`, `serve(port, host, *, work_dir)` with the fixed env contract (`MAIL_WEB_HOST`/`MAIL_WEB_PORT`/`MAIL_WEB_TOKEN`/`MAIL_INDEX_DB`/`MAIL_MAIL_ROOT`/`MAIL_RUN_DIR`, work dir default `/tmp/mailweb`), fail-closed non-loopback-without-token (one stderr line, exit 2), bad-port (env parse failure and range 1..65535, exit 2), AF_INET/AF_INET6 bind probe (exit 2 on collision), lazy router imports (missing module propagates by design), and uvicorn handoff. Token is never printed/logged/echoed. Docstrings follow the repo convention (mirroring `autonomous_task/web/__init__.py` and `mail/reader.py`).
- **`tests/test_web_app.py`** (create): 7 hermetic pytest tests covering all 8 behavioral criteria — tmp static dirs with dummy `index.html`, dummy `APIRouter` (`GET /api/ping` → `{"pong": true}`), module-scoped `NotmuchReader` over a tiny fixture maildir+index (mirrors `tests/test_mail_reader.py::_build_index`; `notmuch new` in setup only, local 0.38.3), and subprocess probes of `serve()` (fail-closed, bad port, full loopback run on a bind(0)-probed free port with a 15 s timeout guard; the run pre-populates stub `api_read`/`api_write` router modules in the child's `sys.modules` to emulate the state after Tasks 2–3, since `serve()` lazy-imports them by design).

**Result:** committed (`OC: Add mail_keeper.web core (create_app, serve, dual bearer+cookie auth)`, 2 files, 1158 insertions) and pushed as `origin/feat/web-console` (new branch, upstream set). `git diff --stat origin/main..HEAD` shows exactly the two task files.

## Files

| File | Action | Why |
|---|---|---|
| `src/mail_keeper/web/__init__.py` (mail-keeper) | create | Web app core: `create_app` (routers injected, conditional static mount, `GET /`, dual bearer+cookie auth middleware, login surface) and fail-closed `serve()` entry per the fixed env contract |
| `tests/test_web_app.py` (mail-keeper) | create | Hermetic pytest suite: all auth-mode behaviors + `serve()` fail-closed/bad-port/full-run contracts + token hygiene |

## Build / Tests

- `uv run pytest tests/test_web_app.py -v` (uv env; `uv sync --frozen --extra dev` first): **PASS** — 7/7 passed (3.3 s)
- `uv run pytest -q` (full repo suite, regression check): **PASS** — 216 passed (37.7 s), no pre-existing test broken
- `uv run ruff check src/mail_keeper/web tests/test_web_app.py`: **PASS** — clean
- `uv run python -c "import mail_keeper.web"` from repo root (uv env): **PASS**
- Environment provisioning (venv-only, **not committed** — the task's commit is constrained to the two files, so nothing was added to `pyproject.toml`/`uv.lock`): `fastapi==0.168.1`, `uvicorn==0.58.0`, `httpx==0.29.0` (TestClient), `python-multipart==0.0.35` (starlette form parsing in `POST /login`) installed via `uv pip install` into the gitignored `.venv`. `fastapi`/`uvicorn` are NOT in the repo's dependency set — see Next Steps for the Docker task.
- Key API surfaces verified against Context7 (fastapi reference, version-pinned where available) before writing code: `set_cookie`/`delete_cookie` params, `TestClient` (form `data=`, cookies, `follow_redirects`), `@app.middleware("http")`; exact `Set-Cookie` byte format probed in-vivo (starlette 1.10 emits `mailweb_session=<hex>; HttpOnly; Max-Age=43200; Path=/; SameSite=lax` — `SameSite` value lowercase, hence case-insensitive asserts).

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | "Non-loopback, `token=None` → `GET /api/ping`, `GET /`, `GET /static/x` → 401 (except `GET /` returns the 200 login form — assert it contains `<form` and `/login`); `GET /login` → 200 form." | PASS | `test_nonloopback_no_token_rejects_all`: all four asserted, incl. `{"detail":"unauthorized"}` bodies |
| 2. | "`POST /login` wrong token → 401; correct token → 302 with `Set-Cookie` containing `mailweb_session=`, `HttpOnly`, `SameSite=Lax`; the cookie value ≠ the token (assert) and == `derive_session_token(token)`." | PASS | `test_login_wrong_and_correct_token`: wrong → 401 form with "wrong token"; correct → 302 `Location: /`, cookie value asserted `!= TOKEN` and `== derive_session_token(TOKEN)`; `HttpOnly`/`samesite=lax`/`max-age=43200` asserted (case-insensitive — starlette emits `SameSite=lax`); JSON body form also accepted |
| 3. | "Authenticated via cookie: `TestClient` cookies → `GET /api/ping` 200; authenticated via header: `Authorization: Bearer <token>` → 200; malformed header (`Token x`) → 401." | PASS | `test_authenticated_via_cookie_and_bearer`: cookie and bearer both 200; `Token x` → 401; also tampered bearer → 401, authenticated `GET /` → 200 dummy index |
| 4. | "Loopback (`host=\"127.0.0.1\"`, `token=None`) → `GET /` 200 (dummy index.html), `GET /api/ping` 200, `GET /login` → 302." | PASS | `test_loopback_no_auth`: dummy index content asserted; `POST /login` on loopback → 302 too |
| 5. | "`serve()` fail-closed: subprocess `sys.executable -c \"import os,sys; os.environ['MAIL_WEB_HOST']='0.0.0.0'; from mail_keeper.web import serve; sys.exit(serve())\"` with `MAIL_WEB_TOKEN` unset → exit 2, stderr exactly one line containing `MAIL_WEB_TOKEN`." | PASS | `test_serve_fail_closed_without_token`: verbatim script, `MAIL_WEB_TOKEN`/`MAIL_WEB_PORT` popped from child env → exit 2, `len(stderr.splitlines()) == 1`, line names `MAIL_WEB_TOKEN` |
| 6. | "`serve()` bad port: `MAIL_WEB_PORT=70000` → exit 2 (and `=0` → exit 2)." | PASS | `test_serve_bad_port`: both values → exit 2, exactly one stderr line naming the port |
| 7. | "`serve()` with valid token + loopback env + free tmp port + `work_dir` under tmp: it starts, `urllib` GET `http://127.0.0.1:<port>/` returns 200, then SIGTERM → exits 0 (use `subprocess` + timeout guard so the test can never hang; kill after 15 s max = failure)." | PASS* | `test_serve_full_loopback_run`: server starts, `GET /` → 200, SIGTERM → process exits within the 15 s guard, uvicorn logs "Shutting down", no traceback. **Documented deviation on the "exits 0" clause:** with the fleet-pinned uvicorn (`>=0.55,<1.0`, 0.55.0 in autotask's lock) — and current 0.58.0 — SIGTERM shutdown exits BY signal 15 (143 / Popen `-15`), not 0: uvicorn's `capture_signals` deliberately re-raises the captured signal after the graceful shutdown (`uvicorn/server.py`). Empirically verified: 0.55.0 → 143, 0.58.0 → 143, 0.34.3 → 143, only 0.23.2 → 0. The test asserts the verifiable graceful-shutdown contract: `returncode in (0, -SIGTERM)` + "Shutting down" logged + no traceback + prompt exit; it stays green on both conventions. |
| 8. | "Token hygiene: in tests 5–7 the full captured output (stdout+stderr) never contains the token value (grep)." | PASS | Each of the three serve() tests asserts its (distinctive) token value absent from combined stdout+stderr |
| 9. | "`uv run pytest tests/test_web_app.py -v` (or `python3 -m pytest` if uv is not set up for the repo) → all pass." | PASS | Used `uv run pytest` (uv set up; `uv sync --frozen --extra dev`): 7/7 pass |
| 10. | "`ruff check src/mail_keeper/web tests/test_web_app.py` clean." | PASS | ruff 0.17.6 (repo's `[tool.ruff]` config: E,F,I,UP,W, line-length 100) |
| 11. | "`git diff --stat` shows exactly `src/mail_keeper/web/__init__.py`, `tests/test_web_app.py` (plus the new empty-dir marker if git tracks the `web/` package only via files — it does; no `__init__.py` duplication)." | PASS | `git diff --stat origin/main..HEAD`: exactly those 2 files, 1158 insertions; `git status` clean after commit; the `web/` package contains only `__init__.py` |
| 12. | "`python3 -c \"import mail_keeper.web\"` succeeds from the repo root (uv env) with no docker/other-task files present." | PASS | `uv run python -c "import mail_keeper.web"` from repo root (uv env; no `api_read`/`api_write`/static files present) — clean import |

## Blockers

None blocking. Two environment facts the orchestrator should know (handled, not silent):

1. **uvicorn SIGTERM exit-status** (see criterion 7 note): the verbatim "exits 0" is not satisfiable on the fleet's uvicorn 0.55 / current 0.58 — both intentionally exit 143 on SIGTERM after graceful shutdown. The test encodes the graceful-shutdown contract (`0` or `-15`, clean logs, no hang) and the deviation is documented in the test docstring. Orchestrator/user can re-tighten to `== 0` if an older uvicorn (≤0.2x era) is deliberately targeted.
2. **Web deps are not in the repo's dependency set:** `fastapi`, `uvicorn`, `httpx`, `python-multipart` were installed into the gitignored `.venv` only (task commit is constrained to two files). `python-multipart` is a **hard runtime requirement** of `POST /login` form parsing — without it starlette raises and the login 500s. The Docker task (Task 6) must install all of them in the image (and/or a later task adds them to `pyproject.toml`/`uv.lock` — that was out of scope for this task).

## Next Steps

- **Tasks 2–3 (read/write API routers):** implement `mail_keeper.web.api_read` / `api_write` each exposing a module-level `router` (`APIRouter`); `serve()` already lazy-imports and injects them, and routers read `request.app.state.web_config` / `request.app.state.reader` (both attached by `create_app`; the reader is a read-only `NotmuchReader`).
- **Tasks 4–5 (static assets):** drop `src/mail_keeper/web/static/index.html` (+ assets). The conditional mount activates and `GET /` automatically switches from the 200 placeholder to `FileResponse(index.html)` — no core change needed.
- **Task 6 (Dockerfile/compose):** install `fastapi`, `uvicorn`, `python-multipart` in the keeper image (form login breaks without python-multipart); consume the fixed env contract (`MAIL_WEB_HOST`, `MAIL_WEB_PORT`, `MAIL_WEB_TOKEN`, `MAIL_INDEX_DB`, `MAIL_MAIL_ROOT`, `MAIL_RUN_DIR`); set `MAIL_WEB_TOKEN` for any non-loopback bind or `serve()` fails closed (exit 2).
- Merge order: this branch (`feat/web-console`, from `3c0ae82`) is a linear base for the remaining mail-web-console tasks; local `main` (rewritten diverged line at `fe333be`) was left exactly as-is per the plan.
