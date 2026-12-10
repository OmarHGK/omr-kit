# Preset: `retro-terminal`

- **Best For:** CLI companion dashboards, developer/hacker portfolios, security & systems tools
- **Preview:** [retro-terminal.jpg](../../resources/previews/retro-terminal.jpg)

## Visual Philosophy
- Authentic monospace-first craft inspired by modern TUI tools (btop, lazygit,
  ghostty): crisp box-drawn borders, stark contrast, keyboard-first ergonomics,
  and a single phosphor accent—without unreadable gimmicks.

## Typography
- **Font Pairing:** `JetBrains Mono` / `IBM Plex Mono` / `Fira Code` across
  headings, body, tables, and controls.
- **Scale & Tracking:** Crisp `13px–14px` body, uppercase bracketed section
  headers (`[ SYSTEM STATUS ]`, `01 // LOGS`), strict column alignment.

## Color & Surface Tokens
- **Dark (Default):** Terminal Black `#0A0C0A`, Surface `#111411`, Border
  `#263026`, Primary Text `#E2ECE2`, Muted `#788B78`, Phosphor Accent
  `#39FF14` (muted to `#4ADE80` for comfort) or Warm Amber `#F59E0B`.
- **Light (Paper Terminal):** `#F4F2EA`, Border `#2B2A27`, Ink `#1B1A17`,
  Accent `#B45309`.

## Layout, Radius & Elevation
- **Radius:** Strictly `0px` (sharp terminal panes and buttons).
- **Elevation:** Zero drop shadows; crisp `1px` solid or dashed pane borders
  with titled top-border headers.

## Component & Motion Signature
- Command prompt input (`$ search...`), blinking block cursor accent, ASCII
  progress bars (`[████░░░░] 52%`), keycap footer bar (`[q] quit  [/] filter`).
- Instant `0ms–80ms` crisp inverted hover states (accent bg + dark ink).

## Do / Don't
- **Do:** Keep contrast comfortable for reading—avoid eye-searing pure
  `#00FF00` on `#000000` for long paragraphs.
- **Don't:** Overdo heavy CRT scanlines or glitch effects that hurt legibility.
