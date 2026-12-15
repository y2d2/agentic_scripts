# Task Plan: Port .dockerignore (task 9/19)

**Purpose:** Port the build-context exclusions verbatim into `mbsync/` (keeps any local data dirs and docs out of `docker build` context).

## Objective

`y2d2/mail-keeper` gains `mbsync/.dockerignore` byte-identical to `/workspace/docker/mbsync/.dockerignore` (entries: `.git`, `planning`, `tokens`, `backup`, `*.md`, `notmuch` — all harmless if a listed path is absent).

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- The build context for `mbsync/Dockerfile` and `mbsync/Dockerfile.notmuch` is the `mbsync/` directory itself (`sync.sh` builds from there), so this file guards the build against accidental data inclusion.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 9: Port `mbsync/.dockerignore`
- **Files:** `mbsync/.dockerignore` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/.dockerignore mbsync/.dockerignore` — verbatim (keep the `planning` entry: it documents intent and costs nothing).
  3. `git add mbsync/.dockerignore && git commit -m "OC: Port mbsync .dockerignore (keep data dirs out of the build context)" && git push`
- **Acceptance:**
  1. `diff mbsync/.dockerignore /workspace/docker/mbsync/.dockerignore` → exit 0.
  2. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync .dockerignore`.

## Out of Scope

- Any content change; any other file.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_09_port_dockerignore.md` (standard format; quote diff output).
