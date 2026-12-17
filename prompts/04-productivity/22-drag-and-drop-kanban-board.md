# Drag-and-Drop Kanban Board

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
