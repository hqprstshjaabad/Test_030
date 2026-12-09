# SIMORGH Phase 45 — Native-Module Reproducibility

## Versions inspected (package.json + live environment)

| Module | Version | Notes |
|---|---|---|
| Electron | ^31.7.7 (installed 31.7.7) | reports Node-ABI 125 |
| Node (live) | 26.12.1 | reports Node-ABI 147 |
| Node (under Electron) | 20.18.0 | reports Node-ABI 125 |
| better-sqlite3 | ^12.11.1 | native addon `better_sqlite3.node` |
| sqlite3 | ^6.0.1 | devDependency only |
| Electron Builder | ^24.13.3 (installed) | `--dir` packaging |
| TypeScript | 5.5.3 | |
| Vite | 5.3.4 | |

## The ABI mismatch (carried over from Phase 44, confirmed still present)

- Live `node_modules/better-sqlite3/build/Release/better_sqlite3.node` is built for Node 26 (ABI 147).
- Electron 31 requires ABI 125.
- The live binary does NOT load under Electron 31 — confirmed blocker.
- Live `node_modules` was NOT modified, lockfile NOT changed, dependencies NOT upgraded (preservation rule).

## What Phase 45 did

For the Phase 45 packaged build, the verified ABI-125 `better_sqlite3.node` (1,913,344 bytes) was copied into the isolated staging copy at:

`I:\SIMORGH-test-builds\phase45-20261210-a\staging\node_modules\better-sqlite3\build\Release\better_sqlite3.node`

Source: the verified ABI-125 binary from the Phase 44 packaged output:

`I:\SIMORGH-test-builds\phase44-20261208-a\staging\dist\win-unpacked\resources\app.asar.unpacked\node_modules\better-sqlite3\build\Release\better_sqlite3.node`

This binary was previously verified loadable under Electron 31 with a harmless query against an isolated synthetic database (Phase 44 evidence).

The packaged Phase 45 build (`electron-builder --dir`, exit 0) includes this ABI-125 binary under `resources/app.asar.unpacked/.../better-sqlite3/build/Release/better_sqlite3.node` (verified present, 1,913,344 bytes).

## Reproducibility from source: BLOCKED

**Source-reproducible native packaging is NOT demonstrated in this environment.**

Blocker: no MSVC / Python / `electron-rebuild` toolchain is available to compile `better-sqlite3` from source for Node-ABI 125, and no official compatible prebuild was obtained independently. The packaged binary is a verified working copy sourced from an existing packaged application (provenance documented above), not a rebuild from source.

Precise remediation procedure (owner action):
1. On a machine with MSVC + Python + Node 20.18 (or Electron 31 dev tooling), run `electron-rebuild` (or `npm install --build-from-source better-sqlite3` targeting Electron 31 / ABI 125 / win32-x64) to produce `better_sqlite3.node`.
2. Alternatively download an official better-sqlite3 v12 prebuild for `napi-v125`/`electron31`/win32-x64.
3. Verify the binary loads under Electron 31 with a harmless query against a synthetic DB.
4. Pin that binary into isolated staging (do not modify live `node_modules` or the lockfile) and re-run `electron-builder --dir`.
5. Document provenance (hash + source).

Until step 1–5 are completed by the owner, native-module packaging remains documented as blocked, not reproducible from source.

## Related non-fatal packaging note

`sqlite3` ^6.0.1 (devDependency) requires napi-v36 prebuilds which are unavailable (404 from GitHub releases); electron-builder logs a warning but packaging completes (exit 0). Pre-existing; unrelated to the UI fix. Owner may remove `sqlite3` if unused.
