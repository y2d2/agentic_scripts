# dev Output — Task: Port notmuch-config

**Task:** #8    **Session:** ses_d89e0a94effeSKB65pz9kLSpCU    **Date:** 2026-12-14

## Summary

Ported the indexer's notmuch configuration verbatim into the mail-keeper repo as `mbsync/notmuch-config`. Verified the repo was on `feat/mbsync-docker-port` with a clean tree (`git status --porcelain` empty) before starting. The file was copied with `cp` from the read-only port source `/workspace/docker/mbsync/notmuch-config` (no content changes of any kind — container paths `/notmuch` and `/backup` are untouched; Task 10/11 will only move host-side mount sources, not this file). The commit `OC: Port mbsync notmuch-config (index at /notmuch, mail_root /backup read-only)` was pushed to `feat/mbsync-docker-port`. All four acceptance criteria verified by re-running the plan's commands after the commit.

## Files

| File | Action | Why |
|---|---|---|
| `mbsync/notmuch-config` | create | Task 8 objective: byte-identical copy of the indexer's notmuch config (index at `/notmuch` rw, `mail_root=/backup` ro, `tags=unread` on new, dot-file ignore regex, `synchronize_flags=true`). |

## Build / Tests

- Static port check (no docker / notmuch on this machine — plan specifies static acceptance only):
  - `diff mbsync/notmuch-config /workspace/docker/mbsync/notmuch-config` — PASS (exit 0, no output)
  - `grep -c 'path=/notmuch' mbsync/notmuch-config` — PASS (output: `1`)
  - `grep -c 'mail_root=/backup' mbsync/notmuch-config` — PASS (output: `1`)
  - `git status --porcelain` after commit/push — PASS (empty)
  - `git log --oneline -1` — PASS (starts with `OC: Port mbsync notmuch-config`)
- Push: PASS (`git push` succeeded, `feat/mbsync-docker-port` updated on remote `github.com:y2d2/mail-keeper.git`)

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `diff mbsync/notmuch-config /workspace/docker/mbsync/notmuch-config` → exit 0. | PASS | Ran after commit; exit code 0, no diff output (byte-identical). |
| 2. | `grep -c 'path=/notmuch' mbsync/notmuch-config` → 1. | PASS | Output: `1`. |
| 3. | `grep -c 'mail_root=/backup' mbsync/notmuch-config` → 1. | PASS | Output: `1`. |
| 4. | `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Port mbsync notmuch-config`. | PASS | `git status --porcelain` produced no output; `git log --oneline -1` → `OC: Port mbsync notmuch-config (index at /notmuch, mail_root /backup read-only)` (commit referenced by message only, per house rules). |

## Blockers

None.

## Next Steps

- Task 10/11 (parameterize host-side mount sources for `/notmuch` and `/backup` in the compose files) can proceed; per the plan, no edit to `mbsync/notmuch-config` is needed or wanted as part of that work.
