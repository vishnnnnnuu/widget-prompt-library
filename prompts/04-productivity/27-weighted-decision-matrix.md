# Weighted Decision Matrix

**Category:** Productivity Tools
**Core purpose:** Compare options against weighted criteria and get a ranked, explained recommendation.

```text
Build a "Weighted Decision Matrix" web widget to help choose between options (e.g. job offers, laptops, cities).

LAYOUT
- Title input ("What are you deciding?").
- A matrix table: rows = criteria, columns = options. Default: 3 options × 4 criteria.
  - Each criterion row has a name, a weight slider (1–5 shown as filled dots), and a "Higher is better / Lower is better" toggle for numeric criteria.
  - Each cell holds a score from 1 to 10 (number stepper or small slider).
- "+ Option" (max 6) and "+ Criterion" (max 12) buttons.
- Results panel: ranked list of options with total weighted score (0–100), a horizontal stacked bar per option showing how much each criterion contributed, and a winner card with a short generated explanation ("Option B wins mainly on Salary and Growth; it is weakest on Commute").
- "Sensitivity" section: "Would the winner change if…" — for each criterion, show whether raising or lowering its weight by 1 changes the winner.

VISUAL STYLE
- Professional but friendly: white card, light grid lines, header row tinted #EEF2FF, accent indigo #4F46E5.
- Score cells shaded by value (light red 1 → white 5 → light green 10) with the number always shown.
- Winner card has a subtle gold border #F59E0B and a trophy icon.

RULES
- Normalised total = Σ(weight × score) / Σ(weight × 10) × 100.
- Ties are shown as ties.
- Explanation text: name the top 2 criteria where the winner beats the runner-up by the most weighted points, and its weakest criterion.

INTERACTIONS
- Everything updates live; result bars animate and the ranking reorders with a smooth slide.
- Rename options and criteria inline. Drag rows to reorder criteria.
- "Save as image" exports the results panel to PNG; "Copy as table" copies a tab-separated table.
- Templates dropdown: Job offer, Laptop, City to live in — each pre-fills sensible criteria.

EDGE CASES
- At least 2 options and 1 criterion; disable delete buttons at the minimum.
- All weights at minimum still works.
- Empty option names show "Option 1", "Option 2" placeholders.

RESPONSIVENESS & ACCESSIBILITY
- On mobile, the matrix becomes one card per option with criteria listed vertically; results below.
- Proper table markup with headers on desktop; all inputs labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist decisions (up to 10 saved decisions in a dropdown) in localStorage (try/catch).
```
