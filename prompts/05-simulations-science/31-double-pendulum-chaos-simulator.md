# Double Pendulum Chaos Simulator

**Category:** Simulations & Science
**Core purpose:** Show how tiny changes produce completely different motion in a double pendulum.

```text
Build a "Double Pendulum Chaos Simulator" web widget that shows chaotic motion and sensitivity to starting conditions.

LAYOUT
- Main canvas with the pendulum pivot at the top centre.
- Controls panel: Arm 1 length, Arm 2 length, Mass 1, Mass 2, Gravity, Damping (0–0.05), Start angle 1, Start angle 2, "Number of ghost pendulums" (1–50) and "Angle difference between ghosts" (default 0.001°).
- Buttons: Play/Pause, Reset, Randomise.
- A small side chart: energy over time (to show the integrator keeps it nearly constant when damping is 0).

VISUAL STYLE
- Black background #000000; arms as thin white lines; masses as circles sized by mass.
- The second mass draws a fading trail that cycles through hues (HSL), so the path looks like a light painting.
- Ghost pendulums use the same colours at lower opacity; at first they overlap exactly, then visibly split apart — this is the main "wow" moment.

PHYSICS
- Use the standard double pendulum equations of motion and integrate with RK4 at a fixed time step (e.g. 1/500 s, several sub-steps per frame) so motion is stable and frame-rate independent.
- Damping multiplies angular velocities by (1 − damping × dt).

INTERACTIONS
- Drag either mass to set the starting angles while paused (or drag pauses the simulation).
- Trail length slider (0 to 2,000 points) and "Clear trail" button.
- Click "Show divergence" to plot the angle difference between the first and last ghost over time on a log scale.
- Keyboard: Space play/pause, R reset.

EDGE CASES
- Extreme values (very light second mass, long arms) must not explode numerically; cap the time step and clamp lengths to sensible ranges.
- Window resize scales the drawing so the pendulum always fits.
- Pause rendering when the tab is hidden.

RESPONSIVENESS & ACCESSIBILITY
- Canvas square on mobile, wide on desktop; controls collapse into a bottom sheet on small screens.
- Describe the idea in a short text under the canvas ("Each ghost starts 0.001° apart…"); all controls labelled; prefers-reduced-motion starts paused.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, no external requests.
```
