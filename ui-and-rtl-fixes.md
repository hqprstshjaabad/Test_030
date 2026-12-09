# SIMORGH Phase 45 — UI and RTL Fixes

## Summary of changes

All changes target shared design-system infrastructure (not page-specific overrides), preserving the existing SIMORGH design identity and RTL architecture.

### 1. Root-cause fix: `accent` design token (tailwind.config.ts)

**File changed:** `tailwind.config.ts` (line 41)

**Defect:** `accent.DEFAULT` was mapped to `hsl(var(--accient))`, but `--accient` is undefined anywhere. `globals.css` defines `--accent` (dark: `217.2 32.6% 17.5%`, light: `210 40% 96.1%`). Because `var(--accient)` is unresolved, every `bg-accent`/`hover:bg-accent`/`focus:bg-accent`/`data-[state=open]:bg-accent` declaration was dropped at computed-value time (transparent background).

**Fix:** `DEFAULT: 'hsl(var(--accent))'` (references the defined `--accent`).

**Why this restores the design (not a cosmetic re-skin):** `--accent` was already defined in `globals.css` and already consumed by tokens elsewhere; the fix simply makes the Tailwind `accent` color resolve to the existing defined variable. No colors, borders, radii, spacing, or iconography were changed.

**Impacted shared components (all now render accent backgrounds correctly):**
- `button.tsx`: `outline` (`hover:bg-accent hover:text-accent-foreground`), `ghost` (`hover:bg-accent hover:text-accent-foreground`)
- `layout/Sidebar.tsx`: nav item hover rows (`hover:bg-accent hover:text-accent-foreground`)
- `components/ui/dropdown-menu.tsx`: `focus:bg-accent`, `data-[state=open]:bg-accent`
- `components/ui/select.tsx`: `focus:bg-accent focus:text-accent-foreground`
- Pages: `hover:bg-accent/50` table/action rows (ProjectDashboard, Development, MCP, Tools, Tasks, History, Credentials, Executors, Executions)

### 2. Accessibility fixes: icon-only buttons missing accessible names

Added `aria-label` to icon-only `<Button size="icon">` elements that had none (Persian labels matching button function):

| File | Element | aria-label added |
|---|---|---|
| `pages/CredentialsPage.tsx` | Copy credential value | `"کپی مقدار"` |
| `pages/CredentialsPage.tsx` | More options (dropdown trigger) | `"گزینه‌های بیشتر"` |
| `pages/DevelopmentPage.tsx` | More options (dropdown trigger) | `"گزینه‌های بیشتر"` |
| `pages/DevelopmentPage.tsx` | Delete plan phase | `"حذف مرحله"` |
| `pages/ExecutionsPage.tsx` | Expand/collapse execution | `"بستن"` / `"باز کردن"` |
| `pages/ExecutorsPage.tsx` | More options (dropdown trigger) | `"گزینه‌های بیشتر"` |
| `pages/HistoryPage.tsx` | Expand/collapse history entry | `"بستن"` / `"باز کردن"` |
| `pages/MCPPage.tsx` | More options (dropdown trigger) | `"گزینه‌های بیشتر"` |
| `pages/MCPPage.tsx` | Invoke (disabled) | `"اجرا"` |
| `pages/OrchestrationPage.tsx` | Collapse/expand sidebar | `"بستن نوار کناری"` / `"باز کردن نوار کناری"` |
| `pages/OrchestrationPage.tsx` | More options (×3 dropdown triggers) | `"گزینه‌های بیشتر"` |
| `pages/OrchestrationPage.tsx` | Expand/collapse goal/task/event rows | `"بستن"` / `"باز کردن"` |
| `pages/OrchestrationPage.tsx` | Error alert icon | `"خطا"` |
| `pages/TasksPage.tsx` | More options (dropdown trigger) | `"گزینه‌های بیشتر"` |
| `pages/ToolsPage.tsx` | More options (dropdown trigger) | `"گزینه‌های بیشتر"` |

Sidebar's create-project button already had `aria-label="Create project"`; collapsed nav items already had `aria-label`. No change needed there.

### 3. Persian RTL / typography audit (no change needed — verified correct)

| Area | Status |
|---|---|
| `lang="fa" dir="rtl"` on `<html>` | Present (index.html) |
| `dir="rtl"` on Layout + Sidebar | Present |
| RTL CSS rule `[dir="rtl"]` | Present in globals.css |
| `flex-row` blanket reversal | Present in globals.css (only elements with explicit `.flex-row` class) |
| Date formatting (`fa-IR`) | `formatDate` uses `toLocaleDateString('fa-IR', ...)` |
| Persian text encoding | Valid UTF-8 in source (no replacement characters) |
| Fonts/icons | lucide-react icons are SVG-in-JS (bundled, no network); system font stack covers Persian via Segoe UI |
| Mixed Persian/Latin, paths, emails, numbers | Rendered with inherited font stack; no API/data formats altered |

No RTL or typography source change was required — the existing infrastructure was already correct. The visual degradation reported was caused by the `--accient` token defect (transparent interactive surfaces), not by RTL.

### 4. Verification of fix

- `tailwind.config.ts` no longer contains `--accient`; `accent.DEFAULT` → `hsl(var(--accent))`
- `globals.css` defines `--accent` (no `--accient`)
- Production Vite build output CSS: `hsl(var(--accent))` present, `hsl(var(--accient))` absent
- Packaged `app.asar`: 0 occurrences of `hsl(var(--accient))`, 3 occurrences of `hsl(var(--accent))`
- TypeScript: exit 0
- Tests: no regressions (395 passed, 17 pre-existing failures unrelated, 1 skipped; 6 new focused theme tests pass)
- Packaged runtime: app launches, renders, `window.simorgh` available, React mounts, clean shutdown

### Regression test added

`src/test/ui-theme.test.ts` (6 tests): asserts `accent.DEFAULT` resolves to `--accent` (not `--accient`), `--accent` defined in globals.css, main.tsx imports globals.css, index.html declares `lang="fa"`/`dir="rtl"`, `formatDate` uses `fa-IR`.
