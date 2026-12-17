# CSS Gradient & Shadow Builder

**Category:** Design & Creative Tools
**Core purpose:** Build gradients and layered box shadows visually and copy ready-to-use CSS.

```text
Build a "CSS Gradient & Shadow Builder" web widget with two tabs: Gradient and Shadow.

GRADIENT TAB LAYOUT
- Large live preview area (the gradient fills a rounded card; option to preview as a full-page background or as text fill).
- Type selector: Linear, Radial, Conic. Angle dial (drag the handle around a circle) for linear/conic; position picker (click inside a small square) for radial/conic centre.
- A gradient bar with colour stops as draggable handles. Click the bar to add a stop; drag a handle off the bar (down 40px) to remove it; select a stop to edit its colour (colour input + hex field + alpha slider) and position (%).
- Presets row: 12 beautiful preset gradients as small swatches.
- Code panel: the CSS (background: linear-gradient(…);) with a Copy button; option to include a solid fallback colour.

SHADOW TAB LAYOUT
- Preview: a card on a background whose colour is adjustable; card colour and radius adjustable.
- Layers list: each layer has X offset, Y offset, Blur, Spread, Colour with alpha, and Inset toggle. Add, duplicate, reorder (drag), hide, and delete layers.
- Presets: Soft, Floating, Neumorphic, Sharp, Glow, Long shadow.
- Code panel: box-shadow CSS with Copy.

VISUAL STYLE
- Design-tool look: neutral grey workspace #F2F2F2, panels white with 10px radius, accent #0EA5E9.
- Sliders paired with number fields; values update while dragging.
- Dark workspace option.

INTERACTIONS
- Every change updates the preview and code instantly.
- Keyboard: arrow keys nudge selected stop or values by 1 (Shift = 10).
- Random button creates a pleasant random gradient (harmonious hues) or shadow.
- The URL hash stores the current state for sharing.
- Undo/Redo (Ctrl/Cmd+Z, Shift+Ctrl/Cmd+Z).

EDGE CASES
- At least 2 colour stops; stops at the same position are allowed (hard edges).
- Copy falls back to selecting the text if the Clipboard API is not available.
- Generated CSS must be valid and formatted neatly (one layer per line for shadows).

RESPONSIVENESS & ACCESSIBILITY
- Mobile: preview on top, controls below in collapsible sections; stop handles have 44px touch targets.
- All controls labelled; colour stops focusable and adjustable via keyboard.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Save the last gradient and shadow in localStorage (try/catch).
```
