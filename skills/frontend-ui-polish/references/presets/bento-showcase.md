# Preset: `bento-showcase`

- **Best For:** SaaS homepages, feature showcases, maker portfolios, product changelogs
- **Preview:** [bento-showcase.jpg](../../resources/previews/bento-showcase.jpg)

## Visual Philosophy
- Modular asymmetrical bento-grid storytelling: each rounded tile highlights
  one crisp visual, metric, or micro-demo, creating effortless scannability on
  a calm neutral canvas.

## Typography
- **Font Pairing:** `Inter` / `Geist` / `Plus Jakarta Sans` (crisp semibold
  tile headlines + oversized tabular hero metrics).
- **Scale & Tracking:** Tight `20px–24px` tile titles, `14px` concise 1–2 line
  tile subtitles, huge `40px–56px` focal stats where relevant.

## Color & Surface Tokens
- **Light:** Canvas `#F4F5F7`, Tile Surface `#FFFFFF`, Subtle Accent Tile
  `#F0F4FF` or `#111827` (1–2 dark contrast tiles max), Border `#E5E7EB`, Text
  `#111827`, Muted `#6B7280`, Single Accent `#2563EB` or `#0F172A`.
- **Dark:** Canvas `#09090B`, Tile `#131316`, Border `rgba(255,255,255,0.08)`,
  Text `#FAFAFA`.

## Layout, Radius & Elevation
- **Radius:** Generous uniform `20px–24px` outer tile radius (`12px` inner
  elements so concentric radii feel mathematically harmonious).
- **Elevation:** Clean `1px` borders with very subtle hover lift/border
  brightening; consistent `16px–20px` grid gap across all tiles.

## Component & Motion Signature
- Asymmetric CSS Grid spans (`col-span-2`, `row-span-2`) collapsing cleanly to
  1 column on mobile; mini interactive UI previews inside tiles.
- Smooth `200ms ease-out` tile border/scale hover feedback.

## Do / Don't
- **Do:** Give every tile **one** clear focal point (a stat, a mini visual, or
  a short feature callout) with matching concentric corner radii.
- **Don't:** Stuff 4 paragraphs of tiny text into a bento tile or make every
  tile a different random bright color.
