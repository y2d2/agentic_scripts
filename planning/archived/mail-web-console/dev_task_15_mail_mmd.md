# dev Output — Task: mail_mmd

**Task:** #15    **Session:** ses_d7c216a24ffeGCegW3OlFkZniL    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol, sub-agent-communication, git-workflow

## Summary

Task 15 (of 16) — added the `mail-web` console pair to the standalone mail profile
architecture diagram `docs/architecture/mail.mmd`, mirroring the inline copy Task 14
already committed in `README.md` §10b (parse-verified with mermaid 11.17.2), plus a
textual syntax-sanity harness.

Working in `/workspace/docker/opencode_dock` on branch `feat/mail-web-console`
(Task 14 `080357b` already committed/pushed at start). The pre-existing
` M autonomous_task_overview (new commits)` submodule checkout was left exactly as-is;
`git add -A` was never used.

**Source-of-truth handling.** I read `README.md` §10b's inline mermaid block first (the
normative reference), then `docs/architecture/mail.mmd`. The `.mmd` is a **richer**
diagram than the README block: it carries extra pre-existing nodes/edges not present in
the README (`DOCK` CLI host node, `POL` policy node, `LLMNET` subgraph wrapping `L1`,
dotted `DATA⇄KEEP` lock edge and `DOCK⇢KEEP` CLI edge) and uses fuller labels. Per the
plan's rule ("if the two differ anywhere BEYOND the new console nodes, keep the `.mmd`'s
existing lines as-is and port only the console additions in the `.mmd`'s style — and
REPORT the drift"), I made **additive-only** edits: every pre-existing line was left
byte-for-byte untouched, and I inserted only the console additions in the `.mmd`'s
formatting style (4-space indent, `<br/>` labels, `direction TB` inside the new subgraph,
appended to the existing `class …` lines without redefining any `classDef`).

