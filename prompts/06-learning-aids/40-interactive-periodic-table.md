# Interactive Periodic Table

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
