---
name: open-meteo-weather-air-quality-nws-alerts-and-tides-lookup
description: "Get forecasts, historical weather, climate normals, marine, flood and tide data from Open-Meteo, NWS, Met.no, NOAA and Aviation Weather, plus Europe weather alerts, NOAA space weather, EPA AQS and IQAir air quality rankings. Output fields: source, location, city, state, county and more, as JSON rows. Use it for requests like \"Open-Meteo weather, air quality, NWS alerts\", or a CSV/JSON export of public Open-Meteo data."
---

# Open-Meteo Weather, Air Quality, NWS Alerts & Tides Lookup

Get forecasts, historical weather, climate normals, marine, flood and tide data from Open-Meteo, NWS, Met.no, NOAA and Aviation Weather, plus Europe weather alerts, NOAA space weather, EPA AQS and IQAir air quality rankings.

- Actor: https://apify.com/dataspryva/open-meteo-forecast-historical-and-air-quality (ID `dataspryva~open-meteo-forecast-historical-and-air-quality`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put your site forecast in one sheet](https://www.youtube.com/shorts/op3Q_oOAW3Q)

## When to use

Use this skill when the user wants:

- Open-Meteo weather, air quality, NWS alerts
- a repeatable export of public Open-Meteo data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `location`: Location
- `city`: City
- `state`: State
- `county`: County
- `date`: Date
- `time`: Time
- `dataGranularity`: Data Granularity
- `temperature`: Temperature
- `temperatureMax`: Temperature Max
- `temperatureMin`: Temperature Min
- `precipitation`: Precipitation
- `aqi`: Aqi
- `weatherDescription`: Weather Description

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | forecast | What to fetch from the selected source: Open-Meteo datasets, NWS forecasts/alerts/observations, EPA annual AQI, IQAir rankings/city pages, Met.no forecast, NOAA tides, Aviation… |
| `source` | string | no | auto | Which public data source to use. Auto picks the source from the selected mode; set it explicitly to switch provider for a compatible mode. |
| `location` | string | no |  | City to look up automatically (e.g. Berlin, New York, Tokyo). Ignored when coordinates are supplied. |
| `locations` | array | no |  | Optional list of city names to fetch in one run (up to 20). Each is geocoded separately. |
| `coordinates` | string | no |  | Optional semicolon-separated list of latitude,longitude pairs (e.g. "52.52,13.41;48.85,2.35"). Overrides the city fields. |
| `latitude` | number | no |  | Latitude in decimal degrees (-90 to 90). Requires longitude. |
| `longitude` | number | no |  | Longitude in decimal degrees (-180 to 180). Requires latitude. |
| `timezone` | string | no | auto | Timezone for returned data. Use 'auto' to detect automatically from coordinates. |
| `customTimezone` | string | no |  | Any IANA timezone name, e.g. Europe/Lisbon or America/Bogota. Leave empty to use the dropdown. |
| `cellSelection` | string | no | land | How the weather grid cell is chosen around the coordinate. |
| `granularity` | string | no | auto | One record per day, per hour, or a single current-conditions record. Auto = daily for forecast/historical/marine, hourly for air quality. |
| `forecastDays` | integer | no | 7 | Days ahead to fetch. forecast: 1–16; air quality: 1–7; marine: 1–16; flood: 1–366. Ignored when start/end dates are set. |
| `pastDays` | integer | no | 0 | Days of recent past data to include (0–92) for forecast, air quality, marine and flood. |
| `startDate` | string | no |  | Start of the range as YYYY-MM-DD. Required for historical; optional for the other date-based modes. |

48 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "location": "Berlin",
  "forecastDays": 1,
  "maxItems": 25,
  "mode": "forecast"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~open-meteo-forecast-historical-and-air-quality/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~open-meteo-forecast-historical-and-air-quality/runs" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d @references/example-input.json)
RUN_ID=$(echo "$RUN" | jq -r '.data.id'); DATASET=$(echo "$RUN" | jq -r '.data.defaultDatasetId')
curl -s "https://api.apify.com/v2/actor-runs/$RUN_ID?waitForFinish=60" -H "Authorization: Bearer $APIFY_TOKEN" | jq -r '.data.status'
curl -s "https://api.apify.com/v2/datasets/$DATASET/items?format=json" -H "Authorization: Bearer $APIFY_TOKEN" > output.json
```

## Cost and limits

- Apify bills the Actor's usage on your account; the Actor's Pricing tab shows the current price.
- Keep the limit in the input small for a first run.

## Guardrails

- Public data only. Do not pass cookies, sessions or private account data.
- Do not use the output for spam, harassment or unlawful discrimination.
- Check the target site's terms and local law before running at scale.
