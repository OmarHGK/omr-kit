# `daily-production`

> **Category:** Productivity · [← Back to Skills Catalog](../../README.md)

Plan, replan, and wrap up your day using realistic, structured time blocks across **studies**, **side projects** (e.g., building with Antigravity or Claude), and **upskilling**.

---

## What It Does

- **Dynamic Intake (Zero Hardcoding):** Only asks for what you didn't already mention—where your inputs live, where the output should be saved, your day window, and your preferred block/buffer style for that day.
- **General vs. Detailed Study Blocks:** When study tasks are included, asks whether you want broad blocks (e.g., `ODE — Study Block`) or granular units (e.g., `ODE — Lecture 1 + Sheet 1`).
- **Three Daily Modes:**
  1. **Morning / Kickoff Planning** — Builds a realistic Markdown schedule table + categorized checklist with breaks, buffers, and a concrete **Definition of Done** for every side-project block.
  2. **Mid-Day Replanning** — Rebuilds only the remaining window when tasks run long or priorities shift, without deleting breaks.
  3. **End-of-Day Wrap-Up** — Logs completed work, captures exact resume points for carryover items, and notes pacing lessons for tomorrow.
- **Honest Overflow Handling:** Never crams unrealistic blocks into your schedule—moves excess tasks into an explicit **Overflow / Backlog** section.

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/antigravity-skills --skill daily-production

# Global (all workspaces)
npx skills add OmarHGK/antigravity-skills --skill daily-production -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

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

### Option 3: Manual Copy

Copy `skills/daily-production/` into `~/.gemini/config/skills/daily-production/` (global) or `<your-project>/.agents/skills/daily-production/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Morning kickoff:**
  > *"Use `daily-production` to plan my day. Tasks: ODE (Lecture 1 + Sheet 1), build the auth screen for my side project, and 1 hour of TypeScript upskilling."*
- **Mid-day replan:**
  > *"Use `daily-production` to replan the rest of my day — it's 2:30 PM, I finished ODE Lecture 1, and I need to wrap up by 7:00 PM."*
- **End-of-day wrap-up:**
  > *"Run an end-of-day wrap-up with `daily-production` and build my carryover list for tomorrow."*

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core agent instructions and intake/validation rules |
| [`references/planning-heuristics.md`](./references/planning-heuristics.md) | Capacity, energy-matching, AI-project scoping, and overflow rules |
| [`resources/daily-plan-template.md`](./resources/daily-plan-template.md) | Reusable Markdown schedule, checklist, and EOD wrap-up template |