**Additions made (matching Task 14's block exactly — ids, labels, edges, classes):**
- `subgraph MWN["mailweb_net (internal)"]` (with `direction TB`, matching the file's
  subgraph style) containing
  - `WEB["mail-web<br/>web console, no egress"]`
  - `RLY["mail-web-relay<br/>nginx-unprivileged<br/>:MAIL_WEB_PORT"]`
- `PUBPORT[("MAIL_WEB_PUBLISH<br/>host IP:8766")]`
- Edges: `PUBPORT --> RLY -- "proxy" --> WEB` and `WEB -- "rw (actions)" --- DATA`
- Class extensions (existing lines extended, no `classDef` redefined):
  - `class MSN,MKN,MWN,LLMNET,IDX sealed;` (added `MWN`)
  - `class EGR,GWM,RLY guard;` (added `RLY`)
  - `class SYNC,KEEP,WEB locked;` (added `WEB`)

**Pre-existing drift reported (NOT "fixed"):** the `.mmd` and the README §10b block
differ beyond the console nodes — the `.mmd` has `DOCK`, `POL`, `LLMNET` and dotted
edges the README block omits, and uses longer labels on the shared nodes. These
differences predate this task and were preserved exactly; only the console set was
ported. See the id-set comparison under Acceptance #2.

## Files
| File | Action | Why |
|---|---|---|
| `docs/architecture/mail.mmd` | modify | Add the console pair (MWN subgraph with WEB/RLY, PUBPORT node), the two console edges, and the class assignments (MWN→sealed, RLY→guard, WEB→locked), mirroring README §10b; all pre-existing lines untouched. |
| `tests/test_mail_mmd.sh` | create | Bash PASS/FAIL harness (non-zero exit on failure): flowchart header, balanced subgraph/end, new console ids, the two console edge lines, class assignments, all pre-existing ids, and no duplicate id definitions. |

## Build / Tests
- `bash tests/test_mail_mmd.sh`: **PASS** — 27 passed, 0 failed, exit 0 (run from repo
  root; harness `cd`s to repo root itself).
- Harness negative self-check: **PASS** — copied the harness into a scratch dir with a
  deliberately broken `.mmd` (removed the `rw` edge, dropped `RLY` from the guard class,
  added a duplicate `WEB` def); the harness reported exactly those 3 FAILs and exited 1,
  confirming the checks are real (not vacuous). Scratch dir removed.
- Mermaid PNG render: **skipped intentionally** — per plan, rendering is a pending
  repo-wide item (`npx mermaid-cli` needs Chromium `--no-sandbox`, documented in README
  §10b); the test is textual. No render attempted.
- Commit + push: **PASS** — committed only `docs/architecture/mail.mmd` +
  `tests/test_mail_mmd.sh` with `OC:` prefix on `feat/mail-web-console` and pushed
  (branch now up to date with origin). Own commit referenced by message only:
  "OC: mail-web-console: mail.mmd web console diagram (MWN/WEB/RLY/PUBPORT) + textual
  syntax-sanity harness" (see `git log`).

## Acceptance Verification
| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_mail_mmd.sh` → all PASS, exit 0. | PASS | 27 passed, 0 failed; exit 0. (Also proven to FAIL correctly on a corrupted input — see Build/Tests negative self-check.) |
| 2. | The `.mmd` and the README inline block now agree on the console nodes (report a quick id-set comparison you ran: extract ids from both, diff the console-related set). | PASS | Id-set comparison (console-related set) run below. Console set `{MWN, WEB, RLY, PUBPORT}` is defined exactly once in BOTH the `.mmd` and the README §10b block, and the exact label strings for all four match verbatim between the two. The README §10b block's id set is a strict subset of the `.mmd`'s id set (README has no ids the `.mmd` lacks); the only `.mmd`-only ids are the pre-existing `DOCK`, `LLMNET`, `POL` — the documented drift, not console nodes. |
| 3. | Repo diff = exactly the `.mmd` + your test file. | PASS | `git status` after the edits showed only ` M docs/architecture/mail.mmd` and `?? tests/test_mail_mmd.sh` besides the pre-existing ` M autonomous_task_overview (new commits)` submodule (left as-is). Commit contained exactly those two files (`2 files changed`); submodule was never `git add`ed. |

**Id-set comparison detail (Acceptance #2).** Extracted node/subgraph ids
(`ID[`/`ID((` definitions and `subgraph ID[` lines) from `docs/architecture/mail.mmd`
(20 ids) and from the `README.md` §10b inline mermaid block (17 ids, section-scoped):

- Console set present in BOTH (each exactly once): `PASS MWN`, `PASS WEB`, `PASS RLY`, `PASS PUBPORT`.
- Exact label strings present in both files: `PASS WEB["mail-web<br/>web console, no egress"]`, `PASS RLY["mail-web-relay<br/>nginx-unprivileged<br/>:MAIL_WEB_PORT"]`, `PASS PUBPORT[("MAIL_WEB_PUBLISH<br/>host IP:8766")]`, `PASS subgraph MWN["mailweb_net (internal)"]`.
- `comm -13` (ids in README block but not in `.mmd`): **empty** — the `.mmd` covers every README console id.
- `comm -23` (ids in `.mmd` but not in README block): `DOCK`, `LLMNET`, `POL` — pre-existing, non-console, preserved as-is (see drift note in Summary).

## Blockers
None.

## Next Steps
- Task 15 complete and pushed. Ready for the orchestrator to verify acceptance and
  proceed to Task 16 (the final task of 16) in the mail-web-console work plan.
- Optional (out of scope, flag for the global plan): the standalone `mail.mmd` still
  intentionally carries pre-existing nodes/edges the README §10b block omits (`DOCK`,
  `POL`, `LLMNET`, dotted edges) and uses fuller labels. If the orchestrator later wants
  the `.mmd` and the README block to be byte-identical (not just console-agreeing), that
  would be a separate harmonization task — I did not "fix" it per the plan's explicit
  instruction.
- PNG rendering of `mail.mmd` remains a pending repo-wide item (`npx mermaid-cli` with
  Chromium `--no-sandbox`); not attempted here.

## Follow-up

**Date:** 2026-12-17 (same session) — orchestrator-requested one-label update.

- **Change:** the pre-existing DOCK dotted edge label in `docs/architecture/mail.mmd`
  (line 49) updated from `verify [14a-l]` to `verify [14a]-[14p]` — the `dock` CLI's
  `verify_mail` implements `[14a]-[14p]` (Task 12) and README §10b documents that range
  (Task 14), so the label was stale. Exactly one line changed (`git diff`: 1 insertion,
  1 deletion); nothing else in the file touched, including all Task 15 additions.
- **Harness:** `bash tests/test_mail_mmd.sh` → 27 passed, 0 failed, exit 0. The harness
  does not assert on that label (no `14a` reference in the test), so no assertion
  update was needed.
- **Commit:** `ece96ab` — "OC: mail-web-console: mail.mmd DOCK edge label — verify
  range is [14a]-[14p] (web console checks)" — only `docs/architecture/mail.mmd`
  committed, pushed to `feat/mail-web-console`; the ` M autonomous_task_overview`
  gitlink left as-is.
