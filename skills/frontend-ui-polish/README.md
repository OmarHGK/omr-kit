# `frontend-ui-polish`

> **Category:** Frontend & Design · [← Back to Skills Catalog](../../README.md)

Design, build, audit, and polish web and application user interfaces with **15 curated aesthetic presets**, smart **"Best For" recommendations**, **Bring-Your-Own-Reference (BYOR)** support, complete UI states, and accessibility hygiene—all with zero token bloat.

---

## What It Does

- **Adapts to What You Give It:** Handles **Build New UI**, **Polish / Upgrade Existing UI** (preserving all working logic), or **Visual & UX Audit Only**.
- **Smart "Best For" Preset Matching:** Reads only the lightweight [`catalog.md`](./references/catalog.md) at intake, recommends the **top 2–3 presets** that fit your product type, and lets you pick any of the 15 presets, describe your own vibe, or upload a custom reference.
- **Zero-Bloat Modular Presets:** Loads **only the single chosen preset file** (`references/presets/<name>.md`) instead of dumping all 15 design systems into context.
- **Bring Your Own Reference (BYOR):** Drop a screenshot, Figma export, URL, or brand name in chat—the agent distills a 6-line Design Token Brief before writing code.
- **Universal Craft + Complete States:** Enforces typography hierarchy, 4/8px spacing rhythm, 60-30-10 color restraint, AI-slop bans, loading/empty/error/focus states, responsive checks, and WCAG AA accessibility.
- **Conditional Live Browser Verification:** Visually inspects desktop and mobile viewports when a dev server + browser tool are available, and skips gracefully without stalling when they are not.

---

## 15 Built-In Aesthetic Presets

Click any preset name to inspect its full token & typography spec.

| [`precision-devtool`](./references/presets/precision-devtool.md) | [`minimal-infra`](./references/presets/minimal-infra.md) | [`editorial-minimal`](./references/presets/editorial-minimal.md) |
| :---: | :---: | :---: |
| ![precision-devtool](./resources/previews/precision-devtool.jpg) | ![minimal-infra](./resources/previews/minimal-infra.jpg) | ![editorial-minimal](./resources/previews/editorial-minimal.jpg) |
| **Best for:** Dev tools, issue trackers, AI workspaces, SaaS power apps | **Best for:** Cloud/infra platforms, API products, technical docs | **Best for:** Blogs, newsletters, portfolios, reading apps |

| [`tactile-apple`](./references/presets/tactile-apple.md) | [`swiss-grid`](./references/presets/swiss-grid.md) | [`dense-workspace`](./references/presets/dense-workspace.md) |
| :---: | :---: | :---: |
| ![tactile-apple](./resources/previews/tactile-apple.jpg) | ![swiss-grid](./resources/previews/swiss-grid.jpg) | ![dense-workspace](./resources/previews/dense-workspace.jpg) |
| **Best for:** Consumer productivity apps, companion apps, product launches | **Best for:** Design studios, creative portfolios, event sites | **Best for:** Analytics dashboards, CRMs, trading terminals, admin panels |

| [`warm-consumer`](./references/presets/warm-consumer.md) | [`neo-brutalist`](./references/presets/neo-brutalist.md) | [`soft-pastel-saas`](./references/presets/soft-pastel-saas.md) |
| :---: | :---: | :---: |
| ![warm-consumer](./resources/previews/warm-consumer.jpg) | ![neo-brutalist](./resources/previews/neo-brutalist.jpg) | ![soft-pastel-saas](./resources/previews/soft-pastel-saas.jpg) |
| **Best for:** Habit trackers, learning apps, wellness & lifestyle | **Best for:** Indie launches, creator tools, hackathons, bold marketing | **Best for:** Team collaboration, scheduling, HR & friendly B2B SaaS |

| [`luxury-noir`](./references/presets/luxury-noir.md) | [`retro-terminal`](./references/presets/retro-terminal.md) | [`bento-showcase`](./references/presets/bento-showcase.md) |
| :---: | :---: | :---: |
| ![luxury-noir](./resources/previews/luxury-noir.jpg) | ![retro-terminal](./resources/previews/retro-terminal.jpg) | ![bento-showcase](./resources/previews/bento-showcase.jpg) |
| **Best for:** Luxury e-commerce, boutique hospitality, flagship brands | **Best for:** CLI dashboards, dev portfolios, security & systems tools | **Best for:** SaaS homepages, feature showcases, maker portfolios |

