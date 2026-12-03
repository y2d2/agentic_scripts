# Task Plan: mail-keeper — filtered history + standalone scaffold + core (Task 2)

**Purpose:** Create the standalone `mail-keeper` repo at `/workspace/Python/mail-keeper` with the
preserved git history of the mail files, the standalone package layout, the copied shared core,
and a green core test suite — no domain code enabled yet.

## Objective

Build `/workspace/Python/mail-keeper` (a brand-new git repo, branch `main`) that:
(1) carries the full pre-existing git history of the mail-keeper files from
`/workspace/Python/agentic_scripts` (via `git filter-repo`), (2) restructures that history into
the standalone layout `src/mail_keeper/…`, (3) carries a verbatim copy of the shared core
(scheduler/gate/lock, config, state, logging, agent runner, git helper, base protocol, noop)
under the `mail_keeper` package name, and (4) passes its core test suite hermetically. The
mail-keeper WORKFLOW module is moved (it lands in the tree from the filtered history) but is
NOT importable yet (its `mail` subpackage comes in Task 3) — the shipped config therefore keeps
it `enabled: false`, and its 6 domain test files are staged under a `migrated_` prefix so pytest
collection stays green.

## Context

- **Source repo (READ-ONLY — never modify):** `/workspace/Python/agentic_scripts`, branch
  `feature/roadmap-dev-workflow`, HEAD `485c686`. All paths below are relative to it unless
  prefixed.
- **Reference repo (READ-ONLY):** `/workspace/Python/autonomous_task_overview` — the local
  standalone shape precedent (own package with copied core, own `uv run <cli> run` cron entry,
  own `state/`/`logs/`/`sandbox/`).
- **Tools:** `git-filter-repo` at `/root/.local/bin/git-filter-repo`; `uv` 0.12.5; git 2.43.
  Parent history: 100 commits, ~6 MB — filtering is fast.
- **Load-bearing loader constraint:** `load_config` (config.py) **import-checks every enabled
  workflow entry's module** and raises `ConfigError` otherwise. So the scaffold's shipped
  `config/workflows.yaml` MUST list `mail-keeper` with `enabled: false` until Task 3 lands the
  `mail` subpackage and flips it.
- **Rename rule (uniform):** in every `.py`, `.yaml`, `.toml` moved or copied: textual
  `agentic_scripts` → `mail_keeper` (covers `from agentic_scripts…` imports, docstring
  references, the `monkeypatch.setattr("agentic_scripts.scheduler…", …)` strings in
  `tests/smoke/conftest.py`, and yaml `module:` values). In `.sh`/`.service`/`.md`: the
  hyphenated CLI name `agentic-scripts` becomes `mail-keeper`.
- **Commit conventions:** `OC:` prefix; new repo has NO remote yet — **do not push** in this
  task (Task 4 pushes). No destructive git operations anywhere.
- **Hermeticity:** all verification is via the pytest suite (the parent's tests are hermetic —
  tmp workspaces, injected clock/load, no real `opencode`, no network). No live runs.

### Files to carry into the new repo

**A. From the filtered history (git mv — preserves history):**
| From (parent path) | To (new repo path) |
|---|---|
| `src/agentic_scripts/mail/__init__.py` | `src/mail_keeper/mail/__init__.py` |
| `src/agentic_scripts/mail/reader.py` | `src/mail_keeper/mail/reader.py` |
| `src/agentic_scripts/mail/canary.py` | `src/mail_keeper/mail/canary.py` |
| `src/agentic_scripts/mail/prune.py` | `src/mail_keeper/mail/prune.py` |
| `src/agentic_scripts/mail/mail_search.py` | `src/mail_keeper/mail/mail_search.py` |
| `src/agentic_scripts/workflows/mail_keeper.py` | `src/mail_keeper/workflows/mail_keeper.py` |
| `tests/test_mail_canary.py` | `tests/migrated_test_mail_canary.py` (staged) |
| `tests/test_mail_keeper.py` | `tests/migrated_test_mail_keeper.py` (staged) |
| `tests/test_mail_prune.py` | `tests/migrated_test_mail_prune.py` (staged) |
| `tests/test_mail_reader.py` | `tests/migrated_test_mail_reader.py` (staged) |
| `tests/test_mail_search.py` | `tests/migrated_test_mail_search.py` (staged) |
| `tests/smoke/test_smoke_mail_keeper.py` | `tests/smoke/migrated_test_smoke_mail_keeper.py` (staged) |

