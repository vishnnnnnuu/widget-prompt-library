# Credit Card Cashback Optimizer

**Category:** Calculators & Personal Finance
**Core purpose:** Tell the user which of their cards to use for each spending type to earn the most cashback.

```text
Build a "Credit Card Cashback Optimizer" web widget that recommends the best card for each spending category based on rules the user enters.

LAYOUT
- Section 1 "My cards": card tiles styled like mini credit cards (gradient background, card nickname, last 4 digits optional label). "+ Add card" opens an editor.
- Card editor fields: Nickname, colour gradient (6 presets), and a list of reward rules. Each rule: Category (dropdown + custom), Reward % or points per ₹100, Monthly cap on reward (optional), Minimum transaction (optional), Excluded (checkbox).
- Section 2 "My monthly spending": rows of Category + monthly amount.
- Section 3 "Best card for each category": result table with Category, Best card (mini card chip), Reward rate, Monthly reward, and "Runner-up".
- Summary bar: "Estimated monthly reward ₹1,840 · Yearly ₹22,080" and a comparison to "If you used only <best single card>".
- A quick "Which card now?" lookup: choose a category and amount → big answer chip with the card name and expected reward.

VISUAL STYLE
- Sleek dark theme by default (#0E0F13 background, #1A1C23 cards) with vivid card gradients; light theme supported.
- Reward numbers in mint green #34D399.
- Card tiles have a subtle shine gradient and 14px radius, 85.6:54 aspect ratio.

OPTIMIZATION RULES
- For each category, compute each card's reward = min(amount × rate, remaining monthly cap for that rule).
- Caps are shared per rule; when a cap is reached, overflow spend in that category should go to the next best card (split the category across cards and show the split, e.g. "First ₹10,000 on Card A, rest on Card B").
- Convert points to money with a per-card "value of 1 point" field.
- Excluded categories give 0 on that card.

INTERACTIONS
- Everything recalculates live. Changing a rule highlights affected result rows briefly (yellow flash 600ms).
- Drag cards to reorder (used as tie-breaker priority).
- "Load example" fills two sample cards with realistic rules and a sample monthly spend.
- Export/Import setup as JSON.

EDGE CASES
- No cards: empty state with an "Add your first card" call to action.
- Category with no matching rule on any card uses each card's "All other spends" base rate (a required field per card, default 1%).
- Ties: show both cards and use priority order.
- Never ask for or store full card numbers, CVV, or expiry; the "last 4" label is optional text only, with a visible note saying so.

RESPONSIVENESS & ACCESSIBILITY
- Card tiles scroll horizontally on mobile; tables become stacked cards under 640px.
- All form fields labelled; result chips have text, not colour only.

TECHNICAL
- One self-contained HTML file with inline CSS and vanilla JS. No network requests.
- Save cards, rules, and spending in localStorage (try/catch). Add a footnote: "Check your card's current terms; rules change often."
```
