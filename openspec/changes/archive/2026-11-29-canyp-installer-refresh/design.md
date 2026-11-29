# Design: Refresh published Canyp installer

**Change ID:** `2026-11-29-canyp-installer-refresh`

## Governing spec

`openspec/specs/downloads/spec.md` — in particular:

- Build-Time Installer Availability: the enabled anchor is decided by `fs` existence at `public/instaladores/{slug}/{file}`.
- Installer Metadata Display: size is derived from the same file at build time.
- Installer Folder Convention: one version per app, exact ASCII/casing-exact file name, binaries only under `public/`.

## Technical design

1. **Source of truth for the binary:** `apps/canyp/frontend/src-tauri/target/release/bundle/nsis/CANYP Gestion_0.1.1_x64-setup.exe` (built 2026-11-29 12:36, 39,224,365 bytes). The older published file is 39,221,178 bytes from 2026-08-11.
2. **Published path:** `public/instaladores/canyp/CanypSetup-0.1.1.exe`. The manifest in `src/data/apps.ts` already declares exactly that slug and file; no code change is needed.
3. **Replacement semantics:** overwrite, do not add a second version. A backup of the replaced file is kept outside the worktree in the approved temp directory for rollback during this change.
4. **Integrity:** compare SHA-256 of source, published copy, and built copy. All three must match.
5. **Build gate:** `npm run build` must exit 0 and copy the binary into `dist/instaladores/canyp/`.
6. **Verification:** the built `dist/index.html` must contain an enabled same-origin anchor with `download` for the Canyp card, the base-prefixed href, and the refreshed size; no "Próximamente" state for Canyp.

## Decisions

- No manifest or component edit: the spec's manifest-driven design already produces the correct link once the file exists.
- No rename: the version in the source bundle is 0.1.1, matching the manifest.
- No remote operation: deployment remains a separate human decision.

## Risks

- Overwriting the only local copy of the old binary: mitigated by the out-of-worktree backup and by the fact that a rebuild of the old binary is possible from source.
- Wrong binary published: mitigated by SHA-256 equality against the fresh Tauri bundle.
