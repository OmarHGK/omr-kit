# UI States, Responsiveness & Accessibility Checklist

Great visual design fails if interactive states, mobile layouts, or keyboard
access are broken. Verify these before shipping any component or page.

---

## 1. The 5 Required UI States

Every interactive view, list, form, or async widget should account for:

1. **Default / Populated:** Clean hierarchy, realistic content lengths
   (including long names/titles with graceful wrapping or `truncate`).
2. **Loading:** Skeletons matching final layout geometry (avoid layout shift /
   CLS) or a crisp inline spinner on action buttons—never a blank white flash.
3. **Empty:** Intentional empty state explaining *why* it's empty and offering
   1 clear primary action (never a lonely `"No data"` string).
4. **Error:** Specific, human-readable error message with a recovery path
   (retry button or inline field fix)—never silent failure or raw JSON dumps.
5. **Interactive Feedback:** Distinct `hover`, `active`, `focus-visible`, and
   `disabled` states on every button, link, input, and toggle.

---

## 2. Responsive Hygiene

- **Zero horizontal scroll** at `375px–390px` mobile width and `1280px–1440px`
  desktop width.
- **Fluid grids & wrapping:** Collapse multi-column grids cleanly to 1 column
  on mobile; wrap toolbars/filter bars gracefully instead of clipping buttons.
- **Tables on small screens:** Wrap wide data tables in a clean horizontally
  scrollable container (`overflow-x-auto`) or switch to stacked cards on mobile.
- **Touch targets:** Keep clickable mobile controls at least `40–44px` tall
  with clear spacing between adjacent actions.

---

## 3. Accessibility Hygiene (WCAG AA)

- **Contrast:** Minimum `4.5:1` for normal body text, `3:1` for large headings
  (`>= 24px` or `18.6px bold`) and UI borders/icons that convey state.
- **Semantic HTML first:** Use `<button>` for actions, `<a href>` for
  navigation, `<label htmlFor>` for inputs, and real heading hierarchy
  (`<h1>` → `<h2>` → `<h3>`) instead of clickable `<div>`s.
- **Keyboard & Focus:** Never strip `outline: none` without providing a clear
  `:focus-visible` ring. Modals/drawers should support `Escape` to close and
  logical tab order.
- **Reduced Motion:** Respect `@media (prefers-reduced-motion: reduce)` by
  disabling non-essential entrance/parallax animations while preserving instant
  state feedback.
- **Icon-only controls:** Always include an accessible label (`aria-label` or
  visually hidden text) on icon-only buttons.
