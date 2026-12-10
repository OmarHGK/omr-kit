# Project Spec: <Project or Feature Name>

> **Mode:** New Project / MVP · Feature Spec · Spec Critique  
> **Status:** Draft — Awaiting Approval  
> **Target v1 Scope:** <1-line summary of the MVP boundary>

---

## 1. Problem & Core Loop

- **Problem:** <What pain point or goal this solves in 1–2 sentences.>
- **Target User:** <Who uses this and in what context.>
- **Core Loop (v1):** <The single end-to-end flow that must work cleanly for v1 to succeed.>

---

## 2. Scope Boundary (In vs. Out)

### In Scope (v1 Must-Haves)
- [ ] <Core capability 1>
- [ ] <Core capability 2>
- [ ] <Core capability 3>

### Explicit Non-Goals (Deferred to v2+)
- <Deferred feature / premature optimization 1 — brief reason>
- <Deferred feature / premature optimization 2 — brief reason>

---

## 3. Key Decisions & Trade-Offs

*(Include only real architectural forks where a choice matters.)*

### Decision 1: <Topic, e.g., Persistence / Stack / Architecture>
- **Option A:** <Approach> — *Pros:* ... | *Cons:* ...
- **Option B:** <Approach> — *Pros:* ... | *Cons:* ...
- **Recommendation:** **Option A** — <1-sentence justification tied to v1 constraints.>

---

## 4. Minimal Architecture & Data Sketch

- **Stack / Runtime:** <Languages, frameworks, storage, key dependencies>
- **Core Components / Modules:**
  - `<module-or-layer-1>`: <responsibility>
  - `<module-or-layer-2>`: <responsibility>
- **Key Data Shapes / Interfaces:**
  ```text
  <Concise schema, entity fields, or API/CLI interface sketch>
  ```
- *(Feature Spec only)* **Affected Files / Integration Points:** `<paths or modules>`

---

## 5. Edge Cases, Risks & Assumptions

### Edge Cases & Failure Modes
- **Empty / First-Run State:** <How the app behaves with zero data>
- **Invalid Input / Boundary Conditions:** <Validation and graceful error handling>
- **External / System Failures:** <Timeouts, missing files, offline, API limits>
- **Security / Data Integrity:** <Secrets, permissions, destructive actions, migrations>

### Working Assumptions
- <Assumption 1>
- <Assumption 2>

---

## 6. Ordered Vertical Build Plan

Each slice is dependency-ordered, end-to-end testable, and sized for 1–2 focused coding sessions.

### Slice 1: <Walking Skeleton / Core Vertical Slice>
- **Goal:** <Smallest end-to-end runnable capability>
- **Key Tasks:**
  - [ ] <Task 1>
  - [ ] <Task 2>
- **Definition of Done:** <Exact command, test, or user flow that proves Slice 1 works>

### Slice 2: <Next Core Capability>
- **Goal:** <What this slice unlocks>
- **Key Tasks:**
  - [ ] <Task 1>
  - [ ] <Task 2>
- **Definition of Done:** <Exact verification check>

### Slice 3: <Polish, Edge Cases & Hardening>
- **Goal:** <Empty states, error handling, tests, or packaging>
- **Key Tasks:**
  - [ ] <Task 1>
  - [ ] <Task 2>
- **Definition of Done:** <Exact verification check>

---

## Next Step

Reply to **approve this spec**, **adjust scope/decisions**, or **start implementing Slice 1**.
