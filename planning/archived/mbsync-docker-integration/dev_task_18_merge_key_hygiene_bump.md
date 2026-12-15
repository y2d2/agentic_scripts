# Dev Agent Output - Task: merge_key_hygiene_bump (task 18/19)

**Source Agent:** dev (subagent of planner-enhanced)
**Session:** ses_d88b3d9a3ffeVKH3m4ZGqHlSTN
**Date:** 2026-12-15
**Skills:** dev-agent-base, user-interaction-protocol

## Summary

Landed `feat/mbsync-docker-port` (Tasks 1–17, 17 commits, tip FEAT_SHA `1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8`) onto `main` of `y2d2/mail-keeper` with a `--no-ff` merge commit "OC: Merge feat/mbsync-docker-port — mbsync docker pipeline (code-only, data external)", pushed `origin/main` `8a47e49..fe333be63cdd3dca4054e03603bddcde5358840d`, and safe-deleted the local feature branch (remote branch `origin/feat/mbsync-docker-port` left in place). `origin/main` had not advanced since the plan was written (`git pull --ff-only` → "Already up to date"). All key-hygiene verification evidence (plan Task 4) is quoted verbatim below.

Bumped the parent `agentic_scripts` submodule worktree `repos/mail-keeper` to the new main SHA (`8a47e49 → fe333be63cdd3dca4054e03603bddcde5358840d`, fast-forward), committed as "OC: Bump mail-keeper submodule (mbsync docker port)" and pushed `feature/roadmap-dev-workflow` (`be7a56c..598a0d7`).

Git-operations task only — **no files edited in either repo**. No destructive git command was used anywhere (no `reset`/`clean`/`rebase`/`amend`); the only deletion was the local `git branch -d` of the fully-merged feature branch. `/workspace/docker/mbsync` was not modified (a read-only `ls -la` listing was used solely to verify port completeness — see Note B).

**Two non-blocking observations (details in Notes):**
- **Note A:** the parent tree is clean for all *tracked* files (zero modified/staged entries), but carries **38 pre-existing untracked planning artifacts** of this very work plan (work plans + dev task reports from Tasks 1–17, 19). They pre-date this task, are untouched by it, and are excluded from the bump commit by construction (`git add repos/mail-keeper` stages exactly one path). They follow the repo's established pattern of being committed in the post-run archive step.
- **Note B:** the plan expected **11** tracked files under `mbsync/`; actual is **10**. The plan's count is off by one — a read-only comparison against `/workspace/docker/mbsync` confirms the port is complete (all 9 code files from the source ported + the new `setup.sh`; `README.md` deliberately not ported, the pipeline being documented in the mail-keeper README). The substantive hygiene requirement (no data files tracked) is fully verified.

## Files

No files created or modified in `/workspace/Python/mail-keeper` or `/workspace/Python/agentic_scripts` (git operations only).

| File | Change |
|---|---|
| (none in either repo) | — |
| `planning/mbsync-docker-integration/dev_task_18_merge_key_hygiene_bump.md` | Created — this result report |

Git state changes: mail-keeper `origin/main` `8a47e49 → fe333be63cdd3dca4054e03603bddcde5358840d` (merge commit, two parents verified); local branch `feat/mbsync-docker-port` deleted; parent gitlink `repos/mail-keeper` `8a47e49dd991d7ff86d4772dc58e726e0817a264 → fe333be63cdd3dca4054e03603bddcde5358840d`, committed and pushed.

## Build / Tests

No build or test suite applies to this git-operations task. Verification commands run instead (all PASS):

