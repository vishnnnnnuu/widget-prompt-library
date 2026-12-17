# Water Intake Tracker

**Category:** Health & Fitness
**Core purpose:** Log glasses of water through the day with a filling-glass animation and a daily goal.

```text
Build a "Water Intake Tracker" web widget with a large animated glass that fills as the user logs drinks.

LAYOUT
- Centre: a tall stylised glass (SVG) with water inside; the water level matches progress toward the daily goal. Next to it, a big figure "1.5 L of 3 L" and a status line ("On track", "2 glasses behind", "Goal reached").
- Quick-add buttons under the glass: +150 ml, +250 ml, +500 ml, and a custom amount; an Undo button for the last entry.
- Below: today's log as a timeline of small drop icons with times ("08:10 · 250 ml"), each removable.
- Bottom card: last 7 days as a bar chart with a dashed goal line; streak count ("5-day streak").
- Settings drawer: daily goal (ml), wake and sleep times (for the "on track" pace), units (ml / fl oz), glass size default.

VISUAL STYLE
- Fresh aqua theme: background gradient #E0F7FF → #FFFFFF, water #38BDF8 with a lighter wave layer #7DD3FC, glass outline #0F172A at 30% opacity.
- Two layered sine-wave paths on the water surface that gently move (pause when reduced motion is preferred).
- Rounded pill buttons with drop icons.

BEHAVIOUR
- Adding water raises the level with a 600ms ease-out and a small splash ripple.
- "On track" compares intake with the expected amount at the current time, spread evenly between wake and sleep times.
- Day resets automatically at local midnight; past days are kept for the weekly chart (keep the last 90 days).
- When the goal is reached, show a short celebration (confetti of drops, 1.5s) and change the status to "Goal reached".

EDGE CASES
- Intake above the goal: the glass stays full and a "+500 ml extra" badge appears.
- Undo with no entries is disabled.
- Changing units converts all displays (1 fl oz = 29.5735 ml) but stores ml internally.
- Goal must be between 500 ml and 6,000 ml.

RESPONSIVENESS & ACCESSIBILITY
- Mobile-first, one column; on desktop, the glass and weekly chart sit side by side.
- Buttons have clear labels ("Add 250 millilitres"); progress announced with aria-live; the glass has role="img" with a text description.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG graphics, no network requests.
- Persist logs and settings in localStorage (try/catch), keyed by local date.
```
