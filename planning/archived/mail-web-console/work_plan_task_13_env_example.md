# Task Plan: .env.example (mail web block)

**Purpose:** Task 13 of 16 in the mail-web-console work plan: document the four new `.env` keys in `/workspace/docker/opencode_dock/.env.example` in the file's established commented style.

## Objective

Add the mail-web console keys to the `.env` mail section (and the ports section) with comments that name the defaults, the requirement condition, and the generate hint, plus a grep test.

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`, branch `feat/mail-web-console` (the ` M` autotask gitlink stays as-is; commit only `.env.example` + your test; `OC:` prefix; push after).
- **READ FIRST:** `.env.example` (76 lines) — the style: `# KEY=default-or-blank   # comment`; sections separated by `# --- title ---`; the autotask block shows the token convention (`# AUTOTASK_WEB_TOKEN=              # required when enabled; generate: openssl rand -hex 32`) and the mail block ends with `MAIL_OWNER_ADDRESS` + `TZ`.
- **Keys (normative — must match the dock preflight's accepted names/defaults, Task 12, and the compose interpolation, Task 11):**
  - ports section (after the `AUTOTASK_PUBLISH` line): `# MAIL_WEB_PORT=8766                # mail console port inside mailweb_net (relay target; 8766, not 8765)`
  - mail section (after `MAIL_OWNER_ADDRESS`, before `TZ`):
    ```
    # --- mail web console (part of the mail profile: starts with MAIL_AUTOSTART=1) ---
    # MAIL_WEB_PUBLISH=127.0.0.1:8766   # host side of mail-web-relay; default loopback — set the LAN interface IP for browser access
    # MAIL_WEB_TOKEN=                   # REQUIRED when the mail profile is enabled; generate: openssl rand -hex 32
    # MAIL_WEB_UID=1005                 # uid of the console account; must differ from 0, GATEWAY_UID, AGENT_UID and MAIL_UID
    ```
    (`MAIL_WEB_PORT` goes in the ports section, not here — consistent with `AUTOTASK_WEB_PORT`'s placement.)
- The preflight (Task 12) dies naming `MAIL_WEB_TOKEN` when the mail profile is enabled without it — the comment must say REQUIRED in that case, mirroring the autotask token comment.

## Tasks

### Task 1: `.env.example` (modify)
- **Do:** add the lines above in place; do not reflow other lines.

### Task 2: `tests/test_env_example.sh` (create)
- **Do:** bash grep harness (PASS/FAIL, non-zero exit on failure): all four keys present (`MAIL_WEB_PUBLISH`, `MAIL_WEB_PORT`, `MAIL_WEB_TOKEN`, `MAIL_WEB_UID`); the token line contains `openssl rand -hex 32` and `REQUIRED`; the publish line contains `127.0.0.1:8766`; the uid line mentions the collision rule (grep `MAIL_UID` on that line); `MAIL_WEB_PORT` line is inside the ports section (appears in the ports section, i.e. before the `# --- agent identity ---` marker, per the file's actual layout — check first, assert the relative order you find); no duplicate key lines (each key appears exactly once).
- **Acceptance:**
  1. `bash tests/test_env_example.sh` → all PASS, exit 0.
  2. Repo diff = exactly `.env.example` + your test file.

## Out of Scope
- The real `.env` (operator-owned, never in git), dock CLI (Task 12), README (Task 14).

## Notes
- Result file: `planning/mail-web-console/dev_task_13_env_example.md` (task number 13).
