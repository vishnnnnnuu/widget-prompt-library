# Sleep Cycle Calculator

**Category:** Health & Fitness
**Core purpose:** Suggest bedtimes or wake-up times that line up with full 90-minute sleep cycles.

```text
Build a "Sleep Cycle Calculator" web widget that suggests bedtimes or wake-up times based on 90-minute sleep cycles.

LAYOUT
- Mode switch at the top: "I want to wake up at…" / "I'm going to bed at…" / "I'm going to bed now".
- A large time picker (hour and minute wheels or two dropdowns, 12h/24h toggle).
- Setting: "Time to fall asleep" slider (0–45 min, default 15).
- Results: 4–6 suggestion cards in a row, each showing a time, the number of cycles, and total sleep hours ("10:45 PM · 6 cycles · 9 h"). The recommended range (5–6 cycles) is highlighted with a "Best" badge.
- A horizontal night timeline under the cards shows sleep cycles as repeating wave shapes from bedtime to wake time for the selected card.

VISUAL STYLE
- Night theme: background gradient #0B1028 → #1B2250 with a subtle star field (small dots, slow twinkle).
- Cards: frosted glass (rgba(255,255,255,0.08), backdrop blur 12px), 16px radius, white text.
- Accent moon yellow #FDE68A for the "Best" badge and selection outline.
- Large, light time digits.

RULES
- Wake-up mode: bedtime = wake time − (cycles × 90 min) − fall-asleep time, for cycles 6, 5, 4, 3.
- Bedtime mode: wake time = bedtime + fall-asleep time + cycles × 90 min, for cycles 3 to 6.
- Handle crossing midnight correctly and show "(next day)" where needed.
- "Bed now" uses the current local time and updates every minute.

INTERACTIONS
- Selecting a card animates the timeline to that night.
- "Set reminder" copies a text line ("Bedtime 10:45 PM for 6 cycles") to the clipboard with a toast.
- Keyboard: arrow keys change the time picker; Enter selects a card.

EDGE CASES
- Fall-asleep time of 0 works.
- 12h/24h toggle never changes the underlying time.
- Note under results: "Cycle length varies from person to person; 90 minutes is an average."

RESPONSIVENESS & ACCESSIBILITY
- Cards wrap into a 2-column grid on mobile; the timeline scrolls horizontally if needed.
- All controls labelled; cards are buttons with aria-pressed; the star animation stops with prefers-reduced-motion.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Remember mode, time, and settings in localStorage (try/catch).
```
