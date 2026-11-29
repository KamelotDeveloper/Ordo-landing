# Verify Report: Refresh published Canyp installer

**Change:** `2026-11-29-canyp-installer-refresh`
**Date:** 2026-11-29

## Evidence

| Check | Command / method | Result |
|---|---|---|
| Source bundle identity | `Get-FileHash` on `apps/canyp/frontend/src-tauri/target/release/bundle/nsis/CANYP Gestion_0.1.1_x64-setup.exe` | SHA-256 `07B4AFD0EDA23DCE3C2A9DD29E8CCBAE59AF2585F88913E7201527D18367B27D`; 39,224,365 bytes; LastWriteTime 2026-11-29 12:36 |
| Old file backed up | Copy to `C:\Users\Giuliano\AppData\Local\Temp\opencode\canyp-installer-backup\CanypSetup-0.1.1.exe` | SHA-256 `511A6C2E58105A298C2B67C26D3D128F2119AC09B27643A11528EF334FD9EDCD`; 39,221,178 bytes |
| Published copy | `Get-FileHash` on `public/instaladores/canyp/CanypSetup-0.1.1.exe` | Same SHA-256 as source; 39,224,365 bytes |
| One version per app | Directory listing of `public/instaladores/canyp/` | Only `CanypSetup-0.1.1.exe` |
| Build gate | `npm run build` | Exit 0; 3 pages built; Browserslist age warning only |
| Built binary | `Get-FileHash` on `dist/instaladores/canyp/CanypSetup-0.1.1.exe` | Same SHA-256 as source; 39,224,365 bytes |
| Enabled download anchor | UTF-8 read of `dist/index.html` | One `href="/Ordo-landing/instaladores/canyp/CanypSetup-0.1.1.exe" download`; size `v0.1.1 · 37.4 MB`; no `target="_blank"` |
| Disabled state scope | UTF-8 read of `dist/index.html` | Exactly one "Próximamente", belonging to Ordo (its installer is absent); Canyp has no disabled state |
| URL resolves | `npm run preview -- --host 127.0.0.1 --port 4321`, HEAD to `/Ordo-landing/instaladores/canyp/CanypSetup-0.1.1.exe` | HTTP 200, Content-Length 39,224,365, `application/octet-stream`; preview then stopped |
| Source untouched | No edit to `src/` or installer README | `src/data/apps.ts` still declares `canyp` / `CanypSetup-0.1.1.exe` / `v0.1.1`; folder convention unchanged |

## Spec scenarios covered

- `downloads/spec.md` → Build-Time Installer Availability, Present installer file (enabled anchor with `download`).
- `downloads/spec.md` → Installer Metadata Display, Size is shown when available (`37.4 MB`).
- `downloads/spec.md` → Installer Folder Convention (one version per app, binary under `public/`).
- `downloads/spec.md` → Base-Aware Installer URLs (`/Ordo-landing/` prefix, same-origin, no `target="_blank"`).
- `downloads/spec.md` → Deployed Pages URL resolves (local preview HEAD 200; real Pages deployment is a separate human decision).

## Not covered

- GitHub Pages publish: no remote operation was performed.
- GUI smoke test of the downloaded installer: not run; binary identity is proven by hash against the freshly built Tauri bundle.
