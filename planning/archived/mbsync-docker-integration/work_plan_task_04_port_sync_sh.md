# Task Plan: Port sync.sh driver (task 4/19)

**Purpose:** Port the plain-`docker` driver script verbatim into `mbsync/`; its data mounts get redirected to `MBSYNC_DATA_DIR` later in Task 10.

## Objective

`y2d2/mail-keeper` gains an executable `mbsync/sync.sh` byte-identical to `/workspace/docker/mbsync/sync.sh`. This script is the primary host-side driver (`build`/`authorize`/`check`/`sync`/`index`, cron-friendly, auto-builds images when missing).

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- No docker on this machine — do NOT run `./sync.sh` subcommands that touch docker; static acceptance only.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 4: Port `mbsync/sync.sh`
- **Files:** `mbsync/sync.sh` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/sync.sh mbsync/sync.sh` — verbatim (the `run_container`/`index` bind mounts that point at `$SCRIPT_DIR/tokens|backup|notmuch` get redirected to `$DATA_DIR` in Task 10 — do NOT edit them now).
  3. `chmod +x mbsync/sync.sh`
  4. `git add mbsync/sync.sh && git commit -m "OC: Port mbsync sync.sh plain-docker driver (build/authorize/check/sync/index)" && git push`
- **Acceptance:**
  1. `diff mbsync/sync.sh /workspace/docker/mbsync/sync.sh` → exit 0.
  2. `bash -n mbsync/sync.sh` → exit 0.
  3. `test -x mbsync/sync.sh` → exit 0.
  4. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync sync.sh`.

## Out of Scope

- Any content change (Task 10 owns the `MBSYNC_DATA_DIR` parameterization); any docker run.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_04_port_sync_sh.md` (standard format; quote diff/bash -n output).
