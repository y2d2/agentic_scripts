# mbsync Docker Integration into mail-keeper — Work Plan

**Purpose:** Integrate the mbsync docker mail-sync into the mail-keeper repo as code only; archive the old repo.

## Objective

The `mbsync` (isync) Docker mail-backup setup currently living at `/workspace/docker/mbsync` (repo `y2d2/docker_mbsync`) becomes part of the `mail-keeper` repo (`y2d2/mail-keeper`, submodule `repos/mail-keeper` in `agentic_scripts`): all docker code ships in a `mbsync/` subdirectory, and a setup script configures the container to use a backup folder **outside** the repo — the repo never adds or commits mail or token data. The currently working setup on this instance is left completely untouched; the new setup is installed and tested separately on the docker host. After the move is proven, the old `y2d2/docker_mbsync` GitHub repo is archived as a read-only tombstone. Success = a fresh docker host can build, authorize, sync, index and schedule the pipeline from the mail-keeper repo alone, with a clean `git status` and no secrets in git history.

## Context

- **Current working setup (untouched by this plan):** `/workspace/docker/mbsync` runs a one-shot docker pipeline — `mbsync -a` (OAuth2/XOAUTH2 to `outlook.office365.com:993`, token helper `mutt_oauth2.py`, token file `tokens/<EMAIL>.json`) then `notmuch new` (separate image pinned to notmuch 0.38.3) — driven by `sync.sh` / `install-cron.sh` (every-3-hours cron). It is **live**: the token was refreshed and the notmuch index updated 2026-12-14 05:00 UTC (verified: file mtimes + `sync-cron.log` tail). Consumers of the old path: the parent `agentic_scripts` mail-keeper workflow copy (code defaults + no `.env` override), the vault symlink `ARP_roadmap/mail/backup`, and the mbsync cron entry on the docker host.
- **mail-keeper repo state:** standalone repo spun out 2026-12-03, **pre-cutover** (no timer, no state; parent still runs its own copy — cutover checklist at `planning/archived/spin-out-mail-oc-todo/cutover_checklist.md`). Submodule `repos/mail-keeper` and the standalone clone `/workspace/Python/mail-keeper` are both at `main @ 8a47e49`, clean. Its reader-side defaults (`MAIL_INDEX_DB`, `MAIL_MAIL_ROOT`) point at the old `/workspace/docker/mbsync` paths (`src/mail_keeper/mail/mail_search.py`, `src/mail_keeper/workflows/mail_keeper.py`, `.env.example`).
- **Docker availability:** this planning session's container has **no** docker (no CLI, daemon, or socket — verified). All docker build/sync/authorize steps therefore target the **docker host** as an operator run (user decision).
- **Key verification (completed during planning, all clean):**
  - `docker_mbsync`: full history scan — the only token-ish path ever committed is `tokens/.gitkeep`; the string `refresh_token` occurs only in `mutt_oauth2.py` (helper code), `planning/mbsync-docker/reference/mutt_oauth2.py.example` (upstream example) and one planning doc. No token JSON in any commit.
  - `mail-keeper` and `agentic_scripts`: zero tracked or historically-added files matching token/secret/key/credential patterns; no `refresh_token` in HEAD.
  - Live token `tokens/yuri.durodie@vub.be.json` (0600, root) exists on disk only, untracked and git-ignored.
- **mbsync repo git state:** branch `feat/notmuch-index-and-cron` fully pushed; `master` has one unpushed commit (`f8141a3`), verified to be already contained in the pushed feature branch (it appears in `git log origin/master..HEAD`).
- **Design constraint (user, 2026-12-14):** "code only … a script should be made to set up the container that also includes to point to a backup folder outside the repo. The repo should never add and commit the data." and "we will not deploy on this instance anymore so do not change the current working setup. Only create a new setup that we will test separately."

## Functional Tasks

