# Fairway Golf Tracker

A mobile-first, zero-dependency golf logging experiment. An installable static web app: no sign-in, paid APIs, or backend required.

## Run

Serve the repository root via GitHub Pages (Settings → Pages → Deploy from a branch → main / root), or run `python3 -m http.server 8000` locally and open `http://localhost:8000`. GPS requires HTTPS or localhost and location permission. On iPhone, open the hosted app in Safari, then Share → Add to Home Screen. After the first successful load, the service worker caches the app shell; course lookups require internet. Data is stored in browser localStorage; export JSON backups from Home before clearing browser storage or switching devices.

## Features

- Hole-by-hole scoring, putts and penalties; partial rounds are retained, scorecards reviewable.
- Course lookup via OpenStreetMap / Nominatim and Overpass. Nearby GPS search, mapped hole paths and approximate distance to mapped end, when available. No invented pars, yardage or hole coordinates. Verify the selected tee’s data against its scorecard, edit missing values and save the course offline. Nominatim search is submit-only and cached; these public endpoints are best-effort for small-scale testing, not a guaranteed worldwide catalog.
- Manual swing logging (club, distance, result, optional known swing speed, note); club averages and on-target rates. No hardware sensor, automatic swing detection or video analysis.
- Unofficial handicap estimate for complete, rated 18-hole rounds using gross-score differentials and the WHS small-sample table. Does not apply net-double-bogey adjustments, PCC, exceptional scores, caps, or 9-hole expected scores. Not GHIN-certified and not suitable for official competition posting. https://www.usga.org/handicapping/roh/Content/rules/5%202a%20For%20Fewer%20Than%2020%20Scores.htm
- Local data, export/import, automatic round progress persistence. No cloud sync. Explicit GPS requests may share approximate location with third-party map services; no score or swing records leave the device as part of those requests.

Map data © OpenStreetMap contributors, https://www.openstreetmap.org/copyright.