| [`clean-fintech`](./references/presets/clean-fintech.md) | [`nordic-calm`](./references/presets/nordic-calm.md) | [`kinetic-studio`](./references/presets/kinetic-studio.md) |
| :---: | :---: | :---: |
| ![clean-fintech](./resources/previews/clean-fintech.jpg) | ![nordic-calm](./resources/previews/nordic-calm.jpg) | ![kinetic-studio](./resources/previews/kinetic-studio.jpg) |
| **Best for:** Banking/fintech, billing & invoicing, checkout & enterprise | **Best for:** Focus & study apps, note-taking, healthcare & calm SaaS | **Best for:** Creative agencies, startup launches, interactive storytelling |

---

## Install This Skill

### Option 1: Via `npx skills` *(Fastest)*

```bash
# Project-local
npx skills add OmarHGK/omr-kit --skill frontend-ui-polish

# Global (all workspaces)
npx skills add OmarHGK/omr-kit --skill frontend-ui-polish -g
```

### Option 2: Selective Load via Antigravity `skills.json`

Add to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/omr-kit/skills",
      "include_only": ["frontend-ui-polish"]
    }
  ]
}
```

### Option 3: Manual Copy

Copy `skills/frontend-ui-polish/` into `~/.gemini/config/skills/frontend-ui-polish/` (global) or `<your-project>/.agents/skills/frontend-ui-polish/` (project-local).

---

## How to Use (Prompts for Antigravity / `agy`)

- **Let it recommend the best preset for your app:**
  > *"Use `frontend-ui-polish` to design a study planner dashboard — recommend the best presets for it before writing code."*
- **Pick a preset directly:**
  > *"Use `frontend-ui-polish` with the `precision-devtool` preset to upgrade `src/pages/Dashboard.tsx` and add proper loading, empty, and error states."*
- **Bring your own reference (screenshot / URL):**
  > *"Use `frontend-ui-polish` to match this uploaded screenshot's palette, spacing, and typography on our landing page."*
- **Audit only:**
  > *"Run `frontend-ui-polish` in audit-only mode on our checkout page — flag hierarchy, responsive, and contrast issues."*

---

## Example Interaction

**User**
> Use `frontend-ui-polish` to redesign my university study-focus tracker dashboard (`src/pages/Focus.tsx`). Recommend the best aesthetic directions before editing.

**Agent**
> Based on your product (a daily focus & study tracker), here are the **top 3 presets** from `catalog.md`:
>
> 1. **`nordic-calm`** — Serene cool mist neutrals + muted sage accents; ideal for sustained distraction-free studying.
> 2. **`warm-consumer`** — Warm cream canvas, tactile rounded cards, and encouraging streak rings.
> 3. **`tactile-apple`** — Calm depth, frosted sticky navigation, and crisp airy hierarchy.
>
> Reply with one of these (or any of the 15 presets), describe your own vibe, or upload a reference screenshot. Once picked, I'll load only that preset, upgrade `Focus.tsx` with loading/empty/error states and WCAG AA contrast, and visually verify desktop + mobile if your dev server is running.

---

## Files Included

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core workflow, "Best For" direction gate, BYOR flow, and conditional browser verification |
| [`references/catalog.md`](./references/catalog.md) | Lightweight 15-preset index with **Best For** matching and BYOR rules |
| [`references/anti-slop-and-craft.md`](./references/anti-slop-and-craft.md) | Universal typography, spacing rhythm, 60-30-10 color restraint, and AI-slop bans |
| [`references/states-and-a11y.md`](./references/states-and-a11y.md) | Required UI states (loading/empty/error/focus), responsive checks, and WCAG AA checklist |
| [`references/presets/`](./references/presets/) | 15 modular, zero-bloat aesthetic preset specifications (loaded strictly on demand) |
| [`resources/previews/`](./resources/previews/) | 15 visual 16:9 preview images matching every built-in preset |
