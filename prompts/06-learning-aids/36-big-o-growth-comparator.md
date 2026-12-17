# Big-O Growth Comparator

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
