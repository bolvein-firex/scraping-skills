---
name: google-maps-address-and-coordinate-geocoding-lookup
description: "Convert addresses, places and Place IDs to coordinates and back with Google Maps, look up postal codes in ~70 countries, map US coordinates to census FIPS codes, plus US Census, Open-Meteo, UK postcode and ArcGIS lookups. No API key. Output fields: source, mode, inputAddress, inputLocation, resolved and more, as JSON rows. Use it for requests like \"Google Maps geocoder\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Geocoder with Postal Code & Census FIPS Lookup

Convert addresses, places and Place IDs to coordinates and back with Google Maps, look up postal codes in ~70 countries, map US coordinates to census FIPS codes, plus US Census, Open-Meteo, UK postcode and ArcGIS lookups. No API key.

- Actor: https://apify.com/vexaloom-labs/google-maps-address-and-coordinate-geocoding (ID `vexaloom-labs~google-maps-address-and-coordinate-geocoding`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-address-and-coordinate-geocoding-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop mapping listing addresses one by one](https://www.youtube.com/shorts/-0lOqfJ73XA)

## When to use

Use this skill when the user wants:

- Google Maps geocoder
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `mode`: Mode
- `inputAddress`: Input Address
- `inputLocation`: Input Location
- `inputPlaceId`: Input Place Id
- `resolved`: Resolved
- `name`: Name
- `formattedAddress`: Formatted Address
- `location`: Location
- `latitude`: Latitude
- `longitude`: Longitude
- `placeId`: Place Id
- `featureId`: Feature Id
- `plusCode`: Plus Code
- `addressComponents`: Address Components
- `postalCode`: Postal Code
- `country`: Country
- `countryCode`: Country Code
- `placeName`: Place Name
- `state`: State

All 85 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no |  | Forward turns an address, place name or postal code into coordinates. Reverse turns a coordinate pair into the nearest address. Place ID resolves a Google Place ID or Maps URL. |
| `address` | string | no |  | One address, landmark, business name or postal code for forward geocoding. Example: 1600 Amphitheatre Parkway, Mountain View, CA. |
| `addresses` | array | no |  | One address, place name or postal code per line. Add a country bias for ambiguous postal codes. A lat,lng line is treated as reverse geocoding. |
| `location` | object | no |  | One reverse-geocoding point as {"lat": 40.7484, "lng": -73.9857}. Decimal degrees, WGS84. |
| `locations` | array | no |  | A list of reverse-geocoding points. Each item is {"lat": 40.7484, "lng": -73.9857} or a "lat,lng" string. |
| `placeId` | string | no |  | One Google Place ID (starts with ChIJ) or a full Google Maps place URL. Returns the place's address, coordinates and structured components. |
| `placeIds` | array | no |  | One Google Place ID or Google Maps place URL per line. |
| `language` | string | no | en | Language of the returned names, formatted address and country names. Google Maps translates the result; it does not translate the input. |
| `country` | string | no |  | Optional ISO 3166-1 alpha-2 country code. The country name is appended to forward queries so an ambiguous address is resolved in that country first. Leave empty for no bias. |

Example (`references/example-input.json`):

```json
{
  "mode": "forward",
  "addresses": [
    "1600 Amphitheatre Parkway, Mountain View, CA"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~google-maps-address-and-coordinate-geocoding/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~google-maps-address-and-coordinate-geocoding/runs" \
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
