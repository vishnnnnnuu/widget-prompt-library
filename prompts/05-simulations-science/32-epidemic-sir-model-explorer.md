# Epidemic SIR Model Explorer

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
