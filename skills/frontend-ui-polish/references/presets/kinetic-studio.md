# Preset: `kinetic-studio`

- **Best For:** Creative agencies, startup launch pages, interactive portfolios, brand storytelling
- **Preview:** [kinetic-studio.jpg](../../resources/previews/kinetic-studio.jpg)

## Visual Philosophy
- Bold, agency-grade narrative design: oversized expressive display typography,
  dramatic light-and-dark alternating full-width bands, crisp editorial
  photography, and confident visual rhythm.

## Typography
- **Font Pairing:** `Syne` / `Clash Display` / `Plus Jakarta Sans` (oversized
  expressive display) + `Inter` (clean body) + `JetBrains Mono` (project
  metadata/year tags).
- **Scale & Tracking:** Massive hero display (`clamp(2.75rem, 7vw, 6rem)`,
  `line-height: 0.98`, `-0.04em`), crisp `16px–18px` narrative copy.

## Color & Surface Tokens
- **Alternating Bands:** Deep Ink `#0C0C0E` with `#F5F5F2` text alternating
  with Crisp Chalk `#F5F5F2` with `#0C0C0E` text, unified by 1 bold studio
  accent (`#FF4D2D` electric vermilion or `#D4FF00` kinetic lime on dark).

## Layout, Radius & Elevation
- **Radius:** Clean `0px–4px` on imagery and editorial blocks; pill `9999px`
  allowed on interactive agency CTAs and project category tags.
- **Elevation:** Flat, full-bleed architectural sections separated by dramatic
  contrast shifts rather than boxed cards.

## Component & Motion Signature
- Full-bleed case-study cards with subtle image zoom (`scale(1.03)` on hover),
  oversized interactive project index rows, sticky section headers, and smooth
  curated entrance reveals (always honoring `prefers-reduced-motion`).

## Do / Don't
- **Do:** Use bold typographic scale and full-bleed contrast bands to pace the
  story down the page.
- **Don't:** Overload the page with laggy scroll-jacking or hide essential
  navigation behind mystery icons.
