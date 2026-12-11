# Ashraf Baloch Portfolio

A lightweight static portfolio and weather app, designed for GitHub Pages. No build step or API key is required.

## Pages

- `index.html` — portfolio, responsive layout, and saved light/dark theme.
- `weather.html` — current weather lookup by city, using the Open-Meteo geocoding and forecast APIs. The static app does not contain a secret API key.

## Run locally

Open `index.html` in a browser, or serve the repository root with any static file server, for example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. The weather app needs an internet connection to contact Open-Meteo. GitHub Pages can host these files directly from the repository's configured publishing branch/folder.

## Quick verification checklist

- Open the portfolio on a phone-sized and desktop viewport; verify navigation, cards, and text fit.
- Toggle the theme, reload, and verify the choice persists. With no saved choice, the device color-scheme preference is used.
- Open the weather app; search for `Karachi`, then an unknown city and a blank value. Verify weather, a clear not-found message, and browser validation respectively.
- While offline, try a search and verify that a useful service error appears. Check keyboard navigation and visible focus on both pages.

## Weather data and privacy

Weather lookups send the entered city name to Open-Meteo's public geocoding API, then request current conditions by coordinates from its forecast API. No weather API key is embedded in the page. The app displays Celsius and wind speed in km/h. Review Open-Meteo's current service terms before deploying for substantial/commercial traffic.
