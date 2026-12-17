# Life in Weeks Grid

**Category:** Interactive Data Visualizations
**Core purpose:** Show a whole life as a grid of weeks, with lived weeks filled and life chapters coloured.

```text
Build a "Life in Weeks" web widget: a grid with one small box per week of a 90-year life (90 rows × 52 columns), where lived weeks are filled and life chapters are colour-coded.

LAYOUT
- Top: a birth date input, a "Years to show" input (default 90, range 60–110), and three stat cards: Weeks lived, Weeks left (to the chosen number), Percentage lived (with a thin progress bar).
- Main: the grid. Row labels every 10 years on the left ("0", "10", "20"…), column labels every 4 weeks on top.
- Right panel (below on mobile): "Chapters" list. Each chapter has a name, start date, end date, and a colour. Example defaults: School, College, First job.
- The current week box pulses gently.

VISUAL STYLE
- Minimal, poster-like design. Background #FAFAF7, empty week boxes as 1px outlines #D6D3CC, lived weeks filled #2B2B2B, current week filled with an accent #E4572E.
- Chapter weeks fill with the chapter colour instead of black (pastel palette: #8EC5FC, #F9D976, #A1E3B5, #F7A8B8, #C3B1E1).
- Box size 8px with 2px gap on desktop; it scales down to fit the screen width.
- Use a serif display font stack (Georgia) for the title and stats only.

INTERACTIONS
- Hover any week: tooltip "Week 1,402 · Age 26 · 4–10 Mar 2024" plus chapter name if any.
- Click a lived week to add a "milestone" note; milestone weeks show a small star; click again to edit or delete.
- Drag across weeks to create a new chapter quickly (prompts for a name and colour).
- "Print poster" button opens the print dialog with a print stylesheet that hides controls and fits the grid to one A4/Letter page.
- Changing the birth date animates the fill sweeping across the grid (600ms).

EDGE CASES
- Birth date in the future or more than 110 years ago: show a clear inline error and do not render.
- No birth date yet: show the empty grid with a prompt to enter one.
- Overlapping chapters: the later-starting chapter is drawn on top; warn in the chapter list with a small icon.
- Week numbering uses exact 7-day steps from the birth date, not calendar weeks.

RESPONSIVENESS & ACCESSIBILITY
- Use CSS grid; box size is computed from container width so all 52 columns always fit without horizontal scrolling down to 360px.
- Provide summary text for screen readers ("You have lived 1,402 of 4,680 weeks, 30%"); the grid itself is aria-hidden, with milestones listed in an accessible list below.
- Respect prefers-reduced-motion (no pulse, no sweep).

TECHNICAL
- One self-contained HTML file with inline CSS and vanilla JS, no external requests.
- Render boxes efficiently (single canvas or one SVG with 4,680+ rects; avoid 4,680 event listeners — use one delegated listener and compute the week from pointer position).
- Persist birth date, chapters, and milestones in localStorage (try/catch).
```
