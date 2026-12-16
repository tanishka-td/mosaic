# Mosaic

Mosaic is a location intelligence demo for exploring business opportunity across Maharashtra, India. Choose a business category, search for a place, and compare mapped business activity with modeled population on an interactive H3 hexagon map.

## Live Application

https://main.d1i6q84kj6cns5.amplifyapp.com/

## Demo Video

Watch the Mosaic project walkthrough:

[![Mosaic Demo](https://img.youtube.com/vi/MA5hYnL9GU8/maxresdefault.jpg)](https://youtu.be/MA5hYnL9GU8)


## Hosting and data delivery

The app is hosted on AWS Amplify, which builds this repository and serves the static `dist/` output. A push to the repository's main branch triggers a new build.

The datasets are not stored in a separate bucket or CDN. The two files the app needs at runtime, `public/data/maharashtra-hexes.json` and `public/data/maharashtra-boundary.geojson`, are committed to the repository and copied into the build. `src/App.tsx` fetches them from the app's own origin (`/data/...`).

## Features

- Pan and zoom across Maharashtra, with city, locality, and street labels from OpenStreetMap based map tiles. If the tile service is unavailable, the Maharashtra market grid remains usable on a plain map.
- Select market hexagons and compare relative opportunity for 60+ business and service categories.
- Search Maharashtra locations or pin a point on the map.
- Adjust the analysis radius from 3 km to 150 km; the displayed H3 resolution changes with the radius.
- Inspect estimated population and mapped businesses around a selected area.

## Run locally

Requires Node.js 20 or later.

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. On Windows PowerShell, use `npm.cmd` in place of `npm` if script execution is restricted.

Create a production build with `npm run build`; preview it with `npm run preview`.

## Data and limitations

The committed app data is in `public/data/` and covers Maharashtra only. Population is a modeled WorldPop 2025 estimate. Business counts are mapped OpenStreetMap features retrieved through Overpass; they are not an official or complete business registry. Opportunity scores are relative comparisons within the available data, not sales forecasts. Smaller H3 cells allocate totals from the source grid proportionally and should be treated as estimates.

Street and place labels are loaded from OpenFreeMap vector tiles and need an internet connection. Only features with an English map name are labeled, so some streets and places may be unlabeled. Location search uses Photon when available, with a curated Maharashtra city list as a fallback. Both public services are subject to availability and data coverage. Attribution and data-source details are in [`data/SOURCES.md`](data/SOURCES.md).

Radius totals estimate partial hexagon overlap by sampling one finer H3 level. This avoids counting a whole hexagon just because its center falls inside the radius, but remains an estimate rather than exact circle-polygon clipping.

## Refreshing the data

The standard app runs from the committed files in `public/data/`; refreshing data is optional. The interactive map code loads only when the map approaches the screen. Refresh scripts use the source files in the ignored `data/raw/` directory and may require Python with NumPy and Pillow for raster extraction.

```sh
npm run data:maharashtra                 # Rebuild browser files from local source data
npm run data:maharashtra-boundaries      # Download state boundaries, then rebuild
npm run data:maharashtra-businesses      # Refresh Maharashtra business counts from Overpass
npm run data:maharashtra-population      # Full population and business data refresh
```

The full refresh downloads the WorldPop raster and queries public data services. These operations can take time and may be limited by service availability. The business refresh keeps the last complete snapshot if a refresh fails.

## Hosting

- **AWS Amplify** hosts the built Vite app and rebuilds it from this repository.
- **MapLibre GL** and **H3** render the map and the hexagon grid in the browser.

### Data flow

1. The refresh scripts in `scripts/` write the grid and boundary files into `public/data/`.
2. `npm run build` bundles those files into `dist/data/`.
3. Amplify serves `dist/`, and the browser fetches the JSON from the same origin that served the page.

There is no S3 bucket and no CDN in front of the data. Everything the app loads at runtime is in this repository.

## Repository notes

`data/raw/`, `node_modules/`, and `dist/` are excluded by `.gitignore`. The two Maharashtra files under `public/data/` are the app’s runtime datasets and should remain committed. Keep credentials and local environment files out of the repository.
