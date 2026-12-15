# Work Plan: mbsync docker integration into mail-keeper (orchestration)

**Purpose:** Task-level orchestration of the high-level plan (`mbsync_docker_integration_plan.md`): port the mbsync docker mail-backup pipeline into `y2d2/mail-keeper` as code only, parameterize the data location outside the repo, add a fresh-host setup script, merge to `main`, and retire the old repo — with the docker-host install/verification left as an operator run.

## Objective

A fresh clone of `y2d2/mail-keeper` contains the complete one-shot mbsync (isync) M365 mail-backup pipeline in a `mbsync/` subdirectory — code only, no tokens/mail/index — and every host-side data path (OAuth tokens, Maildir backup, notmuch index) resolves from one knob, `MBSYNC_DATA_DIR` (default `~/mail-backup`), which the workflow's reader-side defaults and `.env.example` follow. A one-shot, idempotent `mbsync/setup.sh` provisions a fresh docker host (preflight, data tree, images, every-3-hours cron, printed authorize command). Success: the old `y2d2/docker_mbsync` repo can be archived as a read-only tombstone after the operator verifies the new setup end-to-end, with a clean `git status` and no data ever committed to the new repo.

## Context (verified 2026-12-14 during planning)

- **Port source (READ-ONLY, never modify):** `/workspace/docker/mbsync` — branch `feat/notmuch-index-and-cron` @ `5c575d5`, clean; `master` has one unpushed commit `f8141a3`, verified contained in the pushed feature branch (`git merge-base --is-ancestor`). Tracked files: 10 runtime files + `planning/` docs + `tokens/.gitkeep`, `backup/.gitkeep`, `notmuch/.gitkeep`. No token JSON ever committed.
- **Target repo:** `/workspace/Python/mail-keeper` — standalone clone of `github.com:y2d2/mail-keeper`, `main @ 8a47e49`, clean; `.venv` present, `uv 0.12.5` available. Chosen as the working tree because the spin-out cutover checklist designates `/workspace/Python/mail-keeper` as the future deployment target; the parent submodule `repos/mail-keeper` (same repo) is bumped in Task 18.
- **This instance has NO docker** (no CLI/daemon/socket) — all docker behavior is verified on the docker host by the operator (O1). Local tests are static: `diff`, `bash -n`, `py_compile`, `pytest`, `git check-ignore`.
- **Compose interpolation:** `${MBSYNC_DATA_DIR:-$HOME/mail-backup}` in `docker-compose.yml` is valid — compose spec `12-interpolation.md` explicitly supports nested defaults (`${VARIABLE:-${FOO}}`) and `$HOME` shorthand (verified against the spec 2026-12-14).
- **Old-path consumers in the new repo** (to be updated): `README.md` env table, `.env.example`, `src/mail_keeper/mail/mail_search.py` (`_DEFAULT_MAIL_ROOT`, line 84), `src/mail_keeper/workflows/mail_keeper.py` (`_DEFAULT_INDEX_DB`/`_DEFAULT_MAIL_ROOT`, lines 115–116 + docstring lines 39–40). The hermetic test suite never relies on these defaults (every test monkeypatches `MAIL_INDEX_DB`/`MAIL_MAIL_ROOT` to tmp paths) — verified by grep.
- **Git house rules (skill: git-workflow):** `OC:` commit prefix, feature branch, push after commit. Work happens on `feat/mbsync-docker-port` (created in Task 1, pushed `-u`), merged to `main` in Task 18.
- **Per-task loop:** dispatch → await child idle → read the result file → verify acceptance against the criteria below → dispatch next.

## Schedule (dependency-aware)

