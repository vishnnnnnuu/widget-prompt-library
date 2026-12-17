# Visual Unit Converter

**Category:** Calculators & Personal Finance
**Core purpose:** Convert units instantly with a visual size comparison that makes the numbers feel real.

```text
Build a "Visual Unit Converter" web widget that converts between units and shows a picture-style comparison of the two values.

LAYOUT
- Category tabs with icons: Length, Weight, Temperature, Volume, Area, Speed, Data, Time, Cooking.
- Converter row: [number input] [from-unit dropdown] ⇄ swap button [to-unit dropdown] [result, large and selectable].
- Below: "All conversions" grid listing the input in every unit of the category, each with a copy button.
- Visual comparison panel: two bars (or two scaled shapes) side by side showing relative size; for Temperature, a vertical thermometer with markers for freezing (0°C), body temperature (37°C), and boiling (100°C).
- "Everyday comparison" line, e.g. "10 kg ≈ a packed carry-on suitcase" — use a built-in list of reference objects per category and pick the closest one.

VISUAL STYLE
- Bright, clean utility style. Background #F8FAFC, white card, accent violet #7C3AED.
- Result number in 40px semibold with tabular digits.
- Comparison bars animate their length; thermometer fill animates height.

CONVERSION RULES
- Use exact factors to a base unit per category (e.g. metres, kilograms, litres). Temperature uses formulas (C, F, K).
- Data units: offer both decimal (kB, MB, GB) and binary (KiB, MiB, GiB) with a short explanation tooltip.
- Cooking: cups, tablespoons, teaspoons, ml, grams of water; note that grams vary by ingredient.
- Display smart precision: up to 6 significant digits, no trailing zeros, scientific notation above 1e12 or below 1e-6.

INTERACTIONS
- Convert as you type (no button). Typing in the result field converts backwards.
- Swap button rotates 180° with animation and swaps units.
- Recently used pairs appear as quick chips (last 6).
- Keyboard: Ctrl/Cmd+K focuses the input; arrow keys change the unit when a dropdown is focused.

EDGE CASES
- Empty input shows placeholders, not "NaN".
- Negative values are allowed for temperature only; other categories show "Value must be zero or more".
- Below absolute zero shows a warning ("Below absolute zero is not physically possible").
- Accept commas and spaces in typed numbers ("1,000", "1 000").

RESPONSIVENESS & ACCESSIBILITY
- Mobile: category tabs scroll horizontally; the converter row stacks vertically with the swap button between inputs.
- Results are announced with aria-live="polite". All dropdowns labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Remember last category, units, and recent pairs in localStorage (try/catch).
```