### Task 1: Port the mbsync docker setup into the mail-keeper repo (code only)
- **Goal:** A fresh clone of `y2d2/mail-keeper` contains the complete docker pipeline in a `mbsync/` subdirectory: `Dockerfile` (isync + XOAUTH2 SASL plugin), `Dockerfile.notmuch` (indexer), `docker-compose.yml`, `sync.sh`, `install-cron.sh`, `isyncrc`, `mutt_oauth2.py`, `notmuch-config`, `.dockerignore`, and an adapted README section. No data, no planning artifacts.
- **Why this approach:**
  - **[Decision: Code-only port, data excluded]** Value = runtime files only because the user requires the repo to never add or commit data, and the new setup must be independent of this instance's live tree → user instruction (Context)
  - **[Decision: `mbsync/` subdirectory]** Choice between `mbsync/` subdir vs top-level files → picked subdir because it keeps the repo's Python layout (`src/`, `config/`, `scripts/`, `systemd/`) intact and makes the docker setup a portable, self-contained unit → own analysis
  - **[Decision: Exclude `planning/` artifacts]** The old repo's `planning/` folder holds process documents of the original build, not runtime code; it stays in the old repo's history → own analysis
  - **[Decision: Ship `isyncrc` with the configured account block]** Value = keep the real address (already committed in `docker_mbsync` and present as `MAIL_OWNER_ADDRESS` default in the mail-keeper repo) because the address is configuration, not a secret, and `sync.sh`'s `<EMAIL>`-placeholder guard stays meaningful → own analysis
  - **[Decision: Preserve the version-pinned indexer]** `Dockerfile.notmuch` stays `FROM ubuntu:24.04` (notmuch 0.38.3) because the Xapian index format must match the reader side → [Dockerfile.notmuch header comment](/workspace/docker/mbsync/Dockerfile.notmuch), [old README "Version pinning"](/workspace/docker/mbsync/README.md)
- **Acceptance criteria:** A fresh clone of `y2d2/mail-keeper` contains all listed files under `mbsync/`; every shell script passes `bash -n`; the commit adds no file under `tokens/`, `backup/` or `notmuch/` other than `.gitkeep` placeholders; submodule pointer in `agentic_scripts` is updated and pushed.
- **Confidence:** high — every source file was read locally and verified during planning.

### Task 2: Parameterize the data location (outside the repo)
- **Goal:** All host-side data (OAuth tokens, Maildir backup, notmuch index) resolves from one configurable location outside the repo — `MBSYNC_DATA_DIR`, defaulting to `~/mail-backup` with subdirs `tokens/`, `backup/`, `notmuch/` — and the mail-keeper workflow's reader-side defaults plus `.env.example` follow the same layout.
- **Why this approach:**
  - **[Decision: Single `MBSYNC_DATA_DIR` knob]** Value = one env var (plus a setup-script argument) because `sync.sh` already centralizes every host mount in one place (`run_container` + `index`, verified locally) — redirecting the three data mounts from `SCRIPT_DIR` to `DATA_DIR` is the minimal, single-source change; `docker-compose.yml` picks up the same variable → own analysis of `sync.sh`/`docker-compose.yml`
  - **[Decision: Reader defaults follow the new layout]** Value = workflow `MAIL_INDEX_DB`/`MAIL_MAIL_ROOT` defaults and `.env.example` point at the new external layout because a fresh deployment must work without hand-written overrides, while this instance's live system (parent copy + `/workspace/docker/mbsync`) keeps its own code and paths untouched → user instruction + local verification of both repos
  - **[Decision: `.gitignore` hardening]** Value = ignore `mbsync/{tokens,backup,notmuch}/` (data-style paths) in the mail-keeper repo as defense in depth because the "never commit data" requirement must survive a careless `git add` → user instruction
- **Acceptance criteria:** With `MBSYNC_DATA_DIR` set (or defaulted), a full sync run reads and writes only `<DATA_DIR>/{tokens,backup,notmuch}`; afterwards `git status --porcelain` in the mail-keeper checkout is empty and `git ls-files` shows no data paths; the mail-keeper workflow's precheck/canary passes against the index under the new location on the docker host.
- **Confidence:** high — mount surface verified by reading `sync.sh` and `docker-compose.yml`; no other host-side path references exist in the ported files.

