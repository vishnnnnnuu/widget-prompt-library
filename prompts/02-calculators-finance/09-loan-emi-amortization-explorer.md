# Loan EMI & Amortization Explorer

**Category:** Calculators & Personal Finance
**Core purpose:** Calculate monthly loan payments and see how prepayments cut interest and tenure.

```text
Build a "Loan EMI & Amortization Explorer" web widget for home, car, or personal loans.

LAYOUT
- Top tabs: Home loan, Car loan, Personal loan (each tab only changes default values).
- Input card: Loan amount, Interest rate % (yearly), Tenure (years or months toggle), Start month. Each has a slider plus number input.
- Prepayment section: "+ Add prepayment" rows with Month/Year and Amount, plus an option for a recurring yearly prepayment. A choice: "Reduce tenure" or "Reduce EMI".
- Results: EMI (large), Total interest, Total payment, Loan end date. When prepayments exist, show "You save ₹X interest and Y months" in a green banner.
- Charts: a donut (principal vs interest) and a line/area chart of outstanding balance over time (with and without prepayments as two lines).
- Collapsible amortization table grouped by year; each year row expands to 12 monthly rows (EMI, Principal, Interest, Prepayment, Balance).

VISUAL STYLE
- Trustworthy banking style: navy #1E3A8A headings, teal accent #0D9488, white cards on #F1F5F9.
- Principal in #0D9488, interest in #F59E0B.
- Tables have zebra rows and sticky headers.

CALCULATION RULES
- EMI = P × r × (1+r)^n / ((1+r)^n − 1), with r = yearly rate / 12 / 100.
- Each month: interest = balance × r; principal = EMI − interest; subtract prepayments after the EMI that month.
- "Reduce tenure" keeps EMI and ends early; "Reduce EMI" keeps the end date and recalculates EMI after each prepayment.
- Final month pays only the remaining balance (no negative balance).

INTERACTIONS
- Live recalculation on every change with animated number transitions.
- Hover the balance chart for a tooltip with month, balance, and interest paid so far.
- "Download CSV" exports the full monthly schedule.
- "Affordability check": enter monthly take-home income; show EMI as a % of income with a colour-coded bar (green < 35%, amber 35–50%, red > 50%).

EDGE CASES
- 0% interest: EMI = principal / months.
- Prepayment larger than the remaining balance closes the loan that month and caps the amount.
- Prepayment dated after the loan ends is flagged and ignored.
- Invalid inputs (empty, negative, tenure 0) show inline errors and keep the last valid results visible but greyed.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: inputs, results, charts, and table stack; the table scrolls horizontally with the first column fixed.
- All inputs labelled; charts have text summaries; the table uses proper th/scope.
- Add a footnote that results are estimates and banks may round differently.

TECHNICAL
- One self-contained HTML file, inline CSS, vanilla JS, SVG charts drawn by hand, Intl.NumberFormat with currency selector (INR default with lakh grouping).
- Persist inputs and prepayments in localStorage (try/catch).
```
