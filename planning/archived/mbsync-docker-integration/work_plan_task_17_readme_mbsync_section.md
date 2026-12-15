# Task Plan: README mbsync section (task 17/19)

**Purpose:** Document the new pipeline in the mail-keeper README — a `## Mail backup (mbsync pipeline)` section adapted from the old repo's README, plus the env-table default updates that Tasks 13–15 made real (plan Task 1's "adapted README section" + consistency with the new defaults).

## Objective

`README.md` in `y2d2/mail-keeper` documents: how the mbsync pipeline works, its files, requirements, the quick start (`setup.sh` → `authorize` → `check` → `sync`), the data-location contract (`MBSYNC_DATA_DIR`, default `~/mail-backup`, repo holds code only), version pinning (notmuch 0.38.3 parity), and security notes (0600 refresh token under the data dir, ~90-day re-authorize). The `Environment variables` table shows the new defaults. No reference to `/workspace/docker/mbsync` remains in the README.

## Context

- **Target repo:** `/workspace/Python/mail-keeper`; branch `feat/mbsync-docker-port`. By now the pipeline (Tasks 1–16) is fully in place; document the FINAL state, including `setup.sh` and `MBSYNC_DATA_DIR`.
- **Adapt, don't copy wholesale**, from the source README `/workspace/docker/mbsync/README.md` (read it; READ-ONLY). Adaptations required:
  - Quick start = fresh-clone flow: `bash mbsync/setup.sh [DATA_DIR]` → `./sync.sh authorize <EMAIL>` → `./sync.sh check <EMAIL>` → `./sync.sh sync` (setup already installs the cron entry — the old README's manual "schedule it" step is folded into setup's report).
  - `isyncrc` ships pre-configured for `yuri.durodie@vub.be` (the old "edit isyncrc" step 1 becomes: "the shipped account block is pre-configured; for a different mailbox, duplicate the block per the multi-account note").
  - Data lives OUTSIDE the repo under `$MBSYNC_DATA_DIR` (default `~/mail-backup`) — tokens/, backup/, notmuch/ never enter the repo (gitignore guardrails in place).
  - Drop the old repo's `planning/`-era references; keep Thunderbird/client-ID/troubleshooting content concise (a trimmed subsection or short list is fine).
  - The compose path exists (ported + parameterized with the same variable) — keep the "Without Docker Compose" equivalence note brief.
- The env table (currently lines 103–104) must show the new defaults: `~/mail-backup/notmuch` and `~/mail-backup/backup` (note that the code defaults resolve `$HOME` at run time and follow `MBSYNC_DATA_DIR`).
- No test reads the README — the suite must simply stay green.
- Git house rules: `OC:` prefix, push after commit, no rebase/amend/reset/clean; if the tree is dirty, STOP and report.

## Tasks

### Task 17: Document the mbsync pipeline in `README.md`
- **Files:** `README.md` (modify)
- **Do:**
  1. Update the `Environment variables` table rows:
     - `MAIL_INDEX_DB` default → `~/mail-backup/notmuch` (add: "code default resolves `$HOME` at run time; follows the mbsync `MBSYNC_DATA_DIR` layout")
     - `MAIL_MAIL_ROOT` default → `~/mail-backup/backup` (same note)
  2. Insert a new `## Mail backup (mbsync pipeline)` section **before** `## Smoke test`, adapted from the source README. Suggested substructure (your prose, ~60–120 lines):
     - Intro: what it is (one-shot M365 OAuth2/XOAUTH2 IMAP → Maildir mirror + notmuch index, every-3-hours cron, code in this repo, data outside it).
     - **Files** — table of the `mbsync/` files (`Dockerfile`, `Dockerfile.notmuch`, `docker-compose.yml`, `sync.sh`, `install-cron.sh`, `isyncrc`, `mutt_oauth2.py`, `notmuch-config`, `.dockerignore`, `setup.sh`).
     - **Requirements** — Docker Engine (CLI + daemon) + `crontab`; M365/Outlook with IMAP enabled; outbound TLS 993; compose optional (`sync.sh` covers plain docker).
     - **Quick start** — the four commands above, one-liner each, with the note that authorize is the only browser step (device code) and setup prints it.
     - **Data location** — `MBSYNC_DATA_DIR` (default `~/mail-backup`) with `tokens/` `backup/` `notmuch/` under it; the repo holds code only; ignore-rule guardrails; the reader side of the workflow reads `<DATA_DIR>/notmuch` + `<DATA_DIR>/backup` (see the env table).
     - **Version pinning** — indexer image is `ubuntu:24.04` (notmuch 0.38.3) to match the reader side; change both together.
     - **Security notes** — refresh token is long-lived, written 0600, lives ONLY under `<DATA_DIR>/tokens/`; no encryption by default (GPG option = upstream pipes, at your own risk); re-authorize after ~90 days of inactivity.
     - **Troubleshooting** — trimmed bullets (auth failed → re-authorize; placeholder guard message; slow first sync by design; folder-name case/locale sensitivity).
  3. `git add README.md && git commit -m "OC: Document the mbsync pipeline in the README (code in repo, data in MBSYNC_DATA_DIR)" && git push`
- **Acceptance:**
  1. `grep -q '^## Mail backup (mbsync pipeline)' README.md` → matches.
  2. `grep -q 'MBSYNC_DATA_DIR' README.md` and `grep -q 'mbsync/setup.sh' README.md` → both match.
  3. `! grep -q 'docker/mbsync' README.md` → no old-path reference remains.
  4. The env table shows the new defaults: `grep -n 'mail-backup/notmuch\|mail-backup/backup' README.md` → ≥ 2 matches.
  5. Full suite green: `uv run pytest -q`; `git status --porcelain` → empty; `git log --oneline -1` starts with `OC: Document the mbsync pipeline`.

## Out of Scope

- Any non-README file; rewriting existing sections beyond the env table; marketing prose.

## Notes

- Result report → `/workspace/Python/agentic_scripts/planning/mbsync-docker-integration/dev_task_17_readme_mbsync_section.md` (standard format; quote grep outputs + pytest tail; include the section's final line count).
