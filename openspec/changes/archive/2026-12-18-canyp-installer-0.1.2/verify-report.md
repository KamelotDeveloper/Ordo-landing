# Verify Report: Publish Canyp installer 0.1.2

**Change:** `2026-12-18-canyp-installer-0.1.2`
**Date:** 2026-12-18

## Evidence

| Check | Command / method | Result |
|---|---|---|
| Source bundle identity | `Get-FileHash` on `apps/canyp/frontend/src-tauri/target/release/bundle/nsis/CANYP Gestion_0.1.2_x64-setup.exe` | SHA-256 `9E70FD276FF5BF478264DEBD81F71A552F4009D9ADD81B10C3A33B536BECC92C`; 40,956,874 bytes; LastWriteTime 2026-12-18 12:09 |
| Version confirmation | `apps/canyp/frontend/src-tauri/tauri.conf.json` | `"version": "0.1.2"` |
| Old file backed up | Copy to `C:\Users\Giuliano\AppData\Local\Temp\opencode\canyp-installer-0.1.2-backup\CanypSetup-0.1.1.exe` | SHA-256 `07B4AFD0EDA23DCE3C2A9DD29E8CCBAE59AF2585F88913E7201527D18367B27D`; 39,224,365 bytes |
| Published copy | `Get-FileHash` on `public/instaladores/canyp/CanypSetup-0.1.2.exe` | Same SHA-256 as source; 40,956,874 bytes |
| One version per app | Directory listing of `public/instaladores/canyp/` | Only `CanypSetup-0.1.2.exe`; old 0.1.1 removed |
| Manifest updated | `src/data/apps.ts` Canyp installer entry | `file: 'CanypSetup-0.1.2.exe'`, `version: '0.1.2'`; slug/name/label/status/category unchanged |
| Build gate | `pnpm build` | Exit 0; 3 pages built; Browserslist age warning only |
| Built binary | `Get-FileHash` on `dist/instaladores/canyp/CanypSetup-0.1.2.exe` | Same SHA-256 as source; 40,956,874 bytes; old 0.1.1 absent from `dist/` |
| Enabled download anchor | UTF-8 read of `dist/index.html` | `<a href="/Ordo-landing/instaladores/canyp/CanypSetup-0.1.2.exe" download ...>Descargar</a>`; metadata `v0.1.2 · 39.1 MB`; 0 references to `CanypSetup-0.1.1`; no `target="_blank"` |
| Disabled state scope | UTF-8 read of `dist/index.html` | Both "Próximamente" strings (button label + aria-label) belong to Ordo, whose installer is absent; Canyp has no disabled state |
| Source untouched | No edit to components or docs | `src/components/Downloads.astro` and `public/instaladores/README.md` unchanged; naming and folder convention satisfied |

## Spec scenarios covered

- `downloads/spec.md` → Build-Time Installer Availability, Present installer file (enabled anchor with `download`).
- `downloads/spec.md` → Installer Metadata Display, Version and size shown (`v0.1.2 · 39.1 MB`).
- `downloads/spec.md` → Installer Folder Convention (one version per app, ASCII/space-free exact name, binary under `public/`).
- `downloads/spec.md` → Base-Aware Installer URLs (`/Ordo-landing/` prefix, same-origin, no `target="_blank"`).
- `downloads/spec.md` → Program Catalog manifest-driven rendering (only the manifest entry changed).

## Not covered

- GitHub Pages publish / git operations: none performed (project AGENTS.md forbids git commands; deployment is a separate human decision).
- GUI smoke test of the downloaded installer: not run; binary identity is proven by hash against the freshly built Tauri bundle.
