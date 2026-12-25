---
name: zillow-distressed-property-finder-by-city-or-zip
description: "Find foreclosure, pre-foreclosure, bank-owned, and auction properties on Zillow by city, neighborhood, or ZIP, with price, Zestimate, tax value, and property specs for each listing. Output fields: url, address, city, state, price and more, as JSON rows. Use it for requests like \"Zillow distressed property\", or a CSV/JSON export of public Zillow data."
---

# Zillow Distressed Property Finder by City or ZIP

Find foreclosure, pre-foreclosure, bank-owned, and auction properties on Zillow by city, neighborhood, or ZIP, with price, Zestimate, tax value, and property specs for each listing.

- Actor: https://apify.com/dataspryva/zillow-distressed-property-finder-by-city-or-zip (ID `dataspryva~zillow-distressed-property-finder-by-city-or-zip`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/zillow-distressed-property-finder-by-city-or-zip/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find distressed listings without the tab hunt](https://www.youtube.com/shorts/4Km7Xc_ex-w)

## When to use

Use this skill when the user wants:

- Zillow distressed property
- a repeatable export of public Zillow data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `url`: URL
- `distressType`: Type
- `address`: Address
- `city`: City
- `state`: State
- `price`: Price $
- `beds`: Beds
- `baths`: Baths
- `taxAssessedValue`: Tax Assessed Value

All 55 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `locations` | array | no |  | US locations to search, one per line: a city ("Austin, TX"), ZIP code ("78701"), neighborhood ("Hyde Park, Austin, TX") or county ("Travis County, TX"). |
| `startUrls` | array | no |  | Zillow search pages to scrape instead of (or in addition to) locations. The distress filter is layered on top of whatever the URL already filters. |
| `distressTypes` | array | no |  | Which distressed listing categories to return. Leave empty for all four. |
| `priceMin` | integer | no |  | Lower bound on the listing price. Leave blank for no minimum. |
| `priceMax` | integer | no |  | Upper bound on the listing price. Leave blank for no maximum. |
| `bedsMin` | number | no |  | Only include properties with at least this many bedrooms. Leave blank for no minimum. |
| `bathsMin` | number | no |  | Only include properties with at least this many bathrooms (decimals allowed, e.g. 1.5). Leave blank for no minimum. |
| `homeTypes` | array | no |  | Limit results to specific property types. Leave empty for all types. |
| `daysOnZillow` | string | no | any | Only include listings that have been on Zillow within this window. |
| `sortBy` | string | no | relevance | Order in which Zillow returns the listings. |
| `includeDetails` | boolean | no | true | Open each listing's detail page for the listing agent, photos, description, year built and distress flags. Adds one request per listing; rows still return without it. |
| `includeAuctionDetails` | boolean | no | false | For auction listings whose page links to auction.com, also read that public page for the auction date/time, occupancy, starting bid and lender/attorney details. |
| `maxItems` | integer | no | 100 | Maximum number of listings to return across all locations and URLs (1–5000). |

Example (`references/example-input.json`):

```json
{
  "locations": [
    "Austin, TX"
  ],
  "distressTypes": [
    "foreclosure"
  ],
  "includeDetails": false,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~zillow-distressed-property-finder-by-city-or-zip/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~zillow-distressed-property-finder-by-city-or-zip/runs" \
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
