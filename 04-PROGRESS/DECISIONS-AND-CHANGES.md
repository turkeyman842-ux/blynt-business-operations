# Decisions and Changes

- 2026-12-03: Starting website price set at $300 (owner decision). Keep consistent everywhere.
- 2026-12-03: Folder structure and operating rules adopted (see 00-BUSINESS/OPERATING-RULES.md).
- 2026-12-03: Free/low-cost tools prioritized.
- 2026-12-03: One central GitHub repo `blynt-business-operations` for all business docs (owner decision). Business docs never go in website starter repo or Netlify folder.
- 2026-12-03: Repo creation via connector FAILED (403, integration lacks permission). Fallback: create repo manually, push local files.
- 2026-12-03: Owner created repo manually. Connector access then unverified (404). No push attempted.
- 2026-12-03: Connector could not access repo (404 on read and README write). Switched to manual upload via GitHub web or git. No push by Claude.
- Earlier (owner decision, corrected from plumbing-only): target market is ALL local small businesses across industries; plumbing is a demo example only. Supersedes "niche NOT CHOSEN" in the first draft plan.
- 2026-12-04: Master rules (goals, pricing, operating rules, protections, decision rule) adopted as source of truth; merged into 00-BUSINESS/OPERATING-RULES.md.
- 2026-12-04: $300 package scope drafted: DRAFT, needs owner approval.
- 2026-12-04: Connector can now read the repo but writes fail with 403. Update delivered as a package for manual upload.
- 2026-12-04: Found docs stored flat at repo root and an empty `download` file.
- 2026-12-04: Owner APPROVED moving docs into the 00 to 04 folders. Root keeps only README.md. Deleting `download` still needs owner approval.
- 2026-12-04: Work happens on the `main` branch (owner question answered).
- 2026-12-05: Folder layout migration complete and verified. The empty `download` file no longer exists (removed by owner).