**B. Copied from the parent HEAD (fresh copy + uniform rename — not in the filtered history):**
- `src/agentic_scripts/__init__.py` → `src/mail_keeper/__init__.py`
- `src/agentic_scripts/config.py` → `src/mail_keeper/config.py` (verbatim incl. the `OCTodo`
  parser — the mail repo's yaml simply omits that section; keeps the core copy uniform)
- `src/agentic_scripts/state.py` → `src/mail_keeper/state.py`
- `src/agentic_scripts/logging_setup.py` → `src/mail_keeper/logging_setup.py`
- `src/agentic_scripts/sessions.py` → `src/mail_keeper/sessions.py`
- `src/agentic_scripts/git.py` → `src/mail_keeper/git.py` (required by `base.py`'s lazy
  `WorkContext.git` import; the mail workflow never calls it)
- `src/agentic_scripts/agent.py` → `src/mail_keeper/agent.py`
- `src/agentic_scripts/scheduler.py` → `src/mail_keeper/scheduler.py`
- `src/agentic_scripts/cli.py` → `src/mail_keeper/cli.py`
- `src/agentic_scripts/__main__.py` → `src/mail_keeper/__main__.py`
- `src/agentic_scripts/workflows/__init__.py` → `src/mail_keeper/workflows/__init__.py`
- `src/agentic_scripts/workflows/base.py` → `src/mail_keeper/workflows/base.py`
- `src/agentic_scripts/workflows/noop.py` → `src/mail_keeper/workflows/noop.py`
- `tests/conftest.py` → `tests/conftest.py`
- `tests/test_config.py` → `tests/test_config.py`
- `tests/test_state.py` → `tests/test_state.py`
- `tests/test_agent.py` → `tests/test_agent.py`
- `tests/test_gate.py` → `tests/test_gate.py`
- `tests/test_lock.py` → `tests/test_lock.py`
- `tests/test_sessions.py` → `tests/test_sessions.py`
- `tests/test_git.py` → `tests/test_git.py`
- `tests/test_scheduler.py` → `tests/test_scheduler.py`
- `tests/test_base_noop.py` → `tests/test_base_noop.py`
- `tests/smoke/conftest.py` → `tests/smoke/conftest.py`
- `tests/smoke/test_smoke_base.py` → `tests/smoke/test_smoke_base.py`

**DO NOT copy:** `src/agentic_scripts/github.py`, `tests/test_github.py`,
`src/agentic_scripts/workflows/oc_todo.py`, `tests/test_oc_todo*.py`,
`tests/smoke/test_smoke_oc_todo.py`, `src/agentic_scripts/workflows/mail_keeper.py` (it comes
from the filtered history, not as a copy).

**C. New project files (written fresh):**
1. `pyproject.toml` — modeled on the parent's:
   - `[project]` name `"mail-keeper"`, version `"0.1.0"`, requires-python `">=3.12"`,
     dependencies `pyyaml>=6`, `psutil>=5`, `python-dotenv>=1`;
     `[project.optional-dependencies] dev = pytest>=8, ruff>=0.5`;
     `[project.scripts]` `mail-keeper = "mail_keeper.cli:main"` (the `mail-search` entry is
     added in Task 3, when its module lands — do NOT declare it yet);
     `[build-system]` hatchling; `[tool.hatch.build.targets.wheel] packages =
     ["src/mail_keeper"]`; ruff (target py312, line-length 100, select E,F,I,UP,W);
     `[tool.pytest.ini_options] testpaths = ["tests"]`.
2. `config/workflows.yaml` — copy the parent's `machine:`, `agent:`, `paths:` sections verbatim
   (same values/comments); `admin_repo: /workspace/Obsidian/ARP_roadmap`; NO `oc_todo` section;
   `workflows:` with exactly two entries:
   - `noop`: `enabled: true`, `module: mail_keeper.workflows.noop`, `agent: null`
   - `mail-keeper`: `enabled: false`  ← **load-bearing: flipped to true in Task 3**,
     `module: mail_keeper.workflows.mail_keeper`, `agent: mail-keeper`
3. `.gitignore` — same as the parent's (`.venv/`, `__pycache__/`, `*.pyc`, `.pytest_cache/`,
   `.ruff_cache/`, `logs/`, `state/`, `sandbox/`, `.env`, `.env.local`).
