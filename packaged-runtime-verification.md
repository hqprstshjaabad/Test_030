# SIMORGH Phase 45 — Packaged Runtime Verification

## Executable under test

- Path: `I:\SIMORGH-test-builds\phase45-20261210-a\staging\dist\win-unpacked\SIMORGH.exe`
- Size: 180,835,328 bytes
- Type: directory distribution (`electron-builder --dir`), NO installer
- Electron: 31.7.7 (Node-ABI 125), Node 20.18.0, Chrome 126.0.6478.234, win32 x64

## Pre-launch path verification (isolated user data)

- Launched with `SIMORGH_USER_DATA_DIR=I:\SIMORGH-test-builds\phase45-20261210-a\test-user-data` and `--no-sandbox`
- Resolved paths logged at startup:
  - `userDataDir=I:\SIMORGH-test-builds\phase45-20261210-a\test-user-data`
  - `isolatedTestMode=true`
  - `overrideSource=env`
  - `databasePath=I:\SIMORGH-test-builds\phase45-20261210-a\test-user-data\simorgh\simorgh.db`
- Confirmed isolated path ≠ production path (`%APPDATA%\simorgh\simorgh\simorgh.db`)
- Fail-closed policy active: any override resolving to production would throw and block startup (never silent fallback)
- Test-user-data directory was empty/fresh before launch; no production `.db`, `.key`, or `.salt` copied in
- Packaged `app.asar` contains no `.db`, `.key`, `.salt`, or secrets (verified)

## Launch result (headed)

| Check | Result |
|---|---|
| App starts (process created) | PASS (PID 10544) |
| Isolated user-data dir selected | PASS (`isolatedTestMode: true`) |
| Database initialized in isolated dir | PASS (`Database initialized`) |
| Security initialized (fresh `.key`/`.salt`) | PASS |
| IPC handlers registered | PASS |
| Production renderer loaded via `loadFile(dist/index.html)` | PASS (`did-finish-load`, `ready-to-show`) |
| `window.simorgh` API available | PASS (21 keys: projects, tools, tasks, executions, executors, credentials, history, settings, adapters, system, dialog, development, mcp, orchestration, hostDiscovery, commitments, auth, window, onExecutionLog, onExecutionProgress, onExecutionCheckpoint, platform, versions, log) |
| React app mounts | PASS (`React app mounted`) |
| Renderer console errors | None observed |
| Shutdown clean | PASS (process terminated; isolated WAL/shm left only in test dir) |
| Production data touched | NO — production db/key/salt never accessed (isolated path used) |

## Screenshots and evidence

- Screenshot 1 (startup/login screen): `I:\SIMORGH-test-builds\phase45-20261210-a\logs\phase45-shot1-login.png` (56,139 bytes)
- Main-process log: isolated at `I:\SIMORGH-test-builds\phase45-20261210-a\test-user-data\simorgh\logs\main.log`; also captured to `logs\phase45-launch.log`
- Launch output captured: `logs\phase45-launch.log` (and `launch45_out.txt` in temp tools)

## What was NOT verified (headed GUI automation limitation)

No Playwright-headed automation was executed against the packaged window in Phase 45, so the following are **NOT VERIFIED** by direct GUI observation:
- Main application shell (`Layout`/`Sidebar`/`Header`) rendering beyond process startup
- Persian RTL layout of individual project pages (nav, forms, tables, dialogs)
- Empty-state, validation/error, and loading states at runtime
- Second window size / responsive behavior
- Screenshots beyond the single login-screen capture

The single login-screen screenshot was captured via a Windows GDI screen grab immediately after launch. The app process was then terminated. These limitations are documented honestly rather than fabricating additional visual evidence.

## Root-cause confirmation at runtime

Packaged `app.asar` contains 0 occurrences of the broken `hsl(var(--accient))` and 3 occurrences of `hsl(var(--accent))` — confirming the fix shipped in the packaged executable.

## Security boundaries intact

- `contextIsolation: true`, `nodeIntegration: false` (preload script)
- `sandbox` enabled (non-test mode)
- `webSecurity: true` (production)
- `setWindowOpenHandler` denies new windows; `will-navigate` restricted to `file://` and dev server
- No relaxed CSP, no insecure Electron flags added
- No production secrets copied into the distributable
