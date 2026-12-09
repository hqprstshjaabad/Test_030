# SIMORGH Phase 45 — Route/Page Acceptance Matrix

## Route inventory (from `src/renderer/App.tsx`)

Router strategy: `HashRouter` (hash-based). Auth gate: unauthenticated renderers show `/auth` (password screen); authenticated renderers show the `Layout` shell with protected routes.

| # | Route | Page component | Visually verified (headed) | Notes |
|---|---|---|---|---|
| 1 | `/auth` | `AuthPage` (login/password) | **VERIFIED** | Screenshot captured (`phase45-shot1-login.png`); app launches, password form renders, React mounts |
| 2 | `/` → `/projects` | `Navigate` to projects | Not tested | Redirect only |
| 3 | `/projects` | `ProjectsPage` | Not tested | Component compiles; no headed screenshot |
| 4 | `/projects/:projectId` | `ProjectDashboardPage` | Not tested | Component compiles; no headed screenshot |
| 5 | `/projects/:projectId/orchestration` | `OrchestrationPage` | Not tested | Component compiles; no headed screenshot |
| 6 | `/projects/:projectId/tasks` | `TasksPage` | Not tested | Component compiles; no headed screenshot |
| 7 | `/projects/:projectId/tools` | `ToolsPage` | Not tested | Component compiles; no headed screenshot |
| 8 | `/projects/:projectId/executors` | `ExecutorsPage` | Not tested | Component compiles; no headed screenshot |
| 9 | `/projects/:projectId/executions` | `ExecutionsPage` | Not tested | Component compiles; no headed screenshot |
| 10 | `/projects/:projectId/credentials` | `CredentialsPage` | Not tested | Component compiles; no headed screenshot |
| 11 | `/projects/:projectId/history` | `HistoryPage` | Not tested | Component compiles; no headed screenshot |
| 12 | `/projects/:projectId/commitments` | `CommitmentsPage` | Not tested | Component compiles; no headed screenshot |
| 13 | `/projects/:projectId/development` | `DevelopmentPage` | Not tested | Component compiles; no headed screenshot |
| 14 | `/projects/:projectId/mcp` | `MCPPage` | Not tested | Component compiles; no headed screenshot |
| 15 | `/settings` | `SettingsPage` | Not tested | Component compiles; no headed screenshot |
| 16 | `/training` | `TrainingCenterPage` | Not tested | Component compiles; no headed screenshot |

Shared layout/shell:
| # | Component | Visually verified | Notes |
|---|---|---|---|
| A | `Layout` (shell + sidebar + header + main outlet) | Not tested | Component compiles; dir="rtl" set |
| B | `Sidebar` (navigation, project list, create dialog) | Not tested | Component compiles; aria-labels present |
| C | `Header` (project title, theme toggle, user dropdown, logout) | Not tested | Component compiles |
| D | `ErrorBoundary` | Not tested | Present in Layout + App |

## Verification status legend

- **VERIFIED** — Route opened in the packaged headed executable and content confirmed via screenshot/console (login screen only).
- **Not tested** — Component compiles and TypeScript passes, but no headed packaged screenshot/console evidence captured for this route in Phase 45. Compilation ≠ visual verification, per the phase requirement.

## Honest assessment

Only the startup/login screen (`/auth`) was visually verified in the packaged headed runtime (screenshot captured: `I:\SIMORGH-test-builds\phase45-20261210-a\logs\phase45-shot1-login.png`). The packaged app launches, `window.simorgh` API is available, React mounts, and no console errors occur on the login screen.

All other routes were NOT visually verified in the packaged executable. They compile successfully (TypeScript exit 0, Vite build exit 0) and are registered in the router, but no headed screenshot or console evidence was captured for them. Per the acceptance criteria, these are marked **Not tested** rather than claimed as verified.

## Blocked items

None blocked by the Phase 45 fix. The `--accient` root cause that previously degraded buttons/dropdowns/accent surfaces is fixed across all shared components used by every route.
