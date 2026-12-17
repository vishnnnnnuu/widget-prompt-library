# Markdown Notes Scratchpad

**Category:** Productivity Tools
**Core purpose:** A fast notes app with live Markdown preview, multiple notes, and search.

```text
Build a "Markdown Notes Scratchpad" web widget: a lightweight notes app with live preview.

LAYOUT
- Three panes on desktop: left sidebar (note list), middle editor, right live preview. A toggle switches between Split, Editor only, and Preview only.
- Sidebar: search box, "+ New note" button, and notes sorted by last edited, each showing title (first heading or first line), a two-line snippet, and relative time ("5 min ago"). Pinned notes appear at the top.
- Editor toolbar: Bold, Italic, Heading, Link, Bullet list, Numbered list, Checkbox, Code, Quote; plus word and character count on the right.

VISUAL STYLE
- Clean writing app style. Light: background #FFFFFF, sidebar #F7F7F5, text #1F2328. Dark: #0D1117 / #161B22 / #E6EDF3.
- Editor uses a monospace font at 15px with 1.6 line height; preview uses a readable serif or system sans at 16px with max width 70ch.
- Subtle active-note highlight and smooth pane transitions.

MARKDOWN SUPPORT (write the parser yourself)
- Headings (#–###), bold, italic, strikethrough, inline code, fenced code blocks, links, bullet and numbered lists (one level of nesting), task lists with clickable checkboxes in the preview (clicking updates the source), block quotes, horizontal rules, and simple tables.
- Escape all HTML in the source before rendering to prevent script injection; only allow http/https/mailto links and open them in a new tab with rel="noopener".

INTERACTIONS
- Preview updates as you type (debounced 100ms); editor and preview scroll positions stay in sync.
- Keyboard shortcuts: Ctrl/Cmd+B bold, +I italic, +K link, +N new note, +F focus search, Tab indents lists.
- Search filters notes by title and content and highlights matches in the list.
- Pin/unpin, duplicate, delete (with a 5-second "Undo" toast), and export the current note as a .md file download.

EDGE CASES
- Empty note shows a placeholder ("Start typing… Markdown is supported").
- Deleting the last note creates a fresh empty note.
- Very large notes (100k characters) must stay responsive.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: sidebar becomes a slide-in drawer; Split mode is replaced by an Edit/Preview toggle.
- Toolbar buttons have labels and tooltips; the preview is a proper article region.

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external libraries or requests.
- Autosave notes to localStorage (try/catch) 500ms after typing stops; show a small "Saved" indicator.
```