| Task(s) | Depends on | Schedule |
|---|---|---|
| 19 | — | **Parallel** with Task 1 (different repo: `/workspace/docker/mbsync`; no shared worktree) |
| 1 | — | Serial-chain start (creates + pushes the feature branch) |
| 2–9 | 1 | **Consecutive** — same worktree; git index/commit contention otherwise |
| 10 | 4 | **Consecutive** — edits the file Task 4 created |
| 11 | 3 | **Consecutive** — edits the file Task 3 created |
| 12 | 1 | **Consecutive** — same worktree |
| 13–15 | 1 | **Consecutive** — independent files, same worktree |
| 16 | 4, 5, 6 | **Consecutive** — `setup.sh` invokes `install-cron.sh`/`sync.sh` and reads `isyncrc` |
| 17 | 13, 14, 15, 16 | **Consecutive** — documents the final state (env defaults + setup.sh) |
| 18 | 1–17 | **Consecutive** — merge + key-hygiene + submodule bump |
| O1 | 18 | **Operator run** (user, docker host) — after Task 18 verified; `main` must contain the port |
| O2 | O1 | **User on GitHub** — archive `y2d2/docker_mbsync` only after O1 passes |

## Tasks

| # | File (one per task) | Title |
|---|---|---|
| 1 | `mbsync/Dockerfile` (create) | Port isync Dockerfile |
| 2 | `mbsync/Dockerfile.notmuch` (create) | Port pinned notmuch indexer Dockerfile |
| 3 | `mbsync/docker-compose.yml` (create) | Port compose file |
| 4 | `mbsync/sync.sh` (create) | Port plain-docker driver |
| 5 | `mbsync/install-cron.sh` (create) | Port marker-based cron installer |
| 6 | `mbsync/isyncrc` (create) | Port configured M365 account config |
| 7 | `mbsync/mutt_oauth2.py` (create) | Port OAuth2 token helper |
| 8 | `mbsync/notmuch-config` (create) | Port indexer notmuch config |
| 9 | `mbsync/.dockerignore` (create) | Port dockerignore |
| 10 | `mbsync/sync.sh` (modify) | Parameterize `MBSYNC_DATA_DIR` |
| 11 | `mbsync/docker-compose.yml` (modify) | Parameterize `MBSYNC_DATA_DIR` |
| 12 | `.gitignore` (modify) | Ignore mbsync data paths |
| 13 | `src/mail_keeper/mail/mail_search.py` (modify) | Mail-root default → new layout |
| 14 | `src/mail_keeper/workflows/mail_keeper.py` (modify) | Index/mail-root defaults → new layout |
| 15 | `.env.example` (modify) | Data-layout defaults |
| 16 | `mbsync/setup.sh` (create) | Fresh-host provisioning script |
| 17 | `README.md` (modify) | mbsync section + env table |
| 18 | (git ops, no file change) | Merge to main + key-hygiene + bump parent submodule |
| 19 | (git ops, old repo) | Push old repo's unpushed `master` |

Per-task specs (self-contained; the sub-agent reads only its own file): `work_plan_task_<NN>_<slug>.md` in this folder.

## Operator runs (user)

### O1 — Install & verify the new setup on the docker host (plan Task 5)

Requires the user's presence for the one-time browser device-code step. On the docker host:

```bash
git clone git@github.com:y2d2/mail-keeper.git && cd mail-keeper     # fresh clone of main
bash mbsync/setup.sh [DATA_DIR]        # default: ~/mail-backup; prints preflight, builds images, installs cron
bash mbsync/sync.sh authorize yuri.durodie@vub.be    # open printed URL, enter code, approve
bash mbsync/sync.sh check yuri.durodie@vub.be        # mbsync -l: remote folders vs isyncrc Patterns
bash mbsync/sync.sh sync                               # first full sync + notmuch index
```

Verification to paste back (acceptance of plan Task 5 + Task 4):
1. `crontab -l | grep -F '# mbsync-cron'` → entry present; wait for the next `0 */3 * * *` slot → `tail mbsync/sync-cron.log` shows the run appended.
2. Index vs disk count within the workflow's 100-message tolerance:
   `docker run --rm --entrypoint notmuch -v "$DATA_DIR/notmuch:/notmuch" -v "$DATA_DIR/backup:/backup:ro" -e NOTMUCH_CONFIG=/root/.notmuch-config mbsync-notmuch:latest count`
   vs `find "$DATA_DIR/backup" -type f ! -name '.*' | wc -l`.
