# Breathing Pacer

**Category:** Health & Fitness
**Core purpose:** Guide calm breathing with an expanding and shrinking shape and simple patterns like box breathing.

```text
Build a "Breathing Pacer" web widget that guides the user through breathing patterns with a smooth expanding and contracting circle.

LAYOUT
- Centre: a large soft circle that grows on inhale, holds, and shrinks on exhale. Inside the circle: the current instruction ("Breathe in", "Hold", "Breathe out") and a seconds countdown.
- Above: pattern selector chips — Box (4-4-4-4), 4-7-8, Relax (4-0-6-0), Custom.
- Below: session length selector (1, 3, 5, 10 minutes), a Start/Pause button, and a progress line showing time left.
- Custom editor (when selected): four number steppers for Inhale, Hold, Exhale, Hold (0–10 s each).

VISUAL STYLE
- Very calm and minimal. Full-page gradient background that slowly shifts between #DCEBFF and #E9E1FF.
- Circle: radial gradient #A5B4FC → #818CF8 with a soft glow ring; a thin outer guide ring shows the maximum size.
- Text in a rounded font stack, large and light (weight 300).
- Dark mode: deep navy #0B1026 background with a softly glowing circle.

BEHAVIOUR
- Inhale: scale from 0.55 to 1.0 with an ease-in-out curve over the inhale seconds. Holds: stay still with a gentle shimmer. Exhale: scale back down.
- Optional soft chime at each phase change (Web Audio sine tone, low volume), off by default with a sound toggle.
- Optional vibration on phase change (navigator.vibrate) on supported phones.
- When the session ends, the circle settles and shows "Well done · 5 minutes · 30 breaths".
- Timing is based on timestamps (performance.now) so it never drifts.

INTERACTIONS
- Space toggles start/pause; Esc stops.
- Changing pattern mid-session asks whether to restart.
- Keep the screen awake with the Wake Lock API while a session runs (if supported).

EDGE CASES
- Custom pattern with all zeros is not allowed; inhale and exhale must be at least 2 seconds.
- Holds of 0 seconds are skipped smoothly.
- If prefers-reduced-motion is set, replace scaling with a slow fill of a progress ring and keep the text guidance.

RESPONSIVENESS & ACCESSIBILITY
- The circle sizes to min(70vw, 60vh); works in portrait and landscape.
- Phase text is announced with aria-live="assertive" only at phase changes. Buttons are clearly labelled.
- Add a small note: "Stop if you feel dizzy."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS (CSS transforms driven by JS timing), no external requests.
- Save the chosen pattern, custom values, and sound setting in localStorage (try/catch).
```
