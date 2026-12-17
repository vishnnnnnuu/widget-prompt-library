# Rent vs Buy Comparator

**Category:** Calculators & Personal Finance
**Core purpose:** Compare the long-term cost of renting versus buying a home, year by year.

```text
Build a "Rent vs Buy Comparator" web widget that compares net worth over time if you rent (and invest the difference) versus buy a home.

LAYOUT
- Two input columns side by side: "Buying" and "Renting".
  - Buying: Home price, Down payment %, Loan rate %, Loan tenure, Registration/stamp duty %, Yearly maintenance %, Property tax per year, Home price growth %.
  - Renting: Monthly rent, Yearly rent increase %, Security deposit (months), Investment return % on money not spent on the house.
- Shared: Years to compare (1–30), Inflation %.
- Verdict banner: "Buying comes out ahead after 11 years" or "Renting stays ahead for all 20 years", with the break-even year.
- Chart: two lines of net worth by year (Buy: home value − loan balance − costs paid; Rent: invested portfolio), with the break-even point marked.
- Breakdown table: total paid for each option and final net worth.

VISUAL STYLE
- Split-colour identity: Buy = warm terracotta #C2410C, Rent = cool blue #0369A1. Each input column has a 4px top border in its colour.
- Neutral warm background #FAF7F2.

CALCULATION RULES
- Buying: upfront = down payment + stamp duty; monthly = EMI + maintenance/12 + tax/12. Home value grows yearly.
- Renting: upfront = deposit (returned at the end). The renter invests the buyer's upfront cash at the start and, each month, the difference between the buyer's monthly cost and rent (if positive). If rent is higher than the buyer's monthly cost, the renter withdraws from investments.
- Net worth Buy = home value − loan balance. Net worth Rent = portfolio + deposit.

INTERACTIONS
- Live recalculation; animated lines.
- Hover chart for both net worth values and the difference for that year.
- "Sensitivity" mini-grid: break-even year for home growth % (rows: 3, 5, 7) × rent increase % (columns: 3, 5, 8), cells coloured green (buy wins early) to red (late/never).

EDGE CASES
- Down payment 100%: no loan, no EMI.
- No break-even within the chosen years: say so clearly.
- Inputs that make no sense (tenure 0, negative price) show inline errors.

RESPONSIVENESS & ACCESSIBILITY
- Under 860px the two input columns become two tabs (Buying | Renting) above the results.
- All inputs labelled, chart summarised in text, sensitivity table readable as a real table.
- Footnote: "Simplified model. Taxes and other costs vary."

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, SVG chart by hand, currency selector with INR default.
- Save inputs in localStorage (try/catch).
```
