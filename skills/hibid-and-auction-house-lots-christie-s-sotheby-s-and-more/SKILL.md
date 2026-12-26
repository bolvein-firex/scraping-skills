---
name: hibid-and-auction-house-lots-christie-s-sotheby-s-and-more
description: "Search auction lots, bids, estimates and realized prices across HiBid, Christie's, Sotheby's, Bonhams, AuctionZip, Purple Wave, government surplus, storage units, coins and stamps, filtered by keyword, category, location, price and status. Output fields: source, title, auctionTitle, auctioneerName, soldPrice and more, as JSON rows. Use it for requests like \"HiBid & auction house lots\", or a CSV/JSON export of public HiBid data."
---

# HiBid & Auction House Lots: Christie's, Sotheby's & more

Search auction lots, bids, estimates and realized prices across HiBid, Christie's, Sotheby's, Bonhams, AuctionZip, Purple Wave, government surplus, storage units, coins and stamps, filtered by keyword, category, location, price and status.

- Actor: https://apify.com/dataspryva/hibid-auction-lots-bids-and-auctioneer-directory (ID `dataspryva~hibid-auction-lots-bids-and-auctioneer-directory`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- HiBid & auction house lots
- a repeatable export of public HiBid data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `auctionTitle`: Auction Title
- `auctioneerName`: Auctioneer Name
- `currentBid`: Current Bid
- `soldPrice`: Sold Price
- `estimateLow`: Estimate Low
- `status`: Status

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | lots | What to fetch. Source-specific modes are listed with friendly labels; `lots` works for every source and keeps HiBid's original default behavior. |
| `source` | string | no | auto | Which auction source to scrape. Leave on Auto-detect to use pasted URLs, or keep default HiBid when nothing else is selected. |
| `startUrls` | array | no | [] | Paste auction, lot, category, search, seller or auctioneer URLs. The source is detected from each host automatically; for HiBid, lot/auction URLs are split into the right lookup… |
| `searchText` | string | no | tractor | Keyword or search phrase (shared across sources). Legacy keys searchQuery/query/keyword/keywords are mapped automatically. |
| `category` | string | no |  | Category filter. HiBid category IDs are unchanged; other source values are accepted natively (for example AuctionZip antiques, Christies jewellery, Catawiki category slugs… |
| `department` | string | no |  | Department name/slug for auction houses (Bonhams, Christie's, Heritage, Sotheby's). |
| `containsKeyword` | string | no |  | Keep only records whose title/description contains this text (Christie's, Delcampe, and client-side checks). |
| `searchMode` | string | no | simple | CoinArchives search syntax. |
| `searchFields` | string | no | 1 | iCollector search field selector. |
| `exactKeywords` | boolean | no | false | iCollector: require an exact keyword phrase. |
| `hasImageOnly` | boolean | no | false | iCollector: only return lots that have an image. |
| `language` | string | no | en | Listing language where the source supports locales (Catawiki). |
| `state` | string | no |  | US state or Canadian province filter (HiBid, AuctionZip, Municibid, PurpleWave, StorageTreasures, Public Surplus, GovDeals). |
| `country` | string | no |  | Country filter. Accepts ISO codes (US, GB, CA, FR, DE, etc.) or a source-specific country code where the source uses one. |

72 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "lots"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~hibid-auction-lots-bids-and-auctioneer-directory/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~hibid-auction-lots-bids-and-auctioneer-directory/runs" \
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
