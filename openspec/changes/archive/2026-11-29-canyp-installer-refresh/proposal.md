# Proposal: Refresh published Canyp installer

**Change ID:** `2026-11-29-canyp-installer-refresh`
**Date:** 2026-11-29

## Why

The Canyp download card serves the installer built on 2026-08-11. A newer NSIS build of the same version (0.1.1) was produced on 2026-11-29 from `apps/canyp` and is not published yet. The download button must serve that latest build.

## What

- Replace `public/instaladores/canyp/CanypSetup-0.1.1.exe` with the 2026-11-29 NSIS build from `apps/canyp/frontend/src-tauri/target/release/bundle/nsis/`.
- Rebuild the Astro site so `dist/` carries the exact same bytes.
- Keep the manifest file name, slug, version, and label unchanged.

## Scope

- One binary under `public/instaladores/canyp/`.
- Generated output under `dist/`.
- SDD artifacts under `openspec/changes/2026-11-29-canyp-installer-refresh/`.

## Non-goals

- No version bump: source, bundle, and manifest all remain at 0.1.1.
- No change to `src/data/apps.ts`, `Downloads.astro`, or any other component.
- No publishing to GitHub Pages or any remote (local change only).
