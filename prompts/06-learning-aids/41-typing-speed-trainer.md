# Typing Speed Trainer

**Category:** Learning Aids
**Core purpose:** Measure typing speed and accuracy with live feedback and a per-key error heatmap.

```text
Build a "Typing Speed Trainer" web widget.

LAYOUT
- Top: mode chips — Time (15s, 30s, 60s, 120s), Words (10, 25, 50, 100), Quote; and options: Punctuation, Numbers.
- Main: the text to type in large monospace-style lines (3 lines visible, auto-scrolling). Typed correct characters turn bright, wrong characters turn red with a red underline, the caret is a smooth blinking bar that glides between characters.
- Live stats above the text (shown only while typing): WPM, accuracy %, and time left or words left.
- Results screen: big WPM and accuracy, raw WPM, characters (correct/incorrect/extra/missed), consistency %, a line chart of WPM per second, and a keyboard heatmap showing which keys had the most errors.
- History: last 20 results with a personal best badge.

VISUAL STYLE
- Minimal, focused dark theme: background #1C1D22, untyped text #646669, typed correct #D1D0C5, errors #CA4754, caret and accent #E2B714 (gold).
- Big readable font (clamp(20px, 2.4vw, 32px)); everything else fades during a test.
- Light theme option.

RULES
- Word list: embed the 200 most common English words; quotes: embed 20 short public-domain quotes.
- WPM = (correct characters / 5) / minutes. Raw WPM counts all typed characters.
- The test starts on the first key press; Tab+Enter restarts; Esc opens a quick menu.
- Backspace can fix mistakes within the current word (option to allow going back to previous words).

INTERACTIONS
- Smooth caret movement (CSS transform, 80ms).
- Focus is kept on a hidden input so mobile keyboards work; tapping the text area focuses it.
- A warning badge shows when Caps Lock is on.
- Results chart has hover tooltips.

EDGE CASES
- Losing focus pauses with a "Click or press any key to continue" overlay.
- Extra characters typed at the end of a word are shown in dark red and counted as errors.
- Pasting is blocked during a test.
- Very fast typists (200+ WPM) must not cause lag: render with minimal DOM updates.

RESPONSIVENESS & ACCESSIBILITY
- Works on mobile with on-screen keyboards (the text area shows 2 lines).
- Results are text with headings; live stats announced only at the end; prefers-reduced-motion disables caret glide.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save settings and history in localStorage (try/catch).
```
