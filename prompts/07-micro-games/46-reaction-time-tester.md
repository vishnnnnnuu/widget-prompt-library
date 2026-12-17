# Reaction Time Tester

**Category:** Micro-Games
**Core purpose:** Measure reaction speed over five rounds and compare against your past results.

```text
Build a "Reaction Time Tester" game as a web widget.

LAYOUT
- One big full-width click area (at least 60% of the viewport height) that changes colour by state, with large centred text.
- Under it: a results strip showing the 5 round times of the current run, average, best, and a histogram of all past attempts with a marker for the current average.
- Mode chips: Visual (colour change), Audio (beep, screen stays dark), Choice (left or right — press the side that lights up).

STATES & VISUAL STYLE
- Idle: blue #2B87D1 — "Click or press Space to start".
- Waiting: red #CE2636 — "Wait for green…" (random delay 1.5–5 seconds).
- Go: green #4BDB6A — "CLICK!"
- Result: blue — big number "247 ms" with a short label (e.g. "Faster than average"), then "Click to continue".
- Too soon: orange #F59E0B — "Too soon! Click to try again" (that round does not count).
- Huge bold text (clamp(32px, 8vw, 72px)), smooth background colour transitions except the instant switch to green (no transition, for accuracy).

TIMING
- Measure with performance.now() from the moment the green frame is painted: switch colour, then take the start timestamp inside a requestAnimationFrame callback.
- Use pointerdown (not click) and keydown for the fastest response.
- A run is 5 valid rounds; show the average and a comparison to the user's previous runs.

INTERACTIONS
- Space, Enter, mouse, or touch all work.
- "Reset history" button with confirmation.
- Choice mode: two halves; one lights green; pressing the wrong side or arrow key counts as an error, shown in results.

EDGE CASES
- Holding a key down must not trigger repeated presses (ignore key repeat).
- Leaving the tab during waiting cancels that round.
- Times under 100 ms are flagged as "Probably anticipated" and not counted.

RESPONSIVENESS & ACCESSIBILITY
- Works full-screen on phones; large target.
- State changes announced via aria-live; audio mode supports people who prefer sound; never use flashing faster than 3 times per second.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, Web Audio for the beep, no external requests.
- Save all attempts (last 200) in localStorage (try/catch).
```
