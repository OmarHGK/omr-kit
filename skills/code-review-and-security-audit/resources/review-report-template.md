# Code Review & Security Audit Report

> **Scope:** `<PR / branch / file(s) / module>`  
> **Verdict:** Approve · Approve with Minor Notes · Request Changes

## Summary

<2–3 sentences summarizing overall code quality, security posture, and the
highest-leverage takeaway.>

---

## Findings

### Critical *(Must Fix Before Merge / Launch)*
- **[C1] `<Short title>`** — `<file:line>`
  - **Impact:** <Concrete exploit, data-loss, or crash scenario>
  - **Fix:** <Exact code-level or architectural fix>

### High *(Likely Bug, Auth Gap, or Broken Contract)*
- **[H1] `<Short title>`** — `<file:line>`
  - **Impact:** <What fails and when>
  - **Fix:** <Concrete fix>

### Medium *(Performance, Reliability, or Maintainability)*
- **[M1] `<Short title>`** — `<file:line>`
  - **Impact:** <Why it matters>
  - **Fix:** <Concrete improvement>

### Low / Optional *(Max 3)*
- **[L1]** `<file:line>` — <1-line optional suggestion>

*(Omit empty severity sections or write "None found.")*

---

## What Looks Good

- <1–2 brief genuine positives observed in the code>

## Next Step

Reply if you'd like me to **apply the Critical/High fixes** or **add regression
tests** for any finding above.
