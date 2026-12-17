# Daily Calorie & Macro Planner

**Category:** Health & Fitness
**Core purpose:** Estimate daily energy needs and split them into protein, carbs, and fat for a chosen goal.

```text
Build a "Daily Calorie & Macro Planner" web widget that estimates daily energy needs and turns them into a protein/carb/fat plan with a simple meal split.

LAYOUT
- Step 1 card "About you": Sex (for the formula), Age, Height (cm or ft/in toggle), Weight (kg or lb toggle), Activity level (5 options with plain descriptions, e.g. "Desk job, gym 3–4 days").
- Step 2 card "Goal": three large selectable cards — Lose fat (−15%), Maintain, Build muscle (+10%) — plus a fine-tune slider for the adjustment (−25% to +20%, clamped).
- Step 3 card "Macros": protein per kg slider (1.2–2.4 g/kg, default 1.8), fat % of calories slider (20–40%, default 25%); carbs fill the rest.
- Results: a big calorie number, a macro ring chart (protein, carbs, fat), and three macro cards showing grams and calories each.
- Meal split section: choose 3, 4, or 5 meals; a table shows grams of protein/carbs/fat per meal (equal split, with an option to make one meal bigger, e.g. post-workout).

VISUAL STYLE
- Energetic but clean: white cards on #F4F6F5, accent lime #84CC16 for buttons.
- Macro colours: protein #EF4444, carbs #F59E0B, fat #3B82F6, used consistently in the ring and cards.
- Rounded 18px cards; large touch targets.

CALCULATION RULES
- BMR with the Mifflin–St Jeor formula; TDEE = BMR × activity multiplier (1.2, 1.375, 1.55, 1.725, 1.9).
- Target = TDEE × (1 + goal adjustment). Never show a target below 1,200 kcal (women) / 1,500 kcal (men) — clamp and show a note to speak with a doctor or dietitian for very low targets.
- Protein g = weight kg × g/kg; fat g = target × fat% / 9; carbs g = remaining kcal / 4. If carbs go negative, lower protein to fit and show a warning.
- Round grams to whole numbers and calories to the nearest 10.

INTERACTIONS
- Live updates with animated ring segments and counting numbers.
- Unit toggles convert existing values without losing precision.
- "Explain" icons next to BMR and TDEE open short plain-English tooltips.
- "Copy plan" copies a text summary.

EDGE CASES
- Ages outside 18–80: show a message that these estimates are made for adults and stop calculating.
- Unrealistic height/weight inputs show inline validation.
- Empty fields: results area shows a calm placeholder instead of zeros.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: the steps stack; results stick to the bottom as a compact summary bar that expands on tap.
- All inputs labelled; ring chart has a text equivalent; colour is always paired with labels.
- Footer note: "Estimates only. Not medical advice."

TECHNICAL
- One self-contained HTML file with inline CSS and vanilla JS, SVG ring chart, no external requests.
- Remember inputs and unit choices in localStorage (try/catch).
```
