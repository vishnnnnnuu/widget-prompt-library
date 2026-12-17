# Regex Playground

**Category:** Learning Aids
**Core purpose:** Write a regular expression and see matches, groups, and a plain-English explanation instantly.

```text
Build a "Regex Playground" web widget for writing and testing JavaScript regular expressions.

LAYOUT
- Top: pattern input styled like /pattern/flags with flag toggles (g, i, m, s, u, y) as small pill buttons.
- Middle: test text area where all matches are highlighted inline; capture groups use different colours.
- Right panel (below on mobile):
  - "Matches" list: each match with its index, text, and its groups (numbered and named).
  - "Explanation": the pattern broken into tokens with plain-English meaning, e.g. "\d{3} — exactly 3 digits".
  - "Replace" tab: replacement input supporting $1, $<name>, $& and the resulting text.
- A cheat sheet drawer with common tokens; clicking one inserts it at the cursor.
- Library of examples: Email (simple), Indian phone number, Date YYYY-MM-DD, URL, Hex colour, Strong password check.

VISUAL STYLE
- Developer tool style: dark theme #1E1E1E, editor font monospace 14px, match highlights with translucent backgrounds (#FACC15 at 35% for whole match, groups in blue, pink, green, purple).
- Error state: pattern input border turns red and the error message appears below.

BEHAVIOUR
- Evaluate on every keystroke with a 120ms debounce.
- Highlight overlay technique: a mirrored div behind a transparent textarea so the text stays editable while highlights show.
- Protect against catastrophic backtracking freezing the page: run matching in a Web Worker created from a Blob URL with a 500ms timeout; if it times out, show "Pattern took too long — check for nested quantifiers like (a+)+".
- Zero-length matches must not cause infinite loops (advance lastIndex).

INTERACTIONS
- Hover a match to highlight its row in the matches list and vice versa.
- Hover a token in the explanation to highlight that part of the pattern.
- "Copy as code" gives a ready JavaScript snippet (const re = /…/g;).
- Share: encode pattern, flags, and text into the URL hash so the state can be bookmarked.

EDGE CASES
- Empty pattern: no highlights, a hint message.
- Invalid patterns show the browser's error message in plain words.
- More than 1,000 matches: highlight the first 1,000 and show a count.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: panels become tabs (Text | Matches | Explain | Replace).
- Inputs labelled; match count announced politely; highlights are not the only signal (the list shows all matches as text).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save the last pattern, flags, and text in localStorage (try/catch).
```
