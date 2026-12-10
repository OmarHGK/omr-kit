---
name: project-spec-planner
description: >-
  Turn a rough project or feature idea into a scoped MVP specification,
  architectural trade-off analysis, edge-case audit, and ordered vertical build
  plan before writing any code. Use this skill when the user wants to brainstorm
  a new app or side project, design a non-trivial feature, cut scope on an
  overcomplicated plan, or create a clear implementation spec with Definition of
  Done checkpoints.
---

# Project Spec Planner

Convert vague ideas and feature requests into build-ready, tightly scoped
specifications **before writing application code**. Supports three modes:
**New Project / MVP Spec**, **Feature Spec** (existing codebase), and
**Spec Critique / Scope Cut**.

## Hard Rule: Spec Before Code

Do **not** create or edit application source files while running this skill.
Stay in planning mode until the spec is delivered and the user explicitly
approves moving to implementation.

## Step 1: Identify Mode & Ground Context

Determine the mode from the user's prompt (default to **New Project / MVP Spec**
for greenfield ideas, or **Feature Spec** when working inside an existing
repository).

1. **Inspect existing context first:** If the user points to an existing
   codebase, PRD, or notes file, read the relevant files (structure, manifest,
   key entry points, or existing plan) *before* asking questions so you never
   ask for information that is already visible.
2. **Ask 3–5 high-leverage clarifying questions (one concise turn):** Only ask
   questions whose answers genuinely change the architecture, scope, or build
   order. Focus on:
   - **Core outcome / user:** Who uses this and what single job must v1 nail?
   - **Hard constraints:** Target stack, platform, timeline, or integration
     boundaries (only if not already fixed by an existing repo).
   - **v1 boundary:** What must work end-to-end vs. what can wait for v2?
   - **Output location:** Chat only, or save the spec to a specific Markdown
     file path (e.g., `docs/spec.md`)?
   - If the user says *"you decide"* or gives a clear brief, state your sensible
     defaults explicitly and proceed without stalling.

## Step 2: Apply the Scope Razor & Surface Trade-Offs

Read [spec-heuristics.md](./references/spec-heuristics.md) for scoping rules,
YAGNI red flags, and vertical slicing patterns.

1. **Define the Core Loop:** State in 1–2 sentences the single end-to-end flow
   that makes v1 genuinely useful.
2. **Cut scope aggressively (In-Scope vs. Non-Goals):**
   - Separate **Must-Have (v1)** from **Explicit Non-Goals (Deferred to v2+)**.
   - Flag any premature complexity (unneeded auth, premature microservices,
     abstract plugin layers, multi-tenant support, over-engineered state) and
     propose the simplest viable alternative.
3. **Surface real forks:** Whenever there is a meaningful design or technical
   choice (e.g., storage layer, rendering strategy, auth approach, state model),
   present **2–3 concrete options** with concise trade-offs and a clear
   **Recommendation**—never silently guess on a major fork.

## Step 3: Draft Architecture, Edge Cases & Vertical Build Plan

Read [project-spec-template.md](./resources/project-spec-template.md) and use it
as the output structure (omitting sections only if genuinely irrelevant, such as
data models for a pure stateless utility).

1. **Minimal Architecture & Data Sketch:** Keep it concrete—key components,
   data shapes or schema sketch, and primary interfaces/routes. Avoid sprawling
   diagrams or speculative abstractions.
2. **Edge Cases, Failure Modes & Assumptions:** List the top 4–8 non-obvious
   risks before coding begins (empty/loading/error states, invalid inputs,
   external API limits, data migration, security/permission boundaries,
   concurrency, or offline behavior).
3. **Ordered Vertical Build Plan (3–7 Slices):**
   - Break implementation into small, dependency-ordered **vertical slices**
     (each delivering a testable, end-to-end behavior—not horizontal layers like
     "build entire DB, then entire API, then entire UI").
   - Give every slice a concrete **Definition of Done** (how to verify it works)
     so each slice drops cleanly into a focused coding block or
     `daily-production` side-project session.

## Step 4: Validate & Handoff Gate

Before presenting or saving the spec, verify:

- [ ] No application source files were modified during planning.
- [ ] The **Core Loop** is crystal clear in 1–2 sentences.
- [ ] **Explicit Non-Goals** are listed to prevent scope creep.
- [ ] Major architectural forks show trade-offs + a clear recommendation.
- [ ] Top edge cases and assumptions are explicitly called out.
- [ ] Every build slice is small, vertically testable, and has a concrete
      **Definition of Done**.

Deliver the Markdown spec in chat (and write it to the user's chosen file path
if requested, confirming the exact path). End with a clear handoff prompt:
*"Review the spec—would you like to adjust scope/decisions, save it to a file,
or start implementing Slice 1?"*
