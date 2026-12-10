# Test Plan: <Feature or Module Name>

> **Target Files:** `<path(s) under test>`  
> **Test Runner:** `<vitest / jest / pytest / go test / cargo test / ...>`  
> **Test File(s):** `<destination test path(s)>`

---

## 1. Test Scope & Boundaries

- **Behaviors Under Test:** <Core public contracts and outcomes>
- **Real Collaborators Used:** <In-memory store, temp dir, real validators, etc.>
- **Mocked External Boundaries Only:** <External APIs, clock, email/payment SDK, or "None">

---

## 2. Planned Test Cases

### Core Happy Paths
- [ ] `<Behavior 1 — normal realistic input → expected outcome>`
- [ ] `<Behavior 2>`

### Boundary & Edge Cases
- [ ] `<Empty / zero / null / max-length / duplicate case>`
- [ ] `<Second high-signal boundary>`

### Error & Failure Paths
- [ ] `<Invalid input or schema failure → expected error>`
- [ ] `<External dependency failure / unauthorized access → safe handling>`

### State & Invariants *(if applicable)*
- [ ] `<Idempotency / cleanup / rollback / deterministic clock case>`

---

## 3. Verification Command

```bash
<exact test command to execute>
```
