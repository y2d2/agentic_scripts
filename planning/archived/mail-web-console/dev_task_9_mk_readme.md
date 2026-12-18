# dev Output — Task: mail-keeper README (web console section)

**Task:** #9    **Session:** ses_d7b3579beffeV6tNoYqGg0AI7d    **Date:** 2026-12-17
**Skills:** dev-agent-base, user-interaction-protocol

## Summary

Documented the committed `mail_keeper.web` console in the mail-keeper README on branch
`feat/web-console`. Added the normative `## Web console (mail_keeper.web)` section
(`### Endpoints`, `### Auth`, `### Environment`, `### Image (oc-mail-web)`,
`### Sync trigger ("sync now")`, `### Mail actions (write semantics)` + the one-line dock
10b cross-reference), in that order, matching the existing README's short-section/table
voice. Per the "update any existing package/file listing" clause, the pre-existing
`### Containers` table gained a `mail-web` row and the `### Files` table gained a
`docker/Dockerfile.web` row plus updated `sync-loop.sh` / `index-loop.sh` purpose text
(wake + g+w / xapian g+w). Every fact was verified against the committed code
(`web/__init__.py`, `web/api_read.py`, `web/api_write.py`, `docker/Dockerfile.web`,
`docker/sync-loop.sh`, `docker/index-loop.sh`) and the KB write-semantics entry, which the
README now cites. No code/plan conflicts were found (code and brief agreed throughout).
Created the bash grep harness `tests/test_readme_web.sh`, ran it to all-PASS, and committed
+ pushed the two files. The push unblocks the dock pin-bump (Task 16).

## Files

| File | Action | Why |
|---|---|---|
| `/workspace/Python/mail-keeper/README.md` | modify | New `## Web console (mail_keeper.web)` section (7 normative subsections + dock 10b pointer) + `mail-web` Containers row + `Dockerfile.web`/loop-behavior Files rows; +88/−2 lines, no existing section rewritten |
| `/workspace/Python/mail-keeper/tests/test_readme_web.sh` | create | bash grep harness (PASS/FAIL, non-zero exit on FAIL) for the section headings, key strings, KB citation, single-`## Web console` count, no-`TODO`/`FIXME`-in-diff, and heading-level consistency |

## Build / Tests

- `bash tests/test_readme_web.sh` (all 23 assertions): **PASS**, exit 0 —
  headings (7) present, key strings (11: `sync.trigger`, `MAIL_WEB_TOKEN`,
  `MAIL_SYNC_WAKE_INTERVAL`, `0.38.3`, `synchronize_flags=true`, `notmuch remove`,
  `notmuch new`, `re-downloaded`, `423`, `mailweb_session`, `12 h`) present, KB entry path
  cited, `## Web console` appears exactly once, no `TODO`/`FIXME` added to the diff, heading
  levels consistent. Verified before commit, from a foreign CWD, and after commit.
- Negative control (temporarily deleted `### Image (oc-mail-web)` and injected a `TODO`
  line, then restored): harness correctly reported 2 FAILs and exited 1 — the harness is
  live, not vacuous.
- `git diff --stat` (before commit): exactly `README.md` (+88/−2) and the new test file;
  no other repo file touched.
- `git commit` (2 files, `OC:` prefix) + `git push` to `origin/feat/web-console`: **PASS**
  (`8eca5a3..af52e7c`). Working tree clean after commit.

## Acceptance Verification

| # | Criterion (verbatim) | Result | Notes |
|---|---|---|---|
| 1. | `bash tests/test_readme_web.sh` → all PASS, exit 0. | PASS | 23/23 assertions, exit 0 (pre-commit, foreign CWD, and post-commit) |
| 2. | `git diff --stat` = exactly `README.md` (+ your test file); no other repo file touched. | PASS | `M README.md` (+88/−2) + untracked `tests/test_readme_web.sh`; `git status --porcelain` shows nothing else |
| 3. | The README renders as valid markdown (heading levels consistent with the file — no `###` before the new `##`). | PASS | harness awk check (code-fence-aware): no level skip, first heading h1; new `##` sits between `## Dock mode` and `## Mail backup`, all six `###` are its children |

## Blockers

None.

Note (not a blocker, flagging per dispatch instruction 2): no code/plan conflicts were
found — the committed code and the plan brief agreed on every documented fact (endpoint
shapes, auth flow, env defaults, image contents, wake/trigger contract, write semantics,
60 s timeout → 409, `notmuch remove` absent, lazy `notmuch new` cleanup, re-download with
fresh tags + new thread id). The KB entry
`/workspace/Research/containers-security/notmuch-0.38-3-write-path-semantics.md` is cited
in the `### Mail actions (write semantics)` subsection as the evidence base.

## Next Steps

- **Pushed tip SHA for the dock pin-bump (Task 16): `af52e7c`** — full
  `af52e7c208ccfb803ce6c2cd266a211bd4617020` on `feat/web-console`, commit message
  `OC: mail-web-console: README web-console section (endpoints/auth/env/image/trigger/write
  semantics) + grep harness`. `origin/feat/web-console` now points at it; Task 16 should
  pin the dock to `af52e7c`.
- Tasks 13 (.env.example) and 14 (dock README §10b) are independent of this push and can
  proceed; the dock README §10b "Web console" subsection should mirror the operator-facing
  enablement/publish/verify details this README now points to.
- The local `main` rewrite was left untouched (all work on `feat/web-console`).
