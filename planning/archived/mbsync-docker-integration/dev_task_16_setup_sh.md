# dev Output — Task: setup.sh fresh-host provisioning

**Task:** #16    **Session:** ses_d88ec3bd5ffee4hLboK4DeY6kJ    **Date:** 2026-12-15
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, git-workflow, install-policy, coding-standards

## Summary

Created `mbsync/setup.sh` in `/workspace/Python/mail-keeper` (branch `feat/mbsync-docker-port`) as a fresh, idempotent one-shot provisioning script for a docker host. The script follows the plan's contract body verbatim — no deviations — with the mandated step order **preflight → data tree → images → cron → report**, where preflight (docker CLI, docker daemon, `crontab`, presence of `sync.sh`/`install-cron.sh`/`isyncrc`/`Dockerfile`/`Dockerfile.notmuch` next to the script) exits 1 with a clear stderr message **before any side effect**. The cron step reuses `./install-cron.sh` (marker logic stays single-sourced), the image names are exactly `mbsync-m365:latest` / `mbsync-notmuch:latest` (cross-checked against `sync.sh` lines 35–36), and the authorize hint extracts the email from the `User` line of `isyncrc` (line 18: `User yuri.durodie@vub.be`). Script mode is `100755`. On this docker-less machine, the acceptance test is the graceful-failure path, which passed in full (see Acceptance Verification).

## Files

| File | Action | Why |
|---|---|---|
| `mbsync/setup.sh` | create | One-shot fresh-host provisioning (preflight, data tree, images, cron, authorize hint), per plan Task 16 |

## Build / Tests

- `chmod +x mbsync/setup.sh`: PASS — mode is `100755` (confirmed by `test -x` exit 0 and git record `create mode 100755`)
- `bash -n mbsync/setup.sh` (syntax check): PASS — exit 0
- Graceful-failure run `bash mbsync/setup.sh` (no args, this machine has no docker CLI): PASS — exit 1, exact stderr `ERROR: docker CLI not found — install Docker Engine first.`, empty stdout; verified `$HOME/mail-backup` was absent before the run and remains absent after it
- Side-effect / tree-cleanliness: PASS — `git status --porcelain` empty post-commit (only the new `?? mbsync/setup.sh` entry existed pre-commit; no pre-existing dirt)
- Commit + push: PASS — commit message `OC: Add mbsync/setup.sh fresh-host provisioning (preflight, data tree, images, cron, authorize hint)` (1 file changed, 99 insertions), pushed to `origin/feat/mbsync-docker-port`

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | "`bash -n mbsync/setup.sh` → exit 0; `test -x mbsync/setup.sh` → exit 0." | PASS | `bash -n` exit code 0; `test -x` exit code 0 |
| 2. | "Run `bash mbsync/setup.sh` (no args) → exit code 1; stderr contains `docker CLI not found` (this machine has no docker CLI)." | PASS | Exit code 1. Exact stderr: `ERROR: docker CLI not found — install Docker Engine first.` (stdout empty). Pre-state confirmed: `command -v docker` → not found on this machine |
| 3. | "No side effects from that run: `[ ! -e "$HOME/mail-backup" ]` → true (the preflight exits before `mkdir`), and `git status --porcelain` → empty." | PASS | `[ ! -e "$HOME/mail-backup" ]` → true (ABSENT before and after the run). `git status --porcelain` → empty (checked post-commit; pre-commit it showed only the expected untracked `?? mbsync/setup.sh`) |
| 4. | "`git log --oneline -1` starts with `OC: Add mbsync/setup.sh`." | PASS | `git log --oneline -1` → `<sha> OC: Add mbsync/setup.sh fresh-host provisioning (preflight, data tree, images, cron, authorize hint)` — message starts with `OC: Add mbsync/setup.sh` |
| 5. | "Full docker-host behavior (successful provisioning + idempotent second run) is verified by the operator in O1 — out of scope here." | PASS | Out of scope by the plan; no docker available on this machine, so not attempted here |

## Blockers

None.

## Next Steps

- Operator (O1) on a real docker host: run `bash mbsync/setup.sh [DATA_DIR]` and confirm the success path — both images built, `<DATA_DIR>/{tokens,backup,notmuch}` created, cron entry installed, authorize command printed — plus an idempotent second run that changes nothing (plan acceptance #5).
- After authorizing once via the printed command, the first `./sync.sh sync` is driven by the operator or the every-3-hours cron entry; not part of this task.
