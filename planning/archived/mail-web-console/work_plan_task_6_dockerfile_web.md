# Task Plan: Image oc-mail-web (docker/Dockerfile.web)

**Purpose:** Task 6 of 16 in the mail-web-console work plan: the `oc-mail-web` image — ubuntu:24.04, notmuch 0.38.3 with the build-time version gate, a venv with FastAPI/uvicorn, the `mail_keeper` package baked in, a non-root `mailweb` user in the mail group, no secrets.

## Objective

Create `docker/Dockerfile.web` in the mail-keeper repo (branch `feat/web-console`; Tasks 1–5 committed) plus a static test. This dev machine has **no docker CLI** — build/verification on the real dock host is operator step O1; your tests are static and must be airtight about the gate and the secret-free property.

## Context

- **Repo/branch:** `/workspace/Python/mail-keeper`, branch `feat/web-console` (verify clean tree; commit only your two files; `OC:` prefix; push after).
- **Template to mirror (read first):** `docker/Dockerfile.index` (same repo) — `FROM ubuntu:24.04`, `ARG NOTMUCH_VERSION=0.38.3`, `apt-get install -y --no-install-recommends notmuch util-linux`, the **build gate** (`RUN v="$(notmuch --version)" && [ "$v" = "notmuch ${NOTMUCH_VERSION}" ] || { echo "notmuch version mismatch: …" >&2; exit 1; }`), the uid/gid **pre-existence guard** (`getent group/uid` → build error instead of reusing a taken id), `groupadd`/`useradd` (name `mailsync` there — ubuntu already ships uid/gid 8 `mail`), `COPY` of the loop script, `USER`, `ENV HOME=/tmp`, `ENTRYPOINT`.
- **Why the same notmuch pin (load-bearing):** the Xapian DB format depends on the notmuch/Xapian version — the reader/image must match the indexer (0.38.3) or reads fail; the gate is not optional.
- **Python install (install-policy: latest stable, no hand-written pins):** noble's system python is PEP-668 managed → use a venv: `apt-get install -y --no-install-recommends python3 python3-venv`, `python3 -m venv /opt/venv`, `/opt/venv/bin/pip install --no-cache-dir fastapi uvicorn python-multipart` (latest stable at build time; record nothing — the dock's `./dock build` already re-runs with CACHEBUST). **`python-multipart` is a hard runtime requirement** (verified by Task 1): Starlette lazily imports it when `POST /login` parses the form body — without it the login 500s; it is NOT a top-level import of `mail_keeper.web`, so an import check cannot detect it. `uvicorn` is used directly by `serve()` (`uvicorn.run`). (`httpx` is test-only — do NOT install it in the image.)
- **Package surface (verify before committing):** `web` imports `mail_keeper.mail.reader` and `mail_keeper.mail.mail_search` (both stdlib-only) — verify with `python3 -c "import mail_keeper.web"` in a clean venv with ONLY fastapi+uvicorn (plus nothing else): if any import in the chain (e.g. `mail_keeper/__init__.py` pulling pyyaml/psutil/dotenv) needs the repo's other deps, add `pyyaml psutil python-dotenv` to the venv pip line and note it in the report. The image must start with **no** other package.
- **Identity:** build args `MAIL_WEB_UID` (default 1005) + `MAIL_GID` (default 1004 — the mail group, so the user group-reads the Maildir/index and group-writes `run/`/`backup/`/`notmuch/xapian` after the 2770/g+w changes); guard like the index Dockerfile; user name `mailweb` (distinct from `mailsync`). Compose runs it by numeric `user: MAIL_WEB_UID:MAIL_GID` (the dock convention).
- **Secrets:** the token arrives at RUNTIME via compose env (`MAIL_WEB_TOKEN`); it must never appear in the image (no ARG, no ENV, no file). The header comment must state this + the no-egress posture (the service sits on the internal `mailweb_net` only).
- **Entrypoint:** `serve()` reads `MAIL_WEB_HOST`/`MAIL_WEB_PORT`/`MAIL_WEB_TOKEN` + `MAIL_INDEX_DB`/`MAIL_MAIL_ROOT`/`MAIL_RUN_DIR` from env (Task 1 contract) → `ENTRYPOINT ["sh", "-c", "exec /opt/venv/bin/python -c 'import sys; from mail_keeper.web import serve; sys.exit(serve())'"]`. Compose sets `HOME=/tmp` (tmpfs) and the data paths; the image sets `ENV HOME=/tmp` as fallback and `ENV PYTHONPATH=/app/src`.
- **COPY surface:** the whole package tree `COPY src/mail_keeper /app/src/mail_keeper` (includes `web/static/` — the SPA); nothing else from the repo (no `tests/`, no `mbsync/`, no `docker/` beyond this file). Add a `.dockerignore`? The repo may not have one — the dock build context is the repo root; keep the COPY explicit (done) and note any context-size concern in the report (do not create a .dockerignore — out of scope).

