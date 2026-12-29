---
name: google-maps-osrm-and-valhalla-route-and-distance-matrix
description: "Get driving, walking, cycling and transit directions for multi-stop trips with route alternatives, turn-by-turn steps, traffic, transit fares, distance matrices, nearest-road snapping, isochrones and route optimization from Google Maps plus OSRM and Valhalla — no API key. Output fields: source, origin, destination, originResolved, destinationResolved and more, as JSON rows. Use it for requests like \"Google maps, OSRM\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps, OSRM & Valhalla Route and Distance Matrix

Get driving, walking, cycling and transit directions for multi-stop trips with route alternatives, turn-by-turn steps, traffic, transit fares, distance matrices, nearest-road snapping, isochrones and route optimization from Google Maps plus OSRM and Valhalla — no API key.

- Actor: https://apify.com/vexaloom-labs/google-maps-route-and-distance-matrix-scraper (ID `vexaloom-labs~google-maps-route-and-distance-matrix-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-osrm-and-valhalla-route-and-distance-matrix/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find the longest drives in your itinerary](https://www.youtube.com/shorts/RIsJYkdxViY)

## When to use

Use this skill when the user wants:

- Google maps, OSRM
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `origin`: Origin
- `destination`: Destination
- `originResolved`: Origin Resolved
- `destinationResolved`: Destination Resolved
- `routeName`: Route Name
- `routeIndex`: Route Index
- `isRecommended`: Is Recommended
- `travelMode`: Travel Mode
- `profile`: Profile
- `distance`: Distance
- `distanceMeters`: Distance Meters
- `duration`: Duration
- `durationSeconds`: Duration Seconds
- `durationInTraffic`: Duration In Traffic
- `typicalDuration`: Typical Duration
- `noTrafficDuration`: No Traffic Duration
- `trafficRange`: Traffic Range
- `trafficCondition`: Traffic Condition
- `departureTime`: Departure Time

All 47 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Routing engine: Auto picks Google Maps for place names/Google links and the matching engine for OSRM/Valhalla URLs or legacy coordinate inputs. |
| `mode` | string | no | route | What to scrape: one route (with optional waypoints), a distance matrix, directions/API URLs, nearest-road snapping, an isochrone polygon or an optimized multi-stop order. |
| `stops` | array | no |  | Ordered locations. Route/optimize need 2–10 stops (first is origin, last is destination, middle stops become waypoints). |
| `origins` | array | no |  | Starting locations for matrix mode. Each origin is paired with every destination below. Google Maps accepts place names or coordinates; OSRM and Valhalla require lat,lon strings. |
| `destinations` | array | no |  | Ending locations for matrix mode. Each destination is paired with every origin above. Google Maps accepts place names or coordinates; OSRM and Valhalla require lat,lon strings. |
| `directionsUrls` | array | no |  | Google Maps directions links (Google source) or OSRM API URLs (OSRM source) for URLs mode. Canonical /maps/dir/ links, short share links and OSRM route/table/nearest/trip URLs are… |
| `maxPairs` | integer | no | 100 | Maximum number of origin × destination pairs to request in matrix mode. Pairs beyond this cap are left out. |
| `travelMode` | string | no | driving | How to travel between stops. Google Maps supports driving, walking, bicycling and transit; OSRM supports driving, bicycling and walking; Valhalla supports driving, bicycling and… |
| `avoidTolls` | boolean | no | false | Driving only — ask the routing engine to avoid toll roads. If no toll-free route exists, the result may still use a toll road and is marked with avoidanceUnmet. |
| `avoidHighways` | boolean | no | false | Driving only — ask the routing engine to avoid highways and motorways. OSRM excludes motorways; Valhalla prefers non-highway roads. |
| `avoidFerries` | boolean | no | false | Prefer routes without ferry crossings across all engines. If every route uses a ferry, the result is still returned and marked with avoidanceUnmet when known. |
| `departureTime` | string | no |  | Optional ISO 8601 departure time as local time at the origin, for example 2026-06-16T10:30:00. |
| `maxAlternatives` | integer | no | 5 | Maximum number of route alternatives to return per trip, including the recommended route. Applies to route and URLs modes. |
| `maxItems` | integer | no | 50 | Global cap on the number of records pushed to the dataset. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "stops": [
    "Times Square, New York, NY",
    "Central Park, New York, NY"
  ],
  "origins": [
    "Times Square, New York, NY",
    "Grand Central Terminal, New York, NY"
  ],
  "destinations": [
    "Central Park, New York, NY",
    "Brooklyn Bridge, New York, NY",
    "JFK Airport, New York, NY"
  ],
  "maxAlternatives": 1,
  "maxItems": 25,
  "includeSteps": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~google-maps-route-and-distance-matrix-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~google-maps-route-and-distance-matrix-scraper/runs" \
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
