# GreenWaysImpactConsole
A visualization tool to highlight all of the value residents see each day from the Delco Green Ways Grant Program.
# Delco Green Ways Grant Program — Impact Dashboard

A single-file, interactive HTML dashboard built for the Delaware County (PA)
Green Ways Grant Program. It's designed for internal legislative/staff use —
no build tools, no server, no installation beyond opening a file.

**File:** `DelcoGreenWays_ImpactDashboard.html`

---

## What it visualizes

The dashboard tells the story of the program across four grant rounds
(2019–2023) using two kinds of numbers, clearly separated:

- **Project-level data** — sourced from the County's own GIS project layer
  (118 individual awards: project name, municipality, address, round,
  description, status, and both awarded/paid dollar amounts).
- **Program-level narrative figures** — sourced from the County's published
  "Green Ways Grant Program" storybook and the delcopa.gov round summaries
  (economic impact, medical-cost avoidance, historically-disadvantaged-
  community shares, etc.), since those aren't available at the project level.

Section by section:

| Section | What it shows |
|---|---|
| **Hero** | Topline commitment/leverage figures, styled after the program's own navy/gold stat-bar motif |
| **Program at a Glance** | The four funding categories (Conserve, Enhance, Connect, Plan & Design), with live totals computed from the data |
| **Unprecedented Benefits** | County-published ROI figures (economic impact, medical costs avoided, etc.) |
| **Equity** | Round 3/4 investment in historically disadvantaged communities, per the County's published round summaries |
| **Map** | All 118 project locations, reprojected from the source shapefile's State Plane coordinates to lat/lon, plotted on an Esri basemap (same basemap family as the County's own ArcGIS Dashboard). Filterable by round and category |
| **Coverage** | Every municipality that has received funding (47 of 49), plus round-1 acreage/trail-mile stats |
| **Rounds** | Per-round cards: projects funded, municipalities reached, complete/ongoing counts, dollars paid to date |
| **Categories** | A totals legend showing dollars awarded by grant category |
| **Award Explorer** | A sortable, filterable, searchable table of all 118 individual awards, with an expandable row for full project description, address, and payment status |
| **Spotlight** | A few completed-project case studies pulled from the program's storybook |

---

## How to "install" it

There's no install step — this is a self-contained static HTML file with the
data baked in as inline JSON.

1. Download `DelcoGreenWays_ImpactDashboard.html`.
2. Double-click it to open in any modern browser, **or** host it anywhere
   that serves static files (a county web server, GitHub Pages, S3/Netlify,
   an internal SharePoint/intranet page, etc.) — no server-side code, no
   database, and no build step required.

