# Japan trip calendar

A single-page, mobile-first calendar for our Japan trip (7–19 December 2026). It is one file, `index.html`, with plain HTML, CSS and JavaScript. There is no build step, no framework and no dependencies. Photos live in `images/`.

It is deployed with GitHub Pages from the `main` branch root. **Every push to `main` goes live in about a minute.** There is nothing else to run.

## This repo and the site are public

Anyone can read them. Never add passwords, eSIM logins, passport numbers, booking confirmation PDFs or anything else private.

## How to change the trip

All content is in the data block near the top of the `<script>` in `index.html`:

- `EVENTS`: one object per calendar event.
  - `id`: unique, lowercase, no spaces.
  - `date`: `YYYY-MM-DD`. `start` / `end`: `HH:MM`, 24-hour, Tokyo time.
  - `approx: true` when the end time is a guess. It is shown with `~`.
  - `kind`: `booking`, `freetour`, `reservation`, `tickets` or `food`. This sets the colour and label.
  - `title`: the full name. `short`: 1–2 short words for the tiny grid tile. Use `­` (a soft hyphen) inside a word of 8 or more letters, e.g. `'Kama­kura'`.
  - `img`: the file name in `images/` without `.jpg`.
  - `place`: the meeting point text.
  - `maps`: an exact Google Maps link, if we have one. Otherwise set `mapsQuery`, a search string. If neither is set, `place` is searched.
  - Optional: `notes` (English), `he` (Hebrew text, shown right-to-left), `ref` (reservation ID), `todo` (shown in red), `link: { href, label }` (booking or ticket page). Without `link`, booked and free tours get a Google search link.
- `TO_BOOK`, `RESTAURANTS`, `FOOD`: the lists on the "Eat & book" tab.
- `TRIP_START`, `TRIP_END`, `GRID_START`: the trip dates. `GRID_START` must be the Sunday on or before `TRIP_START`, so the grid is full weeks.

Keep to the existing style: same field names, same quoting, events grouped by date.

## Adding a photo

Use a real photo of the place or dish, not a logo. Wikimedia Commons is a good source. Save it as `images/<name>.jpg`, about 800 px on the long side and under 300 KB, then add a line to `CREDITS.md` with its source page.

## Checking a change

- Open `index.html` in a browser at phone width (about 390 px).
- `?today=2026-12-12&now=10:15` at the end of the URL pretends it is that day and time in Tokyo, so the "today" highlight and the red now-line can be checked.
- Check all four places: the 2-week grid, the Days carousel, the day (hours) view and the event sheet.
