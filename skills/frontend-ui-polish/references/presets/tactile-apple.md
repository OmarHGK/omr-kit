# Preset: `tactile-apple`

- **Best For:** Consumer productivity apps, macOS/iOS companion web apps, premium product launches
- **Preview:** [tactile-apple.jpg](../../resources/previews/tactile-apple.jpg)

## Visual Philosophy
- Calm, approachable precision with airy whitespace, generous corner radii,
  layered soft elevation, and subtle frosted translucency on sticky bars.
- Interfaces feel effortless, physical, and deeply refined.

## Typography
- **Font Pairing:** System SF stack (`-apple-system, BlinkMacSystemFont, "SF Pro Display", "Inter", sans-serif`).
- **Scale & Tracking:** Clean semibold display headings (`-0.025em`), airy
  `15px–17px` body copy, crisp secondary labels.

## Color & Surface Tokens
- **Light (Default):** Canvas `#F5F5F7`, Card Surface `#FFFFFF`, Translucent
  Bar `rgba(255,255,255,0.78)` with `backdrop-filter: blur(16px)`, Border
  `rgba(0,0,0,0.06)`, Primary Text `#1D1D1F`, Muted `#6E6E73`, Accent
  `#0071E3`.
- **Dark:** Canvas `#000000`, Surface `#1C1C1E`, Elevated `#2C2C2E`, Text
  `#F5F5F7`, Accent `#0A84FF`.

## Layout, Radius & Elevation
- **Radius:** Generous `12px–16px` on cards/panels, `9999px` pill buttons on
  primary hero CTAs, `10px` inputs.
- **Elevation:** Soft multi-layer shadows (`0 2px 8px rgba(0,0,0,0.04), 0 12px 32px rgba(0,0,0,0.06)`)
  paired with barely-there borders.

## Component & Motion Signature
- Pill-shaped primary CTAs, smooth segmented controls, frosted sticky navbars,
  and subtle scale-down (`scale(0.98)`) on press.
- Fluid `220ms cubic-bezier(0.22, 1, 0.36, 1)` transitions.

## Do / Don't
- **Do:** Give elements generous internal padding (`20px–28px`) and calm
  breathing room.
- **Don't:** Overuse heavy frosted glass over noisy backgrounds where text
  contrast drops below WCAG AA.
