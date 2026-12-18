# Task Plan: mail-web-relay template (nginx)

**Purpose:** Task 10 of 16 in the mail-web-console work plan: the envsubst nginx template for `mail-web-relay` — the inbound-only proxy that publishes the console on `MAIL_WEB_PUBLISH`, byte-for-byte in shape with the proven `autotask-relay` template.

## Objective

Create `mail/relay-web/default.conf.template` in the dock repo (`/workspace/docker/opencode_dock`, new branch `feat/mail-web-console` from `v2`) plus a grep test. No auth here — the app enforces the token/cookie (the relay adds none, exactly like autotask).

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`. `git status` shows one pre-existing dirty item — the `autonomous_task_overview` submodule checkout (` M`); **leave it as-is (user decision) and never `git add -A`** — create the branch `git checkout -b feat/mail-web-console v2` (v2 == origin/v2 @ 46f0f3a), commit only your two files, `OC:` prefix, push with `-u`.
- **Template to mirror (read first, copy the structure + comments):** `autotask/relay/default.conf.template` (19 lines): a `server` block on the app port, `resolver 127.0.0.11 valid=10s` (Docker DNS so a container restart does not pin a stale IP), `set $<app>_upstream http://<app-svc>:${..._WEB_PORT};` (variable upstream → nginx re-resolves), `client_max_body_size 8m`, `location /` with `proxy_pass` to the variable, `proxy_http_version 1.1`, `Host`/`X-Forwarded-For` headers, `proxy_read_timeout 300s`.
- **Envsubst mechanics (from the compose comment + autotask service):** nginx-unprivileged's stock entrypoint renders `templates/*.template` with envsubst under `NGINX_ENVSUBST_FILTER` (the dock will set `^MAIL_` for this relay) — only `${MAIL_*}` variables are substituted; nginx's own `$host`, `$proxy_add_x_forwarded_for`, and your `$mailweb_upstream` set-variable survive because they do not match the filter. Keep the variable name consistent with the `set` directive.
- **Names (fixed — dock Task 11 mounts this path, Task 14 documents it):** file at `mail/relay-web/default.conf.template`; upstream host = compose service name `mail-web`; port variable = `MAIL_WEB_PORT`.

## Tasks

### Task 1: `mail/relay-web/default.conf.template` (create)
- **Do:** mirror `autotask/relay/default.conf.template` with: header comments (Inbound-only relay: LAN publish → `mail-web:${MAIL_WEB_PORT}` (default 8766) on the internal `mailweb_net`; auth is enforced by the app itself (bearer token / login cookie) — this relay adds none; DNS note re: restarts); `listen ${MAIL_WEB_PORT};`; `resolver 127.0.0.11 valid=10s;`; `set $mailweb_upstream http://mail-web:${MAIL_WEB_PORT};`; `client_max_body_size 8m;`; `location / { proxy_pass $mailweb_upstream; proxy_http_version 1.1; proxy_set_header Host $host; proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; proxy_read_timeout 300s; }`.
- **Notes:** the nginx-unprivileged image listens as uid 101 on 8080 BY DEFAULT — the `listen` here must match the container's expected port: the autotask relay uses `listen ${AUTOTASK_WEB_PORT}` (8765) and works because nginx-unprivileged honors a non-8080 listen (no `sysctl` needed since 8766 > 1024). Keep the identical pattern (do not "fix" it to 8080).

### Task 2: `tests/test_relay_template.sh` (create)
- **Do:** bash grep harness (PASS/FAIL, non-zero exit on failure): file exists; contains `listen ${MAIL_WEB_PORT};`; `resolver 127.0.0.11 valid=10s;`; `set $mailweb_upstream http://mail-web:${MAIL_WEB_PORT};`; `proxy_pass $mailweb_upstream;`; `proxy_set_header Host $host;`; `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`; `client_max_body_size 8m;`; `proxy_read_timeout 300s;`; a comment line stating the app enforces auth; does NOT contain `autotask` (no copy-paste leftovers); the `set` variable name equals the `proxy_pass` target (consistency check: extract both, compare).
- **Acceptance:**
  1. `bash tests/test_relay_template.sh` → all PASS, exit 0.
  2. Repo diff = exactly your two files (the autotask gitlink stays ` M`, untouched).

## Out of Scope
- The compose service (Task 11), any TLS (cleartext HTTP on the internal LAN, same as autotask — documented risk), rate limiting.

## Notes
- Result file: `planning/mail-web-console/dev_task_10_relay_template.md` (task number 10).
