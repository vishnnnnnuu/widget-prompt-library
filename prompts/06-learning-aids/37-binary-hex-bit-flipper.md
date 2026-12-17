# Binary, Hex & Bit Flipper

**Category:** Learning Aids
**Core purpose:** Flip individual bits and see the number in binary, decimal, hex, and octal update together.

```text
Build a "Binary, Hex & Bit Flipper" web widget for learning number systems and bitwise logic.

LAYOUT
- Bit width selector: 8, 16, or 32 bits; Signed (two's complement) / Unsigned toggle.
- Main: a row of bit switches (grouped in nibbles of 4 with small gaps), each showing its place value (128, 64, 32…) above and its index below.
- Synced fields: Decimal, Hexadecimal (0x…), Octal, Binary text, and ASCII character (for 8-bit values 32–126). Editing any field updates all others and the switches.
- Bitwise operations panel: a second number (B) with its own bit row, and buttons AND, OR, XOR, NOT A, A << n, A >> n (arithmetic), A >>> n (logical). The result shows as a third bit row with changed bits highlighted.

VISUAL STYLE
- Retro-tech look: dark panel #111418 like a hardware console, bit switches as rounded toggles — on = glowing green #39FF88 with "1", off = dark #2A2F36 with "0".
- Monospace font for all numbers; nibble groups have subtle alternating backgrounds.
- The sign bit (when signed) is tinted orange #FB923C with a "sign" label.

RULES
- Use BigInt or careful 32-bit arithmetic so values are always exact; mask to the selected width.
- Signed mode shows the two's complement decimal value; switching width keeps the bits and re-interprets.
- Shifts wrap or drop bits as real CPUs do (explain each in a one-line note under the result).

INTERACTIONS
- Click or tap a bit to flip it (with a small bounce animation); click and drag across bits to flip several.
- Keyboard: focus the bit row, ←/→ move, Space flips.
- "Explain" toggle shows how the decimal value is built ("128 + 32 + 4 + 1 = 165").
- Quick buttons: Clear, All ones, Invert, Random.

EDGE CASES
- Typing a value too large for the width shows a red outline and the message "Too large for 8 bits (max 255)".
- Invalid hex or binary characters are rejected with a clear inline message.
- Negative decimals in unsigned mode are not allowed; in signed mode they convert correctly.

RESPONSIVENESS & ACCESSIBILITY
- On narrow screens, 16 and 32-bit rows wrap into multiple lines of 8 bits.
- Each bit is a switch with aria-checked and a label ("Bit 7, value 128, on"); fields labelled; updates announced politely.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Remember width, signed mode, and last value in localStorage (try/catch).
```
