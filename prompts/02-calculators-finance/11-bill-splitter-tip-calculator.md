# Bill Splitter & Tip Calculator

**Category:** Calculators & Personal Finance
**Core purpose:** Split a restaurant or trip bill fairly, item by item, including tax, tip, and who paid.

```text
Build a "Bill Splitter & Tip Calculator" web widget that splits a shared bill item by item and shows who owes whom.

LAYOUT
- Step bar at the top: 1 People → 2 Items → 3 Tax & Tip → 4 Settle up. All steps are on one scrolling page; the bar highlights the section in view.
- People: chips with an avatar circle (initials, auto colour) and name; "+ Add person" input (Enter to add).
- Items: rows with Item name, Price, Quantity, and a row of people chips to toggle who shared it (default: everyone). A "Split unevenly" option per item lets the user enter shares (e.g. 2:1).
- Tax & Tip: tax as % or fixed amount, service charge %, tip with quick buttons (0%, 5%, 10%, 15%, 20%, custom), and a "Round up each person to nearest 10" toggle.
- Settle up: "Who paid?" (one or more payers with amounts), then a per-person breakdown card (items subtotal, tax share, tip share, total) and a "Payments" list with the minimum number of transfers ("Riya pays Arjun ₹420").

VISUAL STYLE
- Friendly, playful look. Background #FFF8F0, cards white with 20px radius, accent coral #FF6B4A, secondary teal #1FA39A.
- Big rounded buttons, 16px base font, totals in 28px bold.
- Dark mode supported.

CALCULATION RULES
- Tax and tip are shared in proportion to each person's item subtotal (option to split tip equally instead).
- Work in paise/cents (integers) to avoid floating point errors; distribute leftover cents to the people with the largest fractional parts so totals always add up exactly to the bill total.
- Settle-up uses a greedy debtor/creditor matching to minimise the number of transfers.

INTERACTIONS
- Totals update live with a small number animation.
- Tapping a person chip on an item toggles them, with a quick scale animation.
- "Share summary" copies a clean plain-text summary to the clipboard and shows a "Copied" toast.
- "New bill" resets after confirmation; the last 5 bills are kept in a "History" drawer.

EDGE CASES
- An item with nobody selected is flagged red and excluded from totals until fixed.
- Removing a person who is assigned to items asks to confirm and reassigns those items to the remaining sharers.
- Payers' amounts that do not add up to the bill total show the difference clearly ("₹50 not accounted for").
- Single person: show their total and skip settle-up.

RESPONSIVENESS & ACCESSIBILITY
- Designed mobile-first for use at the table: one column, large tap targets (44px min). On desktop, show people and settle-up side by side.
- Chips are toggle buttons with aria-pressed; all inputs labelled.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, Intl.NumberFormat with a currency selector.
- Persist the current bill and history in localStorage (try/catch).
```
