# Solar System Orbit Simulator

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
