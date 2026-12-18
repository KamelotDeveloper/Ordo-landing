# Tasks: Publish Canyp installer 0.1.2

**Change:** `2026-12-18-canyp-installer-0.1.2`
**Context:** [proposal](proposal.md) · [design](design.md) · spec [downloads](../../../specs/downloads/spec.md). Gate: `pnpm build` plus SHA-256 equality; no component change.

Format: `N.N` action → files · **A:** acceptance · **D:** dependency.

## WU1 — Publish the 0.1.2 binary

- [x] **1.1** Back up the currently published installer outside the worktree → `C:\Users\Giuliano\AppData\Local\Temp\opencode\canyp-installer-0.1.2-backup\` · **A:** backup SHA-256 `07B4AFD0EDA23DCE3C2A9DD29E8CCBAE59AF2585F88913E7201527D18367B27D` matches the file being replaced · **D:** —
- [x] **1.2** Copy the 2026-12-18 NSIS build to `public/instaladores/canyp/CanypSetup-0.1.2.exe` and delete `CanypSetup-0.1.1.exe` · **A:** SHA-256 equals source `9E70FD27…BECC92C`; size 40,956,874 bytes; only one file remains in the folder · **D:** 1.1
- [x] **1.3** Update the manifest entry · `src/data/apps.ts` · **A:** Canyp `file` = `CanypSetup-0.1.2.exe`, `version` = `0.1.2`; slug/name/label/status unchanged · **D:** 1.2
- [x] **1.4** Build gate → `dist/` · **A:** `pnpm build` exits 0; `dist/instaladores/canyp/CanypSetup-0.1.2.exe` exists with the same SHA-256; old file absent from `dist/instaladores/canyp/` · **D:** 1.3

## WU2 — Verify the download card

- [x] **2.1** Check built HTML → `dist/index.html` · **A:** Canyp card has an enabled `<a download>` with base-prefixed `/Ordo-landing/instaladores/canyp/CanypSetup-0.1.2.exe`, metadata `v0.1.2 · 39.1 MB`, no `target="_blank"`, no "Próximamente" for Canyp · **D:** 1.4
- [x] **2.2** Structural check → `public/instaladores/README.md`, `src/components/Downloads.astro` · **A:** naming and folder convention satisfied; no component change needed · **D:** 1.4

## WU3 — Archive

- [x] **3.1** Write verify report and archive report, then move the change folder under `openspec/changes/archive/` · **A:** verification evidence recorded; no open tasks · **D:** 2.1, 2.2
