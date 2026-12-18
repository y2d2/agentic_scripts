# dev Output — Task: compose services (mail-web + mail-web-relay)

**Task:** #11    **Session:** ses_d7cc5a633ffeXtmXJv5z4TMGNa    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, install-policy, python-dev-loop, coding-standards, git-workflow

## Summary

Task 11 of the mail-web-console plan: added the two mail-profile services to `/workspace/docker/opencode_dock/docker-compose.yml` (branch `feat/mail-web-console`) plus the `mailweb_net` (internal) / `mail_pub` (plain) networks, as a 1:1 transplant of the autotask `app + relay` pair with the dock's hardening set — and a yaml-level pytest that proves the shape without docker (no docker CLI on this machine; the real interpolation check `docker compose --profile mail config` is operator-side, O1).

What was done:

1. **`mail-web` service** (placed after `mail-index`, before `gateway-mail`, `profiles: [mail]`): build from `./mail-keeper` via `docker/Dockerfile.web` with `MAIL_WEB_UID`/`MAIL_GID`/`NOTMUCH_VERSION` args; `image: oc-mail-web:latest`; `user: "${MAIL_WEB_UID:-1005}:${MAIL_GID:-1004}"`; internal-only `networks: [mailweb_net]`; the three **rw** `${MAIL_DATA_DIR:-/nonexistent/oc-mail-data}` mounts (`backup`, `notmuch`, `run:/mail/run`); env `MAIL_WEB_HOST`/`MAIL_WEB_PORT`/`MAIL_WEB_TOKEN` (empty default + interpolation comment)/`MAIL_INDEX_DB: /notmuch`/`MAIL_MAIL_ROOT: /backup`/`MAIL_RUN_DIR: /mail/run`/`HOME: /tmp` — **no proxy vars, no TZ**; full hardening set (`read_only`, `tmpfs: [/tmp]`, `cap_drop: [ALL]`, `no-new-privileges`, `init: true`, `unless-stopped`, json-file 10m/3); CMD-form python3-urllib healthcheck against the token-authenticated `/api/status`.
2. **`mail-web-relay` service** (after `mail-keeper`, `profiles: [mail]`): exact mirror of `autotask-relay` — `nginxinc/nginx-unprivileged:alpine`, `networks: {mail_pub: {gw_priority: 1}, mailweb_net: {}}`, `ports: ["${MAIL_WEB_PUBLISH:-127.0.0.1:8766}:${MAIL_WEB_PORT:-8766}"]`, `NGINX_ENVSUBST_FILTER: ^MAIL_` (the Task-10 template only uses `${MAIL_WEB_PORT}`, confirmed), template mounted `:ro` from `./mail/relay-web/default.conf.template` (exists, Task 10), the conf.d tmpfs with the adapted GOTCHA comment, full hardening set, `depends_on: [mail-web]` (simple form).
3. **Networks:** `mailweb_net: {internal: true}` + `mail_pub: {}` with an autotask-net-style comment.
4. **Mail-profile comment block:** extended with the `mail-web` / `mail-web-relay` line.
5. **`tests/test_compose_mail_web.py`:** 7 pytest tests covering the full plan contract (shape, healthcheck, networks, no-regression spot checks incl. the `:?` count vs `git show HEAD:docker-compose.yml`, token-comment convention).

Nothing else touched — `mail-sync`'s `run:/mail/run:ro` and the autotask pair are byte-identical to the base (verified by the no-regression test and the diff).

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/docker/opencode_dock/docker-compose.yml` | modify | Add `mail-web` + `mail-web-relay` services, `mailweb_net`/`mail_pub` networks, and the profile-comment line (83 inserted lines, 4 localized additions) |
| `/workspace/docker/opencode_dock/tests/test_compose_mail_web.py` | create | Pytest shape test proving the services/networks without docker (7 tests, all pass) |

## Build / Tests

- `python3 -m pytest tests/test_compose_mail_web.py -v`: **PASS** — 7/7 passed (test_whole_file_parses, test_mail_web_service_shape, test_mail_web_healthcheck, test_mail_web_relay_shape, test_mail_web_networks, test_no_regression_existing_services, test_token_comment_convention)
- `python3 -c "import yaml,sys; yaml.safe_load(open('docker-compose.yml'))"`: **PASS** — independent of the test
- Healthcheck one-liner live-verified against a local HTTP server (positive + negative): 200 → exit 0, 401 → exit 1, connection-refused → exit 1: **PASS**
- `:?` interpolation-form count unchanged vs committed base (2 → 2, both in pre-existing comments): **PASS**
- `git diff` scope = exactly `docker-compose.yml` + `tests/test_compose_mail_web.py`; `autonomous_task_overview` gitlink left unstaged (` M`): **PASS**
- Commit: `51f40be` "OC: mail-web-console: mail-web + mail-web-relay compose services + yaml shape test" pushed to `origin/feat/mail-web-console` (`c2bad36..51f40be`); post-commit `git status` shows only the pre-existing ` M autonomous_task_overview`

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `pytest tests/test_compose_mail_web.py -v` all pass. | PASS | 7/7 passed in 0.52s (pytest 9.1.1, pyyaml 6.0.3 — both pre-installed, no install needed) |
| 2. | `python3 -c "import yaml,sys; yaml.safe_load(open('docker-compose.yml'))"` succeeds (independent of the test). | PASS | Ran standalone after the test |
| 3. | Repo diff = exactly `docker-compose.yml` + your test file (the autotask gitlink stays ` M`). | PASS | Verified pre-commit (`git diff --stat`) and post-commit (`git status --short` = only ` M autonomous_task_overview`); committed via explicit `git add` of the two paths, never `git add -A` |
| 4. | Operator note for the report: on the dock host, `docker compose --profile mail config` must render (this is the real interpolation check; O1). | N/A (operator-side) | No docker CLI on this machine (verified `which docker` → none). Carried to Next Steps for O1. |

## Blockers

None. Two plan details worth noting (both handled, no bar lowered):

- The plan's test spec says `healthcheck.test[1]` contains `/api/status` — that index is correct for the autotask CMD-SHELL 2-element form, but the plan itself mandates CMD form (4-element), where the one-liner is `test[3]`. The test asserts against the element containing `/api/status` (exactly one), which is the same contract.
- The autotask token comment contains a literal `:?` (`no :? here`); copying it verbatim would have bumped the `:?` count and failed criterion 3's companion check. The new comment says "no required variables" instead and still contains "interpolation" (the raw-text convention the test checks).
- `mail-keeper/docker/Dockerfile.web` does not exist yet (another task's deliverable); the compose `build.dockerfile` reference is per plan and will resolve once that task lands.

## Next Steps

1. **O1 (dock host):** run `docker compose --profile mail config` as the real interpolation check (acceptance #4) — no required-variable forms were added, but this is the authoritative render test.
2. **Orchestrator:** Task 12 (dock CLI) may now reference `mail-web` / `mail-web-relay` / `MAIL_WEB_PORT` / `MAIL_WEB_PUBLISH`; the first `docker compose build --profile mail` needs the `Dockerfile.web` task to have landed.
3. `mail-egress` is unchanged; no network re-wiring was required for the console (new nets only).
