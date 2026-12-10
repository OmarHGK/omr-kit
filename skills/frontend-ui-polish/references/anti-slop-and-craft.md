# Universal Visual Craft & Anti-Slop Rules

Apply these fundamentals across **every** preset and custom direction.

---

## 1. Explicit AI-Slop Bans (Never Ship These)

- **Default purple-indigo gradient soup:** Never default to `#6366f1 → #a855f7`
  hero backgrounds, glowing neon blobs, or generic rainbow pill badges.
- **Cards-inside-cards:** Avoid nesting bordered/shadowed cards inside other
  bordered cards—use whitespace, subtle dividers, or surface tint shifts
  instead.
- **Weak visual hierarchy:** Don't make every element medium-bold, medium-gray,
  and medium-sized. One clear focal point per section.
- **Fake glassmorphism & muddy shadows:** Never combine heavy blurry drop
  shadows with thick borders on the same card. Pick **either** crisp hairline
  borders **or** soft layered elevation (unless the chosen preset explicitly
  calls for hard offset borders like `neo-brutalist`).
- **Placeholder copy bloat:** Avoid cheesy AI marketing clichés (*"Supercharge
  your workflow with next-gen AI synergy"*). Write crisp, realistic, domain-fit
  copy.
- **Icon/emoji spam:** Don't prefix every heading, button, and list item with a
  random emoji or decorative icon. Use icons purposefully (status, actions,
  navigation).

---

## 2. Typography Hierarchy

- **Scale with intent:** Maintain clear contrast between Display/H1, H2,
  Section Label, Body, and Caption. Never rely solely on bolding the same font
  size to create hierarchy.
- **Line length & leading:** Keep body paragraphs readable (`55ch–72ch` max
  width; `1.5–1.65` line-height). Tighten line-height (`1.05–1.2`) and letter
  spacing (`-0.02em` to `-0.04em`) on large display headings.
- **Numbers & alignment:** Always apply `font-variant-numeric: tabular-nums`
  on KPIs, prices, timestamps, progress counters, and table columns.
- **Weight discipline:** Stick to 2–3 weights (e.g., `400`, `500`, `600` or
  `700`) rather than scattering every weight from `100` to `900`.

---

## 3. Spacing Rhythm & Layout Discipline

- **4px / 8px spatial scale:** Use consistent spacing steps (`4, 8, 12, 16, 24,
  32, 48, 64, 96px`). Avoid arbitrary magic numbers like `13px` or `27px`.
- **Proximity law:** Tighter spacing *inside* a group (`8–12px`), noticeably
  wider spacing *between* distinct groups (`24–48px`), and generous section
  breaks (`64–96px`).
- **Alignment:** Align text baselines, icons, form labels, and grid edges
  cleanly. Left-align multi-line body copy and data tables; reserve center
  alignment for short hero blocks or empty states.

---

## 4. Color Restraint (60-30-10 Rule)

- **60% Neutral Canvas:** Primary page background + subtle surface elevation.
- **30% Secondary Surfaces & Text:** Cards, panels, borders, muted labels, and
  high-contrast body copy.
- **10% Single Intentional Accent:** Primary CTA, active navigation indicator,
  focus ring, and key highlights.
- **Semantic colors only for meaning:** Reserve green (success), amber
  (warning), and red (destructive/error) for real status feedback—not random
  decoration.
