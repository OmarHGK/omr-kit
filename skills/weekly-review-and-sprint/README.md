# `weekly-review-and-sprint`

> **Category:** Productivity · [← Back to Skills Catalog](../../README.md)

Run a weekly retrospective and plan the upcoming week's sprint across **studies**, **side projects**, and **upskilling**—designed to feed cleanly into [`daily-production`](../daily-production/README.md).

---

## What It Does

- **Flexible Scope:** Run a full **Review + Next Week Sprint**, **Review Only**, or **Sprint Plan Only**.
- **Dynamic Input & Output:** Reads from wherever your daily wrap-ups, notes, or deadlines live (chat, local folder, markdown tracker) and saves the output wherever you prefer.
- **Honest Calibration:** Analyzes what slipped during the past week (estimation error vs. scope creep vs. external interruptions) and adjusts next week's load accordingly.
- **Backwards-Planned Deadlines:** Maps exams, problem sheets, and milestones first with a 24–48h soft-deadline buffer so nothing hits a last-minute crunch.
- **Focused Execution:** Caps weekly outcomes at **3**, builds a lightweight day-by-day focus map (leaving hour-by-hour blocking to `daily-production`), and parks tempting extras in an **Explicitly Parked** list.

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill weekly-review-and-sprint

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill weekly-review-and-sprint -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["weekly-review-and-sprint"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/weekly-review-and-sprint/` into `~/.gemini/config/skills/weekly-review-and-sprint/` (global) or `<your-project>/.agents/skills/weekly-review-and-sprint/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Full weekly review + next week's sprint:**
  > *"Use `weekly-review-and-sprint` to review my daily wrap-ups from this week and plan next week's sprint. I have an ODE quiz on Wednesday and want to ship v1 of my side project."*
- **Review only:**
  > *"Run a weekly review with `weekly-review-and-sprint` using my notes in `./daily-logs/` and tell me where my time estimates were off."*
- **Sprint planning only:**
  > *"Plan my upcoming weekly sprint with `weekly-review-and-sprint` — here are my course deadlines and project backlog."*

---

## Example Interaction

**User**
> Use `weekly-review-and-sprint` to plan next week. Hard deadlines: ODE Quiz on Thursday and OS Lab 3 due Friday 11:59 PM. I also want to ship v1 of my CLI tool and refactor my old portfolio.

**Agent**
> ### Weekly Sprint Plan (Capped at 3 Outcomes)
>
> **Top 3 Outcomes**
> 1. **ODE Quiz Readiness** *(Soft deadline: Wed evening — 24h buffer)* — Complete Sheets 1–3 + 1 timed mini-exam.
> 2. **OS Lab 3 Submitted** *(Soft deadline: Thu evening — 24h buffer)* — Pass all starter & edge-case tests.
> 3. **CLI Tool v1 Shipped** — Core command + README + tagged release.
>
> **Day-by-Day Focus Map**
> - **Mon:** ODE Sheet 1–2 + OS Lab 3 design & setup
> - **Tue:** OS Lab 3 core implementation + ODE Sheet 3
> - **Wed:** ODE timed mini-exam (soft deadline) + OS Lab 3 edge cases
> - **Thu:** **ODE Quiz** + OS Lab 3 final pass & submit (24h early)
> - **Fri–Sat:** CLI Tool v1 vertical slices + release
> - **Sun:** Light buffer & weekly wrap-up
>
> **Explicitly Parked (Not This Week):** *Old portfolio refactor* — deferred to protect exam and lab deadlines.

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core agent instructions and review/sprint workflow |
| [`references/review-heuristics.md`](./references/review-heuristics.md) | Capacity calibration, exam-week balancing, and backwards-planning rules |
| [`resources/weekly-sprint-template.md`](./resources/weekly-sprint-template.md) | Reusable weekly retrospective + sprint plan Markdown template |
