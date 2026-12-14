# Task Plan: Spin out mail-keeper + oc-todo into standalone submodule repos

**Purpose:** Move the mail-keeper workflow (+ mail package) and the oc-todo workflow out of
agentic_scripts into two fully standalone GitHub repos, preserving the git history of the moved
files, and add both as submodules of this repo.

## Objective

Spin `mail` (the `mail-keeper` workflow + the `mail` package + the `mail-search` CLI) and
`oc-todo` (the workflow + its git/github helpers) out of `/workspace/Python/agentic_scripts` into
two standalone repos — `y2d2/mail-keeper` at `/workspace/Python/mail-keeper` (package
`mail_keeper`) and `y2d2/oc-todo` at `/workspace/Python/oc-todo` (package `oc_todo`) — each with
its own copy of the shared core (scheduler/gate/lock, config, state, logging, agent runner), its
own pyproject/config/tests/setup.sh/systemd units, and its own git history of the moved files
(via `git filter-repo`). Both are then added as submodules of agentic_scripts at
`repos/mail-keeper` and `repos/oc-todo`. The parent stays fully operational and untouched
otherwise (no config change, no code removal, no cron/shim/state cutover) — **enablement is
deferred to a later operator run** per the user's decision; the exact cutover steps are captured
in `cutover_checklist.md`.

## Context

- **Source of truth (read-only for all tasks):** `/workspace/Python/agentic_scripts` at HEAD
  `485c686`, branch `feature/roadmap-dev-workflow` (99 commits ahead of `main`; all mail/oc-todo
  history lives on this branch).
