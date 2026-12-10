# Antigravity Skills

A curated, modular collection of reusable skills for **Google Antigravity** designed to streamline daily workflows, planning, study routines, and development processes.

Each skill is self-contained under [`skills/`](./skills/) and follows Antigravity's progressive-disclosure convention (`SKILL.md` + optional `references/`, `resources/`, `scripts/`, and `examples/`).

---

## Skills Catalog

| Skill | Category | Description |
| :--- | :--- | :--- |
| [`daily-production`](./skills/daily-production/SKILL.md) | Productivity | Realistic time-blocked daily planning, mid-day replanning, and end-of-day wrap-ups across studies, side projects, and upskilling. |
| [`weekly-review-and-sprint`](./skills/weekly-review-and-sprint/SKILL.md) | Productivity | Weekly retrospective and sprint planner that rolls up daily wrap-ups, backwards-plans deadlines, and sets realistic weekly targets. |
| [`study-companion`](./skills/study-companion/SKILL.md) | Study Companion | Interactive study partner for quizzes, active recall, lecture summaries, cheat sheets, no-spoiler problem-sheet coaching, and mock mini-exams. |

---

## Repository Structure

```text
antigravity-skills/
├── .agents/
│   └── skills.json                 # Auto-discovers all skills when opened as a workspace
├── plugin.json                     # Enables installing this repo as an Antigravity plugin
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md                # Required: YAML frontmatter + step-by-step instructions
│       ├── references/             # Optional: Heuristics, manuals, deeper docs
│       ├── resources/              # Optional: Templates and static assets
│       ├── scripts/                # Optional: Helper scripts
│       └── examples/               # Optional: Sample inputs/outputs
├── LICENSE
└── README.md
```

---

## Installation & Usage

### Option 1: Install Directly via Antigravity CLI (`agy`) *(Recommended)*

Because this repository ships with a valid [`plugin.json`](./plugin.json) manifest at the root, you can install the entire skill collection in one command:

```bash
agy plugin install https://github.com/OmarHGK/antigravity-skills.git
```

Verify it's active:

```bash
agy plugin list
```

### Option 2: Load Globally via `skills.json` (Track with `git pull`)

Clone the repository anywhere on your machine:

```bash
git clone https://github.com/OmarHGK/antigravity-skills.git
```

Then register its `skills/` folder in your global `~/.gemini/config/skills.json` so every skill is available across all workspaces and updates automatically when you `git pull`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/antigravity-skills/skills"
    }
  ]
}
```

You can also filter specific skills using `include_only` or `exclude`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/antigravity-skills/skills",
      "include_only": ["daily-production"]
    }
  ]
}
```

### Option 3: Copy a Single Skill

Copy any folder from `skills/<skill-name>/` into either:
- **Global:** `~/.gemini/config/skills/<skill-name>/`
- **Project-local:** `<your-project>/.agents/skills/<skill-name>/`

### Option 4: Open Directly as a Workspace

Opening this repository in Antigravity automatically discovers all skills via [`.agents/skills.json`](./.agents/skills.json).

---

## Adding a New Skill

1. Create a lowercase, hyphenated folder under `skills/<skill-name>/`.
2. Add a `SKILL.md` file with required YAML frontmatter:
   ```markdown
   ---
   name: your-skill-name
   description: >-
     Clear, third-person description of what the skill does and when
     Antigravity should activate it.
   ---
   ```
3. Keep `SKILL.md` concise—put bulky templates in `resources/`, detailed rules in `references/`, and repeatable commands in `scripts/`.
4. Add a row for your skill in the [Skills Catalog](#skills-catalog) above.

---

## License

[MIT](./LICENSE)
