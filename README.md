<div align="center">

# Antigravity Skills

**Modular, zero-bloat agent skills for Google Antigravity and the open `SKILL.md` standard.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-3-brightgreen.svg?style=flat-square)](#skills-catalog)
[![Built for Antigravity](https://img.shields.io/badge/Built%20for-Google%20Antigravity-4285F4?style=flat-square)](https://antigravity.google)
[![Agent Skills Spec](https://img.shields.io/badge/Spec-SKILL.md-black?style=flat-square)](https://agentskills.io)
[![GitHub Stars](https://img.shields.io/github/stars/OmarHGK/antigravity-skills?style=flat-square)](https://github.com/OmarHGK/antigravity-skills/stargazers)

[Skills Catalog](#skills-catalog) · [Quick Install](#quick-install) · [How It Works](#how-it-works) · [Structure](#repository-structure) · [Contributing](#adding-a-new-skill)

</div>

---

## Why This Repo?

Every skill here follows **progressive disclosure**: your agent only sees a short name and description at startup and loads full instructions, templates, and heuristics *only when triggered*.

Each skill lives in its own folder with a dedicated **`README.md`** (features, install command, and starter prompts) so you can browse and install **only what you need**.

---

## Skills Catalog

Click any skill name to view its full guide, install commands, and starter prompts.

| Skill | Category | Summary | Spec |
| :--- | :--- | :--- | :--- |
| **[`daily-production`](./skills/daily-production/README.md)** | Productivity | Realistic time-blocked daily planning, mid-day replanning, and end-of-day wrap-ups across studies, side projects, and upskilling. | [`SKILL.md`](./skills/daily-production/SKILL.md) |
| **[`weekly-review-and-sprint`](./skills/weekly-review-and-sprint/README.md)** | Productivity | Weekly retrospective and sprint planner that rolls up daily wrap-ups, backwards-plans deadlines, and sets realistic weekly targets. | [`SKILL.md`](./skills/weekly-review-and-sprint/SKILL.md) |
| **[`study-companion`](./skills/study-companion/README.md)** | Study Companion | Interactive study partner for quizzes, active recall, lecture summaries, cheat sheets, no-spoiler problem-sheet coaching, and mock mini-exams. | [`SKILL.md`](./skills/study-companion/SKILL.md) |

---

## Quick Install

Install any individual skill without pulling the entire collection:

```bash
# Install a single skill (replace <skill-name> with any skill from the catalog)
npx skills add OmarHGK/antigravity-skills --skill <skill-name>

# Install globally across all workspaces
npx skills add OmarHGK/antigravity-skills --skill <skill-name> -g
```

Once installed, invoke it naturally in Antigravity (IDE, App, or `agy` CLI) or name it directly (e.g., *"Use `daily-production` to plan my day"*). See each skill's `README.md` for tailored prompts and alternative install methods (`skills.json` / manual copy).

<details>
<summary><strong>Optional: Install the entire collection as an Antigravity plugin</strong></summary>

If you want every skill in this repository at once via the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/OmarHGK/antigravity-skills.git
```

Verify installation with `agy plugin list`. Opening this repository directly as a workspace in Antigravity also auto-discovers all skills via [`.agents/skills.json`](./.agents/skills.json).

</details>

---

## How It Works

1. **Discovery:** Antigravity reads only the lightweight YAML frontmatter (`name` and `description`) from each installed `SKILL.md` (human `README.md` files are ignored by the agent).
2. **Activation:** When your prompt matches a skill's description, the agent loads its `SKILL.md` instructions.
3. **On-Demand Context:** Templates (`resources/`) and deeper playbooks (`references/`) are read only when the workflow calls for them.

---

## Repository Structure

```text
antigravity-skills/
├── .agents/
│   └── skills.json                  # Workspace auto-discovery
├── plugin.json                      # Optional full-bundle plugin manifest
├── skills/
│   └── <skill-name>/
│       ├── README.md                # Human docs, single-skill install & prompts
│       ├── SKILL.md                 # Agent instructions (YAML frontmatter + steps)
│       ├── references/              # Optional: deeper playbooks & heuristics
│       ├── resources/               # Optional: reusable templates & assets
│       └── scripts/                 # Optional: helper scripts
├── LICENSE
└── README.md
```

---

## Adding a New Skill

1. Create a lowercase, hyphenated folder under `skills/<skill-name>/`.
2. Add `SKILL.md` with YAML frontmatter (`name` + third-person trigger `description`) and portable, concise instructions.
3. Add a dedicated `README.md` inside `skills/<skill-name>/` with features, single-skill install instructions, and starter prompts.
4. Add a row to the [Skills Catalog](#skills-catalog) above.

---

## License

Released under the [MIT License](./LICENSE).
