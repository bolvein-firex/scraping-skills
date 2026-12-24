---
name: pricecharting-game-value-guide-loose-cib-and-graded
description: "Search, browse consoles or sets, or look up products by URL or ID across video games, trading cards, comics, coins, Funko Pop and LEGO. Get every condition and grade, price changes, sales volume, variants, monthly history and recent sales in USD. Output fields: title, consoleName, loosePrice, cibPrice, newPrice and more, as JSON rows. Use it for requests like \"PriceCharting collector value guide\", or a CSV/JSON export of public PriceCharting data."
---

# PriceCharting Collector Value Guide: Games, Cards & Comics

Search, browse consoles or sets, or look up products by URL or ID across video games, trading cards, comics, coins, Funko Pop and LEGO. Get every condition and grade, price changes, sales volume, variants, monthly history and recent sales in USD.

- Actor: https://apify.com/nimbryxo-studio/pricecharting-game-value-guide-loose-cib (ID `nimbryxo-studio~pricecharting-game-value-guide-loose-cib`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/pricecharting-game-value-guide-loose-cib-and-graded/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Check game prices by condition in one sheet](https://www.youtube.com/shorts/BpVfCFRMgDc)

## When to use

Use this skill when the user wants:

- PriceCharting collector value guide
- a repeatable export of public PriceCharting data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `consoleName`: Console Name
- `category`: Category
- `loosePrice`: Loose Price
- `cibPrice`: Cib Price
- `newPrice`: New Price
- `gradedPrice`: Graded Price
- `gameUrl`: Game Url

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchGames | What to scrape. |
| `query` | string | no | Super Mario | Product name, set or keyword to search (search mode). |
| `console` | string | no |  | Filter search results to one console, or choose the console/set to browse. Leave empty to search all consoles. |
| `consoleSlug` | string | no |  | Any PriceCharting console/set slug or URL, including card, comic, coin, Funko and LEGO sets (for example pokemon-base-set). Overrides the Console or set field. |
| `gameUrl` | string | no |  | One product page URL or numeric product ID (product mode). Example: `https://www.pricecharting.com/game/nintendo-64/super-mario-64` |
| `productIds` | array | no |  | More product page URLs or numeric IDs, one per line (product mode). |
| `maxItems` | integer | no | 20 | Maximum records to return. Search mode is capped at 100 by PriceCharting; console mode follows all pages. |
| `category` | string | no | all | Narrow search results to one collectible category. |
| `region` | string | no | all | Narrow search results to a release region. |
| `excludeVariants` | boolean | no | false | Skip variants such as Player's Choice, Not for Resale and reprints. |
| `searchSortBy` | string | no | popularity | Order of search results. |
| `excludeHardware` | boolean | no | false | Skip consoles, controllers and other hardware when browsing a console or set. |
| `genreName` | string | no | all | Only include products in this genre (console mode). |
| `consoleSortBy` | string | no | popularity | Order of products on a console or set page. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "searchGames"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~pricecharting-game-value-guide-loose-cib/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~pricecharting-game-value-guide-loose-cib/runs" \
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
