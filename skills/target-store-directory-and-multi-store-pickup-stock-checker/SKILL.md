---
name: target-store-directory-and-multi-store-pickup-stock-checker
description: "Build a Target store directory with coordinates, 14-day hours and in-store services, then check per-store order pickup, Drive Up, ship-to-store and shelf stock for many TCINs, including a state-wide availability map. Cookieless: no login or proxy setup. Output fields: mode, storeName, city, stateCode, storePrice and more, as JSON rows. Use it for requests like \"Target store directory\", or a CSV/JSON export of public Target data."
---

# Target Store Directory & Multi-Store Pickup Stock Checker

Build a Target store directory with coordinates, 14-day hours and in-store services, then check per-store order pickup, Drive Up, ship-to-store and shelf stock for many TCINs, including a state-wide availability map. Cookieless: no login or proxy setup.

- Actor: https://apify.com/crawlyth-forge/target-store-stock-scraper (ID `crawlyth-forge~target-store-stock-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/target-store-directory-and-multi-store-pickup-stock-checker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Target store directory
- a repeatable export of public Target data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `mode`: Mode
- `storeId`: Store Id
- `storeName`: Store Name
- `city`: City
- `stateCode`: State Code
- `distanceMiles`: Distance Miles
- `tcin`: Tcin
- `title`: Title
- `dpci`: Dpci
- `upc`: Upc
- `inStoreStatus`: In Store Status
- `quantity`: Quantity
- `quantityBucket`: Quantity Bucket
- `orderPickupStatus`: Order Pickup Status
- `driveUpStatus`: Drive Up Status
- `shipToStoreStatus`: Ship To Store Status
- `aisle`: Aisle
- `storePrice`: Store Price
- `onlineStatus`: Online Status

All 20 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | storeDirectory | What to fetch: a store directory with hours and services, stock for stores near one ZIP, or stock for every store in selected states. |
| `location` | string | yes | 10001 | ZIP code, city and state ("Austin, TX"), full state name or abbreviation for a state directory, or "lat,long". Stock modes use the ZIP as the search center. |
| `radiusMiles` | integer | no | 25 | Only stores within this many miles of the ZIP or coordinates are returned. Target publishes at most 20 nearby stores per query. |
| `tcins` | array | no | ["88510030"] | Target item IDs (the number after /A- in a product URL) or full target.com product URLs. Required for both stock modes; ignored by the store directory. |
| `states` | array | no |  | One or more US states for mode=stockAllStores. Each selected state is read from Target's public state store directory and checked store by store. |
| `maxStoresPerItem` | integer | no | 10 | How many of the nearest stores to keep for each TCIN in mode=stockByZip. Target returns at most 20. |
| `maxStoresPerState` | integer | no | 50 | How many stores in each selected state to check in mode=stockAllStores. Lower it to keep large states cheap. |
| `maxItems` | integer | no | 100 | Stop after this many records. Applies to store records and stock rows together. |
| `inStockOnly` | boolean | no | false | Keep only stock rows where the store has units on hand (or a limited-stock status). |
| `includeAisle` | boolean | no | true | Add Target's shelf aisle and block for stores where it publishes them. Adds one request per in-stock row. |
| `includeStorePrice` | boolean | no | true | Add the price at each in-stock store. Adds one request per in-stock row; prices can differ between stores. |

Example (`references/example-input.json`):

```json
{
  "mode": "stockByZip",
  "maxStoresPerItem": 3,
  "location": "10001",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~target-store-stock-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~target-store-stock-scraper/runs" \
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
