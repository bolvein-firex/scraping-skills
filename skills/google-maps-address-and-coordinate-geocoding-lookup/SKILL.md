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
| `source` | string | no | auto | Which lookup service to use. Auto picks Google Maps for address, reverse and Place ID modes, Zippopotam for postal-code modes, and FCC for censusBlock mode. |
| `mode` | string | no |  | What to look up: forward geocoding (address/place to coordinates), reverse geocoding (coordinates to address/geography), Place ID resolution, mixed Google batch, postal-code… |
| `address` | string | no |  | One address, landmark, business name or place name for forward geocoding. Works with Google Maps, US Census (addresses), Open-Meteo (place names) and ArcGIS. |
| `addresses` | array | no |  | One address or place name per line for forward geocoding. Works with Google Maps, US Census (US addresses), Open-Meteo (place names) and ArcGIS. |
| `postalCodes` | array | no |  | One or more postal or ZIP codes for postalCode mode. Zippopotam supports about 70 countries and spaces/hyphens (e.g. |
| `state` | string | no |  | State or region abbreviation as Zippopotam indexes it (e.g. CA for California, BE for Berlin). Used by mode=placeToPostalCode. |
| `city` | string | no |  | City or place name to resolve into postal codes (e.g. Beverly Hills). Used by mode=placeToPostalCode. |
| `location` | object | no |  | One coordinate pair as {"lat": 40.7484, "lng": -73.9857} (or {"latitude": ..., "longitude": ...}). |
| `locations` | array | no |  | A list of coordinate objects. Each item is {"lat": 40.7484, "lng": -73.9857}, {"latitude": ..., "longitude": ..., "label": "HQ"} or a "lat,lng" string. |
| `latitude` | number | no |  | Latitude in decimal degrees for a single census block or US Census coordinate lookup (e.g. 40.7128). Used together with longitude; location/locations also work. |
| `longitude` | number | no |  | Longitude in decimal degrees for a single census block or US Census coordinate lookup (e.g. -74.0060). Used together with latitude; location/locations also work. |
| `label` | string | no |  | Optional name attached to a single FCC census block result (e.g. HQ, New York City). Included as-is in the output record. |
| `placeId` | string | no |  | One Google Place ID (starts with ChIJ) or a full Google Maps place URL. Returns the place's address, coordinates and structured components. |
| `placeIds` | array | no |  | One Google Place ID or Google Maps place URL per line. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "forward",
  "addresses": [
    "1600 Amphitheatre Parkway, Mountain View, CA"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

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
