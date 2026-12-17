# FIRE Runway Calculator

**Category:** Calculators & Personal Finance
**Core purpose:** Estimate when savings could cover living costs ("financial independence") and how long the money lasts.

```text
Build a "FIRE Runway Calculator" web widget that estimates the age at which someone could reach financial independence and shows how long their money would last after.

LAYOUT
- Input card with grouped fields:
  - You: Current age, Target retirement age (optional), Life expectancy (default 85).
  - Money: Current investments, Monthly savings, Yearly savings increase %.
  - Spending: Current monthly expenses, Expected spending change after retirement %.
  - Assumptions: Return before retirement %, Return after retirement %, Inflation %, Safe withdrawal rate % (default 4).
- Result hero: "You could reach FI at age 47" with the FI number ("₹4.2 Cr needed") and a progress ring for "% of FI number reached today".
- Main chart: portfolio value by age from today to life expectancy. Shade the accumulation phase blue and the withdrawal phase orange; draw a horizontal dashed line for the FI number; mark the FI age with a labelled dot.
- "What if" panel with 3 quick sliders: Save more per month, Retire earlier/later, Spend less; the chart updates live and a delta chip shows "FI 3 years sooner".

VISUAL STYLE
- Calm, optimistic palette: sky gradient header (#E0F2FE → #FFFFFF), deep blue #1D4ED8 for growth, sunset orange #F97316 for withdrawals.
- Big friendly numbers; rounded 16px cards; soft shadows.

CALCULATION RULES
- Work year by year with real (inflation-adjusted) returns: real = (1+nominal)/(1+inflation) − 1, and say on screen that all values are in today's money.
- FI number = yearly expenses after retirement / withdrawal rate.
- FI age = first age where portfolio ≥ FI number (or the target retirement age if given).
- After retirement: portfolio grows at the post-retirement real return and yearly spending is withdrawn. If it hits zero before life expectancy, show "Money runs out at age X" in red.

INTERACTIONS
- Live recalculation with smooth chart morphing.
- Hover chart: age, portfolio value, and yearly withdrawal.
- "Save scenario" stores up to 3 named scenarios shown as thin lines for comparison.

EDGE CASES
- Already financially independent: celebrate with a "You've reached FI" state and show how long the money lasts.
- FI never reached before life expectancy: message plus the monthly savings needed to reach FI by the target age.
- Withdrawal rate of 0 or negative return assumptions handled without errors.
- Validate ages (current < retirement < life expectancy).

RESPONSIVENESS & ACCESSIBILITY
- Stacks into one column on mobile; the chart keeps a readable height (min 260px).
- Labels on all inputs, chart text summary, and a clear note: "This is an estimate for learning, not financial advice."

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, SVG chart by hand, Intl.NumberFormat with currency selector.
- Persist inputs and scenarios in localStorage (try/catch).
```
