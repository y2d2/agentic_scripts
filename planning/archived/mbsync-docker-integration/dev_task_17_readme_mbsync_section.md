# dev Output — Task: README mbsync section

**Task:** #17    **Session:** ses_d88da0757ffer7BhdLYpdS1l5j    **Date:** 2026-12-15
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication

## Summary

Documented the final mbsync-pipeline state in `README.md` of `/workspace/Python/mail-keeper`
(branch `feat/mbsync-docker-port`, tree was clean at start). Two changes, both in `README.md`:

1. **Env table** — `MAIL_INDEX_DB` default → `~/mail-backup/notmuch`, `MAIL_MAIL_ROOT`
   default → `~/mail-backup/backup`, each with the note "Code default resolves `$HOME` at
   run time; follows the mbsync `MBSYNC_DATA_DIR` layout" (verified against the code:
   `mail_keeper.py` sets `_DEFAULT_INDEX_DB` / `_DEFAULT_MAIL_ROOT` from `Path.home()`).
2. **New `## Mail backup (mbsync pipeline)` section** (117 lines, within the 60–120 target)
   inserted before `## Smoke test`, adapted from the source README
   (`/workspace/docker/mbsync/README.md`, read-only, unmodified) rather than copied:
   - Intro: one-shot M365 OAuth2/XOAUTH2 IMAP → Maildir mirror + notmuch index,
     every-3-hours cron, code in repo / data outside.
   - **Files** — table of all 10 `mbsync/` files (`Dockerfile`, `Dockerfile.notmuch`,
     `docker-compose.yml`, `sync.sh`, `install-cron.sh`, `setup.sh`, `isyncrc`,
     `mutt_oauth2.py`, `notmuch-config`, `.dockerignore`), verified against the actual
     directory contents.
   - **Requirements** — Docker Engine + crontab, IMAP-enabled M365, TLS 993, compose
     optional (with the brief plain-`docker`/`sync.sh` equivalence note).
   - **Quick start** — fresh-clone flow `bash mbsync/setup.sh [DATA_DIR]` →
     `./sync.sh authorize` → `./sync.sh check` → `./sync.sh sync`; authorize is the only
     browser (device-code) step and `setup.sh` prints the command; no "edit isyncrc" step
     (shipped account block pre-configured for `yuri.durodie@vub.be`; multi-account users
     duplicate the block).
   - **Data location** — `MBSYNC_DATA_DIR` (default `~/mail-backup`) as the single
     data-location knob (`tokens/` `backup/` `notmuch/`), repo holds code only,
     `.gitignore` defense-in-depth rules, reader side reads the same layout.
   - **Version pinning** — indexer `ubuntu:24.04` (notmuch 0.38.3) to match the reader;
     change both together.
   - **Security notes** — long-lived refresh token written 0600, lives only under
     `<DATA_DIR>/tokens/`; no at-rest encryption by default (GPG = upstream pipes, at own
     risk); Thunderbird public client ID (trimmed to one bullet); ~90-day re-authorize.
   - **Troubleshooting** — trimmed from 7 bullets to 4 (auth failed → re-authorize;
     placeholder-guard message; slow first sync by design; case/locale-sensitive folders).

No references to the old repo path remain anywhere in the README. Committed with the
planned message and pushed to `feat/mbsync-docker-port` (referenced by message:
"OC: Document the mbsync pipeline in the README (code in repo, data in MBSYNC_DATA_DIR)").

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/Python/mail-keeper/README.md` | modify | Env-table defaults updated to the `~/mail-backup/…` layout; new `## Mail backup (mbsync pipeline)` section (117 lines) documenting the ported pipeline (quick start via `setup.sh`, `MBSYNC_DATA_DIR`, pinning, security, troubleshooting). |
| `/workspace/docker/mbsync/README.md` | read-only (source) | Adaptation source — read, never modified. |
| `/workspace/Python/mail-keeper/mbsync/*` (10 files), `src/mail_keeper/workflows/mail_keeper.py`, `.env.example`, `.gitignore` | read-only (verification) | Facts in the section verified against the actual final state (setup/sync flow, data layout, code defaults, guardrails). |

## Build / Tests

- `uv run pytest -q` (regression check, baseline 179): **PASS** — `179 passed in 29.63s`
- Git house rules: commit `OC: Document the mbsync pipeline in the README (code in repo,
  data in MBSYNC_DATA_DIR)` + push to `feat/mbsync-docker-port`: **PASS** — no
  rebase/amend/reset/clean used; tree clean at start and after.

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `grep -q '^## Mail backup (mbsync pipeline)' README.md` → matches. | PASS | `216:## Mail backup (mbsync pipeline)` |
| 2. | `grep -q 'MBSYNC_DATA_DIR' README.md` and `grep -q 'mbsync/setup.sh' README.md` → both match. | PASS | `MBSYNC_DATA_DIR`: 8 matches; `mbsync/setup.sh`: `264:bash mbsync/setup.sh …` |
| 3. | `! grep -q 'docker/mbsync' README.md` → no old-path reference remains. | PASS | `grep -n 'docker/mbsync' README.md` → no output, exit 1 (the only two old references were the env-table rows, both rewritten) |
| 4. | The env table shows the new defaults: `grep -n 'mail-backup/notmuch\|mail-backup/backup' README.md` → ≥ 2 matches. | PASS | 4 matches: `103` (`~/mail-backup/notmuch`), `104` (`~/mail-backup/backup`), `292` (`~/mail-backup/notmuch`), `293` (`~/mail-backup/backup`) |
| 5. | Full suite green: `uv run pytest -q`; `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Document the mbsync pipeline`. | PASS | pytest tail: `179 passed in 29.63s` (baseline 179); `git status --porcelain` → empty (exit 0); `git log --oneline -1` → `1e49ac5 OC: Document the mbsync pipeline in the README (code in repo, data in MBSYNC_DATA_DIR)` |

Additional plan note (final section line count): the new section spans lines 216–332 of
the updated README = **117 lines** (target 60–120).

## Blockers

None.

## Next Steps

- Task 18/19 of the plan is next (orchestrator-driven).
- Optional follow-up (out of scope, not done): none — the old `/workspace/docker/mbsync`
  repo is now fully superseded for documentation purposes; its decommissioning, if
  desired, belongs to a later operator decision.
