# HIIT Interval Timer

**Category:** Health & Fitness
**Core purpose:** A full-screen workout timer for work/rest intervals with rounds, sounds, and a clear visual countdown.

```text
Build a "HIIT Interval Timer" web widget for workouts with work and rest intervals.

LAYOUT
- Setup screen: preset cards (Tabata 20/10 × 8, EMOM 60s × 10, Custom) and fields for Prepare time, Work time, Rest time, Rounds, Sets, and Rest between sets. Optional list of exercise names per round (e.g. "Burpees, Squats, Push-ups") that cycles.
- Timer screen (fills the viewport): a huge countdown (mm:ss) in the centre inside a circular progress ring, the current phase label (PREPARE / WORK / REST) above it, the current exercise name below, and "Round 3/8 · Set 1/2" at the bottom.
- Controls: Pause/Resume (big, centre bottom), Skip forward, Back, Stop (asks to confirm), and a mute toggle.
- A thin timeline bar along the very bottom shows all intervals as coloured segments with a moving marker.

VISUAL STYLE
- The whole background colour changes by phase so it is visible from across the room: Prepare = #F59E0B (amber), Work = #DC2626 (red), Rest = #16A34A (green), Done = #2563EB (blue). Text is white with strong contrast.
- Countdown digits use a heavy, tabular font (system UI, weight 800) at clamp(96px, 30vw, 280px).
- Ring stroke 12px, rounded caps, animates smoothly every frame.

TIMING RULES
- Use performance.now() and requestAnimationFrame for drift-free timing; derive remaining time from timestamps, never by counting ticks.
- Keep timing correct if the tab is in the background (recompute on visibilitychange).
- Beep (Web Audio API oscillator) at 3, 2, 1 seconds before each phase change and a longer tone when a phase starts; a triple tone when finished.
- Use the Screen Wake Lock API while running (if supported) so the screen stays on.

INTERACTIONS
- Space = pause/resume, Right arrow = skip, Left arrow = back, M = mute, Esc = stop.
- Tapping anywhere on the timer screen (except buttons) toggles pause.
- Finished screen shows total workout time, rounds done, and a "Repeat" button.
- Custom setups can be saved as named presets.

EDGE CASES
- Rest time 0 skips rest phases cleanly.
- Values must be ≥ 1 second (work) and ≥ 0 (rest); validate inline.
- Pausing and resuming must not lose or add time.
- Show the total workout length on the setup screen before starting.

RESPONSIVENESS & ACCESSIBILITY
- Works in portrait and landscape; in landscape the ring sits left and labels right.
- Phase changes are announced via aria-live; all buttons have labels; respect prefers-reduced-motion (no pulsing, ring still updates).

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, Web Audio for sounds (no audio files), no network requests.
- Save presets in localStorage (try/catch).
```
