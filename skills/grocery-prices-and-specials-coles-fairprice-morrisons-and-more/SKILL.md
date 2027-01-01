---
name: grocery-prices-and-specials-coles-fairprice-morrisons-and-more
description: "Track live grocery prices and specials from Coles, FairPrice, Morrisons, Lidl, Whole Foods and Harris Farm by keyword, category or barcode. Get shelf and unit prices, promotions, brands, ingredients and nutrition. Output fields: source, name, price, wasPrice, originalPrice and more, as JSON rows. Use it for requests like \"Grocery prices\", or a CSV/JSON export of public Grocery data."
---

# Grocery Prices & Specials: Coles, FairPrice, Morrisons & More

Track live grocery prices and specials from Coles, FairPrice, Morrisons, Lidl, Whole Foods and Harris Farm by keyword, category or barcode. Get shelf and unit prices, promotions, brands, ingredients and nutrition.

- Actor: https://apify.com/crawlyth-forge/coles-au-grocery-prices-specials-catalog (ID `crawlyth-forge~coles-au-grocery-prices-specials-catalog`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/grocery-prices-and-specials-coles-fairprice-morrisons-and-more/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Grocery prices
- a repeatable export of public Grocery data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `brand`: Brand
- `price`: Price
- `wasPrice`: Was Price
- `originalPrice`: Original Price
- `discountPercent`: Discount Percent
- `unitPrice`: Unit Price
- `savingsPercent`: Savings Percent
- `isOnSpecial`: Is On Special
- `onSale`: On Sale
- `promotionType`: Promotion Type
- `barcode`: Barcode
- `categoryPathText`: Category Path Text
- `category`: Category
- `availability`: Availability
- `inStock`: In Stock
- `storeId`: Store Id
- `productUrl`: Product Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Use `search`, `category`, `specials`, `detail`, `barcode` (Coles only) or `stores` (Whole Foods only). |
| `source` | string | no | auto | Which supermarket to scrape. `auto` detects the source from pasted URLs or source-specific inputs and defaults to Coles. |
| `searchQueries` | array | no | ["milk"] | Keywords to search, one listing per query. Example: milk, weet-bix, tim tam. Used by search mode (and FairPrice specials mode). |
| `categoryUrls` | array | no | [] | Category references: a full category URL, a slug path (Coles: dairy-eggs-fridge/milk; FairPrice: fp-lion; Lidl: kitchen-household; Harris Farm: fruit-veg), a Morrisons category… |
| `morrisonsCategory` | string | no | 176739 | Morrisons UK category to browse or scan for weekly deals. |
| `lidlCategory` | string | no | kitchen-household | Lidl US category slug to browse. |
| `campaign` | string | no | all | Lidl US weekly campaign for specials mode (`all` or a named campaign). |
| `wholeFoodsCategory` | string | no | produce | Whole Foods department to browse in category mode. |
| `wholeFoodsCategoryFilter` | string | no | any | Optional Whole Foods category refinement for search mode. |
| `harrisFarmCategory` | string | no | fruit-veg | Harris Farm Markets collection to browse in category mode. |
| `productUrls` | array | no | [] | Product references for detail mode: full product URLs, product slugs/handles, numeric product IDs or SKUs/ASINs (source-dependent). |
| `barcodes` | array | no | [] | EAN-13, EAN-8, UPC or GTIN strings to resolve to Coles products (barcode mode, Coles source). |
| `specialType` | string | no | all | Which Coles specials to return in specials mode. |
| `storeId` | string | no |  | Coles supermarket number for local pricing and stock, e.g. 647. Leave empty to use postcode lookup or the default store (647). |

33 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "fairprice",
  "maxItems": 25,
  "maxPagesPerQuery": 2,
  "mode": "search",
  "maxItemsPerQuery": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~coles-au-grocery-prices-specials-catalog/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~coles-au-grocery-prices-specials-catalog/runs" \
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
