# Preset: `dense-workspace`

- **Best For:** Analytics dashboards, CRMs, financial/trading terminals, operations & admin panels
- **Preview:** [dense-workspace.jpg](../../resources/previews/dense-workspace.jpg)

## Visual Philosophy
- Built for power users who scan lots of live data at once: high information
  density achieved through clean structure, tabular alignment, and calm
  surfaces—never cramped chaos.

## Typography
- **Font Pairing:** `Inter` (compact UI) + `JetBrains Mono` / `IBM Plex Mono`
  (numeric cells, IDs, deltas) with `font-variant-numeric: tabular-nums`
  everywhere.
- **Scale & Tracking:** Compact `12px–13px` table/control text, `14px–16px`
  panel headers, `22px–28px` KPI values with small colored delta badges.

## Color & Surface Tokens
- **Light:** Canvas `#F3F5F8`, Panel `#FFFFFF`, Subtle Header `#F8FAFC`,
  Border `#E2E8F0`, Text `#0F172A`, Muted `#64748B`, Accent `#2563EB`,
  Positive `#16A34A`, Negative `#DC2626`.
- **Dark:** Canvas `#0D1117`, Panel `#161B22`, Border `#262C36`, Text
  `#E6EDF3`, Muted `#8B949E`.

## Layout, Radius & Elevation
- **Radius:** Tight `4px–6px` on panels, inputs, and toolbar controls.
- **Elevation:** Flat `1px`-bordered panels with crisp sticky table headers and
  collapsible left navigation (`220px–240px`).

## Component & Motion Signature
- Compact filter toolbars, right-aligned numeric table columns, subtle row
  hover highlights, inline sparklines, and status badges.
- Fast `100ms` hover/sort feedback; avoid sluggish entrance animations that
  slow down daily workflows.

## Do / Don't
- **Do:** Right-align numbers, left-align text, and keep row heights consistent
  (`36px–42px`).
- **Don't:** Waste half the viewport on huge hero banners or decorative padding
  inside a data workspace.
