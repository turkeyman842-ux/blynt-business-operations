# 03-TECHNICAL/GitHub Repo: blynt-business-operations

Last updated: 2026-12-04

## Purpose
Single central repo for ALL business documentation. Folders: 00-BUSINESS, 01-SALES, 02-WEBSITE-DEVELOPMENT, 03-TECHNICAL, 04-PROGRESS. Root holds only README.md.

## Rules
- Business docs go ONLY here. Never in the website starter repo or the Netlify deployment folder.
- Update existing files. No duplicates.
- Never commit credentials, tokens, or passwords.
- Work on the `main` branch (single owner, docs only).

## Status (verified 2026-12-04)
- Repo exists under turkeyman842-ux; connector can READ it.
- Connector WRITE is blocked: a multi-file push and a single-file create both returned 403 "Resource not accessible by integration". Nothing was pushed by Claude. Changes reach the repo by owner upload.
- Owner uploaded the 2026-12-04 update to main. Upload flattened the folders, and a duplicate README.md name overwrote the root README. Root README was restored by owner (verified: matches original).
- Folder layout migration approved by owner 2026-12-04; migration package prepared. Claude verifies the layout by reading the repo after upload.

## Open items
- Empty 0-byte file `download` at repo root (stray upload). Not deleted; owner approval needed.
- Connector write fix (UNVERIFIED): GitHub Settings -> Applications -> installed app for this connector -> Configure -> repository access must include this repo with Contents: Read and write.

## Manual upload tips
- Drag whole folders into GitHub "Upload files" (not individual files) to keep paths. Files with the same name in different folders collide if uploaded loose.
- After uploading, tell Claude to re-verify by reading the repo.
