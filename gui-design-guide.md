# GUI design guide

A portable set of design rules for any app with screens, cards, lists and controls. It is written as principles, not as the rules of one product. Each rule says what to build and how to check it. Where a check is named, it is a suggestion for a check you can write in your own project.

Status: draft 1 (1.34). Distilled from the design rules of the Nashboard project. Refresh it at each release (see [Keeping this guide current](#keeping-this-guide-current)).

## 1. Principles

1. **Show what matters now, and get out of the way otherwise.** The first screen answers "what needs attention?" Quiet things fold into one line that opens to the full list.
2. **One canvas per page.** A page is one surface with one packing grid. Do not split it into separate strips or areas that stack and stretch on their own.
3. **The person's data is sacred.** Anything a person enters survives every update. Never replace shown data with an empty or failed refresh.
4. **Calm by default.** Nothing moves on its own while someone is looking or touching. Layout changes come from a person's action, with a small, rare set of exceptions.
5. **Built for people far away.** Text reads at a glance from across a room on any screen: large type, few words, strong contrast.
6. **Generic by default.** Nothing personal is hardcoded. Names, places and devices come from data the user enters, with a first-run setup and a sensible empty state.
7. **Every control explains itself.** Every card, page and setting has descriptive text and one "How it works" entry.

## 2. Layout

### Cards and packing
- Every card sizes itself from its content and the screen. Use a small set of standard widths (for example narrow, standard, wide, full row). No card has a fixed height or fixed slot unless it is a deliberate fixed layout.
- Each page has exactly one packer. Cards pack with no holes, and no card stretches across a row unless it really fills it.
- The space between stacked cards equals the horizontal gap between columns, at every width and scale. Cards never touch.
- Page width is capped (about five standard cards). On wide screens the content centres with side margins. Prefer a little side margin to empty space at the bottom.
- Right-now style containers (the live rows of a page) are part of the same packing. They hold only live rows and a one-line summary.

### Order and priority
- Order comes from a priority score per card (urgent first), then from use (cards opened often rise, cards left collapsed sink), then from the person's own manual moves. Manual moves always win and are saved per person.
- Use-based ordering is a small nudge (a few places at most), never a re-sort. Pinned and hand-placed items never move.
- Use-based ordering has an off switch that returns the exact usual order. Show a small marker on raised items and say why in their menu.
- A card that appears or grows is allowed to take its ranked place. Otherwise, cards keep their slot.

### Calm layout
- Place cards once, before they show. No build-up or reshuffle on first load.
- After the first load, do a full re-layout at most once every few minutes, and never while someone is looking or touching. A card whose content changes keeps its slot and scrolls inside it until the next allowed re-layout.
- The only automatic visible moves are: a new urgent item lands in its ranked place once, and a card that leaves the page may close its gap once.
- A wall or always-on screen may fold extra cards to their title bars when the page is crowded. Say so with a line and a "show all" control. Never save that fold.

### Motion
- Moved cards slide from their old place to their new one (transform and opacity only, about 220 ms). New cards fade in. A dropped card settles where the finger let go.
- No motion with reduced-motion settings, in a hidden tab, or in the first moments of a page.
- While a card is held, the cards under it slide aside at once.
- Decorative animation is rare (every few minutes at most), stays attached to the element it sits on, and yields to the Calm and reduced-motion settings.
- Animation sits on the right layer: moving things pass in front of the artwork they cross, never behind it.

### Expand, collapse and resize
- Expanding or collapsing never makes other cards jump. The element being changed stays fixed while its content grows down or shrinks up (scroll anchoring).
- Tapping a card's header collapses or expands it. Links and buttons in the header keep working. Collapsed and expanded states are remembered per person.
- Width is a per-card, per-page setting (narrow, normal, wide) offered only where the grid has two or more columns. It is saved per person.
- Drag to reorder: a press and a small move lifts the card on desktop; a long press does the same on touch. The menu offers "Move" as an alternative.

### Full-window and fitting
- Every full-window button zooms the content so the whole page fits the window with no scrolling.
- Fluid artwork (banners, maps) fills to the card's own edges. Never show a background strip at an artwork edge. Draw borders inside the fill, not as gaps.

## 3. Controls

### Size and touch
- Every button, switch, chip, link and nav item is at least 48 by 48 px to touch. 44 px is the hard floor. Small visuals get a larger invisible hit area.
- Neighbouring controls are spaced so one tap cannot hit the other.
- A switch row toggles from anywhere on the row.
- Controls in one bar or group are the same size and shape. A new button in a bar matches its neighbours (width, height, icon size, padding). Check every new control against its neighbours.
- Nothing sits under a floating control (such as a card's options button). Reserve its space in the card header.

### Toggles and saves
- A switch flips visibly within 100 ms of a tap (optimistic update) and saves in the background. If the save fails it flips back with a short note.
- Every save has a "loaded first" guard. Never write empty over data. Stored objects carry a version, and a shape change ships with a migration.
- Person data never lives only in browser storage. Use the app's own data store, and keep browser storage for small per-device conveniences.

### Options and menus
- Card options live in one menu opened from the card's own options button. The panel opens beside that button, on every screen size.
- Every card's menu includes "How it works", plus any settings the card has. A card with inputs beyond plain buttons has a "How this works" write-up.
- Menus open on touch and mouse, close on outside tap, and never run off the screen.

### Undo and destructive actions
- Give a clear Undo after swipe-to-hide, swipe-off and remove actions. Hide is reversible; permanent deletion asks first.
- Permanent deletion is confirmed and says it cannot be undone.

### Text input
- A text box that is focused or typed in never moves, jumps or scrolls the page itself.
- Every quick-add list offers a microphone for voice input where the platform allows it, and falls back to the keyboard where it does not.

## 4. Text and type

- One font family everywhere. Use a small type scale (a few named sizes) instead of arbitrary pixel values. Monospace only for codes and data.
- Every text fits its space. Overrunning text scrolls by itself (a slow marquee that pauses at each end) or wraps. It is never cut off, and it never runs under another element.
- Card titles are sized up to use the room the card already has, within a small shared range across the page, so the page reads as one family.
- Titles name the thing ("Front door camera"), not the product behind it.
- Every page has a short subtitle under its title, and every card has descriptive text.
- Dates and times: show the release date only for the latest release. Headings never carry dates.
- Use plural forms correctly ("1 device", "2 devices") and avoid doubled words and typos. A checker can scan for these.
- Calm lines for things not set up: say what the card watches for, not an alarm.

## 5. Colour, contrast and themes

- Define colours as named tokens. Redefine them for dark mode under the system preference and under an explicit theme switch.
- Text and icons meet WCAG AA (4.5:1 for body text, 3:1 for large text and icons) against what is behind them, in light and dark, on and off states.
- Do not change the brand colours as a side effect of other work. Only a theme feature may change them.
- Any map, chart or graphic that uses line styles, colours or icons to carry meaning has a legend that covers every style it draws.
- On touch screens, do not use backdrop blur. Use a solid background for bars.
- Reduced-motion and reduced-transparency settings are honoured everywhere.

## 6. Touch, phones and tablets

- Test at phone width (about 390 to 412 px wide) and tablet width. The page never scrolls sideways.
- Below about 900 px the bottom bar shows as many page buttons as fit, each at least 48 px wide, and slides sideways through the rest in menu order. The current page stays highlighted and in view. Mark the start of the bar for left-handed use.
- Below about 768 px, collapse brand text to a small badge in the top bar.
- Scrolling stays smooth while a finger is held down and while a text box is focused. Do not attach non-passive touch or wheel listeners at rest. Do not re-render or repack while a finger is scrolling; defer the work until the finger lifts.
- Support pull to refresh, swipe to hide, and long press where a list or card uses them.
- Check both Android and iPhone browser identities, and any platform limits (for example, no speech recognition in some in-app browsers, no fullscreen API on some phones).

## 7. Top bar and navigation

- The top bar shows one line when it fits and two lines when it does not. Never two rows at all widths.
- Toolbar buttons sit close together (a small gap), each a comfortable 36 to 48 px. Their hit areas may overlap a neighbour slightly inside the bar. All buttons in the bar are the same size.
- The status text (time, version, counts, live status) tightens its own spacing before it scrolls. It never merges words. Buttons are never changed to make the text fit.
- A "More" list exists on phones. Keep the info or About page last.
- A new page gets a "New" tag for its first day or week so people notice it.
- Frequently used pages appear first in the picker, followed by the normal groups.

## 8. Notices and urgency

- Urgent cards (the highest priority score) may appear on top of the screen, large, for under a minute, then remain as a card.
- Full-screen notices are opt-in. Turn them off by default, and allow them only for urgent items on screens that are meant to be watched.
- Every card has one priority score. A checker fails any card without one. Unknown cards take the middle band, never the lowest.
- Reason chips say only what the title does not (minutes left, overdue) and never cut a title short.
- Right-now rows show only what is live. A row for a feature that is not set up is not shown.

## 9. Setup, empty states and first run

- No dead ends. A page that waits for setup is listed under "Set up" with a Set up button. Setup checklists count only the items that are needed to get started; other steps are optional and folded.
- Every page and card has a sensible empty state that explains what it will show and how to start.
- Hidden cards are listed in their own section on a System or settings page, each with "Show again".
- Settings belong near what they change. Each screen has a "This screen" group.

## 10. Privacy and children's screens

- A wall or shared screen never shows private data of any person. A child's screen never shows adult-only setup text, add buttons or menus, unless a grown-up unlocks it with a PIN.
- Switching a device to another person never mixes their settings.
- Pictures for analysis: offer the camera first and a file picker too. Say whether a document or a picture is expected.
- Anything that calls a cloud service says so in its How-it-works entry. Prefer on-device processing where it is possible.

## 11. Content and credits

- Every new library, icon set, font, data source or helper credits its author in one shared credits list, shown on an About page.
- Every change log entry says where it came from (asked for by a person, or suggested by an automatic review). Do not guess the source.
- Keep the docs true to the app. Check facts before each docs update.
- Docs tables are checked for blank lines, separator rows and matching column counts, and stay readable at phone width.
- Print: where a paper copy helps (a list, a schedule, a history), add a Print entry that opens a plain black-on-white view of data already loaded.

## 12. Quality checks to run before every release

Each check is a small script or a manual pass that fails the build when broken. Names below are examples.

| Check | What it verifies |
|---|---|
| Gap | Vertical gaps between cards equal the column gap, dark and light |
| Overlap | No control sits under a floating button or another control |
| Contrast | Text and icons meet WCAG AA in every state, dark and light |
| Tap | Every hit area is at least 44 px (aim for 48) |
| Flow | No cards touch, no card sits beside an empty column, one grid per page |
| Same size | Buttons in one bar or group are the same size |
| Toggle | Every switch flips within 100 ms |
| How it works | Every card has exactly one How it works entry |
| Priority | Every card has a priority score |
| Order | Use-based ordering never moves pinned or hand-placed items, moves at most three places, and nothing moves while a page is open |
| Calm | Cards are placed before they show, and nothing moves during a minute of live updates except after a person action |
| Jump | Expanding or collapsing a card never moves other cards |
| Smooth scroll | Touch scrolling stays smooth; no repack while touching |
| Save | Every save is guarded, never writes empty over data, and objects are versioned |
| Private | A shared screen never shows private data |
| Width | Width narrow, normal, wide works and survives a reload |
| Options | Every card's options button opens its menu beside it, on screen |
| Text fit | Grown titles never make a card taller or overflow |
| Words | No plural mistakes, doubled words or missing page subtitles |
| Load | The app loads without a crash on an empty and on a real data set |
| Generic | No personal values are hardcoded in the code |
| Docs | Docs match the app; tables are well formed |

Add a check whenever a new rule is added. Run the full set before every release, and run a deep polish pass (a full review of the code, a sweep of every visible control, and fixes) every ten releases.

## 13. Writing a new rule

When a design direction comes from a person, write it into this guide the same day, and say which rule changed. Keep rules short: what to build, why it matters, and how to check it. Never change a rule silently.

## Keeping this guide current

- This guide is distilled from the project's design rules file. The source file stays the single source; this guide is a generic rewrite of it.
- Refresh it at each release. Re-read the source, add new principles, drop rules that no longer apply, and update the check table.
- Before publishing, run a privacy check: no names, addresses, device lists, account details or household values.
- The guide is published to its own read-only repository on the documentation schedule. Edit the source, not the published copy.
