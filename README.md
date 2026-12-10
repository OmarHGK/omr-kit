<div align="center">

# omr-kit

**Curated, zero-bloat agent skills for planning, studying, and building.**  
Built for **Google Antigravity** and compatible with the open [`SKILL.md`](https://agentskills.io) standard.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-10-2ea44f.svg?style=flat-square)](#skills-catalog)
[![Google Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4?style=flat-square)](https://antigravity.google)
[![Agent Skills Spec](https://img.shields.io/badge/Spec-SKILL.md-111111?style=flat-square)](https://agentskills.io)
[![GitHub Stars](https://img.shields.io/github/stars/OmarHGK/omr-kit?style=flat-square)](https://github.com/OmarHGK/omr-kit/stargazers)

[Skills Catalog](#skills-catalog) · [Workflow](#how-the-kit-fits-together) · [Installation](#installation) · [Architecture](#architecture) · [Contributing](#adding-a-skill)

</div>

---

## Philosophy

Most skill repositories are dumping grounds of overlapping prompts. **`omr-kit`** is intentionally small, opinionated, and engineered for daily use:

- **Zero Bloat:** Every skill solves a recurring workflow with clear behavioral guardrails—no filler, no redundant overlaps.
- **Progressive Disclosure:** Agents load only lightweight metadata (`name` + `description`) at startup. Full workflows, heuristics (`references/`), and templates (`resources/`) load strictly on demand.
- **Modular by Default:** Every skill is self-contained with its own `README.md`, install command, and starter prompts so you can install **one skill** or the **entire kit**.

---

## Skills Catalog

Select any skill name for its full guide, install commands, and starter prompts.

| Skill | Category | What It Does | Spec |
| :--- | :--- | :--- | :--- |
| **[`daily-production`](./skills/daily-production/README.md)** | Productivity | Realistic time-blocked daily planning, mid-day replanning, and end-of-day wrap-ups across studies, side projects, and upskilling. | [`SKILL.md`](./skills/daily-production/SKILL.md) |
| **[`weekly-review-and-sprint`](./skills/weekly-review-and-sprint/README.md)** | Productivity | Weekly retrospective and sprint planner that rolls up daily wrap-ups, backwards-plans deadlines, and caps weekly outcomes. | [`SKILL.md`](./skills/weekly-review-and-sprint/SKILL.md) |
| **[`study-companion`](./skills/study-companion/README.md)** | Learning | Interactive study partner for active-recall quizzes, lecture breakdowns, cheat sheets, no-spoiler problem-sheet coaching, and mini-exams. | [`SKILL.md`](./skills/study-companion/SKILL.md) |
| **[`project-spec-planner`](./skills/project-spec-planner/README.md)** | Engineering | Spec-first planner that turns rough ideas or features into scoped MVP specs, trade-off analyses, edge-case audits, and vertical build slices before coding. | [`SKILL.md`](./skills/project-spec-planner/SKILL.md) |
| **[`root-cause-debugger`](./skills/root-cause-debugger/README.md)** | Engineering | Evidence-first debugger that reproduces failures, proves the root cause before editing, applies minimal fixes, and verifies with regression checks. | [`SKILL.md`](./skills/root-cause-debugger/SKILL.md) |
| **[`git-commit-and-pr-prep`](./skills/git-commit-and-pr-prep/README.md)** | Engineering | Pre-ship git auditor that catches secrets and debug leftovers, splits mixed diffs into atomic conventional commits, and drafts accurate PR descriptions. | [`SKILL.md`](./skills/git-commit-and-pr-prep/SKILL.md) |
| **[`frontend-ui-polish`](./skills/frontend-ui-polish/README.md)** | Frontend & Design | UI craft skill with 15 visual aesthetic presets, smart "Best For" matching, Bring-Your-Own-Reference support, complete UI states, and WCAG AA hygiene. | [`SKILL.md`](./skills/frontend-ui-polish/SKILL.md) |
| **[`codebase-walkthrough`](./skills/codebase-walkthrough/README.md)** | Engineering | Fast, read-only repo mapper that produces verified architecture diagrams, entry points, end-to-end data flows, and exact pointers on where to make edits. | [`SKILL.md`](./skills/codebase-walkthrough/SKILL.md) |
| **[`code-review-and-security-audit`](./skills/code-review-and-security-audit/README.md)** | Security & Review | Senior-engineer diff and module auditor that catches auth/injection flaws, concurrency bugs, N+1 queries, and contract breaks ranked by severity. | [`SKILL.md`](./skills/code-review-and-security-audit/SKILL.md) |
| **[`automated-test-writer`](./skills/automated-test-writer/README.md)** | Testing | Behavior-first unit and integration test writer covering edge cases and failure paths without brittle over-mocking, verified against your real test runner. | [`SKILL.md`](./skills/automated-test-writer/SKILL.md) |

---

## How the Kit Fits Together

Each skill works standalone, and together they form a clean execution loop:

```text
weekly-review-and-sprint   ──▶  Sets weekly outcomes, deadline buffers & day-level focus
          │
          ▼
   daily-production        ──▶  Time-blocks your day with concrete Definitions of Done
     ├── study-companion                 (Interactive quizzes, problem-sheet hints & resume points)
     ├── codebase-walkthrough            (Verified architecture map, data flows & where to edit)
     ├── project-spec-planner            (MVP specs & vertical build slices before writing code)
     ├── frontend-ui-polish              (15 visual UI presets, custom references, states & a11y craft)
     ├── root-cause-debugger             (Evidence-first bug isolation & verified fixes when code breaks)
     ├── automated-test-writer           (Behavior-first unit & integration tests verified with your runner)
     ├── code-review-and-security-audit  (Severity-ranked security, logic & performance review before merge)
     └── git-commit-and-pr-prep          (Diff hygiene audit, atomic commits & accurate PR descriptions)
```

---

## Installation

### Install a Single Skill *(Recommended)*

Pull only the skill you need without installing the full repository:

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill <skill-name>

# Global (available across all workspaces)
npx skills add OmarHGK/omr-kit --skill <skill-name> -g
```

Once installed, trigger it naturally in Antigravity (IDE, App, or `agy` CLI) or reference it directly (e.g., *"Use `project-spec-planner` to spec out my CLI tool before we code"*).

<details>
<summary><strong>Alternative: Install the full kit as an Antigravity plugin</strong></summary>

Install every skill in `omr-kit` at once using the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/OmarHGK/omr-kit.git
```

Verify with `agy plugin list`. Cloning and opening this repository directly in Antigravity also auto-discovers all skills via [`.agents/skills.json`](./.agents/skills.json).

</details>

---

## Architecture

1. **Discovery:** Antigravity indexes only the YAML frontmatter (`name` and `description`) from each `SKILL.md` (`README.md` files are ignored by the agent).
2. **Activation:** When your prompt matches a skill's trigger description, the agent loads its `SKILL.md` workflow and guardrails.
3. **On-Demand Context:** Deeper heuristics (`references/`) and reusable templates (`resources/`) are read only when a step calls for them.

```text
omr-kit/
├── .agents/
│   └── skills.json                  # Local workspace auto-discovery
├── plugin.json                      # Antigravity plugin manifest
├── skills/
│   └── <skill-name>/
│       ├── README.md                # Human guide, single-skill install & prompts
│       ├── SKILL.md                 # Agent instructions (frontmatter + workflow)
│       ├── references/              # On-demand heuristics & playbooks
│       └── resources/               # Reusable Markdown templates
├── LICENSE
└── README.md
```

---

## Adding a Skill

1. Create a descriptive, lowercase hyphenated folder under `skills/<skill-name>/`.
2. Add `SKILL.md` with YAML frontmatter (`name` + third-person trigger `description`) and portable, concise instructions (no hardcoded local paths).
3. Add a per-skill `README.md` with features, install commands, and starter prompts.
4. Register the skill in the [Skills Catalog](#skills-catalog) above and update `plugin.json`.

---

## License

Released under the [MIT License](./LICENSE).
