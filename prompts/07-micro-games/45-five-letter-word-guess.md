# Five-Letter Word Guess

**Category:** Micro-Games
**Core purpose:** Guess a hidden five-letter word in six tries with colour clues, a daily word, and stats.

```text
Build a "Five-Letter Word Guess" game as a web widget (an original word puzzle in the style of popular daily word games, with its own name and look).

LAYOUT
- Header: game name, a help (?) button, a stats button, and a mode switch: Daily / Unlimited practice.
- Main: a 6-row × 5-column grid of letter tiles.
- Below: an on-screen keyboard (QWERTY, Enter and Backspace keys) whose keys change colour as letters are learned.
- Stats modal: Played, Win %, Current streak, Max streak, and a guess distribution bar chart (1–6), plus a countdown to the next daily word.
- Help modal with three example rows explaining the colours.

VISUAL STYLE
- Clean and bold: tiles 58px squares with 2px border #D3D6DA, letters 32px bold uppercase.
- Colours: correct place #6AAA64 (green), wrong place #C9B458 (yellow), not in word #787C7E (grey). Provide a High-contrast option (orange #F5793A / blue #85C0F9) in settings, and a dark mode.
- Animations: tile pop on typing (scale 1.1, 100ms), row flip reveal one tile at a time (rotateX, 250ms each, staggered), shake on invalid word, bounce wave on win.

GAME RULES
- Embed a list of about 500 common 5-letter answer words and a larger list of about 2,500 allowed guess words (the answers list is included in it).
- Daily word = answers[(days since a fixed start date, local time) mod length], same for everyone on the same day.
- Colouring handles repeated letters correctly: first mark greens, then mark yellows only up to the remaining count of each letter in the answer.
- Keyboard key colour keeps the best result found (green > yellow > grey).
- Optional Hard mode: revealed hints must be used in later guesses.

INTERACTIONS
- Physical keyboard and on-screen keyboard both work.
- Toast messages: "Not in word list", "Not enough letters", and a win message based on the number of guesses.
- "Share result" copies an emoji grid (🟩🟨⬛) with the puzzle number, without revealing letters.

EDGE CASES
- Typing more than 5 letters is ignored; Enter with fewer letters shakes the row.
- Reloading mid-game restores the board for that day.
- Losing shows the answer in a toast and records the loss.

RESPONSIVENESS & ACCESSIBILITY
- Fits a phone screen without scrolling (tile size from viewport height); keyboard keys at least 40px tall.
- Every revealed tile has an aria-label ("Letter A, correct place"); results announced via aria-live; colours always paired with text in labels.
- Reduced motion: no flips, instant colour change.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, word lists embedded, no external requests.
- Save game state, settings, and stats in localStorage (try/catch).
```
