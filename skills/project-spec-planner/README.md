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

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core agent workflow, spec-first guardrail, and validation checklist |
| [`references/spec-heuristics.md`](./references/spec-heuristics.md) | High-leverage question bank, YAGNI red flags, and vertical slicing rules |
| [`resources/project-spec-template.md`](./resources/project-spec-template.md) | Reusable Markdown specification and vertical build-plan template |
