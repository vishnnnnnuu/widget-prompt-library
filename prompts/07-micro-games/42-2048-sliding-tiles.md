# 2048 Sliding Tiles

**Category:** Micro-Games
**Core purpose:** The classic number-merging puzzle with smooth animations, undo, and swipe support.

```text
Build a "2048 Sliding Tiles" game as a web widget.

LAYOUT
- Header: game title "2048", Score box, Best box, and buttons New game and Undo (one step).
- Main: a 4×4 board (option for 3×3, 5×5, 6×6 in a size menu).
- Below the board: a short "How to play" line ("Use arrow keys or swipe. Merge tiles to reach 2048!").
- Overlays: "You win!" when a 2048 tile is made (buttons: Keep going / New game) and "Game over" when no moves are left (button: Try again).

VISUAL STYLE
- Warm, soft board: board #BBADA0 with 12px radius, empty cells rgba(238,228,218,0.35).
- Tile colours by value: 2 #EEE4DA, 4 #EDE0C8, 8 #F2B179, 16 #F59563, 32 #F67C5F, 64 #F65E3B, 128 #EDCF72, 256 #EDCC61, 512 #EDC850, 1024 #EDC53F, 2048 #EDC22E, higher #3C3A32 with white text.
- Bold rounded numbers; font size shrinks for 4+ digit tiles.

ANIMATION
- Tiles slide to their new positions (100ms ease-out) using CSS transforms on absolutely positioned tiles, merged tiles "pop" (scale 1 → 1.15 → 1, 150ms), new tiles appear with a scale-in (0 → 1, 150ms).
- Score increases show a floating "+32" that drifts up and fades.

GAME RULES
- After each valid move, spawn one new tile in a random empty cell: 2 (90%) or 4 (10%).
- Each tile merges at most once per move; merging order follows the move direction (e.g. moving left on [2,2,2,2] gives [4,4,0,0]).
- A move that changes nothing does not spawn a tile.
- Game over when the board is full and no adjacent equal tiles exist.

INTERACTIONS
- Arrow keys and WASD; swipe on touch devices (minimum 30px swipe, ignore diagonal ambiguity by choosing the larger axis); prevent page scroll while swiping on the board.
- Undo restores the previous board and score (one level).
- Moves are queued if pressed during an animation so fast play feels responsive.

EDGE CASES
- Resizing the window keeps the board square and tiles correctly positioned.
- Best score persists; the current game is saved so a reload continues it.

RESPONSIVENESS & ACCESSIBILITY
- Board size = min(92vw, 480px).
- After each move, announce changes via aria-live ("Moved left. Merged two 8s into 16. Score 1,240").
- prefers-reduced-motion: instant moves with no pop.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save board, score, and best score in localStorage (try/catch).
```