3. Token: `stat -c '%a' "$DATA_DIR/tokens/yuri.durodie@vub.be.json"` → `600`; the file exists ONLY under `$DATA_DIR` (not in the clone).
4. `git status --porcelain` in the clone → empty; `git ls-files | grep -E '(^|/)(tokens|backup|notmuch)/'` → no matches.
5. Reader side (if the workflow runs on this host): notmuch 0.38.3 parity, then `MAIL_INDEX_DB=$DATA_DIR/notmuch MAIL_MAIL_ROOT=$DATA_DIR/backup` (or the new code defaults, same layout) → `mail-search` query returns blocks from the new index.
6. `bash mbsync/setup.sh` a second time → idempotent report (images present → skipped; cron replaced; nothing new written into the repo tree).

### O2 — Retire the old GitHub repo (plan Task 6, after O1 passes)

`y2d2/docker_mbsync` → Settings → General → **Archive this repository** with a note: *"Code moved to `y2d2/mail-keeper` (`mbsync/` subdirectory) — this repo is a read-only tombstone."*
Precondition already met by Task 19: `git log origin/master..master` empty (no unpushed work at archive time). The local working setup on this instance (`/workspace/docker/mbsync` clone, data, docker-host cron) is untouched by everything above by construction (Tasks 1–18 never write to it; Task 19 pushes only).

## Out of Scope

- `/workspace/docker/mbsync` working tree, its data, and the mbsync cron entry on the docker host — byte-for-byte untouched (user decision).
- The parent `agentic_scripts` in-tree workflow copy (its own defaults keep pointing at the old paths until the deferred cutover).
- The `ARP_roadmap/mail/backup` vault symlink; the workflow cutover (deferred operator run per the archived cutover checklist).
- The GitHub archive action itself (user, O2).
- Test docstrings in the new repo that mention `/workspace/docker/mbsync` (`tests/test_mail_{reader,canary,search}.py`) — they describe the currently live instance and stay as-is.
- Docker Compose v2 as a requirement — `sync.sh` covers plain docker; compose is the optional path.

## Notes

- **[Assumption]** The docker host has Docker Engine (CLI + daemon) and `crontab` — `setup.sh`'s preflight fails fast with actionable errors if not (plan Notes).
- **[Assumption]** The reader side of the new deployment runs notmuch 0.38.3 (Xapian format parity with the pinned indexer image) — documented coupling in the ported `Dockerfile.notmuch` + README.
- **[Assumption]** The docker host deployment runs as one consistent user; `$HOME`-based defaults (`$HOME/mail-backup`, `Path.home()`) keep shell side and Python side aligned for any user.
- **[Decision]** Work in the standalone clone `/workspace/Python/mail-keeper` (cutover-checklist deployment target), then bump the parent submodule — both trees were at `8a47e49`; the submodule pointer advance is an acceptance criterion of the high-level plan.
- **[Decision]** No in-repo `tokens/`/`backup/`/`notmuch/` dirs or `.gitkeep` placeholders are created: the high-level plan's acceptance criterion ("no file under tokens/backup/notmuch other than `.gitkeep`") is satisfied by having zero such files, and the `.gitignore` guards (Task 12) cover a careless `git add`. Data lives exclusively under `MBSYNC_DATA_DIR`.
- **[Decision]** `mbsync/sync-cron.log` is written inside the repo dir by the ported `install-cron.sh` (parity with the proven old setup) and is gitignored (Task 12) — never committed; the "repo never commits data" rule is about git, and the file is untracked.
- **[Risk]** First full sync is slow by design (`PipelineDepth 1`, no pipelining) — expected, not a failure.
- **[Risk]** Consumer-account refresh tokens die after ~90 days of inactivity → re-run `./sync.sh authorize <EMAIL>` (documented in ported README + setup.sh output).
- **[Risk]** Parallel old/new setups on different hosts until the user cuts over — intentional; independent data trees.
- **[Note]** The email address in `isyncrc` is configuration (already committed in both repos); the only secret is the refresh-token file, which exists only under `MBSYNC_DATA_DIR`.
- **[Known quirk, parity kept (dev finding, Task 10, 2026-12-14)]** `sync.sh`'s `usage()` runs `sed … "$0"` after `cd "$SCRIPT_DIR"`, so invoking `help` (or an unknown subcommand) with a *relative* path from outside `mbsync/` (e.g. `bash mbsync/sync.sh help` from the repo root) fails with a sed error (exit 2). Verified byte-for-byte identical in the live original (`/workspace/docker/mbsync/sync.sh` exits 2 in the same form; absolute paths and in-dir invocations work in both). Kept as-is: the port must stay faithful to the proven live setup, and every runbook/cron invocation path (in-dir, absolute, `sync`/`authorize`/`check` subcommands) is unaffected. Optional hardening (capture the script path before the `cd`) may be requested later as a follow-up.

