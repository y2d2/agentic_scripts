# Task Plan: setup.sh fresh-host provisioning (task 16/19)

**Purpose:** `mbsync/setup.sh` prepares a fresh docker host in one idempotent run: preflight (docker CLI + daemon, `crontab`), create the `MBSYNC_DATA_DIR` tree, build both images only if missing, install the every-3-hours cron entry (marker-based), and print the one-time authorize command (plan Task 3).

## Objective

`bash mbsync/setup.sh [DATA_DIR]` on a fresh docker host leaves both images built, `<DATA_DIR>/{tokens,backup,notmuch}` created, the cron entry installed, and prints the exact authorize command — and a second invocation changes nothing (idempotent report) and writes nothing new into the repo tree. Setup does NOT authorize (one-time browser device-code step needing the user) and does NOT sync.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. You are creating a NEW file; `mbsync/sync.sh` (Task 4+10), `mbsync/install-cron.sh` (Task 5) and `mbsync/isyncrc` (Task 6) already exist in the repo — `setup.sh` reuses them (`./sync.sh`-style invocations, `./install-cron.sh`, the `User` line of `isyncrc`).
- **This machine has no docker** — the acceptance test here is the graceful-failure path: `setup.sh` must preflight (docker CLI + daemon, then `crontab`) BEFORE any side effect, so on this machine it exits 1 with a clear error and creates nothing.
- `DATA_DIR` resolution order: positional arg → `$MBSYNC_DATA_DIR` → `$HOME/mail-backup`.
- The cron entry (installed by the reused `install-cron.sh`) appends to `mbsync/sync-cron.log` in the repo dir — that file is gitignored (Task 12) and never committed; parity with the proven old setup.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 16: Create `mbsync/setup.sh`
- **Files:** `mbsync/setup.sh` (create)
- **Do:**
  1. Create `mbsync/setup.sh` with exactly this contract (adapt wording, keep every step/order/check):
     ```bash
     #!/usr/bin/env bash
     # setup.sh — one-shot provisioning of a fresh docker host for the mbsync
     # mail-backup pipeline (this directory). Idempotent: a second run reports
     # what is already in place and changes nothing.
     #
     # Usage:
     #   ./setup.sh [DATA_DIR]
     #     DATA_DIR  host-side data dir holding tokens/, backup/, notmuch/
     #               (defaults to $MBSYNC_DATA_DIR, then $HOME/mail-backup).
     #
     # Steps (in order — preflight runs BEFORE any side effect):
     #   1. preflight  — docker CLI + daemon reachable, crontab present, sync.sh/isyncrc next to this script
     #   2. data tree  — mkdir -p DATA_DIR/{tokens,backup,notmuch}
     #   3. images     — build mbsync-m365 (Dockerfile) and mbsync-notmuch
     #                   (Dockerfile.notmuch) only when the image is missing
     #   4. cron       — install the every-3-hours entry via ./install-cron.sh
     #                   (marker-based replacement of any previous mbsync entry)
     #   5. report     — print the one-time authorize command (browser step)
     #
     # What this does NOT do: authorize (one-time browser device-code step — the
     # command is printed for the user in step 5), sync (run ./sync.sh sync after
     # authorizing), and write anything committable into the repo tree (the cron
     # log mbsync/sync-cron.log is gitignored).
     #
     # Exit code: 0 iff every step reported [OK].

     set -euo pipefail

     SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
     cd "$SCRIPT_DIR"

     DATA_DIR="${1:-${MBSYNC_DATA_DIR:-$HOME/mail-backup}}"

     # preflight — fail fast BEFORE any side effect (mirrors sync.sh's preflight).
     preflight() {
       if ! command -v docker >/dev/null 2>&1; then
         echo "ERROR: docker CLI not found — install Docker Engine first." >&2
         exit 1
       fi
       if ! docker info >/dev/null 2>&1; then
         echo "ERROR: docker daemon not reachable — start Docker (or check permissions)." >&2
         exit 1
       fi
       if ! command -v crontab >/dev/null 2>&1; then
         echo "ERROR: crontab not found — install a cron implementation (e.g. the 'cron' package) first." >&2
         exit 1
       fi
       for f in sync.sh install-cron.sh isyncrc Dockerfile Dockerfile.notmuch; do
         if [ ! -f "$f" ]; then
           echo "ERROR: $f not found next to setup.sh — run it from the mbsync/ dir." >&2
           exit 1
         fi
       done
     }

     # create_data_tree — the external data layout (never inside the repo).
     create_data_tree() {
       mkdir -p "$DATA_DIR/tokens" "$DATA_DIR/backup" "$DATA_DIR/notmuch"
       echo "[OK] data tree at $DATA_DIR/{tokens,backup,notmuch}"
     }

     # build_images — build each image only when it is missing (idempotent second run).
     build_images() {
       local image dockerfile
       for spec in "mbsync-m365:latest Dockerfile" "mbsync-notmuch:latest Dockerfile.notmuch"; do
         image="${spec% *}"
         dockerfile="${spec#* }"
         if docker image inspect "$image" >/dev/null 2>&1; then
           echo "[OK] image $image present (build skipped)"
         else
           docker build -t "$image" -f "$dockerfile" .
           echo "[OK] image $image built"
         fi
       done
     }

     # install_cron — marker-based, idempotent (reuses the proven installer).
     install_cron() {
       ./install-cron.sh
     }

     # print_authorize — the one-time browser step belongs to the user.
     print_authorize() {
       local email
       email="$(grep -E '^[[:space:]]*User[[:space:]]+' isyncrc | head -n1 | awk '{print $2}')"
       echo
       echo "Next steps (data dir: $DATA_DIR):"
       echo "  1. Authorize once (browser device-code step, needs you):"
       echo "       ./sync.sh authorize ${email:-<EMAIL>}"
       echo "  2. Verify + first full sync + index:"
       echo "       ./sync.sh check ${email:-<EMAIL>} && ./sync.sh sync"
       echo "The every-3-hours cron entry is installed and appends to sync-cron.log."
     }

     preflight
     create_data_tree
     build_images
     install_cron
     print_authorize
     ```
  2. `chmod +x mbsync/setup.sh`
  3. `git add mbsync/setup.sh && git commit -m "OC: Add mbsync/setup.sh fresh-host provisioning (preflight, data tree, images, cron, authorize hint)" && git push`
