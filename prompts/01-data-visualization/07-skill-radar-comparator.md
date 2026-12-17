# Skill Radar Comparator

**Category:** Interactive Data Visualizations
**Core purpose:** Compare skill profiles (yours vs a target role or another person) on a radar chart.

```text
Build a "Skill Radar Comparator" web widget that draws up to three overlapping radar (spider) charts to compare skill profiles.

LAYOUT
- Left: radar chart in a square card.
- Right: a table editor. Rows = skills (default 6: Communication, SQL, Python, System Design, Leadership, Cloud). Columns = profiles (default 2: "Me" and "Target role"). Each cell is a slider from 0 to 10 with the number shown next to it.
- Buttons: "+ Skill" (max 12), "+ Profile" (max 3), and a "Gap report" panel under the table.

VISUAL STYLE
- Modern dashboard look: white card, concentric polygon rings at 2, 4, 6, 8, 10 in #E5E7EB, axis lines in #D1D5DB, skill labels around the outside in 13px semibold.
- Profile colours: #6366F1 (indigo), #F43F5E (rose), #14B8A6 (teal). Each profile polygon has a 25% opacity fill, a 2px stroke, and 5px dots at each value.
- Dark mode supported.

INTERACTIONS
- Moving a slider reshapes the polygon live with a smooth 200ms transition.
- You can also drag a dot on the chart directly along its axis to change the value (snaps to whole numbers); the matching slider updates.
- Hover a skill axis: highlight it and show a tooltip with every profile's value.
- Click a profile name in the legend to show/hide it.
- Rename skills and profiles inline (click to edit).
- "Gap report" lists skills where profile 1 is below profile 2, sorted by biggest gap, with small horizontal bars, e.g. "System Design: 4 → 8 (gap 4)".
- "Share as image" exports the chart and legend to PNG.

EDGE CASES
- Fewer than 3 skills: show a message that a radar needs at least 3 axes and display a simple bar comparison instead.
- Long skill names wrap to two lines around the chart and never overlap the polygon.
- All values zero: the polygon collapses to the centre; still draw the dots.
- Removing a profile that is used in the gap report updates the report to compare the remaining two (or hides it if only one profile is left).

RESPONSIVENESS & ACCESSIBILITY
- Under 820px, stack the chart above the table; the chart stays square and fills the width.
- Sliders are native range inputs with labels ("Me — SQL — 6 of 10"). Dragging dots also works with the keyboard: focus a dot and use arrow keys.
- Provide a data table equivalent for screen readers.

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, SVG drawn by hand (polar to Cartesian maths).
- Persist all skills, profiles, and values in localStorage (try/catch).
```
