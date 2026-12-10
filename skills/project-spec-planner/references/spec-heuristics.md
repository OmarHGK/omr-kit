# Spec Planning Heuristics

Use these heuristics to keep specifications sharp, realistic, and free of
overengineering.

---

## 1. High-Leverage Clarifying Questions

Never dump a 15-question questionnaire. Pick the **3–5 questions** that would
actually change the design:

- **Outcome:** *"What does a successful v1 look like when you demo it in 2 minutes?"*
- **User & Context:** *"Is this solo/personal use, a small team, or public multi-user?"*
- **Data & Persistence:** *"Does state need to survive restarts/devices, or is local storage/files enough for v1?"*
- **Constraints:** *"Are there hard stack, hosting, budget, or deadline constraints?"*
- **Existing Repo (Feature Mode):** *"Are there existing patterns, endpoints, or data models this feature must stay compatible with?"*

If the user gives a short answer like *"keep it simple, you pick"*, commit to the
simplest practical default, write it under **Assumptions**, and keep moving.

---

## 2. The Scope Razor (Anti-Overengineering / YAGNI Red Flags)

Before approving any v1 requirement, test it against:
> *"If we cut this from v1, does the Core Loop still work end-to-end?"*

Common v1 bloat traps to push into **Non-Goals (v2+)**:
- **Premature Auth & Roles:** Building full RBAC, OAuth, or org teams when v1 is single-user or can start with a single local session.
- **Premature Scale:** Queues, Redis caches, microservices, or multi-region setups before a single user hits a bottleneck.
- **Settings & Dashboards:** Admin panels, analytics charts, theme editors, or notification preferences before the primary workflow works.
- **Speculative Abstractions:** Generic plugin frameworks, multi-provider adapters, or repository wrappers when there is only one concrete implementation.
- **Edge-Case Perfectionism:** Supporting 10 export formats or complex undo/redo before the core create/read/update flow is solid.

---

## 3. Feature Spec vs. Greenfield Checks

### Greenfield (New Project / MVP)
- Bias toward a **walking skeleton** as Slice 1: smallest runnable app with the real stack, build/run command, and one working end-to-end path.
- Keep dependencies minimal—prefer built-in platform features or one boring, well-supported library over custom scaffolding.

### Existing Codebase (Feature Spec)
- Inspect the repo first: check `package.json` / `pyproject.toml` / manifests, routing, state management, DB schema, and test setup.
- Match existing conventions—do not introduce a second state manager, ORM, or styling system unless explicitly requested.
- Explicitly list **Affected Files / Modules** and **Backward-Compatibility / Migration Risks**.

### Spec Critique / Scope Cut Mode
- Lead with **3–5 highest-impact findings** (missing edge cases, hidden coupling, scope bloat, ambiguous requirements).
- Show a concrete **Cut List** (what to drop or defer to v2+) and a **Tightened Build Order**.

---

## 4. Vertical Slicing Rules

Good build plans slice **vertically** (thin end-to-end capabilities), not
**horizontally** (all DB → all API → all UI).

| Horizontal (Avoid) | Vertical (Prefer) |
| :--- | :--- |
| Slice 1: Create all 8 DB tables | Slice 1: Walking skeleton — create & view 1 item end-to-end |
| Slice 2: Write all API endpoints | Slice 2: Edit, validate, and persist changes with error handling |
| Slice 3: Build all UI screens | Slice 3: Core workflow action (e.g., filter, export, or compute) |
| Slice 4: Wire everything & fix bugs | Slice 4: Edge cases, empty/loading states, and polish |

### Definition of Done (DoD) Standard
Every slice must end with a **verifiable check**, such as:
- A command or test that passes (`npm test`, `pytest`, curl check)
- A concrete user flow observable in the UI/CLI (*"User submits form with empty title → inline error shown; valid title → saved and persists across reload"*)
- Sized so each slice fits cleanly into 1–2 focused coding sessions (making it directly usable in `daily-production` side-project blocks).
