# SIMORGH Phase 45 — Additional Defects and Fixes

## Additional defects discovered during the UI audit

During the shared-component audit, the following low-risk, directly related defect was found and fixed in the same phase:

### Defect: Icon-only buttons missing accessible names (a11y)

**Observed defect:** Multiple `<Button variant="ghost" size="icon">` elements across pages rendered only an icon (lucide-react SVG) with no `aria-label`, `aria-labelledby`, or `title`. Screen-reader users would hear an unlabeled or ambiguous control; the button's purpose was not exposed.

**Scope:** 17 icon-only button instances across `CredentialsPage`, `DevelopmentPage`, `ExecutionsPage`, `ExecutorsPage`, `HistoryPage`, `MCPPage`, `OrchestrationPage`, `TasksPage`, `ToolsPage`. (Sidebar's create-project button and collapsed nav items already had labels.)

**Change:** Added a Persian `aria-label` matching each button's function to every affected instance (see `ui-and-rtl-fixes.md` for the full table). Example:
- Credentials "copy value" button → `aria-label="کپی مقدار"`
- More-options dropdown triggers → `aria-label="گزینه‌های بیشتر"`
- Expand/collapse chevrons → `aria-label="بستن"` / `"باز کردن"`
- Sidebar toggle → `aria-label="بستن نوار کناری"` / `"باز کردن نوار کناری"`
- Disabled MCP invoke → `aria-label="اجرا"`
- Error alert icon → `aria-label="خطا"`

**Verification:**
- Re-ran the icon-button accessibility audit: all icon-only `<Button size="icon">` elements now carry an accessible name (the one remaining Sidebar hit was a false positive — it already has `aria-label="Create project"`)
- TypeScript: exit 0
- Tests: no regressions (full suite 395 passed / 17 pre-existing failures / 1 skipped — identical to baseline)

### Defects NOT fixed (documented, out of scope for this phase)

None of the additional fixes altered business rules, API/data formats, or introduced unrelated features. All fixes are directly related to the UI/accessibility quality work of Phase 45.

## Pre-existing conditions observed (not fixed, reported)

- `HostDiscoveryPanel.test.tsx`: 15 pre-existing test failures (unrelated to UI styling; present in Phase 44 baseline)
- `integration.test.ts`: 2 pre-existing failures (subprocess/HTTP tool adapters)
- `phase36.test.ts`: 1 pre-existing unhandled error (`childProcess.removeAllListeners`)
- ESLint cannot run: `typescript-eslint` not installed in node_modules (environment limitation)
- `better-sqlite3` ABI mismatch: not reproducible from source (see `native-module-reproducibility.md`)
- `sqlite3` devDependency napi-v36 prebuild 404 warning: non-fatal, pre-existing
- Packaged headed GUI verification beyond the single login-screen screenshot was not performed (automation limitation documented in `packaged-runtime-verification.md`)
