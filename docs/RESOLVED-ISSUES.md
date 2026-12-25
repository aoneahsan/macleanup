# Resolved Issues

### ISSUE-008 — An unattended dry run left out steps the same run with --yes carries out

**Resolved:** 2026-12-25 · fixed in 5.3.3 · **Status:** RESOLVED · **Reported:** 2026-12-25, found while recapturing the desktop walkthrough · **Severity:** high

**Symptom.** `--only 19 --dry-run` listed nothing; `--only 19 --yes` deleted the browser caches. Same for sections 1 (all simulator data), 2 (Gradle distributions), 4, 11, 14 and 27. The desktop app previews without `--yes` and runs with it, so its ledger said "Nothing listed".

**Cause.** `confirm` and `confirm_yes` declined every question in batch mode, also in a dry run.

**Fix.** Both answer yes in an unattended dry run (`lib/01-migrate-legacy-data-dir.sh`). Section 14 lists its folder. Proven on a sample home: 0 items before, 3 items (1.5 GB) after for section 19, and no file changed.

### ISSUE-003 — `engines.node: ">=14"` is declared but not exercised

**Affected version:** 4.6.1
**Severity:** Low — a wrong floor here produces a confusing failure rather than a clean `EBADENGINE`.

**Symptom.** `package.json` declares `"engines": { "node": ">=14" }`. Nothing verifies that claim: there is
no `.nvmrc`, no CI matrix, and no test run on Node 14. The launcher is only ever executed on the maintainer's
current Node (24.x at the time of writing).

**Root cause.** The floor appears to have been chosen by inspection rather than measurement. Reading
`bin/macleanup.js`, the syntax used (spread in an array literal, `Object.assign`, `catch (_)` with a
binding, `require`) is all ES2015-or-earlier and *should* run on Node 14, so the declaration is plausible —
but "plausible" is not "verified".

**Suggested fix.** Either run the launcher once under Node 14 and record the result, or raise the floor to a
version actually supported and tested. **Raising the floor is a breaking change** (a consumer on an older
Node would newly fail `EBADENGINE`), so it belongs in a major bump, not a patch. Adding an `.nvmrc` pinning
the development version would also close the gap the metadata contract expects.

**Reporter:** package-standard audit, 2026-07-25.

**Resolved:** 2026-10-30 in 5.1.0. `npx -p node@14 node bin/macleanup.js --version` printed `macleanup 5.0.0` under Node v14.21.3 on macOS x86_64, so the floor is measured, not assumed. `.nvmrc` pins the development Node (26).

---

### ISSUE-004 — `main` points at the CLI launcher, so `require('macleanup')` runs the cleanup tool

**Affected version:** 4.6.1
**Severity:** Medium — an unusual but genuinely destructive footgun.

**Symptom.** `package.json` sets `"main": "bin/macleanup.js"`. That file is not a module — it exports
nothing and, on load, spawns `macleanup.sh` with `stdio: 'inherit'` and the parent's `process.argv`. So
`require('macleanup')` or `import 'macleanup'` from any Node program launches the interactive cleanup tool as
an import side effect, inheriting whatever argv the host process happens to have. A tool that scans
`node_modules` for importable entry points would trigger it.

**Root cause.** `main` was set alongside `bin` for a package that has no library surface. The README now
states plainly that there is no programmatic API.

**Suggested fix.** Remove `main` entirely. A `bin`-only package is well-formed, and `require('macleanup')`
would then fail fast with a resolution error instead of executing a destructive tool.

> **This needs an owner decision before it is changed.** `main` is a published entry point, and removing one
> is a compatibility change even when — as here — the behaviour it enables is undesirable. It was left
> untouched in the 2026-07-25 audit for that reason.

**Reporter:** package-standard audit, 2026-07-25.

**Resolved:** 2026-10-29 · released in 5.0.0. `main` was removed in the one-name major release; `require('macleanup')` now fails with a resolution error.

---

### ISSUE-001 — Section 10 (Empty Trash) is permanently destructive but not deep-gated, so `--profile minimal --yes` empties the Trash unattended

**Resolved:** 2026-10-23 · released in 4.7.0

**Affected version:** 4.6.1 (present since profiles were added in 4.3.0)
**Severity:** High — irreversible data loss with no second opt-in.

**Symptom.** `macleanup --profile minimal --yes` empties the user's Trash without any gate beyond `--yes`.
Everything in the Trash is permanently gone, including items a user had deliberately parked there for
recovery — possibly items macleanup itself put there during an earlier section-21 or section-24 run.

**Repro.**

```bash
macleanup --profile minimal --yes     # Trash is emptied
```

**Root cause.** Three facts combine, each individually reasonable:

- `macleanup.sh:896` — `minimal)` resolves to sections `5,7,8,9,10`, and section 10 is *Empty Trash*.
- `macleanup.sh:3293` — `DEEP_INTERACTIVE_SECTIONS=" 6 11 14 21 24 "`. **Section 10 is not in the set**,
  so it does not require `--i-understand-deep`.
