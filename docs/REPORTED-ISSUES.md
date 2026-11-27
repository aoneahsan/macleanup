# Reported Issues — macleanup

Open issues only. When one is fixed, move the entry to `RESOLVED-ISSUES.md` with the resolution date and the
fixing version. Never delete an entry.

**Last Updated:** 2026-10-30

---

### ISSUE-006 — The README FAQ says "two files, about 3,600 lines of bash"

**Status:** OPEN · **Reported:** 2026-11-27 from the product PDF series (point-of-view batches 2–11) · **Affects:** `README.md` (FAQ)

**Symptom.** The tree is `macleanup.sh` (45 lines) plus 10 modules in `lib/` (4,038 lines), not two files of about 3,600.

**Suggested fix.** Describe the layout without a line count, or generate the count at release time.

### ISSUE-007 — The README's tier column disagrees with the script for five sections

**Status:** OPEN · **Reported:** 2026-11-27 from the product PDF series · **Affects:** `README.md` (sections table)

**Symptom.** The tier given for sections 4, 13, 14, 20 and 23 differs from the script and the desktop app.

**Suggested fix.** Generate the table from the script's section definitions, or correct the five rows.