4. `.env.example` — ONLY the parent's `MAIL_*` block (the 4 commented vars
   `MAIL_INDEX_DB`, `MAIL_MAIL_ROOT`, `MAIL_OWNER_ADDRESS`, `MAIL_PROCESSED_LOG`); no
   `GITHUB_PAT` line (this workflow opens no PRs).
5. `scripts/setup.sh` — adapt the parent's `scripts/setup.sh` (same structure, `set -euo
   pipefail`, `[OK]/[WARN]/[FAIL]` style, idempotent): ROOT-relative; step 1 uv check; step 2
   `uv sync --extra dev`; step 3 create 0600 `.env` from `.env.example` if absent (no
   GITHUB_PAT check); step 4 admin_repo check (read from `config/workflows.yaml`, warn if not a
   git repo); step 5 agent check for the one registered enabled agent-backed workflow
   (`mail-keeper` → `~/.config/opencode/agents/mail-keeper.md` — note: at scaffold time the
   workflow is `enabled: false`, so the data-driven loop prints no lines and passes trivially);
   step 6 runtime dirs (`state/`, `logs/`, `sandbox/`); step 7 timer — systemd→cron detection
   exactly like the parent, but the cron line is
   `*/30 * * * * cd $ROOT && PATH=/root/.opencode/bin:/root/.local/bin:/usr/local/bin:/usr/bin:/bin /root/.local/bin/uv run mail-keeper run >> $ROOT/logs/cron.log 2>&1`
   with marker comment `# mail-keeper`; step 8 summary. **Do NOT run it** (no enablement in this
   run) — syntax-check only (`bash -n`).
6. `systemd/mail-keeper.service` + `systemd/mail-keeper.timer` — adapt the parent's
   `systemd/agentic-scripts.{service,timer}`: unit names `mail-keeper.*`, ExecStart command
   `uv run mail-keeper run`, keep the `__ROOT__` placeholder convention.