- `confirm()` — `if (( ASSUME_YES )); then return 0; fi` returns true unconditionally, so section 10's own
  `confirm "Empty Trash (…)? This is irreversible."` is auto-accepted by `--yes`.

The deep-gate set is otherwise well chosen; section 10 looks like an omission, since it is the only
*permanently* destructive section reachable from a named profile.

**Suggested fix.** Either (a) add `10` to `DEEP_INTERACTIVE_SECTIONS` so `--yes` alone cannot empty the
Trash, or (b) remove section 10 from the `minimal` profile — a "quick, mostly-safe weekly sweep" arguably
should not contain the one irreversible section. (a) is the safer change and matches how 11/14/24 are already
treated. Both are behaviour changes and would want a minor bump plus a changelog note.

**Interim mitigation.** Documented in the README's tier table as a `[!WARNING]` (2026-07-25) so the behaviour
is at least not a surprise.

**Reporter:** package-standard audit, 2026-07-25.

---

### ISSUE-002 — Denying macOS Automation access silently downgrades sections 21 and 12 from move-to-Trash to permanent delete

**Resolved:** 2026-10-23 · released in 4.7.0

**Affected version:** 4.6.1
**Severity:** High — the documented safety guarantee ("apps are moved to Trash, you can recover") stops
holding, with no clear signal to the user.

**Symptom.** The safety model promises that uninstalled apps and orphaned app data go to the Trash and stay
recoverable. When macOS has not granted the terminal Automation access for Finder — or the session is
headless/SSH — the items are deleted outright instead. The user believes they can restore from the Trash and
cannot.

**Repro.** Revoke Automation access for the terminal (System Settings → Privacy & Security → Automation),
then run section 21 against a disposable app and check the Trash. Nothing arrives there.

**Root cause.** `osascript_trash()` (`macleanup.sh:696`) swallows all output —
`osascript -e "…" >/dev/null 2>&1` — and returns the non-zero exit as an ordinary failure. Callers then fall
back to a direct delete:

- `macleanup.sh:2609` (section 21, companion data) — `if osascript_trash "$dp" || safe_rm_rf "$dp"; then`
  — **fully silent**; no warning is emitted at all.
- `macleanup.sh:2593` (section 21, the `.app` itself) — warns `"Finder move failed; trying guarded rm"`
  before falling back, which is better but does not name the cause.
- `macleanup.sh:2050` (section 12) — same `|| safe_rm_rf` shape.

Section 24 is unaffected: it calls `osascript_trash` with **no** rm fallback, so a permission failure there
fails safe.

**Suggested fix.** Detect the permission failure specifically rather than treating it as a generic error:
capture `osascript`'s stderr, and on the Automation-denied case either (a) abort the section with an
actionable message naming the System Settings path, or (b) prompt once — "Trash is unavailable; delete
permanently instead?" — defaulting to no. At minimum, make the companion-data fallback warn as loudly as the
`.app` fallback does.

**Interim mitigation.** Documented in the README as a `[!WARNING]` and in Recovery & Troubleshooting
(2026-07-25).

**Reporter:** package-standard audit, 2026-07-25.

---

---

### ISSUE-005 — `docs/` still describes v4.5.0

**Resolved:** 2026-10-23 · current published version references updated to 4.6.3

**Affected version:** docs as of 4.6.1
**Severity:** Low — documentation drift.

**Symptom.** `docs/README.md` states `**Current version:** 4.5.0` and closes with
`_Documentation last reviewed against macleanup v4.5.0._`, two releases behind the published 4.6.1. Its
comparison table also cites "~3000 lines, 2 files"; the script is now ~3,600 lines.

**Root cause.** The docs set is maintained separately from the release flow, and no gate ties a docs review
to a version bump.

**Suggested fix.** Refresh the version references and re-read the pages against 4.6.1. Longer term, either
drop the hardcoded version from `docs/README.md` (the npm badge already carries it) or add a parity check to
`prepublishOnly` like the existing `version:check`, which already guards `macleanup.sh`.

**Reporter:** package-standard audit, 2026-07-25.

---

### ISSUE-006 — The README FAQ says "two files, about 3,600 lines of bash"

**Resolved:** 2026-12-24 · fixed in 5.3.2 · **Status:** RESOLVED · **Reported:** 2026-11-27 from the product PDF series (point-of-view batches 2–11) · **Affects:** `README.md` (FAQ)

**Symptom.** The tree is `macleanup.sh` (45 lines) plus 10 modules in `lib/` (4,038 lines), not two files of about 3,600.

**Suggested fix.** Describe the layout without a line count, or generate the count at release time.

### ISSUE-007 — The README's tier column disagrees with the script for five sections

**Resolved:** 2026-12-24 · fixed in 5.3.2 · **Status:** RESOLVED · **Reported:** 2026-11-27 from the product PDF series · **Affects:** `README.md` (sections table)

**Symptom.** The tier given for sections 4, 13, 14, 20 and 23 differs from the script and the desktop app.

**Suggested fix.** Generate the table from the script's section definitions, or correct the five rows.
