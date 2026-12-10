# Automated Testing Heuristics

Use these rules to write durable, high-signal tests that survive refactoring
and catch real bugs.

---

## 1. The Anti-Pattern Filter (Never Write These)

- **Tautology / Mock-Echo Tests:** Mocking `repo.findUser` to return `{ id: 1 }`
  and asserting `expect(result).toEqual({ id: 1 })` when the function does
  nothing else—this proves nothing.
- **Snapshot Spam:** Dumping 500-line JSON/HTML snapshots that break on every
  harmless tweak and get blindly updated with `-u`. Prefer targeted assertions
  on meaningful outputs.
- **Brittle Internal Assertions:** Checking `expect(helperFn).toHaveBeenCalledTimes(2)`
  on private helpers so any safe refactor breaks the test suite.
- **Flaky Time / Network Dependencies:** Depending on `Date.now()`, local
  timezone, random UUIDs without seeding/pattern matching, or live internet
  endpoints.
- **Shared Mutable State:** Test B only passes because Test A inserted a row
  or mutated a module-level cache first.

---

## 2. Boundary & Edge-Case Matrix

| Input Type | High-Signal Edge Cases to Test |
| :--- | :--- |
| **Strings** | `""`, whitespace-only `"   "`, very long input, special chars/unicode, leading/trailing spaces |
| **Numbers** | `0`, `-1`, boundary min/max, floating-point precision (currency/rates), `NaN` / `Infinity` |
| **Collections** | Empty `[]`, single element `[x]`, duplicate items, unsorted input, pagination boundaries |
| **Dates / Time** | Midnight/month/leap-year boundaries, expired vs. just-before-expiry timestamps, UTC vs. offset |
| **Auth / Permissions** | Unauthenticated, wrong role, valid user accessing *another* user's resource (IDOR) |
| **Async / External** | Timeout, HTTP 4xx/5xx, malformed JSON, retry exhaustion, concurrent duplicate calls |

---

## 3. Unit vs. Integration Balance

- **Pure domain logic / parsers / validators / state reducers:** Fast **unit
  tests** with zero mocks—hit every branch and boundary.
- **API routes / DB queries / CLI commands / UI forms:** Prefer focused
  **integration tests** exercising the real router, schema validation, and
  rendering with only external third-party boundaries faked.

---

## 4. Naming Convention

Name tests by **behavior + condition + expected outcome**:
- Good: `returns 400 when quantity is zero or negative`
- Good: `preserves existing items when duplicate import is retried`
- Avoid: `works correctly`, `handles edge case`, `test_fn_1`
