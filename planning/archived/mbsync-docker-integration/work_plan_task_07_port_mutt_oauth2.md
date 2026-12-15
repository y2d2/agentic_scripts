# Task Plan: Port mutt_oauth2.py helper (task 7/19)

**Purpose:** Port the OAuth2 token helper verbatim into `mbsync/` — the only file that ever writes the refresh-token file (always 0600, always under the external data dir after Task 10).

## Objective

`y2d2/mail-keeper` gains `mbsync/mutt_oauth2.py` byte-identical to `/workspace/docker/mbsync/mutt_oauth2.py`. The helper (upstream mutt-contrib script, Thunderbird's public Microsoft client ID pre-filled, no secret) manages the token file: it enforces mode `0600` on create and on every write, and prints one access token on stdout for mbsync's `PassCmd`.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- The container-side token path stays `/config/tokens/<EMAIL>.json` (invoked by `sync.sh`); the host-side directory moves to `MBSYNC_DATA_DIR` in Task 10 — no helper change is needed or wanted.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 7: Port `mbsync/mutt_oauth2.py`
- **Files:** `mbsync/mutt_oauth2.py` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/mutt_oauth2.py mbsync/mutt_oauth2.py` — verbatim.
  3. `git add mbsync/mutt_oauth2.py && git commit -m "OC: Port mbsync mutt_oauth2.py token helper (enforces 0600 token files)" && git push`
- **Acceptance:**
  1. `diff mbsync/mutt_oauth2.py /workspace/docker/mbsync/mutt_oauth2.py` → exit 0.
  2. Byte-compiles without side effects: `uv run python -m py_compile mbsync/mutt_oauth2.py && rm -rf mbsync/__pycache__` → exit 0 (the `rm -rf mbsync/__pycache__` removes the compile artifact so the tree stays clean).
  3. `git status --porcelain` → empty (no `__pycache__/` left behind); `git log --oneline -1` starts with `OC: Port mbsync mutt_oauth2.py`.

## Out of Scope

- Any content change (no GPG-pipe restoration, no client-ID changes); multi-provider extensions.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_07_port_mutt_oauth2.md` (standard format; quote diff/py_compile output).