## Tasks

### Task 1: `docker/Dockerfile.web` (create)
- **Do:** the full Dockerfile per the context: header comment block (ROLE IN THE DOCK / SECURITY MODEL / ENV, same shape as Dockerfile.index + Dockerfile.sync headers — read both), base, apt (notmuch util-linux python3 python3-venv), the notmuch gate (byte-for-byte same shape as Dockerfile.index), venv + pip (fastapi uvicorn python-multipart [+ repo deps if the import check demands them]), the uid/gid guard + `groupadd -g ${MAIL_GID} mailweb` + `useradd -u ${MAIL_WEB_UID} -g ${MAIL_GID} -M -d /tmp -s /usr/sbin/nologin mailweb`, `COPY src/mail_keeper /app/src/mail_keeper`, `ENV PYTHONPATH=/app/src HOME=/tmp`, `USER mailweb`, the ENTRYPOINT.
- **Notes:** `ARG NOTMUCH_VERSION=0.38.3`, `ARG MAIL_WEB_UID=1005`, `ARG MAIL_GID=1004` (compose passes the same values; the guard fails the build on collision, mirroring the index).

### Task 2: `tests/test_dockerfile_web.py` (create)
- **Do:** static pytest over the Dockerfile text:
  1. `FROM ubuntu:24.04` present (exact line).
  2. The gate block: contains `notmuch --version`, `notmuch ${NOTMUCH_VERSION}`, `exit 1`, and `ARG NOTMUCH_VERSION=0.38.3`.
  3. Install line has `notmuch` + `python3` + `python3-venv` with `--no-install-recommends`.
  4. venv: `python3 -m venv /opt/venv` and `pip install --no-cache-dir fastapi uvicorn python-multipart` (assert the three package names are present and NO `fastapi==` / `uvicorn==` / `python-multipart==` pins — install-policy; assert `httpx` is NOT in the pip line — test-only dep).
  5. uid/gid guard: `getent group` and `getent passwd` guard lines present; `groupadd -g` + `useradd -u` with `MAIL_WEB_UID`/`MAIL_GID`; user name `mailweb`; `USER mailweb`.
  6. `COPY src/mail_keeper /app/src/mail_keeper` present; `ENV PYTHONPATH=/app/src`.
  7. ENTRYPOINT references `mail_keeper.web import serve`.
  8. **Secret-free:** the file contains no `MAIL_WEB_TOKEN=` / `MAIL_WEB_TOKEN ` ENV or ARG and no `RUN echo` of any token-ish variable (grep `TOKEN` → only allowed inside comments explaining the runtime env).
  9. No `apt-get` pin (no `=version` on the notmuch package — the gate is the pin).
  10. Import-surface check (local, no docker): create a venv under tmp, `pip install fastapi uvicorn python-multipart` (+ the repo deps the check added, if any), `PYTHONPATH=<repo>/src python -c "import mail_keeper.web"` succeeds; if the repo needs the extra deps, assert they are in the Dockerfile pip line. (Skip with a clear reason if pip has no network on this machine — report it.)
- **Acceptance:**
  1. `pytest tests/test_dockerfile_web.py -v` all pass (or the documented network skip).
  2. `docker` is NOT invoked anywhere in the test (assertion: the test file contains no `docker` shell call — self-check comment).
  3. `ruff check` clean on the test.
  4. Diff shows exactly your two files.

## Out of Scope
- Building/running the image (operator O1), compose wiring (dock Task 11), a healthcheck script (it is a compose-side python one-liner, dock Task 11), multi-stage builds (single stage is fine: the build args carry the identity; the image is local-only, never pushed).

## Notes
- Operator acceptance (record in your report's "Next Steps" for the final report): `./dock build` produces `oc-mail-web` with the gate passing; `docker run --rm --network none -e MAIL_WEB_HOST=127.0.0.1 oc-mail-web` serves `GET /` (login form) on 8766; with `MAIL_WEB_HOST=0.0.0.0` and no token → exit 2.
- Result file: `planning/mail-web-console/dev_task_6_dockerfile_web.md` (task number 6).
