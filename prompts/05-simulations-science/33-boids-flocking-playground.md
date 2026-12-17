# Boids Flocking Playground

**Category:** Simulations & Science
**Core purpose:** Watch flocking emerge from three simple rules and tune them live.

```text
Build a "Boids Flocking Playground" web widget that simulates bird-like flocking.

LAYOUT
- Full-screen canvas with a translucent control panel in the top-left (collapsible).
- Controls: Number of boids (50–1,500), Separation, Alignment, Cohesion (0–3 each), Visual range, Max speed, Edge behaviour (wrap / bounce / avoid), Show visual range circles (debug), Trail length.
- Toggle "Predator": the mouse pointer becomes a predator that boids flee from; click to drop up to 5 obstacles (circles) that boids steer around.
- Preset buttons: Calm flock, Swarm, Schooling fish, Chaos.

VISUAL STYLE
- Twilight sky background gradient #1E1B4B → #0F172A.
- Boids are small triangles pointing in their direction of travel, coloured by heading (hue = angle) or by speed (toggle).
- Optional short motion trails with fading alpha.
- Obstacles as soft dark circles with a light outline.

SIMULATION
- Classic Reynolds rules: separation (steer away from close neighbours), alignment (match average heading), cohesion (move toward average position), each weighted by its slider, plus obstacle and predator avoidance.
- Use a uniform spatial grid for neighbour lookups so 1,500 boids run smoothly.
- Fixed time step updates, independent of frame rate; clamp speed and steering force.

INTERACTIONS
- Sliders update behaviour instantly.
- Click and hold empty space (when not in predator mode) to create a temporary attractor that pulls the flock.
- "Highlight one boid" button picks a random boid, colours it white, and shows its neighbours and rule vectors.
- Keyboard: Space pause, H hide panel.

EDGE CASES
- Changing the number of boids adds or removes boids smoothly without restarting.
- Very high cohesion with low separation should not produce NaN positions (guard divisions by zero distances).
- Pause when the tab is hidden.

RESPONSIVENESS & ACCESSIBILITY
- Touch support: tap to add an obstacle, drag as predator.
- Panel controls are labelled and keyboard accessible; a short explanation of the three rules sits in the panel; prefers-reduced-motion starts paused with trails off.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, no external requests.
```
