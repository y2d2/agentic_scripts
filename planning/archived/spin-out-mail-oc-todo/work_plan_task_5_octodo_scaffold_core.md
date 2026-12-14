# Task Plan: oc-todo — filtered history + standalone scaffold + core (Task 5)

**Purpose:** Create the standalone `oc-todo` repo at `/workspace/Python/oc-todo` with the
preserved git history of the oc-todo files, the standalone package layout, the copied shared
core, and a green core test suite — the workflow disabled until Task 6.

## Objective

Build `/workspace/Python/oc-todo` (a brand-new git repo, branch `main`) that:
(1) carries the pre-existing git history of the oc-todo files from
`/workspace/Python/agentic_scripts` (via `git filter-repo`), (2) restructures it into the
standalone layout `src/oc_todo/…`, (3) carries a verbatim copy of the shared core
(scheduler/gate/lock, config, state, logging, agent runner, base protocol, noop) under the
`oc_todo` package name, and (4) passes its core test suite hermetically. The oc-todo WORKFLOW
module and its `git`/`github` helpers land in the tree from the filtered history; the 3 domain
test files are staged under a `migrated_` prefix, and the shipped config keeps the workflow
`enabled: false` until Task 6.

## Context

- **Source repo (READ-ONLY — never modify):** `/workspace/Python/agentic_scripts`, branch
  `feature/roadmap-dev-workflow`, HEAD `485c686`.
- **Reference repo (READ-ONLY):** `/workspace/Python/autonomous_task_overview` — standalone
  shape precedent.
- **Tools:** `git-filter-repo` at `/root/.local/bin/git-filter-repo`; `uv` 0.12.5; git 2.43.
- **Load-bearing loader constraint:** `load_config` import-checks every enabled workflow
  entry's module. The filtered `oc_todo` workflow imports `oc_todo.git`/`oc_todo.github`
  (present after restructure) and `oc_todo.config` (copied core) — it WOULD be importable after
  Task 5, but for uniformity with the mail repo and to keep Task 5's suite scope tight, the
  shipped config keeps `oc-todo: enabled: false` and Task 6 flips it. (Do not "fix" it to
  `true` early.)
- **Rename rule (uniform):** in every `.py`, `.yaml`, `.toml` moved or copied: textual
  `agentic_scripts` → `oc_todo` (imports, docstrings, `monkeypatch.setattr` strings, yaml
  `module:` values). In `.sh`/`.service`/`.md`: hyphenated CLI `agentic-scripts` → `oc-todo`.
- **Commit conventions:** `OC:` prefix; NO remote yet — **do not push** (Task 7). No
  destructive git operations.
- **Hermeticity:** pytest suite only (hermetic: tmp workspaces, local fixture repos via the
  `repo_urls` seam, no real GitHub API, no real `opencode`). No live runs.

### Files to carry into the new repo

**A. From the filtered history (git mv — preserves history):**
| From (parent path) | To (new repo path) |
|---|---|
| `src/agentic_scripts/workflows/oc_todo.py` | `src/oc_todo/workflows/oc_todo.py` |
| `src/agentic_scripts/git.py` | `src/oc_todo/git.py` |
| `src/agentic_scripts/github.py` | `src/oc_todo/github.py` |
| `tests/test_oc_todo.py` | `tests/migrated_test_oc_todo.py` (staged) |
| `tests/test_oc_todo_pipeline.py` | `tests/migrated_test_oc_todo_pipeline.py` (staged) |
| `tests/smoke/test_smoke_oc_todo.py` | `tests/smoke/migrated_test_smoke_oc_todo.py` (staged) |

