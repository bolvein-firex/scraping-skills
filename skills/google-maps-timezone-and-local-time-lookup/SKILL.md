---
name: google-maps-timezone-and-local-time-lookup
description: "Resolve the IANA timezone, current local time, UTC offset and daylight-saving status for Google Maps places, addresses, Place IDs or coordinates. Single or batch, with no API key, browser or login. Output fields: mode, inputAddress, inputLocation, placeName, formattedAddress and more, as JSON rows. Use it for requests like \"Google Maps timezone\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Timezone & Local Time Lookup

Resolve the IANA timezone, current local time, UTC offset and daylight-saving status for Google Maps places, addresses, Place IDs or coordinates. Single or batch, with no API key, browser or login.

- Actor: https://apify.com/dataspryva/google-maps-timezone-and-local-time-lookup (ID `dataspryva~google-maps-timezone-and-local-time-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-timezone-and-local-time-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Maps timezone
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `mode`: Mode
- `inputAddress`: Input Address
- `inputLocation`: Input Location
- `placeName`: Place Name
- `formattedAddress`: Formatted Address
- `timezone`: Timezone
- `timezoneAbbreviation`: Timezone Abbreviation
- `utcOffset`: Utc Offset
- `currentLocalTime`: Current Local Time
- `currentUtcTime`: Current Utc Time
- `dayOfWeek`: Day Of Week
- `isDaylightSavingTime`: Is Daylight Saving Time
- `googleMapsUrl`: Google Maps Url

All 28 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no |  | Coordinates resolves latitude/longitude pairs. Place looks up an address, landmark or business name. Place ID resolves a Google Place ID or Maps URL. |
| `location` | object | no |  | One coordinate as {"lat": 40.7128, "lng": -74.006}. Decimal degrees, WGS84. |
| `locations` | array | no |  | A list of coordinates, each {"lat": 40.7128, "lng": -74.006}. |
| `address` | string | no |  | One address, landmark, business name or postcode. Example: Eiffel Tower, Paris. |
| `addresses` | array | no |  | One address, landmark, business name or postcode per line. |
| `placeId` | string | no |  | One Google Place ID (starts with ChIJ) or a full Google Maps place URL. |
| `placeIds` | array | no |  | One Google Place ID or Google Maps place URL per line. |
| `language` | string | no | en | Language Google Maps uses for returned place names, addresses and country names. It does not translate the query itself. |
| `country` | string | no |  | Optional ISO 3166-1 alpha-2 country code. The country name is added to place and address queries so an ambiguous search resolves in that country first. Leave empty for no bias. |

Example (`references/example-input.json`):

```json
{
  "mode": "coordinates",
  "location": {
    "lat": 40.7128,
    "lng": -74.006
  }
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~google-maps-timezone-and-local-time-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~google-maps-timezone-and-local-time-lookup/runs" \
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
