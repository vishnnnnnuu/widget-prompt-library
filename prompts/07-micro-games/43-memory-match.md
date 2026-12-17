# Memory Match

**Category:** Micro-Games
**Core purpose:** Flip cards to find matching pairs, with difficulty levels, a timer, and a move counter.

```text
Build a "Memory Match" card game as a web widget.

LAYOUT
- Header: Moves counter, Timer, Pairs found (e.g. 3/8), and a Restart button.
- Difficulty chips: Easy 4×3 (6 pairs), Medium 4×4 (8 pairs), Hard 6×5 (15 pairs).
- Theme chips: Animals, Food, Space, Shapes (use emoji or simple inline SVG shapes; no external images).
- Main: the grid of face-down cards.
- Win overlay: "You did it!" with moves, time, a 1–3 star rating, best record for that difficulty, and Play again.

VISUAL STYLE
- Playful, colourful style: background gradient #FDE68A → #FCA5A5, cards with 14px radius.
- Card back: a deep violet #6D28D9 with a subtle repeating diamond pattern (CSS gradients) and a small logo mark.
- Card front: white with a big emoji/icon centred.
- Matched cards get a green glow and stay face up at 85% opacity.

BEHAVIOUR
- Cards flip with a 3D rotateY animation (350ms).
- Flip two cards: if they match, keep them up with a small bounce; if not, wait 800ms and flip them back. Ignore extra clicks during that wait.
- The timer starts on the first flip and stops on win.
- Stars: 3 stars if moves ≤ pairs × 1.5, 2 stars if ≤ pairs × 2.2, else 1.
- Shuffle with Fisher–Yates on every new game.

INTERACTIONS
- Click/tap to flip; keyboard: arrow keys move focus across the grid, Enter/Space flips.
- Optional sound effects toggle (flip, match, win) using Web Audio tones.
- A short confetti burst on win (1.5s, stops with reduced motion).

EDGE CASES
- Clicking an already face-up or matched card does nothing.
- Changing difficulty or theme mid-game asks to confirm restarting.
- Double-clicking the same card must not count as a match.

RESPONSIVENESS & ACCESSIBILITY
- Grid fits the viewport without scrolling on phones (card size from the available width and height).
- Each card is a button with aria-label ("Card 5, face down" / "Card 5, cat"); matches announced via aria-live.
- Reduced motion: fade instead of flip.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save best scores per difficulty in localStorage (try/catch).
```
