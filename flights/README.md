# Flights map

Static page: an animated globe of every flight in `flights.json`. No build step, no API keys, no external requests except the Google Fonts stylesheet (falls back to system fonts).

Files: `index.html` (page + script), `flights.json` (data), `d3-array.min.js`, `d3-geo.min.js`, `topojson-client.min.js` (libraries, from npm), `world.js` (Natural Earth 110m countries from world-atlas 2.0.2).

## Adding a flight

Add one line to `flights` in `flights.json`, only once the flight has been taken (the public page shows past flights only):

    {"date": "2027-01-15", "from": "DEL", "to": "BLR", "airline": "Air India", "flight": "AI2415"}

- `date` is YYYY-MM-DD. Order doesn't matter; the page sorts by date.
- `from` / `to` are IATA codes that must exist in `airports`. For a new airport add `"XXX": {"city": "Name", "lat": 0.0, "lon": 0.0}`.
- Optional `"note"` (e.g. "date approximate") shows in the footnote.

Because the page fetches `flights.json`, open it through a web server (GitHub Pages is fine), not as a local file.
