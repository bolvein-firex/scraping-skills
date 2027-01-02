---
name: goldin-auction-lots-sold-comps-and-grader-intelligence
description: "Track Goldin collectibles auctions, live lots and sold prices. Filter by category, grader, grade, auction, status, price and year; get hammer prices, buyer premium, bids, images and lot URLs. Output fields: title, status, currentPrice, finalPrice, grader and more, as JSON rows. Use it for requests like \"Goldin auction lots, sold comps\", or a CSV/JSON export of public Goldin data."
---

# Goldin Auction Lots, Sold Comps & Grader Intelligence

Track Goldin collectibles auctions, live lots and sold prices. Filter by category, grader, grade, auction, status, price and year; get hammer prices, buyer premium, bids, images and lot URLs.

- Actor: https://apify.com/crawlyth-forge/goldin-auctions-scraper (ID `crawlyth-forge~goldin-auctions-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/goldin-auction-lots-sold-comps-and-grader-intelligence/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Goldin auction lots, sold comps
- a repeatable export of public Goldin data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `status`: Status
- `currentPrice`: Current Price
- `finalPrice`: Final Price
- `grader`: Grader
- `grade`: Grade
- `auctionType`: Auction Type
- `endTime`: End Time

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | lots | What to collect. Lots searches live/upcoming inventory; Sold prices searches the historical comps archive; Auctions lists auction events; By URLs resolves individual Goldin lot… |
| `searchQuery` | string | no |  | Player, set, card, team or grader words to search for. Leave empty to browse all matching lots. Used by mode=lots and mode=soldPrices. In mode=auctions it filters auction titles. |
| `lotUrls` | array | no |  | Goldin item links (goldin.co/item/...), legacy /auctions/ links, or bare meta slugs. Used by mode=byUrls. |
| `auctionId` | string | no |  | Restrict lots to one Goldin auction ID (mode=lots or mode=soldPrices). |
| `status` | string | no | live | Lot status. In mode=lots: live, upcoming or all (sold is accepted and switches to the sold archive). In mode=soldPrices it is always sold. |
| `auctionType` | string | no | all | Goldin sale format. |
| `category` | string | no | all | Goldin category filter. `all` leaves it open. |
| `subCategory` | string | no | all | Goldin sub-category such as Basketball, Pokemon or Watches. `all` leaves it open. |
| `itemType` | string | no | all | Kind of collectible. |
| `grader` | string | no | all | Certification / grading company filter. `all` leaves it open. |
| `minGrade` | number | no |  | Lowest numeric grade to keep (1-10). Lots without a numeric grade are excluded when this is set. |
| `maxGrade` | number | no |  | Highest numeric grade to keep (1-10). Lots without a numeric grade are excluded when this is set. |
| `minPrice` | integer | no |  | Lowest current bid, asking price or hammer price to keep. |
| `maxPrice` | integer | no |  | Highest current bid, asking price or hammer price to keep. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "Michael Jordan",
  "maxItems": 25,
  "includeDetails": false,
  "includeLotCounts": false,
  "mode": "lots"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~goldin-auctions-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~goldin-auctions-scraper/runs" \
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
