# dev-agent Output — Task: Port mbsync mutt_oauth2.py (task 7/19)

**Task:** #7    **Session:** subagent of `planner-enhanced` (mbsync-docker-integration)    **Date:** 2026-12-14

## Summary

Ported the OAuth2 token helper `mutt_oauth2.py` **verbatim** into `/workspace/Python/mail-keeper` (branch `feat/mbsync-docker-port`). Source: `/workspace/docker/mbsync/mutt_oauth2.py` (read-only, untouched). The 20032-byte file (upstream mutt-contrib script, Thunderbird's public Microsoft client ID pre-filled, no secret) is byte-identical in the target — verified by `diff` (exit 0) and matching md5 (`5bb430bf82704ead906cdcffe1e527a3`). It enforces mode `0600` on create and on every write, and prints one access token on stdout for mbsync's `PassCmd`; container-side token path stays `/config/tokens/<EMAIL>.json` (invoked by `sync.sh`) — no helper change needed or wanted. No content changes of any kind (no GPG-pipe restoration, no client-ID changes). The helper was **not** invoked (token-management script). Pre-flight `git status --porcelain` was empty, so work proceeded. Committed as `OC: Port mbsync mutt_oauth2.py token helper (enforces 0600 token files)` (1 file changed, 460 insertions, mode 100644) and pushed to `origin/feat/mbsync-docker-port`.

## Files

| File | Action | Why |
|---|---|---|
| `mbsync/mutt_oauth2.py` (in `/workspace/Python/mail-keeper`) | create | Verbatim port of the OAuth2 token helper — the only file that ever writes the refresh-token file (always 0600, always under the external data dir after Task 10). |

## Build / Tests

- `cp /workspace/docker/mbsync/mutt_oauth2.py mbsync/mutt_oauth2.py`: PASS — copy exit 0, 20032 bytes, md5 `5bb430bf82704ead906cdcffe1e527a3` identical on both sides.
- `diff mbsync/mutt_oauth2.py /workspace/docker/mbsync/mutt_oauth2.py`: PASS — `DIFF_EXIT=0` (no output).
- `uv run python -m py_compile mbsync/mutt_oauth2.py && rm -rf mbsync/__pycache__`: PASS — `PYCOMPILE_EXIT=0`; `mbsync/__pycache__` confirmed absent afterwards (`ls: cannot access 'mbsync/__pycache__': No such file or directory`), so the tree stays clean.
- `git add` + `git commit` (`OC: Port mbsync mutt_oauth2.py token helper (enforces 0600 token files)`) + `git push`: PASS — pushed `bfaf18e..44c7af2` to `github.com:y2d2/mail-keeper.git` branch `feat/mbsync-docker-port`; branch is in sync with origin (no ahead/behind in `git status -sb`).
- Helper invocation: N/A — deliberately **not** run (token-management script; porting is byte-level and requires no execution).

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `diff mbsync/mutt_oauth2.py /workspace/docker/mbsync/mutt_oauth2.py` → exit 0. | PASS | `DIFF_EXIT=0`, zero output; md5 identical on both files. |
| 2. | Byte-compiles without side effects: `uv run python -m py_compile mbsync/mutt_oauth2.py && rm -rf mbsync/__pycache__` → exit 0 (the `rm -rf mbsync/__pycache__` removes the compile artifact so the tree stays clean). | PASS | `PYCOMPILE_EXIT=0`; `mbsync/__pycache__` removed and confirmed absent. |
| 3. | `git status --porcelain` → empty (no `__pycache__/` left behind); `git log --oneline -1` starts with `OC: Port mbsync mutt_oauth2.py`. | PASS | `git status --porcelain` produced no output; `git log --oneline -1` → `OC: Port mbsync mutt_oauth2.py token helper (enforces 0600 token files)` (commit message referenced per reporting rules). |

## Blockers

None.

## Next Steps

- Task 8+ of the 19-task plan as dispatched by `planner-enhanced` (e.g., remaining `mbsync/` file ports).
- Task 10 will move the host-side token directory to `MBSYNC_DATA_DIR` — no change to this helper is needed or wanted (container-side path stays `/config/tokens/<EMAIL>.json`).
