# Meeting Cost Ticker

**Category:** Productivity Tools
**Core purpose:** Show the live cost of a meeting as it runs, based on attendees and their pay.

```text
Build a "Meeting Cost Ticker" web widget that shows, in real time, how much a meeting is costing.

LAYOUT
- Setup panel: list of attendee groups, each with Role name, Number of people, and Yearly salary (or Hourly rate toggle). Default groups: Engineers ×4, Manager ×1, Designer ×1. Currency selector.
- Big ticker display: the running cost in huge digits ("₹3,482.15"), elapsed time under it ("00:23:41"), and the cost per minute.
- Controls: Start, Pause, Reset.
- Fun comparisons under the ticker that change as the cost grows, e.g. "= 58 cups of coffee", "= 1 new phone", using a built-in list of items with prices that the user can edit.
- An optional "Agenda" checklist on the side; ticking items shows the cost at the moment each item was finished.

VISUAL STYLE
- Bold, slightly cheeky style: dark background #0A0A0A, ticker digits in bright green #22C55E using a monospace font, like a stock ticker.
- The digits roll smoothly (odometer effect) as values change.
- As cost crosses thresholds (set by user, default 5,000 and 10,000), the digits turn amber, then red, with a short pulse.

RULES
- Hourly rate from salary = salary / (working hours per year; default 2,080, editable).
- Cost per second = sum over groups of people × hourly rate / 3600.
- Timing is based on timestamps, not intervals, so it stays accurate when the tab is hidden.

INTERACTIONS
- Space toggles start/pause.
- "Copy summary" copies "Meeting: 47 min · 6 people · cost ₹6,920" to the clipboard.
- A "Presentation mode" button hides the setup and shows only the ticker full screen.

EDGE CASES
- No attendees: Start is disabled with a hint.
- Salary fields accept large numbers with separators; negative values rejected.
- Display caps at 2 decimals; long running meetings (8+ hours) still format correctly.

RESPONSIVENESS & ACCESSIBILITY
- Ticker font scales with viewport (clamp(48px, 14vw, 160px)).
- Values announced at most once per minute via aria-live (not every tick). Respect prefers-reduced-motion (no rolling digits, plain updates).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save attendee setup and comparison items in localStorage (try/catch).
```
