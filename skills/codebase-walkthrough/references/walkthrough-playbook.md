# Codebase Walkthrough Playbook

Use this playbook to explore unfamiliar repositories fast without getting lost
in boilerplate or generated directories.

---

## 1. Ignore Noise Immediately

Skip reading these unless specifically investigating build/dependency issues:
- `node_modules/`, `.venv/`, `venv/`, `vendor/`, `target/`, `dist/`, `build/`,
  `.next/`, `.nuxt/`, `__pycache__/`, `.git/`
- Auto-generated lockfiles (`package-lock.json`, `yarn.lock`, `poetry.lock`)
  and minified bundles.

---

## 2. Outside-In Recon Order by Stack

| Stack / Type | First Files to Inspect |
| :--- | :--- |
| **JS / TS Web App (Next / Vite / React)** | `package.json`, `src/main.*` or `app/layout.*`, router/routes config, `src/api/` or `app/api/`, state/store folder, `tsconfig.json` |
| **Backend API (Node / Python / Go / Rust)** | Manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`), server bootstrap (`server.*`, `main.*`), router/controllers, DB schema/migrations, auth middleware |
| **CLI / Library / SDK** | Manifest (`bin` / `exports` / `entry_points`), CLI command registry, public index export, core engine module, test suite |
| **Monorepo** | Root workspace config (`pnpm-workspace.yaml`, `turbo.json`, `nx.json`, root `package.json`), then map `apps/*` vs. `packages/*` boundaries |

---

## 3. Tracing an End-to-End Flow (Mode B)

When tracing a specific feature or request, follow the exact hops in order:
1. **Trigger / Entry:** UI event handler, HTTP route, CLI subcommand, or cron
   job.
2. **Validation & Middleware:** Auth checks, schema parsing, rate limits.
3. **Business Logic / Service:** Core transformation, domain rules, state
   updates.
4. **Persistence / Side Effects:** DB queries, file I/O, external APIs, queues.
5. **Response / UI Render:** Returned payload, cache invalidation, UI state
   update.

List each hop as `Step N — <file>:<symbol> → <what it does>`.

---

## 4. Diagram Discipline

- Keep diagrams to **5–10 nodes max**—a diagram with 30 boxes explains nothing.
- Show **direction of data or control flow** clearly (`──▶`).
- Group boilerplate utilities together so the primary domain architecture
  stands out at a glance.
