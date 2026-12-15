# Task Plan: Port install-cron.sh (task 5/19)

**Purpose:** Port the idempotent, marker-based every-3-hours cron installer verbatim into `mbsync/`.

## Objective

`y2d2/mail-keeper` gains an executable `mbsync/install-cron.sh` byte-identical to `/workspace/docker/mbsync/install-cron.sh`. It installs `0 */3 * * * … ./sync.sh sync … # mbsync-cron` into the invoking user's crontab, replacing any previous mbsync entry by marker and leaving all other crontab lines untouched.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- **Do NOT execute `install-cron.sh` here** — it would modify this machine's crontab (the live old setup's crontab entry lives on the docker host, and this machine's crontab is owned by other workflows). Static acceptance only.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 5: Port `mbsync/install-cron.sh`
- **Files:** `mbsync/install-cron.sh` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/install-cron.sh mbsync/install-cron.sh` — verbatim.
  3. `chmod +x mbsync/install-cron.sh`
  4. `git add mbsync/install-cron.sh && git commit -m "OC: Port mbsync install-cron.sh (marker-based every-3-hours cron)" && git push`
- **Acceptance:**
  1. `diff mbsync/install-cron.sh /workspace/docker/mbsync/install-cron.sh` → exit 0.
  2. `bash -n mbsync/install-cron.sh` → exit 0.
  3. `test -x mbsync/install-cron.sh` → exit 0.
  4. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync install-cron.sh`.
  5. This machine's crontab is unchanged: `crontab -l | grep -cF '# mbsync-cron'` → 0.

## Out of Scope

- Any content change; executing the script.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_05_port_install_cron_sh.md` (standard format; quote diff/bash -n output).
