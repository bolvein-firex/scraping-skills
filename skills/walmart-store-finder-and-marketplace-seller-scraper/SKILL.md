---
name: walmart-store-finder-and-marketplace-seller-scraper
description: "Map retail store locations from Walmart, Ross, Grocery Outlet, Coop Sverige, Wegmans, Target and IKEA with addresses, phone, hours, services and coordinates, plus Walmart marketplace seller profiles, ratings, reviews and catalogs. Output fields: source, name, storeName, city, phone and more, as JSON rows. Use it for requests like \"Walmart, ross\", or a CSV/JSON export of public Walmart data."
---

# Walmart, Ross & Grocery Outlet Store Locator and Sellers

Map retail store locations from Walmart, Ross, Grocery Outlet, Coop Sverige, Wegmans, Target and IKEA with addresses, phone, hours, services and coordinates, plus Walmart marketplace seller profiles, ratings, reviews and catalogs.

- Actor: https://apify.com/xyrelith-data/walmart-stores-sellers-scraper (ID `xyrelith-data~walmart-stores-sellers-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/walmart-store-finder-and-marketplace-seller-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build a Walmart store list you can refresh](https://www.youtube.com/shorts/TDuEw8PwtnA)

## When to use

Use this skill when the user wants:

- Walmart, ross
- a repeatable export of public Walmart data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `storeId`: Store Id
- `name`: Name
- `storeName`: Store Name
- `city`: City
- `state`: State
- `postalCode`: Postal Code
- `phone`: Phone
- `storeUrl`: Store Url

All 27 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | stores | What to collect. Unified modes: `stores` (IDs/URLs), `storeDirectory` (browse/nearby/filters), Walmart `sellers`/`sellerReviews`, and website `siteSearch`/`sitePages`. |
| `source` | string | no | walmart | Which store network to read. `auto` detects the site from pasted store, seller or page URLs. Leave `walmart` for the classic Walmart store and marketplace modes. |
| `searchQuery` | string | no |  | Depends on the source and mode: an address/city/ZIP for Ross or Target nearby store searches, a keyword for Coop store search or Wegmans/IKEA store directory, a Walmart directory… |
| `storeIds` | array | no | [] | Store IDs or store page URLs. Used in `stores` mode by Walmart, Coop, Wegmans, Target and IKEA, and as a store lookup filter for Grocery Outlet. |
| `urls` | array | no | [] | Website page URLs to fetch directly in `sitePages` mode (Ross, Grocery Outlet). Leave empty with source=groceryoutlet to browse all published pages or posts. |
| `states` | array | no | [] | US state codes or names, e.g. `AR` or `Arkansas`. Walmart walks these states' store directory; Ross and Target browse these states; all US store sources keep only matching stores. |
| `cities` | array | no | [] | City names, with or without a state, e.g. `Bentonville, AR` or `Rogers`. Used by Walmart's directory lookup and as a location/keyword filter across sources. (mode=storeDirectory) |
| `zipCodes` | array | no | [] | US ZIP codes. Walmart resolves them to its directory cities; Ross and Target search near each ZIP; other store sources filter by postal code. (mode=storeDirectory) |
| `postalCodePrefix` | string | no |  | Keep stores whose postal code starts with this prefix, e.g. `111` for central Stockholm (Coop) or `14` for western New York (Wegmans). (mode=storeDirectory) |
| `market` | string | no | us | Country market for source=ikea (52 verified markets with live store metadata), e.g. `us`, `gb`, `de`, `se`, `jp`, `cn`. (mode=storeDirectory, stores) |
| `storeFormat` | string | no | any | Only keep Walmart stores of this format; other sources keep records whose storeFormat matches when known. (mode=storeDirectory) |
| `requiredService` | string | no | any | Only keep Walmart stores that offer this service or capability; other sources match records when the field exists. (mode=storeDirectory) |
| `storeFeature` | string | no | any | Ross store feature: all stores, stores with Amazon pickup lockers, or stores in a shopping center. (mode=storeDirectory) |
| `amazonLockerOnly` | boolean | no | false | Only keep stores that offer Amazon pickup lockers (Ross). (mode=storeDirectory) |

20 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "storeIds": [
    "5260"
  ],
  "includeNearbyStores": false,
  "maxCatalogItems": 0,
  "maxReviews": 25,
  "maxItems": 1,
  "mode": "stores",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~walmart-stores-sellers-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~walmart-stores-sellers-scraper/runs" \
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
