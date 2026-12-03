# Task Plan: Parent — add both repos as submodules (Task 8)

**Purpose:** Register the two new standalone repos as git submodules of
`/workspace/Python/agentic_scripts`, pinned to their pushed HEAD commits.

## Objective

In `/workspace/Python/agentic_scripts` (branch `feature/roadmap-dev-workflow`), add
`git@github.com:y2d2/mail-keeper.git` at `repos/mail-keeper` and
`git@github.com:y2d2/oc-todo.git` at `repos/oc-todo` as submodules, pinned to the exact commits
pushed in Tasks 4/7, and commit + push the change (`.gitmodules` + two gitlinks). This completes
the spin-out's parent side: the parent keeps running its own (still-present) copies of the
workflows — enablement/cutover of the standalone repos is deliberately deferred (see
`planning/spin-out-mail-oc-todo/cutover_checklist.md`).

## Context

- Parent repo: `/workspace/Python/agentic_scripts`, branch `feature/roadmap-dev-workflow`,
  remote `origin` = `git@github.com:y2d2/agentic_scripts.git` (SSH). Working tree must be
  clean on arrival (Task 1 cleaned it; verify, and if anything is dirty STOP and report).
- Pushed commit SHAs: taken from the Task 4 and Task 7 result reports
  (`planning/spin-out-mail-oc-todo/dev_task_4_mail_push.md`,
  `dev_task_7_octodo_push.md`) — field "pushed SHA". If either report is missing or blocked,
  STOP and report (Task 8 cannot pin without pushed commits).
- Submodule mount points: `repos/mail-keeper/` and `repos/oc-todo/` (new `repos/` directory —
  no existing path conflicts; `repos/` is not in `.gitignore`).
- `git submodule add <url> <path>` clones the remote and checks out its default-branch HEAD
  (the pushed `main`). After adding, the gitlink MUST equal the pushed SHA; if the remote HEAD
  differs (e.g. the user pushed something extra to the new repos), check out the pushed SHA
  inside the submodule before committing the gitlink:
  `git -C repos/mail-keeper checkout <pushed-mail-sha>` (detached — normal for submodules).
- **Commit conventions (skill: git-workflow):** `OC:` prefix; push after commit; feature
  branch (we are on one); no destructive operations; never touch `planning/` content or any
  other file.
- **Do NOT** remove any parent code/config in this task (that is the deferred cutover) and do
  NOT run the submodules' tests/schedulers.

## Tasks

### Task 8a: Add submodules, pin, commit, push
- **Files:** `.gitmodules` (create), `repos/mail-keeper` (gitlink), `repos/oc-todo` (gitlink)
- **Do:**
  1. `cd /workspace/Python/agentic_scripts && git status` → clean; `git branch --show-current`
     → `feature/roadmap-dev-workflow`; `git pull --ff-only` (must be up to date).
  2. Read the pushed SHAs from the two result reports (see Context).
  3. `git submodule add git@github.com:y2d2/mail-keeper.git repos/mail-keeper`
     - Verify pin: `git -C repos/mail-keeper rev-parse HEAD` must equal the pushed mail SHA;
       if not: `git -C repos/mail-keeper checkout <pushed-mail-sha>`.
  4. `git submodule add git@github.com:y2d2/oc-todo.git repos/oc-todo`
     - Verify pin the same way against the pushed oc-todo SHA.
  5. Sanity: `git -C repos/mail-keeper log --oneline | head -3` and
     `git -C repos/oc-todo log --oneline | head -3` show [domain commit, restructure commit,
     filtered history…] for each.
  6. `git add .gitmodules repos/mail-keeper repos/oc-todo && git commit -m "OC: Add mail-keeper and oc-todo submodules (spin-out; enablement deferred)"`
  7. `git push`
  8. Parent sanity check (the submodules must not disturb the parent package):
     `uv run pytest -q` → green (same result as before the change);
     `uv run agentic-scripts --help` → usage, exit 0.
- **Acceptance:**
  1. `git submodule status` lists exactly two entries, both with SHAs equal to the pushed
     SHAs and no leading `+`/`-`.
  2. `git ls-files --stage repos/` shows two `160000` gitlink entries.
  3. `cat .gitmodules` contains both paths with the SSH URLs
     (`git@github.com:y2d2/mail-keeper.git`, `git@github.com:y2d2/oc-todo.git`).
  4. `git status` clean; `git log -1 --format=%s` = the commit message above; `git push`
     exited 0 (branch tip matches origin).
  5. `uv run pytest -q` green and `uv run agentic-scripts --help` exit 0 (parent unaffected).

## Out of Scope

- Removing parent mail/oc-todo code, config sections, entry points, or README sections
  (deferred cutover). Running either submodule's suite/scheduler. Modifying submodule contents
  (pinned clones only). Any other parent file.

## Notes

- Submodule checkouts live under `repos/` inside the parent tree — they are pinned snapshots
  for co-development; the LIVE standalone checkouts (where cron will run at cutover) are
  `/workspace/Python/mail-keeper` and `/workspace/Python/oc-todo`. Do not confuse the two; do
  not delete or re-clone the live ones.
- If `git submodule add` fails on auth/SSH for one of the two new repos (e.g. the user created
  only one), add the working one, commit + push it, and report the other as a Blocker for a
  follow-up (Task 8 is then partially complete — the follow-up adds the second submodule with
  the same procedure).
