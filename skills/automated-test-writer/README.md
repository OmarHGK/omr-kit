# `automated-test-writer`

> **Category:** Engineering & Testing · [← Back to Skills Catalog](../../README.md)

Write high-signal, **behavior-first** unit and integration tests covering happy paths, edge cases, and failure modes—without brittle over-mocking—matching your repo's real test runner and verifying every test actually passes.

---

## What It Does

- **Behavior-First Discipline:** Tests observable outputs, contracts, and side effects rather than brittle internal implementation details or mock-echo tautologies.
- **Complete 4-Pillar Coverage:** Systematically covers **Happy Paths**, **Boundary & Edge Cases** (empty, zero, null, duplicates, limits), **Error & Failure Paths**, and **State / Idempotency Invariants**.
- **Zero Over-Mocking:** Fakes only true external boundaries (network, clock, third-party SDKs)—never mocks the unit under test.
- **Repo-Native & Verified:** Detects your existing test runner (Vitest, Jest, Pytest, Go, Rust, etc.), matches local conventions, **runs the suite**, and refuses to weaken a test if it uncovers a real production bug.
- **Three Modes:**
  1. **Write Tests for Feature / Module**
  2. **Close Coverage & Edge-Case Gaps**
  3. **Test Plan Only** (outline the high-signal test matrix before writing code)

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill automated-test-writer

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill automated-test-writer -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["automated-test-writer"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/automated-test-writer/` into `~/.gemini/config/skills/automated-test-writer/` (global) or `<your-project>/.agents/skills/automated-test-writer/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Add tests for a new module:**
  > *"Use `automated-test-writer` to write behavior-first unit and integration tests for `src/services/billing.ts` covering edge cases and failure paths, then run the suite."*
- **Close coverage gaps:**
  > *"Use `automated-test-writer` to audit `tests/auth.test.ts` and add the missing boundary, error, and permission tests."*
- **Test plan first:**
  > *"Use `automated-test-writer` in test-plan mode to design the test matrix for our CSV import feature before writing code."*

---

## Example Interaction

**User**
> Use `automated-test-writer` to add behavior-first tests for `src/services/discount.ts` and run the suite.

**Agent**
> Detected **Vitest** (`npm test`) and matched conventions in `tests/services/`.
>
> **Added `tests/services/discount.test.ts` (9 behavior-first tests, zero internal mocks):**
> - **Happy Paths:** Applies percentage and fixed-amount coupons accurately with currency rounding.
> - **Boundaries:** Handles `0%`, `100%` (clamped at `$0.00`, never negative), empty cart, and exact expiry timestamp (using controlled fake clock).
> - **Failure Paths:** Rejects expired codes, unknown codes, and non-stackable coupon combinations with typed domain errors.
>
> **Verification:** `npx vitest run tests/services/discount.test.ts` — **9/9 passed** (142ms).

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core behavior-first test writing workflow, anti-mocking guardrails, and run verification |
| [`references/testing-heuristics.md`](./references/testing-heuristics.md) | Anti-pattern filter, boundary/edge-case matrix, unit vs. integration balance, and naming rules |
| [`resources/test-plan-template.md`](./resources/test-plan-template.md) | Clean reusable test matrix template for planning before writing tests |
