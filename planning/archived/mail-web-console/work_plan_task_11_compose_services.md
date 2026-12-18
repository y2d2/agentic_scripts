# Task Plan: Compose services (mail-web + mail-web-relay)

**Purpose:** Task 11 of 16 in the mail-web-console work plan: the two new services in the dock's mail profile — `mail-web` (the console, internal network only, no egress, no secrets) and `mail-web-relay` (inbound-only nginx on a publish net) — a 1:1 transplant of the autotask `app + relay` pair, plus the `mailweb_net`/`mail_pub` networks.

## Objective

Modify `/workspace/docker/opencode_dock/docker-compose.yml` (branch `feat/mail-web-console`; Task 10 committed) to add the two services and two networks with the dock's hardening set, and add a yaml-level test proving the shape without docker (no docker CLI on this machine — `docker compose config` runs on the dock host, operator O1).

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`, branch `feat/mail-web-console` (the ` M` autotask gitlink stays as-is; commit only `docker-compose.yml` + your test; `OC:` prefix; push after).
- **READ FIRST — the file you are editing:** `docker-compose.yml` (550 lines). The exact blocks to mirror:
  - `autotask` (lines ~218–278): the app service shape — build args, numeric `user`, `read_only: true`, `tmpfs: [/tmp...]`, `cap_drop: [ALL]`, `security_opt: ["no-new-privileges:true"]`, `init: true`, `restart: unless-stopped`, `logging: json-file {max-size 10m, max-file 3}`, the **token env with empty default + the "interpolation runs even for inactive profiles" comment**, the token-authenticated healthcheck.
  - `autotask-relay` (lines ~282–307): the relay shape — `nginxinc/nginx-unprivileged:alpine`, `networks: <pub> {gw_priority: 1}, <internal>: {}`, `ports: ["${..._PUBLISH:-127.0.0.1:PORT}:${..._WEB_PORT:-PORT}"]`, `environment: <APP_WEB_PORT> + NGINX_ENVSUBST_FILTER`, the template volume `:ro`, `read_only`, `tmpfs: [/tmp, /etc/nginx/conf.d:mode=0755,uid=101,gid=101]` (the conf.d tmpfs is the documented GOTCHA — if it is not writable nginx silently serves its stock default on 8080), `cap_drop`, `no-new-privileges`, `restart`, `depends_on: [app]` (simple form — the relay only needs DNS; the app's health is slow-by-design).
  - mail profile (lines ~309–509): `mail-sync` (note `run:/mail/run:ro` — **stays ro**, do not change), `mail-index` (`network_mode: none`), and the profile comment block — extend the comment to mention `mail-web` + `mail-web-relay`.
  - networks (lines ~511–532): `autotask_net` (internal) / `autotask_pub` (plain) + the mail nets; add `mailweb_net` (internal) + `mail_pub` (plain) with a comment in the autotask-net style.
- **Design decisions (fixed — from the global plan; do not re-litigate):**
  - `mail-web` sits on a NEW internal net `mailweb_net` (not `mailsync_net`/`mailkeeper_net` — no container-to-container comms needed; the trigger is a file). No egress network, no proxy env, no secrets, no gateway: the web container holds no credentials at all.
  - Identity: `user: "${MAIL_WEB_UID:-1005}:${MAIL_GID:-1004}"` — a dedicated uid (audit) in the mail group (group-read of the Maildir/index, group-write of `run/`/`backup/`/`notmuch/xapian` after the 2770/g+w changes — Tasks 7/8/12).
  - Mounts: `backup:/backup` (rw — action renames/deletes), `notmuch:/notmuch` (rw — xapian writes), `run:/mail/run` (rw — trigger file + lock probe). All three under `${MAIL_DATA_DIR:-/nonexistent/oc-mail-data}` exactly like the other mail services (no `:ro` suffixes — that is the point; the uid, not the mount mode, is the trust control, per the plan's actions-mounts decision).
  - Healthcheck: the mail images have **no curl** (verify 14k says so) → a `python3 -c` urllib one-liner (system python3 is in the image; the venv python is for the app) hitting the token-authenticated `/api/status`.
  - Port: `MAIL_WEB_PORT` default **8766** (8765 is autotask's), publish `MAIL_WEB_PUBLISH` default `127.0.0.1:8766`.
- **No `${VAR:?}` anywhere** (established convention: interpolation runs for inactive profiles; the dock preflight enforces — see the existing comments).

## Tasks

### Task 1: `docker-compose.yml` (modify)
- **Do:**
  1. Extend the mail-profile comment block (line ~309–318): add one line — `mail-web` (web console: token auth, no egress, group-scoped writes for actions) + `mail-web-relay` (inbound-only publish on `mail_pub`, as `autotask-relay`).
  2. `mail-web` service (place it after `mail-index`, before `gateway-mail`, `profiles: [mail]`):
     - `build: {context: ./mail-keeper, dockerfile: docker/Dockerfile.web, args: {MAIL_WEB_UID: "${MAIL_WEB_UID:-1005}", MAIL_GID: "${MAIL_GID:-1004}", NOTMUCH_VERSION: "0.38.3"}}`
     - `image: oc-mail-web:latest`
     - `user: "${MAIL_WEB_UID:-1005}:${MAIL_GID:-1004}"`
     - `networks: [mailweb_net]`
     - `volumes:` the three `${MAIL_DATA_DIR:-/nonexistent/oc-mail-data}/...` mounts listed in the context (rw).
     - `environment:` `MAIL_WEB_HOST: "0.0.0.0"`, `MAIL_WEB_PORT: "${MAIL_WEB_PORT:-8766}"`, `MAIL_WEB_TOKEN: "${MAIL_WEB_TOKEN:-}"` (empty default + the autotask-style comment about inactive-profile interpolation; the dock preflight enforces), `MAIL_INDEX_DB: /notmuch`, `MAIL_MAIL_ROOT: /backup`, `MAIL_RUN_DIR: /mail/run`, `HOME: /tmp` — and NO proxy variables, NO TZ.
     - Hardening: `read_only: true`, `tmpfs: [/tmp]`, `cap_drop: [ALL]`, `security_opt: ["no-new-privileges:true"]`, `init: true`, `restart: unless-stopped`, `logging: json-file {max-size: "10m", max-file: "3"}`.
     - `healthcheck:` `test: ["CMD", "python3", "-c", "<one-liner>"]` — the one-liner: read `MAIL_WEB_PORT`/`MAIL_WEB_TOKEN` from `os.environ`, `urllib.request.Request('http://127.0.0.1:%s/api/status' % port, headers={'Authorization': 'Bearer ' + token})`, `urlopen(timeout=5)`, exit 0 iff status 200 (else 1); keep it on ONE line (yaml flow list, double-quoted, `$$`-escapes NOT needed — CMD form has no shell; the autotask healthcheck uses `$$` because it is CMD-SHELL — do not copy that mistake). `interval: 30s`, `timeout: 5s`, `retries: 3`, `start_period: 30s`.
  3. `mail-web-relay` service (after `mail-keeper`, `profiles: [mail]`): mirror `autotask-relay` exactly, with `image: nginxinc/nginx-unprivileged:alpine`; `networks: {mail_pub: {gw_priority: 1}, mailweb_net: {}}`; `ports: ["${MAIL_WEB_PUBLISH:-127.0.0.1:8766}:${MAIL_WEB_PORT:-8766}"]`; `environment: {MAIL_WEB_PORT: ${MAIL_WEB_PORT:-8766}, NGINX_ENVSUBST_FILTER: ^MAIL_}`; `volumes: [./mail/relay-web/default.conf.template:/etc/nginx/templates/default.conf.template:ro]`; `read_only: true`; `tmpfs: [/tmp, /etc/nginx/conf.d:mode=0755,uid=101,gid=101]` (with the autotask GOTCHA comment, adapted); `cap_drop: [ALL]`; `security_opt: ["no-new-privileges:true"]`; `restart: unless-stopped`; `depends_on: [mail-web]`.
  4. `networks:` — `mailweb_net: {internal: true}` and `mail_pub: {}` with a one-line comment (the mail-console twin of `autotask_net`/`autotask_pub`).
  5. Do NOT touch any other service/block (especially `mail-sync`'s `run:/mail/run:ro` and the autotask pair).
- **Notes:** yaml style matches the file (2-space indent, flow maps for tmpfs/logging where the file uses them, block lists for volumes/networks per the existing blocks).

### Task 2: `tests/test_compose_mail_web.py` (create)
- **Do:** pytest (stdlib `yaml`? — the dock repo has `.pytest_cache` so pytest runs here; check whether `yaml` is importable on this machine's python3; if not, `pip install --user pyyaml` in the test env OR parse with a vendored minimal check — prefer `pyyaml`; note the choice in the report). Load the raw text + `yaml.safe_load`:
  1. Whole file parses.
  2. `services.mail-web`: `profiles == [mail]`; `build.context == "./mail-keeper"`, `build.dockerfile == "docker/Dockerfile.web"`, `build.args.MAIL_WEB_UID == "${MAIL_WEB_UID:-1005}"` and `MAIL_GID == "${MAIL_GID:-1004}"`; `user == "${MAIL_WEB_UID:-1005}:${MAIL_GID:-1004}"`; `networks == [mailweb_net]`; `volumes` — exactly 3 entries, matching `${MAIL_DATA_DIR:-/nonexistent/oc-mail-data}/backup:/backup`, `.../notmuch:/notmuch`, `.../run:/mail/run` (assert NONE ends with `:ro`); `environment.MAIL_WEB_HOST == "0.0.0.0"`, `MAIL_WEB_TOKEN == "${MAIL_WEB_TOKEN:-}"`, `MAIL_WEB_PORT == "${MAIL_WEB_PORT:-8766}"`, `MAIL_INDEX_DB == "/notmuch"`, `MAIL_MAIL_ROOT == "/backup"`, `MAIL_RUN_DIR == "/mail/run"`; NO key containing `PROXY` in `environment`; hardening keys exactly as the context (read_only True, cap_drop `[ALL]`, security_opt list, `init` True, restart `unless-stopped`, logging json-file 10m/3); `tmpfs` contains `/tmp`; `healthcheck.test[1]` contains `/api/status` and `Bearer` and does NOT contain `$$` (the CMD-form pitfall) and `start_period == "30s"`.
  3. `services.mail-web-relay`: image `nginxinc/nginx-unprivileged:alpine`; `profiles == [mail]`; `ports == ["${MAIL_WEB_PUBLISH:-127.0.0.1:8766}:${MAIL_WEB_PORT:-8766}"]`; `networks` == `{mail_pub: {gw_priority: 1}, mailweb_net: {}}`; `environment.NGINX_ENVSUBST_FILTER == "^MAIL_"`; volumes contain the template path `:ro`; `depends_on == [mail-web]` (or the dict form — accept both, assert the key set); hardening set incl. the conf.d tmpfs entry with `mode=0755,uid=101,gid=101`.
  4. `networks`: `mailweb_net.internal is True`; `mail_pub` has no `internal` key.
  5. **No-regression spot checks:** `services.mail-sync.volumes` still contains `${MAIL_DATA_DIR:-/nonexistent/oc-mail-data}/run:/mail/run:ro` (the ro mount is load-bearing for the in-memory marker design); `services.mail-index.network_mode == "none"`; `services.autotask-relay.ports` unchanged (`${AUTOTASK_PUBLISH:-127.0.0.1:8765}...`); the raw text contains no `${MAIL_WEB_PUBLISH:?` and no `:?"` added by this task (grep `:?` count unchanged vs the committed base — compare against `git show HEAD:docker-compose.yml`).
  6. Raw-text convention: the new blocks carry the token empty-default comment (grep `interpolation` within the mail-web environment region) — or, if you phrased it differently, assert the comment exists near `MAIL_WEB_TOKEN`.
- **Acceptance:**
  1. `pytest tests/test_compose_mail_web.py -v` all pass.
  2. `python3 -c "import yaml,sys; yaml.safe_load(open('docker-compose.yml'))"` succeeds (independent of the test).
  3. Repo diff = exactly `docker-compose.yml` + your test file (the autotask gitlink stays ` M`).
  4. Operator note for the report: on the dock host, `docker compose --profile mail config` must render (this is the real interpolation check; O1).

## Out of Scope
- The relay template (Task 10 — already done), dock CLI (Task 12), the pin (Task 16), any change to existing mail/autotask services, TLS, `depends_on: condition: service_healthy` on the relay (deliberately simple, mirroring autotask).

## Notes
- If `pyyaml` is not importable and `pip --user` has no network, fall back to a grep-based test and say so in the report — the assertions above are the contract either way.
- Result file: `planning/mail-web-console/dev_task_11_compose_services.md` (task number 11).
