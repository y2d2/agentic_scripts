# dev Output — Task: Port mbsync/sync.sh driver (task 4/19)

**Task:** #4    **Session:** ses_d8a316456ffe6sTSQQg0RBtBPZ    **Date:** 2026-12-14

## Summary

Ported the plain-`docker` driver script `sync.sh` **verbatim** into `/workspace/Python/mail-keeper` on branch `feat/mbsync-docker-port`, exactly per the task plan. `mbsync/` already contained the Task 1–3 artifacts (`Dockerfile`, `Dockerfile.notmuch`, `docker-compose.yml`). The copy was made with `cp` (no edits — the `$SCRIPT_DIR/tokens|backup|notmuch` bind mounts in `run_container`/`index` are intentionally left unredirected; that belongs to Task 10), then `chmod +x`, then committed with the plan's exact message and pushed to `origin/feat/mbsync-docker-port`. Pre-state verified first: `git status --porcelain` was empty before any work. No docker subcommand was executed (no docker on this host); acceptance is static-only per plan.

## Files

| File | Action | Why |
|---|---|---|
| `mbsync/sync.sh` (in `/workspace/Python/mail-keeper`) | create | Verbatim copy of `/workspace/docker/mbsync/sync.sh` (6573 bytes) with the executable bit set; primary host-side driver (`build`/`authorize`/`check`/`sync`/`index`). |

## Build / Tests

- `cp /workspace/docker/mbsync/sync.sh mbsync/sync.sh`: PASS — byte-identical; `md5sum` of both files = `64e77c2f3903412e1bfa799c420e874d` (6573 bytes each).
- `chmod +x mbsync/sync.sh`: PASS — `ls -la` shows `-rwxr-xr-x`.
- `diff mbsync/sync.sh /workspace/docker/mbsync/sync.sh`: PASS — exit 0, no output (files identical).
- `bash -n mbsync/sync.sh`: PASS — exit 0, no output (bash syntax OK).
- `test -x mbsync/sync.sh`: PASS — exit 0.
- `git add` + `git commit -m "OC: Port mbsync sync.sh plain-docker driver (build/authorize/check/sync/index)"`: PASS — 1 file changed, 180 insertions(+), mode `100755` recorded in the git index.
- `git push`: PASS — `be2b8c0..76f3a77  feat/mbsync-docker-port -> feat/mbsync-docker-port` to `git@github.com:y2d2/mail-keeper.git`.

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `diff mbsync/sync.sh /workspace/docker/mbsync/sync.sh` → exit 0. | PASS | Ran from repo root; exit code 0, diff produced no output (files byte-identical; corroborated by matching md5sums). |
| 2. | `bash -n mbsync/sync.sh` → exit 0. | PASS | Ran from repo root; exit code 0, no output (syntax check passed). |
| 3. | `test -x mbsync/sync.sh` → exit 0. | PASS | Ran from repo root; exit code 0. Executable bit also recorded in git (`100755` mode in index). |
| 4. | `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync sync.sh`. | PASS | `git status --porcelain` printed nothing (clean tree). `git log --oneline -1` = `OC: Port mbsync sync.sh plain-docker driver (build/authorize/check/sync/index)` (commit referenced by message; see `git log`). Pushed to `origin/feat/mbsync-docker-port`. |

## Blockers

None.

## Next Steps

- Task 10 will own the `MBSYNC_DATA_DIR` parameterization: the `$SCRIPT_DIR/tokens|backup|notmuch` bind mounts in `run_container`/`index` (lines 62–65, 159–163 of `sync.sh`) must be redirected to `$DATA_DIR` then — deliberately left untouched here.
- Dynamic verification of the docker subcommands (`build`/`authorize`/`check`/`sync`/`index`) is still pending on a host with Docker (none on this machine); only `bash -n` + `help`-safe static checks were performed, per the plan.
