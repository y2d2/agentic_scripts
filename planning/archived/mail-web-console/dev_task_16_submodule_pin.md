# dev Output — Task: Submodule pin bump (mail-keeper → web-console build)

**Task:** #16    **Session:** ses_d7b22046fffer6mPZ4HYlSNzEJ    **Date:** 2026-12-17    **Source Agent:** dev    **Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, git-workflow

## Summary

Updated the dock's `mail-keeper` gitlink in `/workspace/docker/opencode_dock` (branch `feat/mail-web-console`) to the pushed Lane-MK tip `af52e7c208ccfb803ce6c2cd266a211bd4617020` (= tip of `origin/feat/web-console`, matching the orchestrator's expected SHA exactly), committed **only** that gitlink, and pushed.

Steps performed:

1. **Prerequisite verified first** (in `/workspace/Python/mail-keeper`): `git fetch origin` → `origin/feat/web-console` exists, tip `af52e7c208ccfb803ce6c2cd266a211bd4617020` — identical to the expected tip. Tip content spot-check (extended the plan's grep pattern to also match `sync-loop` and `test_sync_loop_wake`, which the plan's pattern `web/|Dockerfile.web` would have missed) — all 4 required paths present at the tip: `docker/Dockerfile.web`, `docker/sync-loop.sh`, `src/mail_keeper/web/{__init__,api_read,api_write}.py` + `src/mail_keeper/web/static/{index.html,app.js}`, `tests/test_sync_loop_wake.sh`.
2. **Dock state verified**: branch `feat/mail-web-console`; local in sync with origin (0/0, no pull needed); working tree dirty only on the pre-existing ` M autonomous_task_overview` (left as-is); `mail-keeper` checkout clean (nothing to commit), detached.
3. **Forward-move check**: pre-task pin was `3c0ae82dfefa1ce22514c5a4ebc063a3ccc5b7b1` (detached). ⚠️ Context note: the plan's Context section stated the current pin as `17fcac62aa32542a0e42cdb79a90cfadfefac88b`, but the actual recorded pin was `3c0ae82...`. This is a stale context detail, not a discrepancy in requirements — no acceptance criterion depends on the old pin value, and `3c0ae82...` was verified as an **ancestor** of the tip (`merge-base --is-ancestor` → yes), so the pin bump is a forward move.
4. **Pin update**: `git -C mail-keeper fetch origin feat/web-console` (tip in the submodule clone also `af52e7c...`), `git -C mail-keeper checkout -q af52e7c...` (detached, clean), `git add mail-keeper` (path-only — never `git add -A`).
5. **Commit & push**: staged diff was exactly one file (`mail-keeper`, gitlink `3c0ae82` → `af52e7c`); committed with the exact template message `OC: Pin mail-keeper to the web-console build (feat/web-console @ af52e7c)` and pushed to `origin/feat/mail-web-console` (range `ece96ab..1431b22`; see `git log` for the full SHA). Nothing was committed inside the submodule; the `autonomous_task_overview` gitlink was untouched.

## Files

| File | Action | Why |
|---|---|---|
| `mail-keeper` (gitlink, in `/workspace/docker/opencode_dock`) | modify (pin bump `3c0ae82` → `af52e7c208ccfb803ce6c2cd266a211bd4617020`) | Point the dock's recorded submodule pin at the pushed Lane-MK tip so `./dock build` builds `oc-mail-web`; the only file in the commit |

## Build / Tests

- N/A — git-only task (no source files, no build, no test suite in scope).
- Git plumbing: `fetch` (mail-keeper, both clones) → PASS; `checkout -q <tip>` (detached) → PASS, working tree clean; `git add mail-keeper` (path-only) → staged exactly one file (gitlink) — verified via `git diff --cached --stat` before commit → PASS; `git commit` (exact template message) → PASS; `git push` → PASS (`ece96ab..1431b22 feat/mail-web-console -> feat/mail-web-console`).
- Prerequisite checks (branch existence, tip SHA match vs `git ls-remote`-verified expectation, tip file spot-check, forward-move ancestry) → all PASS, per Summary.

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `git -C /workspace/docker/opencode_dock submodule status mail-keeper` shows the tip SHA (no `+` prefix — checkout matches the recorded pin). | PASS | Output: ` af52e7c208ccfb803ce6c2cd266a211bd4617020 mail-keeper (remotes/origin/feat/web-console)` — leading space, no `+` |
| 2. | `git -C /workspace/docker/opencode_dock show --stat HEAD` = exactly one file changed: `mail-keeper` (the gitlink); the commit message matches the template. | PASS | `mail-keeper \| 2 +-`, `1 file changed, 1 insertion(+), 1 deletion(-)`; message: `OC: Pin mail-keeper to the web-console build (feat/web-console @ af52e7c)` (exact template) |
| 3. | `git status --short` in the dock repo: ONLY the pre-existing ` M autonomous_task_overview` remains (plus nothing else). | PASS | Output is exactly one line: ` M autonomous_task_overview` |
| 4. | `git ls-tree HEAD mail-keeper` records the tip SHA; `git -C mail-keeper rev-parse HEAD` == the tip SHA. | PASS | `160000 commit af52e7c208ccfb803ce6c2cd266a211bd4617020\tmail-keeper`; submodule `HEAD` = `af52e7c208ccfb803ce6c2cd266a211bd4617020` — equal |
| 5. | The pin's SHA is reachable on `origin/feat/web-console` (`git -C mail-keeper merge-base --is-ancestor <sha> origin/feat/web-console` → yes). | PASS | Exit 0 → yes (the pin *is* the branch tip, so reachability is trivially true; checked anyway as specified) |

## Blockers

None.

Notes for the record (not blockers): (a) the plan's Context stated the pre-task pin as `17fcac6...` while the actual recorded pin was `3c0ae82...` — verified as an ancestor of the tip, so the bump is a forward move and no criterion was affected; (b) the plan's spot-check grep pattern (`web/|Dockerfile.web`) does not match `docker/sync-loop.sh` or `tests/test_sync_loop_wake.sh`, so I extended the pattern (`sync-loop|test_sync_loop_wake`) — all 4 required paths confirmed present at the tip.

## Next Steps

This was the final task (16 of 16) of the mail-web-console work plan. All Lane MK (1–9) and Lane DK (10–16) results are in place. For the orchestrator:

- Produce the final report for the operator and ask the completion question (per the plan's Notes).
- Operator steps (verbatim from `work_plan.md`, lines 83–85):
  - **O1 — deploy:** merge/checkout the dock feature branch per your PR flow; `git submodule update --init mail-keeper` (Task 16 pin); `sudo ./dock init` (re-applies 2770 modes to the existing `MAIL_DATA_DIR` — idempotent, existing content untouched); `sudo ./dock build` (builds `oc-mail-web`, notmuch gate); `sudo ./dock up`; `sudo ./dock verify` (checks [14a]–[14p] green).
  - **O2 — acceptance on the live dock:** browser at `MAIL_WEB_PUBLISH` (LAN IP) → login form → token; search spot-check parity with `mail-search`; "sync now" → "cycle start" in `./dock mail logs mail-sync` within ~10 s; mark-read + flag on a live message (verify via `mail-search`); delete a disposable message → observe re-download on the next pull (documented behavior).
  - **O3 — repo management:** merge mail-keeper `feat/web-console` → `main`, then re-bump the dock pin (or `./dock update`, which pins submodules to origin/main). Note: until O3, the dock's pin intentionally points at the `feat/web-console` branch tip (not `origin/main`) so `./dock update` on the dock host must not be run before the merge, or it would silently move this pin.
