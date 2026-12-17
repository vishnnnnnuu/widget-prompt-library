# Time Zone Overlap Planner

**Category:** Interactive Data Visualizations
**Core purpose:** Find the best meeting hours across several cities by seeing working hours side by side.

```text
Build a "Time Zone Overlap Planner" web widget that lines up 24-hour timelines for several cities and highlights the hours when everyone is in working hours.

LAYOUT
- Header: title, a date picker (defaults to today), and a 12h/24h toggle.
- Main area: one horizontal row per city. Each row shows: city name, UTC offset ("UTC+5:30"), current local time (live), and a 24-cell hour strip.
- The rows are aligned so that each column is the same moment in time. A vertical "now" line crosses all rows.
- A highlighted "overlap band" spans all rows where every city is inside its working hours.
- Bottom: "Best slots" list showing up to 3 suggested meeting windows, e.g. "15:30–17:30 Bengaluru · 11:00–13:00 London · 06:00–08:00 New York".
- "+ Add city" search input with autocomplete.

VISUAL STYLE
- Each hour cell coloured by local time of day: night (00–06) deep indigo #1E2A5A, morning (06–09) soft blue #9CC3F5, working hours (default 09–18) bright #FFFFFF with a green top border, evening (18–22) amber #F4C38A, late (22–24) indigo.
- Overlap band: translucent green (#22C55E at 18%) with a solid green outline.
- The local hour number is printed small inside each cell.
- Rounded cards, 8px radius, clean sans-serif.

DATA
- Include a built-in list of at least 60 major cities with IANA time zone names (e.g. "Asia/Kolkata", "Europe/London", "America/New_York").
- Compute offsets with Intl.DateTimeFormat for the selected date so daylight saving time is always right. Never hard-code offsets.

INTERACTIONS
- Drag a city row's handle to reorder. The first row is the "home" city and sets the column order.
- Click a city's working-hours label to edit start and end hour (two dropdowns); the overlap recalculates live.
- Hover any column: a tooltip lists the local time in every city for that moment.
- Click a column to select a meeting start; shift+click to extend the selection; a "Copy times" button copies a plain-text summary for all cities.
- Remove a city with ×. Default cities on first load: Bengaluru, London, New York.
- The "now" line moves every minute.

EDGE CASES
- Half-hour and 45-minute offsets (India, Nepal) must align correctly: render the strip in 15-minute units under the hood.
- No overlap at all: show "No shared working hours" and suggest the slot with the most cities available.
- Dates where a city changes daylight saving time: show a small "DST change" badge on that row.
- Maximum 8 cities; disable "Add" with a tooltip when the limit is reached.
- Search with no match shows "No city found".

RESPONSIVENESS & ACCESSIBILITY
- On narrow screens, the hour strips scroll horizontally together (synchronised scroll) while city labels stay fixed on the left.
- Each cell has an aria-label ("London, 14:00, working hours"). The best-slot list is plain text and fully readable.
- Colour is backed by text: working hours cells also show a small dot.

TECHNICAL
- One self-contained HTML file, vanilla JS, no external requests or libraries.
- Save cities, working hours, and format choice in localStorage (try/catch).
```
