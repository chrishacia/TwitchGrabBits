# Agent instructions

This repo follows the studio External AI Playbook and skills in `chrishacia/studio-deploy`:

- Playbook: https://github.com/chrishacia/studio-deploy/blob/release/0.1.0/docs/EXTERNAL-AI-PLAYBOOK.md
- Skills: studio-git, studio-release, studio-deploy, studio-new-project, studio-secrets, studio-run-report, studio-3d-pipeline, studio-cast
  (https://github.com/chrishacia/studio-deploy/tree/release/0.1.0/agent-skills)

Keep this file and `CLAUDE.md` identical. Do not invent rules; if something is unclear, list it under Questions for Chris.

## Art, 3D and cast

Load `studio-3d-pipeline` for any 2.5D or 3D work. Load `studio-cast` whenever a character appears. Use `chrishacia/cast-assets` first for the locked base, sheets, bio, rig, models and approved role assets.

## This repo

- **Role:** A sleek Chrome extension that automatically claims Twitch channel bonus rewards and tracks per-streamer claim counts locally using IndexedDB.
- **Release branch:** `release/ci-2026-12-05`.
- **Local run:** `pnpm run dev` (package.json).
- **Deploy target:** No deploy target verified in this repo; confirm with Chris.

<!-- Keep any existing repo-specific rules below this line. -->
