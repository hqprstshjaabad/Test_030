# SIMORGH Phase 45 — Baseline and Root Cause

## Preservation baseline (recorded before any change)

- Working directory: `I:\SIMORGH`
- Git branch: `master`, HEAD unborn (pre-commit working tree, pre-existing Phase 43/44 state).
- `git status --porcelain=v1`: staged source + config changes (`AM` package.json/package-lock/vite/vitest/electron config, `AM` src/main/*, `AM` src/renderer/*, plus new `A` files) and many untracked user-owned files (prior phase reports, artifacts, screenshots, `_baseline_status.txt`, etc.).
- No commits, pushes, resets, checkouts, stashes, or destructive cleanup performed in this phase.
- Existing user-owned work preserved: untracked files, prior reports under `docs/reports/phase*`, earlier packaged outputs under `I:\SIMORGH-test-builds\phase43-20261208-a\` and `I:\SIMORGH-test-builds\phase44-20261208-a\`, test evidence (`phase42-baseline-test.txt`, `phase42-final-test.txt`, `vitest-output.txt`, etc.), and the production database/key/salt under `%APPDATA%\simorgh\simorgh\`.
- Phase 44 reports reviewed: `docs/reports/phase44/final-summary.md`, `product-readiness-findings.md`, `build-and-runtime-verification.md`, `native-module-compatibility-and-packaging.md`, `preservation-and-git-verification.md`.
- Phase 44 packaged executable (reference, never overwritten): `I:\SIMORGH-test-builds\phase44-20261208-a\staging\dist\win-unpacked\SIMORGH.exe`
- Phase 44 isolated test-data (reference): `I:\SIMORGH-test-builds\phase44-20261208-a\test-user-data\`

## Source/config inspected before editing

- `src/renderer/index.html`: `<html lang="fa" dir="rtl">`, favicon `/favicon.svg`, loads `./assets/index-*.js` + `./assets/index-*.css`.
- `src/renderer/main.tsx`: imports `@/styles/globals.css`; mounts `App` under `HashRouter` + `ErrorBoundary`; no console errors at runtime.
- `src/renderer/styles/globals.css`: Tailwind `@tailwind base/components/utilities`; `:root`/`.light` design tokens including `--background`, `--foreground`, `--primary`, `--accent: 217.2 32.6% 17.5%`, `--accent-foreground`, etc.; RTL rule `[dir="rtl"]`; `body { @apply bg-background text-foreground }`.
- `tailwind.config.ts`: theme colors map to `hsl(var(--...))` tokens. **Line 41 defect:** `accent: { DEFAULT: 'hsl(var(--accient))', foreground: 'hsl(var(--accent-foreground))' }` — `--accient` is undefined while `--accent` is defined in `globals.css`.
- `postcss.config.js`: `tailwindcss` + `autoprefixer`. `vite.config.ts`: Vite + React + electron plugins; `build.outDir = dist`, `emptyOutDir: true`.
- Package scripts: `build` = `vite build && electron-builder`; `build:dir` = `vite build && electron-builder --dir`.
- Electron 31.7.7 (ABI 125), Node 20.18.0 (ABI 125 under Electron), better-sqlite3 ^12.11.1.
- Routes: `HashRouter`; login (`/auth`) → `Layout` shell → projects/tasks/tools/executors/executions/credentials/history/commitments/development/mcp/settings/training.
- Packaged renderer entry loads via `loadFile(dist/index.html)` under `file://`; relative `./assets/...` URLs.

## Production assets vs source

- Current `dist/assets/index-Bgg3DEPJ.css` (46,243 bytes): complete Tailwind output, contains `:root{--background...--accent...}` design tokens AND `hsl(var(--accient))` utility declarations — confirms the source defect is baked into every fresh Vite build.
- Phase 44 packaged `resources/app.asar` (`index-B48APcUQ.css`): `:root` correctly defines `--accent`, but the asar is a custom non-standard variant; source-level defect confirmed independently via `tailwind.config.ts` + `dist/` CSS.

## Confirmed root cause

**The `accent` design token is wired to an undefined CSS custom property.**

In `src/renderer/tailwind.config.ts` (line 41):

```ts
accent: {
  DEFAULT: 'hsl(var(--accient))',   // <-- TYPO: --accient is NOT defined anywhere
  foreground: 'hsl(var(--accent-foreground))',
},
```

`globals.css` defines `--accent` (dark: `217.2 32.6% 17.5%`, light: `210 40% 96.1%`) but never `--accient`. Tailwind therefore emits utility declarations such as:

```css
.bg-accent { background-color: hsl(var(--accient)); }
.hover\:bg-accent:hover { background-color: hsl(var(--accient)); }
focus\:bg-accent:focus { background-color: hsl(var(--accient)); }
data-\[state=open\]:bg-accent[data-state=open] { background-color: hsl(var(--accient)); }
```

Since `--accient` is unresolved, `var(--accient)` is invalid at computed-value time and each declaration is dropped → **transparent background**.

### Impact (matches the reported degradation)

`--accient`/`bg-accent` is used across the shared design system:

| Component | Usage | Effect of undefined `--accient` |
|---|---|---|
| `button.tsx` | `outline`: `hover:bg-accent hover:text-accent-foreground`; `ghost`: `hover:bg-accent hover:text-accent-foreground` | Outline/ghost buttons show no background change on hover → flat, browser-default look |
| `layout/Sidebar.tsx` | nav items: `hover:bg-accent hover:text-accent-foreground` | Sidebar hover rows have no background → flat |
| `components/ui/dropdown-menu.tsx` | `focus:bg-accent`, `data-[state=open]:bg-accent` | Focused/open menu items have no background → text on page background = **poor contrast / unreadable dropdowns** |
| `components/ui/select.tsx` | `focus:bg-accent focus:text-accent-foreground` | Select focus has no background |
| `pages/*` | `hover:bg-accent/50` table/action rows | Hover rows invisible |

Result: text/backgrounds lose intended contrast, buttons and links look like browser defaults, interactive/dropdown surfaces appear blank or broken — i.e. the reported "severely degraded UI."

### What is NOT the cause (ruled out by inspection)

- Global CSS/theme tokens are present and complete in the Vite production bundle and the packaged asar (`--background`, `--foreground`, `--primary`, `--accent`, RTL rule, `@tailwind base/components/utilities` all present).
- `lang="fa"` and `dir="rtl"` are set on `<html>`; `Layout` and `Sidebar` set `dir="rtl"`.
- `formatDate` uses `fa-IR` locale.
- No missing stylesheet import in `main.tsx` (`@/styles/globals.css` imported).
- No CSP, `base`, or `loadFile`/`loadURL` path defect preventing asset load (packaged `loadFile(dist/index.html)` + relative `./assets/...` resolves under `file://`; renderer logs show `did-finish-load` / `ready-to-show` with no errors).
- Fonts/icons: lucide-react icons are SVG-in-JS (bundled); system font stack (`ui-sans-serif`, `system-ui`) covers Persian on Windows via Segoe UI fallback.

## Related infrastructure

- `src/main/userDataDir.ts`: isolated `SIMORGH_USER_DATA_DIR` / `--simorgh-user-data-dir` override, fail-closed, applied via `app.setPath('userData')` before `app.whenReady()`.
- `src/main/index.ts`: `loadFile(rendererPath)` for production; preload/contextIsolation/sandbox intact.
- Packaged runtime verified to launch cleanly against an isolated directory (no production data access).

## Baseline test state (to be rechecked)

Phase 44 reported `vitest run` → 389 passed, 17 failed (all pre-existing `HostDiscoveryPanel.test.tsx`), 1 skipped, plus 1 pre-existing unhandled error in `phase36.test.ts`. This will be re-run as the Phase 45 baseline before/after changes.
