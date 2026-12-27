---
name: stocktwits-ticker-sentiment-and-trending-symbol-feed
description: "Scrape StockTwits messages, sentiment history and trending symbols, plus Xueqiu, East Money, 10jqka, Finviz and Yahoo Finance hot lists, quotes, K-lines, discussions and news. No login. Output fields: source, symbol, stockName, title, price and more, as JSON rows. Use it for requests like \"StockTwits & xueqiu stock sentiment and trending tickers\", or a CSV/JSON export of public StockTwits data."
---

# StockTwits & Xueqiu Stock Sentiment and Trending Tickers

Scrape StockTwits messages, sentiment history and trending symbols, plus Xueqiu, East Money, 10jqka, Finviz and Yahoo Finance hot lists, quotes, K-lines, discussions and news. No login.

- Actor: https://apify.com/dataspryva/stocktwits-ticker-sentiment-and-trending-symbol (ID `dataspryva~stocktwits-ticker-sentiment-and-trending-symbol`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/stocktwits-ticker-sentiment-and-trending-symbol-feed/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See ticker sentiment before your Friday sheet](https://www.youtube.com/shorts/Xv7gw9VMcEc)

## When to use

Use this skill when the user wants:

- StockTwits & xueqiu stock sentiment and trending tickers
- a repeatable export of public StockTwits data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `symbol`: Symbol
- `stockName`: Stock Name
- `title`: Title
- `sentiment`: Sentiment
- `price`: Price
- `changePct`: Change Pct
- `body`: Body
- `username`: Username
- `rank`: Rank
- `createdAt`: Created At

All 13 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | symbolMessages | What to fetch. Legacy aliases trendingMessages, symbolSearch, hotStocks and byStock are accepted for saved tasks. |
| `source` | string | no | stocktwits | Which platform to read. StockTwits is the default; Xueqiu and East Money cover China A-share/HK/US data, 10jqka adds Chinese hot-stock analysis, Finviz covers the US screener/news… |
| `symbols` | array | no | ["AAPL"] | Tickers or stock codes for symbol modes. StockTwits: AAPL, TSLA, BTC.X, BRK.B, SHOP.TSX, $cashtags or StockTwits symbol URLs. |
| `hotListType` | string | no | 10 | Which Xueqiu hot-stock ranking board to fetch. |
| `hotPeriod` | string | no | hour | Hourly or daily hot-stock ranking from 10jqka. |
| `marketRank` | string | no | allA | Which East Money market board to rank for movers. |
| `rankSort` | string | no | changePct | Field to rank movers by. Finviz supports changePct, volume, marketCap and peRatio; other values apply to East Money. Unsupported values fall back to changePct on Finviz. |
| `rankDirection` | string | no | desc | Top (highest first) or bottom (lowest first) of the chosen metric. |
| `usernames` | array | no | [] | StockTwits usernames without @, or profile URLs, e.g. KirRoyalTrader, `https://stocktwits.com/Fibonaccino.` |
| `searchQueries` | array | no | [] | Keywords for search mode: company names, tickers or trader names on StockTwits; Chinese keywords for Xueqiu stocks/discussions and East Money news; tickers for Finviz ticker news. |
| `searchType` | string | no | all | What to return from each query. |
| `streamFilter` | string | no | all | All = newest first, Top = StockTwits ranking, Trending = curated high-engagement posts for the ticker (up to 100). |
| `contentFilter` | string | no | all | Keep only messages with this attachment. Links = attached links; Charts = chart images or GIF/media attachments; Videos = video posts (rare). All keeps every message. |
| `sentimentFilter` | string | no | any | Keep posts by the author's self-tagged sentiment. Most posts are untagged; Any keeps all. |

18 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "symbolMessages"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~stocktwits-ticker-sentiment-and-trending-symbol/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~stocktwits-ticker-sentiment-and-trending-symbol/runs" \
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
