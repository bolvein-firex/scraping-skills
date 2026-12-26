---
name: google-street-view-panorama-and-capture-date-finder
description: "Find the nearest Street View panorama for coordinates, addresses, Place IDs, routes or grid areas. Returns panorama IDs, exact coordinates, capture dates, historical capture timelines, imagery type, contributors, neighbours and ready-to-open Street View links. No API key, browser or cookies. Output fields: mode, latitude, longitude, distanceMeters, streetViewUrl and more, as JSON rows. Use it for requests like \"Google street view panorama\", or a CSV/JSON export of public Google data."
---

# Google Street View Panorama & Capture Date Finder

Find the nearest Street View panorama for coordinates, addresses, Place IDs, routes or grid areas. Returns panorama IDs, exact coordinates, capture dates, historical capture timelines, imagery type, contributors, neighbours and ready-to-open Street View links. No API key, browser or cookies.

- Actor: https://apify.com/crawlyth-forge/google-street-view (ID `crawlyth-forge~google-street-view`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-street-view-panorama-and-capture-date-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google street view panorama
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `mode`: Mode
- `panoramaId`: Panorama Id
- `panoramaType`: Panorama Type
- `latitude`: Latitude
- `longitude`: Longitude
- `distanceMeters`: Distance Meters
- `captureDate`: Capture Date
- `locationLabel`: Location Label
- `locality`: Locality
- `historyCount`: History Count
- `streetViewUrl`: Street View Url

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | coordinates | How to choose the locations to look up. Each mode reads its own input block below. Coordinates mode reads 'Coordinates', addresses reads 'Addresses', places reads 'Place IDs and… |
| `panoramaType` | string | no | official | Official Google car, trekker and scout coverage, user photo spheres, or both. 'Any' searches official first, then user, and returns the nearer panorama. |
| `language` | string | no | en | Language for street, place and address labels. Panos without a label in this language may omit the label. |
| `maxItems` | integer | no | 2 | Stop after this many panorama or no-panorama records. Route and grid runs stop as soon as this many panoramas are found. |
| `locations` | array | no | ["40.758,-73.9855"] | Latitude,longitude pairs such as 40.758,-73.9855. A Google Maps URL with coordinates is also accepted. |
| `addresses` | array | no |  | Street addresses, postcodes, landmarks or queries. Each is geocoded to coordinates before the panorama search. |
| `places` | array | no |  | Google Place IDs (ChIJ...), Google Maps place URLs, Street View URLs with a place, or free text. Place IDs are resolved through their public place page. |
| `panoramaIds` | array | no |  | Panorama IDs such as CIHM0ogKEICAgICqqPa_Kg, or full Street View URLs. Metadata, capture date and the historical capture list are fetched directly for each panorama. |
| `routeStart` | string | no |  | Starting coordinates or an address/place that is geocoded. |
| `routeEnd` | string | no |  | Ending coordinates or an address/place that is geocoded. |
| `routeWaypoints` | array | no |  | Optional ordered points between the start and end. Each is coordinates or a geocoded address. |
| `sampleIntervalMeters` | integer | no | 50 | Distance between route samples along the straight line through the given points. Smaller values find more panoramas but make more requests. |
| `gridSouth` | number | no |  | Southern edge of the bounding box. Fill all four edges to use a bounding box, or use the centre and radius below. |
| `gridWest` | number | no |  | Western edge of the bounding box. |

15 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxSamples": 100,
  "mode": "coordinates"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-street-view/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-street-view/runs" \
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
