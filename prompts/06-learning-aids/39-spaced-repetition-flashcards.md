# Spaced Repetition Flashcards

**Category:** Learning Aids
**Core purpose:** Study flashcards with a spaced repetition schedule that shows hard cards more often.

```text
Build a "Spaced Repetition Flashcards" web widget.

LAYOUT
- Home view: a list of decks, each showing name, total cards, and "Due today" count; buttons "Study", "Edit", and "+ New deck".
- Study view: one large card in the centre showing the front; "Show answer" button (or Space). After flipping, four rating buttons: Again (<1 min), Hard, Good, Easy — each labelled with the next interval ("10 min", "1 d", "3 d", "7 d").
- Top of study view: progress bar and counts (New · Learning · Review).
- Edit view: table of cards (Front, Back, Tags, Next due) with add, edit, delete, and bulk import (paste "front<TAB>back" lines or CSV).
- Stats view: cards reviewed per day (last 30 days bar chart), retention %, and upcoming reviews for the next 7 days.

VISUAL STYLE
- Focused, calm study look: background #F5F3EF, card white with 20px radius, large 24px text centred, soft shadow.
- The card flips in 3D (rotateY 180°, 400ms). Rating buttons: Again red #EF4444, Hard orange #F59E0B, Good green #22C55E, Easy blue #3B82F6.
- Dark mode supported.

SCHEDULING (SM-2 style)
- Each card stores ease (start 2.5), interval (days), repetitions, and due date.
- Again: repetitions = 0, due in 10 minutes, ease −0.2 (min 1.3). Hard: interval × 1.2, ease −0.15. Good: 1 d, then 3 d, then interval × ease. Easy: interval × ease × 1.3, ease +0.15.
- New cards per day limit (default 20) and review limit (default 200) per deck.

INTERACTIONS
- Keyboard: Space show answer, 1–4 rate, E edit current card, U undo last rating.
- Supports simple formatting in cards: **bold**, *italic*, line breaks.
- Session summary at the end ("32 cards reviewed in 9 minutes, 88% correct").
- Export/Import a deck as JSON; a sample deck is included on first load (e.g. 15 world capitals).

EDGE CASES
- No cards due: show "All caught up!" with the time until the next due card.
- Deleting a deck asks for confirmation.
- Duplicate fronts on import are flagged with an option to skip or keep.
- Dates use local time; a review done after midnight counts for the new day.

RESPONSIVENESS & ACCESSIBILITY
- Mobile: card fills most of the screen; swipe left = Again, swipe right = Good as shortcuts (with on-screen buttons still available).
- Card content is readable by screen readers; flip state announced; respect prefers-reduced-motion (fade instead of flip).

TECHNICAL
- One self-contained HTML file, inline CSS and vanilla JS, no external requests.
- Store decks and review history in localStorage (try/catch).
```
