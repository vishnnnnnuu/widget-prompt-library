# Pomodoro Focus Timer with Task Queue

**Category:** Productivity Tools
**Core purpose:** Work in focused 25-minute blocks, track which task each block went to, and see daily focus stats.

```text
Build a "Pomodoro Focus Timer with Task Queue" web widget.

LAYOUT
- Centre: a large circular timer (mm:ss) inside a progress ring, with the mode above it: Focus, Short break, Long break. Three mode tabs let the user switch manually.
- Under the timer: Start/Pause (primary), Reset, and Skip buttons.
- Right panel (below on mobile): "Task queue" list. Each task has a checkbox, title, estimated pomodoros (1–8, shown as small tomato dots), and completed pomodoros (filled dots). The top unchecked task is the "current task" and is shown under the timer ("Now: Write report").
- Footer stats: today's focus minutes, pomodoros done, and a 7-day mini bar chart.
- Settings drawer: focus length (default 25), short break (5), long break (15), long break every N pomodoros (4), auto-start breaks, auto-start focus, sound on/off.

VISUAL STYLE
- Background colour shifts by mode: Focus #BA4949 (warm red), Short break #38858A (teal), Long break #397097 (blue). Content sits on slightly lighter translucent cards (rgba(255,255,255,0.1)) with white text.
- Big bold digits (clamp(64px, 18vw, 120px)), rounded 12px buttons, primary button white with coloured text.
- Background colour transition 800ms.

BEHAVIOUR
- Drift-free timing based on timestamps; correct after the tab was hidden.
- The browser tab title shows the remaining time and mode ("12:04 · Focus").
- At the end of a focus block: play a soft bell (Web Audio), add a completed pomodoro to the current task, and move to a short or long break.
- Optional desktop notification when a block ends (ask for permission only when the user turns it on).

INTERACTIONS
- Add tasks with Enter; drag to reorder; double-click to rename; delete with ×; "Clear finished" button.
- Keyboard: Space start/pause, R reset, S skip, N focus the new task field.
- Clicking a task makes it the current task.

EDGE CASES
- Skipping a focus block does not count it as completed.
- Changing settings while running applies from the next block (show a small note).
- No tasks: the timer still works; "Now:" line reads "No task selected".
- Day rollover at local midnight resets today's stats and keeps history (last 30 days).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: one column, task list under the timer; buttons at least 44px tall.
- Mode changes announced with aria-live; all controls labelled; respect prefers-reduced-motion (no colour fade, instant switch).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist tasks, settings, and history in localStorage (try/catch).
```
