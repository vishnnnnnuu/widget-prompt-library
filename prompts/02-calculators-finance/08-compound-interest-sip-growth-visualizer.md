# Compound Interest & SIP Growth Visualizer

**Category:** Calculators & Personal Finance
**Core purpose:** Show how a lump sum plus monthly investments grow over time, split into money invested and returns.

```text
Build a "Compound Interest & SIP Growth Visualizer" web widget that calculates and animates how investments grow with compounding.

LAYOUT
- Left control card with labelled sliders, each paired with an editable number field:
  - Starting amount (0 to 1,00,00,000; default 1,00,000)
  - Monthly investment (0 to 5,00,000; default 10,000)
  - Expected yearly return % (1 to 30; default 12, step 0.1)
  - Years (1 to 50; default 15)
  - Yearly step-up of monthly investment % (0 to 25; default 0)
  - Inflation % (0 to 12; default 6) with an "Adjust for inflation" toggle
- Right: three result cards (Total invested, Estimated returns, Final value) above a stacked area chart by year: bottom area = invested, top area = returns.
- Under the chart: a collapsible year-by-year table (Year, Invested to date, Value at year end, Returns).

VISUAL STYLE
- Premium fintech look. Background #F5F7FB, cards white, 16px radius.
- Invested area #93C5FD, returns area #2563EB, final value number in 36px bold.
- A donut chart next to the result cards shows invested vs returns share.
- Dark mode: background #0B1220, cards #121A2B.

CALCULATION RULES
- Monthly compounding: monthly rate r = (1 + yearly%)^(1/12) − 1.
- Monthly investment is added at the start of each month; step-up increases the monthly amount once at the start of each new year.
- Inflation-adjusted values divide by (1 + inflation)^years and the result cards show both "Nominal" and "In today's money" when the toggle is on.
- Format all money with Intl.NumberFormat; support a currency dropdown (INR with Indian lakh/crore grouping, USD, EUR, GBP). INR large values also show a short form ("₹1.2 Cr").

INTERACTIONS
- Any change recalculates instantly; result numbers count up/down smoothly (300ms); the chart morphs between states.
- Hover the chart: crosshair and tooltip with year, invested, value, and returns.
- "Compare scenario" button freezes the current result as a dashed line on the chart so the user can adjust sliders and compare; "Clear comparison" removes it.
- "Doubling time" chip shows the rule-of-72 estimate and the exact doubling time.

EDGE CASES
- Starting amount and monthly investment both 0: show an empty state ("Add an amount to see growth").
- Typed values outside slider ranges are clamped with a short message.
- Return of 0% must still work (no division by zero) and show a flat line.
- Very large results must not overflow the cards (use the short form and shrink font as needed).

RESPONSIVENESS & ACCESSIBILITY
- Under 900px, controls stack above results; sliders become full width with large 24px thumbs for touch.
- All sliders have accessible names and values; the chart has an aria-label summary; the table is a real table.
- Add a small note: "For learning only. Returns are not guaranteed."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG charts computed by hand, no network requests.
- Remember the last inputs in localStorage (try/catch).
```
