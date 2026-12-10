<div align="center">

# omr-kit

**Curated, zero-bloat agent skills for planning, studying, and building.**  
Built for **Google Antigravity** and compatible with the open [`SKILL.md`](https://agentskills.io) standard.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-10-2ea44f.svg?style=flat-square)](#skills-showcase)
[![Google Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4?style=flat-square)](https://antigravity.google)
[![Agent Skills Spec](https://img.shields.io/badge/Spec-SKILL.md-111111?style=flat-square)](https://agentskills.io)

[Skills Showcase](#skills-showcase) · [Workflow](#how-the-kit-fits-together) · [Installation](#installation) · [Architecture](#architecture) · [Contributing](#adding-a-skill)

</div>

---

## Philosophy

Most skill repositories are dumping grounds of overlapping prompts. **`omr-kit`** is intentionally small, opinionated, and engineered for daily use:

- **Zero Bloat:** Every skill solves a recurring workflow with strict behavioral guardrails—no filler, no redundant overlaps.
- **Progressive Disclosure:** Agents load only lightweight metadata (`name` + `description`) at startup. Full workflows, heuristics (`references/`), and templates (`resources/`) load strictly on demand.
- **Modular by Default:** Every skill ships with its own `README.md`, interactive example, install command, and starter prompts so you can install **one skill** or the **entire kit**.

---

## Skills Showcase

### Studying & Planning

#### 1. [`daily-production`](./skills/daily-production/README.md) · *Productivity* · [`SKILL.md`](./skills/daily-production/SKILL.md)
Realistic, time-blocked daily planner built for balancing **university coursework**, **side projects**, and **upskilling**.
- Supports **Kickoff Planning**, **Mid-Day Replanning**, and **End-of-Day Wrap-Up** without deleting breaks.
- Asks for **general vs. detailed** study granularity and requires a concrete **Definition of Done** on every side-project block.
- Moves excess tasks into an explicit **Overflow / Backlog** instead of cramming impossible durations.
```bash
npx skills add OmarHGK/omr-kit --skill daily-production
```

#### 2. [`weekly-review-and-sprint`](./skills/weekly-review-and-sprint/README.md) · *Productivity* · [`SKILL.md`](./skills/weekly-review-and-sprint/SKILL.md)
Macro weekly retrospective and sprint planner that feeds directly into `daily-production`.
- Rolls up daily wrap-ups to spot estimation drift and carryover patterns.
- Backwards-plans exams and hard deadlines with **24–48h soft-deadline buffers**, caps weekly outcomes at **3**, and names what is **Explicitly Parked**.
```bash
npx skills add OmarHGK/omr-kit --skill weekly-review-and-sprint
```

#### 3. [`study-companion`](./skills/study-companion/README.md) · *Learning* · [`SKILL.md`](./skills/study-companion/SKILL.md)
Interactive study partner for lectures, problem sheets, and exam prep.
- Fluid multi-mode coaching: **Active-Recall Quizzes**, **No-Spoiler Problem-Sheet Hints**, **Concept Breakdowns**, **"When-to-Use-What" Cheat Sheets**, and **Timed Mini-Exams**.
- Wraps every session with **Solid / Weak Spots / Exact Resume Point** ready for your next study block.
```bash
npx skills add OmarHGK/omr-kit --skill study-companion
```

---

### Engineering, Design & Shipping

#### 4. [`codebase-walkthrough`](./skills/codebase-walkthrough/README.md) · *Engineering* · [`SKILL.md`](./skills/codebase-walkthrough/SKILL.md)
Fast, read-only repository mapper that turns unfamiliar codebases into a verified mental model in minutes.
- Produces a **5–10 node architecture diagram**, the **80/20 high-leverage file map**, and verified local run/test commands—never raw directory dumps.
- Includes **End-to-End Flow Deep-Dive** and **Edit-Ready Map ("Where Do I Change X?")** modes.
```bash
npx skills add OmarHGK/omr-kit --skill codebase-walkthrough
```

#### 5. [`project-spec-planner`](./skills/project-spec-planner/README.md) · *Engineering* · [`SKILL.md`](./skills/project-spec-planner/SKILL.md)
Spec-first planner that stops premature coding and turns rough ideas into build-ready v1 plans.
- Enforces a **Hard Spec-First Gate** (no source files touched before approval) with max 3–5 clarifying questions.
- Applies a built-in **Scope Razor** (Core Loop vs. Explicit Non-Goals), surfaces architectural trade-offs, audits edge cases, and outputs **3–7 vertical build slices** with Definitions of Done.
```bash
npx skills add OmarHGK/omr-kit --skill project-spec-planner
```

#### 6. [`frontend-ui-polish`](./skills/frontend-ui-polish/README.md) · *Frontend & Design* · [`SKILL.md`](./skills/frontend-ui-polish/SKILL.md)
Flagship UI craft skill with **15 curated visual presets**, smart **"Best For" matching**, **Bring-Your-Own-Reference** (screenshot/URL/brand) support, complete UI states, WCAG AA hygiene, and conditional live browser verification.

| [`precision-devtool`](./skills/frontend-ui-polish/references/presets/precision-devtool.md) | [`bento-showcase`](./skills/frontend-ui-polish/references/presets/bento-showcase.md) | [`neo-brutalist`](./skills/frontend-ui-polish/references/presets/neo-brutalist.md) |
| :---: | :---: | :---: |
| ![precision-devtool](./skills/frontend-ui-polish/resources/previews/precision-devtool.jpg) | ![bento-showcase](./skills/frontend-ui-polish/resources/previews/bento-showcase.jpg) | ![neo-brutalist](./skills/frontend-ui-polish/resources/previews/neo-brutalist.jpg) |

> **[Browse all 15 visual preset previews & "Best For" guide →](./skills/frontend-ui-polish/README.md#15-built-in-aesthetic-presets)**

```bash
npx skills add OmarHGK/omr-kit --skill frontend-ui-polish
```

#### 7. [`root-cause-debugger`](./skills/root-cause-debugger/README.md) · *Engineering* · [`SKILL.md`](./skills/root-cause-debugger/SKILL.md)
Evidence-first debugger that eliminates AI shotgun-patching and symptom masking.
- Enforces **Evidence Before Editing**, **One Hypothesis at a Time**, and a **Two-Strike Reset** protocol when leads fail.
- Applies the smallest clean fix at the true root cause and verifies with a regression check.
```bash
npx skills add OmarHGK/omr-kit --skill root-cause-debugger
```

#### 8. [`automated-test-writer`](./skills/automated-test-writer/README.md) · *Testing* · [`SKILL.md`](./skills/automated-test-writer/SKILL.md)
Behavior-first unit and integration test writer that avoids brittle over-mocking and happy-path-only suites.
- Covers **Happy Paths**, **Boundary & Edge Cases**, **Failure Paths**, and **State Invariants** while matching your repo's real test runner.
- Runs the suite to verify every test passes deterministically and refuses to weaken tests when real bugs surface.
```bash
npx skills add OmarHGK/omr-kit --skill automated-test-writer
```

#### 9. [`code-review-and-security-audit`](./skills/code-review-and-security-audit/README.md) · *Security & Review* · [`SKILL.md`](./skills/code-review-and-security-audit/SKILL.md)
Senior-engineer review and security audit for PRs, sensitive modules, and pre-launch apps.
- Audits across **OWASP Security**, **Correctness & Concurrency**, **Performance (N+1 / leaks)**, and **API/Schema Contracts**.
- Ranks findings strictly by severity (`Critical / High / Medium / Low`) with verified `file:line` evidence and concrete fixes—zero bikeshedding.
```bash
npx skills add OmarHGK/omr-kit --skill code-review-and-security-audit
```

#### 10. [`git-commit-and-pr-prep`](./skills/git-commit-and-pr-prep/README.md) · *Engineering* · [`SKILL.md`](./skills/git-commit-and-pr-prep/SKILL.md)
Pre-ship git auditor that turns messy working trees into clean, review-ready commits and accurate PR descriptions.
- Catches leaked secrets, `.env` files, and stray debug logs before anything is staged.
- Splits mixed diffs into **atomic Conventional Commits** and drafts diff-grounded PR summaries—never pushing or rewriting history unasked.
```bash
npx skills add OmarHGK/omr-kit --skill git-commit-and-pr-prep
```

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

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill <skill-name>

# Global (available across all workspaces)
npx skills add OmarHGK/omr-kit --skill <skill-name> -g
```

Once installed, trigger it naturally in Antigravity (IDE, App, or `agy` CLI) or reference it directly (e.g., *"Use `project-spec-planner` to spec out my CLI tool before we code"*).

<details>
<summary><strong>Alternative: Install the full kit as an Antigravity plugin</strong></summary>

Install all 10 skills in `omr-kit` at once using the Antigravity CLI (`agy`):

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
│       ├── README.md                # Human guide, examples, install & prompts
│       ├── SKILL.md                 # Agent instructions (frontmatter + workflow)
│       ├── references/              # On-demand heuristics, presets & playbooks
│       └── resources/               # Reusable templates & visual previews
├── LICENSE
└── README.md
```

---

## Adding a Skill

1. Create a descriptive, lowercase hyphenated folder under `skills/<skill-name>/`.
2. Add `SKILL.md` with YAML frontmatter (`name` + third-person trigger `description`) and portable, concise instructions (no hardcoded local paths).
3. Add a per-skill `README.md` with features, an example interaction, install commands, and starter prompts.
4. Register the skill in the [Skills Showcase](#skills-showcase) above and update `plugin.json`.

---

## License

Released under the [MIT License](./LICENSE).