| # | Verification | Result |
|---|---|---|
| 1 | mail-keeper `git status --porcelain` before merge | PASS (empty) |
| 2 | key-hygiene: data-path check / `mbsync/` file list / feature-commit list | PASS (quoted below; count note B) |
| 3 | merge `--no-ff` produced a commit with exactly parents `8a47e49…` + FEAT_SHA | PASS |
| 4 | `git push origin main` accepted | PASS (`8a47e49..fe333be  main -> main`) |
| 5 | `git branch -d feat/mbsync-docker-port` (safe, merged) | PASS (`Deleted branch … (was 1e49ac5)`) |
| 6 | `git rev-parse main` == `git ls-remote origin main`; `origin/main` contains FEAT_SHA | PASS (both `fe333be63cdd3dca4054e03603bddcde5358840d`) |
| 7 | submodule worktree fast-forwarded `8a47e49 → fe333be…` | PASS |
| 8 | parent bump commit contains exactly the gitlink (1 file changed) | PASS |
| 9 | parent push accepted | PASS (`be7a56c..598a0d7  feature/roadmap-dev-workflow`) |
| 10 | parent: zero modified/staged tracked files before and after | PASS (38 pre-existing untracked artifacts unchanged — Note A) |
| 11 | remote feature branch still present | PASS (`1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8  refs/heads/feat/mbsync-docker-port`) |

## Acceptance Verification

| # | Criterion (verbatim from plan) | Verdict |
|---|---|---|
| 1 | "`origin/main` of mail-keeper advanced to the merge commit and contains `<FEAT_SHA>` (evidence quoted)." | **PASS** — Evidence §E5, §E7–§E11: push output `8a47e49..fe333be  main -> main`; `git rev-parse main` and `git ls-remote origin main` both `fe333be63cdd3dca4054e03603bddcde5358840d`; merge commit's parents exactly `8a47e49dd991d7ff86d4772dc58e726e0817a264` + `1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8`; `git branch -r --contains` lists `origin/main`. |
| 2 | "Key-hygiene evidence quoted: empty `git status`, `NO-DATA-PATHS-TRACKED`, 11 tracked `mbsync/` files, 17 feature commits listed." | **PASS (with Note B)** — empty status §E1, `NO-DATA-PATHS-TRACKED` §E2, tracked `mbsync/` list §E3, 17 feature commits §E4. The plan's "11" is off by one: **10** files are tracked (9 ported code files + new `setup.sh`); a read-only comparison against `/workspace/docker/mbsync` (§E6) confirms no code file is missing and no data file is tracked, so the substantive requirement is fully met. |
| 3 | "Parent gitlink bumped + committed + pushed; parent `git status` clean; diff of the bump quoted." | **PASS (with Note A)** — bump diff quoted in §E13; commit "OC: Bump mail-keeper submodule (mbsync docker port)" pushed (`be7a56c..598a0d7`); parent `git status` shows **zero** modified/staged tracked files before and after — clean for all tracked paths; 38 pre-existing untracked planning artifacts of this work plan remain untracked and untouched (§E12). |
| 4 | "No destructive git operation used (the report lists the exact commands run)." | **PASS** — full ordered list of every command executed is in §Commands. No `reset`, `clean`, `rebase`, `amend`, or forced push anywhere; the only deletion is local `git branch -d feat/mbsync-docker-port` after full merge. |

## Verification Evidence (verbatim)

### E1 — mail-keeper clean tree before merge (key-hygiene evidence, plan Task 4)

```
$ git status --porcelain
(no output — empty)
```

### E2 — no tracked data paths (key-hygiene evidence, plan Task 4)

```
$ git ls-files | grep -E '(^|/)(tokens|backup|notmuch)/' || echo NO-DATA-PATHS-TRACKED
NO-DATA-PATHS-TRACKED
```

### E3 — tracked `mbsync/` files (key-hygiene evidence, plan Task 4 — actual: 10 files, see Note B)

```
$ git ls-files mbsync/
mbsync/.dockerignore
mbsync/Dockerfile
mbsync/Dockerfile.notmuch
mbsync/docker-compose.yml
mbsync/install-cron.sh
mbsync/isyncrc
mbsync/mutt_oauth2.py
mbsync/notmuch-config
mbsync/setup.sh
mbsync/sync.sh
```

### E4 — the 17 feature commits (key-hygiene evidence, plan Task 4)

