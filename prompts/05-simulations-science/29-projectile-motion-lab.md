# Projectile Motion Lab

**Category:** Simulations & Science
**Core purpose:** Launch projectiles at any angle and speed, compare paths, and read range, height, and flight time.

```text
Build a "Projectile Motion Lab" web widget for learning physics.

LAYOUT
- Main canvas: side view with ground, a launcher (a small cannon that rotates with the angle), a grid with metre markings on both axes, and a target flag that can be dragged along the ground.
- Control panel: Launch speed (1–100 m/s), Angle (0–90°), Launch height (0–50 m), Gravity preset (Earth 9.81, Moon 1.62, Mars 3.71, Jupiter 24.79, Custom), Air resistance toggle with drag coefficient slider.
- Buttons: Launch, Clear paths, Slow motion toggle (0.25×).
- Live readout card: time of flight, max height, range, and impact speed — both predicted (formula, no drag) and measured (from the simulation).

VISUAL STYLE
- Clean textbook look: sky gradient #E0F2FE → #FFFFFF, grass strip #86EFAC, grid lines #CBD5E1.
- Each launch draws a trajectory in a new colour from a palette and keeps it (up to 8), labelled with its angle and speed.
- The projectile is a small dark ball with a velocity arrow (blue) and, optionally, separate x/y component arrows (red/green).
- A dashed marker shows the peak with its height label.

PHYSICS
- No drag: use the exact equations of motion.
- With drag: numerically integrate with fixed small time steps (e.g. 1/240 s) using quadratic drag F = −k·v·|v|, independent of frame rate.
- Stop at ground contact; interpolate the exact landing point.

INTERACTIONS
- Drag on the cannon to set angle and speed directly (drag length = speed); the sliders update.
- A dotted preview arc shows the predicted path before launch.
- Hitting the target flag shows a "Bullseye!" burst and counts hits.
- "Best angle" button sweeps angles and reports the angle with the longest range for the current settings (45° without drag and height 0; less with drag).
- Hover a path to show its values in a tooltip.

EDGE CASES
- Angle 90°: straight up and down, range 0.
- Speed 0: nothing launches; show a hint.
- Paths that go off-screen: the view auto-zooms out to fit all paths.

RESPONSIVENESS & ACCESSIBILITY
- Canvas keeps a 16:9 ratio; on mobile the controls move below and become large sliders.
- Readouts are text with aria-live updates after each launch; all controls labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, requestAnimationFrame loop, no external requests.
```
