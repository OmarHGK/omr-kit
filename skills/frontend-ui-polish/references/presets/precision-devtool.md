# Preset: `precision-devtool`

- **Best For:** Developer tools, issue trackers, AI workspaces, SaaS power apps
- **Preview:** [precision-devtool.jpg](../../resources/previews/precision-devtool.jpg)

## Visual Philosophy
- Dark-first, surgical, keyboard-centric aesthetic where content and status
  stand out against quiet obsidian/slate layers.
- Precision comes from crisp `1px` low-opacity borders and disciplined type
  hierarchy—never loud gradients or oversized glowing cards.

## Typography
- **Font Pairing:** `Inter` or `Geist` (UI/headings) + `JetBrains Mono` (IDs,
  shortcuts, code, status tags).
- **Scale & Tracking:** Tight display/page headings (`-0.02em`), crisp `13px–14px`
  dense UI body, uppercase `11px` muted section labels (`+0.05em`).

## Color & Surface Tokens
- **Dark (Default):** Canvas `#0B0D11`, Elevated Surface `#12151C`, Hover
  `#181C26`, Border `rgba(255,255,255,0.08)`, Primary Text `#F3F4F6`, Muted
  `#8B949E`, Single Accent `#5E6AD2` (or `#3B82F6`).
- **Light (Optional):** Canvas `#FAFAFB`, Surface `#FFFFFF`, Border `#E5E7EB`,
  Text `#111827`, Accent `#4F46E5`.

## Layout, Radius & Elevation
- **Radius:** Compact `6px–8px` on buttons/inputs/cards; `9999px` only on tiny
  status pills.
- **Elevation:** Flat layered surfaces separated by `1px` borders; reserve
  subtle shadows strictly for popovers, command palettes, and modals.

## Component & Motion Signature
- Keyboard shortcut hints (`⌘K`, `G then I`) in subtle bordered keycaps.
- Snappy `120ms–160ms ease-out` hover/selection transitions; zero bouncy
  spring animations.

## Do / Don't
- **Do:** Use subtle `1px` top-edge highlights (`rgba(255,255,255,0.06)`) on
  primary dark surfaces.
- **Don't:** Add neon cyan/magenta glows, heavy blur blobs, or bright saturated
  card backgrounds.
