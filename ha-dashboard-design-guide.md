# Home Assistant dashboard design guide

A portable design model for a rich, automatic dashboard that runs inside Home Assistant. It covers what the screens show, how they sort themselves, how they reach phones, tablets, TVs and cars, and how they keep private data private. It is generic: a household fills in its own names, rooms, devices and places as data. It builds on the [GUI design guide](gui-design-guide.md), which covers the general rules for cards, controls and motion.

Status: draft 1 (1.34). Distilled from the design rules of the Nashboard project. Refresh it at each release (see [Keeping this guide current](#keeping-this-guide-current)).

## 1. The model in one paragraph

A Home Assistant dashboard is a set of cards that appear when something needs attention and leave when it no longer does. Each card reads Home Assistant entities, scripts and notifications; none of its data lives in the browser alone. Cards live on one home page and may also appear on other pages where they matter. The screen is built from the house's own data, sorted by priority and then by use, placed once, and changed gently. Phones, tablets, TVs and car displays each get the same cards in a form that suits their screen.

## 2. Principles

1. **Automatic first.** A card shows itself when the information matters (a package at the door, a window open at night, rain coming) and hides again after. A person should not have to go looking.
2. **Home Assistant is the source.** Use entities, scripts, automations and notifications. Do not build a second copy of state inside the dashboard. Store the household's own settings and history in Home Assistant user or system data, never only in the browser.
3. **Local first.** Local data and local AI (for example a local model or a camera-based check) come before any cloud service. Anything that goes to a cloud service is said so on the card.
4. **Generic by default.** Rooms, people, pets, vehicles, schools, devices and places come from setup data the household enters, never from code. A new household starts with a clean, useful screen.
5. **Calm.** Cards are placed once. They move only after a person acts, except for a rare, announced case.
6. **Readable from across the room.** Large type, few words, strong contrast. A TV view is sized from the screen, so 720p, 1080p and 4K look the same.
7. **Safe for shared screens.** A wall or kitchen screen never shows one person's private data, and a child's screen never shows adult-only setup.

## 3. Entities and data

- Read the state of real entities. A card that depends on a sensor shows a calm line ("not reporting yet") when the sensor is missing, not a broken value.
- Accept only real values. A battery card shows only a 0 to 100 percent sensor. A temperature card shows only a number with a unit.
- Never write an empty value over saved data. Refreshes that fail keep the last good value on screen and say when it was last updated.
- Store household data (places, people, rooms, schedules, card order, collapsed states) in Home Assistant user data (per person) or system data (per house). Versioned objects carry a version number; a shape change ships with a migration.
- Browser storage holds only per-device conveniences: a remembered tab, a draft text box.
- Do not copy secrets, the database or the internal storage of Home Assistant into the dashboard's data.
- Use a service call only after a person's action, and confirm anything physical (a lock, a garage door) with an actionable notification, not with a one-tap action.

## 4. Pages and cards

### The page set
A household dashboard is a set of pages. A typical set:

| Area | What it holds |
|---|---|
| Home | The front screen: an anchor image or banner, the top cards by priority, and a short summary |
| Rooms | One page per Home Assistant area, made automatically, with that room's devices and cards |
| People | Per-person pages (kids, adults, pets) with what is theirs |
| Home systems | Power, water, heating, network, storage, backups, and devices by type |
| Outside | Weather, radar, travel and maps |
| Lists | Shopping, chores, meals, plans, calendar |
| Media and cameras | Cameras, music, a TV view |
| Setup | Settings, integrations, the About page |

Pages appear only when the Home Assistant parts they need exist (no page for an absent feature). A page that waits for setup is listed under "Set up".

### Card model
- Every card has one home page and may be shown on others where it is relevant. The same live card, the same state and one "How it works" entry appear everywhere it is shown.
- Every card has a priority score. Urgent cards rank first.
- A card has a title with an icon, a short descriptive line, the live content, and an options menu (the three-dot button). The menu lists settings, "How it works", Print where useful, and "Hide" or "Move".
- A card that matters on Home is a copy that shows itself when its state matters and hides after. The copy goes away again.

### Automatic cards (examples to design for)
- Arrivals and departures, deliveries, the garage or a door left open, a window open at night.
- Weather that matters: rain coming, a freeze tonight, a storm warning.
- Chores and reminders due today, trash night, a meal plan for tonight.
- Plane overhead, a space pass, a train or bus leaving soon (with a distance and a time).
- Low batteries, a device that stopped reporting, a backup that failed.
- Energy price peaks and solar surplus.
- Something that needs a person to decide (a permission request, a delivery to confirm).

Each automatic card states when it shows, when it hides, what the person can do, and where the data came from.

### Right now
- Each page has exactly one "Right now" container, holding only live rows and a one-line summary. Quiet rows fold into one line ("All quiet, 8 things watched") that opens to the full list.
- A row for a feature that is not set up is not shown.
- The row names the thing ("Front door camera"), not the alert.

## 5. Layout on screens

- **Phones:** one column, a bottom bar of page buttons that slides sideways through the pages in menu order (main tabs first, then each group). Phone layouts are checked on both Android and iPhone widths.
- **Tablets:** two or three columns, the same card model.
- **Wall screens:** the always-on screen folds extra cards after a calm limit (more than four live rows, or more than two cards per column above the fold) and says so with a "show all" line.
- **TVs:** one non-rotating screen by default, built around the camera wall (every camera live, in a grid that fits the count), with the clock and compact weather across the top, the radar and the few most important cards beside it, and the house status along the bottom. Rotation stays an option per TV. Nothing is tappable. Only urgent cards (doorbell, person at the door, leak, fire, security, power) land on top of the screen, large, for under a minute.
- **Car displays:** follow the car rules below.

### The house banner (optional anchor)
- A drawn house or scene can anchor the top of the front page. It fills the card's edges at every width (sky to the top and sides, grass to the bottom and sides), never a grey strip.
- Status chips sit along its bottom edge, aligned with the banner's bottom edge and just below the horizon line, at every width. Chips scroll sideways when they overrun. Nothing in the drawing moves while chips scroll or data refreshes.
- Pets, if drawn, walk along card edges and never sit in the house drawing. They never cover text or buttons.
- Holiday looks change the art only seasonally and never cover controls.

### Packing and sort
- One packer per page fills a single grid with no holes at every width from phone to TV.
- Order: priority, then use (per page, a small nudge), then the household's manual moves, which always win and are remembered. Pinned cards and Right now never move because of use.
- Elevated cards show a small marker and say why.

## 6. Notifications and phones

- Phone notifications come from Home Assistant automations, sent to each person's phone. Give each platform its own settings: Android channels and importance, and iPhone sound and interruption level.
- Keep notifications to urgent or actionable events. One phone alert per security event, not one per sensor.
- Each notification that unlocks something physical is confirmed by a second step, never a single tap on the notification.
- Wear and watch faces show one-glance states only (six items or fewer).
- Companion-app sensors (battery, location, phone state) appear on a Hardware-style card, one card per device, with the key numbers in one row and the details folded.
- Where a companion app can supply a feature (widgets, quick settings, tiles), add its setup steps to the household's setup list.

## 7. Cars (Android Auto and CarPlay)

- Car features are Home Assistant entities, scripts and notifications shown by the companion app. The car shows no web page.
- Each glance shows one state. Show six items or fewer.
- Nothing physical (locks, a garage door) happens on one tap. Always confirm through an actionable notification.
- Cars in the house drawing are drawn in a stock style of the real model, tinted with the car's colour; the colour is entered in setup, since a VIN does not carry paint.

## 8. Cameras and vision

- Where a camera can confirm a feature, use it before alerting: frost on a windscreen, snow, long grass, a package on the porch, a cat fed. Use a local vision model or a camera-based detector, and fall back to the sensor alone when none is ready.
- Show the camera picture on the card that raised the alert.
- Camera pictures for analysis are taken or chosen by the person. Offer the camera first and a file picker too.
- Keep camera wall layouts simple: one large picture and a grid, tap to swap.
- Live camera pictures pause when a page is hidden.

## 9. Privacy, children and guests

- A wall screen never shows one person's private data. Private cards are set per person and never reach a shared screen.
- A child's screen has a kid lock with a PIN. Grown-up setup, add buttons and card menus sit behind the grown-ups button.
- Signing a device in as someone else never mixes two people's settings.
- Guests see only the front-of-house view unless an admin adds more.
- Door rows appear only on the front of the house or where an admin adds them.
- Anything an AI or cloud service sees is said on the card's How-it-works entry.

## 10. Setup and the household's own data

- A first-run setup asks for the household's people, rooms, places and devices, with a clear empty state for each.
- Setup data is entered in the dashboard and saved in Home Assistant, never hardcoded in the code. A household seed file may give starting values once.
- A rooms page is made automatically for every Home Assistant area; each room offers Room settings (type, which sections to show, add a card to this room).
- The setup checklist counts only the steps needed to get started. Optional extras are folded and not counted.
- Every page and card has a plain-English "How it works".

## 11. Updates, data and recovery

- Back up Home Assistant's data before every change, and keep backups on a schedule (for example the five newest, one a week and one a month).
- A new build reaches an idle screen by itself, never while someone is typing or touching.
- Every save has a loaded-first guard: never write over data that was not read yet, never write empty over data.
- Shape changes ship with a versioned migration. Old data keeps working.
- Undo is available for hide, swipe-off and remove actions, and for the last change to a list.

## 12. Quality checks for a Home Assistant dashboard

| Check | What it verifies |
|---|---|
| Load | The dashboard loads with no crash on an empty house and a full house |
| Save | Every save is guarded, never writes empty, and carries a version |
| Private | A shared or wall screen shows no private data |
| Owner | Signing in as someone else does not mix settings |
| Calm | No card moves during a minute of live updates unless a person acted |
| Flow and gap | Cards pack with no holes, and gaps match the column gap |
| Right now | Exactly one Right now container per page |
| How it works | Every card has exactly one entry, with no duplicates |
| Priority | Every card has a priority score |
| Generic | No household values are hardcoded |
| Maps | Every map works at every zoom, with a legend for every line style |
| Display | The TV screen fits at 1280, 1920 and 3840 wide, in light and dark |
| Car | Car screens show six items or fewer and confirm any physical action |
| Notifications | Android and iPhone settings are both set for each alert |
| YAML | Every Home Assistant YAML file passes the YAML check and a configuration check before reload |
| Docs | Docs match the app, and the screenshots match the current build |

Run the full set before every release, plus the general GUI checks in the [GUI design guide](gui-design-guide.md).

## 13. Deploy and reload habits

- Edit source pieces, then build a single dashboard file from them. Never hand-edit the built file.
- Validate YAML before reload. Reload only the parts that changed.
- After a deploy, list which pages and cards changed and retake the screenshots that show them.
- Write a short deploy report in plain lines.

## 14. Writing a new rule

When a design direction comes from a person, write it into this guide the same day, and say which rule changed. Keep the rule short: what to build, why it matters, and how to check it.

## Keeping this guide current

- This guide is distilled from the project's design rules and its checks. The source stays the single place to edit.
- Refresh it at each release: add new automatic cards, check types and integrations, and drop rules that no longer apply.
- Run a privacy check before publishing: no names, addresses, IP addresses, device lists, schedules or account details.
- The guide is published to its own read-only repository on the documentation schedule. Edit the source, not the published copy.
