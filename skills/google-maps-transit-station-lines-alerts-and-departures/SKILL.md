---
name: google-maps-transit-station-lines-alerts-and-departures
description: "Export Google Maps transit stations by city and transit type, station name, or Maps URL/ID. Returns coordinates, address, agency, serving lines, accessibility, service alerts and live departures where published. Output fields: stationName, address, agencyName, lineNames, wheelchairAccessibleEntrance and more, as JSON rows. Use it for requests like \"Google Maps transit station lines, alerts\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Transit Station Lines, Alerts & Departures

Export Google Maps transit stations by city and transit type, station name, or Maps URL/ID. Returns coordinates, address, agency, serving lines, accessibility, service alerts and live departures where published.

- Actor: https://apify.com/crawlyth-forge/google-maps-transit-stations (ID `crawlyth-forge~google-maps-transit-stations`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-transit-station-lines-alerts-and-departures/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Maps transit station lines, alerts
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `stationName`: Station Name
- `transitType`: Transit Type
- `address`: Address
- `agencyName`: Agency Name
- `lineNames`: Line Names
- `wheelchairAccessibleEntrance`: Wheelchair Accessible Entrance
- `alertCount`: Alert Count
- `departureCount`: Departure Count

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchStations | What to collect. searchStations finds stations in a city; stationNames and stationUrls read named stations; departures returns the departure board; monitorAlerts returns only… |
| `city` | string | no | New York | City, district or area to search, e.g. `New York`, `London`, `Berlin Mitte`. Used by mode=searchStations, and as a fallback in departures/monitorAlerts when no station names or… |
| `transitTypes` | array | no | ["subway"] | Transit types to search for (mode=searchStations, and the fallback in departures/monitorAlerts). Each selected type is searched in the city. |
| `stationNames` | array | no | [] | Station names to look up (mode=stationNames, departures, monitorAlerts), e.g. `Times Sq-42 St`, `Oxford Circus`, `Alexanderplatz`. Add a city inside the name when it is ambiguous. |
| `stationUrls` | array | no | [] | Google Maps place URLs (including share links), `ChIJ...` place IDs, or `0x...:0x...` feature IDs (mode=stationUrls, departures, monitorAlerts). |
| `includeDepartures` | boolean | no | false | Attach the upcoming departures Google publishes for each station to its station record (mode=searchStations, stationNames, stationUrls). |
| `maxDeparturesPerLine` | integer | no | 3 | Maximum upcoming departures kept per line in a station record and returned per line in the departures mode. |
| `maxLinesPerStation` | integer | no | 100 | Maximum line entries kept per station. Large rail terminals can list hundreds of train numbers; raise this only when you need the full list. |
| `includeLineColors` | boolean | no | true | Resolve each line badge colour (hex) from Google's public line icon. Adds one cached request per unique line icon. |
| `includeClearedAlerts` | boolean | no | true | In mode=monitorAlerts, also emit a row when an alert present in the previous run is no longer shown. |
| `monitorStateKey` | string | no | default | Separate saved alert state for mode=monitorAlerts, so different tasks can monitor the same station independently. Keep the same value on every scheduled run. |
| `maxItems` | integer | no | 50 | Hard cap on emitted dataset rows: stations in station modes, departure rows in departures mode, change rows in monitorAlerts mode. |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "searchStations"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-maps-transit-stations/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-maps-transit-stations/runs" \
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
