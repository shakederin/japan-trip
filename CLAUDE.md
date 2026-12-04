# Japan trip calendar

A single-page, mobile-first calendar for our Japan trip (6–21 December 2026, flights included). It is one file, `index.html`, with plain HTML, CSS and JavaScript. There is no build step, no framework and no dependencies. Photos live in `images/`.

It is deployed with GitHub Pages from the `main` branch root. **Every push to `main` goes live in about a minute.** There is nothing else to run.

## Commit and push straight to `main`

This repo has one branch, `main`. When a requested change is done, commit it and push it to `main` yourself, without asking first. Pushing to `main` is how the site updates. Do not create a branch and do not open a pull request. If you started on another branch, put the commit on `main` and push `main`. After pushing, give the site link: https://shakederin.github.io/japan-trip/ (it updates within about a minute).

## This repo and the site are public

Anyone can read them. Never add passwords, eSIM logins, passport numbers, booking confirmation PDFs or anything else private.

## How to change the trip

All content is in the data block near the top of the `<script>` in `index.html`:

- `EVENTS`: one object per calendar event.
  - `id`: unique, lowercase, no spaces.
  - `date`: `YYYY-MM-DD`. `start` / `end`: `HH:MM`, 24-hour, in local time wherever the event happens (Israel, Abu Dhabi or Tokyo).
  - `approx: true` when the end time is a guess. It is shown with `~`.
  - `kind`: `booking`, `freetour`, `reservation`, `tickets`, `food` or `flight`. This sets the colour and label.
  - `title`: the full name. `short`: 1–2 short words for the tiny grid tile. Use `\u00AD` (a soft hyphen) inside a word of 8 or more letters, e.g. `'Kama\u00ADkura'`.
  - `img`: the file name in `images/` without `.jpg`.
  - `place`: the meeting point text.
  - `maps`: an exact Google Maps link, if we have one. Otherwise set `mapsQuery`, a search string. If neither is set, `place` is searched.
  - Flights also have `flight` (e.g. `'EY800'`), `from` and `to` (airport codes). The departure time is in departure-airport time, the arrival time in arrival-airport time.
  - An event that ends the next day (an overnight flight) has `endDate`, plus `contStart`: its departure time in the arrival day's local time, which is where its block starts on that day. It also has `contShort`, the grid label for the arrival day.
  - Optional: `notes` (English), `he` (Hebrew text, shown right-to-left), `ref` (reservation ID), `todo` (shown in red), `link: { href, label }` (booking or ticket page). Without `link`, booked and free tours get a Google search link.
- `TO_BOOK`, `RESTAURANTS`, `FOOD`: the lists on the "Eat & book" tab.
- `TRIP_START`, `TRIP_END`, `GRID_START`: the trip dates. `GRID_START` must be the Sunday on or before `TRIP_START`. The grid shows two weeks at a time and scrolls down to any further weeks.

Keep to the existing style: same field names, same quoting, events grouped by date.

## The trip doc

The plan lives in a Google Doc that also holds private details, so its link is never written into this repo. In cloud sessions the link is in the `TRIP_DOC_URL` environment variable; otherwise the user pastes it in the request. Take the document ID from it (the part after `/document/d/`) and read the doc as plain text with:

```
DOC_ID=$(echo "$TRIP_DOC_URL" | sed -E 's|.*/document/d/([^/]+).*|\1|')
curl -sL "https://docs.google.com/document/d/$DOC_ID/export?format=txt"
```

It redirects to `*.googleusercontent.com`, so the cloud environment must allow `docs.google.com` and `*.googleusercontent.com`.

When asked to update the site from the doc, compare the doc with the data in `index.html` and apply what differs: new events, changed dates, times or meeting points, removed events, and new food, restaurant or to-book items. The site adds details the doc lacks, so keep the existing photos, Hebrew descriptions, map links and notes. Flight times in the site were checked against the airline schedule, so keep them unless asked to change them. Never copy anything private from the doc into the repo.

## Adding a photo

Use a real photo of the place or dish, not a logo. Wikimedia Commons is a good source. Save it as `images/<name>.jpg`, about 800 px on the long side and under 300 KB, then add a line to `CREDITS.md` with its source page.

## Checking a change

- Open `index.html` in a browser at phone width (about 390 px).
- "Today" and the red now-line follow the phone's clock, which switches time zone while travelling. `?today=2026-12-12&now=10:15` at the end of the URL pretends it is that day and time, so the "today" highlight and the red now-line can be checked.
- Check all four places: the 2-week grid, the Days carousel, the day (hours) view and the event sheet.
