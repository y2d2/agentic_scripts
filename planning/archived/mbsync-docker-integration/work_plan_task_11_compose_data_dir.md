# Task Plan: Parameterize docker-compose.yml data dir (task 11/19)

**Purpose:** Make the (optional) compose path resolve the same external data location as `sync.sh` — `MBSYNC_DATA_DIR`, default `$HOME/mail-backup` (plan Task 2).

## Objective

`mbsync/docker-compose.yml` (created in Task 3) mounts its three data volumes from `${MBSYNC_DATA_DIR:-$HOME/mail-backup}` instead of `./tokens`, `./backup`, `./notmuch`; the code-file mounts (`./isyncrc`, `./mutt_oauth2.py`, `./notmuch-config`) stay repo-relative.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. You are editing `mbsync/docker-compose.yml` as created in Task 3 (byte-identical to the source). Re-read it before editing.
- **Verified against the compose spec** (`compose-spec/12-interpolation.md`, fetched 2026-12-14): nested defaults are explicitly supported — `${VARIABLE:-${FOO}}` — and both `$VAR` and `${VAR}` syntax work, so `${MBSYNC_DATA_DIR:-$HOME/mail-backup}` is valid compose interpolation (evaluates to `$HOME/mail-backup` when `MBSYNC_DATA_DIR` is unset).
- No docker on this machine — do not run `docker compose`; static acceptance + YAML parse only.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 11: Parameterize `mbsync/docker-compose.yml`
- **Files:** `mbsync/docker-compose.yml` (modify)
- **Do:**
  1. In the `isync` service, replace:
     - `- ./tokens:/config/tokens` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/tokens:/config/tokens`
     - `- ./backup:/backup` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/backup:/backup`
  2. In the `notmuch` service, replace:
     - `- ./backup:/backup:ro` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/backup:/backup:ro`
     - `- ./notmuch:/notmuch` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/notmuch:/notmuch`
  3. Keep the code mounts unchanged: `- ./isyncrc:/root/.config/isyncrc:ro`, `- ./mutt_oauth2.py:/config/mutt_oauth2.py:ro`, `- ./notmuch-config:/root/.notmuch-config:ro`.
  4. Update the relevant volume comments (the token-store/Maildir/index comments) to say the host side resolves from `${MBSYNC_DATA_DIR:-$HOME/mail-backup}` (outside the repo), and add one header line under the title: `# Host-side data (tokens/backup/notmuch) resolves from ${MBSYNC_DATA_DIR:-$HOME/mail-backup} — outside the repo.`
  5. `git add mbsync/docker-compose.yml && git commit -m "OC: Parameterize mbsync docker-compose.yml data location (MBSYNC_DATA_DIR)" && git push`
- **Acceptance:**
  1. All four new volume strings present: `grep -cF '${MBSYNC_DATA_DIR:-$HOME/mail-backup}/tokens:/config/tokens' mbsync/docker-compose.yml` → 1; same for `/backup:/backup`, `/backup:/backup:ro`, `/notmuch:/notmuch` (each → 1).
  2. No repo-relative data volumes remain: `! grep -nE '^\s*- \./(tokens|backup|notmuch):' mbsync/docker-compose.yml`.
  3. Code mounts intact: `grep -cF './isyncrc:/root/.config/isyncrc:ro' mbsync/docker-compose.yml` → 1 (and same for the `mutt_oauth2.py` + `notmuch-config` mounts).
  4. YAML parses: `uv run python -c "import yaml; yaml.safe_load(open('mbsync/docker-compose.yml')); print('YAML OK')"` → `YAML OK` (if PyYAML is missing from the venv, try `python3 -c` with the same expression; if neither is available, mark N/A with the reason — the grep criteria are the primary proof).
  5. `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Parameterize mbsync docker-compose.yml`.

## Out of Scope

- Image names/services; the plain-docker path (`sync.sh`, Task 10); host-side directory creation (Task 16).

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_11_compose_data_dir.md` (standard format; quote all grep/parse outputs).