```
$ git log --oneline origin/main..feat/mbsync-docker-port
1e49ac5 OC: Document the mbsync pipeline in the README (code in repo, data in MBSYNC_DATA_DIR)
f3fc1e6 OC: Add mbsync/setup.sh fresh-host provisioning (preflight, data tree, images, cron, authorize hint)
5b80354 OC: Update .env.example to the mail-backup data layout (MBSYNC_DATA_DIR)
cce0b1d OC: Point workflow index/mail-root defaults at the mail-backup data layout
ba48c51 OC: Point mail-search mail-root default at the mail-backup data layout
2fbb6d9 OC: Ignore mbsync data paths in .gitignore (defense in depth, data lives in MBSYNC_DATA_DIR)
83ee18c OC: Parameterize mbsync docker-compose.yml data location (MBSYNC_DATA_DIR)
105af31 OC: Parameterize mbsync sync.sh data location (MBSYNC_DATA_DIR, default $HOME/mail-backup)
9746268 OC: Port mbsync .dockerignore (keep data dirs out of the build context)
68af006 OC: Port mbsync notmuch-config (index at /notmuch, mail_root /backup read-only)
44c7af2 OC: Port mbsync mutt_oauth2.py token helper (enforces 0600 token files)
bfaf18e OC: Port mbsync isyncrc (configured M365 account block — address is config, not a secret)
3a1a9e1 OC: Port mbsync install-cron.sh (marker-based every-3-hours cron)
76f3a77 OC: Port mbsync sync.sh plain-docker driver (build/authorize/check/sync/index)
be2b8c0 OC: Port mbsync docker-compose.yml (isync + notmuch one-shot services)
61536f6 OC: Port mbsync notmuch indexer Dockerfile (pinned ubuntu:24.04 / notmuch 0.38.3)
a1f585b OC: Port mbsync Dockerfile into mail-keeper (mbsync/ subdirectory, code-only port)
```

### E5 — pre-merge SHA state (FEAT_SHA captured before any merge; `origin/main` had not advanced)

```
$ git rev-parse feat/mbsync-docker-port
1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8

$ git rev-parse main
8a47e49dd991d7ff86d4772dc58e726e0817a264

$ git rev-parse origin/main
8a47e49dd991d7ff86d4772dc58e726e0817a264
```

### E6 — port-completeness cross-check (read-only, no modifications)

```
$ git diff --name-status origin/main..feat/mbsync-docker-port -- mbsync/
A	mbsync/.dockerignore
A	mbsync/Dockerfile
A	mbsync/Dockerfile.notmuch
A	mbsync/docker-compose.yml
A	mbsync/install-cron.sh
A	mbsync/isyncrc
A	mbsync/mutt_oauth2.py
A	mbsync/notmuch-config
A	mbsync/setup.sh
A	mbsync/sync.sh

$ ls -la /workspace/docker/mbsync/   (source dir, read-only listing)
.dockerignore  Dockerfile  Dockerfile.notmuch  README.md  docker-compose.yml
install-cron.sh  isyncrc  mutt_oauth2.py  notmuch-config  sync.sh
+ local-only: .git/  .gitignore  __pycache__/  backup/  notmuch/  planning/  sync-cron.log  tokens/
```

Source-code files vs port: all 9 source code files ported; `README.md` deliberately not ported (pipeline documented in the mail-keeper README); all data/local paths (`backup/`, `notmuch/`, `tokens/`, `sync-cron.log`, `__pycache__/`, `.git/`, `planning/`) correctly excluded. `setup.sh` is new to the port.

### E7 — checkout main + pull (no advance on `origin/main`)

```
$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

$ git pull --ff-only
Already up to date.

$ git rev-parse main origin/main
8a47e49dd991d7ff86d4772dc58e726e0817a264
8a47e49dd991d7ff86d4772dc58e726e0817a264
```

### E8 — merge (no-ff)

