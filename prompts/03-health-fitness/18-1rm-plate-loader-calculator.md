# 1RM & Plate Loader Calculator

**Category:** Health & Fitness
**Core purpose:** Estimate a one-rep max, build a percentage chart, and show which plates to load on the bar.

```text
Build a "1RM & Plate Loader" web widget for strength training: it estimates a one-rep max and shows exactly which plates to put on each side of the barbell.

LAYOUT
- Card 1 "Estimate 1RM": inputs for Weight lifted and Reps (1–12), formula selector (Epley, Brzycki, average of both). Big result: "Estimated 1RM: 102.5 kg".
- Card 2 "Training percentages": table from 50% to 100% in 5% steps with weight (rounded to the smallest plate step) and a typical rep range per row. Clicking a row sends that weight to the plate loader.
- Card 3 "Plate loader": target weight input, bar weight selector (20 kg, 15 kg, 10 kg, or custom; 45 lb / 35 lb in lb mode), and an inventory of available plates with counts (25, 20, 15, 10, 5, 2.5, 1.25 kg; or 45, 35, 25, 10, 5, 2.5 lb).
- A barbell drawing shows plates stacked on one side (mirrored on the other), largest inside. Below: "Per side: 20 + 10 + 2.5 kg".

VISUAL STYLE
- Gym aesthetic: dark charcoal #121212 background, cards #1E1E1E, accent electric yellow #FACC15.
- Plates use competition colours by size (25 kg red, 20 kg blue, 15 kg yellow, 10 kg green, 5 kg white, smaller plates grey/black) with height proportional to diameter.
- Bold condensed numbers.

RULES
- Epley: w × (1 + reps/30). Brzycki: w × 36 / (37 − reps). For reps = 1, 1RM = weight.
- Plate solver: per side = (target − bar) / 2; greedy from the largest plate respecting inventory counts (count is per pair). If the exact weight is not possible, show the closest lower achievable weight and the difference.
- kg/lb toggle converts all values (1 kg = 2.20462 lb) and switches plate sets.

INTERACTIONS
- Plates slide onto the bar with a staggered animation when the target changes.
- +/− buttons next to the target adjust by the smallest plate pair.
- Tap a plate in the inventory to change its count.

EDGE CASES
- Target less than the bar weight: show "Lighter than the empty bar".
- Reps above 12: warn that estimates get less accurate.
- No plates available: clear message.
- Floating point: work in grams internally to avoid rounding errors.

RESPONSIVENESS & ACCESSIBILITY
- Stack cards on mobile; the barbell drawing scales to fit.
- The barbell has a text equivalent; buttons labelled; tables are real tables.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG barbell, no external requests.
- Save unit choice, bar, and plate inventory in localStorage (try/catch).
```
