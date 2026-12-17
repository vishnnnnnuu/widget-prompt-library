# Neon Snake

**Category:** Micro-Games
**Core purpose:** The classic snake game with a neon look, smooth movement, and increasing speed.

```text
Build a "Neon Snake" game as a web widget.

LAYOUT
- Header: Score, High score, Speed level, and a Pause button.
- Main: a square play field (20 × 20 grid by default; settings offer 15, 20, 30).
- Start screen overlay: title, "Press Space or tap to start", and options: Walls (solid / wrap around), Speed (Slow, Normal, Fast).
- Game over overlay: score, high score (with "New record!" badge), Play again.
- On touch devices: a semi-transparent 4-way direction pad under the field, plus swipe support on the field.

VISUAL STYLE
- Neon arcade: background #05010F with a faint grid, snake body in a gradient from #22D3EE (head) to #A855F7 (tail) with glow (canvas shadowBlur), food as a pulsing pink #F472B6 orb.
- Occasionally (every ~8 foods) a golden bonus orb appears for 5 seconds with a shrinking ring timer; worth 5 points.
- Score pops show "+1" floating up.

GAME LOGIC
- Fixed-step game loop (e.g. 8 moves/second at start, +0.5 moves/second every 5 foods, capped at 20) separate from rendering; render with interpolation so motion looks smooth at 60 fps.
- Input buffer of up to 2 queued turns so fast key presses are not lost; ignore direct reversals (left while moving right).
- Food never spawns on the snake. Self-collision (and wall collision in solid mode) ends the game.

INTERACTIONS
- Arrow keys / WASD to turn, Space or P to pause, Enter to restart.
- Swipe on the field or use the D-pad on touch devices.
- The game auto-pauses when the tab is hidden or the window loses focus.

EDGE CASES
- The snake filling the whole board is a win ("Perfect game!").
- Window resize keeps the grid square and centred.
- Pausing and resuming does not cause a jump in position.

RESPONSIVENESS & ACCESSIBILITY
- Field size = min(90vw, 70vh, 600px).
- Score changes and game over announced via aria-live; all buttons labelled; reduced motion turns off glow pulses and score pops.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D (devicePixelRatio aware), Web Audio blips (mutable), no external requests.
- Save high score and settings in localStorage (try/catch).
```
