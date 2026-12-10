<div align="center">

# Antigravity Skills

**Modular, zero-bloat agent skills for Google Antigravity and the open `SKILL.md` standard.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-3-brightgreen.svg?style=flat-square)](#skills-catalog)
[![Built for Antigravity](https://img.shields.io/badge/Built%20for-Google%20Antigravity-4285F4?style=flat-square)](https://antigravity.google)
[![Agent Skills Spec](https://img.shields.io/badge/Spec-SKILL.md-black?style=flat-square)](https://agentskills.io)
[![GitHub Stars](https://img.shields.io/github/stars/OmarHGK/antigravity-skills?style=flat-square)](https://github.com/OmarHGK/antigravity-skills/stargazers)

[Skills Catalog](#skills-catalog) · [Install a Skill](#install-a-single-skill) · [Usage Prompts](#usage--starter-prompts) · [How It Works](#how-it-works) · [Structure](#repository-structure) · [Contributing](#adding-a-new-skill)

</div>

---

## Why This Repo?

Most agent setups dump massive instructions into every chat. Every skill here follows **progressive disclosure**: your agent only sees a short name and description at startup and loads the full workflow, templates, and heuristics *only when you actually need it*.

Pick and install **only the skills you want**—no need to pull the whole bundle.

---

## Skills Catalog

| Skill | Category | What It Does |
| :--- | :--- | :--- |
| [`daily-production`](./skills/daily-production/SKILL.md) | **Productivity** | Realistic time-blocked daily planning, mid-day replanning, and end-of-day wrap-ups across studies, side projects, and upskilling. |
| [`weekly-review-and-sprint`](./skills/weekly-review-and-sprint/SKILL.md) | **Productivity** | Weekly retrospective and sprint planner that rolls up daily wrap-ups, backwards-plans deadlines, and sets realistic weekly targets. |
| [`study-companion`](./skills/study-companion/SKILL.md) | **Study Companion** | Interactive study partner for quizzes, active recall, lecture summaries, cheat sheets, no-spoiler problem-sheet coaching, and mock mini-exams. |

<details>
<summary><strong>Explore skills by category &amp; example prompts</strong></summary>

### Productivity

- **[`daily-production`](./skills/daily-production/SKILL.md)** — Asks dynamically where your inputs/outputs live, lets you choose general vs. detailed study blocks (e.g., `ODE` vs. `ODE — Lecture 1 + Sheet 1`), and builds realistic schedules with breaks, buffers, and honest overflow handling.
  > *"Plan my day from 9am to 6pm — I have ODE Lecture 1 + Sheet 1, my side project auth feature, and 1 hour of upskilling."*
- **[`weekly-review-and-sprint`](./skills/weekly-review-and-sprint/SKILL.md)** — Connects daily execution to weekly goals. Audits slippage, backwards-plans exams and deadlines 24–48h early, and outputs a focused 3-outcome sprint.
  > *"Review my daily wrap-ups from this week and plan next week's sprint around my Thursday midterm."*

### Study Companion

- **[`study-companion`](./skills/study-companion/SKILL.md)** — Acts like a real study partner. Adapts on the fly between 1-by-1 quizzes, tiered no-spoiler hints for problem sheets, Feynman-style intuition breakdowns, "when to use what" cheat sheets, and mock mini-exams.
  > *"Be my study partner for ODE Lecture 2 — quiz me first, then help me through Sheet 2 without spoiling the answers."*

</details>

---

## Install a Single Skill

Install only the skill(s) you need without cluttering your agent's context.

### Option 1: Install via `npx skills` *(Fastest — Pick Any Skill)*

```bash
# Install a single skill (swap in any skill name from the catalog)
npx skills add OmarHGK/antigravity-skills --skill daily-production

# Install globally across all projects
npx skills add OmarHGK/antigravity-skills --skill study-companion -g

# Install multiple specific skills
npx skills add OmarHGK/antigravity-skills --skill daily-production --skill weekly-review-and-sprint
```

### Option 2: Selective Loading via Antigravity `skills.json`

Clone the repo once, then enable only the skills you want in `~/.gemini/config/skills.json` using `include_only`:

```bash
git clone https://github.com/OmarHGK/antigravity-skills.git
```

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/antigravity-skills/skills",
      "include_only": ["daily-production", "study-companion"]
    }
  ]
}
```

### Option 3: Manual Single-Skill Copy

Copy just the folder you want from `skills/<skill-name>/` into:
- **Global (all projects):** `~/.gemini/config/skills/<skill-name>/`
- **Project-local:** `<your-project>/.agents/skills/<skill-name>/`

<details>
<summary><strong>Optional: Install the entire collection as an Antigravity plugin</strong></summary>

If you prefer installing every skill in this repository at once via the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/OmarHGK/antigravity-skills.git
```

Verify installation:

```bash
agy plugin list
```

Opening this repository directly as a workspace in Antigravity also auto-discovers all skills via [`.agents/skills.json`](./.agents/skills.json).

</details>

---

## Usage & Starter Prompts

Once a skill is installed, Antigravity (IDE, App, or `agy` CLI) activates it automatically when your prompt matches the skill's description—or you can name the skill explicitly (e.g., *"Use `daily-production` to..."*).

### `daily-production`
- **Morning kickoff:**
  > *"Use `daily-production` to plan my day. Tasks: ODE (Lecture 1 + Sheet 1), build the auth screen for my side project, and 1 hour of TypeScript upskilling."*
- **Mid-day replan:**
  > *"Use `daily-production` to replan the rest of my day — it's 2:30 PM, I finished ODE Lecture 1, and I need to wrap up by 7:00 PM."*
- **End-of-day wrap-up:**
  > *"Run an end-of-day wrap-up with `daily-production` and build my carryover list for tomorrow."*

### `weekly-review-and-sprint`
- **Full weekly review + next week's sprint:**
  > *"Use `weekly-review-and-sprint` to review my daily wrap-ups from this week and plan next week's sprint. I have an ODE quiz on Wednesday and want to ship v1 of my side project."*
- **Sprint planning only:**
  > *"Plan my upcoming weekly sprint with `weekly-review-and-sprint` — here are my course deadlines and project backlog."*

### `study-companion`
- **Interactive quiz:**
  > *"Use `study-companion` as my study partner for ODE Lecture 2. Quiz me one question at a time and track my weak spots."*
- **No-spoiler problem-sheet coaching:**
  > *"Help me work through `sheet-1.pdf` using `study-companion` — give me hints step by step without spoiling the full solution."*
- **Summary & cheat sheet:**
  > *"Use `study-companion` to summarize my lecture notes and save a 'when to use what' formula cheat sheet to `ode-lec2-cheatsheet.md`."*

---

## How It Works

1. **Discovery:** Antigravity reads only the lightweight YAML frontmatter (`name` and `description`) from each installed `SKILL.md`.
2. **Activation:** When your prompt matches a skill's description, the agent loads its `SKILL.md` instructions.
3. **On-Demand Context:** Supporting templates (`resources/`) and deeper playbooks (`references/`) are read only when the workflow calls for them.

---

## Repository Structure

```text
antigravity-skills/
├── .agents/
│   └── skills.json                  # Workspace auto-discovery
├── plugin.json                      # Optional full-bundle plugin manifest
├── skills/
│   ├── daily-production/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   └── resources/
│   ├── weekly-review-and-sprint/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   └── resources/
│   └── study-companion/
│       ├── SKILL.md
│       ├── references/
│       └── resources/
├── LICENSE
└── README.md
```

---

## Adding a New Skill

1. Create a lowercase, hyphenated folder under `skills/<skill-name>/`.
2. Add a `SKILL.md` with YAML frontmatter:
   ```markdown
   ---
   name: your-skill-name
   description: >-
     Clear, third-person description of what the skill does and when
     the agent should activate it.
   ---
   ```
3. Keep `SKILL.md` focused and portable (no hardcoded personal paths). Put templates in `resources/`, deeper heuristics in `references/`, and helper commands in `scripts/`.
4. Add your skill to the [Skills Catalog](#skills-catalog) above.

---

## License

Released under the [MIT License](./LICENSE).
