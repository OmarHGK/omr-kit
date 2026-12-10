---
name: daily-production
description: >-
  Plan, replan, and wrap up a daily schedule using realistic structured time
  blocks across studies, side projects (e.g., building with Antigravity or
  Claude), and upskilling. Use this skill when the user asks to plan their day,
  schedule tasks into time blocks, adjust a schedule mid-day, or run an
  end-of-day wrap-up.
---

# Daily Production Planner

Build realistic, structured time-blocked daily plans tailored to balancing
**studies**, **side projects**, and **upskilling**. Supports three modes:
**Kickoff Planning**, **Mid-Day Replanning**, and **End-of-Day Wrap-Up**.

## Step 1: Identify Mode & Gather Missing Context

Determine which mode the user needs from their prompt (default to **Kickoff
Planning** if unclear). Before building or updating a schedule, check which of
the following details are missing and ask for **only the missing items** in one
concise turn:

1. **Input location:** Where are today's tasks, course materials, or existing
   schedule coming from? (e.g., pasted in chat, a local file/note, a folder, or
   a connected calendar/drive).
2. **Output location:** Where should the generated plan or wrap-up go? (e.g.,
   chat only, or saved/appended to a specific local Markdown file).
3. **Study block granularity** *(ask whenever study/course tasks are included)*:
   Should study blocks be **general** (e.g., `ODE — Study Block`) or
   **detailed** (e.g., `ODE — Lecture 1 + Sheet 1`)?
   - If the user chooses **detailed** and has not provided the breakdown yet,
     ask for the specific lectures, sheets, chapters, or a syllabus/file to
     read before generating the schedule.
4. **Day boundaries & block preferences:**
   - Start and end times for the day, plus any fixed commitments (classes,
     meetings, meals, errands).
   - Preferred block length, break cadence, and buffer/slack style for today
     (e.g., 90-min deep work + 15-min breaks, 50/10, Pomodoro, or custom).

If the user points to an input file or external source, read it first so you
don't ask for information that is already there.

## Step 2: Execute the Selected Mode

### Mode A: Kickoff Planning

1. Read [planning-heuristics.md](./references/planning-heuristics.md) for
   estimation, energy-matching, and overflow rules.
2. Read [daily-plan-template.md](./resources/daily-plan-template.md) and use it
   as the output structure.
3. Categorize each task into **Study**, **Side Project**, **Upskilling**, or
   **Admin/Fixed**, and assign a realistic duration.
4. Schedule blocks in priority and energy order:
   - Anchor fixed commitments first.
   - Place high-friction work (problem sheets, core coding architecture) in peak
     energy windows.
   - Give every **Side Project** block a concrete, scoped **Definition of Done**
     (especially when building with AI assistants so sessions stay focused).
   - Match the user's chosen **study granularity** (general vs. detailed).
   - Respect the user's chosen block length, breaks, and buffer slack.
5. **Handle overflow honestly:** If tasks exceed realistic capacity, do not
   compress blocks into unrealistic durations. Place lower-priority items in the
   **Overflow / Backlog** section and explain the trade-off briefly.

### Mode B: Mid-Day Replanning

1. Read the current plan (from chat history or the user's specified file).
2. Ask (if not already stated) for the current time, what is done/in-progress,
   and any new constraints or energy changes.
3. Keep completed items checked off, drop or defer low-priority tasks into
   **Overflow / Backlog**, and rebuild only the remaining window of the day
   while preserving breaks and a realistic end time.
4. Highlight what changed (e.g., moved, shortened, or deferred items).

### Mode C: End-of-Day Wrap-Up

1. Review today's plan against what actually got done (ask the user for a quick
   status update if not provided).
2. Produce a concise wrap-up section covering:
   - **Completed** (checked off)
   - **Partially Done / Carryover** (with the exact next step for tomorrow, e.g.,
     *"ODE Sheet 1 — start at Q4"*)
   - **Quick Reflection** (1–3 bullets on pacing, what took longer than
     expected, or what worked well to calibrate future plans)
3. Save or append the wrap-up to the user's chosen output location if requested.

## Step 3: Validate & Deliver

Before presenting or saving the plan, verify:

- [ ] No overlapping time blocks and all fixed commitments are preserved.
- [ ] Breaks and buffer time match the user's stated preference.
- [ ] Every study block matches the requested granularity (general vs. detailed
      with exact lecture/sheet/topic).
- [ ] Every side-project block has a clear, achievable outcome.
- [ ] Overflow items are separated rather than crammed into the schedule.

Deliver the Markdown plan in chat and, if the user specified an output file,
write or update it and confirm the exact file path. Ask if any block needs
adjustment.
