# Sorting Algorithm Visualizer

**Category:** Learning Aids
**Core purpose:** Watch sorting algorithms work step by step, with comparisons, swaps, and code highlighting.

```text
Build a "Sorting Algorithm Visualizer" web widget.

LAYOUT
- Top bar: algorithm selector (Bubble, Selection, Insertion, Merge, Quick, Heap, Counting), array size slider (5–200), speed slider, data pattern dropdown (Random, Nearly sorted, Reversed, Few unique), and buttons: Shuffle, Play/Pause, Step back, Step forward.
- Main: a bar chart where each bar's height is its value.
- Right panel: pseudocode of the selected algorithm with the current line highlighted, plus live counters: Comparisons, Swaps/writes, Elapsed steps.
- Bottom: a short description of the algorithm and its time and space complexity (best/average/worst).
- "Race mode" toggle shows 2–4 algorithms side by side on the same starting data.

VISUAL STYLE
- Bars in neutral slate #94A3B8; bars being compared turn amber #F59E0B; bars being swapped/written turn red #EF4444; bars in final position turn green #22C55E. The pivot (Quick sort) is purple #8B5CF6.
- Dark mode default: background #0F172A, panels #1E293B; monospace pseudocode.
- Above 60 bars, hide value labels; below, show values on the bars.

IMPLEMENTATION
- Each algorithm runs ahead of time and records a list of steps (compare i,j / swap i,j / overwrite i,value / mark sorted i / pseudocode line). The player then animates these steps, which makes Step back and Step forward easy.
- Playback speed: 1 to 200 steps per second; at the highest speeds, render several steps per frame.

INTERACTIONS
- Click a bar to edit its value (small popover) while not playing.
- Keyboard: Space play/pause, ←/→ step, S shuffle.
- Optional sound: play a short tone whose pitch maps to the bar value on each comparison (Web Audio, off by default).
- When finished, sweep a green highlight left to right and show "Done: 1,204 comparisons, 611 swaps".

EDGE CASES
- Array size 1 or already sorted arrays finish instantly with correct counters.
- Changing algorithm or size while playing stops and resets cleanly.
- Duplicate values handled by all algorithms (stable algorithms keep order; show "stable" badge).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: pseudocode collapses into a tab below the chart; race mode stacks vertically.
- Counters and status in text with aria-live (throttled); buttons labelled; prefers-reduced-motion defaults to step mode.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, Canvas or SVG bars, no external requests.
```
