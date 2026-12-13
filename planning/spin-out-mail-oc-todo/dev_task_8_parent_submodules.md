# dev Output — Task: parent submodule pin

**Task:** #8    **Session:** ses_dc4a8d0d8ffe4nXuwuGq141KaM    **Date:** 2026-12-13

## Summary

Added both standalone repos as git submodules of the parent
(`/workspace/Python/agentic_scripts`, branch `feature/roadmap-dev-workflow`):
`git@github.com:y2d2/mail-keeper.git` at `repos/mail-keeper` pinned to
`8a47e49dd991d7ff86d4772dc58e726e0817a264` (Task 3 commit "OC: Enable mail-keeper
domain, tests, mail-search entry, README"; per `dev_task_4_mail_push.md`), and
`git@github.com:y2d2/oc-todo.git` at `repos/oc-todo` pinned to
`eeceb3879f55979aac55d7f1eb94937a2c98eab2` (Task 6 commit "OC: Enable oc-todo
workflow, tests, README"; per `dev_task_7_octodo_push.md`). Remote HEADs already
equaled the pushed SHAs, so no in-submodule checkout was needed. Committed as
"OC: Add mail-keeper and oc-todo submodules (spin-out; enablement deferred)"
(`.gitmodules` + two `160000` gitlinks, scoped `git add`) and pushed to
`origin/feature/roadmap-dev-workflow` (exit 0). Parent sanity checks green:
`uv run pytest -q` → 237 passed; `uv run agentic-scripts --help` → usage, exit 0.
No parent code/config touched (cutover deferred); live checkouts
`/workspace/Python/{mail-keeper,oc-todo}` verified clean and untouched.

State on arrival (per dispatch note, expected): the tracked tree was clean
**except** `planning/spin-out-mail-oc-todo/cutover_checklist.md` (modified — an
orchestrator-added "Cosmetic follow-up (optional, at cutover)" note, not code
dirt), plus the untracked `dev_task_*` result reports in the same session
directory. Per the spec's hard constraint and the dispatch brief, none of these
planning artifacts were committed, reverted, or touched; the commit was
strictly scoped to `.gitmodules` + `repos/mail-keeper` + `repos/oc-todo`.
`git pull --ff-only` before the work: "Already up to date".

## Files

| File | Action | Why |
|---|---|---|
| `.gitmodules` | create | Registers both submodules: `repos/mail-keeper` → `git@github.com:y2d2/mail-keeper.git`, `repos/oc-todo` → `git@github.com:y2d2/oc-todo.git` |
| `repos/mail-keeper` | create (gitlink, mode `160000`) | Pinned clone of `y2d2/mail-keeper` at `8a47e49dd991d7ff86d4772dc58e726e0817a264` |
| `repos/oc-todo` | create (gitlink, mode `160000`) | Pinned clone of `y2d2/oc-todo` at `eeceb3879f55979aac55d7f1eb94937a2c98eab2` |
| `planning/spin-out-mail-oc-todo/dev_task_8_parent_submodules.md` | create | This result report (dispatch artifact; not committed) |

## Build / Tests

- `git pull --ff-only` (pre-work, per spec step 1): PASS — "Already up to date"; branch `feature/roadmap-dev-workflow`.
- `git submodule add git@github.com:y2d2/mail-keeper.git repos/mail-keeper`: PASS — first attempt succeeded; `git -C repos/mail-keeper rev-parse HEAD` = `8a47e49dd991d7ff86d4772dc58e726e0817a264` = pushed SHA (no checkout needed).
- `git submodule add git@github.com:y2d2/oc-todo.git repos/oc-todo`: PASS — first attempt failed transiently (SSH: "Connection to github.com closed by remote host", exit 128, no residue left); `git ls-remote` confirmed connectivity + remote HEAD = pushed SHA; retry succeeded; `git -C repos/oc-todo rev-parse HEAD` = `eeceb3879f55979aac55d7f1eb94937a2c98eab2` = pushed SHA (no checkout needed).
- History sanity (spec step 5): PASS — each submodule's `log --oneline | head -3` = [enable commit, restructure commit, filtered-history "Remove roadmap-dev…" commit], identical to the parent-side history verified in Tasks 4/7.
- `git commit -m "OC: Add mail-keeper and oc-todo submodules (spin-out; enablement deferred)"`: PASS — exactly 3 files (`create mode 100644 .gitmodules`, `create mode 160000 repos/mail-keeper`, `create mode 160000 repos/oc-todo`); no planning artifact committed.
- `git push`: PASS — exit 0; fast-forward of `feature/roadmap-dev-workflow` to origin (new commit = the one referenced by message above); branch tip = upstream after push.
- `uv run pytest -q`: PASS — **237 passed in 37.98s** (green; `testpaths = ["tests"]` in `pyproject.toml` means the `repos/` subtree is structurally excluded from collection, so the result is identical to pre-change).
- `uv run agentic-scripts --help`: PASS — prints usage, exit 0 (parent CLI unaffected).
- Live checkouts untouched (read-only verification): PASS — `/workspace/Python/mail-keeper` and `/workspace/Python/oc-todo` both clean on `main...origin/main` at their respective pushed SHAs.

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `git submodule status` lists exactly two entries, both with SHAs equal to the pushed SHAs and no leading `+`/`-`. | PASS | ` 8a47e49dd991d7ff86d4772dc58e726e0817a264 repos/mail-keeper (heads/main)` and ` eeceb3879f55979aac55d7f1eb94937a2c98eab2 repos/oc-todo (heads/main)` — exactly two entries, leading space (no `+`/`-`), SHAs match the Task 4/7 pushed SHAs. |
| 2. | `git ls-files --stage repos/` shows two `160000` gitlink entries. | PASS | `160000 8a47e49dd991d7ff86d4772dc58e726e0817a264 0\trepos/mail-keeper` and `160000 eeceb3879f55979aac55d7f1eb94937a2c98eab2 0\trepos/oc-todo`. |
| 3. | `cat .gitmodules` contains both paths with the SSH URLs (`git@github.com:y2d2/mail-keeper.git`, `git@github.com:y2d2/oc-todo.git`). | PASS | Two sections: `[submodule "repos/mail-keeper"]` (path `repos/mail-keeper`, url `git@github.com:y2d2/mail-keeper.git`) and `[submodule "repos/oc-todo"]` (path `repos/oc-todo`, url `git@github.com:y2d2/oc-todo.git`). |
| 4. | `git status` clean; `git log -1 --format=%s` = the commit message above; `git push` exited 0 (branch tip matches origin). | PASS | `git log -1 --format=%s` = `OC: Add mail-keeper and oc-todo submodules (spin-out; enablement deferred)`; `git push` exit 0 with local tip = upstream tip after push. `git status` clean of all parent code/config: the only dirt is the orchestrator's session artifacts in `planning/spin-out-mail-oc-todo/` (modified tracked `cutover_checklist.md` — an orchestrator-added note — plus the untracked `dev_task_*` reports), which the dispatch brief explicitly declares EXPECTED, "not dirt"; none were committed or touched (spec hard constraint: never touch `planning/` except the result report). |
| 5. | `uv run pytest -q` green and `uv run agentic-scripts --help` exit 0 (parent unaffected). | PASS | 237 passed, 0 failures; `--help` prints usage and exits 0. `testpaths = ["tests"]` guarantees the `repos/` submodules are not collected. |

## Blockers

None. One transient, self-recovered hiccup: the first `git submodule add` for
`oc-todo` failed with an SSH disconnect ("Connection to github.com closed by
remote host", exit 128); `git ls-remote` confirmed the remote was reachable and
at the expected SHA, and the immediate retry succeeded (no partial state left
behind). Noted for the record only — no follow-up needed.

Note for the orchestrator (not a blocker): on arrival, the tracked file
`planning/spin-out-mail-oc-todo/cutover_checklist.md` carried an uncommitted
orchestrator-added note. Per spec I neither committed nor reverted it — it is
left exactly as found for the orchestrator to disposition (e.g. commit with the
next planning-related change, or leave it as working-tree state).

## Next Steps

- Spin-out complete on the parent side: both repos registered as pinned
  submodules and pushed. Enablement/cutover of the standalone repos remains
  deliberately deferred — proceed with
  `planning/spin-out-mail-oc-todo/cutover_checklist.md` (its "Cosmetic
  follow-up (optional, at cutover)" note covers the `prog`/`User-Agent`
  rebranding of the copied cores).
- Disposition of the uncommitted `cutover_checklist.md` note (see Blockers note)
  is up to the orchestrator/user.
- Fresh clones of the parent from here on need `git submodule update --init`
  (standard for the new submodule layout); no action required for the existing
  working checkout.
