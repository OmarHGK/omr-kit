# `study-companion`

> **Category:** Study Companion · [← Back to Skills Catalog](../../README.md)

An interactive, adaptive **study partner** for university courses, lectures, problem sheets, and exam prep—switching fluidly between quizzing, coaching, summarizing, and drilling weak spots.

---

## What It Does

- **Quiz & Active Recall:** Asks one question at a time (or short batches), waits for your answer, grades clearly, explains *why* mistakes happened, and adapts difficulty.
- **No-Spoiler Problem-Sheet Coaching:** Guides you through homework and sheets using a tiered hint ladder (direction → setup → walkthrough) and never dumps the full solution unless you explicitly ask.
- **Summaries & Concept Breakdowns:** Explains topics in layers—big picture, intuition first, formal rules, common exam traps, and optional Feynman checks.
- **Cheat Sheets & Formula Maps:** Builds compact, scannable *"when to use what"* reference tables matched to your course's exact notation.
- **Mock Mini-Exams & Session Recaps:** Runs unassisted mini-exams with scored feedback and wraps up every session with **Solid / Weak Spots / Exact Resume Point** (ready to drop into [`daily-production`](../daily-production/README.md)).

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/antigravity-skills --skill study-companion

# Global (all workspaces)
npx skills add OmarHGK/antigravity-skills --skill study-companion -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/antigravity-skills/skills",
      "include_only": ["study-companion"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/study-companion/` into `~/.gemini/config/skills/study-companion/` (global) or `<your-project>/.agents/skills/study-companion/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Interactive quiz:**
  > *"Use `study-companion` as my study partner for ODE Lecture 2. Quiz me one question at a time and track my weak spots."*
- **No-spoiler problem-sheet coaching:**
  > *"Help me work through `sheet-1.pdf` using `study-companion` — give me hints step by step without spoiling the full solution."*
- **Summary & cheat sheet:**
  > *"Use `study-companion` to summarize my lecture notes and save a 'when to use what' formula cheat sheet to `ode-lec2-cheatsheet.md`."*
- **Mock mini-exam:**
  > *"Give me a 4-question timed-style mini-exam on first-order ODEs using `study-companion`, wait for all my answers, then grade and list my weak spots."*

---

## Files Included

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core study-partner behavior, intake, and session wrap-up rules |
| [`references/study-modes.md`](./references/study-modes.md) | Detailed playbooks for quizzing, no-spoiler coaching, summaries, cheat sheets, and mock exams |
| [`resources/study-pack-template.md`](./resources/study-pack-template.md) | Reusable Markdown template for saved summaries, cheat sheets, and weak-spot logs |
