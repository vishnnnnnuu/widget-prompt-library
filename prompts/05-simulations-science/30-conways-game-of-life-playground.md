# Conway's Game of Life Playground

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
