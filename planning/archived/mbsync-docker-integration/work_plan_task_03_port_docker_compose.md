# Task Plan: Port docker-compose.yml (task 3/19)

**Purpose:** Port the compose file (one-shot `isync` + `notmuch` services) verbatim into `mbsync/`; parameterization of its data mounts happens later in Task 11.

## Objective

`y2d2/mail-keeper` gains `mbsync/docker-compose.yml` byte-identical to `/workspace/docker/mbsync/docker-compose.yml`. Compose is the OPTIONAL path on hosts with the plugin; `sync.sh` (Task 4) is the primary driver and is already compose-equivalent.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (Task 1 created it; assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- No docker on this machine — do not run `docker compose`; static acceptance only.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 3: Port `mbsync/docker-compose.yml`
- **Files:** `mbsync/docker-compose.yml` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/docker-compose.yml mbsync/docker-compose.yml` — verbatim (the `./tokens`, `./backup`, `./notmuch` mounts get redirected to `MBSYNC_DATA_DIR` in Task 11 — do NOT edit them now).
  3. `git add mbsync/docker-compose.yml && git commit -m "OC: Port mbsync docker-compose.yml (isync + notmuch one-shot services)" && git push`
- **Acceptance:**
  1. `diff mbsync/docker-compose.yml /workspace/docker/mbsync/docker-compose.yml` → exit 0.
  2. YAML parses: `uv run python -c "import yaml,sys; yaml.safe_load(open('mbsync/docker-compose.yml')); print('YAML OK')"` → `YAML OK` (if PyYAML is missing from the venv, fall back to a `python3 -c` parse attempt; if neither is available, mark this criterion N/A with the reason in the report — criterion 1 is the primary proof).
  3. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync docker-compose.yml`.

## Out of Scope

- Any content change (Task 11 owns the parameterization); any other file.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_03_port_docker_compose.md` (standard format; quote diff output).
