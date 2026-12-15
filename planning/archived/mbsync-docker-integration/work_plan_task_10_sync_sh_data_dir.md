# Task Plan: Parameterize sync.sh data dir (task 10/19)

**Purpose:** Redirect all host-side data mounts in `mbsync/sync.sh` from the repo to one configurable location outside it — `MBSYNC_DATA_DIR`, defaulting to `$HOME/mail-backup` (plan Task 2 core change).

## Objective

With `MBSYNC_DATA_DIR` set (or defaulted), a sync run reads and writes only `<DATA_DIR>/{tokens,backup,notmuch}`; the repo tree (`mbsync/`) holds code only. Container-side paths (`/config/tokens`, `/backup`, `/notmuch`) stay unchanged.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. You are editing `mbsync/sync.sh` as created in Task 4 (byte-identical to `/workspace/docker/mbsync/sync.sh`). Re-read that file in the target repo before editing.
- No docker on this machine — no container runs; static acceptance + `bash -n` + `help` output only (running `help` is safe: it only `sed`s the header).
- Layout contract: `<DATA_DIR>/tokens/` (OAuth token JSONs), `<DATA_DIR>/backup/` (Maildir mirror, one dir per account), `<DATA_DIR>/notmuch/` (Xapian index). Code files (`isyncrc`, `mutt_oauth2.py`, `notmuch-config`) stay mounted from the repo.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 10: Parameterize `mbsync/sync.sh`
- **Files:** `mbsync/sync.sh` (modify)
- **Do:**
  1. **Define `DATA_DIR`** — directly after the `cd "$SCRIPT_DIR"` line, add:
     ```bash
     # All host-side DATA (OAuth tokens, Maildir backup, notmuch index) lives OUTSIDE
     # the repo under $DATA_DIR (override: MBSYNC_DATA_DIR). Only the code files
     # (isyncrc, mutt_oauth2.py, notmuch-config) stay mounted from $SCRIPT_DIR.
     DATA_DIR="${MBSYNC_DATA_DIR:-$HOME/mail-backup}"
     ```
  2. **`run_container`** — replace the two data mounts (keep the two code mounts):
     - `-v "$SCRIPT_DIR/tokens:/config/tokens"` → `-v "$DATA_DIR/tokens:/config/tokens"`
     - `-v "$SCRIPT_DIR/backup:/backup"` → `-v "$DATA_DIR/backup:/backup"`
     - Update the function's comment block: the four bind mounts now split into two code mounts (from `$SCRIPT_DIR`) + two data mounts (from `$DATA_DIR`).
  3. **`index`** — replace the two data mounts:
     - `-v "$SCRIPT_DIR/backup:/backup:ro"` → `-v "$DATA_DIR/backup:/backup:ro"`
     - `-v "$SCRIPT_DIR/notmuch:/notmuch"` → `-v "$DATA_DIR/notmuch:/notmuch"`
     - The `notmuch-config` mount stays `-v "$SCRIPT_DIR/notmuch-config:/root/.notmuch-config:ro"`.
  4. **Usage header** — in the `# Usage:` block, after the `./sync.sh help | -h | --help` line, add:
     ```
     #
     # Data location: tokens/, backup/ and notmuch/ live outside the repo under
     # $MBSYNC_DATA_DIR (default: $HOME/mail-backup).
     ```
     `usage()` prints `sed -n '2,18p'` — extend the end range by exactly the number of lines you added (two) so the printed usage still ends correctly.
  5. **Leave unchanged:** `ensure_store_roots` (it derives in-container `/backup/…` roots from `isyncrc` and `mkdir`s them inside the container), `isyncrc_ready`, `authorize`/`check`/`sync` logic, image names, `build_image` (build context stays the `mbsync/` dir).
  6. `git add mbsync/sync.sh && git commit -m "OC: Parameterize mbsync sync.sh data location (MBSYNC_DATA_DIR, default \$HOME/mail-backup)" && git push`
- **Acceptance:**
  1. `bash -n mbsync/sync.sh` → exit 0.
  2. `grep -cF 'DATA_DIR="${MBSYNC_DATA_DIR:-$HOME/mail-backup}"' mbsync/sync.sh` → 1 (fixed-string match; exactly one definition).
  3. `grep -cF -- '-v "$DATA_DIR/tokens:/config/tokens"' mbsync/sync.sh` → 1; `grep -cF -- '-v "$DATA_DIR/backup:/backup"' mbsync/sync.sh` → 1; `grep -cF -- '-v "$DATA_DIR/backup:/backup:ro"' mbsync/sync.sh` → 1; `grep -cF -- '-v "$DATA_DIR/notmuch:/notmuch"' mbsync/sync.sh` → 1.
  4. No data mount from the repo remains: `! grep -nE -- '-v "\$SCRIPT_DIR/(tokens|backup|notmuch)[/:]' mbsync/sync.sh`.
  5. `bash mbsync/sync.sh help` → exit 0, output contains `MBSYNC_DATA_DIR` and `./sync.sh index` (the usage block is intact).
  6. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Parameterize mbsync sync.sh`.

## Out of Scope

- Creating the data tree on the host (that is `setup.sh`, Task 16); compose file (Task 11); any subcommand behavior change beyond the mount redirection.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_10_sync_sh_data_dir.md` (standard format; quote all grep/bash outputs, including the `help` output).
