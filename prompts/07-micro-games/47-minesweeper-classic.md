# Minesweeper Classic

**Category:** Micro-Games
**Core purpose:** Classic Minesweeper with a safe first click, flags, chording, and three difficulty levels.

```text
Build a "Minesweeper Classic" game as a web widget.

LAYOUT
- Header bar: mines remaining counter (mines − flags), a face button that restarts (😊 normal, 😮 while pressing, 😎 win, 😵 loss), and a timer.
- Difficulty: Beginner 9×9 with 10 mines, Intermediate 16×16 with 40, Expert 30×16 with 99, and Custom (rows, columns, mines with limits).
- Main: the grid of cells.
- Best times table per difficulty in a small dropdown.

VISUAL STYLE
- Modern take on the classic: raised unopened cells (#C9D1DB with light top-left and dark bottom-right borders), opened cells flat #EEF1F5.
- Number colours: 1 blue #2563EB, 2 green #16A34A, 3 red #DC2626, 4 navy #1E3A8A, 5 maroon #7F1D1D, 6 teal #0F766E, 7 black, 8 grey.
- Flags as a small red flag icon (inline SVG); mines as a dark circle with spikes; the clicked mine on loss has a red background; wrong flags show a crossed mine.
- Counters in a digital-clock style font (monospace, red on black).

GAME RULES
- Mines are placed after the first click, never on the first cell or its 8 neighbours, so the first click always opens an area.
- Opening a 0 cell flood-fills its neighbours (iterative, not recursive, to avoid stack overflow on big boards).
- Right-click (or long-press on touch, 400ms) toggles flag → question mark → empty (question marks optional in settings).
- Chording: clicking an opened number whose adjacent flags equal its number opens all its other neighbours.
- Win when all non-mine cells are open; auto-flag remaining mines.

INTERACTIONS
- Mouse: left click open, right click flag, middle click or left+right click chord.
- Touch: tap to open, long-press to flag, and a "Flag mode" toggle button for one-handed play.
- Keyboard: arrow keys move a focus ring, Space opens, F flags, C chords.
- Opening cells cascades with a quick ripple (20ms delay per step distance, capped).

EDGE CASES
- Context menu is disabled on the grid only.
- Custom settings validate mines < cells − 9.
- Timer starts on the first click and caps at 999.

RESPONSIVENESS & ACCESSIBILITY
- Cell size adapts to the screen (min 28px on touch); Expert scrolls horizontally on small phones.
- Each cell has an aria-label ("Row 3, column 5, unopened" / "2 mines nearby"); game result announced via aria-live.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save best times and settings in localStorage (try/catch).
```
