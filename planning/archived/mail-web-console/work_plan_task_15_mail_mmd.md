# Task Plan: Mermaid diagram (docs/architecture/mail.mmd)

**Purpose:** Task 15 of 16 in the mail-web-console work plan: add the `mail-web` console pair to the standalone mail profile architecture diagram `docs/architecture/mail.mmd`, mirroring the inline copy that Task 14 already updated in README.md §10b.

## Objective

Modify `/workspace/docker/opencode_dock/docs/architecture/mail.mmd` (branch `feat/mail-web-console`; Task 14 committed) so the standalone diagram matches the README's updated inline mermaid block exactly (same node ids, labels, edges, classes), plus a syntax-sanity test.

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`, branch `feat/mail-web-console` (the ` M` autotask gitlink stays as-is; commit only `docs/architecture/mail.mmd` + your test; `OC:` prefix; push after).
- **READ FIRST (in this order):**
  1. `README.md` §10b's inline mermaid block (lines ~598–640 as committed by Task 14) — **this is your source of truth**: it now contains the new `MWN` subgraph (`WEB` node), `RLY`, `PUBPORT`, their edges, and the `class` assignments.
  2. `docs/architecture/mail.mmd` — the file you edit (current node set: `NET`/`MS`/`MSN` subgraph `mailsync_net`/`IDX`/`MKN` subgraph `mailkeeper_net`/`L1`/`DATA`/`OUT`/`RES` + edges + `classDef sealed/guard/locked` + `class …` assignments).
  3. If the two differ anywhere BEYOND the new console nodes (pre-existing drift), keep the `.mmd`'s existing lines as-is and port only the console additions in the `.mmd`'s style — and REPORT the drift in your result (do not silently "fix" pre-existing differences).
- **Additions to make (normative, matching Task 14's block):**
  - `subgraph MWN["mailweb_net (internal)"]` containing `WEB["mail-web<br/>web console, no egress"]`.
  - `RLY["mail-web-relay<br/>nginx-unprivileged<br/>:MAIL_WEB_PORT"]` and `PUBPORT[("MAIL_WEB_PUBLISH<br/>host IP:8766")]`.
  - Edges: `PUBPORT --> RLY -- "proxy" --> WEB` and `WEB -- "rw (actions)" --- DATA`.
  - Classes: `WEB` → `locked` (trusted, no egress), `RLY` → `guard` (relay) — extend the existing `class …` lines, do not redefine `classDef`.
  - Keep every pre-existing node/edge/class exactly as-is.
- **Sanity:** the file must stay valid mermaid flowchart (one `flowchart LR` header; balanced `subgraph`/`end`; node ids unique; no stray brackets). Rendering is a pending repo-wide item (`npx mermaid-cli` needs Chromium `--no-sandbox`, documented in the README) — do NOT attempt to render; the test is textual.

## Tasks

### Task 1: `docs/architecture/mail.mmd` (modify)
- **Do:** port the console additions from the README inline block into the `.mmd` per the additions above; keep the file's formatting style (indent, `<br/>` labels, class-line shape).

### Task 2: `tests/test_mail_mmd.sh` (create)
- **Do:** bash harness (PASS/FAIL, non-zero exit on failure): file starts with a `flowchart` header; `subgraph` count == `end` count (naive balance, comments excluded); the new ids exist: `WEB[`, `RLY[`, `PUBPORT[`, `MWN[` (subgraph id); the edge lines `PUBPORT --> RLY` and `WEB` ↔ `DATA` (with the `rw` label) exist; the `class` assignments include `WEB` (in the `locked` line) and `RLY` (in the `guard` line); all pre-existing ids still present (`NET`, `MS`, `MSN`, `EGR`, `SYNC`, `IDX`, `MKN`, `KEEP`, `GWM`, `L1`, `DATA`, `OUT`, `RES`); no duplicate id definitions (each node id's `[`/`[(` definition appears exactly once).
- **Acceptance:**
  1. `bash tests/test_mail_mmd.sh` → all PASS, exit 0.
  2. The `.mmd` and the README inline block now agree on the console nodes (report a quick id-set comparison you ran: extract ids from both, diff the console-related set).
  3. Repo diff = exactly the `.mmd` + your test file.

## Out of Scope
- Rendering the PNG (pending repo-wide item), editing README.md (Task 14's file — report drift only), other diagrams.

## Notes
- Result file: `planning/mail-web-console/dev_task_15_mail_mmd.md` (task number 15).