- **What moves:**
  - mail: `src/agentic_scripts/workflows/mail_keeper.py` (1107 LOC), `src/agentic_scripts/mail/`
    (`reader`, `canary`, `prune`, `mail_search`), tests
    (`test_mail_canary`, `test_mail_keeper`, `test_mail_prune`, `test_mail_reader`,
    `test_mail_search`, `smoke/test_smoke_mail_keeper`), the `mail-search` console entry, the
    `admin_repo` config field, the `MAIL_*` env vars.
  - oc-todo: `src/agentic_scripts/workflows/oc_todo.py` (1424 LOC), `src/agentic_scripts/git.py`
    (657 LOC) + `src/agentic_scripts/github.py` (254 LOC), tests
    (`test_oc_todo`, `test_oc_todo_pipeline`, `smoke/test_smoke_oc_todo`), the `oc_todo` config
    section, `GITHUB_PAT`.
  - shared core copied (verbatim + mechanical rename) into **both** new repos:
    `config.py` (670), `state.py` (166), `logging_setup.py` (124), `sessions.py` (175),
    `agent.py` (414), `scheduler.py` (791), `workflows/base.py` (196), `workflows/noop.py` (76),
    `cli.py` (38), `__main__.py` (23), `__init__.py`, `workflows/__init__.py`
    (+ `git.py` for mail — required by `base.py`'s lazy `WorkContext.git` import).
- **Precedent:** the earlier roadmap-dev spin-out (`/workspace/Python/autonomous_task_overview`)
  is the local reference for standalone shape: own package with copied core, own `uv run <cli>
  run` cron entry (`*/30`, PATH prefix, absolute uv path), own `state/` `logs/` `sandbox/`.
- **Environment facts:** `git-filter-repo` installed at `/root/.local/bin/git-filter-repo`; uv
  `0.12.5`; git `2.43`. Parent repo history is small (100 commits, ~6 MB) — filtering is fast.
- **Key loader constraint:** `load_config` import-checks every *enabled* workflow entry's module
  (fail-fast). Therefore each new repo's shipped config ships its moved workflow
  **`enabled: false`** in the scaffold task and flips it to `enabled: true` in the domain task.
- **User decisions (asked 2026-12-03):** (1) integration model A — standalone repos, parent drops
  the workflows (drop itself is part of the deferred cutover); (2) the user creates the two empty
  private GitHub repos (`y2d2/mail-keeper`, `y2d2/oc-todo`) — the dev agent only pushes; (3)
  preserve path history via `git filter-repo`; (4) pending plan files get tracked, stale dev
  result reports are discarded; (5) deploy but do NOT enable — no cron/shim/state cutover in this
  run.
- **Rename rule (uniform):** in every moved/copied `.py`, `.yaml`, `.toml`: textual
  `agentic_scripts` (underscore) → `mail_keeper` (or `oc_todo`) — covers imports, docstring
  references, `monkeypatch.setattr` strings, yaml `module:` paths. In `.sh`/`.service`/docs:
  `agentic-scripts` (hyphenated CLI name) → `mail-keeper` / `oc-todo`.
- **No live side effects in this run:** new repos are verified with the hermetic pytest suite
  (including the hermetic smoke tests) only. No `--force` live runs, no cron entries, no shim
  change, no state move, no agent/skill edits (agents live in the global OpenCode config and call
  `mail-search` bare via the `/usr/local/bin` shim — repointed only at cutover).

## Tasks

### Task 1: Parent hygiene — track pending plans, discard stale results
- **Files:** `planning/archived/agent-model-slot/*` (add 3 plan files, delete 2 result files),
  `planning/mail-keeper-pruning/` (delete 3 untracked result files) — parent repo.
- **Acceptance:** `git status` fully clean; commit pushed with `OC:` prefix.
- Full spec: `work_plan_task_1_parent_hygiene.md`

### Task 2: mail-keeper — filtered history + standalone scaffold + core
- **Files:** new repo `/workspace/Python/mail-keeper` (create; filtered history + restructure +
  core copy + pyproject/config/.gitignore/.env.example/setup.sh/systemd/README stub + 12 core
  test files; 6 domain test files staged as `migrated_*`).
- **Acceptance:** filtered mail history present; `uv run pytest -q` green (core suite);
  `uv run mail-keeper --help` OK; one commit on `main`.
- Full spec: `work_plan_task_2_mail_scaffold_core.md`

### Task 3: mail-keeper — mail domain + workflow + tests + README
- **Files:** `src/mail_keeper/mail/*` (un-stage + rename 5 mail test files + smoke test),
  pyproject (add `mail-search` entry), config yaml (enable workflow), `README.md` (full) —
  `/workspace/Python/mail-keeper`.
- **Acceptance:** full suite green incl. all 6 mail tests; `uv run mail-search --help` OK.
- Full spec: `work_plan_task_3_mail_domain.md`

### Task 4: mail-keeper — push to user-created remote
- **Files:** none (git remote/push only) — `/workspace/Python/mail-keeper`.
- **Acceptance:** `origin/main` exists at local HEAD SHA; blocked if remote not yet created.
- Full spec: `work_plan_task_4_mail_push.md`

### Task 5: oc-todo — filtered history + standalone scaffold + core
- **Files:** new repo `/workspace/Python/oc-todo` (create; filtered history of
  `workflows/oc_todo.py` + `git.py` + `github.py` + 3 test files; restructure + core copy +
  infra + 13 core test files; 3 domain test files staged as `migrated_*`).
- **Acceptance:** filtered oc-todo history present; `uv run pytest -q` green (core suite);
  `uv run oc-todo --help` OK; one commit on `main`.
- Full spec: `work_plan_task_5_octodo_scaffold_core.md`

### Task 6: oc-todo — workflow un-stage + tests + README
- **Files:** un-stage + rename 3 test files, config yaml (enable workflow), `README.md` (full) —
  `/workspace/Python/oc-todo`.
- **Acceptance:** full suite green incl. `test_oc_todo`, `test_oc_todo_pipeline`,
  `test_smoke_oc_todo`.
- Full spec: `work_plan_task_6_octodo_domain.md`

### Task 7: oc-todo — push to user-created remote
- **Files:** none (git remote/push only) — `/workspace/Python/oc-todo`.
- **Acceptance:** `origin/main` exists at local HEAD SHA; blocked if remote not yet created.
- Full spec: `work_plan_task_7_octodo_push.md`

### Task 8: Parent — add both repos as submodules
- **Files:** `.gitmodules`, `repos/mail-keeper`, `repos/oc-todo` (gitlinks) — parent repo.
- **Acceptance:** `git submodule status` shows both at the pushed HEADs; parent suite green.
- Full spec: `work_plan_task_8_parent_submodules.md`

## Parallel

### Task 5 runs in parallel with Task 2
### Task 6 runs in parallel with Task 3 (after 5)
### Task 7 runs in parallel with Task 4 (after 6, 3; remotes verified first)

Scheduling table:

| Task | Depends on | Schedule |
|---|---|---|
| 1 | — | first (sequential) |
| 2 | 1 | parallel with 5 (disjoint dirs, parent read-only) |
| 5 | 1 | parallel with 2 |
| 3 | 2 | sequential after 2 |
| 6 | 5 | sequential after 5 |
| 4 | 3 + remote exists | parallel with 7 |
| 7 | 6 + remote exists | parallel with 4 |
| 8 | 4, 7 | last (sequential) |

## Out of Scope

- **Live cutover** — cron entries, `/usr/local/bin/mail-search` shim repoint,
  `state/mail-keeper.json` migration, parent code/config removal, parent README banners: all
  deferred to a later operator run (steps in `cutover_checklist.md`).
- Creating the two GitHub remotes (user's responsibility; push tasks verify and report blocked).
- Any change to the global OpenCode agent/skill files (`~/.config/opencode/`, the oc_config repo).
- Any refactoring of the copied core inside the new repos (verbatim copy + mechanical rename only).
- Removing the parent's mail/oc-todo source/tests/config sections (deferred with the cutover).
- Migrating `sandbox/mail-keeper/notmuch-reader-config` (scratch; regenerated each run).

## Notes

- **Granularity rationale:** these are migration tasks (file moves + mechanical renames), not
  new-feature coding, so each task is one coherent, test-verified unit (scaffold / enable /
  push / submodule) rather than one-file-per-task — the same task scale as the precedent
  `planning/archived/autonomous-task-repo-move/` (8 tasks for a full engine spin-out). Every
  task ends with an explicit test or git-state gate, and no task mixes repos.
- **[Assumption]** New repos' primary branch is `main`; the filtered history is taken from the
  parent's `feature/roadmap-dev-workflow` branch (HEAD `485c686`) — the only branch carrying the
  full mail/oc-todo history (99 commits ahead of `main`).
- **[Assumption]** The `noop` workflow stays registered (enabled) in each new repo: the base
  smoke test needs a registered workflow and it doubles as a health probe.
- **[Assumption]** Each new repo's config parser keeps the full parent `config.py` verbatim
  (incl. the unused `OCTodo`/`admin_repo` parsing in the mail repo) to minimize divergence risk;
  the unused sections are simply absent/`null` in the repo's `workflows.yaml`.
- **[Assumption]** `migrated_*` test-file staging keeps pytest collection green in the scaffold
  tasks before the domain modules land; the domain tasks rename them back.
- **[Risk]** The user must create the empty private repos `y2d2/mail-keeper` and `y2d2/oc-todo`
  before tasks 4/7; until then those tasks report blocked (builds in tasks 2/3/5/6 proceed
  locally in the meantime).
- **[Risk]** Filtered-history restructure is a one-shot mechanical step; if `git filter-repo`
  output is malformed the task is re-dispatched with a fresh clone (no destructive recovery in
  the parent — the parent is never modified).
- Provenance: parent retains the full pre-spin-out history; new repos carry the filtered path
  history + standalone restructure commits. The cutover (deferred) is where the parent loses the
  code.
