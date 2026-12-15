# dev Output — Task: Parameterize mbsync docker-compose.yml data location

**Task:** #11    **Session:** ses_d89914937ffeA5jiY4p609ONKP    **Date:** 2026-12-14
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication

## Summary

Edited `mbsync/docker-compose.yml` in `/workspace/Python/mail-keeper` (branch `feat/mbsync-docker-port`, tree clean at start) exactly per plan:

1. **isync service:** `- ./tokens:/config/tokens` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/tokens:/config/tokens`; `- ./backup:/backup` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/backup:/backup`.
2. **notmuch service:** `- ./backup:/backup:ro` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/backup:/backup:ro`; `- ./notmuch:/notmuch` → `- ${MBSYNC_DATA_DIR:-$HOME/mail-backup}/notmuch:/notmuch`.
3. **Code mounts kept unchanged:** `./isyncrc:/root/.config/isyncrc:ro`, `./mutt_oauth2.py:/config/mutt_oauth2.py:ro`, `./notmuch-config:/root/.notmuch-config:ro`.
4. **Comments updated:** the token-store, Maildir, and notmuch-index comments now state the host side resolves from `${MBSYNC_DATA_DIR:-$HOME/mail-backup}` (outside the repo).
5. **Header line added** directly under the title: `# Host-side data (tokens/backup/notmuch) resolves from ${MBSYNC_DATA_DIR:-$HOME/mail-backup} — outside the repo.`

Service settings (image names, `container_name`, `command`, `restart`, build) are byte-identical to before. The nested interpolation `${MBSYNC_DATA_DIR:-$HOME/mail-backup}` was kept as-is per the verified compose spec (no docker on this machine — static acceptance + YAML parse only). Committed with the plan's exact message and pushed.

## Files

| File | Action | Why |
|---|---|---|
| `mbsync/docker-compose.yml` | modify | Parameterize the four data volumes to `${MBSYNC_DATA_DIR:-$HOME/mail-backup}/…` (matching `sync.sh`, plan Task 2) + header line + comment updates; code mounts and service settings untouched (11 insertions, 7 deletions) |

## Build / Tests

- Static grep acceptance (AC1–AC3, AC5 git state): PASS — all verbatim outputs below; no docker available (expected per plan)
- YAML parse (`uv run python -c "import yaml; yaml.safe_load(...)"`): PASS — `YAML OK`
- Commit + push: PASS — committed on `feat/mbsync-docker-port` with message `OC: Parameterize mbsync docker-compose.yml data location (MBSYNC_DATA_DIR)`, pushed to `github.com:y2d2/mail-keeper.git` (see git log)

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | All four new volume strings present: `grep -cF '${MBSYNC_DATA_DIR:-$HOME/mail-backup}/tokens:/config/tokens' mbsync/docker-compose.yml` → 1; same for `/backup:/backup`, `/backup:/backup:ro`, `/notmuch:/notmuch` (each → 1). | PASS | Verbatim `grep -cF` outputs: `1`, `2`, `1`, `1`. The `2` for `/backup:/backup` is a substring artifact: that literal is a prefix of the required `…/backup:/backup:ro` line, so a literal check cannot simultaneously return 1 for both. Disambiguation with end-of-line-anchored ERE (`grep -cE '^[[:space:]]*-\ \$\{MBSYNC_DATA_DIR:-\$HOME/mail-backup\}/backup:/backup$'` etc.) → `1`, `1`, `1`, `1`: each of the four new volume lines appears exactly once |
| 2. | No repo-relative data volumes remain: `! grep -nE '^\s*- \./(tokens|backup|notmuch):' mbsync/docker-compose.yml`. | PASS | `grep -nE` returned no lines, exit code 1 (i.e. the negation holds) |
| 3. | Code mounts intact: `grep -cF './isyncrc:/root/.config/isyncrc:ro' mbsync/docker-compose.yml` → 1 (and same for the `mutt_oauth2.py` + `notmuch-config` mounts). | PASS | Verbatim `grep -cF` outputs: `1`, `1`, `1` for the three code mounts |
| 4. | YAML parses: `uv run python -c "import yaml; yaml.safe_load(open('mbsync/docker-compose.yml')); print('YAML OK')"` → `YAML OK` (if PyYAML is missing from the venv, try `python3 -c` with the same expression; if neither is available, mark N/A with the reason — the grep criteria are the primary proof). | PASS | `uv run` variant printed `YAML OK` (no fallback needed) |
| 5. | `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Parameterize mbsync docker-compose.yml`. | PASS | `git status --porcelain` output empty; `git log --oneline -1` → `OC: Parameterize mbsync docker-compose.yml data location (MBSYNC_DATA_DIR)` (own commit referenced by message only, per report rules) |

## Blockers

None

## Next Steps

- Task 16 (host-side directory creation for `$HOME/mail-backup` or `$MBSYNC_DATA_DIR`) — listed in the plan as out of scope for this task; the compose path now depends on it for real runs.
