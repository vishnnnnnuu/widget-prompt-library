# Habit Heatmap Calendar

**Category:** Interactive Data Visualizations
**Core purpose:** A GitHub-style contribution heatmap for any daily habit, with streak stats.

```text
Build a "Habit Heatmap Calendar" web widget: a GitHub-style yearly grid where each square is one day, coloured by how much of a habit was done that day.

LAYOUT
- Top bar: habit name (editable inline), a habit switcher dropdown (support up to 5 habits), and a year selector (current year and the 2 previous years).
- Main area: a 53-column × 7-row grid of rounded squares (Monday to Sunday rows), month labels above the columns, weekday labels (Mon, Wed, Fri) on the left.
- Right side (below on mobile): a stats card with Current streak, Longest streak, Total days done, Best month, and a small bar chart of completions per weekday.
- Legend under the grid: "Less ▢▢▢▢▢ More".

VISUAL STYLE
- Each habit has its own colour ramp of 5 steps (level 0 empty to level 4 strongest). Defaults: green ramp #EBEDF0, #9BE9A8, #40C463, #30A14E, #216E39. Let the user pick from 6 preset ramps (green, blue, purple, orange, pink, teal).
- Squares 12px with 3px gap and 2px radius on desktop; today's square has a 2px outline in the text colour.
- Dark mode ramp uses #161B22 as level 0 and brighter steps.
- Minimal, monochrome UI chrome so the grid colour stands out.

INTERACTIONS
- Click a day to cycle its level 0 → 1 → 2 → 3 → 4 → 0. Shift+click sets it straight to 0.
- Click and drag across days to paint the currently selected level (a level picker of 5 swatches sits above the grid).
- Hover a day: tooltip "Tue, 14 Mar 2026 — Level 3".
- Future days are visible but disabled (40% opacity, no hover).
- Stats update live after every change with a numeric count-up animation (300ms).
- "Export JSON" and "Import JSON" buttons to back up data; import validates the shape and shows an error message on bad files.

STATS RULES
- A day counts as "done" when level ≥ 1.
- Current streak counts back from today (or yesterday if today is still 0).
- Longest streak is computed across all stored years.
- Best month = month with the most done days in the selected year; ties go to the earlier month.

EDGE CASES
- Leap years: the grid must place 29 February correctly; the first column starts on the Monday on or before 1 January.
- Year with no data shows an encouraging empty state message over the grid ("Click a day to log your first one").
- Deleting a habit asks for confirmation and cannot delete the last habit.
- Time zone: use the browser's local date, never UTC, for "today".

RESPONSIVENESS & ACCESSIBILITY
- Under 700px wide, the grid scrolls horizontally inside its card, auto-scrolled so today is visible; stats stack below.
- Each square is a button with an aria-label like "14 March 2026, level 3 of 4". Arrow keys move focus between days; Space cycles the level.
- Never rely on colour alone: the tooltip and aria-label always state the level number.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist all habits and data in localStorage (try/catch). Data shape: { habits: [{ id, name, ramp, days: { "YYYY-MM-DD": level } }] }.
```