- **Notes:** Reusing `./install-cron.sh` for the cron step keeps the proven marker logic single-sourced; the image names must match `sync.sh`'s (`mbsync-m365:latest`, `mbsync-notmuch:latest`). If you deviate from the above body for a genuine bug, keep the step order (preflight → tree → images → cron → report) and the "no side effect before preflight" invariant, and explain the deviation in the report.
- **Acceptance (on THIS machine — no docker, so the failure path is the test):**
  1. `bash -n mbsync/setup.sh` → exit 0; `test -x mbsync/setup.sh` → exit 0.
  2. Run `bash mbsync/setup.sh` (no args) → exit code 1; stderr contains `docker CLI not found` (this machine has no docker CLI).
  3. No side effects from that run: `[ ! -e "$HOME/mail-backup" ]` → true (the preflight exits before `mkdir`), and `git status --porcelain` → empty.
  4. `git log --oneline -1` starts with `OC: Add mbsync/setup.sh`.
  5. Full docker-host behavior (successful provisioning + idempotent second run) is verified by the operator in O1 — out of scope here.

## Out of Scope

- Authorization, syncing, image tagging variants; modifying `sync.sh`/`install-cron.sh` (they are reused as-is); systemd (cron is the documented mechanism for the docker host).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_16_setup_sh.md` (standard format; quote the exit code, the exact stderr of the preflight failure, the `[ ! -e ... ]` check, and `git status` output).
