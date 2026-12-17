# Pixel Art Editor

**Category:** Design & Creative Tools
**Core purpose:** Draw pixel art on a grid with classic tools, layers of undo, and PNG export at any scale.

```text
Build a "Pixel Art Editor" web widget.

LAYOUT
- Left toolbar (vertical): Pencil, Eraser, Fill bucket, Line, Rectangle (outline/filled), Ellipse, Eyedropper, Mirror drawing toggle (horizontal/vertical symmetry), and Move/Pan.
- Centre: the canvas grid (sizes 16×16, 32×32, 64×64, or custom up to 128×128) on a checkerboard transparency background, with optional grid lines.
- Right panel: current colour (big swatch with colour picker and hex field), a palette of 16 preset colours plus "recent colours", and a preview window showing the art at actual size and 4×.
- Top bar: New (asks size), Undo, Redo, Zoom (−, %, +), Clear, Export PNG (scale 1×–32×), Export/Import project (JSON), and a frames strip toggle.
- Optional frames strip at the bottom for simple animation: add/duplicate/delete frames, onion skin toggle, FPS slider, and a play preview; export as a horizontal sprite sheet PNG.

VISUAL STYLE
- Dark editor theme: background #1E1E24, panels #2A2A33, active tool highlighted with accent #F472B6.
- Crisp pixels: canvas uses image-rendering: pixelated and draws exact squares; grid lines 1px rgba(255,255,255,0.08).
- Hover shows a cell outline in the current colour.

TOOLS & RULES
- Pencil and eraser draw continuous lines when moving fast (fill the gap between pointer samples with Bresenham's line algorithm).
- Fill bucket uses an iterative flood fill on same-colour regions (4-way).
- Line, rectangle, and ellipse show a live preview while dragging and commit on release; Shift constrains to 45° lines / squares / circles.
- Eyedropper picks the colour under the pointer (Alt key temporarily switches to it).
- Undo/redo history of at least 100 steps (store diffs, not full copies, for large canvases).

INTERACTIONS
- Mouse and touch drawing (Pointer Events); two-finger pinch to zoom and drag to pan on touch; scroll wheel zooms around the pointer.
- Keyboard shortcuts: B pencil, E eraser, G fill, L line, R rectangle, O ellipse, I eyedropper, X swap primary/secondary colour, Ctrl/Cmd+Z/Y undo/redo, [ and ] change zoom.
- Right-click draws with the secondary colour.

EDGE CASES
- Changing canvas size asks whether to crop or scale the existing art.
- Import validates the JSON and shows an error for bad files.
- Export at large scales must still be fast (draw scaled with imageSmoothingEnabled = false).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: toolbar becomes a bottom bar with icons; panels open as sheets.
- All tools are buttons with labels and tooltips showing shortcuts; current tool and colour announced politely.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS with Canvas 2D, no external requests.
- Autosave the current project in localStorage (try/catch).
```
