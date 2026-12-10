---
name: frontend-ui-polish
description: >-
  Design, build, audit, and polish web and application user interfaces with
  intentional typography, spacing rhythm, cohesive aesthetic presets, complete
  UI states, and accessibility hygiene. Use this skill when the user wants to
  build a new UI, upgrade a generic or messy interface, audit visual/UX quality,
  pick a design direction from curated presets, or match a custom visual
  reference (screenshot, URL, or brand).
---

# Frontend UI Polish

Elevate web and app interfaces from generic AI defaults to intentional,
cohesive, production-grade UI. Adapts dynamically to whatever the user gives
you: **Build New UI**, **Polish / Upgrade Existing UI**, or **Visual & UX Audit
Only**.

## Step 1: Ground Context & Detect Mode

Inspect the user's prompt and workspace first:
- **Existing codebase?** Read the styling setup (`tailwind.config.*`, CSS
  variables, theme files, component library, target page/component) so you
  preserve working logic and respect existing tokens unless asked to redesign.
- **Mode detection:**
  - **Build New UI** — User is creating a new page, screen, or component.
  - **Polish / Upgrade Existing UI** — User wants to improve an existing UI
    without breaking behavior.
  - **Audit Only** — User asks for a critique/review without code edits.

## Step 2: Direction Gate — Preset Menu, "Best For" Match, or Custom Reference

Before writing UI code, establish a clear visual direction (skip asking only if
the user already specified an exact preset, uploaded a reference, or explicitly
asked to keep the repo's existing design system unchanged).

1. Read [catalog.md](./references/catalog.md) (lightweight index of all 15
   built-in presets + their **Best For** use cases).
2. Match the user's product/page type against the **Best For** column and
   surface the **top 2–3 recommended presets** (with a 1-line reason why each
   fits), while offering the full menu of options:
   - **Pick a built-in preset** (from the recommended top picks or any of the
     15 presets in `catalog.md`)
   - **Give custom style instructions** in plain English
   - **Provide your own reference** (upload a screenshot/mockup image, paste a
     URL, name a brand, or point to local CSS/tokens)
3. **Load ONLY the chosen direction (Zero Bloat):**
   - If the user picks a built-in preset → read **only**
     `./references/presets/<preset-name>.md` (and inspect its preview image in
     `./resources/previews/<preset-name>.jpg` if helpful). Do **not** load
     unrelated preset files.
   - If the user provides their own screenshot, URL, or custom instructions
     (**Bring Your Own Reference**) → inspect the image/URL/instructions and
     distill a concise 6-line **Design Token Brief** (Surfaces, Accent,
     Typography, Borders/Radius, Density, Motion) before coding.
   - If the user wants to match an existing repo's design system → extract its
     real tokens and upgrade hierarchy, spacing, states, and polish within that
     system.

## Step 3: Apply Universal Craft, States & Accessibility

Read these two focused craft guides on demand before implementing or auditing:
- [anti-slop-and-craft.md](./references/anti-slop-and-craft.md) — Typography
  hierarchy, 4/8px spacing rhythm, 60-30-10 color restraint, and explicit bans
  on generic AI clichés.
- [states-and-a11y.md](./references/states-and-a11y.md) — Complete UI states
  (default, loading/skeleton, empty, error, hover/focus/disabled), responsive
  breakpoints, WCAG AA contrast, keyboard navigation, and
  `prefers-reduced-motion`.

When editing an existing UI:
- Preserve all business logic, data fetching, routing, and event handlers.
- Fix structural hierarchy and spacing *first*, then typography/color cohesion,
  then interactive states and micro-polish.

## Step 4: Conditional Live Browser Verification

- **If a dev server / live preview and browser inspection tool are available:**
  Open the rendered page and visually inspect it at **desktop** (~1440px) and
  **mobile** (~390px) viewports. Check for horizontal overflow, clipped text,
  broken contrast, misaligned grids, and interactive states—fix any visual
  defects before finishing.
- **If live browser verification is NOT available:** Do **not** stall, fake a
  check, or spin up heavy tooling unasked. Verify via static CSS/markup review
  and list 2–3 concrete things for the user to visually spot-check.

## Step 5: Validate & Deliver

Before finishing, verify:

- [ ] A deliberate visual direction (chosen preset, BYOR brief, or repo tokens)
      was applied consistently—no generic AI slop.
- [ ] Typography hierarchy, spacing rhythm, and color restraint are coherent.
- [ ] All relevant UI states (loading, empty, error, focus, disabled) and
      responsive breakpoints are handled cleanly.
- [ ] Semantic HTML, WCAG AA contrast, and visible keyboard focus states are
      intact.
- [ ] Live browser verification was performed if available, or cleanly noted if
      unavailable.

Summarize the chosen direction, key visual/UX upgrades made (or prioritized
audit findings in Audit Only mode), and any spot-check items.