7. `README.md` — a stub (a few lines): repo name/purpose ("standalone mail-keeper workflow,
   spun out of agentic_scripts 2026-12-03"), status line ("NOT YET ENABLED — no cron entry, no
   state; see the spin-out cutover checklist in agentic_scripts
   `planning/spin-out-mail-oc-todo/cutover_checklist.md`"), the setup command
   (`bash scripts/setup.sh`, not yet run). Task 3 replaces it with the full README.
8. `uv.lock` — generated by `uv sync --extra dev` (commit it; the parent tracks its lockfile).

## Tasks

### Task 2a: Filtered clone + restructure commit
- **Files:** the new repo (create)
- **Do:**
  1. `git clone --no-local --branch feature/roadmap-dev-workflow /workspace/Python/agentic_scripts /workspace/Python/mail-keeper`
     (fail if `/workspace/Python/mail-keeper` already exists — report as Blocker, do not delete it)
  2. `cd /workspace/Python/mail-keeper && git filter-repo --force --path src/agentic_scripts/mail --path src/agentic_scripts/workflows/mail_keeper.py --path tests/test_mail_canary.py --path tests/test_mail_keeper.py --path tests/test_mail_prune.py --path tests/test_mail_reader.py --path tests/test_mail_search.py --path tests/smoke/test_smoke_mail_keeper.py`
  3. Sanity-check the filtered repo: `git log --oneline | wc -l` (expect a few dozen — only
     commits touching the mail paths survive), `git ls-files` (expect exactly the 12 paths in
     table A, under their OLD parent paths), `git branch --show-current` (the cloned branch name).
     If the file set is wrong, STOP and report (do not re-filter).
  4. `git branch -m main`
  5. Restructure per table A: `mkdir -p src/mail_keeper/mail src/mail_keeper/workflows
     tests/smoke`; `git mv` each row (the 6 staged test files go to their `migrated_*` names);
     remove the now-empty `src/agentic_scripts/` tree.
  6. Copy table B files from the parent working tree (plain copy).
  7. Apply the uniform rename to **every** `.py` in the new repo — the git-moved table A files
     (`src/mail_keeper/mail/*`, `src/mail_keeper/workflows/mail_keeper.py`, the 6 staged test
     files) AND the copied table B files: `sed -i 's/agentic_scripts/mail_keeper/g'` over all
     `src/**/*.py` and `tests/**/*.py`. (This makes the git-moved workflow module import
     `mail_keeper.config` / `mail_keeper.mail.*` and the staged tests import
     `mail_keeper.*` — all ready for Task 3.) Verify: `grep -rn "agentic_scripts" src/ tests/`
     → no matches.
  8. Write table C files 1–7.
  9. `uv sync --extra dev` (creates `.venv/`, `uv.lock`)
  10. `uv run pytest -q` → **core suite green** (collected: 10 test modules — the 9 core unit
     modules + `smoke/test_smoke_base`; the 6 `migrated_*` files are NOT collected). If a
     copied core test fails for a reason beyond the rename (e.g. it references a workflow that
     moved), STOP and report — do not weaken the test.
  11. `uv run mail-keeper --help` → argparse usage, exit 0.
  12. `git add -A && git commit -m "OC: Restructure into standalone mail-keeper package (core + layout)"`
- **Notes:** Keep the restructure as ONE commit on top of the filtered history. The parent repo
  must show no changes afterward (`git -C /workspace/Python/agentic_scripts status` clean).
- **Acceptance:**
  1. `git -C /workspace/Python/mail-keeper log --oneline | tail -5` shows pre-spin-out mail
     commits (e.g. the original mail-keeper build commits) below the restructure commit —
     history preserved.
  2. `git -C /workspace/Python/mail-keeper branch --show-current` = `main`; `git status` clean;
     exactly one new commit on top of the filtered history.
  3. `git -C /workspace/Python/mail-keeper ls-files | sort` = the expected set (table A paths at
     their new locations + table B files + table C files + `uv.lock`).
  4. `cd /workspace/Python/mail-keeper && uv run pytest -q` → all pass, 0 failures/errors.
  5. `uv run mail-keeper --help` exits 0; `grep -r "agentic_scripts" src/ tests/` → no matches.
  6. `bash -n scripts/setup.sh` → exit 0.
  7. Parent untouched: `git -C /workspace/Python/agentic_scripts status --short` → empty.

## Out of Scope

- The `mail` subpackage domain code is already in the tree (filtered history) but NOT renamed/
  enabled — its test files stay staged; enabling happens in Task 3.
- Pushing (Task 4), full README (Task 3), any live run, any cron/systemd installation, any
  change to the parent repo.

## Notes

- `git filter-repo` prunes commits that become empty and drops the origin remote — expected.
  If `git filter-repo` is not found, report as an environment Blocker (it is installed at
  `/root/.local/bin/git-filter-repo` — check `export PATH=$PATH:/root/.local/bin`).
- The scaffold's `config/workflows.yaml` `mail-keeper: enabled: false` is intentional and
  load-bearing (config loader import-checks enabled entries). Do not "fix" it to `true`.
- `uv sync` in the new repo is isolated (`/workspace/Python/mail-keeper/.venv`) — it never
  touches the parent's venv.
