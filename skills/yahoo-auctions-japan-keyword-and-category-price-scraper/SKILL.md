---
name: yahoo-auctions-japan-keyword-and-category-price-scraper
description: "Search Yahoo Auctions Japan by keyword, category, seller or item ID. Get live bids and buy-it-now prices, ended-auction final prices, condition, bid and watch counts, shipping, seller ratings and full item details — with price, condition, listing-type and prefecture filters. Output fields: title, currentPrice, buyItNowPrice, bids, watchCount and more, as JSON rows. Use it for requests like \"Yahoo auctions japan live scraper\", or a CSV/JSON export of public Yahoo data."
---

# Yahoo Auctions Japan Live & Sold Auction Scraper

Search Yahoo Auctions Japan by keyword, category, seller or item ID. Get live bids and buy-it-now prices, ended-auction final prices, condition, bid and watch counts, shipping, seller ratings and full item details — with price, condition, listing-type and prefecture filters.

- Actor: https://apify.com/vexaloom-labs/yahoo-auctions-japan-keyword-and-category-price (ID `vexaloom-labs~yahoo-auctions-japan-keyword-and-category-price`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/yahoo-auctions-japan-keyword-and-category-price-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See Yahoo auction prices before you choose keywords](https://www.youtube.com/shorts/FZOnl38BKOc)

## When to use

Use this skill when the user wants:

- Yahoo auctions japan live scraper
- a repeatable export of public Yahoo data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `itemId`: Item Id
- `title`: Title
- `currentPrice`: Current Price
- `currency`: Currency
- `buyItNowPrice`: Buy It Now Price
- `bids`: Bids
- `watchCount`: Watch Count
- `condition`: Condition
- `endDate`: End Date
- `seller`: Seller
- `prefecture`: Prefecture
- `itemUrl`: Item Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | keywordSearch | What to scrape on Yahoo Auctions Japan. |
| `searchQueries` | array | no |  | One or more keywords, Japanese or English (mode=keywordSearch, soldSearch). Each keyword is searched separately until maxItems is reached. |
| `excludeKeywords` | array | no |  | Listings containing any of these words are removed (all search modes). |
| `categoryIds` | array | no |  | Yahoo Auctions category IDs, e.g. 23336 for Computers. Used by browseCategory and as an optional filter for keywordSearch/soldSearch. |
| `sellerIds` | array | no |  | Seller IDs or seller page URLs (mode=sellerListings), e.g. FCm8JEeKSC4qTg4Ww3SAS54XL2aKF. |
| `itemIds` | array | no |  | Auction IDs or item page URLs (mode=itemDetails), e.g. w1250838886 or `https://page.auctions.yahoo.co.jp/jp/auction/w1250838886.` |
| `condition` | string | no | any | Only return listings in this condition grade. |
| `listingType` | string | no | all | Auctions, fixed-price listings, or both. |
| `sortBy` | string | no | relevance | Result order. When Yahoo's JSON endpoint is unavailable, fallback pages are sorted locally within each fetched page window. |
| `minPrice` | integer | no |  | Only include listings at or above this price in yen. |
| `maxPrice` | integer | no |  | Only include listings at or below this price in yen. |
| `priceType` | string | no | currentPrice | Use the current bid price or the buy-it-now price for minPrice/maxPrice. |
| `prefecture` | string | no |  | Only include listings located in this prefecture. |
| `freeShippingOnly` | boolean | no | false | Only return listings whose seller offers free shipping. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "PlayStation 5"
  ],
  "maxItems": 25,
  "mode": "keywordSearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~yahoo-auctions-japan-keyword-and-category-price/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~yahoo-auctions-japan-keyword-and-category-price/runs" \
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
