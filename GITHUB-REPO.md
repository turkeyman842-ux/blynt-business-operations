# GitHub Repo: blynt-business-operations

Last updated: 2026-12-04

## Purpose
Single central repo for ALL business documentation. Folders: 00-BUSINESS, 01-SALES, 02-WEBSITE-DEVELOPMENT, 03-TECHNICAL, 04-PROGRESS.

## Rules
- Business docs go ONLY here. Never in the website starter repo or the Netlify deployment folder.
- Update existing files. No duplicates.
- Never commit credentials, tokens, or passwords.

## Status (verified 2026-12-04)
- Repo exists under turkeyman842-ux and the connector can READ it (listed root, read 8 text files).
- Connector WRITE is blocked: both a multi-file push and a single-file create returned 403 "Resource not accessible by integration". Nothing was pushed by Claude.
- Earlier 404s (2026-12-03) no longer occur.

## Layout problem (needs owner decision)
- The repo root holds the docs FLAT (BUSINESS-PLAN.md, OPERATING-RULES.md, GITHUB-REPO.md, README.md and the four progress files) instead of in the documented folders. Some older notes refer to paths such as 03-TECHNICAL/GITHUB-REPO.md that do not exist yet.
- An empty 0-byte file named `download` is at the root (likely a stray upload). Not deleted; owner approval needed.
- Proposed: move root docs into their folders after owner approval. Until then, root files are updated in place.

## Fix for connector write (UNVERIFIED)
GitHub Settings -> Applications -> installed app for this connector -> Configure -> repository access must include `blynt-business-operations` with Contents: Read and write. Then tell Claude to retry.

## Manual sync (works today)
Upload the files from the update package via the GitHub web UI (Add file -> Upload files), keeping folder names, or use git push. Then tell Claude to re-verify by reading the repo.
