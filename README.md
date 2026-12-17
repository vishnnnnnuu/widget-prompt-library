# 🧩 Widget Prompt Library

**50 copy-paste-ready prompts for building interactive web widgets with an AI coding assistant.**

Each prompt describes one complete, single-file web widget: its layout, visual style, controls, live behaviour, animations, edge cases, responsiveness, and accessibility. Paste a prompt into your AI coding assistant (Claude, ChatGPT, Cursor, Copilot, v0, Bolt, and similar tools) and you should get a working widget in one go.

## How to use

1. Pick a widget from the table of contents below.
2. Copy everything inside its code block.
3. Paste it into your AI coding assistant.
4. Open the HTML file it gives you in a browser. Then ask for changes, for example: "make the accent colour green" or "add a CSV export".

### What every prompt asks for

- **One self-contained HTML file**: inline CSS and plain JavaScript, no frameworks, no build step, and no network requests, so it works offline.
- **Responsive layout** from small phones (360px) to wide desktops.
- **Accessibility**: labelled controls, keyboard support, screen-reader text, and respect for `prefers-reduced-motion`.
- **Saved state** in `localStorage` (wrapped in `try/catch`) so data survives a reload.
- **Clear edge-case handling**: empty states, invalid input, and limits.

### Tips for best results

- If you prefer React, Vue, or Svelte, add one line at the top: *"Use React with Tailwind instead of vanilla JS."*
- Want a different look? Replace the **VISUAL STYLE** section and keep the rest.
- For large widgets, ask the assistant to build it in stages: layout first, then logic, then polish.
- Calculators and health widgets include a short disclaimer line on purpose. Keep it if you publish them.

## Table of contents

### [📊 Interactive Data Visualizations](#-interactive-data-visualizations)

