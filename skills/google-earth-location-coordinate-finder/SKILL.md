---
name: google-earth-location-coordinate-finder
description: "Resolve place names, addresses, coordinates and public Google Earth URLs into precise coordinates, place IDs, terrain elevation, addresses, place-card details and KML. Multiple matches, locales, regional search and URL lookup. No API key. Output fields: place_name, google_place_id, latitude, longitude, elevation_meters and more, as JSON rows. Use it for requests like \"Google earth location coordinate\", or a CSV/JSON export of public Google data."
---

# Google Earth Location Coordinate Finder

Resolve place names, addresses, coordinates and public Google Earth URLs into precise coordinates, place IDs, terrain elevation, addresses, place-card details and KML. Multiple matches, locales, regional search and URL lookup. No API key.

- Actor: https://apify.com/nimbryxo-studio/google-earth-location-coordinate-finder (ID `nimbryxo-studio~google-earth-location-coordinate-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-earth-location-coordinate-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google earth location coordinate
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `place_name`: Place name
- `google_place_id`: Google place id
- `latitude`: Latitude
- `longitude`: Longitude
- `elevation_meters`: Elevation meters
- `description`: Description
- `address`: Address
- `data_source`: Data source
- `url`: Url
- `columns`: Columns

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose whether to search by text or resolve Google Earth URLs. (mode=search / mode=byUrls) |
| `searchQueries` | array | no |  | Place names, addresses, postal codes or coordinate strings to search on Google Earth. (mode=search) Each query returns one result by default; raise 'Results per query' to collect… |
| `startUrls` | array | no |  | Public earth.google.com/web URLs to resolve. A URL can contain a search text, a resolved view with coordinates and a data token, or both. |
| `maxItems` | integer | no | 100 | Global cap on the number of location records saved across all queries or URLs. |
| `maxResultsPerQuery` | integer | no | 1 | How many Google Earth matches to save for each search query. The default of 1 keeps the exact-name match. |
| `language` | string | no | en | Language used for place names, descriptions and details returned by Google Earth. |
| `searchArea` | object | no |  | Optional north/south/east/west bounding box that biases Google Earth's ranking toward a region. Leave it unset to search worldwide. |
| `includeAddress` | boolean | no | true | Add a street address when Google's suggestion results identify the same place unambiguously. Adds one lightweight request per query. |
| `includeElevation` | boolean | no | true | Add terrain elevation in metres above sea level for every resolved coordinate, using Google Earth's public elevation service. |
| `includeKml` | boolean | no | false | Add a ready-to-import KML Placemark string to every record. Useful for opening the results in Google Earth, QGIS or other GIS tools. |

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "Eiffel Tower"
  ],
  "maxItems": 25,
  "includeAddress": false,
  "includeElevation": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-earth-location-coordinate-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-earth-location-coordinate-finder/runs" \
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
