# GitHub Repo: blynt-business-operations

Last updated: 2026-12-03

## Purpose
Single central repo for ALL business documentation. Folders: 00-BUSINESS, 01-SALES, 02-WEBSITE-DEVELOPMENT, 03-TECHNICAL, 04-PROGRESS.

## Rules
- Business docs go ONLY here. Never in the website starter repo or the Netlify deployment folder.
- Update existing files. No duplicates.
- Never commit credentials, tokens, or passwords.

## Status (2026-12-03)
- GitHub account connected: turkeyman842-ux (0 repos at time of check).
- Repo `blynt-business-operations`: DOES NOT EXIST YET.
- Creation attempt via connector FAILED: GitHub returned 403 "Resource not accessible by integration". The connector is not allowed to create repos.
- Files exist in local workspace only. NOT synced to GitHub.

## Manual sync steps
1. github.com/new -> owner turkeyman842-ux, name `blynt-business-operations`, Private. Do NOT add README/.gitignore/license (empty repo).
2. Put these files in one local folder, then:
   git init
   git add .
   git commit -m "Initial business documentation"
   git branch -M main
   git remote add origin https://github.com/turkeyman842-ux/blynt-business-operations.git
   git push -u origin main
3. Tell Claude when done. Claude then tries to read the repo via connector and verifies files. If connector can write to existing repos, later updates can go direct.

## Update (2026-12-03, later)
- Owner says repo was created.
- Connector check FAILED: GET turkeyman842-ux/blynt-business-operations returns 404. Repo search by user also denied.
- Likely cause (UNVERIFIED): GitHub connector is installed with access to selected repos only, and the new repo is not included. Or repo name/owner differs.
- Nothing pushed by Claude. Repo contents unverified.
- Fix to try: GitHub Settings -> Applications -> installed app for this connector -> Configure -> add `blynt-business-operations` to repository access. Then tell Claude to re-check.

## Unverified
- Whether the connector can push to an existing repo. Untested.
