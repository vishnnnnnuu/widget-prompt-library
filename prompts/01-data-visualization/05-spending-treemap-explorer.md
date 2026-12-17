# Spending Treemap Explorer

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
