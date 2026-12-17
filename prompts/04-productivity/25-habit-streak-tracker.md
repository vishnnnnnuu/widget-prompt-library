# Habit Streak Tracker

**Category:** Productivity Tools
**Core purpose:** Tick off daily habits, keep streaks alive, and see a week-at-a-glance grid.

```text
Build a "Habit Streak Tracker" web widget for building daily habits.

LAYOUT
- Header: today's date and a progress ring showing "3 of 5 habits done today".
- Main: a list of habit rows. Each row: an emoji/icon picker, habit name, current streak with a flame icon ("🔥 12"), and 7 circles for the current week (Mon–Sun). Today's circle is larger.
- "+ New habit" button opens a form: name, icon (choose from 24 built-in emoji), colour, and schedule (every day, or chosen weekdays, or X times per week).
- A detail view when clicking a habit name: monthly calendar with done days filled, longest streak, completion rate, and an edit/delete area.

VISUAL STYLE
- Warm, motivating style: background #FFFBF5, rows as white cards with 14px radius.
- Each habit uses its own colour to fill completed circles; incomplete circles are outlined; days not scheduled show a small dash.
- Completing a habit plays a small pop animation and the flame wiggles when the streak increases.
- Dark mode supported.

STREAK RULES
- Daily habits: streak = consecutive scheduled days done, counting back from today (today may still be pending without breaking the streak).
- Weekday habits: unscheduled days are skipped (they do not break the streak).
- X-times-per-week habits: streak counts consecutive weeks that met the target; the row shows "2/3 this week".

INTERACTIONS
- Tap any circle in the current week to toggle done (past days included, future days disabled).
- Drag rows to reorder.
- "All done today!" celebration (confetti, 1.2s) when every habit scheduled for today is done.
- Archive a habit (hides it but keeps history) or delete permanently with confirmation.

EDGE CASES
- No habits: empty state with 3 suggested habits to add in one tap (Drink water, Read 10 pages, Walk 20 minutes).
- Date logic uses the local calendar date; changing day while the page is open refreshes the view.
- Editing a habit's schedule recalculates streaks from history.

RESPONSIVENESS & ACCESSIBILITY
- Mobile-first one column; on wide screens, the detail view opens beside the list.
- Circles are buttons with labels ("Read 10 pages, Wednesday, done"). Streak changes announced politely.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Persist habits and history in localStorage (try/catch); keep at least 1 year of history.
```
