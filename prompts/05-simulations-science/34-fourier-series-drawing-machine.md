# Fourier Series Drawing Machine

**Category:** Simulations & Science
**Core purpose:** Draw any shape and watch rotating circles (epicycles) redraw it using a Fourier series.

```text
Build a "Fourier Series Drawing Machine" web widget: the user draws a closed shape, and chained rotating circles trace it back using the discrete Fourier transform.

LAYOUT
- Main canvas split into two modes:
  - Draw mode: the user draws a single continuous path with mouse or finger.
  - Play mode: epicycles (a chain of rotating circles, each attached to the tip of the previous one) trace the drawing.
- Controls: Mode switch (Draw / Play), "Number of circles" slider (1 to all), Speed slider, Show circles toggle, Show trace toggle, Clear.
- Preset shapes: Heart, Star, Square, Treble clef–like squiggle, and "Your name" (type text → it samples the outline of the text drawn on a hidden canvas).
- Small side chart: amplitude of each frequency (bar chart, sorted).

VISUAL STYLE
- Dark blueprint background #0A1428 with a faint grid.
- Circles drawn as thin rgba(255,255,255,0.25) outlines with radius lines; the final tip leaves a glowing trace in #FBBF24 (amber).
- The user's original drawing shows as a faint dashed line for comparison.

MATHS
- Resample the drawn path to N evenly spaced points (N = 256 by default).
- Treat points as complex numbers and compute the DFT (O(N²) is fine for N ≤ 512).
- Sort terms by amplitude (largest first). In play mode, sum the first K terms at time t to place each circle.
- One full loop of the drawing = one full turn of the base frequency.

INTERACTIONS
- Lowering the circle count shows a rough approximation that improves as circles are added — make this change live while playing.
- Hover the amplitude chart to highlight that circle in the chain.
- Keyboard: Space play/pause, D draw mode, C clear.

EDGE CASES
- Very short or empty drawings: show "Draw a longer shape".
- Open paths are closed automatically by joining the end to the start.
- Resizing keeps the drawing centred and scaled.

RESPONSIVENESS & ACCESSIBILITY
- Touch drawing supported (prevent page scroll while drawing on the canvas).
- Short explanation text beneath the canvas; all controls labelled; prefers-reduced-motion starts paused.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, devicePixelRatio aware, no external requests.
```
