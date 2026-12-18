# Design: Publish Canyp installer 0.1.2

**Change ID:** `2026-12-18-canyp-installer-0.1.2`

## Governing spec

`openspec/specs/downloads/spec.md` — in particular:

- Build-Time Installer Availability: the enabled anchor is decided by `fs` existence at `public/instaladores/{slug}/{file}`.
- Installer Metadata Display: size is derived from the same file at build time; version from the manifest.
- Installer Folder Convention: one version per app, exact ASCII/casing-exact file name, binaries only under `public/`.
- Base-Aware Installer URLs: href is `${BASE_URL.replace(/\/$/,'')}/instaladores/{slug}/{file}`.

## Technical design

1. **Source of truth for the binary:** `apps/canyp/frontend/src-tauri/target/release/bundle/nsis/CANYP Gestion_0.1.2_x64-setup.exe` (built 2026-12-18 12:09, 40,956,874 bytes, SHA-256 `9E70FD276FF5BF478264DEBD81F71A552F4009D9ADD81B10C3A33B536BECC92C`). `tauri.conf.json` declares version `0.1.2`.
2. **Published path:** `public/instaladores/canyp/CanypSetup-0.1.2.exe`, following the existing ASCII/space-free `CanypSetup-<version>.exe` naming. The 0.1.1 file is removed (one version per app).
3. **Manifest change:** `src/data/apps.ts` Canyp installer `file` → `CanypSetup-0.1.2.exe`, `version` → `0.1.2`. No other field changes; `Downloads.astro` needs no change (manifest-driven).
4. **Replacement semantics:** copy, do not leave a second version. A backup of the replaced file is kept outside the worktree in the approved temp directory for rollback.
5. **Integrity:** compare SHA-256 of source, published copy, and built copy. All three must match.
6. **Build gate:** `pnpm build` must exit 0 and copy the binary into `dist/instaladores/canyp/`.
7. **Verification:** `dist/index.html` must contain an enabled same-origin anchor with `download` for the Canyp card, the base-prefixed href `/Ordo-landing/instaladores/canyp/CanypSetup-0.1.2.exe`, metadata `v0.1.2 · 39.1 MB`, no `target="_blank"`, and no "Próximamente" for Canyp.

## Decisions

- Version bump to 0.1.2 (user request "nuevo 1.2", confirmed by the Tauri bundle and `tauri.conf.json`).
- `size` stays unset in the manifest: `Downloads.astro` derives it from the file at build time (`installer.size ?? info.size`).
- No remote operation: deployment remains a separate human decision.

## Risks

- Overwriting/removing the only local copy of the old binary: mitigated by the out-of-worktree backup and by the fact that the old binary can be rebuilt from source.
- Wrong binary published: mitigated by SHA-256 equality against the fresh Tauri bundle.
