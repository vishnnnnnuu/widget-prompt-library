# Eisenhower Priority Matrix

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