### Task 3: Setup script for a fresh environment
- **Goal:** `mbsync/setup.sh` prepares a fresh docker host in one idempotent run: preflight (docker CLI + daemon reachable, `crontab` present), create the `MBSYNC_DATA_DIR` tree, build both images (`mbsync-m365`, `mbsync-notmuch`), install the every-3-hours cron entry (marker-based replacement of any previous mbsync entry), and print the one-time authorize command for the user.
- **Why this approach:**
  - **[Decision: Standalone `mbsync/setup.sh`, not folded into the repo's `scripts/setup.sh`]** Choice between shared vs standalone script → picked standalone because the repo's setup is the Python workflow runtime (venv, `.env`, agent checks, timer) for the workflow host, while the mbsync setup provisions a docker host — different concerns, different machines, independently re-runnable → own analysis
  - **[Decision: Idempotent marker-based cron]** Value = reuse the existing `# mbsync-cron` marker + replace-previous pattern because it is proven in the current setup and safe under container restarts → [install-cron.sh](/workspace/docker/mbsync/install-cron.sh)
  - **[Decision: Setup does not perform authorization]** Value = setup prints the authorize command instead of running it because authorization is a one-time browser device-code step requiring the user's presence (URL + code entry) → [old README quick start step 3](/workspace/docker/mbsync/README.md)
- **Acceptance criteria:** On a fresh docker host, one invocation of `bash mbsync/setup.sh [DATA_DIR]` leaves both images built, the data tree created, and the cron entry installed (verified via `crontab -l`); a second invocation changes nothing (idempotent report) and writes nothing into the repo tree.
- **Confidence:** medium — raising to high requires the docker host's concrete layout (docker version, compose plugin presence — covered by `sync.sh`'s plain-docker path, `$HOME` location) confirmed during the install run.

### Task 4: Key-hygiene guardrail for the new repo
- **Goal:** OAuth refresh tokens and mail data are structurally and procedurally excluded from the mail-keeper repo: ignore rules in place, a pre-push verification step in the install run, and the verification evidence recorded.
- **Why this approach:**
  - **[Decision: Pre-push `git ls-files` check as part of the install run]** Value = run `git ls-files` and confirm only `.gitkeep` placeholders appear under `tokens/`/`backup/`/`notmuch/`, plus a clean `git status --porcelain`, before pushing the port → cheapest adequate verification route, same method used during planning (verified clean on all three repos)
  - **[Decision: Tokens created only in `MBSYNC_DATA_DIR`]** Value = the authorize step writes its token file inside the external data dir (helper already writes 0600) and nothing copies it into the repo because the repo's mount surface contains no in-repo token path after Task 2 → [old README "Security notes"](/workspace/docker/mbsync/README.md), local read of `mutt_oauth2.py`
- **Acceptance criteria:** After the full install + first sync on the docker host: `git status --porcelain` empty; `git ls-files` contains no `tokens/*.json` or mail-data path; `tokens/<EMAIL>.json` exists only under `MBSYNC_DATA_DIR` with mode 0600; the verification output is quoted in the install run's result report.
- **Confidence:** high — the same verification already ran against `docker_mbsync`, `mail-keeper` and `agentic_scripts` during planning (all clean; see Context).

### Task 5: Install and verify the new setup on the docker host (operator run)
- **Goal:** The new setup works end-to-end on the docker host, tested separately from this instance: setup → one-time authorize → folder check → first full sync → notmuch index → cron verification, producing a queryable index over the new Maildir mirror.
- **Why this approach:**
  - **[Decision: Separate test deployment, old setup untouched]** Value = the new setup runs against its own data tree on the docker host because the user requires the current working setup to keep running unchanged until the new one is proven → user instruction
  - **[Decision: Reuse existing `sync.sh` subcommands for verification]** Value = `authorize` → `check` (`mbsync -l`) → `sync` (mbsync + `notmuch new`) because they already implement the exact verification sequence with early-failure guards (placeholder check, docker preflight, store-root creation) → [sync.sh](/workspace/docker/mbsync/sync.sh)
  - **[Decision: Index verification via message-count comparison]** Value = `notmuch count` on the new index compared against the disk message count with the workflow's existing 100-message staleness tolerance because it is the same canary logic the mail-keeper workflow already applies → [old README "Search index"](/workspace/docker/mbsync/README.md), local read of the canary design in the mail-keeper repo README
