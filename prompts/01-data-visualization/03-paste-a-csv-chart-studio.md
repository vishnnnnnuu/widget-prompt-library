# Paste-a-CSV Chart Studio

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
