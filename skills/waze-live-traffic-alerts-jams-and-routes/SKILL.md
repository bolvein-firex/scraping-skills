---
name: waze-live-traffic-alerts-jams-and-routes
description: "Live Waze map intelligence: road-closure alerts and traffic jams for any bounding box, city radius or route, plus route alternatives and optional polling for time series. Output fields: alertCategory, street, city, country, level and more, as JSON rows. Use it for requests like \"Waze live traffic\", or a CSV/JSON export of public Waze data."
---

# Waze Live Traffic: Alerts, Jams & Routes

Live Waze map intelligence: road-closure alerts and traffic jams for any bounding box, city radius or route, plus route alternatives and optional polling for time series.

- Actor: https://apify.com/xyrelith-data/waze-live-traffic-alerts-jams-routes (ID `xyrelith-data~waze-live-traffic-alerts-jams-routes`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/waze-live-traffic-alerts-jams-and-routes/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See road closures before dispatch](https://www.youtube.com/shorts/yZfbt6_Wk3E)

## When to use

Use this skill when the user wants:

- Waze live traffic
- a repeatable export of public Waze data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `alertCategory`: Alert Category
- `alertType`: Alert Type
- `street`: Street
- `city`: City
- `country`: Country
- `level`: Level
- `severity`: Severity
- `distanceMeters`: Distance Meters
- `reportedAt`: Reported At
- `polledAt`: Polled At

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | bbox | bbox reads north/south/west/east; radius geocodes a place or uses centerLat/centerLng; route builds driving alternatives between two points. |
| `north` | number | no | 40.775 | Northern edge of the bounding box (bbox mode). |
| `south` | number | no | 40.74 | Southern edge of the bounding box. |
| `west` | number | no | -74.01 | Western edge of the bounding box. |
| `east` | number | no | -73.96 | Eastern edge of the bounding box. |
| `location` | string | no |  | Place to geocode for radius mode, e.g. 'Times Square, New York'. A 'lat,lng' string is also accepted. When set, it wins over centerLat/centerLng. |
| `centerLat` | number | no | 40.758 | Latitude of the radius center. Used when location is empty. |
| `centerLng` | number | no | -73.9855 | Longitude of the radius center. Used when location is empty. |
| `radiusKm` | number | no | 2 | Radius around the center. Larger areas are tiled automatically when Waze caps a result list. |
| `fromLocation` | string | no |  | Origin place or address for route mode. When set, it wins over fromLat/fromLng. |
| `fromLat` | number | no | 40.758 | Latitude of the route origin. |
| `fromLng` | number | no | -73.9855 | Longitude of the route origin. |
| `toLocation` | string | no |  | Destination place or address for route mode. When set, it wins over toLat/toLng. |
| `toLat` | number | no | 40.6413 | Latitude of the route destination. |

18 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "centerLat": 0,
  "centerLng": 0,
  "radiusKm": 1,
  "fromLat": 0,
  "fromLng": 0,
  "toLat": 0,
  "toLng": 0,
  "routeAlternatives": 1,
  "maxItems": 25,
  "includeLineGeometry": false,
  "autoTile": false,
  "tileDepth": 0,
  "enrichArea": false,
  "maxPolls": 1,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~waze-live-traffic-alerts-jams-routes/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~waze-live-traffic-alerts-jams-routes/runs" \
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
