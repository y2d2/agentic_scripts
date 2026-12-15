# Task Plan: Port notmuch indexer Dockerfile (task 2/19)

**Purpose:** Port the version-pinned notmuch indexer image definition verbatim into `mbsync/`.

## Objective

`y2d2/mail-keeper` gains `mbsync/Dockerfile.notmuch` byte-identical to `/workspace/docker/mbsync/Dockerfile.notmuch` — the `ubuntu:24.04` base is load-bearing: the Xapian index format must match the reader-side notmuch 0.38.3.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; work on branch `feat/mbsync-docker-port` (created by Task 1; assume it exists and the tree is clean — if `git status` is dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- No docker on this machine — no builds; static acceptance only.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 2: Port `mbsync/Dockerfile.notmuch`
- **Files:** `mbsync/Dockerfile.notmuch` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/Dockerfile.notmuch mbsync/Dockerfile.notmuch` — verbatim.
  3. `git add mbsync/Dockerfile.notmuch && git commit -m "OC: Port mbsync notmuch indexer Dockerfile (pinned ubuntu:24.04 / notmuch 0.38.3)" && git push`
- **Notes:** The header comment ("change both together" version-pinning) is part of the contract — keep verbatim.
- **Acceptance:**
  1. `diff mbsync/Dockerfile.notmuch /workspace/docker/mbsync/Dockerfile.notmuch` → exit 0.
  2. `grep -c 'FROM ubuntu:24.04' mbsync/Dockerfile.notmuch` → 1.
  3. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync notmuch indexer`.

## Out of Scope

- Any other file; any content change (pinning changes are explicitly out of scope).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_02_port_dockerfile_notmuch.md` (standard format; quote diff/grep output).
