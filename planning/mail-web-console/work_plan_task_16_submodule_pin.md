# Task Plan: Submodule pin bump (mail-keeper → web-console build)

**Purpose:** Task 16 of 16 in the mail-web-console work plan: point the dock's `mail-keeper` submodule pin at the pushed Lane-MK tip (the commit that contains the web package, image, and loop changes) so `./dock build` on the dock host builds `oc-mail-web`.

## Objective

In `/workspace/docker/opencode_dock` (branch `feat/mail-web-console`; Tasks 10–15 committed) update the `mail-keeper` gitlink to the tip of `origin/feat/web-console` (mail-keeper) and commit ONLY that gitlink.

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`, branch `feat/mail-web-console`. The working tree has one pre-existing dirty item — the `autonomous_task_overview` submodule checkout (` M`, user decision: leave as-is) — so you MUST `git add mail-keeper` by path (never `git add -A`/`-u`), and the commit must contain exactly one file: the gitlink.
- **Prerequisite (verify first — this task is dispatched only after Lane MK task 9 finished and pushed):** in `/workspace/Python/mail-keeper`: `git fetch origin` then `origin/feat/web-console` must exist and its tip must contain `src/mail_keeper/web/`, `docker/Dockerfile.web`, `tests/test_sync_loop_wake.sh` (spot-check with `git ls-tree -r <sha> --name-only | grep -E "web/|Dockerfile.web"`). Record that tip SHA in your result report.
- **Current pin:** the dock records `17fcac62aa32542a0e42cdb79a90cfadfefac88b` (verified: `git ls-tree HEAD mail-keeper`) — the old `feat/dock-integration` tip, now an ancestor of mail-keeper `main`.
- **Why not `origin/main` yet:** the web-console branch is not merged into mail-keeper `main` (operator O3 decides the merge; the dock's `./dock update` pins to `origin/main` and would otherwise silently move this pin). Pinning the exact branch tip is the precise, reviewable choice; the merge + re-pin is operator O3. (README §10b's source-branch line now says `main` per Task 14 — that describes the intended end state; your commit message states the exact pin so the delta is visible to reviewers.)
- **The dock's `mail-keeper/` checkout currently sits at `17fcac6`** (detached or on a branch — check `git -C mail-keeper status`): update it with `git -C mail-keeper fetch origin feat/web-console` + `git -C mail-keeper checkout -q <tip-sha>` (detached is fine — the superproject tracks the SHA, not a branch). Do NOT commit anything inside the submodule.
- **Commit:** `git add mail-keeper` (path-only), `git commit -m "OC: Pin mail-keeper to the web-console build (feat/web-console @ <short-sha>)"`, `git push`.

## Tasks

### Task 1: gitlink update + commit (no source file)
- **Do:** per the context: fetch, spot-check the tip content, checkout, `git add mail-keeper`, commit (exact message above), push.
- **Notes:** if `git -C mail-keeper status` shows the submodule checkout is dirty (it should not be — Lane MK pushed clean), STOP and report as a blocker; do not force.

## Acceptance

1. `git -C /workspace/docker/opencode_dock submodule status mail-keeper` shows the tip SHA (no `+` prefix — checkout matches the recorded pin).
2. `git -C /workspace/docker/opencode_dock show --stat HEAD` = exactly one file changed: `mail-keeper` (the gitlink); the commit message matches the template.
3. `git status --short` in the dock repo: ONLY the pre-existing ` M autonomous_task_overview` remains (plus nothing else).
4. `git ls-tree HEAD mail-keeper` records the tip SHA; `git -C mail-keeper rev-parse HEAD` == the tip SHA.
5. The pin's SHA is reachable on `origin/feat/web-console` (`git -C mail-keeper merge-base --is-ancestor <sha> origin/feat/web-console` → yes).

## Out of Scope
- Merging `feat/web-console` into mail-keeper `main` (operator O3), re-pinning to `main` afterwards (operator O3 / `./dock update`), any other gitlink (autotask stays ` M` by user decision).

## Notes
- This is the final Lane DK task; after it the orchestrator runs the final report (operator steps O1–O3) and the completion question.
- Result file: `planning/mail-web-console/dev_task_16_submodule_pin.md` (task number 16).
