---
name: pistonheads-uk-used-car-classifieds-scraper
description: "Search PistonHeads UK used-car classifieds by keyword, make/model or the whole catalogue, with price, year, mileage, engine, body, seller and postcode filters, real pagination, images, and full spec/MOT details for chosen listings. Output fields: title, make, model, year, price and more, as JSON rows. Use it for requests like \"PistonHeads UK used car classifieds scraper\", or a CSV/JSON export of public PistonHeads data."
---

# PistonHeads UK Used Car Classifieds Scraper

Search PistonHeads UK used-car classifieds by keyword, make/model or the whole catalogue, with price, year, mileage, engine, body, seller and postcode filters, real pagination, images, and full spec/MOT details for chosen listings.

- Actor: https://apify.com/crawlyth-forge/pistonheads-uk-used-car-classifieds-scraper (ID `crawlyth-forge~pistonheads-uk-used-car-classifieds-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/pistonheads-uk-used-car-classifieds-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- PistonHeads UK used car classifieds scraper
- a repeatable export of public PistonHeads data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `make`: Make
- `model`: Model
- `year`: Year
- `price`: Price
- `mileage`: Mileage
- `fuelType`: Fuel Type
- `transmission`: Transmission
- `sellerName`: Seller Name
- `sellerType`: Seller Type
- `sellerLocation`: Seller Location
- `listedAt`: Listed At
- `imageUrl`: Image Url
- `listingUrl`: Listing Url

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search by keyword, search a make/model, browse every used car, or fetch full details for specific listing IDs. |
| `searchQuery` | string | no | ford focus | Free-text search across PistonHeads advert headlines, e.g. 'ford focus', 'bmw m3' or 'gt3 touring'. Used with mode=search. |
| `make` | string | no |  | Vehicle manufacturer, e.g. ford, bmw, porsche. Used with mode=byMakeModel. |
| `model` | string | no |  | Model name or generation phrase, e.g. focus, 3 series, 911, m3. All matching PistonHeads generations are searched. Used with mode=byMakeModel. |
| `listingIds` | array | no | [] | PistonHeads listing IDs (e.g. 21257836) or full listing URLs. Used with mode=listingDetails. |
| `minPrice` | integer | no |  | Lowest asking price to include. |
| `maxPrice` | integer | no |  | Highest asking price to include. |
| `minYear` | integer | no |  | Earliest registration year to include. |
| `maxYear` | integer | no |  | Latest registration year to include. |
| `minMileage` | integer | no |  | Lowest recorded mileage to include. |
| `maxMileage` | integer | no |  | Highest recorded mileage to include. |
| `minEngineSizeCc` | integer | no |  | Smallest engine capacity in cubic centimetres, e.g. 2000 for 2.0 litres. |
| `maxEngineSizeCc` | integer | no |  | Largest engine capacity in cubic centimetres. |
| `minEnginePowerBhp` | integer | no |  | Minimum engine power in brake horsepower. |

16 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~pistonheads-uk-used-car-classifieds-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~pistonheads-uk-used-car-classifieds-scraper/runs" \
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
