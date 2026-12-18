# Task Plan: Dock README §10b (web console documentation)

**Purpose:** Task 14 of 16 in the mail-web-console work plan: the operator-facing documentation of the console in the dock README's mail section — services, data modes (2770), the lock/trigger section, the env table, and a new "Web console" subsection covering enablement, browser access, sync-now semantics, and action semantics (incl. the delete re-download warning).

## Objective

Modify `/workspace/docker/opencode_dock/README.md` section 10b (branch `feat/mail-web-console`; Tasks 10–13 committed) so a fresh operator can enable and use the console from the docs alone (the plan's acceptance criterion), plus a grep test.

## Context

- **Repo/branch:** `/workspace/docker/opencode_dock`, branch `feat/mail-web-console` (the ` M` autotask gitlink stays as-is; commit only `README.md` + your test; `OC:` prefix; push after).
- **READ FIRST:** README.md lines ~590–728 (section 10b) — the exact tables you extend: **Services** (line ~633, 5 rows), **Data outside the workspace** (line ~643 — note the `2750` mode column you must correct), **Lock** (line ~654), **`.env` variables** (line ~662), **Setup and cutover** (line ~676 — step 5 names the verify checks), **`./dock mail` subcommands**, **Residual risks** (line ~709), **Known limitations** (line ~718). Also the mermaid block (line ~598) — the diagram file itself is Task 15; here only the prose around it changes.
- **Facts to document (all implemented by the other tasks — when in doubt, the compose/CLI code wins):**
  - `mail-web` (`oc-mail-web`): token-authenticated web console (search/read, sync-now, per-message actions) over the notmuch 0.38.3 index + Maildir; internal `mailweb_net` only (no egress, no gateway, no secrets); identity uid `MAIL_WEB_UID` (default 1005) in the mail group `MAIL_GID`; rw mounts of `backup/`+`notmuch/`+`run/` (the group-writable chain is what scopes its write access — see below).
  - `mail-web-relay`: nginx-unprivileged inbound-only on `mail_pub` + `mailweb_net`; publishes `MAIL_WEB_PUBLISH` (default `127.0.0.1:8766`); adds no auth (the app enforces bearer token / login cookie); DNS re-resolution survives mail-web restarts.
  - **Permission change (must be documented — it changes the data table):** `./dock init` now creates `backup/`, `notmuch/`, `run/` at **2770** (was 2750) — group-writable so the console's dedicated uid (same mail group) can write the trigger and perform actions; the sync/index/keeper containers are unaffected (keeper still mounts them read-only). `run/` also holds `sync.trigger` (web-written, sync-loop-consumed). Existing hosts: re-run `sudo ./dock init` (idempotent; existing content untouched).
  - **Trigger/wake:** "sync now" writes `run/sync.trigger`; `mail-sync` wakes every `MAIL_SYNC_WAKE_INTERVAL` (default 5 s) and runs the normal lock-guarded cycle; the trigger is consumed only when a cycle actually ran (busy → retried from the next interval — no lost trigger, never concurrent cycles); a trigger surviving a container restart causes at most one extra idempotent cycle (mbsync transfers only new/changed mail).
  - **Actions:** mark read/unread + flag/unflag = one `notmuch tag` op under `run/sync.lock` (busy → "busy — retry" error, nothing changed) updating BOTH the index tag and the Maildir filename (`synchronize_flags=true`); **delete is local-only**: the file is removed, the index entry is dropped on the next index cycle (≤ `MAIL_INDEX_INTERVAL`), the server copy is untouched and the message is **re-downloaded on the next mbsync pull** (`Sync Pull`, one-way) — the UI asks for confirmation with this warning; `notmuch remove` does not exist in notmuch 0.38.3 (hence the tag+unlink flow).
  - **Limitations (Known limitations additions):** index lag ≤ `MAIL_INDEX_INTERVAL` (a delete may still match search briefly; search results reflect the last `notmuch new`); date filter is a **year prefix only** (`after:`/`before:`/`last:` are refused — notmuch 0.38.3 silently misreads them as free text); HTML-only messages show extracted text with a visible label (no rendered HTML in v1); the status "newest mail" is an INBOX approximation; cleartext HTTP on the internal LAN (the token is the only secret — same posture as autotask).
  - **Residual risks additions:** the web console token is the sole auth for a network-reachable service (LAN, cleartext); the web uid's write scope over `backup/`/`notmuch/xapian`/`run/` (by design, group-gated, no secrets in that container).
  - **Inline mermaid block (lines ~598–629, part of README.md — YOURS to update; the standalone `docs/architecture/mail.mmd` is Task 15 and mirrors your result):** add `subgraph MWN["mailweb_net (internal)"]` with `WEB["mail-web<br/>web console, no egress"]`; `RLY["mail-web-relay<br/>nginx-unprivileged<br/>:MAIL_WEB_PORT"]`; `PUBPORT[("MAIL_WEB_PUBLISH<br/>host IP:8766")]`; edges `PUBPORT --> RLY -- "proxy" --> WEB` and `WEB -- "rw (actions)" --- DATA`; classes `WEB` → `locked`, `RLY` → `guard`. Keep every existing node/edge exactly as-is.
  - **Source branch line:** the section 10b intro currently says "branch `feat/dock-integration`" → update to "branch `main`" (the dock integration merged into main; the pin in the dock repo tracks it — Task 16).
  - **Verify range:** Setup-and-cutover step 5 and any other "[14a]-[14l]" reference → `[14a]-[14p]`.
- **New subsection `### Web console` (place after the `.env` variables table, before "Setup and cutover"):** enablement (it ships with the mail profile — `MAIL_AUTOSTART=1` + a `MAIL_WEB_TOKEN` ≥ 32 chars; `MAIL_WEB_PUBLISH` for the host address; defaults to loopback); browser access (open the publish URL → login form → paste the token → 12 h session cookie; curl works too with `Authorization: Bearer`); "sync now" semantics (wake ≤ 5 s, in-progress = the sync lock held by any container, restart re-fire note); action semantics with the **explicit delete re-download warning** (bold it); the limitations list above (short).
- **Do NOT** rewrite the other sections; additive rows/lines + the corrected branch/mode/verify-range strings.

## Tasks

### Task 1: `README.md` (modify)
- **Do:** per the facts above: Services +2 rows; data table `2750`→`2770` row text + the `sync.trigger` note; Lock section + the trigger paragraph; .env table +4 rows (`MAIL_WEB_PUBLISH`/`MAIL_WEB_PORT`/`MAIL_WEB_TOKEN`/`MAIL_WEB_UID` with defaults + the requirement condition); the new `### Web console` subsection; Setup step 5 verify range; Residual risks +2 bullets; Known limitations + the console bullets; the source-branch line; AND the inline mermaid block update per the "Inline mermaid block" fact above.

### Task 2: `tests/test_readme_mail_web.sh` (create)
- **Do:** bash grep harness (PASS/FAIL, non-zero exit on failure): `### Web console` heading present exactly once in §10b (between `## 10b` and `## 11`); Services table contains rows for `mail-web` and `mail-web-relay`; the data table contains `2770` (and no longer claims `2750` for backup/notmuch/run — assert the specific row text mentions 2770); `.env` table has all four `MAIL_WEB_*` keys; the string `sync.trigger` appears in the Lock section; `re-downloaded` (or "re-download") appears in the Web console subsection; "year" + prefix wording present (the date limitation); `[14a]-[14p]` appears and `[14a]-[14l]` does NOT remain anywhere in the file; the §10b intro line says branch `main` (and `feat/dock-integration` is gone from the intro — it may still appear historically in the Known limitations/other sections; assert only the intro line, located as the first line after `## 10b.`); `MAIL_WEB_TOKEN` requirement wording present (grep `REQUIRED` or `required` on that table row).
- **Acceptance:**
  1. `bash tests/test_readme_mail_web.sh` → all PASS, exit 0.
  2. `git diff --stat` = `README.md` (+ your test); no other section of the README changed (spot-check: `git diff README.md | grep '^- '` line count is small — report it; deletions should be only the branch-line/mode/verify-range corrections).

## Out of Scope
- The mermaid file (Task 15 — separate file), the mail-keeper README (Task 9), any other dock section, rendering `docs/architecture/mail.png` (already a documented pending item; leave its "render pending" note as-is).

## Notes
- The README is the single source operators read — the delete re-download warning MUST be visible in the Web console subsection (not buried in a table).
- Result file: `planning/mail-web-console/dev_task_14_dock_readme.md` (task number 14).
