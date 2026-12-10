# `codebase-walkthrough`

> **Category:** Engineering & Onboarding · [← Back to Skills Catalog](../../README.md)

Map any unfamiliar repository in minutes with a verified architecture overview, entry points, end-to-end data flow, local run/test commands, and exact pointers on where to make edits—without raw directory dumps or guesswork.

---

## What It Does

- **Read-Only & Verified:** Inspects real manifests, entry points, and core modules before explaining anything—never guesses from file names or modifies source files.
- **80/20 Signal Over Noise:** Skips raw 200-file tree dumps and surfaces the 5–12 high-leverage files that carry the architecture, paired with a clean 5–10 node architecture diagram.
- **Three Modes:**
  1. **Quick Repo Orientation** — Executive summary, stack, architecture diagram, high-leverage file map, and verified local run/test commands.
  2. **End-to-End Flow Deep-Dive** — Traces one feature, request, or command hop-by-hop from entry to persistence/UI.
  3. **Edit-Ready Map ("Where Do I Change X?")** — Pinpoints exact files, local conventions, and tests to follow before you start coding.
- **Clean Kit Handoffs:** Feeds directly into [`project-spec-planner`](../project-spec-planner/README.md) (for new features) or [`root-cause-debugger`](../root-cause-debugger/README.md) (for tracking down bugs).

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill codebase-walkthrough

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill codebase-walkthrough -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["codebase-walkthrough"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/codebase-walkthrough/` into `~/.gemini/config/skills/codebase-walkthrough/` (global) or `<your-project>/.agents/skills/codebase-walkthrough/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Onboard onto a new repo:**
  > *"Use `codebase-walkthrough` to give me a fast architecture overview, entry points, and run/test commands for this repository."*
- **Trace a specific flow:**
  > *"Use `codebase-walkthrough` to trace how authentication and session refresh work end-to-end across this codebase."*
- **Find where to edit before coding:**
  > *"Use `codebase-walkthrough` to show me the exact files and conventions I should follow to add CSV export."*

---

## Example Interaction

**User**
> Use `codebase-walkthrough` to map this repo and tell me where I'd add a CSV export endpoint.

**Agent**
> ### Codebase Walkthrough — `invoice-api`
>
> **Architecture & Flow**
> ```text
> HTTP Request ──▶ src/routes/*.ts (Zod validation) ──▶ src/services/*.ts (business rules) ──▶ src/db/queries.ts (Drizzle ORM)
> ```
>
> **High-Leverage Files**
> - `src/server.ts` — Express bootstrap, auth middleware, and route mounting
> - `src/routes/invoices.ts` — Invoice REST endpoints & input schemas
> - `src/services/invoiceService.ts` — Totals, tax math, and formatting helpers
> - `src/db/schema.ts` — `invoices` and `line_items` table definitions
>
> **Where to Edit for CSV Export**
> | Change | Exact File | Convention to Match |
> | :--- | :--- | :--- |
> | Add `GET /invoices/export.csv` route | `src/routes/invoices.ts` | Match `requireAuth` + Zod query filter pattern |
> | Stream CSV serializer | `src/services/invoiceService.ts` | Reuse `listInvoicesForOrg()` so tenant scoping stays enforced |
> | Integration test | `tests/routes/invoices.test.ts` | Follow existing `supertest` fixture setup |

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core read-only recon workflow, 3 modes, and evidence-first guardrails |
| [`references/walkthrough-playbook.md`](./references/walkthrough-playbook.md) | Stack-specific recon order, noise filters, flow-tracing steps, and diagram rules |
| [`resources/architecture-brief-template.md`](./resources/architecture-brief-template.md) | Reusable architecture overview and edit-ready map template |