**One dependency to be aware of:** the map (built with [Leaflet](https://leafletjs.com))
loads from `cdnjs.cloudflare.com` at runtime. If the machine or network
opening this file blocks that domain, the map won't render — the dashboard
detects this and shows a plain-language fallback message instead of a blank
box. Every project location is still available in the Award Explorer table
regardless. If you need it to work fully offline, download `leaflet.js` /
`leaflet.css` and the Esri basemap tiles locally and update the two `<link>`/
`<script>` tags and the `L.tileLayer(...)` URLs in the file's `<head>` and
script accordingly.

---

## How developers can adapt this for other projects

Everything lives in one HTML file with three logical parts, in this order:
`<style>` → page markup → a `<script id="award-data" type="application/json">`
block holding the dataset → a final `<script>` block with all the JavaScript.

### 1. Swap in your own data

Find the `<script id="award-data" type="application/json">` block near the
bottom of the file. It's a JSON array where each object follows this shape:

```json
{
  "round": 1,
  "category": "Connect",
  "municipality": "Radnor Township",
  "location": "123 Main St, Radnor, PA",
  "project": "Radnor TAP Trail Construction",
  "description": "Full project description text...",
  "status": "Complete",
  "amountPaid": 500000,
  "amountAwarded": 500000,
  "lat": 40.0368,
  "lon": -75.3659
}
```

Replace the array with your own records using the same field names (or
rename fields and update the corresponding references in the script — search
for `RECORDS.forEach` and `r.fieldName` throughout the JS to find every
usage). `lat`/`lon` are required for a record to appear on the map; if you
don't have coordinates, the map will simply skip that point (nothing breaks).

If your source data is a shapefile (`.shp`/`.dbf`) in a projected coordinate
system rather than lat/lon, you'll need to reproject it before embedding —
see the "Where the map coordinates come from" note below.

### 2. Update the narrative/KPI text

Anything not driven by the JSON — hero stat bars, the "Unprecedented
Benefits" KPI grid, the Equity section cards, round notes (`ROUND_NOTE` in
the script), and the Spotlight case studies — is hardcoded prose in the HTML
or in a small JS object. Search the file for the dollar figures or copy you
want to change and edit directly; there's no templating layer.

### 3. Re-theme it

All colors, fonts, and spacing are CSS custom properties at the top of the
`<style>` block:

```css
:root{
  --navy:#152C52;
  --gold:#A1804A;
  --cream:#F4EFDC;
  /* ...category and status colors further down */
}
```

Category colors (`CAT_COLORS`) and status colors (`STATUS_COLORS`) are
duplicated as JS constants near the top of the final `<script>` block —
update both the CSS variables and those two JS objects together so the map,
badges, and legend stay in sync. Fonts are loaded from Google Fonts
(`Fraunces` for display, `Public Sans` for body/UI) via a `<link>` tag in
`<head>`.

### 4. Extend or remove sections

Each section is a self-contained `<section id="...">...</section>` block, and
each piece of JS that populates a section is wrapped in its own
`safe('label', function(){ ... })` call. This isolation is intentional: if
one section's script throws an error, it's caught and logged to the console
without breaking any other section on the page. When adding a new section,
follow the same pattern — wrap your setup code in `safe(...)` — so a mistake
in your addition can't take down the Award Explorer or the map.

**Note on charting:** an earlier version of this dashboard used Chart.js for
several visualizations (a municipality bar chart, an equity chart, a
category donut, etc.). Those were removed because the Chart.js CDN load was
unreliable in some deployment environments, and a failed load silently blank
those sections. If you want to reintroduce charts, prefer a library you can
bundle/self-host rather than depend on a CDN — or keep the same `safe(...)`
+ fallback-message pattern used for the Leaflet map so failures are visible
and don't cascade.

### 5. Where the map coordinates come from

The original source data was a shapefile in **NAD83 PA State Plane South
(EPSG:2272)**, in US survey feet. Since this dashboard has no server-side
processing, all 118 points were reprojected to WGS84 lat/lon **once, ahead of
time**, using a standard inverse Lambert Conformal Conic transform, and the
results were baked into the embedded JSON as `lat`/`lon`. If you're plugging
in a new shapefile with different source data, you'll need to do this
reprojection yourself (e.g., with `pyproj`, QGIS, or ArcGIS export) before
building the JSON — the dashboard itself does not read `.shp` files or
perform any projection math at runtime.

---

## Data caveats worth knowing

- **Award totals vs. published totals:** the Award Explorer reflects
  itemized project records; the County's own round-summary pages sometimes
  cite slightly different final totals due to since-withdrawn or adjusted
  awards. Where this dashboard cites a round-level total, it favors the
  County's published figure and notes the source.
- **Equity/disadvantaged-community data** is only available at the
  round level (e.g., "just over half of Round 3 funds"), not per project —
  there's no per-project flag for this in the source GIS data.
- **~50% of records** are missing a street `location`, and ~20% are missing
  a `description`, reflecting gaps in the underlying County dataset rather
  than anything dropped during dashboard construction.

---

## Credits / sources

- Delco Green Ways Grant Program storybook (2026)
- delcopa.gov Green Ways Grant Program Rounds 1–4 summaries
- County GIS project layer (`DelcoGreenways` shapefile)
- Basemap tiles: Esri (World Light Gray Canvas)
- Mapping library: [Leaflet](https://leafletjs.com)
