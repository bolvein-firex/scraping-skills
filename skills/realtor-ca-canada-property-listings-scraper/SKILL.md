---
name: realtor-ca-canada-property-listings-scraper
description: "Scrape Canadian MLS property listings from REALTOR.ca by city, province, map bounds, pasted map URL, or listing ID. Returns prices, addresses, property facts, photos, agents, brokerages and open houses. Output fields: mlsNumber, priceDisplay, addressFull, city, province and more, as JSON rows. Use it for requests like \"REALTOR.ca canada property listings scraper\", or a CSV/JSON export of public REALTOR.ca data."
---

# REALTOR.ca Canada Property Listings Scraper

Scrape Canadian MLS property listings from REALTOR.ca by city, province, map bounds, pasted map URL, or listing ID. Returns prices, addresses, property facts, photos, agents, brokerages and open houses.

- Actor: https://apify.com/xyrelith-data/realtor-ca-property-listings-scraper (ID `xyrelith-data~realtor-ca-property-listings-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/realtor-ca-canada-property-listings-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- REALTOR.ca canada property listings scraper
- a repeatable export of public REALTOR.ca data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `propertyId`: Property Id
- `mlsNumber`: Mls Number
- `priceDisplay`: Price Display
- `addressFull`: Address Full
- `city`: City
- `province`: Province
- `propertyType`: Property Type
- `buildingType`: Building Type
- `bedrooms`: Bedrooms
- `bathrooms`: Bathrooms
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to target listings. |
| `location` | string | no | Toronto, Ontario | City, municipality, neighbourhood or province name (mode=search). Examples: `Toronto, Ontario`, `Vancouver`, `New Brunswick`. |
| `latitudeMin` | number | no |  | Southern edge of an explicit map bounding box (mode=search). Supply all four bounds together. |
| `latitudeMax` | number | no |  | Northern edge of an explicit map bounding box (mode=search). |
| `longitudeMin` | number | no |  | Western edge of an explicit map bounding box (mode=search). |
| `longitudeMax` | number | no |  | Eastern edge of an explicit map bounding box (mode=search). |
| `centerLatitude` | number | no |  | Latitude of a center point for a radius search (mode=search). Use with centerLongitude and radiusKm. |
| `centerLongitude` | number | no |  | Longitude of a center point for a radius search (mode=search). |
| `radiusKm` | number | no |  | Radius around the center point, in kilometres (mode=search). |
| `mapUrls` | array | no | [] | One or more realtor.ca map URLs whose bounding box and filters are kept (mode=mapUrl). |
| `listingUrls` | array | no | [] | realtor.ca listing URLs, bare property IDs, or MLS numbers (mode=listingIds). |
| `transactionType` | string | no | forSale | For-sale listings, monthly rentals, or recent sales. |
| `propertyType` | string | no | any | Residential category or commercial category. |
| `buildingType` | string | no | any | Optional building type inside the selected property type. |

35 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "includeDetails": false,
  "sweepGaps": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~realtor-ca-property-listings-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~realtor-ca-property-listings-scraper/runs" \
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
