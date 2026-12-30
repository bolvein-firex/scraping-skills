---
name: polymarket-market-odds-and-volume-scraper
description: "Collect Polymarket prediction markets by keyword, event, category, condition ID or market URL, or browse trending and recently resolved markets. Each record carries outcome prices, best bid/ask, spread, volume windows, liquidity, event metadata and UMA resolution status, with no login or proxy. Output fields: question, eventTitle, category, outcomePrices, bestBid and more, as JSON rows. Use it for requests like \"Polymarket market odds scraper\", or a CSV/JSON export of public Polymarket data."
---

# Polymarket Market Odds & Volume Scraper

Collect Polymarket prediction markets by keyword, event, category, condition ID or market URL, or browse trending and recently resolved markets. Each record carries outcome prices, best bid/ask, spread, volume windows, liquidity, event metadata and UMA resolution status, with no login or proxy.

- Actor: https://apify.com/crawlyth-forge/polymarket-market-odds-and-volume-scraper (ID `crawlyth-forge~polymarket-market-odds-and-volume-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/polymarket-market-odds-and-volume-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Polymarket market odds scraper
- a repeatable export of public Polymarket data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `question`: Question
- `eventTitle`: Event Title
- `category`: Category
- `outcomePrices`: Outcome Prices
- `bestBid`: Best Bid
- `bestAsk`: Best Ask
- `spread`: Spread
- `volume`: Volume
- `volume24hr`: Volume24hr
- `volume1wk`: Volume1wk
- `liquidity`: Liquidity
- `endDate`: End Date
- `resolved`: Resolved
- `winningOutcome`: Winning Outcome
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | trending | How to find markets. Search by keyword, browse the highest-volume markets, open one event, look up exact IDs, open market/event URLs, or list recently resolved markets. |
| `query` | string | no |  | Keyword for mode=search, or an event name for mode=byEvent. Examples: bitcoin, federal reserve, champions league. |
| `conditionId` | string | no |  | One Polymarket condition ID (0x...) for mode=byConditionId. Read it from any market record or the Polymarket URL. |
| `conditionIds` | array | no |  | Several condition IDs at once for mode=byConditionId. Each is fetched in batches of 20. |
| `eventSlugs` | array | no |  | Polymarket event slugs (the last part of polymarket.com/event/...) for mode=byEvent or mode=bySlug. |
| `marketSlugs` | array | no |  | Polymarket market slugs for mode=bySlug. Full URLs are also accepted. |
| `startUrls` | array | no |  | Full market or event URLs for mode=bySlug, e.g. `https://polymarket.com/event/fed-decision-in-december.` |
| `category` | string | no | all | Filter discovery by Polymarket's top-level category tag. The tag is applied server-side before pagination. |
| `minVolume` | number | no |  | Drop markets whose all-time traded volume is below this amount. |
| `minVolume24hr` | number | no |  | Drop markets that traded less than this in the last 24 hours. Useful for finding live markets only. |
| `minLiquidity` | number | no |  | Drop markets with less than this much liquidity available. |
| `resolvedOnly` | boolean | no | false | Keep only markets with a final UMA resolution. In mode=resolved this is on by default. |
| `activeOnly` | boolean | no | true | Keep only markets that are open for trading. Turn off to include closed markets. |
| `sortBy` | string | no | volume24hr | Ordering for browse and lookup modes. Search defaults to relevance; resolved markets default to newest end date. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "mode": "trending"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~polymarket-market-odds-and-volume-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~polymarket-market-odds-and-volume-scraper/runs" \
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
