# Rainfall Anomaly Tracker 🌧️

**How does recent rainfall compare to normal, anywhere on Earth?**

Rainfall Anomaly Tracker is a single-page web app that lets you click any point on the map and see how rainfall over the last 30–365 days compares to that location's 20-year historical average. No backend, no database, no build step — one HTML file, hosted on GitHub Pages.

**[→ Live demo](https://extremesam.github.io/rainfall-anomaly-tracker/)** 

![Rainfall Anomaly Tracker screenshot](/screenshot.png)

---

## Features

- 📍 **Click to inspect** — click anywhere for an instant anomaly reading: percentage and mm difference from normal, for your chosen time window
- 🎨 **Severity-colored markers** — rust for notably drier than normal, teal for notably wetter, gray for roughly normal (±15% threshold)
- 📊 **Compare up to 3 locations** — pin multiple sites; each shows its headline stat in the sidebar at a glance
- 📈 **Cumulative trend chart** — focus any pinned site to see its actual rainfall (solid line) plotted against its cumulative normal (dashed line) over the window, so you can see exactly where the gap opened up
- ⏱️ **Adjustable window** — 30/90/180/365-day trailing comparison
- ⤢ **Enlarge chart** — pop the trend chart into a larger view
- 📍 **Use my location** — jumps straight to your position via browser geolocation
- ℹ️ **About panel** — explains the data and methodology in-app

## How it works

Everything runs client-side, in the browser. For a clicked or pinned point, the app makes two calls to [NASA POWER](https://power.larc.nasa.gov/):

| Data | Source |
|---|---|
| Actual daily rainfall | POWER Daily API — `PRECTOTCORR` (Corrected Precipitation, mm/day), Agroclimatology (AG) community |
| Historical normal | POWER Climatology API — 20-year monthly average (2001–2020), same parameter and community |

For each day in the selected window, the app adds that day's actual rainfall to a running total, and adds that month's climatological average rate to a separate running total. The gap between the two running totals — in both mm and percent — is the anomaly.

| Feature | Library |
|---|---|
| Map rendering | [Leaflet.js](https://leafletjs.com/) |
| Charts | [Chart.js](https://www.chartjs.org/) |
| Base map | [CARTO](https://carto.com/basemaps) dark basemap tiles |

No API keys, no accounts, and no data is stored anywhere — every request goes straight from the visitor's browser to NASA's public API.

## Deploying your own copy

1. Fork or download this repo
2. Make sure the main file is named `index.html` at the repository root
3. In your repo, go to **Settings → Pages**, set the source to your default branch, root folder
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`

No build step, no dependencies to install — it's ready to serve as-is.

## Known limitations

- Rainfall data runs on roughly a two-day processing delay from NASA
- The climatology baseline is a fixed 20-year average (2001–2020) — it doesn't account for longer-term climate trends within that window
- Native data resolution is ~0.5° × 0.625° (roughly 50–70km), so very local, small-scale rainfall variation won't be captured precisely
- The ±15% "normal" threshold is a simple, fixed cutoff for marker coloring, not a statistical significance test

## Credits

Built by **ExtremeSam** — [github.com/extremesam](https://github.com/extremesam)

Data courtesy of NASA's Langley Research Center POWER Project.
