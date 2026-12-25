# UI & Visual Rules

Compact checklist for UI work. Use alongside `DESIGN.md` and `.agent-knowledge/static/rules/WEB-INTERFACE-GUIDELINES.md`.

For detailed tells, rationale, and fixes, open only the needed section of [UI-CATALOG.md](details/UI-CATALOG.md):
- **Visual direction & liveliness** (`#visual-direction-and-liveliness`)
- **Visual & Color** (`#visual--color`): gradients, glassmorphism, radius, shadows, glow, background grids, dark mode default, palette/accent discipline, sterile defaults
- **Layout & Components** (`#layout--components`): template monotony, copy-paste cards, bento grids, spacing, 3-step sections, logo bars, pricing cards, fake demos, footers, section rhythm
- **Decorative Elements** (`#decorative-elements`): generic AI/Lucide icons, decorative emoji, button arrows, left stripes, capsule/eyebrow badges, fake status dots, generic typography, fake terminals, disconnected illustrations
- **Structural & Flow** (`#structural--flow`): dead navigation, non-functional controls, filler sections
- **App & Dashboard** (`#app--dashboard`): default shells, invented metrics, filler feeds, purposeless charts, generic table columns, placeholder data/states
- **Motion** (`#motion`): endless pulses/loops, stacked template animations

## UI Checklist

Run these for UI work. All answers must be **yes**:

- [ ] Palette derived from `DESIGN.md` or a written brand identity, not a default gradient set (R-01, R-29).
- [ ] ENERGY, RHYTHM, and MOTION stated and reflected in the design (R-19, R-37).
- [ ] Clear focal point, structural whitespace, deliberate accent (key moment only), and product-specific motif (C-1).
- [ ] No decorative emoji scattered through headings, bullets, or buttons (R-04).
- [ ] Section compositions vary per the declared RHYTHM dial instead of repeating one template (R-05).
- [ ] Free of default AI shapes: bento-grid mosaic, fake terminal window, three pricing columns, purposeless left-edge color stripes (R-05, R-01).
- [ ] No pill/eyebrow badge above the H1 repeating what the headline already says (R-09).
- [ ] Every navigation item and interactive control has real behavior/destination or a visible "Coming soon" label (R-24, R-26).
- [ ] Motion follows the declared MOTION dial with a written purpose and no endless loops (R-19).
- [ ] Glass, glow, shadow, and radius stay within dose caps instead of page-wide defaults (R-10, R-11, R-12, R-13).
- [ ] Every colored dot / status light marks a real state, with no decorative glow or endless pulse (R-13, R-19, R-31).
- [ ] App screens are built around the user's decision rather than the default sidebar + stat row + chart + table shell (C-3, R-20).
- [ ] Every number, delta, feed entry, and table row is real or a labeled placeholder (R-17, R-18, R-38).
- [ ] Empty form fields and table cells stay empty or use honest placeholders, not fake data like "John Doe" (R-23, R-38).
- [ ] Empty, loading, and error states name the cause and next action rather than "No data" (R-27).
- [ ] Text meets required contrast ratios, including over gradients (R-25).
- [ ] Every control is keyboard-reachable with visible focus (R-32).
- [ ] Any shipped theme toggle works in both modes (R-34).
- [ ] UI changes are implemented in source rather than patched by script (R-33).
- [ ] App was run/built and interactive controls exercised with evidence recorded (R-35).
- [ ] If responsive behavior changed, `LAYOUT-MOBILE.md` was loaded and checked (R-03).