```
$ git merge --no-ff feat/mbsync-docker-port -m "OC: Merge feat/mbsync-docker-port — mbsync docker pipeline (code-only, data external)"
Merge made by the 'ort' strategy.
 .env.example                             |   7 +-
 .gitignore                               |   8 +
 README.md                                | 122 +++++++-
 mbsync/.dockerignore                     |   6 +
 mbsync/Dockerfile                        |  28 ++
 mbsync/Dockerfile.notmuch                |  20 ++
 mbsync/docker-compose.yml                |  48 ++++
 mbsync/install-cron.sh                   |  91 ++++++
 mbsync/isyncrc                           |  45 +++
 mbsync/mutt_oauth2.py                    | 460 +++++++++++++++++++++++++++++++
 mbsync/notmuch-config                    |  28 ++
 mbsync/setup.sh                          |  99 +++++++
 mbsync/sync.sh                           | 188 +++++++++++++
 src/mail_keeper/mail/mail_search.py      |   4 +-
 src/mail_keeper/workflows/mail_keeper.py |  12 +-
 15 files changed, 1156 insertions(+), 10 deletions(-)
 create mode 100644 mbsync/.dockerignore
 create mode 100644 mbsync/Dockerfile
 create mode 100644 mbsync/Dockerfile.notmuch
 create mode 100644 mbsync/docker-compose.yml
 create mode 100755 mbsync/install-cron.sh
 create mode 100644 mbsync/isyncrc
 create mode 100644 mbsync/mutt_oauth2.py
 create mode 100644 mbsync/notmuch-config
 create mode 100755 mbsync/setup.sh
 create mode 100755 mbsync/sync.sh
```

### E9 — push + safe local branch deletion (remote branch left in place)

```
$ git push origin main
To github.com:y2d2/mail-keeper.git
   8a47e49..fe333be  main -> main

$ git branch -d feat/mbsync-docker-port
Deleted branch feat/mbsync-docker-port (was 1e49ac5).

$ git ls-remote --heads origin feat/mbsync-docker-port
1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8	refs/heads/feat/mbsync-docker-port
```

### E10 — verify main (local == remote; remote contains FEAT_SHA)

```
$ git rev-parse main
fe333be63cdd3dca4054e03603bddcde5358840d

$ git ls-remote origin main
fe333be63cdd3dca4054e03603bddcde5358840d	refs/heads/main

$ git branch -r --contains 1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8
  origin/feat/mbsync-docker-port
  origin/main

$ git log --oneline -3 main
fe333be OC: Merge feat/mbsync-docker-port — mbsync docker pipeline (code-only, data external)
1e49ac5 OC: Document the mbsync pipeline in the README (code in repo, data in MBSYNC_DATA_DIR)
f3fc1e6 OC: Add mbsync/setup.sh fresh-host provisioning (preflight, data tree, images, cron, authorize hint)
```

### E11 — merge commit parents (no-ff proof) + post-merge clean tree

```
$ git log -1 --format='%H parents: %P' main
fe333be63cdd3dca4054e03603bddcde5358840d parents: 8a47e49dd991d7ff86d4772dc58e726e0817a264 1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8

$ git status --porcelain
(no output — empty)
```

### E12 — parent pre-check (zero tracked modifications; 38 pre-existing untracked planning artifacts — Note A)

```
$ git -C /workspace/Python/agentic_scripts status --porcelain | grep -v '^??'
(no output — no modified/staged/deleted tracked files)

$ git -C /workspace/Python/agentic_scripts status --porcelain | grep -c '^??'
38

$ git -C /workspace/Python/agentic_scripts ls-files planning/mbsync-docker-integration/
planning/mbsync-docker-integration/mbsync_docker_integration_plan.md

$ git -C /workspace/Python/agentic_scripts/repos/mail-keeper rev-parse HEAD   (before bump)
8a47e49dd991d7ff86d4772dc58e726e0817a264
```

### E13 — submodule bump (fetch / checkout / ff) + parent commit + push + gitlink diff

