# `project-spec-planner`

> **Category:** Engineering & Planning · [← Back to Skills Catalog](../../README.md)

Turn a rough project or feature idea into a scoped MVP specification, architectural trade-off analysis, edge-case audit, and ordered vertical build plan **before writing any code**.

---

## What It Does

- **Hard Spec-First Gate:** Prevents the agent from jumping straight into generating files on silent assumptions—no application code is written until you review and approve the spec.
- **Sharp Intake (Max 3–5 Questions):** Inspects an existing repo or notes first, then asks only high-leverage questions that actually change architecture or scope.
- **Scope Razor (Built-In Anti-Overengineering):** Forces every idea into a clear **Core Loop**, **In-Scope (v1)** list, and **Explicit Non-Goals (Deferred to v2+)** so side projects stay shippable.
- **Explicit Architectural Forks:** Surfaces 2–3 concrete options with trade-offs and a clear recommendation whenever a meaningful technical decision comes up.
- **Ordered Vertical Build Slices:** Breaks implementation into 3–7 small, end-to-end testable slices—each with a concrete **Definition of Done** ready to drop into [`daily-production`](../daily-production/README.md) side-project blocks.
- **Three Modes:**
  1. **New Project / MVP Spec** — Greenfield idea to build-ready v1 spec.
  2. **Feature Spec** — Codebase-aware spec for adding a non-trivial feature to an existing repo.
  3. **Spec Critique / Scope Cut** — Pressure-test an existing plan, cut bloat, and catch blind spots.

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill project-spec-planner

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill project-spec-planner -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["project-spec-planner"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/project-spec-planner/` into `~/.gemini/config/skills/project-spec-planner/` (global) or `<your-project>/.agents/skills/project-spec-planner/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **New side project MVP:**
  > *"Use `project-spec-planner` to spec out a lightweight CLI habit tracker synced to local Markdown files."*
- **Feature in an existing repo:**
  > *"Use `project-spec-planner` to design an offline caching layer for this codebase before we touch any code."*
- **Critique & cut scope:**
  > *"Use `project-spec-planner` to critique `docs/plan.md` — cut anything that isn't essential for v1 and flag edge cases."*

---

## Example Interaction

**User**
> Use `project-spec-planner` to spec out a lightweight CLI habit tracker that stores everything in local Markdown files. Keep it simple, solo use, Node/TypeScript.

**Agent**
> ### Project Spec: `habit-md` *(Draft — Awaiting Approval; no source files edited)*
>
> - **Core Loop (v1):** Run `habit check "Reading"` from any terminal → appends today's date to a clean local `habits.md` log and prints your updated streak.
> - **In Scope (v1):** `init`, `add`, `check`, and `status` commands; deterministic Markdown table parser/writer; local config path.
> - **Explicit Non-Goals (v2+):** Cloud sync, web dashboard, multi-user accounts, push notifications.
> - **Key Trade-Off (Storage Format):** *Markdown checklist per day* vs. *Single Markdown table per month*. **Recommendation:** Monthly Markdown table — human-readable in Obsidian/VS Code and trivial to parse safely.
> - **Vertical Build Slices:**
>   1. **Slice 1 (Walking Skeleton):** CLI entry + `habit init` creates `habits.md`. *DoD:* Running `habit init` in a temp dir creates a valid template file.
>   2. **Slice 2 (Check & Streak):** `habit check <name>` updates today's row idempotently and computes current streak. *DoD:* Unit tests pass for consecutive days, missed days, and duplicate checks.
>   3. **Slice 3 (Status & Edge Cases):** `habit status` prints clean table + handles missing/corrupted files gracefully.
>
> Review the spec — want to adjust scope, save to `docs/spec.md`, or start implementing **Slice 1**?

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core agent workflow, spec-first guardrail, and validation checklist |
| [`references/spec-heuristics.md`](./references/spec-heuristics.md) | High-leverage question bank, YAGNI red flags, and vertical slicing rules |
| [`resources/project-spec-template.md`](./resources/project-spec-template.md) | Reusable Markdown specification and vertical build-plan template |
