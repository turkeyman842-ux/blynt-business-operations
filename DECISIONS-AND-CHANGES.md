# Decisions and Changes

- 2026-12-03: Starting website price set at $300 (owner decision). Keep consistent everywhere.
- 2026-12-03: Folder structure and operating rules adopted (see 00-BUSINESS/OPERATING-RULES.md).
- 2026-12-03: Free/low-cost tools prioritized.
- 2026-12-03: One central GitHub repo `blynt-business-operations` for all business docs (owner decision). Business docs never go in website starter repo or Netlify folder.
- 2026-12-03: Repo creation via connector FAILED (403, integration lacks permission). Fallback: create repo manually, push local files. See 03-TECHNICAL/GITHUB-REPO.md.
- 2026-12-03: Owner created repo manually. Connector access to it unverified (404). No push attempted. Next: owner grants connector access to the repo, or pushes files by git.
- 2026-12-03: Connector cannot access repo (404 on read and on README write). Owner has no Claude/GitHub app in installed apps. Switched to manual upload of zip via GitHub web or git. No push by Claude.