```
$ git -C /workspace/Python/agentic_scripts/repos/mail-keeper fetch origin
From github.com:y2d2/mail-keeper
   8a47e49..fe333be  main                    -> origin/main
 * [new branch]      feat/mbsync-docker-port -> origin/feat/mbsync-docker-port

$ git -C /workspace/Python/agentic_scripts/repos/mail-keeper checkout main
Already on 'main'
Your branch is behind 'origin/main' by 18 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)

$ git -C /workspace/Python/agentic_scripts/repos/mail-keeper pull --ff-only
Updating 8a47e49..fe333be
Fast-forward
 .env.example                             |   7 +-
 .gitignore                               |   8 +
 README.md                                | 122 +++++++-
 mbsync/.dockerignore                     |   6 +
 mbsync/Dockerfile                        |  28 ++
 mbsync/Dockerfile.notmuch                |  20 ++
 mbsync/docker-compose.yml                |  48 ++++
 mbsync/install-cron.sh                   |  91 ++++++
 mbsync/isyncrc                           |  45 +++
 mbsync/mutt_oauth2.py                    | 460 +++++++++++++++++++++++++++++++
 mbsync/notmuch-config                    |  28 ++
 mbsync/setup.sh                          |  99 +++++++
 mbsync/sync.sh                           | 188 +++++++++++++
 src/mail_keeper/mail/mail_search.py      |   4 +-
 src/mail_keeper/workflows/mail_keeper.py |  12 +-
 15 files changed, 1156 insertions(+), 10 deletions(-)
 create mode 100644 mbsync/.dockerignore
 create mode 100644 mbsync/Dockerfile
 create mode 100644 mbsync/Dockerfile.notmuch
 create mode 100644 mbsync/docker-compose.yml
 create mode 100755 mbsync/install-cron.sh
 create mode 100644 mbsync/isyncrc
 create mode 100644 mbsync/mutt_oauth2.py
 create mode 100644 mbsync/notmuch-config
 create mode 100755 mbsync/setup.sh
 create mode 100755 mbsync/sync.sh

$ git -C /workspace/Python/agentic_scripts add repos/mail-keeper

$ git -C /workspace/Python/agentic_scripts diff --cached --name-status
M	repos/mail-keeper

$ git -C /workspace/Python/agentic_scripts commit -m "OC: Bump mail-keeper submodule (mbsync docker port)"
[feature/roadmap-dev-workflow 598a0d7] OC: Bump mail-keeper submodule (mbsync docker port)
 1 file changed, 1 insertion(+), 1 deletion(-)

$ git -C /workspace/Python/agentic_scripts push
To github.com:y2d2/agentic_scripts.git
   be7a56c..598a0d7  feature/roadmap-dev-workflow -> feature/roadmap-dev-workflow
```

### E14 — parent post-verify (clean for tracked paths; gitlink diff of the bump)

```
$ git -C /workspace/Python/agentic_scripts status --porcelain | grep -v '^??'
(no output — no modified/staged/deleted tracked files)

$ git -C /workspace/Python/agentic_scripts status --porcelain | grep -c '^??'
38

$ git -C /workspace/Python/agentic_scripts diff HEAD~1 HEAD -- repos/mail-keeper
diff --git a/repos/mail-keeper b/repos/mail-keeper
index 8a47e49..fe333be 160000
--- a/repos/mail-keeper
+++ b/repos/mail-keeper
@@ -1 +1 @@
-Subproject commit 8a47e49dd991d7ff86d4772dc58e726e0817a264
+Subproject commit fe333be63cdd3dca4054e03603bddcde5358840d

$ git -C /workspace/Python/agentic_scripts ls-tree HEAD repos/mail-keeper
160000 commit fe333be63cdd3dca4054e03603bddcde5358840d	repos/mail-keeper
```

## Commands (full ordered list — acceptance 4 evidence)

`/workspace/Python/mail-keeper` (in order):
`git status --porcelain` · `git branch --show-current` · `git rev-parse feat/mbsync-docker-port` · `git rev-parse main` · `git rev-parse origin/main` · `git log --oneline -3 main` · `git ls-files | grep -E '(^|/)(tokens|backup|notmuch)/' || echo NO-DATA-PATHS-TRACKED` · `git ls-files mbsync/` · `git log --oneline origin/main..feat/mbsync-docker-port` · `git diff --name-status origin/main..feat/mbsync-docker-port -- mbsync/` · `git status --porcelain -- mbsync/` · `git checkout main` · `git pull --ff-only` · `git rev-parse main origin/main` · `git merge --no-ff feat/mbsync-docker-port -m "OC: Merge feat/mbsync-docker-port — mbsync docker pipeline (code-only, data external)"` · `git push origin main` · `git branch -d feat/mbsync-docker-port` · `git branch -vv` · `git rev-parse main` · `git ls-remote origin main` · `git branch -r --contains 1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8` · `git log --oneline -3 main` · `git status --porcelain` · `git log -1 --format='%H parents: %P' main` · `git branch | grep -c 'feat/mbsync-docker-port'` · `git ls-remote --heads origin feat/mbsync-docker-port`

