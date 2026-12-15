# Metra Holiday Train Tracker

A live map of Metra's decorated Holiday Trains in Chicagoland, with upcoming trips and arrival times.

**Live site:** https://bwya77.github.io/Metra-Holiday-Train/

## Features

- **Live map** of Holiday Trains, updated every 30 seconds. Each train shows its direction, next stops and live arrival countdowns.
- **All 11 Metra lines** drawn in their own colors. Hover a line to see its name; click it to filter.
- **Line filter** for the map, the list and the schedule. Every line has a shareable link, such as [`#up-n`](https://bwya77.github.io/Metra-Holiday-Train/#up-n) or [`#bnsf`](https://bwya77.github.io/Metra-Holiday-Train/#bnsf).
- **★ Live badge** on any line with a Holiday Train running right now.
- **Upcoming Holiday Trains**, grouped by day. Tap a trip to see every stop; trips running now get a **Live on map** button.
- **Show all Metra trains** toggle, for when no Holiday Train is running.
- **Optional snow** that piles up on the page.

## How Holiday Trains are found

Metra's decorated trains run in regular service on set train numbers, for example BNSF #1224 and #1262 on weekdays. The page loads Metra's Holiday Train schedule and marks a live train as a Holiday Train when its line, train number and service date match a scheduled trip. It also honors the feed's own `holidayChristmas` flag.

## Data sources

| Data | Source | File |
| --- | --- | --- |
| Live train positions and arrival times | [Transitstat.us](https://transitstat.us) Metra feed (`store.transitstat.us/metra/transitStatus`) | loaded live |
| Holiday Train schedule | [Metra Holiday Train schedules](https://metra.com/schedules/holiday-trains/BNSF) | `holiday-schedule.json` |
| Track lines | Metra GTFS shapes, via `gtfs.piemadd.com` | `metra-lines.geojson` |
| Basemap | [CARTO](https://carto.com/basemaps) dark tiles and OpenStreetMap | loaded live |

Metra's site doesn't allow other sites to load its schedule, so the schedule is saved as a file in this repo. It covers Dec 14, 2026 through Jan 6, 2027.

## Files

```
index.html             The whole app: HTML, CSS and JavaScript, using Leaflet from cdnjs
holiday-schedule.json  Saved Holiday Train schedule
metra-lines.geojson    Track shapes for all 11 lines
.github/workflows/     GitHub Pages deploy (static HTML)
```

## Run it locally

The page loads its JSON files with `fetch`, so open it through a local server rather than as a file:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

Every push to `main` deploys to GitHub Pages through the **Deploy static content to Pages** workflow.

## Updating the Holiday Train schedule

When Metra changes its schedule, rebuild `holiday-schedule.json`:

1. Open any Metra Holiday Train page, such as https://metra.com/schedules/holiday-trains/BNSF, in Chrome.
2. Open DevTools → **Console** and paste:

```js
const codes = ['BNSF','HC','MD-N','MD-W','ME','NCS','RI','SWS','UP-N','UP-NW','UP-W'];
const names = {}, groups = {};
for (const c of codes) for (const dir of ['inbound', 'outbound']) {
  const j = await fetch(`/schedules/holiday-trains/${c}/json?direction=${dir}`).then(r => r.json()).catch(() => ({}));
  for (const t of Array.isArray(j) ? j : Object.values(j || {})) {
    if (!t || !t.stops || t.canceled) continue;
    const mid = Date.parse(t.serviceDate + 'T00:00:00-06:00') / 1000;
    const st = Object.values(t.stops).filter(s => s.active !== false && !s.skipped && s.arrivalTimestamp)
      .sort((a, b) => a.stopSequence - b.stopSequence);
    st.forEach(s => names[s.stopId] = s.stopName);
    const s = st.map(x => [x.stopId, Math.round((+x.arrivalTimestamp - mid) / 60)]);
    const k = [t.routeId, t.inbound ? 'in' : 'out', t.trainNumber, JSON.stringify(s)].join('|');
    (groups[k] ||= {l: t.routeId, d: t.inbound ? 'in' : 'out', n: t.trainNumber, dates: [], s}).dates.push(t.serviceDate);
  }
}
copy(JSON.stringify({source: 'https://metra.com/schedules/holiday-trains', generated: new Date().toISOString(),
  note: 's = [stationID, minutes after midnight Central time on each service date]', stations: names, trips: Object.values(groups)}));
```

3. The JSON is now on your clipboard. Paste it into `holiday-schedule.json`, then commit and push.

## Notes

- **CARTO key:** the basemap key is set as `CARTO_KEY` in `index.html`. It's visible to anyone, which is normal for map keys. CARTO's free tier is 5 million tile requests a month for non-commercial use.
- **Time zone:** schedule times assume Central Standard Time (UTC−6). That's correct for the whole season, which ends before daylight saving starts.
- **Data size:** each refresh downloads about 3 MB from the Transitstat.us feed.

Not affiliated with Metra. Positions and times come from Metra's data and may be delayed. For official information, see [metra.com/HolidayTrains](https://metra.com/HolidayTrains).
