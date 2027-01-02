---
name: google-finance-quotes-analyst-and-earnings-data
description: "Collect Google Finance quotes for stocks, ETFs, indexes, FX and crypto, or discover market movers and lists. Each quote bundles key stats, company profile, analyst ratings and price targets, latest earnings actual-versus-estimate, a quarterly income statement and news. Output fields: listName, symbol, name, price, priceTargetAverage and more, as JSON rows. Use it for requests like \"Google finance quotes, analyst\", or a CSV/JSON export of public Google data."
---

# Google Finance Quotes, Analyst & Earnings Data

Collect Google Finance quotes for stocks, ETFs, indexes, FX and crypto, or discover market movers and lists. Each quote bundles key stats, company profile, analyst ratings and price targets, latest earnings actual-versus-estimate, a quarterly income statement and news.

- Actor: https://apify.com/xyrelith-data/google-finance-scraper (ID `xyrelith-data~google-finance-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-finance-quotes-analyst-and-earnings-data/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google finance quotes, analyst
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `listName`: List
- `symbol`: Symbol
- `name`: Name
- `exchange`: Exchange
- `currency`: Currency
- `price`: Price
- `changePercent`: % Change
- `marketStatus`: Market
- `marketCap`: Market cap
- `peRatio`: P/E
- `eps`: EPS
- `dividendYield`: Dividend yield %
- `analystConsensus`: Consensus
- `analystCount`: Analysts
- `priceTargetAverage`: Avg target
- `latestEarnings`: Latest earnings
- `newsCount`: News
- `url`: URL

All 19 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | quotes | quotes fetches per-instrument pages; markets reads the Google Finance markets home lists. |
| `symbols` | array | no | ["AAPL:NASDAQ"] | Exchange-qualified symbols such as AAPL:NASDAQ, 7203:TYO, .INX:INDEXSP, EUR-USD or BTC-USD. Quote URLs are accepted too. Bare tickers use the default exchange below. |
| `defaultExchange` | string | no | NASDAQ | Exchange appended when a symbol has no SYMBOL:EXCHANGE suffix. Ignored for currency and crypto pairs. |
| `language` | string | no | en | Google Finance interface and news language. Data values stay numeric and in the instrument's own currency. |
| `marketLists` | array | no | ["mostActive"] | One or more of: mostActive, gainers, losers, indexes, currencies, crypto, futures, all. Unknown values are ignored. |
| `maxItems` | integer | no | 100 | Hard cap on records pushed, including error records. |
| `includeAfterHours` | boolean | no | true | Keep Google's extended-hours price, change and timestamp when available. |
| `includeProfile` | boolean | no | true | Keep description, CEO, founding date, headquarters, sector, industry and website. |
| `includeAnalystView` | boolean | no | true | Keep consensus, buy/hold/sell counts, price targets and recent analyst actions. |
| `includeEarnings` | boolean | no | true | Keep the latest reported EPS and revenue actual-versus-estimate plus the reported-quarter history. |
| `includeIncomeStatement` | boolean | no | true | Keep quarterly revenue, costs, operating income, EBITDA, net income, margins, EPS and tax rate. |
| `includeNews` | boolean | no | true | Keep recent instrument news stories with headline, source, age and URL. |
| `includeRelatedStocks` | boolean | no | true | Keep the related-stock quote cards Google embeds on equity pages. |
| `maxAnalystActions` | integer | no | 50 | How many recent analyst actions to keep per instrument. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "quotes"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-finance-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-finance-scraper/runs" \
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
