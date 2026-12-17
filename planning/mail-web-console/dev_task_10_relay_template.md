# dev Output — Task: mail-web-relay template (nginx)

**Task:** #10    **Session:** ses_d7ce1a93fffeQ5uvUrVMIter17    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, coding-standards, git-workflow

## Summary

Created the `mail-web` inbound relay's envsubst nginx template in `/workspace/docker/opencode_dock`, byte-for-byte in shape with the proven `autotask/relay/default.conf.template` (same 19-line structure, same directives, fixed names per plan: upstream host `mail-web`, port variable `MAIL_WEB_PORT`), plus a 12-check bash grep harness at `tests/test_relay_template.sh`. Branch `feat/mail-web-console` was created from local `v2`, the two files committed (message: `OC: mail-web-console: mail-web relay nginx template + grep harness`) and pushed with `-u` to `origin/feat/mail-web-console`. No auth is added by the relay — the app enforces bearer token / login cookie (documented in the template header, exactly like autotask).

## Files

| File | Action | Why |
|---|---|---|
| `mail/relay-web/default.conf.template` | create | Inbound-only relay: LAN publish → `mail-web:${MAIL_WEB_PORT}` (default 8766) on `mailweb_net`; variable upstream + `resolver 127.0.0.11 valid=10s` so a mail-web container restart does not pin a stale IP; no auth added (app enforces it) |
| `tests/test_relay_template.sh` | create | Grep harness (PASS/FAIL, non-zero exit on failure) locking the template shape: required directives, auth comment, no `autotask` leftovers, `set`/`proxy_pass` variable-name consistency |

## Build / Tests

- `bash tests/test_relay_template.sh`: PASS — 12/12 checks, exit 0 (file exists; `listen ${MAIL_WEB_PORT};`; `resolver 127.0.0.11 valid=10s;`; `set $mailweb_upstream http://mail-web:${MAIL_WEB_PORT};`; `proxy_pass $mailweb_upstream;`; `proxy_set_header Host $host;`; `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`; `client_max_body_size 8m;`; `proxy_read_timeout 300s;`; auth comment present; no `autotask` leftovers; `set` var == `proxy_pass` target)
- Harness negative cases (sandbox in `/tmp/opencode`, mutated copies of the real template): autotask copy-paste leftovers → rc=1 (expected 1); `proxy_pass $other_upstream` mismatch → rc=1 (expected 1); resolver line removed → rc=1 (expected 1); template file missing → rc=1 (expected 1); real template as positive control → rc=0 (expected 0)
- envsubst rendering simulation (no `envsubst` binary in this environment; emulated with python per the archived ports-and-docs precedent), env `MAIL_WEB_PORT=8766`, filter `^MAIL_`: PASS — `${MAIL_WEB_PORT}` substituted to `8766` (listen + upstream); nginx's `$host` / `$proxy_add_x_forwarded_for` and the `$mailweb_upstream` set-variable survive the filter; no `MAIL_WEB_PORT` residue
- Repo hygiene: `git status --porcelain` after commit is empty (clean); commit contains exactly the two files (19 + 81 lines, 100 insertions); submodule checkouts untouched, no `git add -A` used anywhere
- Note: no live `docker compose` run of the relay — that requires the Task 11 compose service (explicitly out of scope for this task); the template itself was verified by grep, negative-mutation, and envsubst simulation

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_relay_template.sh` → all PASS, exit 0. | PASS | 12/12 PASS, exit 0; negative-mutation cases confirmed the harness actually fails (rc=1) on regressions |
| 2. | Repo diff = exactly your two files (the autotask gitlink stays ` M`, untouched). | PASS | Commit = exactly `mail/relay-web/default.conf.template` + `tests/test_relay_template.sh`; working tree clean after commit. Note: at execution time the `autonomous_task_overview` gitlink was already clean (not ` M`) — the plan's pre-existing-dirty state had resolved before I started; it was never touched or staged regardless |

## Discrepancies / Notes

- Plan stated "v2 == origin/v2 @ 46f0f3a". Actual at execution: local `v2` = a21ebab8, `origin/v2` = 27e32e7e (one commit ahead: `OC: Update submodule pins (autonomous_task_overview)`), and 46f0f3a is not in local history. I followed the plan's explicit instruction `git checkout -b feat/mail-web-console v2` (local `v2` = branch base). If the orchestrator wants the branch based on the latest `origin/v2` instead, a single rebase/branch-point move is needed — flagged for decision, not done silently.
- `envsubst` binary is absent in this environment; the rendering check was emulated (python), same precedent as archived task 5 of ports-and-docs. The real render path (nginx-unprivileged entrypoint + `NGINX_ENVSUBST_FILTER: ^MAIL_`) will be exercised when Task 11 adds the compose service.

## Blockers

None

## Next Steps

- Task 11 (compose service `mail-web-relay`) can mount `./mail/relay-web/default.conf.template:/etc/nginx/templates/default.conf.template:ro` — the path is now fixed in the repo; set `NGINX_ENVSUBST_FILTER: ^MAIL_` per the autotask-relay pattern
- Orchestrator decision: keep branch base at local `v2` (a21ebab8) or re-point to `origin/v2` (27e32e7) before Task 11 stacks on it
- Task 14 (docs) may reference the fixed names: upstream host `mail-web`, port variable `MAIL_WEB_PORT`, default 8766
