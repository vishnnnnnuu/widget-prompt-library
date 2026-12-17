# Colour Palette Generator & Contrast Checker

**Category:** Design & Creative Tools
**Core purpose:** Generate harmonious colour palettes, lock favourites, and check text contrast for accessibility.

```text
Build a "Colour Palette Generator & Contrast Checker" web widget.

LAYOUT
- Main: 5 tall vertical colour columns filling the width (like a palette strip). Each column shows the hex code (large), the colour name (nearest of a built-in list of ~150 named colours), and small icon buttons: Lock, Copy, Adjust (opens HSL sliders), Remove.
- Top bar: "Generate" button (also Space key), harmony mode dropdown (Random, Analogous, Complementary, Triadic, Split complementary, Monochrome), number of colours (3–8), and Undo/Redo.
- Bottom panel with tabs:
  - Contrast: pick a text colour and a background from the palette; show the contrast ratio, WCAG AA/AAA pass/fail for normal and large text, and a live preview card with a heading, body text, and a button.
  - Shades: for each colour, a 9-step tint/shade ramp (50–900) with copyable codes.
  - Export: CSS variables, Tailwind config snippet, JSON, and a PNG image of the palette.
  - Preview: a small sample UI (navbar, card, button, badge) styled with the palette.

VISUAL STYLE
- The palette itself is the star; UI chrome is minimal white/black with 1px borders.
- Text on each column automatically uses white or near-black, whichever has higher contrast.
- Smooth colour transitions (300ms) when generating.

COLOUR MATHS
- Generate in OKLCH (or HSL if simpler) for even-looking results; convert to hex and RGB correctly.
- Contrast ratio from relative luminance per WCAG 2.x.
- Locked columns never change on Generate.

INTERACTIONS
- Drag columns to reorder (Pointer Events).
- Click a hex code to copy it (toast "Copied #1D4ED8").
- Type or paste a hex code into a column to set it; invalid codes show an error.
- The URL hash stores the palette (e.g. #1d4ed8-f59e0b-…) so it can be bookmarked and shared.
- Saved palettes library (up to 30) with names.

EDGE CASES
- Minimum 2 colours; maximum 8.
- Undo history of at least 30 steps.
- Accept 3-digit and 6-digit hex with or without "#".

RESPONSIVENESS & ACCESSIBILITY
- Mobile: columns become horizontal rows stacked vertically.
- All buttons labelled; contrast results also stated in words ("Passes AA for large text only").

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save saved palettes in localStorage (try/catch).
```
