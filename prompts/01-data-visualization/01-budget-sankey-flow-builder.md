# Budget Sankey Flow Builder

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
