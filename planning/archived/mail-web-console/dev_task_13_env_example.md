# dev Output — Task: .env.example (mail web block)

**Task:** #13    **Session:** ses_d7c5bb73cffeXum6L5VdsJlnVg    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, coding-standards

## Summary

Documented the four new mail-web console `.env` keys in `/workspace/docker/opencode_dock/.env.example` in the file's established commented style (5 insertions, zero reflow), exactly as the task plan's normative lines: `MAIL_WEB_PORT` after `AUTOTASK_PUBLISH` in the ports section (consistent with `AUTOTASK_WEB_PORT`'s placement), and the `# --- mail web console ---` block (PUBLISH / TOKEN / UID) after `MAIL_OWNER_ADDRESS`, before `TZ` in the mail section. The token comment mirrors the autotask token convention (`# required when enabled; generate: openssl rand -hex 32`) as REQUIRED-for-the-mail-profile, matching the committed Task 12 dock preflight die (which names `MAIL_WEB_TOKEN` and requires 32 chars when the mail profile is enabled). Created the `tests/test_env_example.sh` grep harness (12 checks, PASS/FAIL, non-zero exit on failure) mirroring the `tests/test_relay_template.sh` harness style. Committed to `feat/mail-web-console` and pushed (commit: `OC: mail-web-console: .env.example mail-web console keys (4) + grep harness`; parent `67ac1bc`). The pre-existing ` M autonomous_task_overview` submodule checkout was left untouched and not staged.

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/docker/opencode_dock/.env.example` | modify | Add the four `MAIL_WEB_*` keys (ports section: `MAIL_WEB_PORT`; mail section: section header + PUBLISH/TOKEN/UID) with default, requirement condition, and generate hint — 5 insertions, no other lines touched |
| `/workspace/docker/opencode_dock/tests/test_env_example.sh` | create | Grep harness verifying all four keys are present, unique, correctly commented, and `MAIL_WEB_PORT` is inside the ports section (12 checks, exit 1 on any FAIL) |

## Build / Tests

- `bash tests/test_env_example.sh`: PASS — 12 passed, 0 failed, exit 0 (full output below in Acceptance Verification)
- Negative verification of the harness (degraded `.env.example` copies, original restored and re-verified after each): token line without `REQUIRED`+hint → FAIL + exit 1; duplicate `MAIL_WEB_PUBLISH` line → FAIL + exit 1; `MAIL_WEB_PORT` moved out of the ports section → FAIL + exit 1; `MAIL_WEB_UID` line deleted → 3× FAIL + exit 1
- `bash tests/test_dock_web.sh` (Task 12 suite, sandbox copies `.env.example`): PASS — ALL PASS, exit 0 (regression check: the new comment lines do not affect dock/env handling)
- `bash tests/test_relay_template.sh` (Task 10 suite): PASS — 12 passed, 0 failed
- `python3 -m pytest tests/test_compose_mail_web.py` (Task 11 suite): PASS — 7 passed
- Key-name/defaults cross-check against committed Tasks 11–12: `MAIL_WEB_TOKEN` (REQUIRED, ≥32 chars, `openssl rand -hex 32` hint — dock line 549), `MAIL_WEB_PUBLISH` default `127.0.0.1:8766` (dock line 1252, compose line 571), `MAIL_WEB_UID` default 1005, must differ from 0/GATEWAY_UID/AGENT_UID/MAIL_UID (dock line 557, compose line 413), `MAIL_WEB_PORT` default 8766 (compose line 427) — all consistent with the comments

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_env_example.sh` → all PASS, exit 0. | PASS | 12/12 PASS, exit 0: `PASS: key present: MAIL_WEB_PUBLISH` / `PASS: key present: MAIL_WEB_PORT` / `PASS: key present: MAIL_WEB_TOKEN` / `PASS: key present: MAIL_WEB_UID` / `PASS: MAIL_WEB_TOKEN line: REQUIRED + 'openssl rand -hex 32' hint` / `PASS: MAIL_WEB_PUBLISH line: default 127.0.0.1:8766` / `PASS: MAIL_WEB_UID line: collision rule names MAIL_UID` / `PASS: MAIL_WEB_PORT line inside ports section (line 19: after ports marker 10, before agent-identity marker 22)` / `PASS: key unique: MAIL_WEB_PUBLISH (1 line)` / `PASS: key unique: MAIL_WEB_PORT (1 line)` / `PASS: key unique: MAIL_WEB_TOKEN (1 line)` / `PASS: key unique: MAIL_WEB_UID (1 line)` — `Result: 12 passed, 0 failed` |
| 2. | Repo diff = exactly `.env.example` + your test file. | PASS | `git show --stat HEAD`: `.env.example | 5 +++` (5 insertions, 0 deletions — no reflow) and `tests/test_env_example.sh | 98 +++` (new); `git status --short` after the commit shows only the pre-existing ` M autonomous_task_overview` submodule checkout (never staged, per dispatch note 1) |

Additional spec items from the plan, all verified: ports-section line byte-exact `# MAIL_WEB_PORT=8766                # mail console port inside mailweb_net (relay target; 8766, not 8765)`; mail block byte-exact per the plan (em-dash included), placed after `MAIL_OWNER_ADDRESS` / before `TZ`; token comment mirrors the autotask token style and states REQUIRED + `openssl rand -hex 32` (matches the Task 12 die); harness covers all required assertions (4 keys present, token hint+REQUIRED, publish `127.0.0.1:8766`, uid collision rule via `MAIL_UID` on that line, `MAIL_WEB_PORT` relative order — checked file layout first: ports section is 2nd, `# --- agent identity ---` is 3rd, so the harness asserts `ports marker < MAIL_WEB_PORT < agent-identity marker` — plus no-duplicate-key).

## Blockers

None

## Next Steps

- Task 14 (README, per global work plan) can reference these exact key names/defaults from `.env.example` and the dock preflight; the README 10b "Web console" section already anticipated by dock comments (lines 549/1332-1333) is the natural home.
- Orchestrator: the result files in `planning/mail-web-console/` (including this one) are untracked in the `agentic_scripts` repo — prior dev tasks left them that way; committing planning artifacts is the runner/orchestrator's call.
- No operator action: the real `.env` is operator-owned and out of scope (not touched).