- **Acceptance criteria:** `check` lists the remote folders matching `isyncrc` patterns; first `sync` completes without auth errors; `notmuch count` in the new index equals the on-disk message count within tolerance; the cron entry fires on schedule and appends to its log; `mail-search` (or an equivalent notmuch query) returns blocks from the new index; the repo checkout stays clean.
- **Confidence:** medium — raising to high requires the docker-host specifics (docker availability verified, reader-side notmuch 0.38.3 parity, user present for the device-code step) confirmed during the run.

### Task 6: Retire the old GitHub repo
- **Goal:** `y2d2/docker_mbsync` is safely archived: the one unpushed `master` commit is pushed, the repo is archived on GitHub with a note pointing at the new home in `y2d2/mail-keeper`, and this instance's local working setup (clone, data, cron) is byte-for-byte untouched.
- **Why this approach:**
  - **[Decision: Archive, not delete]** Value = GitHub archive (read-only tombstone) because history stays reachable and accidental future development in the old repo is prevented while nothing is destroyed → [GitHub repo settings](https://docs.github.com/en/repositories/creating-managing-archives-and-tarballs) — own analysis of trade-offs
  - **[Decision: Push `master` before archiving]** Value = push the single unpushed commit (`f8141a3`) because archiving must not lose work; verified during planning that the commit is already contained in the pushed `feat/notmuch-index-and-cron` branch, so no merge work is needed → local verification (`git log origin/master..HEAD`)
  - **[Decision: Local working setup stays untouched]** Value = the local clone, its data and its cron entry on this instance are not modified because the user requires the current setup to keep working; the remote archive state is independent of the local clone → user instruction
- **Acceptance criteria:** `git log origin/master..master` is empty after the push; the GitHub repo shows as archived with a note naming `y2d2/mail-keeper` as the new home; `git status` in `/workspace/docker/mbsync` is unchanged (clean), its crontab entry still present, and the next scheduled sync lands normally.
- **Confidence:** high — the local half is fully verifiable from this session; the archive action itself happens on GitHub during the operator run.

## Alternatives Considered

1. **Move data + code into the mail-keeper repo** — Rejected: user requires the repo to never hold data and a new setup independent of this instance's live tree (Q1/Q4 answers, 2026-12-14).
2. **Keep data at `/workspace/docker/mbsync`, point the new repo's code at it** — Rejected: the "new setup" would then depend on the old instance's live tree, defeating the separately-tested deployment.
3. **Make `docker_mbsync` a git submodule of mail-keeper** — Rejected: two repos for one pipeline; the user asked for the docker to be integrated *into* mail-keeper, i.e. code inside the repo.
4. **Fold the mbsync setup into the repo's `scripts/setup.sh`** — Rejected: different concerns and hosts (Python workflow runtime vs docker provisioning); standalone keeps both re-runnable independently (see Task 3 decision).
5. **Update every old-path consumer now (parent defaults, vault symlink, docker-host cron)** — Rejected: the user will not deploy on this instance anymore and the current working setup must not change; the new setup is self-contained instead.

## Notes

- **[Assumption]** The docker host has Docker Engine (CLI + daemon); Docker Compose v2 is optional — `sync.sh` covers the plain-docker path with preflight errors ([sync.sh](/workspace/docker/mbsync/sync.sh)).
- **[Assumption]** The reader side of the new deployment (wherever the mail-keeper agent queries the index) runs notmuch 0.38.3 to match the pinned indexer image; otherwise the Xapian index format mismatches — documented coupling, "change both together" ([old README "Version pinning"](/workspace/docker/mbsync/README.md)).
- **[Risk]** Authorization is a one-time browser device-code step requiring the user's presence on the docker host; consumer-account refresh tokens die after ~90 days of inactivity, requiring a re-authorize ([old README "Troubleshooting"](/workspace/docker/mbsync/README.md)).
- **[Risk]** Old and new setups run in parallel on different hosts until the user decides to cut over — intentional; independent data trees, no cross-interference. Cutover of the *workflow* (parent → standalone mail-keeper) remains the separate deferred operator run per the archived cutover checklist.
- **[Note]** Default data location `~/mail-backup` is a convention for the new environments; the setup script accepts an explicit directory argument so the docker host can use its own layout.
- **[Note]** The email address in `isyncrc` is configuration (already present in both repos' committed config); the only secret in the system is the refresh token file, which per Task 2/4 exists only under `MBSYNC_DATA_DIR`.