| # | Widget | Core purpose |
|---|---|---|
| 1 | [Budget Sankey Flow Builder](#1-budget-sankey-flow-builder) | Show visually how monthly income splits into spending categories and savings. |
| 2 | [Habit Heatmap Calendar](#2-habit-heatmap-calendar) | A GitHub-style contribution heatmap for any daily habit, with streak stats. |
| 3 | [Paste-a-CSV Chart Studio](#3-paste-a-csv-chart-studio) | Paste or drop a CSV and instantly explore it as a bar, line, area, or scatter chart. |
| 4 | [Time Zone Overlap Planner](#4-time-zone-overlap-planner) | Find the best meeting hours across several cities by seeing working hours side by side. |
| 5 | [Spending Treemap Explorer](#5-spending-treemap-explorer) | Explore where money went with a zoomable treemap of categories and sub-categories. |
| 6 | [Life in Weeks Grid](#6-life-in-weeks-grid) | Show a whole life as a grid of weeks, with lived weeks filled and life chapters coloured. |
| 7 | [Skill Radar Comparator](#7-skill-radar-comparator) | Compare skill profiles (yours vs a target role or another person) on a radar chart. |

### [🧮 Calculators & Personal Finance](#-calculators--personal-finance)

| # | Widget | Core purpose |
|---|---|---|
| 8 | [Compound Interest & SIP Growth Visualizer](#8-compound-interest--sip-growth-visualizer) | Show how a lump sum plus monthly investments grow over time, split into money invested and returns. |
| 9 | [Loan EMI & Amortization Explorer](#9-loan-emi--amortization-explorer) | Calculate monthly loan payments and see how prepayments cut interest and tenure. |
| 10 | [Credit Card Cashback Optimizer](#10-credit-card-cashback-optimizer) | Tell the user which of their cards to use for each spending type to earn the most cashback. |
| 11 | [Bill Splitter & Tip Calculator](#11-bill-splitter--tip-calculator) | Split a restaurant or trip bill fairly, item by item, including tax, tip, and who paid. |
| 12 | [Visual Unit Converter](#12-visual-unit-converter) | Convert units instantly with a visual size comparison that makes the numbers feel real. |
| 13 | [FIRE Runway Calculator](#13-fire-runway-calculator) | Estimate when savings could cover living costs ("financial independence") and how long the money lasts. |
| 14 | [Rent vs Buy Comparator](#14-rent-vs-buy-comparator) | Compare the long-term cost of renting versus buying a home, year by year. |

### [💪 Health & Fitness](#-health--fitness)

| # | Widget | Core purpose |
|---|---|---|
| 15 | [Daily Calorie & Macro Planner](#15-daily-calorie--macro-planner) | Estimate daily energy needs and split them into protein, carbs, and fat for a chosen goal. |
| 16 | [HIIT Interval Timer](#16-hiit-interval-timer) | A full-screen workout timer for work/rest intervals with rounds, sounds, and a clear visual countdown. |
| 17 | [Water Intake Tracker](#17-water-intake-tracker) | Log glasses of water through the day with a filling-glass animation and a daily goal. |
| 18 | [1RM & Plate Loader Calculator](#18-1rm--plate-loader-calculator) | Estimate a one-rep max, build a percentage chart, and show which plates to load on the bar. |
| 19 | [Breathing Pacer](#19-breathing-pacer) | Guide calm breathing with an expanding and shrinking shape and simple patterns like box breathing. |
| 20 | [Sleep Cycle Calculator](#20-sleep-cycle-calculator) | Suggest bedtimes or wake-up times that line up with full 90-minute sleep cycles. |

### [✅ Productivity Tools](#-productivity-tools)

| # | Widget | Core purpose |
|---|---|---|
| 21 | [Pomodoro Focus Timer with Task Queue](#21-pomodoro-focus-timer-with-task-queue) | Work in focused 25-minute blocks, track which task each block went to, and see daily focus stats. |
| 22 | [Drag-and-Drop Kanban Board](#22-drag-and-drop-kanban-board) | A personal Kanban board with draggable cards, labels, due dates, and work-in-progress limits. |
| 23 | [Eisenhower Priority Matrix](#23-eisenhower-priority-matrix) | Sort tasks into Do, Schedule, Delegate, and Delete by dragging them across a 2×2 grid. |
| 24 | [Meeting Cost Ticker](#24-meeting-cost-ticker) | Show the live cost of a meeting as it runs, based on attendees and their pay. |
| 25 | [Habit Streak Tracker](#25-habit-streak-tracker) | Tick off daily habits, keep streaks alive, and see a week-at-a-glance grid. |
| 26 | [Markdown Notes Scratchpad](#26-markdown-notes-scratchpad) | A fast notes app with live Markdown preview, multiple notes, and search. |
| 27 | [Weighted Decision Matrix](#27-weighted-decision-matrix) | Compare options against weighted criteria and get a ranked, explained recommendation. |

### [🔬 Simulations & Science](#-simulations--science)

| # | Widget | Core purpose |
|---|---|---|
| 28 | [Solar System Orbit Simulator](#28-solar-system-orbit-simulator) | Watch the planets orbit the Sun at adjustable speed, with real relative periods and planet facts. |
| 29 | [Projectile Motion Lab](#29-projectile-motion-lab) | Launch projectiles at any angle and speed, compare paths, and read range, height, and flight time. |
| 30 | [Conway's Game of Life Playground](#30-conways-game-of-life-playground) | Draw cells, run Conway's Game of Life, and explore famous patterns at any speed. |
| 31 | [Double Pendulum Chaos Simulator](#31-double-pendulum-chaos-simulator) | Show how tiny changes produce completely different motion in a double pendulum. |
| 32 | [Epidemic SIR Model Explorer](#32-epidemic-sir-model-explorer) | Explore how infection rate, recovery, and vaccination change an epidemic curve. |
| 33 | [Boids Flocking Playground](#33-boids-flocking-playground) | Watch flocking emerge from three simple rules and tune them live. |
| 34 | [Fourier Series Drawing Machine](#34-fourier-series-drawing-machine) | Draw any shape and watch rotating circles (epicycles) redraw it using a Fourier series. |

### [🎓 Learning Aids](#-learning-aids)

| # | Widget | Core purpose |
|---|---|---|
| 35 | [Sorting Algorithm Visualizer](#35-sorting-algorithm-visualizer) | Watch sorting algorithms work step by step, with comparisons, swaps, and code highlighting. |
| 36 | [Big-O Growth Comparator](#36-big-o-growth-comparator) | Compare how O(1), O(log n), O(n), O(n log n), O(n²), and O(2ⁿ) grow as input size increases. |
| 37 | [Binary, Hex & Bit Flipper](#37-binary-hex--bit-flipper) | Flip individual bits and see the number in binary, decimal, hex, and octal update together. |
| 38 | [Regex Playground](#38-regex-playground) | Write a regular expression and see matches, groups, and a plain-English explanation instantly. |
| 39 | [Spaced Repetition Flashcards](#39-spaced-repetition-flashcards) | Study flashcards with a spaced repetition schedule that shows hard cards more often. |
| 40 | [Interactive Periodic Table](#40-interactive-periodic-table) | Explore the elements by group, property, and trend with hover details and colour maps. |
| 41 | [Typing Speed Trainer](#41-typing-speed-trainer) | Measure typing speed and accuracy with live feedback and a per-key error heatmap. |

### [🎮 Micro-Games](#-micro-games)

| # | Widget | Core purpose |
|---|---|---|
| 42 | [2048 Sliding Tiles](#42-2048-sliding-tiles) | The classic number-merging puzzle with smooth animations, undo, and swipe support. |
| 43 | [Memory Match](#43-memory-match) | Flip cards to find matching pairs, with difficulty levels, a timer, and a move counter. |
| 44 | [Neon Snake](#44-neon-snake) | The classic snake game with a neon look, smooth movement, and increasing speed. |
| 45 | [Five-Letter Word Guess](#45-five-letter-word-guess) | Guess a hidden five-letter word in six tries with colour clues, a daily word, and stats. |
| 46 | [Reaction Time Tester](#46-reaction-time-tester) | Measure reaction speed over five rounds and compare against your past results. |
| 47 | [Minesweeper Classic](#47-minesweeper-classic) | Classic Minesweeper with a safe first click, flags, chording, and three difficulty levels. |

### [🎨 Design & Creative Tools](#-design--creative-tools)

| # | Widget | Core purpose |
|---|---|---|
| 48 | [Colour Palette Generator & Contrast Checker](#48-colour-palette-generator--contrast-checker) | Generate harmonious colour palettes, lock favourites, and check text contrast for accessibility. |
| 49 | [CSS Gradient & Shadow Builder](#49-css-gradient--shadow-builder) | Build gradients and layered box shadows visually and copy ready-to-use CSS. |
| 50 | [Pixel Art Editor](#50-pixel-art-editor) | Draw pixel art on a grid with classic tools, layers of undo, and PNG export at any scale. |

---

## 📊 Interactive Data Visualizations

### 1. Budget Sankey Flow Builder

**Category:** Interactive Data Visualizations
**Core purpose:** Show visually how monthly income splits into spending categories and savings.

```text
Build an interactive "Budget Sankey Flow Builder" web widget that shows how money flows from income sources into spending categories and savings, drawn as a Sankey diagram.

LAYOUT
- Two-column layout on desktop: a 320px left control panel and a flexible right canvas holding the Sankey diagram. On screens under 768px, stack the panel above the chart.
- Header row: widget title, a total income figure (large, bold), and a "Savings rate" pill (e.g. "Savings 24%").
- Left panel has two editable lists: "Income sources" and "Spending categories". Each row has a name text field, an amount number field, a colour swatch, and a delete (×) button. An "+ Add" button sits under each list.
- Below the chart: a one-line summary such as "₹82,000 in → ₹62,300 spent, ₹19,700 saved".

VISUAL STYLE
- Clean, calm finance look. Light mode background #F7F8FA, cards #FFFFFF with 12px radius and a soft shadow (0 1px 3px rgba(0,0,0,0.08)).
- Dark mode (prefers-color-scheme: dark): background #0F1115, cards #181B22, text #E8EAED.
- Income nodes in greens (#2E9E6A family), spending in a calm multi-hue palette, savings node in deep blue #2457D6.
- Links are semi-transparent (opacity 0.45) curved bands coloured by their source node; hovered link goes to opacity 0.85.
- Font: system UI stack; numbers use tabular figures.

DIAGRAM RULES
- Three columns of nodes: Income sources → a single "Total income" node → spending categories plus an automatic "Savings" node.
- Savings = total income − total spending. If spending exceeds income, replace the Savings node with a red "Shortfall" node fed from the right side and show a red warning banner above the chart.
- Node height and link width are proportional to amount. Keep at least 6px gap between nodes. Labels show the name and the amount with a percentage of total income.
- Draw with inline SVG; compute the layout yourself (no chart library).

INTERACTIONS
- Editing any name, amount or colour updates the diagram live (debounce 150ms) with a 300ms ease-out transition of node positions and link widths.
- Hover a node or link: highlight it and its connected links, fade others to 15% opacity, and show a tooltip with name, amount, and share of income.
- Click a spending node to "pin" the highlight; click empty space to clear.
- Currency selector (₹, $, €, £) in the header changes symbols and number formatting via Intl.NumberFormat.
- "Load example" button fills a realistic sample budget; "Clear all" asks for confirmation.
- Drag a row's handle to reorder categories; the diagram order follows.

EDGE CASES
- Empty or zero amounts are ignored in the diagram but kept in the list (shown greyed).
- Negative numbers are rejected with an inline error under the field.
- Very small categories (<1% of income) get labels only on hover to avoid overlapping text.
- At least one income source must exist; disable its delete button when it is the last one.
- Long names truncate with an ellipsis and show in full in the tooltip.

RESPONSIVENESS & ACCESSIBILITY
- The SVG scales to the container width using viewBox; labels move inside nodes on narrow screens.
- All inputs have labels; colour swatches have text names for screen readers. Provide a visually hidden data table of all flows for screen readers.
- Keyboard: Tab through rows, Enter on a node to pin it.
- Respect prefers-reduced-motion by disabling transitions.

TECHNICAL
- One self-contained HTML file with inline CSS and vanilla JavaScript. No external libraries, fonts, or network requests.
- Save the budget in localStorage (wrapped in try/catch) and restore it on load.
```

[⬆ Back to top](#table-of-contents)

---

### 2. Habit Heatmap Calendar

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

[⬆ Back to top](#table-of-contents)

---

### 3. Paste-a-CSV Chart Studio

**Category:** Interactive Data Visualizations
**Core purpose:** Paste or drop a CSV and instantly explore it as a bar, line, area, or scatter chart.

```text
Build a "CSV Chart Studio" web widget where the user pastes or drops CSV data and immediately gets an interactive chart they can restyle and export.

LAYOUT
- Left panel (360px): a tall monospace textarea for CSV with placeholder sample text, a drag-and-drop zone ("Drop a .csv file here"), and a "Use sample data" link.
- Below the textarea: chart controls — Chart type (Bar, Line, Area, Scatter), X column dropdown, Y columns multi-select (checkboxes, up to 6), "Stack series" toggle (bar/area only), "Sort by" dropdown (None, X ascending, Y descending).
- Right: chart card with title (editable inline), the chart, and a legend. Under it, a small data preview table showing the first 8 parsed rows.
- Top-right of the chart card: "Download PNG" and "Download SVG" buttons.

VISUAL STYLE
- Editorial, neutral style: white card, thin #E5E7EB gridlines, axis labels #6B7280, 13px.
- Series palette (colour-blind friendly): #2563EB, #F59E0B, #10B981, #EF4444, #8B5CF6, #14B8A6.
- Dark mode with #111827 background and #374151 gridlines.

PARSING RULES
- Write a robust CSV parser that handles quoted fields, commas inside quotes, escaped double quotes, CRLF line endings, and tab-separated data (auto-detect comma vs tab vs semicolon).
- First row is the header. Detect column types: numeric (allow thousand separators and a leading currency symbol), date (ISO and DD/MM/YYYY), or text.
- Default X = first text or date column; default Y = all numeric columns (max 6).

INTERACTIONS
- Re-parse 250ms after typing stops; show a parse status line ("142 rows · 4 columns" or a red error with the line number).
- Hover the chart: a vertical crosshair (line/area) or bar highlight with a tooltip listing every series value at that X.
- Click a legend item to hide/show that series with a 250ms fade.
- Scatter mode: pick X and one Y; points show tooltips; add an optional linear trend line toggle that also displays the R² value.
- Changing chart type animates bars/points between states (300ms).

EDGE CASES
- Non-numeric values in a Y column are skipped and counted in a warning ("6 values skipped").
- More than 500 rows: for bar charts, show the first 50 categories with a note; line/area/scatter draw all points.
- Negative values: bars grow downward from a visible zero line; the axis always includes zero for bars.
- Empty input shows a friendly empty state over the chart area.
- Duplicate header names are made unique ("Sales", "Sales (2)").

RESPONSIVENESS & ACCESSIBILITY
- Under 900px, stack the panel above the chart; the chart keeps a 16:10 ratio.
- All controls labelled; the chart has role="img" with an aria-label summary ("Line chart of Revenue by Month, 12 points, max 48,200 in December").
- The data preview table is a real table for screen readers.

TECHNICAL
- One self-contained HTML file, vanilla JS, chart drawn as inline SVG computed by hand (nice axis ticks using a 1-2-5 step rule). PNG export via drawing the SVG onto a canvas.
- No external requests. Save the last CSV and settings in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 4. Time Zone Overlap Planner

**Category:** Interactive Data Visualizations
**Core purpose:** Find the best meeting hours across several cities by seeing working hours side by side.

```text
Build a "Time Zone Overlap Planner" web widget that lines up 24-hour timelines for several cities and highlights the hours when everyone is in working hours.

LAYOUT
- Header: title, a date picker (defaults to today), and a 12h/24h toggle.
- Main area: one horizontal row per city. Each row shows: city name, UTC offset ("UTC+5:30"), current local time (live), and a 24-cell hour strip.
- The rows are aligned so that each column is the same moment in time. A vertical "now" line crosses all rows.
- A highlighted "overlap band" spans all rows where every city is inside its working hours.
- Bottom: "Best slots" list showing up to 3 suggested meeting windows, e.g. "15:30–17:30 Bengaluru · 11:00–13:00 London · 06:00–08:00 New York".
- "+ Add city" search input with autocomplete.

VISUAL STYLE
- Each hour cell coloured by local time of day: night (00–06) deep indigo #1E2A5A, morning (06–09) soft blue #9CC3F5, working hours (default 09–18) bright #FFFFFF with a green top border, evening (18–22) amber #F4C38A, late (22–24) indigo.
- Overlap band: translucent green (#22C55E at 18%) with a solid green outline.
- The local hour number is printed small inside each cell.
- Rounded cards, 8px radius, clean sans-serif.

DATA
- Include a built-in list of at least 60 major cities with IANA time zone names (e.g. "Asia/Kolkata", "Europe/London", "America/New_York").
- Compute offsets with Intl.DateTimeFormat for the selected date so daylight saving time is always right. Never hard-code offsets.

INTERACTIONS
- Drag a city row's handle to reorder. The first row is the "home" city and sets the column order.
- Click a city's working-hours label to edit start and end hour (two dropdowns); the overlap recalculates live.
- Hover any column: a tooltip lists the local time in every city for that moment.
- Click a column to select a meeting start; shift+click to extend the selection; a "Copy times" button copies a plain-text summary for all cities.
- Remove a city with ×. Default cities on first load: Bengaluru, London, New York.
- The "now" line moves every minute.

EDGE CASES
- Half-hour and 45-minute offsets (India, Nepal) must align correctly: render the strip in 15-minute units under the hood.
- No overlap at all: show "No shared working hours" and suggest the slot with the most cities available.
- Dates where a city changes daylight saving time: show a small "DST change" badge on that row.
- Maximum 8 cities; disable "Add" with a tooltip when the limit is reached.
- Search with no match shows "No city found".

RESPONSIVENESS & ACCESSIBILITY
- On narrow screens, the hour strips scroll horizontally together (synchronised scroll) while city labels stay fixed on the left.
- Each cell has an aria-label ("London, 14:00, working hours"). The best-slot list is plain text and fully readable.
- Colour is backed by text: working hours cells also show a small dot.

TECHNICAL
- One self-contained HTML file, vanilla JS, no external requests or libraries.
- Save cities, working hours, and format choice in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 5. Spending Treemap Explorer

**Category:** Interactive Data Visualizations
**Core purpose:** Explore where money went with a zoomable treemap of categories and sub-categories.

```text
Build a "Spending Treemap Explorer" web widget that shows a month's expenses as a zoomable, nested treemap.

LAYOUT
- Header: month selector (prev/next arrows and month name), total spent (large), and a breadcrumb ("All › Food › Eating out").
- Main: a treemap filling a card with a 16:9 ratio on desktop and 1:1 on mobile.
- Right drawer (bottom sheet on mobile): "Add expense" form with Date, Amount, Category, Sub-category, Note, and a list of the 10 most recent expenses with delete buttons.

VISUAL STYLE
- Each top-level category has a distinct hue (Food #F97316, Transport #3B82F6, Shopping #EC4899, Bills #64748B, Health #10B981, Fun #8B5CF6, Other #A3A3A3). Sub-category tiles use lighter and darker tints of the parent hue.
- Tiles have 2px gaps, 6px radius, and a label in the top-left: name (semibold) and amount; percentage appears if the tile is large enough.
- Label text colour switches between white and near-black based on tile brightness to keep at least 4.5:1 contrast.

TREEMAP RULES
- Use the squarified treemap algorithm so tiles stay close to square.
- Level 1: categories. Clicking a category zooms in to show its sub-categories filling the whole area; clicking a sub-category shows individual expenses as tiles.
- Breadcrumb or Escape key zooms out one level.
- Hide labels on tiles smaller than 60×32px; show them on hover instead.

INTERACTIONS
- Zoom transitions animate tiles growing from their old rectangle to the new layout over 400ms.
- Hover a tile: lift with a shadow, tooltip with name, amount, share of parent, and number of expenses.
- Adding or deleting an expense re-lays out the treemap with animation.
- A "Compare to last month" toggle adds a small ▲/▼ badge with the % change on each category tile.
- Pre-fill with a realistic sample month on first load and an "Clear sample data" button.

EDGE CASES
- A month with no expenses shows an empty state with an "Add your first expense" button.
- A single category fills the whole area (still labelled).
- Amount must be > 0; show inline validation.
- New categories typed by the user get the next unused hue from an extended palette.
- Very many tiny expenses (>200 in one view) are grouped into an "Others" tile.

RESPONSIVENESS & ACCESSIBILITY
- Treemap recomputes on container resize (ResizeObserver).
- Every tile is focusable; Enter zooms in, Escape zooms out; aria-label reads "Food, ₹12,400, 31% of total".
- Provide a hidden list view of the same data for screen readers.

TECHNICAL
- One self-contained HTML file with inline CSS and vanilla JS; implement squarify yourself; draw with absolutely positioned divs or SVG.
- Store expenses in localStorage (try/catch). Currency formatting via Intl.NumberFormat with a currency selector.
```

[⬆ Back to top](#table-of-contents)

---

### 6. Life in Weeks Grid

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

[⬆ Back to top](#table-of-contents)

---

### 7. Skill Radar Comparator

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

[⬆ Back to top](#table-of-contents)

---

## 🧮 Calculators & Personal Finance

### 8. Compound Interest & SIP Growth Visualizer

**Category:** Calculators & Personal Finance
**Core purpose:** Show how a lump sum plus monthly investments grow over time, split into money invested and returns.

```text
Build a "Compound Interest & SIP Growth Visualizer" web widget that calculates and animates how investments grow with compounding.

LAYOUT
- Left control card with labelled sliders, each paired with an editable number field:
  - Starting amount (0 to 1,00,00,000; default 1,00,000)
  - Monthly investment (0 to 5,00,000; default 10,000)
  - Expected yearly return % (1 to 30; default 12, step 0.1)
  - Years (1 to 50; default 15)
  - Yearly step-up of monthly investment % (0 to 25; default 0)
  - Inflation % (0 to 12; default 6) with an "Adjust for inflation" toggle
- Right: three result cards (Total invested, Estimated returns, Final value) above a stacked area chart by year: bottom area = invested, top area = returns.
- Under the chart: a collapsible year-by-year table (Year, Invested to date, Value at year end, Returns).

VISUAL STYLE
- Premium fintech look. Background #F5F7FB, cards white, 16px radius.
- Invested area #93C5FD, returns area #2563EB, final value number in 36px bold.
- A donut chart next to the result cards shows invested vs returns share.
- Dark mode: background #0B1220, cards #121A2B.

CALCULATION RULES
- Monthly compounding: monthly rate r = (1 + yearly%)^(1/12) − 1.
- Monthly investment is added at the start of each month; step-up increases the monthly amount once at the start of each new year.
- Inflation-adjusted values divide by (1 + inflation)^years and the result cards show both "Nominal" and "In today's money" when the toggle is on.
- Format all money with Intl.NumberFormat; support a currency dropdown (INR with Indian lakh/crore grouping, USD, EUR, GBP). INR large values also show a short form ("₹1.2 Cr").

INTERACTIONS
- Any change recalculates instantly; result numbers count up/down smoothly (300ms); the chart morphs between states.
- Hover the chart: crosshair and tooltip with year, invested, value, and returns.
- "Compare scenario" button freezes the current result as a dashed line on the chart so the user can adjust sliders and compare; "Clear comparison" removes it.
- "Doubling time" chip shows the rule-of-72 estimate and the exact doubling time.

EDGE CASES
- Starting amount and monthly investment both 0: show an empty state ("Add an amount to see growth").
- Typed values outside slider ranges are clamped with a short message.
- Return of 0% must still work (no division by zero) and show a flat line.
- Very large results must not overflow the cards (use the short form and shrink font as needed).

RESPONSIVENESS & ACCESSIBILITY
- Under 900px, controls stack above results; sliders become full width with large 24px thumbs for touch.
- All sliders have accessible names and values; the chart has an aria-label summary; the table is a real table.
- Add a small note: "For learning only. Returns are not guaranteed."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG charts computed by hand, no network requests.
- Remember the last inputs in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 9. Loan EMI & Amortization Explorer

**Category:** Calculators & Personal Finance
**Core purpose:** Calculate monthly loan payments and see how prepayments cut interest and tenure.

```text
Build a "Loan EMI & Amortization Explorer" web widget for home, car, or personal loans.

LAYOUT
- Top tabs: Home loan, Car loan, Personal loan (each tab only changes default values).
- Input card: Loan amount, Interest rate % (yearly), Tenure (years or months toggle), Start month. Each has a slider plus number input.
- Prepayment section: "+ Add prepayment" rows with Month/Year and Amount, plus an option for a recurring yearly prepayment. A choice: "Reduce tenure" or "Reduce EMI".
- Results: EMI (large), Total interest, Total payment, Loan end date. When prepayments exist, show "You save ₹X interest and Y months" in a green banner.
- Charts: a donut (principal vs interest) and a line/area chart of outstanding balance over time (with and without prepayments as two lines).
- Collapsible amortization table grouped by year; each year row expands to 12 monthly rows (EMI, Principal, Interest, Prepayment, Balance).

VISUAL STYLE
- Trustworthy banking style: navy #1E3A8A headings, teal accent #0D9488, white cards on #F1F5F9.
- Principal in #0D9488, interest in #F59E0B.
- Tables have zebra rows and sticky headers.

CALCULATION RULES
- EMI = P × r × (1+r)^n / ((1+r)^n − 1), with r = yearly rate / 12 / 100.
- Each month: interest = balance × r; principal = EMI − interest; subtract prepayments after the EMI that month.
- "Reduce tenure" keeps EMI and ends early; "Reduce EMI" keeps the end date and recalculates EMI after each prepayment.
- Final month pays only the remaining balance (no negative balance).

INTERACTIONS
- Live recalculation on every change with animated number transitions.
- Hover the balance chart for a tooltip with month, balance, and interest paid so far.
- "Download CSV" exports the full monthly schedule.
- "Affordability check": enter monthly take-home income; show EMI as a % of income with a colour-coded bar (green < 35%, amber 35–50%, red > 50%).

EDGE CASES
- 0% interest: EMI = principal / months.
- Prepayment larger than the remaining balance closes the loan that month and caps the amount.
- Prepayment dated after the loan ends is flagged and ignored.
- Invalid inputs (empty, negative, tenure 0) show inline errors and keep the last valid results visible but greyed.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: inputs, results, charts, and table stack; the table scrolls horizontally with the first column fixed.
- All inputs labelled; charts have text summaries; the table uses proper th/scope.
- Add a footnote that results are estimates and banks may round differently.

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, SVG charts drawn by hand, Intl.NumberFormat with currency selector (INR default with lakh grouping).
- Persist inputs and prepayments in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 10. Credit Card Cashback Optimizer

**Category:** Calculators & Personal Finance
**Core purpose:** Tell the user which of their cards to use for each spending type to earn the most cashback.

```text
Build a "Credit Card Cashback Optimizer" web widget that recommends the best card for each spending category based on rules the user enters.

LAYOUT
- Section 1 "My cards": card tiles styled like mini credit cards (gradient background, card nickname, last 4 digits optional label). "+ Add card" opens an editor.
- Card editor fields: Nickname, colour gradient (6 presets), and a list of reward rules. Each rule: Category (dropdown + custom), Reward % or points per ₹100, Monthly cap on reward (optional), Minimum transaction (optional), Excluded (checkbox).
- Section 2 "My monthly spending": rows of Category + monthly amount.
- Section 3 "Best card for each category": result table with Category, Best card (mini card chip), Reward rate, Monthly reward, and "Runner-up".
- Summary bar: "Estimated monthly reward ₹1,840 · Yearly ₹22,080" and a comparison to "If you used only <best single card>".
- A quick "Which card now?" lookup: choose a category and amount → big answer chip with the card name and expected reward.

VISUAL STYLE
- Sleek dark theme by default (#0E0F13 background, #1A1C23 cards) with vivid card gradients; light theme supported.
- Reward numbers in mint green #34D399.
- Card tiles have a subtle shine gradient and 14px radius, 85.6:54 aspect ratio.

OPTIMIZATION RULES
- For each category, compute each card's reward = min(amount × rate, remaining monthly cap for that rule).
- Caps are shared per rule; when a cap is reached, overflow spend in that category should go to the next best card (split the category across cards and show the split, e.g. "First ₹10,000 on Card A, rest on Card B").
- Convert points to money with a per-card "value of 1 point" field.
- Excluded categories give 0 on that card.

INTERACTIONS
- Everything recalculates live. Changing a rule highlights affected result rows briefly (yellow flash 600ms).
- Drag cards to reorder (used as tie-breaker priority).
- "Load example" fills two sample cards with realistic rules and a sample monthly spend.
- Export/Import setup as JSON.

EDGE CASES
- No cards: empty state with an "Add your first card" call to action.
- Category with no matching rule on any card uses each card's "All other spends" base rate (a required field per card, default 1%).
- Ties: show both cards and use priority order.
- Never ask for or store full card numbers, CVV, or expiry; the "last 4" label is optional text only, with a visible note saying so.

RESPONSIVENESS & ACCESSIBILITY
- Card tiles scroll horizontally on mobile; tables become stacked cards under 640px.
- All form fields labelled; result chips have text, not colour only.

TECHNICAL
- One self-contained HTML file with inline CSS and vanilla JS. No network requests.
- Save cards, rules, and spending in localStorage (try/catch). Add a footnote: "Check your card's current terms; rules change often."
```

[⬆ Back to top](#table-of-contents)

---

### 11. Bill Splitter & Tip Calculator

**Category:** Calculators & Personal Finance
**Core purpose:** Split a restaurant or trip bill fairly, item by item, including tax, tip, and who paid.

```text
Build a "Bill Splitter & Tip Calculator" web widget that splits a shared bill item by item and shows who owes whom.

LAYOUT
- Step bar at the top: 1 People → 2 Items → 3 Tax & Tip → 4 Settle up. All steps are on one scrolling page; the bar highlights the section in view.
- People: chips with an avatar circle (initials, auto colour) and name; "+ Add person" input (Enter to add).
- Items: rows with Item name, Price, Quantity, and a row of people chips to toggle who shared it (default: everyone). A "Split unevenly" option per item lets the user enter shares (e.g. 2:1).
- Tax & Tip: tax as % or fixed amount, service charge %, tip with quick buttons (0%, 5%, 10%, 15%, 20%, custom), and a "Round up each person to nearest 10" toggle.
- Settle up: "Who paid?" (one or more payers with amounts), then a per-person breakdown card (items subtotal, tax share, tip share, total) and a "Payments" list with the minimum number of transfers ("Riya pays Arjun ₹420").

VISUAL STYLE
- Friendly, playful look. Background #FFF8F0, cards white with 20px radius, accent coral #FF6B4A, secondary teal #1FA39A.
- Big rounded buttons, 16px base font, totals in 28px bold.
- Dark mode supported.

CALCULATION RULES
- Tax and tip are shared in proportion to each person's item subtotal (option to split tip equally instead).
- Work in paise/cents (integers) to avoid floating point errors; distribute leftover cents to the people with the largest fractional parts so totals always add up exactly to the bill total.
- Settle-up uses a greedy debtor/creditor matching to minimise the number of transfers.

INTERACTIONS
- Totals update live with a small number animation.
- Tapping a person chip on an item toggles them, with a quick scale animation.
- "Share summary" copies a clean plain-text summary to the clipboard and shows a "Copied" toast.
- "New bill" resets after confirmation; the last 5 bills are kept in a "History" drawer.

EDGE CASES
- An item with nobody selected is flagged red and excluded from totals until fixed.
- Removing a person who is assigned to items asks to confirm and reassigns those items to the remaining sharers.
- Payers' amounts that do not add up to the bill total show the difference clearly ("₹50 not accounted for").
- Single person: show their total and skip settle-up.

RESPONSIVENESS & ACCESSIBILITY
- Designed mobile-first for use at the table: one column, large tap targets (44px min). On desktop, show people and settle-up side by side.
- Chips are toggle buttons with aria-pressed; all inputs labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, Intl.NumberFormat with a currency selector.
- Persist the current bill and history in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 12. Visual Unit Converter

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

[⬆ Back to top](#table-of-contents)

---

### 13. FIRE Runway Calculator

**Category:** Calculators & Personal Finance
**Core purpose:** Estimate when savings could cover living costs ("financial independence") and how long the money lasts.

```text
Build a "FIRE Runway Calculator" web widget that estimates the age at which someone could reach financial independence and shows how long their money would last after.

LAYOUT
- Input card with grouped fields:
  - You: Current age, Target retirement age (optional), Life expectancy (default 85).
  - Money: Current investments, Monthly savings, Yearly savings increase %.
  - Spending: Current monthly expenses, Expected spending change after retirement %.
  - Assumptions: Return before retirement %, Return after retirement %, Inflation %, Safe withdrawal rate % (default 4).
- Result hero: "You could reach FI at age 47" with the FI number ("₹4.2 Cr needed") and a progress ring for "% of FI number reached today".
- Main chart: portfolio value by age from today to life expectancy. Shade the accumulation phase blue and the withdrawal phase orange; draw a horizontal dashed line for the FI number; mark the FI age with a labelled dot.
- "What if" panel with 3 quick sliders: Save more per month, Retire earlier/later, Spend less; the chart updates live and a delta chip shows "FI 3 years sooner".

VISUAL STYLE
- Calm, optimistic palette: sky gradient header (#E0F2FE → #FFFFFF), deep blue #1D4ED8 for growth, sunset orange #F97316 for withdrawals.
- Big friendly numbers; rounded 16px cards; soft shadows.

CALCULATION RULES
- Work year by year with real (inflation-adjusted) returns: real = (1+nominal)/(1+inflation) − 1, and say on screen that all values are in today's money.
- FI number = yearly expenses after retirement / withdrawal rate.
- FI age = first age where portfolio ≥ FI number (or the target retirement age if given).
- After retirement: portfolio grows at the post-retirement real return and yearly spending is withdrawn. If it hits zero before life expectancy, show "Money runs out at age X" in red.

INTERACTIONS
- Live recalculation with smooth chart morphing.
- Hover chart: age, portfolio value, and yearly withdrawal.
- "Save scenario" stores up to 3 named scenarios shown as thin lines for comparison.

EDGE CASES
- Already financially independent: celebrate with a "You've reached FI" state and show how long the money lasts.
- FI never reached before life expectancy: message plus the monthly savings needed to reach FI by the target age.
- Withdrawal rate of 0 or negative return assumptions handled without errors.
- Validate ages (current < retirement < life expectancy).

RESPONSIVENESS & ACCESSIBILITY
- Stacks into one column on mobile; the chart keeps a readable height (min 260px).
- Labels on all inputs, chart text summary, and a clear note: "This is an estimate for learning, not financial advice."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG chart by hand, Intl.NumberFormat with currency selector.
- Persist inputs and scenarios in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 14. Rent vs Buy Comparator

**Category:** Calculators & Personal Finance
**Core purpose:** Compare the long-term cost of renting versus buying a home, year by year.

```text
Build a "Rent vs Buy Comparator" web widget that compares net worth over time if you rent (and invest the difference) versus buy a home.

LAYOUT
- Two input columns side by side: "Buying" and "Renting".
  - Buying: Home price, Down payment %, Loan rate %, Loan tenure, Registration/stamp duty %, Yearly maintenance %, Property tax per year, Home price growth %.
  - Renting: Monthly rent, Yearly rent increase %, Security deposit (months), Investment return % on money not spent on the house.
- Shared: Years to compare (1–30), Inflation %.
- Verdict banner: "Buying comes out ahead after 11 years" or "Renting stays ahead for all 20 years", with the break-even year.
- Chart: two lines of net worth by year (Buy: home value − loan balance − costs paid; Rent: invested portfolio), with the break-even point marked.
- Breakdown table: total paid for each option and final net worth.

VISUAL STYLE
- Split-colour identity: Buy = warm terracotta #C2410C, Rent = cool blue #0369A1. Each input column has a 4px top border in its colour.
- Neutral warm background #FAF7F2.

CALCULATION RULES
- Buying: upfront = down payment + stamp duty; monthly = EMI + maintenance/12 + tax/12. Home value grows yearly.
- Renting: upfront = deposit (returned at the end). The renter invests the buyer's upfront cash at the start and, each month, the difference between the buyer's monthly cost and rent (if positive). If rent is higher than the buyer's monthly cost, the renter withdraws from investments.
- Net worth Buy = home value − loan balance. Net worth Rent = portfolio + deposit.

INTERACTIONS
- Live recalculation; animated lines.
- Hover chart for both net worth values and the difference for that year.
- "Sensitivity" mini-grid: break-even year for home growth % (rows: 3, 5, 7) × rent increase % (columns: 3, 5, 8), cells coloured green (buy wins early) to red (late/never).

EDGE CASES
- Down payment 100%: no loan, no EMI.
- No break-even within the chosen years: say so clearly.
- Inputs that make no sense (tenure 0, negative price) show inline errors.

RESPONSIVENESS & ACCESSIBILITY
- Under 860px the two input columns become two tabs (Buying | Renting) above the results.
- All inputs labelled, chart summarised in text, sensitivity table readable as a real table.
- Footnote: "Simplified model. Taxes and other costs vary."

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, SVG chart by hand, currency selector with INR default.
- Save inputs in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

## 💪 Health & Fitness

### 15. Daily Calorie & Macro Planner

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

[⬆ Back to top](#table-of-contents)

---

### 16. HIIT Interval Timer

**Category:** Health & Fitness
**Core purpose:** A full-screen workout timer for work/rest intervals with rounds, sounds, and a clear visual countdown.

```text
Build a "HIIT Interval Timer" web widget for workouts with work and rest intervals.

LAYOUT
- Setup screen: preset cards (Tabata 20/10 × 8, EMOM 60s × 10, Custom) and fields for Prepare time, Work time, Rest time, Rounds, Sets, and Rest between sets. Optional list of exercise names per round (e.g. "Burpees, Squats, Push-ups") that cycles.
- Timer screen (fills the viewport): a huge countdown (mm:ss) in the centre inside a circular progress ring, the current phase label (PREPARE / WORK / REST) above it, the current exercise name below, and "Round 3/8 · Set 1/2" at the bottom.
- Controls: Pause/Resume (big, centre bottom), Skip forward, Back, Stop (asks to confirm), and a mute toggle.
- A thin timeline bar along the very bottom shows all intervals as coloured segments with a moving marker.

VISUAL STYLE
- The whole background colour changes by phase so it is visible from across the room: Prepare = #F59E0B (amber), Work = #DC2626 (red), Rest = #16A34A (green), Done = #2563EB (blue). Text is white with strong contrast.
- Countdown digits use a heavy, tabular font (system UI, weight 800) at clamp(96px, 30vw, 280px).
- Ring stroke 12px, rounded caps, animates smoothly every frame.

TIMING RULES
- Use performance.now() and requestAnimationFrame for drift-free timing; derive remaining time from timestamps, never by counting ticks.
- Keep timing correct if the tab is in the background (recompute on visibilitychange).
- Beep (Web Audio API oscillator) at 3, 2, 1 seconds before each phase change and a longer tone when a phase starts; a triple tone when finished.
- Use the Screen Wake Lock API while running (if supported) so the screen stays on.

INTERACTIONS
- Space = pause/resume, Right arrow = skip, Left arrow = back, M = mute, Esc = stop.
- Tapping anywhere on the timer screen (except buttons) toggles pause.
- Finished screen shows total workout time, rounds done, and a "Repeat" button.
- Custom setups can be saved as named presets.

EDGE CASES
- Rest time 0 skips rest phases cleanly.
- Values must be ≥ 1 second (work) and ≥ 0 (rest); validate inline.
- Pausing and resuming must not lose or add time.
- Show the total workout length on the setup screen before starting.

RESPONSIVENESS & ACCESSIBILITY
- Works in portrait and landscape; in landscape the ring sits left and labels right.
- Phase changes are announced via aria-live; all buttons have labels; respect prefers-reduced-motion (no pulsing, ring still updates).

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, Web Audio for sounds (no audio files), no network requests.
- Save presets in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 17. Water Intake Tracker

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

[⬆ Back to top](#table-of-contents)

---

### 18. 1RM & Plate Loader Calculator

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

[⬆ Back to top](#table-of-contents)

---

### 19. Breathing Pacer

**Category:** Health & Fitness
**Core purpose:** Guide calm breathing with an expanding and shrinking shape and simple patterns like box breathing.

```text
Build a "Breathing Pacer" web widget that guides the user through breathing patterns with a smooth expanding and contracting circle.

LAYOUT
- Centre: a large soft circle that grows on inhale, holds, and shrinks on exhale. Inside the circle: the current instruction ("Breathe in", "Hold", "Breathe out") and a seconds countdown.
- Above: pattern selector chips — Box (4-4-4-4), 4-7-8, Relax (4-0-6-0), Custom.
- Below: session length selector (1, 3, 5, 10 minutes), a Start/Pause button, and a progress line showing time left.
- Custom editor (when selected): four number steppers for Inhale, Hold, Exhale, Hold (0–10 s each).

VISUAL STYLE
- Very calm and minimal. Full-page gradient background that slowly shifts between #DCEBFF and #E9E1FF.
- Circle: radial gradient #A5B4FC → #818CF8 with a soft glow ring; a thin outer guide ring shows the maximum size.
- Text in a rounded font stack, large and light (weight 300).
- Dark mode: deep navy #0B1026 background with a softly glowing circle.

BEHAVIOUR
- Inhale: scale from 0.55 to 1.0 with an ease-in-out curve over the inhale seconds. Holds: stay still with a gentle shimmer. Exhale: scale back down.
- Optional soft chime at each phase change (Web Audio sine tone, low volume), off by default with a sound toggle.
- Optional vibration on phase change (navigator.vibrate) on supported phones.
- When the session ends, the circle settles and shows "Well done · 5 minutes · 30 breaths".
- Timing is based on timestamps (performance.now) so it never drifts.

INTERACTIONS
- Space toggles start/pause; Esc stops.
- Changing pattern mid-session asks whether to restart.
- Keep the screen awake with the Wake Lock API while a session runs (if supported).

EDGE CASES
- Custom pattern with all zeros is not allowed; inhale and exhale must be at least 2 seconds.
- Holds of 0 seconds are skipped smoothly.
- If prefers-reduced-motion is set, replace scaling with a slow fill of a progress ring and keep the text guidance.

RESPONSIVENESS & ACCESSIBILITY
- The circle sizes to min(70vw, 60vh); works in portrait and landscape.
- Phase text is announced with aria-live="assertive" only at phase changes. Buttons are clearly labelled.
- Add a small note: "Stop if you feel dizzy."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS (CSS transforms driven by JS timing), no external requests.
- Save the chosen pattern, custom values, and sound setting in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 20. Sleep Cycle Calculator

**Category:** Health & Fitness
**Core purpose:** Suggest bedtimes or wake-up times that line up with full 90-minute sleep cycles.

```text
Build a "Sleep Cycle Calculator" web widget that suggests bedtimes or wake-up times based on 90-minute sleep cycles.

LAYOUT
- Mode switch at the top: "I want to wake up at…" / "I'm going to bed at…" / "I'm going to bed now".
- A large time picker (hour and minute wheels or two dropdowns, 12h/24h toggle).
- Setting: "Time to fall asleep" slider (0–45 min, default 15).
- Results: 4–6 suggestion cards in a row, each showing a time, the number of cycles, and total sleep hours ("10:45 PM · 6 cycles · 9 h"). The recommended range (5–6 cycles) is highlighted with a "Best" badge.
- A horizontal night timeline under the cards shows sleep cycles as repeating wave shapes from bedtime to wake time for the selected card.

VISUAL STYLE
- Night theme: background gradient #0B1028 → #1B2250 with a subtle star field (small dots, slow twinkle).
- Cards: frosted glass (rgba(255,255,255,0.08), backdrop blur 12px), 16px radius, white text.
- Accent moon yellow #FDE68A for the "Best" badge and selection outline.
- Large, light time digits.

RULES
- Wake-up mode: bedtime = wake time − (cycles × 90 min) − fall-asleep time, for cycles 6, 5, 4, 3.
- Bedtime mode: wake time = bedtime + fall-asleep time + cycles × 90 min, for cycles 3 to 6.
- Handle crossing midnight correctly and show "(next day)" where needed.
- "Bed now" uses the current local time and updates every minute.

INTERACTIONS
- Selecting a card animates the timeline to that night.
- "Set reminder" copies a text line ("Bedtime 10:45 PM for 6 cycles") to the clipboard with a toast.
- Keyboard: arrow keys change the time picker; Enter selects a card.

EDGE CASES
- Fall-asleep time of 0 works.
- 12h/24h toggle never changes the underlying time.
- Note under results: "Cycle length varies from person to person; 90 minutes is an average."

RESPONSIVENESS & ACCESSIBILITY
- Cards wrap into a 2-column grid on mobile; the timeline scrolls horizontally if needed.
- All controls labelled; cards are buttons with aria-pressed; the star animation stops with prefers-reduced-motion.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Remember mode, time, and settings in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

## ✅ Productivity Tools

### 21. Pomodoro Focus Timer with Task Queue

**Category:** Productivity Tools
**Core purpose:** Work in focused 25-minute blocks, track which task each block went to, and see daily focus stats.

```text
Build a "Pomodoro Focus Timer with Task Queue" web widget.

LAYOUT
- Centre: a large circular timer (mm:ss) inside a progress ring, with the mode above it: Focus, Short break, Long break. Three mode tabs let the user switch manually.
- Under the timer: Start/Pause (primary), Reset, and Skip buttons.
- Right panel (below on mobile): "Task queue" list. Each task has a checkbox, title, estimated pomodoros (1–8, shown as small tomato dots), and completed pomodoros (filled dots). The top unchecked task is the "current task" and is shown under the timer ("Now: Write report").
- Footer stats: today's focus minutes, pomodoros done, and a 7-day mini bar chart.
- Settings drawer: focus length (default 25), short break (5), long break (15), long break every N pomodoros (4), auto-start breaks, auto-start focus, sound on/off.

VISUAL STYLE
- Background colour shifts by mode: Focus #BA4949 (warm red), Short break #38858A (teal), Long break #397097 (blue). Content sits on slightly lighter translucent cards (rgba(255,255,255,0.1)) with white text.
- Big bold digits (clamp(64px, 18vw, 120px)), rounded 12px buttons, primary button white with coloured text.
- Background colour transition 800ms.

BEHAVIOUR
- Drift-free timing based on timestamps; correct after the tab was hidden.
- The browser tab title shows the remaining time and mode ("12:04 · Focus").
- At the end of a focus block: play a soft bell (Web Audio), add a completed pomodoro to the current task, and move to a short or long break.
- Optional desktop notification when a block ends (ask for permission only when the user turns it on).

INTERACTIONS
- Add tasks with Enter; drag to reorder; double-click to rename; delete with ×; "Clear finished" button.
- Keyboard: Space start/pause, R reset, S skip, N focus the new task field.
- Clicking a task makes it the current task.

EDGE CASES
- Skipping a focus block does not count it as completed.
- Changing settings while running applies from the next block (show a small note).
- No tasks: the timer still works; "Now:" line reads "No task selected".
- Day rollover at local midnight resets today's stats and keeps history (last 30 days).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: one column, task list under the timer; buttons at least 44px tall.
- Mode changes announced with aria-live; all controls labelled; respect prefers-reduced-motion (no colour fade, instant switch).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist tasks, settings, and history in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 22. Drag-and-Drop Kanban Board

**Category:** Productivity Tools
**Core purpose:** A personal Kanban board with draggable cards, labels, due dates, and work-in-progress limits.

```text
Build a "Drag-and-Drop Kanban Board" web widget for personal task management.

LAYOUT
- Top bar: board title (editable), search box, label filter chips, and "+ Column" button.
- Default columns: Backlog, To do, In progress (WIP limit 3), Done. Each column header shows the name, card count, optional WIP limit ("2/3"), and a ⋯ menu (rename, set WIP limit, delete column).
- Cards show title, coloured label chips, due date badge, a checklist progress mini bar ("2/5"), and a priority marker (Low/Medium/High as 1–3 small bars).
- "+ Add card" at the bottom of each column opens an inline input (Enter to save, Esc to cancel).
- Clicking a card opens a side panel (modal on mobile) with title, description (plain textarea), labels, due date, priority, and checklist items.

VISUAL STYLE
- Soft, modern style like a design tool: background #F3F4F6, columns #EBECF0 with 12px radius, cards white with 8px radius and shadow 0 1px 2px rgba(0,0,0,0.08).
- Labels: 6 preset colours (red, orange, yellow, green, blue, purple) as 6px-tall pill bars with names on hover; editable label names.
- Due badges: grey normally, amber when due within 2 days, red when overdue, green when the card is in Done.
- Dark mode supported.

DRAG AND DROP
- Implement with Pointer Events (not the HTML5 drag API) so it works with mouse and touch.
- While dragging: the card lifts (scale 1.03, rotate 2°, bigger shadow), a placeholder of the same height shows the drop position, and columns auto-scroll near edges.
- Dropping into a column above its WIP limit is allowed but the header turns red with a warning icon.
- Columns can be reordered by dragging their header.

INTERACTIONS
- Search filters cards live by title and description; non-matching cards fade to 30%.
- Keyboard support: focus a card, press Space to pick it up, arrow keys to move between positions and columns, Space to drop, Esc to cancel. Announce moves via aria-live.
- Undo the last move or delete with Ctrl/Cmd+Z (keep a history of 20 actions).
- Export/Import the board as JSON.

EDGE CASES
- Deleting a column with cards asks to confirm and offers to move the cards to another column.
- Empty columns show a dashed drop zone.
- Very long titles wrap to 3 lines then ellipsis.
- At least one column must always exist.

RESPONSIVENESS & ACCESSIBILITY
- Desktop: columns side by side with horizontal scroll. Mobile: one column at a time with swipeable tabs for columns; long-press to drag.
- All buttons labelled; focus rings visible; colour badges also carry text.

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, no external libraries.
- Persist the board in localStorage (try/catch) after every change.
```

[⬆ Back to top](#table-of-contents)

---

### 23. Eisenhower Priority Matrix

**Category:** Productivity Tools
**Core purpose:** Sort tasks into Do, Schedule, Delegate, and Delete by dragging them across a 2×2 grid.

```text
Build an "Eisenhower Priority Matrix" web widget: a 2×2 grid where tasks are sorted by urgency and importance.

LAYOUT
- An input bar at the top: "Add a task…" field plus Enter. New tasks land in an "Unsorted" tray above the grid.
- The grid: four equal quadrants with axis labels — top "Urgent / Not urgent", left "Important / Not important".
  - Q1 Do now (urgent + important)
  - Q2 Schedule (not urgent + important)
  - Q3 Delegate (urgent + not important)
  - Q4 Drop (not urgent + not important)
- Each quadrant header shows the name, a one-line hint, and a count.
- Tasks are small cards with a checkbox, title, and optional date (Q2) or person (Q3) field shown when the card is in that quadrant.
- Footer: "Focus today" summary listing Q1 tasks, and a "Clear completed" button.

VISUAL STYLE
- Each quadrant has its own soft tint and matching border: Q1 #FEE2E2 / #DC2626, Q2 #DBEAFE / #2563EB, Q3 #FEF3C7 / #D97706, Q4 #F3F4F6 / #6B7280.
- Cards white, 8px radius, small shadow. Completed tasks show a strike-through and fade to 50%.
- Clean sans-serif, 15px base.

INTERACTIONS
- Drag cards between the tray and quadrants (Pointer Events, works on touch). Drop target highlights with a thicker border.
- Quick keys when a card is focused: 1–4 move it to that quadrant; Delete removes; Enter toggles done.
- A gentle warning banner if Q1 has more than 5 open tasks: "That's a lot of urgent work — can any move to Schedule?"
- Q4 has a "Delete all in Drop" button with confirmation.
- Double-click to rename a task.

EDGE CASES
- Empty quadrants show a faint example placeholder ("e.g. Reply to manager's email").
- Duplicate task names are allowed.
- Very long task lists in one quadrant scroll inside that quadrant (max height), not the whole page.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: quadrants stack in order Q1–Q4 as full-width sections; each card gets a "Move to…" menu as an alternative to dragging.
- All cards focusable; moves announced via aria-live; quadrant regions have landmarks and labels.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist tasks in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 24. Meeting Cost Ticker

**Category:** Productivity Tools
**Core purpose:** Show the live cost of a meeting as it runs, based on attendees and their pay.

```text
Build a "Meeting Cost Ticker" web widget that shows, in real time, how much a meeting is costing.

LAYOUT
- Setup panel: list of attendee groups, each with Role name, Number of people, and Yearly salary (or Hourly rate toggle). Default groups: Engineers ×4, Manager ×1, Designer ×1. Currency selector.
- Big ticker display: the running cost in huge digits ("₹3,482.15"), elapsed time under it ("00:23:41"), and the cost per minute.
- Controls: Start, Pause, Reset.
- Fun comparisons under the ticker that change as the cost grows, e.g. "= 58 cups of coffee", "= 1 new phone", using a built-in list of items with prices that the user can edit.
- An optional "Agenda" checklist on the side; ticking items shows the cost at the moment each item was finished.

VISUAL STYLE
- Bold, slightly cheeky style: dark background #0A0A0A, ticker digits in bright green #22C55E using a monospace font, like a stock ticker.
- The digits roll smoothly (odometer effect) as values change.
- As cost crosses thresholds (set by user, default 5,000 and 10,000), the digits turn amber, then red, with a short pulse.

RULES
- Hourly rate from salary = salary / (working hours per year; default 2,080, editable).
- Cost per second = sum over groups of people × hourly rate / 3600.
- Timing is based on timestamps, not intervals, so it stays accurate when the tab is hidden.

INTERACTIONS
- Space toggles start/pause.
- "Copy summary" copies "Meeting: 47 min · 6 people · cost ₹6,920" to the clipboard.
- A "Presentation mode" button hides the setup and shows only the ticker full screen.

EDGE CASES
- No attendees: Start is disabled with a hint.
- Salary fields accept large numbers with separators; negative values rejected.
- Display caps at 2 decimals; long running meetings (8+ hours) still format correctly.

RESPONSIVENESS & ACCESSIBILITY
- Ticker font scales with viewport (clamp(48px, 14vw, 160px)).
- Values announced at most once per minute via aria-live (not every tick). Respect prefers-reduced-motion (no rolling digits, plain updates).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save attendee setup and comparison items in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 25. Habit Streak Tracker

**Category:** Productivity Tools
**Core purpose:** Tick off daily habits, keep streaks alive, and see a week-at-a-glance grid.

```text
Build a "Habit Streak Tracker" web widget for building daily habits.

LAYOUT
- Header: today's date and a progress ring showing "3 of 5 habits done today".
- Main: a list of habit rows. Each row: an emoji/icon picker, habit name, current streak with a flame icon ("🔥 12"), and 7 circles for the current week (Mon–Sun). Today's circle is larger.
- "+ New habit" button opens a form: name, icon (choose from 24 built-in emoji), colour, and schedule (every day, or chosen weekdays, or X times per week).
- A detail view when clicking a habit name: monthly calendar with done days filled, longest streak, completion rate, and an edit/delete area.

VISUAL STYLE
- Warm, motivating style: background #FFFBF5, rows as white cards with 14px radius.
- Each habit uses its own colour to fill completed circles; incomplete circles are outlined; days not scheduled show a small dash.
- Completing a habit plays a small pop animation and the flame wiggles when the streak increases.
- Dark mode supported.

STREAK RULES
- Daily habits: streak = consecutive scheduled days done, counting back from today (today may still be pending without breaking the streak).
- Weekday habits: unscheduled days are skipped (they do not break the streak).
- X-times-per-week habits: streak counts consecutive weeks that met the target; the row shows "2/3 this week".

INTERACTIONS
- Tap any circle in the current week to toggle done (past days included, future days disabled).
- Drag rows to reorder.
- "All done today!" celebration (confetti, 1.2s) when every habit scheduled for today is done.
- Archive a habit (hides it but keeps history) or delete permanently with confirmation.

EDGE CASES
- No habits: empty state with 3 suggested habits to add in one tap (Drink water, Read 10 pages, Walk 20 minutes).
- Date logic uses the local calendar date; changing day while the page is open refreshes the view.
- Editing a habit's schedule recalculates streaks from history.

RESPONSIVENESS & ACCESSIBILITY
- Mobile-first one column; on wide screens, the detail view opens beside the list.
- Circles are buttons with labels ("Read 10 pages, Wednesday, done"). Streak changes announced politely.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist habits and history in localStorage (try/catch); keep at least 1 year of history.
```

[⬆ Back to top](#table-of-contents)

---

### 26. Markdown Notes Scratchpad

**Category:** Productivity Tools
**Core purpose:** A fast notes app with live Markdown preview, multiple notes, and search.

```text
Build a "Markdown Notes Scratchpad" web widget: a lightweight notes app with live preview.

LAYOUT
- Three panes on desktop: left sidebar (note list), middle editor, right live preview. A toggle switches between Split, Editor only, and Preview only.
- Sidebar: search box, "+ New note" button, and notes sorted by last edited, each showing title (first heading or first line), a two-line snippet, and relative time ("5 min ago"). Pinned notes appear at the top.
- Editor toolbar: Bold, Italic, Heading, Link, Bullet list, Numbered list, Checkbox, Code, Quote; plus word and character count on the right.

VISUAL STYLE
- Clean writing app style. Light: background #FFFFFF, sidebar #F7F7F5, text #1F2328. Dark: #0D1117 / #161B22 / #E6EDF3.
- Editor uses a monospace font at 15px with 1.6 line height; preview uses a readable serif or system sans at 16px with max width 70ch.
- Subtle active-note highlight and smooth pane transitions.

MARKDOWN SUPPORT (write the parser yourself)
- Headings (#–###), bold, italic, strikethrough, inline code, fenced code blocks, links, bullet and numbered lists (one level of nesting), task lists with clickable checkboxes in the preview (clicking updates the source), block quotes, horizontal rules, and simple tables.
- Escape all HTML in the source before rendering to prevent script injection; only allow http/https/mailto links and open them in a new tab with rel="noopener".

INTERACTIONS
- Preview updates as you type (debounced 100ms); editor and preview scroll positions stay in sync.
- Keyboard shortcuts: Ctrl/Cmd+B bold, +I italic, +K link, +N new note, +F focus search, Tab indents lists.
- Search filters notes by title and content and highlights matches in the list.
- Pin/unpin, duplicate, delete (with a 5-second "Undo" toast), and export the current note as a .md file download.

EDGE CASES
- Empty note shows a placeholder ("Start typing… Markdown is supported").
- Deleting the last note creates a fresh empty note.
- Very large notes (100k characters) must stay responsive.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: sidebar becomes a slide-in drawer; Split mode is replaced by an Edit/Preview toggle.
- Toolbar buttons have labels and tooltips; the preview is a proper article region.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external libraries or requests.
- Autosave notes to localStorage (try/catch) 500ms after typing stops; show a small "Saved" indicator.
```

[⬆ Back to top](#table-of-contents)

---

### 27. Weighted Decision Matrix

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

[⬆ Back to top](#table-of-contents)

---

## 🔬 Simulations & Science

### 28. Solar System Orbit Simulator

**Category:** Simulations & Science
**Core purpose:** Watch the planets orbit the Sun at adjustable speed, with real relative periods and planet facts.

```text
Build a "Solar System Orbit Simulator" web widget: an animated top-down view of the eight planets orbiting the Sun.

LAYOUT
- Full-width canvas as the main area.
- Floating control bar at the bottom: Play/Pause, speed slider (1 day/second to 1 year/second, logarithmic), a date display showing the simulated date, and a "Today" button.
- Toggles (top-right panel): Show orbits, Show labels, True scale distances (off = compressed so all planets fit), Show trails.
- Click a planet → an info card slides in from the right: name, distance from the Sun (AU), orbital period, diameter, number of moons, and a one-line fact.

VISUAL STYLE
- Deep space background #05060F with a static field of ~400 stars of varying size and brightness (drawn once to an offscreen canvas).
- Sun: radial gradient yellow-white core to orange glow.
- Planets as circles with simple shading (radial gradient) in their known colours (Mercury grey, Venus pale yellow, Earth blue with green, Mars red-orange, Jupiter tan bands, Saturn gold with a ring ellipse, Uranus pale cyan, Neptune deep blue).
- Orbits as thin rgba(255,255,255,0.12) circles; labels in small caps.

PHYSICS & DATA
- Use real orbital periods (days) and semi-major axes (AU) for the eight planets; circular orbits are fine. Use real mean longitudes at the J2000 epoch so planet positions for "Today" are roughly correct.
- Compressed mode uses a square-root scale of distance so inner planets are visible; true scale mode allows zoom to see outer planets.
- Planet sizes are exaggerated for visibility; show a note saying sizes are not to scale.

INTERACTIONS
- Scroll / pinch to zoom (centred on the pointer), drag to pan, double-click to reset view.
- Click a planet to focus: the camera smoothly follows it.
- Hover a planet to show its name if labels are hidden.
- Keyboard: Space play/pause, +/− speed, 1–8 focus planet, 0 reset.

EDGE CASES
- Very high speed: compute positions from the simulated time directly (angle = 2π × t / period), never by adding small steps, so planets never drift.
- Window resize keeps the view centred.
- Pause rendering when the tab is hidden to save battery.

RESPONSIVENESS & ACCESSIBILITY
- Canvas fills the viewport height minus controls; works on mobile with touch gestures.
- Provide a hidden text list of planets with their current angles and facts for screen readers; all buttons labelled.
- prefers-reduced-motion: start paused.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, handle devicePixelRatio for sharp rendering, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 29. Projectile Motion Lab

**Category:** Simulations & Science
**Core purpose:** Launch projectiles at any angle and speed, compare paths, and read range, height, and flight time.

```text
Build a "Projectile Motion Lab" web widget for learning physics.

LAYOUT
- Main canvas: side view with ground, a launcher (a small cannon that rotates with the angle), a grid with metre markings on both axes, and a target flag that can be dragged along the ground.
- Control panel: Launch speed (1–100 m/s), Angle (0–90°), Launch height (0–50 m), Gravity preset (Earth 9.81, Moon 1.62, Mars 3.71, Jupiter 24.79, Custom), Air resistance toggle with drag coefficient slider.
- Buttons: Launch, Clear paths, Slow motion toggle (0.25×).
- Live readout card: time of flight, max height, range, and impact speed — both predicted (formula, no drag) and measured (from the simulation).

VISUAL STYLE
- Clean textbook look: sky gradient #E0F2FE → #FFFFFF, grass strip #86EFAC, grid lines #CBD5E1.
- Each launch draws a trajectory in a new colour from a palette and keeps it (up to 8), labelled with its angle and speed.
- The projectile is a small dark ball with a velocity arrow (blue) and, optionally, separate x/y component arrows (red/green).
- A dashed marker shows the peak with its height label.

PHYSICS
- No drag: use the exact equations of motion.
- With drag: numerically integrate with fixed small time steps (e.g. 1/240 s) using quadratic drag F = −k·v·|v|, independent of frame rate.
- Stop at ground contact; interpolate the exact landing point.

INTERACTIONS
- Drag on the cannon to set angle and speed directly (drag length = speed); the sliders update.
- A dotted preview arc shows the predicted path before launch.
- Hitting the target flag shows a "Bullseye!" burst and counts hits.
- "Best angle" button sweeps angles and reports the angle with the longest range for the current settings (45° without drag and height 0; less with drag).
- Hover a path to show its values in a tooltip.

EDGE CASES
- Angle 90°: straight up and down, range 0.
- Speed 0: nothing launches; show a hint.
- Paths that go off-screen: the view auto-zooms out to fit all paths.

RESPONSIVENESS & ACCESSIBILITY
- Canvas keeps a 16:9 ratio; on mobile the controls move below and become large sliders.
- Readouts are text with aria-live updates after each launch; all controls labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, requestAnimationFrame loop, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 30. Conway's Game of Life Playground

**Category:** Simulations & Science
**Core purpose:** Draw cells, run Conway's Game of Life, and explore famous patterns at any speed.

```text
Build a "Game of Life Playground" web widget implementing Conway's Game of Life with drawing tools and a pattern library.

LAYOUT
- Main: a large grid canvas (default 120 × 80 cells) with zoom and pan.
- Top toolbar: Play/Pause, Step, Clear, Random fill (with density slider 5–50%), speed slider (1–60 generations/second), Generation counter, Live cells counter.
- Left drawer "Patterns": Glider, Lightweight spaceship, Pulsar, Pentadecathlon, Gosper glider gun, R-pentomino, Acorn, Diehard — each with a mini preview drawing. Click a pattern, then click on the grid to stamp it (with a ghost preview under the pointer; R rotates, F flips).
- Settings: wrap edges (torus) on/off, show grid lines, colour by age toggle, and a rule input (default "B3/S23") so users can try other rules like HighLife "B36/S23".

VISUAL STYLE
- Dark neon style: background #0B0D12, grid lines #1A1E27, live cells #4ADE80 with a soft glow.
- With "colour by age": newborn cells bright cyan #22D3EE, older cells shift through green to purple #A78BFA.
- Cells fade out over 150ms when they die (optional "trails" toggle).

SIMULATION
- Store the grid in typed arrays (Uint8Array) with double buffering for speed.
- Parse the rule string B.../S... and apply it generally.
- Run the simulation at the chosen speed independent of the render frame rate.

INTERACTIONS
- Click to toggle a cell; click and drag to paint; right-click or Shift+drag to erase.
- Scroll/pinch to zoom (cell size 2–40px), Space+drag or two-finger drag to pan.
- Keyboard: Space play/pause, N step, C clear, R random.
- Import/export patterns in RLE format (textarea dialog) with validation.

EDGE CASES
- Detect when the population becomes stable or zero and show "Stable at generation 1,203" (pause automatically).
- Invalid rule strings show an inline error and keep the previous rule.
- Patterns larger than the grid are clipped with a warning.

RESPONSIVENESS & ACCESSIBILITY
- Grid resizes to fill the container while keeping cell data; toolbar wraps on mobile; touch drawing supported.
- Buttons labelled; counters announced politely every 50 generations, not every step; respect prefers-reduced-motion (start paused, no glow animation).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D (draw with ImageData or batched fillRect), no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 31. Double Pendulum Chaos Simulator

**Category:** Simulations & Science
**Core purpose:** Show how tiny changes produce completely different motion in a double pendulum.

```text
Build a "Double Pendulum Chaos Simulator" web widget that shows chaotic motion and sensitivity to starting conditions.

LAYOUT
- Main canvas with the pendulum pivot at the top centre.
- Controls panel: Arm 1 length, Arm 2 length, Mass 1, Mass 2, Gravity, Damping (0–0.05), Start angle 1, Start angle 2, "Number of ghost pendulums" (1–50) and "Angle difference between ghosts" (default 0.001°).
- Buttons: Play/Pause, Reset, Randomise.
- A small side chart: energy over time (to show the integrator keeps it nearly constant when damping is 0).

VISUAL STYLE
- Black background #000000; arms as thin white lines; masses as circles sized by mass.
- The second mass draws a fading trail that cycles through hues (HSL), so the path looks like a light painting.
- Ghost pendulums use the same colours at lower opacity; at first they overlap exactly, then visibly split apart — this is the main "wow" moment.

PHYSICS
- Use the standard double pendulum equations of motion and integrate with RK4 at a fixed time step (e.g. 1/500 s, several sub-steps per frame) so motion is stable and frame-rate independent.
- Damping multiplies angular velocities by (1 − damping × dt).

INTERACTIONS
- Drag either mass to set the starting angles while paused (or drag pauses the simulation).
- Trail length slider (0 to 2,000 points) and "Clear trail" button.
- Click "Show divergence" to plot the angle difference between the first and last ghost over time on a log scale.
- Keyboard: Space play/pause, R reset.

EDGE CASES
- Extreme values (very light second mass, long arms) must not explode numerically; cap the time step and clamp lengths to sensible ranges.
- Window resize scales the drawing so the pendulum always fits.
- Pause rendering when the tab is hidden.

RESPONSIVENESS & ACCESSIBILITY
- Canvas square on mobile, wide on desktop; controls collapse into a bottom sheet on small screens.
- Describe the idea in a short text under the canvas ("Each ghost starts 0.001° apart…"); all controls labelled; prefers-reduced-motion starts paused.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 32. Epidemic SIR Model Explorer

**Category:** Simulations & Science
**Core purpose:** Explore how infection rate, recovery, and vaccination change an epidemic curve.

```text
Build an "Epidemic SIR Model Explorer" web widget with two linked views: a moving dot simulation and an SIR line chart.

LAYOUT
- Left: a square "town" canvas with 300–1,000 moving dots (people).
- Right: a line chart of Susceptible, Infected, and Recovered counts over time, plus a "peak infected" marker.
- Controls under both: Population, Initial infected, Infection chance per contact (%), Contact radius, Days to recover, Vaccinated at start (%), Social distancing (% of people who stop moving), and a "Quarantine infected after N days" toggle.
- Buttons: Start/Pause, Reset, and a mode switch: "Agent simulation" vs "SIR equations" (the chart then shows the smooth differential equation solution with β and γ sliders).
- Summary cards: Peak infected (and day), Total ever infected, Day the outbreak ended.

VISUAL STYLE
- Clean scientific look on white. Susceptible #60A5FA (blue), Infected #F43F5E (red), Recovered #9CA3AF (grey), Vaccinated #34D399 (green).
- Dots 4px with a soft halo when infected. Chart lines 2px with light area fills.

SIMULATION RULES
- Agents move with random headings and bounce off walls; those "distancing" stay still.
- Each step, an infected agent infects susceptible agents within the radius with the given chance.
- Use a spatial grid (bucket) for neighbour lookups so 1,000 agents stay smooth at 60 fps.
- Equations mode: dS/dt = −βSI/N, dI/dt = βSI/N − γI, dR/dt = γI, solved with RK4; show R0 = β/γ live.

INTERACTIONS
- Changing sliders while paused updates the starting state; while running, changes apply immediately (except population, which needs a reset).
- Hover the chart for a tooltip with the day and the three counts.
- "Compare" button keeps the current curve as a faded reference line for the next run.

EDGE CASES
- Initial infected 0: nothing happens; show a hint.
- Vaccinated + initial infected cannot exceed the population.
- The run ends automatically when infected reaches 0.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: canvas on top, chart below, controls in a collapsible panel.
- Summary values in text with aria-live after the run; colour-blind friendly palette plus legend labels.
- Short note: "A simplified teaching model, not a forecast."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D for both views, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 33. Boids Flocking Playground

**Category:** Simulations & Science
**Core purpose:** Watch flocking emerge from three simple rules and tune them live.

```text
Build a "Boids Flocking Playground" web widget that simulates bird-like flocking.

LAYOUT
- Full-screen canvas with a translucent control panel in the top-left (collapsible).
- Controls: Number of boids (50–1,500), Separation, Alignment, Cohesion (0–3 each), Visual range, Max speed, Edge behaviour (wrap / bounce / avoid), Show visual range circles (debug), Trail length.
- Toggle "Predator": the mouse pointer becomes a predator that boids flee from; click to drop up to 5 obstacles (circles) that boids steer around.
- Preset buttons: Calm flock, Swarm, Schooling fish, Chaos.

VISUAL STYLE
- Twilight sky background gradient #1E1B4B → #0F172A.
- Boids are small triangles pointing in their direction of travel, coloured by heading (hue = angle) or by speed (toggle).
- Optional short motion trails with fading alpha.
- Obstacles as soft dark circles with a light outline.

SIMULATION
- Classic Reynolds rules: separation (steer away from close neighbours), alignment (match average heading), cohesion (move toward average position), each weighted by its slider, plus obstacle and predator avoidance.
- Use a uniform spatial grid for neighbour lookups so 1,500 boids run smoothly.
- Fixed time step updates, independent of frame rate; clamp speed and steering force.

INTERACTIONS
- Sliders update behaviour instantly.
- Click and hold empty space (when not in predator mode) to create a temporary attractor that pulls the flock.
- "Highlight one boid" button picks a random boid, colours it white, and shows its neighbours and rule vectors.
- Keyboard: Space pause, H hide panel.

EDGE CASES
- Changing the number of boids adds or removes boids smoothly without restarting.
- Very high cohesion with low separation should not produce NaN positions (guard divisions by zero distances).
- Pause when the tab is hidden.

RESPONSIVENESS & ACCESSIBILITY
- Touch support: tap to add an obstacle, drag as predator.
- Panel controls are labelled and keyboard accessible; a short explanation of the three rules sits in the panel; prefers-reduced-motion starts paused with trails off.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 34. Fourier Series Drawing Machine

**Category:** Simulations & Science
**Core purpose:** Draw any shape and watch rotating circles (epicycles) redraw it using a Fourier series.

```text
Build a "Fourier Series Drawing Machine" web widget: the user draws a closed shape, and chained rotating circles trace it back using the discrete Fourier transform.

LAYOUT
- Main canvas split into two modes:
  - Draw mode: the user draws a single continuous path with mouse or finger.
  - Play mode: epicycles (a chain of rotating circles, each attached to the tip of the previous one) trace the drawing.
- Controls: Mode switch (Draw / Play), "Number of circles" slider (1 to all), Speed slider, Show circles toggle, Show trace toggle, Clear.
- Preset shapes: Heart, Star, Square, Treble clef–like squiggle, and "Your name" (type text → it samples the outline of the text drawn on a hidden canvas).
- Small side chart: amplitude of each frequency (bar chart, sorted).

VISUAL STYLE
- Dark blueprint background #0A1428 with a faint grid.
- Circles drawn as thin rgba(255,255,255,0.25) outlines with radius lines; the final tip leaves a glowing trace in #FBBF24 (amber).
- The user's original drawing shows as a faint dashed line for comparison.

MATHS
- Resample the drawn path to N evenly spaced points (N = 256 by default).
- Treat points as complex numbers and compute the DFT (O(N²) is fine for N ≤ 512).
- Sort terms by amplitude (largest first). In play mode, sum the first K terms at time t to place each circle.
- One full loop of the drawing = one full turn of the base frequency.

INTERACTIONS
- Lowering the circle count shows a rough approximation that improves as circles are added — make this change live while playing.
- Hover the amplitude chart to highlight that circle in the chain.
- Keyboard: Space play/pause, D draw mode, C clear.

EDGE CASES
- Very short or empty drawings: show "Draw a longer shape".
- Open paths are closed automatically by joining the end to the start.
- Resizing keeps the drawing centred and scaled.

RESPONSIVENESS & ACCESSIBILITY
- Touch drawing supported (prevent page scroll while drawing on the canvas).
- Short explanation text beneath the canvas; all controls labelled; prefers-reduced-motion starts paused.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

## 🎓 Learning Aids

### 35. Sorting Algorithm Visualizer

**Category:** Learning Aids
**Core purpose:** Watch sorting algorithms work step by step, with comparisons, swaps, and code highlighting.

```text
Build a "Sorting Algorithm Visualizer" web widget.

LAYOUT
- Top bar: algorithm selector (Bubble, Selection, Insertion, Merge, Quick, Heap, Counting), array size slider (5–200), speed slider, data pattern dropdown (Random, Nearly sorted, Reversed, Few unique), and buttons: Shuffle, Play/Pause, Step back, Step forward.
- Main: a bar chart where each bar's height is its value.
- Right panel: pseudocode of the selected algorithm with the current line highlighted, plus live counters: Comparisons, Swaps/writes, Elapsed steps.
- Bottom: a short description of the algorithm and its time and space complexity (best/average/worst).
- "Race mode" toggle shows 2–4 algorithms side by side on the same starting data.

VISUAL STYLE
- Bars in neutral slate #94A3B8; bars being compared turn amber #F59E0B; bars being swapped/written turn red #EF4444; bars in final position turn green #22C55E. The pivot (Quick sort) is purple #8B5CF6.
- Dark mode default: background #0F172A, panels #1E293B; monospace pseudocode.
- Above 60 bars, hide value labels; below, show values on the bars.

IMPLEMENTATION
- Each algorithm runs ahead of time and records a list of steps (compare i,j / swap i,j / overwrite i,value / mark sorted i / pseudocode line). The player then animates these steps, which makes Step back and Step forward easy.
- Playback speed: 1 to 200 steps per second; at the highest speeds, render several steps per frame.

INTERACTIONS
- Click a bar to edit its value (small popover) while not playing.
- Keyboard: Space play/pause, ←/→ step, S shuffle.
- Optional sound: play a short tone whose pitch maps to the bar value on each comparison (Web Audio, off by default).
- When finished, sweep a green highlight left to right and show "Done: 1,204 comparisons, 611 swaps".

EDGE CASES
- Array size 1 or already sorted arrays finish instantly with correct counters.
- Changing algorithm or size while playing stops and resets cleanly.
- Duplicate values handled by all algorithms (stable algorithms keep order; show "stable" badge).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: pseudocode collapses into a tab below the chart; race mode stacks vertically.
- Counters and status in text with aria-live (throttled); buttons labelled; prefers-reduced-motion defaults to step mode.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, Canvas or SVG bars, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 36. Big-O Growth Comparator

**Category:** Learning Aids
**Core purpose:** Compare how O(1), O(log n), O(n), O(n log n), O(n²), and O(2ⁿ) grow as input size increases.

```text
Build a "Big-O Growth Comparator" web widget that makes algorithm complexity feel concrete.

LAYOUT
- Main chart: operations (y) vs input size n (x) with a line for each selected complexity: O(1), O(log n), O(√n), O(n), O(n log n), O(n²), O(n³), O(2ⁿ), O(n!).
- Controls: n slider (1 to 1,000,000, logarithmic), Linear/Log y-axis toggle, checkboxes to show/hide each curve.
- "At this n" table: for the chosen n, show operation counts and an estimated real time assuming 10⁸ simple operations per second (editable), formatted as human time ("0.3 ms", "11 days", "longer than the age of the universe").
- "Real examples" side panel: clicking a curve shows typical algorithms with that complexity (e.g. O(n log n): merge sort, heap sort) and a tiny code snippet in plain pseudocode.

VISUAL STYLE
- Clear educational style: white background, each curve in a distinct colour, labelled at its right end; the selected n drawn as a vertical dashed line with dots where it crosses each curve.
- Time cells coloured green (< 1 s), amber (< 1 hour), red (longer).
- Dark mode supported.

RULES
- log means log base 2. Values that exceed 1e300 display as "∞ (too large)".
- n! and 2ⁿ use log-space calculations to avoid overflow, then convert for display.
- The chart y-axis auto-scales to the largest visible value within the current x range (on linear mode, cap at the visible curves).

INTERACTIONS
- Dragging the n slider animates the dashed line and updates the table live.
- Hover a curve to bold it and fade the others.
- "Race" button: animates 7 runners (one per complexity) along a track, where speed is inversely proportional to the operation count for the chosen n.

EDGE CASES
- n = 1: log n = 0; show values without errors.
- Log scale must skip zero values cleanly.
- Very large times shown in years with scientific notation when needed.

RESPONSIVENESS & ACCESSIBILITY
- Chart resizes with the container; on mobile, the table moves below and scrolls horizontally.
- Table is a real table with headers; chart has a text summary; all checkboxes labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG or Canvas chart drawn by hand, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 37. Binary, Hex & Bit Flipper

**Category:** Learning Aids
**Core purpose:** Flip individual bits and see the number in binary, decimal, hex, and octal update together.

```text
Build a "Binary, Hex & Bit Flipper" web widget for learning number systems and bitwise logic.

LAYOUT
- Bit width selector: 8, 16, or 32 bits; Signed (two's complement) / Unsigned toggle.
- Main: a row of bit switches (grouped in nibbles of 4 with small gaps), each showing its place value (128, 64, 32…) above and its index below.
- Synced fields: Decimal, Hexadecimal (0x…), Octal, Binary text, and ASCII character (for 8-bit values 32–126). Editing any field updates all others and the switches.
- Bitwise operations panel: a second number (B) with its own bit row, and buttons AND, OR, XOR, NOT A, A << n, A >> n (arithmetic), A >>> n (logical). The result shows as a third bit row with changed bits highlighted.

VISUAL STYLE
- Retro-tech look: dark panel #111418 like a hardware console, bit switches as rounded toggles — on = glowing green #39FF88 with "1", off = dark #2A2F36 with "0".
- Monospace font for all numbers; nibble groups have subtle alternating backgrounds.
- The sign bit (when signed) is tinted orange #FB923C with a "sign" label.

RULES
- Use BigInt or careful 32-bit arithmetic so values are always exact; mask to the selected width.
- Signed mode shows the two's complement decimal value; switching width keeps the bits and re-interprets.
- Shifts wrap or drop bits as real CPUs do (explain each in a one-line note under the result).

INTERACTIONS
- Click or tap a bit to flip it (with a small bounce animation); click and drag across bits to flip several.
- Keyboard: focus the bit row, ←/→ move, Space flips.
- "Explain" toggle shows how the decimal value is built ("128 + 32 + 4 + 1 = 165").
- Quick buttons: Clear, All ones, Invert, Random.

EDGE CASES
- Typing a value too large for the width shows a red outline and the message "Too large for 8 bits (max 255)".
- Invalid hex or binary characters are rejected with a clear inline message.
- Negative decimals in unsigned mode are not allowed; in signed mode they convert correctly.

RESPONSIVENESS & ACCESSIBILITY
- On narrow screens, 16 and 32-bit rows wrap into multiple lines of 8 bits.
- Each bit is a switch with aria-checked and a label ("Bit 7, value 128, on"); fields labelled; updates announced politely.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Remember width, signed mode, and last value in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 38. Regex Playground

**Category:** Learning Aids
**Core purpose:** Write a regular expression and see matches, groups, and a plain-English explanation instantly.

```text
Build a "Regex Playground" web widget for writing and testing JavaScript regular expressions.

LAYOUT
- Top: pattern input styled like /pattern/flags with flag toggles (g, i, m, s, u, y) as small pill buttons.
- Middle: test text area where all matches are highlighted inline; capture groups use different colours.
- Right panel (below on mobile):
  - "Matches" list: each match with its index, text, and its groups (numbered and named).
  - "Explanation": the pattern broken into tokens with plain-English meaning, e.g. "\d{3} — exactly 3 digits".
  - "Replace" tab: replacement input supporting $1, $<name>, $& and the resulting text.
- A cheat sheet drawer with common tokens; clicking one inserts it at the cursor.
- Library of examples: Email (simple), Indian phone number, Date YYYY-MM-DD, URL, Hex colour, Strong password check.

VISUAL STYLE
- Developer tool style: dark theme #1E1E1E, editor font monospace 14px, match highlights with translucent backgrounds (#FACC15 at 35% for whole match, groups in blue, pink, green, purple).
- Error state: pattern input border turns red and the error message appears below.

BEHAVIOUR
- Evaluate on every keystroke with a 120ms debounce.
- Highlight overlay technique: a mirrored div behind a transparent textarea so the text stays editable while highlights show.
- Protect against catastrophic backtracking freezing the page: run matching in a Web Worker created from a Blob URL with a 500ms timeout; if it times out, show "Pattern took too long — check for nested quantifiers like (a+)+".
- Zero-length matches must not cause infinite loops (advance lastIndex).

INTERACTIONS
- Hover a match to highlight its row in the matches list and vice versa.
- Hover a token in the explanation to highlight that part of the pattern.
- "Copy as code" gives a ready JavaScript snippet (const re = /…/g;).
- Share: encode pattern, flags, and text into the URL hash so the state can be bookmarked.

EDGE CASES
- Empty pattern: no highlights, a hint message.
- Invalid patterns show the browser's error message in plain words.
- More than 1,000 matches: highlight the first 1,000 and show a count.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: panels become tabs (Text | Matches | Explain | Replace).
- Inputs labelled; match count announced politely; highlights are not the only signal (the list shows all matches as text).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save the last pattern, flags, and text in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 39. Spaced Repetition Flashcards

**Category:** Learning Aids
**Core purpose:** Study flashcards with a spaced repetition schedule that shows hard cards more often.

```text
Build a "Spaced Repetition Flashcards" web widget.

LAYOUT
- Home view: a list of decks, each showing name, total cards, and "Due today" count; buttons "Study", "Edit", and "+ New deck".
- Study view: one large card in the centre showing the front; "Show answer" button (or Space). After flipping, four rating buttons: Again (<1 min), Hard, Good, Easy — each labelled with the next interval ("10 min", "1 d", "3 d", "7 d").
- Top of study view: progress bar and counts (New · Learning · Review).
- Edit view: table of cards (Front, Back, Tags, Next due) with add, edit, delete, and bulk import (paste "front<TAB>back" lines or CSV).
- Stats view: cards reviewed per day (last 30 days bar chart), retention %, and upcoming reviews for the next 7 days.

VISUAL STYLE
- Focused, calm study look: background #F5F3EF, card white with 20px radius, large 24px text centred, soft shadow.
- The card flips in 3D (rotateY 180°, 400ms). Rating buttons: Again red #EF4444, Hard orange #F59E0B, Good green #22C55E, Easy blue #3B82F6.
- Dark mode supported.

SCHEDULING (SM-2 style)
- Each card stores ease (start 2.5), interval (days), repetitions, and due date.
- Again: repetitions = 0, due in 10 minutes, ease −0.2 (min 1.3). Hard: interval × 1.2, ease −0.15. Good: 1 d, then 3 d, then interval × ease. Easy: interval × ease × 1.3, ease +0.15.
- New cards per day limit (default 20) and review limit (default 200) per deck.

INTERACTIONS
- Keyboard: Space show answer, 1–4 rate, E edit current card, U undo last rating.
- Supports simple formatting in cards: **bold**, *italic*, line breaks.
- Session summary at the end ("32 cards reviewed in 9 minutes, 88% correct").
- Export/Import a deck as JSON; a sample deck is included on first load (e.g. 15 world capitals).

EDGE CASES
- No cards due: show "All caught up!" with the time until the next due card.
- Deleting a deck asks for confirmation.
- Duplicate fronts on import are flagged with an option to skip or keep.
- Dates use local time; a review done after midnight counts for the new day.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: card fills most of the screen; swipe left = Again, swipe right = Good as shortcuts (with on-screen buttons still available).
- Card content is readable by screen readers; flip state announced; respect prefers-reduced-motion (fade instead of flip).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Store decks and review history in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 40. Interactive Periodic Table

**Category:** Learning Aids
**Core purpose:** Explore the elements by group, property, and trend with hover details and colour maps.

```text
Build an "Interactive Periodic Table" web widget.

LAYOUT
- The standard 18-column periodic table grid, with lanthanides and actinides in two rows below and placeholder cells in groups 3 for La–Lu and Ac–Lr.
- Each cell: atomic number (top-left), symbol (large, centre), name (small), and atomic mass (bottom).
- Top controls: "Colour by" dropdown (Category, Atomic mass, Electronegativity, Atomic radius, Melting point, Year discovered, State at room temperature), a search box (name, symbol, or number), and a temperature slider (0–6,000 K) that recolours cells by state (solid/liquid/gas) at that temperature.
- Detail panel (opens on click): large symbol, name, category, electron configuration, key properties in a list, a simple Bohr-model drawing with electrons per shell animating in orbits, and a one-sentence fact.
- Legend under the table that matches the current colour mode (category chips or a gradient bar with min/max).

VISUAL STYLE
- Category colours: alkali metals #F87171, alkaline earth #FB923C, transition metals #FBBF24, post-transition #A3E635, metalloids #34D399, nonmetals #22D3EE, halogens #60A5FA, noble gases #A78BFA, lanthanides #F472B6, actinides #E879F9, unknown #9CA3AF.
- Numeric modes use a smooth gradient (e.g. viridis-like) with grey for missing data.
- Cells have 6px radius and lift on hover (scale 1.12, shadow, above neighbours).

DATA
- Embed data for all 118 elements: number, symbol, name, mass, category, group, period, electron configuration, electronegativity (Pauling), atomic radius (pm), melting and boiling points (K), year discovered, and electrons per shell. Use null where values are unknown.

INTERACTIONS
- Hover a cell: highlight its group column and period row lightly; show a quick tooltip.
- Search highlights matches and dims others; Enter opens the first match.
- Clicking a legend category filters to that category.
- Keyboard: arrow keys move between cells in the grid, Enter opens details, Esc closes.

EDGE CASES
- Unknown values show "Unknown" and are grey in numeric colour modes.
- The temperature slider must handle elements without known melting/boiling points (treat as unknown).

RESPONSIVENESS & ACCESSIBILITY
- Under 900px the table scrolls horizontally within its container with the detail panel as a bottom sheet; cell text sizes scale down but remain readable.
- Every cell is a button with an aria-label ("Iron, Fe, atomic number 26, transition metal"); the detail panel is a dialog with focus management.

TECHNICAL
- One self-contained HTML file, inline CSS (CSS grid) and vanilla JS, data embedded as a JS array, no external requests.
```

[⬆ Back to top](#table-of-contents)

---

### 41. Typing Speed Trainer

**Category:** Learning Aids
**Core purpose:** Measure typing speed and accuracy with live feedback and a per-key error heatmap.

```text
Build a "Typing Speed Trainer" web widget.

LAYOUT
- Top: mode chips — Time (15s, 30s, 60s, 120s), Words (10, 25, 50, 100), Quote; and options: Punctuation, Numbers.
- Main: the text to type in large monospace-style lines (3 lines visible, auto-scrolling). Typed correct characters turn bright, wrong characters turn red with a red underline, the caret is a smooth blinking bar that glides between characters.
- Live stats above the text (shown only while typing): WPM, accuracy %, and time left or words left.
- Results screen: big WPM and accuracy, raw WPM, characters (correct/incorrect/extra/missed), consistency %, a line chart of WPM per second, and a keyboard heatmap showing which keys had the most errors.
- History: last 20 results with a personal best badge.

VISUAL STYLE
- Minimal, focused dark theme: background #1C1D22, untyped text #646669, typed correct #D1D0C5, errors #CA4754, caret and accent #E2B714 (gold).
- Big readable font (clamp(20px, 2.4vw, 32px)); everything else fades during a test.
- Light theme option.

RULES
- Word list: embed the 200 most common English words; quotes: embed 20 short public-domain quotes.
- WPM = (correct characters / 5) / minutes. Raw WPM counts all typed characters.
- The test starts on the first key press; Tab+Enter restarts; Esc opens a quick menu.
- Backspace can fix mistakes within the current word (option to allow going back to previous words).

INTERACTIONS
- Smooth caret movement (CSS transform, 80ms).
- Focus is kept on a hidden input so mobile keyboards work; tapping the text area focuses it.
- A warning badge shows when Caps Lock is on.
- Results chart has hover tooltips.

EDGE CASES
- Losing focus pauses with a "Click or press any key to continue" overlay.
- Extra characters typed at the end of a word are shown in dark red and counted as errors.
- Pasting is blocked during a test.
- Very fast typists (200+ WPM) must not cause lag: render with minimal DOM updates.

RESPONSIVENESS & ACCESSIBILITY
- Works on mobile with on-screen keyboards (the text area shows 2 lines).
- Results are text with headings; live stats announced only at the end; prefers-reduced-motion disables caret glide.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save settings and history in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

## 🎮 Micro-Games

### 42. 2048 Sliding Tiles

**Category:** Micro-Games
**Core purpose:** The classic number-merging puzzle with smooth animations, undo, and swipe support.

```text
Build a "2048 Sliding Tiles" game as a web widget.

LAYOUT
- Header: game title "2048", Score box, Best box, and buttons New game and Undo (one step).
- Main: a 4×4 board (option for 3×3, 5×5, 6×6 in a size menu).
- Below the board: a short "How to play" line ("Use arrow keys or swipe. Merge tiles to reach 2048!").
- Overlays: "You win!" when a 2048 tile is made (buttons: Keep going / New game) and "Game over" when no moves are left (button: Try again).

VISUAL STYLE
- Warm, soft board: board #BBADA0 with 12px radius, empty cells rgba(238,228,218,0.35).
- Tile colours by value: 2 #EEE4DA, 4 #EDE0C8, 8 #F2B179, 16 #F59563, 32 #F67C5F, 64 #F65E3B, 128 #EDCF72, 256 #EDCC61, 512 #EDC850, 1024 #EDC53F, 2048 #EDC22E, higher #3C3A32 with white text.
- Bold rounded numbers; font size shrinks for 4+ digit tiles.

ANIMATION
- Tiles slide to their new positions (100ms ease-out) using CSS transforms on absolutely positioned tiles, merged tiles "pop" (scale 1 → 1.15 → 1, 150ms), new tiles appear with a scale-in (0 → 1, 150ms).
- Score increases show a floating "+32" that drifts up and fades.

GAME RULES
- After each valid move, spawn one new tile in a random empty cell: 2 (90%) or 4 (10%).
- Each tile merges at most once per move; merging order follows the move direction (e.g. moving left on [2,2,2,2] gives [4,4,0,0]).
- A move that changes nothing does not spawn a tile.
- Game over when the board is full and no adjacent equal tiles exist.

INTERACTIONS
- Arrow keys and WASD; swipe on touch devices (minimum 30px swipe, ignore diagonal ambiguity by choosing the larger axis); prevent page scroll while swiping on the board.
- Undo restores the previous board and score (one level).
- Moves are queued if pressed during an animation so fast play feels responsive.

EDGE CASES
- Resizing the window keeps the board square and tiles correctly positioned.
- Best score persists; the current game is saved so a reload continues it.

RESPONSIVENESS & ACCESSIBILITY
- Board size = min(92vw, 480px).
- After each move, announce changes via aria-live ("Moved left. Merged two 8s into 16. Score 1,240").
- prefers-reduced-motion: instant moves with no pop.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save board, score, and best score in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 43. Memory Match

**Category:** Micro-Games
**Core purpose:** Flip cards to find matching pairs, with difficulty levels, a timer, and a move counter.

```text
Build a "Memory Match" card game as a web widget.

LAYOUT
- Header: Moves counter, Timer, Pairs found (e.g. 3/8), and a Restart button.
- Difficulty chips: Easy 4×3 (6 pairs), Medium 4×4 (8 pairs), Hard 6×5 (15 pairs).
- Theme chips: Animals, Food, Space, Shapes (use emoji or simple inline SVG shapes; no external images).
- Main: the grid of face-down cards.
- Win overlay: "You did it!" with moves, time, a 1–3 star rating, best record for that difficulty, and Play again.

VISUAL STYLE
- Playful, colourful style: background gradient #FDE68A → #FCA5A5, cards with 14px radius.
- Card back: a deep violet #6D28D9 with a subtle repeating diamond pattern (CSS gradients) and a small logo mark.
- Card front: white with a big emoji/icon centred.
- Matched cards get a green glow and stay face up at 85% opacity.

BEHAVIOUR
- Cards flip with a 3D rotateY animation (350ms).
- Flip two cards: if they match, keep them up with a small bounce; if not, wait 800ms and flip them back. Ignore extra clicks during that wait.
- The timer starts on the first flip and stops on win.
- Stars: 3 stars if moves ≤ pairs × 1.5, 2 stars if ≤ pairs × 2.2, else 1.
- Shuffle with Fisher–Yates on every new game.

INTERACTIONS
- Click/tap to flip; keyboard: arrow keys move focus across the grid, Enter/Space flips.
- Optional sound effects toggle (flip, match, win) using Web Audio tones.
- A short confetti burst on win (1.5s, stops with reduced motion).

EDGE CASES
- Clicking an already face-up or matched card does nothing.
- Changing difficulty or theme mid-game asks to confirm restarting.
- Double-clicking the same card must not count as a match.

RESPONSIVENESS & ACCESSIBILITY
- Grid fits the viewport without scrolling on phones (card size from the available width and height).
- Each card is a button with aria-label ("Card 5, face down" / "Card 5, cat"); matches announced via aria-live.
- Reduced motion: fade instead of flip.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save best scores per difficulty in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 44. Neon Snake

**Category:** Micro-Games
**Core purpose:** The classic snake game with a neon look, smooth movement, and increasing speed.

```text
Build a "Neon Snake" game as a web widget.

LAYOUT
- Header: Score, High score, Speed level, and a Pause button.
- Main: a square play field (20 × 20 grid by default; settings offer 15, 20, 30).
- Start screen overlay: title, "Press Space or tap to start", and options: Walls (solid / wrap around), Speed (Slow, Normal, Fast).
- Game over overlay: score, high score (with "New record!" badge), Play again.
- On touch devices: a semi-transparent 4-way direction pad under the field, plus swipe support on the field.

VISUAL STYLE
- Neon arcade: background #05010F with a faint grid, snake body in a gradient from #22D3EE (head) to #A855F7 (tail) with glow (canvas shadowBlur), food as a pulsing pink #F472B6 orb.
- Occasionally (every ~8 foods) a golden bonus orb appears for 5 seconds with a shrinking ring timer; worth 5 points.
- Score pops show "+1" floating up.

GAME LOGIC
- Fixed-step game loop (e.g. 8 moves/second at start, +0.5 moves/second every 5 foods, capped at 20) separate from rendering; render with interpolation so motion looks smooth at 60 fps.
- Input buffer of up to 2 queued turns so fast key presses are not lost; ignore direct reversals (left while moving right).
- Food never spawns on the snake. Self-collision (and wall collision in solid mode) ends the game.

INTERACTIONS
- Arrow keys / WASD to turn, Space or P to pause, Enter to restart.
- Swipe on the field or use the D-pad on touch devices.
- The game auto-pauses when the tab is hidden or the window loses focus.

EDGE CASES
- The snake filling the whole board is a win ("Perfect game!").
- Window resize keeps the grid square and centred.
- Pausing and resuming does not cause a jump in position.

RESPONSIVENESS & ACCESSIBILITY
- Field size = min(90vw, 70vh, 600px).
- Score changes and game over announced via aria-live; all buttons labelled; reduced motion turns off glow pulses and score pops.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D (devicePixelRatio aware), Web Audio blips (mutable), no external requests.
- Save high score and settings in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 45. Five-Letter Word Guess

**Category:** Micro-Games
**Core purpose:** Guess a hidden five-letter word in six tries with colour clues, a daily word, and stats.

```text
Build a "Five-Letter Word Guess" game as a web widget (an original word puzzle in the style of popular daily word games, with its own name and look).

LAYOUT
- Header: game name, a help (?) button, a stats button, and a mode switch: Daily / Unlimited practice.
- Main: a 6-row × 5-column grid of letter tiles.
- Below: an on-screen keyboard (QWERTY, Enter and Backspace keys) whose keys change colour as letters are learned.
- Stats modal: Played, Win %, Current streak, Max streak, and a guess distribution bar chart (1–6), plus a countdown to the next daily word.
- Help modal with three example rows explaining the colours.

VISUAL STYLE
- Clean and bold: tiles 58px squares with 2px border #D3D6DA, letters 32px bold uppercase.
- Colours: correct place #6AAA64 (green), wrong place #C9B458 (yellow), not in word #787C7E (grey). Provide a High-contrast option (orange #F5793A / blue #85C0F9) in settings, and a dark mode.
- Animations: tile pop on typing (scale 1.1, 100ms), row flip reveal one tile at a time (rotateX, 250ms each, staggered), shake on invalid word, bounce wave on win.

GAME RULES
- Embed a list of about 500 common 5-letter answer words and a larger list of about 2,500 allowed guess words (the answers list is included in it).
- Daily word = answers[(days since a fixed start date, local time) mod length], same for everyone on the same day.
- Colouring handles repeated letters correctly: first mark greens, then mark yellows only up to the remaining count of each letter in the answer.
- Keyboard key colour keeps the best result found (green > yellow > grey).
- Optional Hard mode: revealed hints must be used in later guesses.

INTERACTIONS
- Physical keyboard and on-screen keyboard both work.
- Toast messages: "Not in word list", "Not enough letters", and a win message based on the number of guesses.
- "Share result" copies an emoji grid (🟩🟨⬛) with the puzzle number, without revealing letters.

EDGE CASES
- Typing more than 5 letters is ignored; Enter with fewer letters shakes the row.
- Reloading mid-game restores the board for that day.
- Losing shows the answer in a toast and records the loss.

RESPONSIVENESS & ACCESSIBILITY
- Fits a phone screen without scrolling (tile size from viewport height); keyboard keys at least 40px tall.
- Every revealed tile has an aria-label ("Letter A, correct place"); results announced via aria-live; colours always paired with text in labels.
- Reduced motion: no flips, instant colour change.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, word lists embedded, no external requests.
- Save game state, settings, and stats in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 46. Reaction Time Tester

**Category:** Micro-Games
**Core purpose:** Measure reaction speed over five rounds and compare against your past results.

```text
Build a "Reaction Time Tester" game as a web widget.

LAYOUT
- One big full-width click area (at least 60% of the viewport height) that changes colour by state, with large centred text.
- Under it: a results strip showing the 5 round times of the current run, average, best, and a histogram of all past attempts with a marker for the current average.
- Mode chips: Visual (colour change), Audio (beep, screen stays dark), Choice (left or right — press the side that lights up).

STATES & VISUAL STYLE
- Idle: blue #2B87D1 — "Click or press Space to start".
- Waiting: red #CE2636 — "Wait for green…" (random delay 1.5–5 seconds).
- Go: green #4BDB6A — "CLICK!"
- Result: blue — big number "247 ms" with a short label (e.g. "Faster than average"), then "Click to continue".
- Too soon: orange #F59E0B — "Too soon! Click to try again" (that round does not count).
- Huge bold text (clamp(32px, 8vw, 72px)), smooth background colour transitions except the instant switch to green (no transition, for accuracy).

TIMING
- Measure with performance.now() from the moment the green frame is painted: switch colour, then take the start timestamp inside a requestAnimationFrame callback.
- Use pointerdown (not click) and keydown for the fastest response.
- A run is 5 valid rounds; show the average and a comparison to the user's previous runs.

INTERACTIONS
- Space, Enter, mouse, or touch all work.
- "Reset history" button with confirmation.
- Choice mode: two halves; one lights green; pressing the wrong side or arrow key counts as an error, shown in results.

EDGE CASES
- Holding a key down must not trigger repeated presses (ignore key repeat).
- Leaving the tab during waiting cancels that round.
- Times under 100 ms are flagged as "Probably anticipated" and not counted.

RESPONSIVENESS & ACCESSIBILITY
- Works full-screen on phones; large target.
- State changes announced via aria-live; audio mode supports people who prefer sound; never use flashing faster than 3 times per second.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, Web Audio for the beep, no external requests.
- Save all attempts (last 200) in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 47. Minesweeper Classic

**Category:** Micro-Games
**Core purpose:** Classic Minesweeper with a safe first click, flags, chording, and three difficulty levels.

```text
Build a "Minesweeper Classic" game as a web widget.

LAYOUT
- Header bar: mines remaining counter (mines − flags), a face button that restarts (😊 normal, 😮 while pressing, 😎 win, 😵 loss), and a timer.
- Difficulty: Beginner 9×9 with 10 mines, Intermediate 16×16 with 40, Expert 30×16 with 99, and Custom (rows, columns, mines with limits).
- Main: the grid of cells.
- Best times table per difficulty in a small dropdown.

VISUAL STYLE
- Modern take on the classic: raised unopened cells (#C9D1DB with light top-left and dark bottom-right borders), opened cells flat #EEF1F5.
- Number colours: 1 blue #2563EB, 2 green #16A34A, 3 red #DC2626, 4 navy #1E3A8A, 5 maroon #7F1D1D, 6 teal #0F766E, 7 black, 8 grey.
- Flags as a small red flag icon (inline SVG); mines as a dark circle with spikes; the clicked mine on loss has a red background; wrong flags show a crossed mine.
- Counters in a digital-clock style font (monospace, red on black).

GAME RULES
- Mines are placed after the first click, never on the first cell or its 8 neighbours, so the first click always opens an area.
- Opening a 0 cell flood-fills its neighbours (iterative, not recursive, to avoid stack overflow on big boards).
- Right-click (or long-press on touch, 400ms) toggles flag → question mark → empty (question marks optional in settings).
- Chording: clicking an opened number whose adjacent flags equal its number opens all its other neighbours.
- Win when all non-mine cells are open; auto-flag remaining mines.

INTERACTIONS
- Mouse: left click open, right click flag, middle click or left+right click chord.
- Touch: tap to open, long-press to flag, and a "Flag mode" toggle button for one-handed play.
- Keyboard: arrow keys move a focus ring, Space opens, F flags, C chords.
- Opening cells cascades with a quick ripple (20ms delay per step distance, capped).

EDGE CASES
- Context menu is disabled on the grid only.
- Custom settings validate mines < cells − 9.
- Timer starts on the first click and caps at 999.

RESPONSIVENESS & ACCESSIBILITY
- Cell size adapts to the screen (min 28px on touch); Expert scrolls horizontally on small phones.
- Each cell has an aria-label ("Row 3, column 5, unopened" / "2 mines nearby"); game result announced via aria-live.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save best times and settings in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

## 🎨 Design & Creative Tools

### 48. Colour Palette Generator & Contrast Checker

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

[⬆ Back to top](#table-of-contents)

---

### 49. CSS Gradient & Shadow Builder

**Category:** Design & Creative Tools
**Core purpose:** Build gradients and layered box shadows visually and copy ready-to-use CSS.

```text
Build a "CSS Gradient & Shadow Builder" web widget with two tabs: Gradient and Shadow.

GRADIENT TAB LAYOUT
- Large live preview area (the gradient fills a rounded card; option to preview as a full-page background or as text fill).
- Type selector: Linear, Radial, Conic. Angle dial (drag the handle around a circle) for linear/conic; position picker (click inside a small square) for radial/conic centre.
- A gradient bar with colour stops as draggable handles. Click the bar to add a stop; drag a handle off the bar (down 40px) to remove it; select a stop to edit its colour (colour input + hex field + alpha slider) and position (%).
- Presets row: 12 beautiful preset gradients as small swatches.
- Code panel: the CSS (background: linear-gradient(…);) with a Copy button; option to include a solid fallback colour.

SHADOW TAB LAYOUT
- Preview: a card on a background whose colour is adjustable; card colour and radius adjustable.
- Layers list: each layer has X offset, Y offset, Blur, Spread, Colour with alpha, and Inset toggle. Add, duplicate, reorder (drag), hide, and delete layers.
- Presets: Soft, Floating, Neumorphic, Sharp, Glow, Long shadow.
- Code panel: box-shadow CSS with Copy.

VISUAL STYLE
- Design-tool look: neutral grey workspace #F2F2F2, panels white with 10px radius, accent #0EA5E9.
- Sliders paired with number fields; values update while dragging.
- Dark workspace option.

INTERACTIONS
- Every change updates the preview and code instantly.
- Keyboard: arrow keys nudge selected stop or values by 1 (Shift = 10).
- Random button creates a pleasant random gradient (harmonious hues) or shadow.
- The URL hash stores the current state for sharing.
- Undo/Redo (Ctrl/Cmd+Z, Shift+Ctrl/Cmd+Z).

EDGE CASES
- At least 2 colour stops; stops at the same position are allowed (hard edges).
- Copy falls back to selecting the text if the Clipboard API is not available.
- Generated CSS must be valid and formatted neatly (one layer per line for shadows).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: preview on top, controls below in collapsible sections; stop handles have 44px touch targets.
- All controls labelled; colour stops focusable and adjustable via keyboard.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save the last gradient and shadow in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

### 50. Pixel Art Editor

**Category:** Design & Creative Tools
**Core purpose:** Draw pixel art on a grid with classic tools, layers of undo, and PNG export at any scale.

```text
Build a "Pixel Art Editor" web widget.

LAYOUT
- Left toolbar (vertical): Pencil, Eraser, Fill bucket, Line, Rectangle (outline/filled), Ellipse, Eyedropper, Mirror drawing toggle (horizontal/vertical symmetry), and Move/Pan.
- Centre: the canvas grid (sizes 16×16, 32×32, 64×64, or custom up to 128×128) on a checkerboard transparency background, with optional grid lines.
- Right panel: current colour (big swatch with colour picker and hex field), a palette of 16 preset colours plus "recent colours", and a preview window showing the art at actual size and 4×.
- Top bar: New (asks size), Undo, Redo, Zoom (−, %, +), Clear, Export PNG (scale 1×–32×), Export/Import project (JSON), and a frames strip toggle.
- Optional frames strip at the bottom for simple animation: add/duplicate/delete frames, onion skin toggle, FPS slider, and a play preview; export as a horizontal sprite sheet PNG.

VISUAL STYLE
- Dark editor theme: background #1E1E24, panels #2A2A33, active tool highlighted with accent #F472B6.
- Crisp pixels: canvas uses image-rendering: pixelated and draws exact squares; grid lines 1px rgba(255,255,255,0.08).
- Hover shows a cell outline in the current colour.

TOOLS & RULES
- Pencil and eraser draw continuous lines when moving fast (fill the gap between pointer samples with Bresenham's line algorithm).
- Fill bucket uses an iterative flood fill on same-colour regions (4-way).
- Line, rectangle, and ellipse show a live preview while dragging and commit on release; Shift constrains to 45° lines / squares / circles.
- Eyedropper picks the colour under the pointer (Alt key temporarily switches to it).
- Undo/redo history of at least 100 steps (store diffs, not full copies, for large canvases).

INTERACTIONS
- Mouse and touch drawing (Pointer Events); two-finger pinch to zoom and drag to pan on touch; scroll wheel zooms around the pointer.
- Keyboard shortcuts: B pencil, E eraser, G fill, L line, R rectangle, O ellipse, I eyedropper, X swap primary/secondary colour, Ctrl/Cmd+Z/Y undo/redo, [ and ] change zoom.
- Right-click draws with the secondary colour.

EDGE CASES
- Changing canvas size asks whether to crop or scale the existing art.
- Import validates the JSON and shows an error for bad files.
- Export at large scales must still be fast (draw scaled with imageSmoothingEnabled = false).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: toolbar becomes a bottom bar with icons; panels open as sheets.
- All tools are buttons with labels and tooltips showing shortcuts; current tool and colour announced politely.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, no external requests.
- Autosave the current project in localStorage (try/catch).
```

[⬆ Back to top](#table-of-contents)

---

## Repository layout

```
README.md                  ← this file, with all prompts
LICENSE                    ← MIT licence
prompts/
  01-data-visualization/   (1–7)
  02-calculators-finance/  (8–14)
  03-health-fitness/       (15–20)
  04-productivity/         (21–27)
  05-simulations-science/  (28–34)
  06-learning-aids/        (35–41)
  07-micro-games/          (42–47)
  08-design-creative/      (48–50)
```

Each folder holds one file per widget, for example `prompts/01-data-visualization/01-budget-sankey-flow-builder.md` or `prompts/08-design-creative/50-pixel-art-editor.md`. The files hold the same prompts as this README, so you can link to a single prompt or browse by folder.

## Contributing

New prompts are welcome. Please follow the same structure: **Category**, **Core purpose**, and a prompt with LAYOUT, VISUAL STYLE, INTERACTIONS (and any rules or physics), EDGE CASES, RESPONSIVENESS & ACCESSIBILITY, and TECHNICAL sections.

## Licence

Released under the [MIT License](LICENSE). Anyone can use, copy, change and share these prompts, for personal or commercial work.
