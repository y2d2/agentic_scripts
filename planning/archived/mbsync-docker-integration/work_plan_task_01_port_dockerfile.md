# Task Plan: Port mbsync Dockerfile (task 1/19)

**Purpose:** Create the `mbsync/` subdirectory in the mail-keeper repo with the isync Dockerfile, verbatim — and set up the feature branch all later tasks commit to.

## Objective

`y2d2/mail-keeper` gains `mbsync/Dockerfile` byte-identical to the proven image definition at `/workspace/docker/mbsync/Dockerfile`. On completion, branch `feat/mbsync-docker-port` exists on `origin` and every later task in this plan commits to it.

## Context

- **Target repo:** `/workspace/Python/mail-keeper` (standalone clone of `github.com:y2d2/mail-keeper`, currently `main @ 8a47e49`, clean, `.venv` + `uv 0.12.5` present).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync` (branch `feat/notmuch-index-and-cron`, clean).
- This machine has **no docker** — do not attempt `docker build`/`docker run`; acceptance here is static.
- Git house rules: `OC:` commit prefix; feature branch; push after commit; never rebase/amend/`reset`/`clean`; if `git status` is unexpectedly dirty, STOP and report.
- Never modify agent definitions or `opencode.jsonc`.

## Tasks

### Task 1: Create branch + port `mbsync/Dockerfile`
- **Files:** `mbsync/Dockerfile` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper`
  2. `git fetch origin && git status --porcelain` — must be empty; confirm `HEAD` == `origin/main` (if `origin/main` advanced, `git pull --ff-only` first and note it in the report).
  3. `git checkout -b feat/mbsync-docker-port && git push -u origin feat/mbsync-docker-port`
  4. `mkdir -p mbsync`
  5. `cp /workspace/docker/mbsync/Dockerfile mbsync/Dockerfile` — verbatim, no edits. Do NOT copy anything else from the source repo (no `tokens/`, `backup/`, `notmuch/`, `planning/`, `sync-cron.log`, `__pycache__/`).
  6. `git add mbsync/Dockerfile && git commit -m "OC: Port mbsync Dockerfile into mail-keeper (mbsync/ subdirectory, code-only port)" && git push`
- **Notes:** The file header documents why `ubuntu:26.04` + `libsasl2-modules-kdexoauth2` (XOAUTH2 SASL plugin) — keep it verbatim.
- **Acceptance:**
  1. `diff mbsync/Dockerfile /workspace/docker/mbsync/Dockerfile` → exit 0 (byte-identical).
  2. `grep -c 'FROM ubuntu:26.04' mbsync/Dockerfile` → 1.
  3. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync Dockerfile`.
  4. `git ls-remote --heads origin feat/mbsync-docker-port` → non-empty.

## Out of Scope

- Any other file (later tasks own them); any modification of the ported content; pushing to `main`.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_01_port_dockerfile.md` (standard Result Report format; quote the diff/grep outputs).