**B. Copied from the parent HEAD (fresh copy — not in the filtered history):**
- `src/agentic_scripts/__init__.py` → `src/oc_todo/__init__.py`
- `src/agentic_scripts/config.py` → `src/oc_todo/config.py` (verbatim incl. the `OCTodo`
  parser — this repo's yaml USES the `oc_todo` section)
- `src/agentic_scripts/state.py` → `src/oc_todo/state.py`
- `src/agentic_scripts/logging_setup.py` → `src/oc_todo/logging_setup.py`
- `src/agentic_scripts/sessions.py` → `src/oc_todo/sessions.py`
- `src/agentic_scripts/agent.py` → `src/oc_todo/agent.py`
- `src/agentic_scripts/scheduler.py` → `src/oc_todo/scheduler.py`
- `src/agentic_scripts/cli.py` → `src/oc_todo/cli.py`
- `src/agentic_scripts/__main__.py` → `src/oc_todo/__main__.py`
- `src/agentic_scripts/workflows/__init__.py` → `src/oc_todo/workflows/__init__.py`
- `src/agentic_scripts/workflows/base.py` → `src/oc_todo/workflows/base.py`
- `src/agentic_scripts/workflows/noop.py` → `src/oc_todo/workflows/noop.py`
  (NOTE: `git.py` is NOT copied — it comes from the filtered history via table A.)
- `tests/conftest.py` → `tests/conftest.py`
- `tests/test_config.py` → `tests/test_config.py`
- `tests/test_state.py` → `tests/test_state.py`
- `tests/test_agent.py` → `tests/test_agent.py`
- `tests/test_gate.py` → `tests/test_gate.py`
- `tests/test_lock.py` → `tests/test_lock.py`
- `tests/test_sessions.py` → `tests/test_sessions.py`
- `tests/test_git.py` → `tests/test_git.py`
- `tests/test_github.py` → `tests/test_github.py`
- `tests/test_scheduler.py` → `tests/test_scheduler.py`
- `tests/test_base_noop.py` → `tests/test_base_noop.py`
- `tests/smoke/conftest.py` → `tests/smoke/conftest.py`
- `tests/smoke/test_smoke_base.py` → `tests/smoke/test_smoke_base.py`

**DO NOT copy:** anything under `src/agentic_scripts/mail/`,
`src/agentic_scripts/workflows/mail_keeper.py`, `tests/test_mail_*.py`,
`tests/smoke/test_smoke_mail_keeper.py`.

**C. New project files (written fresh):**
1. `pyproject.toml` — modeled on the parent's:
   - `[project]` name `"oc-todo"`, version `"0.1.0"`, requires-python `">=3.12"`, dependencies
     `pyyaml>=6`, `psutil>=5`, `python-dotenv>=1`; dev extra `pytest>=8`, `ruff>=0.5`;
     `[project.scripts]` `oc-todo = "oc_todo.cli:main"` (no second entry point);
     `[build-system]` hatchling; `[tool.hatch.build.targets.wheel] packages = ["src/oc_todo"]`;
     ruff (py312, 100, E,F,I,UP,W); pytest `testpaths = ["tests"]`.
2. `config/workflows.yaml` — copy the parent's `machine:`, `agent:`, `paths:` sections
   verbatim (same values/comments); `admin_repo: null`; the parent's `oc_todo:` section
   verbatim (`repos: []`, `max_todos_per_repo: 3`, `test_commands: {}`, `repo_urls: {}`);
   `workflows:` with exactly two entries:
   - `noop`: `enabled: true`, `module: oc_todo.workflows.noop`, `agent: null`
   - `oc-todo`: `enabled: false`  ← **load-bearing: flipped to true in Task 6**,
     `module: oc_todo.workflows.oc_todo`, `agent: oc-todo-resolver`
3. `.gitignore` — same as the parent's (`.venv/`, `__pycache__/`, `*.pyc`, `.pytest_cache/`,
   `.ruff_cache/`, `logs/`, `state/`, `sandbox/`, `.env`, `.env.local`).
4. `.env.example` — ONLY the parent's `GITHUB_PAT` block (required when `oc_todo.repos` is
   non-empty; the shipped config keeps it empty, so the workflow no-ops until the operator adds
   repos at cutover).
5. `scripts/setup.sh` — adapt the parent's (same structure, `set -euo pipefail`,
   `[OK]/[WARN]/[FAIL]` style, idempotent): ROOT-relative; step 1 uv check; step 2
   `uv sync --extra dev`; step 3 create 0600 `.env` from `.env.example` if absent; step 4
   GITHUB_PAT check (warn if missing — "required by workflows that open PRs"); step 5 agent
   check data-driven over *enabled* agent-backed workflows (at scaffold time `oc-todo` is
   `enabled: false`, so the loop prints no lines and passes trivially); step 6 runtime dirs
   (`state/`, `logs/`, `sandbox/`); step 7 timer — systemd→cron detection exactly like the
   parent, cron line
   `*/30 * * * * cd $ROOT && PATH=/root/.opencode/bin:/root/.local/bin:/usr/local/bin:/usr/bin:/bin /root/.local/bin/uv run oc-todo run >> $ROOT/logs/cron.log 2>&1`
   with marker `# oc-todo`; step 8 summary. **Do NOT run it** (no enablement) — `bash -n` only.
