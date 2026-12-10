# Codebase Walkthrough: <Repository Name>

> **Mode:** Quick Orientation · Flow Deep-Dive · Edit-Ready Map  
> **Stack:** <Primary language(s), framework(s), storage/runtime>

---

## 1. Executive Summary

<2–3 sentences explaining what this repo does, who it serves, and its core
architectural style.>

---

## 2. Architecture & Data Flow

```text
<Concise 5–10 node ASCII diagram showing entry points ──▶ core logic ──▶ storage/outputs>
```

---

## 3. High-Leverage Files (The 80/20 Map)

| Path | Role |
| :--- | :--- |
| `<entry-point-file>` | <Bootstrap / routing / CLI entry> |
| `<core-domain-file>` | <Primary business logic or orchestration> |
| `<data-or-state-file>` | <Schema, persistence, or state management> |
| `<config-file>` | <Environment, build, or runtime config> |

---

## 4. Verified Local Commands

- **Install:** `<exact command>`
- **Run / Dev:** `<exact command>`
- **Test:** `<exact command>`
- **Build / Lint:** `<exact command>`

*(Only list commands verified in manifests/scripts.)*

---

## 5. Conventions, Gotchas & Where to Edit

- **Conventions to Follow:** <Patterns, folder placement, naming, error handling>
- **Watch Out For:** <Non-obvious coupling, env requirements, or sharp edges>

*(For Mode C — Edit-Ready Map)*
| Change Needed | Exact File(s) to Touch | Pattern / Test to Match |
| :--- | :--- | :--- |
| <Part 1> | `<path>` | `<existing sibling or test>` |

---

## Next Step

Ask to **trace a specific flow deeper**, **spec a new feature**
(`project-spec-planner`), or **investigate a bug** (`root-cause-debugger`).