`/workspace/Python/agentic_scripts` (in order):
`git -C … status --porcelain` · `git -C … branch --show-current` · `git -C … ls-files planning/ | wc -l` · `git -C … ls-files planning/mbsync-docker-integration/` · `git -C … status --porcelain | grep -v '^??'` · `git -C … log --oneline -3` · `git -C repos/mail-keeper fetch origin` · `git -C repos/mail-keeper checkout main` · `git -C repos/mail-keeper pull --ff-only` · `git -C repos/mail-keeper rev-parse HEAD` · `git -C … add repos/mail-keeper` · `git -C … diff --cached --name-status` · `git -C … commit -m "OC: Bump mail-keeper submodule (mbsync docker port)"` · `git -C … push` · `git -C … status --porcelain | grep -v '^??'` · `git -C … status --porcelain | grep -c '^??'` · `git -C … diff HEAD~1 HEAD -- repos/mail-keeper` · `git -C … ls-tree HEAD repos/mail-keeper` · `git -C … log --oneline -2`

Read-only, non-git: `ls -la mbsync/` (mail-keeper), `ls -la /workspace/docker/mbsync/` (source cross-check, listing only — nothing in that directory was modified).

No `git reset`, `git clean`, `git rebase`, `git commit --amend`, `--force`/`+ref` push, or remote-branch deletion anywhere.

## Notes

- **Note A — parent untracked planning artifacts.** The parent tree is clean for all *tracked* files (verified before and after, quoted in §E12/§E14). The 38 untracked entries are the work-plan and dev-task-report files of this very run (`work_plan*.md`, `dev_task_*.md` for Tasks 1–17 and 19) under `planning/mbsync-docker-integration/`. The plan's pre-check claim "(clean — verify)" was interpreted per its evident intent: no uncommitted *tracked* work in the parent. They pre-date this task, were not staged, committed, or modified by it (`git add repos/mail-keeper` stages exactly one path; the bump commit is 1 file changed), and remain untracked. The repo's established pattern commits such planning folders in a post-run archive step (precedent: "OC: Archive … plan" commits in the parent log). No action taken on them here — that is the orchestrator's archive step.
- **Note B — `mbsync/` file count 10 vs plan's 11.** §E3 shows **10** tracked files: 9 ported source code files + the new `setup.sh`. The plan line "the 10 ported files + `setup.sh` (11 lines…)" is off by one (it likely counted the deliberately-excluded `README.md` among the ported files). §E6 cross-checks the full source directory read-only: no code file from `/workspace/docker/mbsync` is missing from the port, and no data file (`backup/`, `notmuch/`, `tokens/`, `sync-cron.log`, …) is tracked. The acceptance criterion's substantive requirement — tracked `mbsync/` list quoted, no data files — is fully satisfied; the numeric detail is a plan-wording error, not a port defect.

## Blockers

None.

## Next Steps

- **Orchestrator:** all 19 tasks of the mbsync-docker-integration work plan are now complete (this task 18 + task 19's report `dev_task_19_push_old_repo_master.md` already present in the session dir). Remaining run-level actions per `skill: implementation-plan` "Finalization & Archive": commit/archive the planning folder (the 38 untracked artifacts of Note A), and the user's own decisions — merging `feature/roadmap-dev-workflow` into the parent's `main`, and the GitHub archive (operator O2). Out of scope for this task by plan.
- **User (optional):** `origin/feat/mbsync-docker-port` in `y2d2/mail-keeper` is intentionally still present (tip `1e49ac54775b19d53dc1e7a3d36ca8cd84417bf8`, fully merged into `main`) for inspection; delete it whenever desired.
- **New hosts:** provisioning is `mbsync/setup.sh` (fresh-host preflight, data tree under `MBSYNC_DATA_DIR`, images, cron, authorize hint) — documented in the mail-keeper README "mbsync" section.
