# Task Plan: Port notmuch-config (task 8/19)

**Purpose:** Port the indexer's notmuch configuration verbatim into `mbsync/`.

## Objective

`y2d2/mail-keeper` gains `mbsync/notmuch-config` byte-identical to `/workspace/docker/mbsync/notmuch-config`: index at `/notmuch` (rw), mail root `/backup` (ro), `tags=unread` on new, the dot-file ignore regex (mbsync state files + `.gitkeep`), and `synchronize_flags=true` (flag→tag mapping at index time only; the mail mount is read-only so nothing is ever renamed).

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- The container paths (`/notmuch`, `/backup`) are unchanged by the Task 10/11 parameterization — only their host-side mount sources move; no edit to this file is needed or wanted.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 8: Port `mbsync/notmuch-config`
- **Files:** `mbsync/notmuch-config` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/notmuch-config mbsync/notmuch-config` — verbatim.
  3. `git add mbsync/notmuch-config && git commit -m "OC: Port mbsync notmuch-config (index at /notmuch, mail_root /backup read-only)" && git push`
- **Acceptance:**
  1. `diff mbsync/notmuch-config /workspace/docker/mbsync/notmuch-config` → exit 0.
  2. `grep -c 'path=/notmuch' mbsync/notmuch-config` → 1.
  3. `grep -c 'mail_root=/backup' mbsync/notmuch-config` → 1.
  4. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync notmuch-config`.

## Out of Scope

- Any content change; reader-side notmuch configs (the workflow generates its own temp config at run time).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_08_port_notmuch_config.md` (standard format; quote diff/grep output).
