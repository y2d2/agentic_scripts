# Task Plan: Port isyncrc account config (task 6/19)

**Purpose:** Port the mbsync (isync) configuration with the configured M365 account block verbatim into `mbsync/`.

## Objective

`y2d2/mail-keeper` gains `mbsync/isyncrc` byte-identical to `/workspace/docker/mbsync/isyncrc`, including the configured account `yuri.durodie@vub.be`. The address is **configuration, not a secret** (already committed in `docker_mbsync` and present as the `MAIL_OWNER_ADDRESS` default in the mail-keeper repo); shipping it pre-configured keeps the new setup a true one-command install.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port` (assume clean tree — if dirty, STOP and report).
- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync`.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean.

## Tasks

### Task 6: Port `mbsync/isyncrc`
- **Files:** `mbsync/isyncrc` (create)
- **Do:**
  1. `cd /workspace/Python/mail-keeper && git status --porcelain` (must be empty)
  2. `cp /workspace/docker/mbsync/isyncrc mbsync/isyncrc` — verbatim, account block included. Do NOT introduce `<EMAIL>` placeholders (the source file is already fully configured; the placeholder guard in `sync.sh` stays meaningful for multi-account users who add blocks).
  3. `git add mbsync/isyncrc && git commit -m "OC: Port mbsync isyncrc (configured M365 account block — address is config, not a secret)" && git push`
- **Acceptance:**
  1. `diff mbsync/isyncrc /workspace/docker/mbsync/isyncrc` → exit 0.
  2. `grep -c '^IMAPAccount yuri.durodie@vub.be' mbsync/isyncrc` → 1.
  3. `! grep -q '<EMAIL>' mbsync/isyncrc` → no placeholder present.
  4. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync isyncrc`.

## Out of Scope

- Any content change; multi-account extensions.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_06_port_isyncrc.md` (standard format; quote diff/grep output).
