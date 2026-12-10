---
name: weekly-review-and-sprint
description: >-
  Run a weekly review and plan the upcoming week's sprint across studies, side
  projects, and upskilling. Use this skill when the user wants to review their
  past week, roll up daily wrap-ups, audit upcoming course deadlines or project
  milestones, or set priorities and realistic targets for the coming week.
---

# Weekly Review & Sprint Planner

Connect day-to-day execution (such as `daily-production` plans) to higher-level
weekly goals across **studies**, **side projects**, and **upskilling**. Supports
a full **Review + Sprint Plan**, or either half on its own (**Review Only** /
**Sprint Plan Only**).

## Step 1: Gather Missing Context

Check what the user already provided and ask for **only the missing items** in
one concise turn:

1. **Input location:** Where are this past week's daily plans/wrap-ups, course
   deadlines, or project backlogs? (e.g., pasted in chat, a local folder of
   daily notes, a markdown tracker, or a connected calendar/drive).
2. **Output location:** Where should the weekly review and sprint plan go?
   (e.g., chat only, or saved to a specific local Markdown file like
   `YYYY-Www.md`).
3. **Scope:** Full **Review + Next Week Sprint**, **Review Only**, or **Next
   Week Sprint Only**?
4. **Next week's realities:** Any exams, assignment due dates, fixed heavy
   days, travel/events, or energy constraints to plan around?

If the user points to a folder or files (e.g., recent daily plans), read them
first before asking follow-up questions.

## Step 2: Run the Review & Build the Sprint

1. Read [review-heuristics.md](./references/review-heuristics.md) for capacity
   calibration, bottleneck analysis, and deadline prioritization.
2. Read [weekly-sprint-template.md](./resources/weekly-sprint-template.md) for
   the output structure.
3. **Retrospective (when reviewing the past week):**
   - Summarize **Key Wins** across studies, side projects, and upskilling.
   - Identify **Slippage & Bottlenecks** (what repeatedly carried over and why:
     underestimated problem sheets, scoped side-project blocks too large,
     overbooked days, etc.).
   - Extract **1–3 Calibration Adjustments** to carry into next week's daily
     planning.
4. **Next Week's Sprint Plan:**
   - **Hard Deadlines First:** List exams, problem sheets, and fixed dates in
     chronological order and work backward so nothing hits a last-minute crunch.
   - **Top 3 Weekly Outcomes:** Define at most 3 non-negotiable outcomes for the
     week (typically balanced across Studies + Side Project + optional
     Upskilling).
   - **Track Targets:** Break each track into concrete, measurable weekly
     targets (e.g., *"ODE: Lectures 3–4 + Sheet 2"*, *"Side Project: ship auth
     flow"*, *"Upskilling: finish 2 chapters"*).
   - **Day-by-Day Focus Map (lightweight):** Assign a primary theme or heavy
     load indicator to each day (without micromanaging hour-by-hour—leave
     hour-by-hour blocking to `daily-production`).
   - **Explicitly Parked / Not This Week:** List tempting tasks intentionally
     deferred so the sprint stays realistic.

## Step 3: Validate & Deliver

Before presenting or saving the output, verify:

- [ ] Every upcoming deadline has prep work scheduled *before* its due date.
- [ ] Weekly targets fit the user's realistic capacity (not a wish list).
- [ ] Every target is concrete enough to drop straight into a daily plan.
- [ ] Calibration lessons from last week are reflected in next week's load.

Deliver the Markdown review/sprint in chat and, if the user specified an output
file, write or update it and confirm the saved path. Ask if any priority or
target needs adjustment.
