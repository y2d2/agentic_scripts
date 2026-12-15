# Task Plan: Web app core (create_app, serve, auth)

**Purpose:** Task 1 of 16 in the mail-web-console work plan (`planning/mail-web-console/work_plan.md`): the `mail_keeper.web` package core — FastAPI app assembly, fail-closed serve entry, and the bearer + login-cookie auth surface the browser console depends on.

## Objective

Create `src/mail_keeper/web/__init__.py` in the mail-keeper repo (new branch `feat/web-console` from `origin/main`) providing `create_app(...)` (routers injected, static mount, `GET /`, auth middleware, `GET /login`, `POST /login`, `POST /logout`) and `serve(port, host)` (env resolution, fail-closed token requirement, port validation, bind probe, uvicorn handoff), plus a hermetic test suite. End state: all auth-mode behaviors (loopback no-auth, non-loopback bearer, login cookie, fail-closed exit 2) pass under `pytest`.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`. `git fetch origin` first; `git status` must be clean (the local `main` is a rewritten diverged line — **leave it exactly as-is**; do not checkout/reset it). Create the work branch: `git checkout -b feat/web-console origin/main` (tip `3c0ae82`, which already contains the `docker/` tree via PR #1). Push with `git push -u origin feat/web-console` after your commit. Never `git add -A`; commit only your task's files.
- **Reference shapes (read first, they are the in-fleet contract):**
  - `/workspace/Python/autonomous_task_overview/src/autonomous_task/web/__init__.py` — `create_app(config, *, host, token)` with bearer middleware (`hmac.compare_digest`, 401 `{"detail":"unauthorized"}`), `_is_loopback_host` (frozenset `127.0.0.1`/`::1`/`localhost`), `serve()` with env-only token (`WEB_TOKEN_ENV`), fail-closed one-stderr-line exit 2, port range check, AF_INET/AF_INET6 bind probe, `uvicorn.run`. Mirror this structure and docstring style.
  - `/workspace/Python/mail-keeper/src/mail_keeper/mail/reader.py` — the repo's docstring convention (module docstring with Purpose/Rationale/Usage; functions with Purpose/Args/Returns/Raises/Example; type hints; `from __future__ import annotations`).
- **Why the login cookie (design decision, do not re-litigate):** the autotask SPA sends no auth header (its LAN flow is curl/tunnel), but this console must work **in a browser** on the LAN. So the middleware accepts EITHER `Authorization: Bearer <token>` OR a session cookie. The cookie is stateless/derived: `sha256(f"{token}:mailweb-session-v1").hexdigest()` — recomputed from the env token, no server state, no separate session secret. `HttpOnly; SameSite=Lax; Path=/; Max-Age=43200`.
- **Router injection (testability seam):** `create_app` does NOT import `api_read`/`api_write` (they arrive in later tasks). It takes `routers: list[APIRouter]` (default `[]`); `serve()` lazy-imports `mail_keeper.web.api_read.router` and `mail_keeper.web.api_write.router` inside the function body (so this module imports cleanly before those tasks exist).
- **Env contract (fixed — later tasks and the dock compose depend on it):** `MAIL_WEB_HOST` (bind host; default `127.0.0.1`), `MAIL_WEB_PORT` (default `8766`), `MAIL_WEB_TOKEN` (token; empty = absent; NEVER via argv), `MAIL_INDEX_DB` (default `/mail/notmuch`), `MAIL_MAIL_ROOT` (default `/backup`), `MAIL_RUN_DIR` (default `/mail/run`), work dir for generated notmuch configs (default `/tmp/mailweb`, overridable param `work_dir` for tests).
- **WebConfig dataclass** (defined in this module, frozen): `index_path: Path, mail_root: Path, run_dir: Path, work_dir: Path, notmuch_bin: str = "notmuch", notmuch_timeout: int = 60`. Attached as `app.state.web_config`; a `NotmuchReader` (built by whoever assembles the app — `serve()` and tests) as `app.state.reader`. Routers read both from `request.app.state`.
- **No secrets in logs:** the token value must never appear in stderr, logs, or response bodies (test asserts this).

## Tasks

### Task 1: `src/mail_keeper/web/__init__.py` (create)
- **Do:**
  1. Module docstring (Purpose/Rationale/Usage) documenting the env contract, the dual auth (bearer OR derived cookie), loopback no-auth, and fail-closed serve.
  2. Constants: `DEFAULT_WEB_HOST = "127.0.0.1"`, `DEFAULT_WEB_PORT = 8766`, `WEB_HOST_ENV = "MAIL_WEB_HOST"`, `WEB_PORT_ENV = "MAIL_WEB_PORT"`, `WEB_TOKEN_ENV = "MAIL_WEB_TOKEN"`, `COOKIE_NAME = "mailweb_session"`, `COOKIE_MAX_AGE = 43200`, `_LOOPBACK_HOSTS`, `_STATIC_DIR = Path(__file__).parent / "static"`.
  3. `@dataclass(frozen=True) WebConfig` per the context.
  4. `derive_session_token(token: str) -> str` — `hashlib.sha256(f"{token}:mailweb-session-v1".encode()).hexdigest()`.
  5. `create_app(cfg: WebConfig, reader, *, host=DEFAULT_WEB_HOST, token: str | None = None, static_dir: Path | None = None, routers: list | None = None) -> FastAPI`:
     - `app = FastAPI(title="mail web console", version="0.1.0")`; `app.state.web_config = cfg`; `app.state.reader = reader`.
     - Include each router from `routers or []`.
     - `static_dir = static_dir or _STATIC_DIR`; `app.mount("/static", StaticFiles(directory=static_dir), name="static")` — **only when the directory exists** (so tests can pass a tmp dir or None-safe path); tests will pass a tmp dir with a dummy `index.html`.
     - `GET /` route: if loopback OR request is authenticated → `FileResponse(static_dir / "index.html")`; else (non-loopback, unauthenticated) → the login form HTML (below) with 200.
     - Auth middleware (registered iff non-loopback): a request is authenticated when the `authorization` header is `Bearer <token>` (constant-time compare) OR the cookie `mailweb_session` equals `derive_session_token(token)` (constant-time compare); `token is None` → reject everything. Unauthenticated: `GET /` → login form 200; `GET /login` → login form 200; **everything else** (`/api/*`, `/static/*`) → 401 `{"detail":"unauthorized"}`.
     - `GET /login`: loopback → 302 redirect `/`; non-loopback → login form 200.
     - `POST /login`: accept form-encoded (`token` field) or JSON `{"token": ...}`; valid (and `token` set) → `302 Location /` + `Set-Cookie: mailweb_session=<derived>; HttpOnly; SameSite=Lax; Path=/; Max-Age=43200`; invalid → 401 login form containing a "wrong token" message. Loopback → 302 `/` (no auth needed).
     - `POST /logout`: `Set-Cookie: mailweb_session=; Max-Age=0` → 302 `/`.
     - Login form: minimal inline HTML (no external assets — the container has no egress), a single `input name="token" type="password"`, a submit button, `POST /login`, error line placeholder.
     - Expose `app.state.web_host` and `app.state.web_auth_enforced` (like autotask) for tests.
  6. `serve(port: int | None = None, host: str | None = None, *, work_dir: Path | None = None) -> int`:
     - Resolve host: arg > `MAIL_WEB_HOST` > `127.0.0.1`; port: arg > `int(os.environ[MAIL_WEB_PORT])` (invalid → treat as absent with a stderr line? No: invalid port string → one stderr line, return 2) > 8766; token: `MAIL_WEB_TOKEN` env (empty → None).
     - Non-loopback + no token → exactly one stderr line naming `MAIL_WEB_TOKEN`, return 2 (fail-closed).
     - Port not 1..65535 → one stderr line, return 2.
     - Build `WebConfig(Path(os.environ.get("MAIL_INDEX_DB","/mail/notmuch")), Path(os.environ.get("MAIL_MAIL_ROOT","/backup")), Path(os.environ.get("MAIL_RUN_DIR","/mail/run")), work_dir or Path("/tmp/mailweb"))`; `reader = NotmuchReader(index_path=cfg.index_path, mail_root=cfg.mail_root, work_dir=cfg.work_dir)`; lazy-import the two router modules and collect their `router` objects (import errors propagate — a missing module is a deploy bug, not a runtime path).
     - Bind probe (autotask pattern, AF_INET6 when `":" in host`): in use → one stderr line, return 2.
     - `uvicorn.run(create_app(cfg, reader, host=resolved, token=token, routers=routers), host=resolved, port=port, log_level="info")`; return 0.
  7. `if __name__ == "__main__": raise SystemExit(serve())` guard is NOT needed (package) — skip.
- **Notes:** ruff clean; docstrings per repo convention; the token is never printed.
- **Acceptance:**
  1. (covered by the test file below) — all of its criteria.

### Task 2: `tests/test_web_app.py` (create)
- **Do:** hermetic pytest (tmp_path static dirs with a dummy `index.html`; a dummy `APIRouter` with `GET /api/ping` returning `{"pong": true}` for router-injection tests; `WebConfig` pointing at tmp dirs; `NotmuchReader` over a tiny fixture maildir+index built like `tests/test_mail_reader.py`'s `_build_index` — module-scoped, `notmuch new` in setup only; local `/usr/bin/notmuch` is 0.38.3, the exact target version):
  1. Non-loopback, `token=None` → `GET /api/ping`, `GET /`, `GET /static/x` → 401 (except `GET /` returns the 200 login form — assert it contains `<form` and `/login`); `GET /login` → 200 form.
  2. `POST /login` wrong token → 401; correct token → 302 with `Set-Cookie` containing `mailweb_session=`, `HttpOnly`, `SameSite=Lax`; the cookie value ≠ the token (assert) and == `derive_session_token(token)`.
  3. Authenticated via cookie: `TestClient` cookies → `GET /api/ping` 200; authenticated via header: `Authorization: Bearer <token>` → 200; malformed header (`Token x`) → 401.
  4. Loopback (`host="127.0.0.1"`, `token=None`) → `GET /` 200 (dummy index.html), `GET /api/ping` 200, `GET /login` → 302.
  5. `serve()` fail-closed: subprocess `sys.executable -c "import os,sys; os.environ['MAIL_WEB_HOST']='0.0.0.0'; from mail_keeper.web import serve; sys.exit(serve())"` with `MAIL_WEB_TOKEN` unset → exit 2, stderr exactly one line containing `MAIL_WEB_TOKEN`.
  6. `serve()` bad port: `MAIL_WEB_PORT=70000` → exit 2 (and `=0` → exit 2).
  7. `serve()` with valid token + loopback env + free tmp port + `work_dir` under tmp: it starts, `urllib` GET `http://127.0.0.1:<port>/` returns 200, then SIGTERM → exits 0 (use `subprocess` + timeout guard so the test can never hang; kill after 15 s max = failure).
  8. Token hygiene: in tests 5–7 the full captured output (stdout+stderr) never contains the token value (grep).
- **Acceptance:**
  1. `uv run pytest tests/test_web_app.py -v` (or `python3 -m pytest` if uv is not set up for the repo) → all pass.
  2. `ruff check src/mail_keeper/web tests/test_web_app.py` clean.
  3. `git diff --stat` shows exactly `src/mail_keeper/web/__init__.py`, `tests/test_web_app.py` (plus the new empty-dir marker if git tracks the `web/` package only via files — it does; no `__init__.py` duplication).
  4. `python3 -c "import mail_keeper.web"` succeeds from the repo root (uv env) with no docker/other-task files present.

## Out of Scope
- The read/write API routers (Tasks 2–3 of the global plan), static assets (Tasks 4–5), the Dockerfile (Task 6).
- Any change to `mail_keeper/mail/*` (shared with the agent) — read-only reuse.

## Notes
- [Assumption] `uv run pytest` is the repo's test invocation (uv.lock present); fall back to `python3 -m pytest` with the repo's deps if uv fails — note which you used in the report.
- The `serve()` test (7) is the only one that binds a real socket; pick a port via `socket` bind(0) probe to avoid collisions.
- Result file: `planning/mail-web-console/dev_task_1_web_app_core.md` (task number 1).