6. `systemd/oc-todo.service` + `systemd/oc-todo.timer` — adapt the parent's units: names
   `oc-todo.*`, ExecStart `uv run oc-todo run`, keep the `__ROOT__` placeholder.
7. `README.md` — stub (repo name/purpose "standalone oc-todo workflow, spun out of
   agentic_scripts 2026-12-03"; status "NOT YET ENABLED — no cron entry, `oc_todo.repos` empty;
   see the spin-out cutover checklist in agentic_scripts
   `planning/spin-out-mail-oc-todo/cutover_checklist.md`"; setup command not yet run). Task 6
   replaces it with the full README.
8. `uv.lock` — generated by `uv sync --extra dev` (commit it).

## Tasks

### Task 5a: Filtered clone + restructure commit
- **Files:** the new repo (create)
- **Do:**
  1. `git clone --no-local --branch feature/roadmap-dev-workflow /workspace/Python/agentic_scripts /workspace/Python/oc-todo`
     (fail if `/workspace/Python/oc-todo` already exists — report as Blocker, do not delete it)
  2. `cd /workspace/Python/oc-todo && git filter-repo --force --path src/agentic_scripts/workflows/oc_todo.py --path src/agentic_scripts/git.py --path src/agentic_scripts/github.py --path tests/test_oc_todo.py --path tests/test_oc_todo_pipeline.py --path tests/smoke/test_smoke_oc_todo.py`
  3. Sanity-check: `git log --oneline | wc -l` (few dozen commits), `git ls-files` (expect
     exactly the 6 paths in table A under their OLD parent paths), current branch name. If the
     file set is wrong, STOP and report (do not re-filter).
  4. `git branch -m main`
  5. Restructure per table A: `mkdir -p src/oc_todo/workflows tests/smoke`; `git mv` each row
     (the 3 staged test files to their `migrated_*` names); remove the empty
     `src/agentic_scripts/` tree.
  6. Copy table B files from the parent working tree (plain copy).
  7. Apply the uniform rename to **every** `.py` in the new repo — git-moved table A files AND
     copied table B files: `sed -i 's/agentic_scripts/oc_todo/g'` over all `src/**/*.py` and
     `tests/**/*.py`. Verify: `grep -rn "agentic_scripts" src/ tests/` → no matches.
  8. Write table C files 1–7.
  9. `uv sync --extra dev`
  10. `uv run pytest -q` → **core suite green** (collected: 11 test modules — the 10 core unit
      modules incl. `test_git` + `test_github` + `smoke/test_smoke_base`; the 3 `migrated_*`
      files are NOT collected). If a copied core test fails for a reason beyond the rename,
      STOP and report — do not weaken the test.
  11. `uv run oc-todo --help` → argparse usage, exit 0.
  12. `git add -A && git commit -m "OC: Restructure into standalone oc-todo package (core + layout)"`
- **Notes:** ONE restructure commit on top of the filtered history. Parent must show no
  changes afterward.
- **Acceptance:**
  1. `git -C /workspace/Python/oc-todo log --oneline | tail -5` shows pre-spin-out oc-todo
     commits below the restructure commit — history preserved.
  2. `git branch --show-current` = `main`; `git status` clean; exactly one new commit on top of
     the filtered history.
  3. `git ls-files | sort` = the expected set (table A at new locations + table B + table C +
     `uv.lock`).
  4. `cd /workspace/Python/oc-todo && uv run pytest -q` → all pass, 0 failures/errors.
  5. `uv run oc-todo --help` exits 0; `grep -r "agentic_scripts" src/ tests/` → no matches.
  6. `bash -n scripts/setup.sh` → exit 0.
  7. Parent untouched: `git -C /workspace/Python/agentic_scripts status --short` → empty.

## Out of Scope

- Enabling the workflow / un-staging tests (Task 6); pushing (Task 7); full README (Task 6);
  any live run, cron/systemd install, parent modification.

## Notes

- `git filter-repo` prunes empty commits and drops the origin remote — expected. If
  `git-filter-repo` is not on PATH, `export PATH=$PATH:/root/.local/bin`; if still missing,
  report as an environment Blocker.
- `oc-todo: enabled: false` in the scaffold config is intentional and load-bearing (config
  loader import-checks enabled entries; keeps Task 5's suite scope to the core).
- The oc-todo workflow's shipped config has `repos: []` → even once enabled (Task 6) it is a
  no-op scan until the operator adds repos at cutover; the hermetic smoke test uses local
  fixture repos via `repo_urls` and never touches GitHub.
