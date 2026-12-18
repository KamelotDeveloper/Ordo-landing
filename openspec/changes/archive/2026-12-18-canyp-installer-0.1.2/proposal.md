# Proposal: Publish Canyp installer 0.1.2

**Change ID:** `2026-12-18-canyp-installer-0.1.2`
**Date:** 2026-12-18

## Why

The Canyp download card still serves the 0.1.1 installer. A new NSIS build of version 0.1.2 was produced on 2026-12-18 from `apps/canyp` (`tauri.conf.json` version `0.1.2`) and is not published yet. The download button must serve that latest build with its version.

## What

- Replace `public/instaladores/canyp/CanypSetup-0.1.1.exe` with the 2026-12-18 NSIS 0.1.2 build from `apps/canyp/frontend/src-tauri/target/release/bundle/nsis/`, published as `CanypSetup-0.1.2.exe`.
- Update the Canyp installer entry in `src/data/apps.ts` to `CanypSetup-0.1.2.exe` / version `0.1.2`.
- Rebuild the Astro site so `dist/` carries the exact same bytes and the updated card.
- Keep slug, label, and folder convention unchanged; remove the old version (one version per app).

## Scope

- One binary under `public/instaladores/canyp/`.
- One manifest entry in `src/data/apps.ts`.
- Generated output under `dist/`.
- SDD artifacts under `openspec/changes/2026-12-18-canyp-installer-0.1.2/`.

## Rollback plan

The replaced 0.1.1 binary is backed up outside the worktree at `C:\Users\Giuliano\AppData\Local\Temp\opencode\canyp-installer-0.1.2-backup\CanypSetup-0.1.1.exe`. Rollback: restore the backup to `public/instaladores/canyp/`, revert the two manifest fields, and rerun `pnpm build`.

## Non-goals

- No change to `Downloads.astro`, layout, or any other component.
- No publishing to GitHub Pages or any remote, and no git operation (local change only).
- No GUI smoke test of the installer binary.
