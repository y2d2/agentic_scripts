# dev Output — Task: Image oc-mail-web (docker/Dockerfile.web)

**Task:** #6    **Session:** ses_d7b82bf59ffet46dA2ri6MDuni    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, install-policy, python-dev-loop, coding-standards, git-workflow

## Summary

Created `docker/Dockerfile.web` (the `oc-mail-web` image) and a static
`tests/test_dockerfile_web.py` in the mail-keeper repo on `feat/web-console`
(started from a clean tree at tip `b5b9941`). The Dockerfile mirrors
`docker/Dockerfile.index` (same ubuntu:24.04 base, byte-for-byte-shaped
notmuch build gate, uid/gid pre-existence guard) and is secret-free: the
auth token is runtime compose env only, never an ARG/ENV/file. This dev
machine has **no docker CLI**, so all tests are static (Dockerfile-text
assertions) plus one local import-surface check that builds a throwaway
venv — no docker is invoked anywhere.

**Load-bearing finding (reported as the plan requires):** the import-surface
check proved the image needs **four** pip packages, not three. A venv with
only `fastapi uvicorn python-multipart` passes the plan's literal
`import mail_keeper.web`, but the real startup chain — `serve()`
lazily-imports `api_read`/`api_write`, which pull in
`mail_search` → `from dotenv import load_dotenv` — **crashes with
`ModuleNotFoundError: No module named 'dotenv'`**. Per plan line 15 ("if any
import in the chain … needs the repo's other deps … add … to the venv pip
line and note it"), the pip line is therefore
`fastapi uvicorn python-multipart python-dotenv` (latest stable, unpinned,
`--no-cache-dir`; **no httpx**, test-only). Only `python-dotenv` was
required — `pyyaml`/`psutil` are not in the import chain, so they were not
added. The test asserts the three required names are present **and** that
`python-dotenv` is in the pip line, with no pins and no `httpx`.

## Files
| File | Action | Why |
|---|---|---|
| `docker/Dockerfile.web` | create | The `oc-mail-web` image: ubuntu:24.04, notmuch 0.38.3 + build-time version gate, `/opt/venv` with unpinned `fastapi uvicorn python-multipart python-dotenv`, uid/gid guard + non-root `mailweb` user, single `COPY src/mail_keeper`, `ENV PYTHONPATH=/app/src HOME=/tmp`, `ENTRYPOINT` running `serve()`. Secret-free (token is runtime env only). |
| `tests/test_dockerfile_web.py` | create | Static pytest over the Dockerfile text (checks 1–9 + the no-docker self-check) plus check 10, a local venv import-surface check with a documented network-skip path. No docker is invoked. |

## Build / Tests
- `uv run pytest tests/test_dockerfile_web.py -v`: **PASS** — 11 passed (the project runner is `uv run pytest` against the repo venv, py3.14).
- `uv run ruff check tests/test_dockerfile_web.py`: **PASS** (after an import-order fix).
- `uv run ruff format --check tests/test_dockerfile_web.py`: **PASS** (after one auto-format pass).
- `uv run pytest tests/ -q` (full regression): **PASS** — 284 passed, 1 warning (57 s); no pre-existing test broken.
- `docker` invoked: **never** — no docker CLI on this dev machine; the test file never shells out to docker (enforced by the self-check test `test_this_file_never_invokes_docker`).
- Import-surface (pre-implementation, manual, `/tmp` venv): with only `fastapi uvicorn python-multipart` → `import mail_keeper.web` PASS but the startup chain (serve + routers) FAIL (`No module named 'dotenv'`); after adding `python-dotenv` → both PASS. This drove the 4-package pip line.

## Acceptance Verification
| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `pytest tests/test_dockerfile_web.py -v` all pass (or the documented network skip). | PASS | 11/11 passed. Check 10 (import-surface) actually **ran** (pip had network) — it did not take the documented network-skip path. |
| 2. | `docker` is NOT invoked anywhere in the test (assertion: the test file contains no `docker` shell call — self-check comment). | PASS | Module docstring documents it; `test_this_file_never_invokes_docker` asserts the file's own source contains no `docker build/run/pull/...` shell call. |
| 3. | `ruff check` clean on the test. | PASS | `uv run ruff check` → "All checks passed!"; `ruff format --check` also clean. |
| 4. | Diff shows exactly your two files. | PASS | `git status --short` showed only `?? docker/Dockerfile.web` and `?? tests/test_dockerfile_web.py`; commit `2 files changed, 293 insertions(+)`. |

### Test-spec checks (Task 2, checks 1–10)
| # | Check (abridged from plan) | Result | Notes |
|---|---|---|---|
| 1 | `FROM ubuntu:24.04` present (exact line) | PASS | `test_base_image_is_ubuntu_24_04` |
| 2 | Gate: `notmuch --version`, `notmuch ${NOTMUCH_VERSION}`, `exit 1`, `ARG NOTMUCH_VERSION=0.38.3` | PASS | `test_notmuch_build_gate_present`; gate is byte-for-byte same shape as `Dockerfile.index` |
| 3 | Install line has `notmuch` + `python3` + `python3-venv` with `--no-install-recommends` | PASS | `test_apt_line_installs_notmuch_and_venv` |
| 4 | venv `python3 -m venv /opt/venv` + `pip install --no-cache-dir …`; three names present, no `==` pins, `httpx` NOT in pip line | PASS | `test_venv_and_unpinned_pip_line`; also asserts `python-dotenv` present (see load-bearing finding) |
| 5 | uid/gid guard (`getent group`/`getent passwd`), `groupadd -g`+`useradd -u` with `MAIL_WEB_UID`/`MAIL_GID`, user `mailweb`, `USER mailweb` | PASS | `test_identity_guard_and_mailweb_user` |
| 6 | `COPY src/mail_keeper /app/src/mail_keeper` present; `ENV PYTHONPATH=/app/src` | PASS | `test_copies_only_the_package_tree` (asserts exactly one COPY) |
| 7 | ENTRYPOINT references `mail_keeper.web import serve` | PASS | `test_entrypoint_runs_serve` |
| 8 | Secret-free: no `MAIL_WEB_TOKEN` ENV/ARG, no `RUN echo` token; `TOKEN`/`SECRET` only in comments | PASS | `test_image_is_secret_free` |
| 9 | No `apt-get` pin (no `=version` on the notmuch package) | PASS | `test_apt_line_has_no_version_pins` |
| 10 | Import-surface check (local venv): `PYTHONPATH=<repo>/src python -c "import mail_keeper.web"` succeeds; extra repo deps asserted in the pip line | PASS | `test_import_surface_is_sufficient` — **ran, not skipped** (pip had network). Asserts the literal `import mail_keeper.web` **and** the startup chain (serve + routers) succeed with exactly the Dockerfile's pip set; `python-dotenv` is the extra dep it required and the test asserts it in the pip line. |

## Blockers
None. (Check 10 did not hit the documented no-network skip path — pip had
network on this machine, so the import-surface check fully executed and
passed. The only deviation from the dispatch brief's literal 3-package pip
line is the addition of `python-dotenv`, which the plan's line-15 escape
hatch explicitly authorizes and the empirical check proves necessary — see
Summary.)

## Next Steps
- **Operator step O1 (real image build, on the dock host — NOT done here;
  this dev machine has no docker CLI):** per the plan's operator-acceptance
  note — `./dock build` produces `oc-mail-web` with the notmuch gate
  passing; `docker run --rm --network none -e MAIL_WEB_HOST=127.0.0.1
  oc-mail-web` serves `GET /` (login form) on 8766; with
  `MAIL_WEB_HOST=0.0.0.0` and no token → exit 2. Record the outcome in the
  final report.
- Compose wiring for `oc-mail-web` (dock Task 11) will consume this image by
  numeric `user: MAIL_WEB_UID:MAIL_GID` and must set `MAIL_WEB_TOKEN`
  (runtime env), `HOME=/tmp` (tmpfs), and the `MAIL_INDEX_DB` /
  `MAIL_MAIL_ROOT` / `MAIL_RUN_DIR` data paths; the healthcheck is a
  compose-side python one-liner (also Task 11).
- No `.dockerignore` was created (out of scope per plan). If context size
  becomes a concern, note the repo root is the build context and the single
  explicit `COPY src/mail_keeper` is the only copy.
