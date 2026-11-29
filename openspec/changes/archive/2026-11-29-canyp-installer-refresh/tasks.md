# Tasks: Refresh published Canyp installer

**Change:** `2026-11-29-canyp-installer-refresh`
**Context:** [proposal](proposal.md) · [design](design.md) · spec [downloads](../../../specs/downloads/spec.md). Gate: `npm run build` plus SHA-256 equality; no source-code change.

Format: `N.N` action → files · **A:** acceptance · **D:** dependency.

## WU1 — Publish the refreshed binary

- [x] **1.1** Back up the currently published installer outside the worktree → `C:\Users\Giuliano\AppData\Local\Temp\opencode\canyp-installer-backup\` · **A:** backup byte-identical to the file being replaced · **D:** —
- [x] **1.2** Overwrite `public/instaladores/canyp/CanypSetup-0.1.1.exe` with the 2026-11-29 NSIS build · **A:** SHA-256 equals the source bundle; file size 39,224,365 bytes; no second version file in the folder · **D:** 1.1
- [x] **1.3** Build gate → `dist/` · **A:** `npm run build` exits 0; `dist/instaladores/canyp/CanypSetup-0.1.1.exe` exists with the same SHA-256 · **D:** 1.2

## WU2 — Verify the download card

- [x] **2.1** Check built HTML → `dist/index.html` · **A:** Canyp card has an enabled `<a download>` with base-prefixed `/instaladores/canyp/CanypSetup-0.1.1.exe`, refreshed size, no `target="_blank"`, no "Próximamente" for Canyp · **D:** 1.3
- [x] **2.2** Structural check → `src/data/apps.ts`, `src/components/Downloads.astro`, `public/instaladores/README.md` · **A:** no source or doc change; manifest name/slug/version/label unchanged · **D:** 1.3

## WU3 — Archive

- [x] **3.1** Write verify report and archive report, then move the change folder under `openspec/changes/archive/` · **A:** verification evidence recorded; no open tasks · **D:** 2.1, 2.2