## Result files

| Task | Expected result |
|---|---|
| 1–19 | `dev_task_<NN>_<slug>.md` in this folder (same slugs as the `work_plan_task_*` files) |
| O1, O2 | operator evidence pasted into chat / recorded in `operator_run_o1.md` (planner-written summary after O1) |

## Run status (dev run complete — 2026-12-15)

All 19 dev tasks dispatched, executed and verified (result files present; every acceptance criterion confirmed by the orchestrator against the actual repos, several re-checked independently):

| # | Task | Result |
|---|---|---|
| 1–9 | Verbatim ports into `mbsync/` | ✅ diff-identical, syntax/exec checks pass |
| 10 | `sync.sh` → `MBSYNC_DATA_DIR` | ✅ (known quirk: relative-path `help` from outside `mbsync/` — pre-existing in the live original, parity kept) |
| 11 | `docker-compose.yml` → same variable | ✅ 4 data volumes, code mounts intact, YAML OK |
| 12 | `.gitignore` guardrails | ✅ 5/5 hypothetical data paths ignored |
| 13–15 | Reader defaults + `.env.example` | ✅ `~/mail-backup/{notmuch,backup}`; hermetic suite 179 passed after each change |
| 16 | `setup.sh` | ✅ graceful-failure path verified (exit 1, no side effects); docker-host path pending O1 |
| 17 | README section + env table | ✅ no `docker/mbsync` reference remains |
| 18 | Merge + key-hygiene + submodule bump | ✅ `origin/main` of `y2d2/mail-keeper` = `fe333be63cdd3dca4054e03603bddcde5358840d` (merge of 17 commits; parents `8a47e49` + `1e49ac5`); empty `git status`; `NO-DATA-PATHS-TRACKED`; 10 tracked `mbsync/` files (9 ported + `setup.sh` — the plan's "11" was an off-by-one counting the README, which is not under `mbsync/`); parent gitlink bumped `8a47e49 → fe333be` on `feature/roadmap-dev-workflow`, pushed (`598a0d7`) |
| 19 | Old repo `master` push | ✅ `d5822c7..f8141a3 master -> master`; `origin/master..master` empty; live working setup byte-for-byte untouched (still on `feat/notmuch-index-and-cron` @ `5c575d5`) |

**Pending (operator/user — this instance has no docker):**
- **O1** — install + verify on the docker host (runbook above). Prerequisite for O2 and for the plan's success criterion.
- **O2** — archive `y2d2/docker_mbsync` on GitHub with the tombstone note (only after O1 passes; `master` is already pushed, so archiving loses nothing).
- Optional: delete the remote `origin/feat/mbsync-docker-port` in `y2d2/mail-keeper` (tip `1e49ac5`, fully merged into `main`) whenever desired.
