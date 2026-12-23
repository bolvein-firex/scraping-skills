---
name: dexscreener-token-pair-and-boosted-token-scraper
description: "Track DEX tokens, pools and markets from DexScreener, GeckoTerminal, Birdeye, Raydium, Orca, Zora, CoinGecko, Jupiter and DefiLlama across 50+ chains. Get prices, liquidity, volume, transactions, APR, TVL, OHLCV candles, boosted and trending tokens, new listings and DEX analytics. Output fields: pairAddress, tokenSymbol, quoteTokenSymbol, priceUsd, liquidity and more, as JSON rows. Use it for requests like \"DexScreener, GeckoTerminal\", or a CSV/JSON export of public DexScreener data."
---

# DexScreener, GeckoTerminal & Birdeye DEX Token Tracker

Track DEX tokens, pools and markets from DexScreener, GeckoTerminal, Birdeye, Raydium, Orca, Zora, CoinGecko, Jupiter and DefiLlama across 50+ chains. Get prices, liquidity, volume, transactions, APR, TVL, OHLCV candles, boosted and trending tokens, new listings and DEX analytics.

- Actor: https://apify.com/dataspryva/dexscreener-token-pair-and-boosted-token-scraper (ID `dataspryva~dexscreener-token-pair-and-boosted-token-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put token pair data in one sheet](https://www.youtube.com/shorts/ZnW67ncXJLQ)

## When to use

Use this skill when the user wants:

- DexScreener, GeckoTerminal
- a repeatable export of public DexScreener data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `chainId`: Chain Id
- `dexId`: Dex Id
- `pairAddress`: Pair Address
- `tokenSymbol`: Token Symbol
- `quoteTokenSymbol`: Quote Token Symbol
- `priceUsd`: Price Usd
- `liquidity`: Liquidity
- `volume`: Volume
- `marketCap`: Market Cap
- `source`: Source
- `pairUrl`: Pair Url

All 19 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Mode of the selected source. Each mode uses its own fields below. DexScreener, GeckoTerminal, Birdeye, Raydium, Orca, Zora, CoinGecko, Jupiter and DefiLlama modes are supported. |
| `source` | string | no | dexscreener | Which DEX data source to query. Keep DexScreener for the original DexScreener modes, or pick another source/API. 'auto' detects the source from pasted URLs. |
| `queries` | array | no |  | Token names, symbols, pair text such as SOL/USDC, token addresses, or DexScreener URLs. Multiple queries fan out. (mode=search) |
| `tokenAddresses` | string | no |  | One or more token contract addresses or DexScreener token URLs, separated by commas or new lines. (mode=byToken, orders) |
| `pairAddresses` | array | no |  | Pair URLs, chain:pairAddress, or bare pair addresses. Bare addresses need a specific chain. (mode=byPair) |
| `poolAddress` | string | no |  | Pool/pair address for GeckoTerminal poolDetails (or a fallback for pair lookup). Required with a specific chainId for poolDetails. |
| `chainId` | string | no | all | Blockchain to read. Required for byToken when not 'all', for bare pair addresses, and for orders. Also filters search and promotion feeds locally. |
| `customChainId` | string | no |  | Optional override for a chain added after this release, e.g. 'newchain'. When set it replaces Chain. |
| `feed` | string | no | boostedTop | Which live promotion feed to read. (mode=discovery) |
| `metaSlugs` | array | no |  | Narrative slugs such as ai, dog, cat, or x402. Run mode=metas to discover live slugs. (mode=metaPairs) |
| `newListingType` | string | no | All | Birdeye newListings filter: All, Liquidity or PriceIncrease. |
| `timeFrame` | string | no | 24h | Birdeye topMarket window: 24h or 7d. |
| `allPools` | boolean | no | false | When on, byToken returns every pool of each token on the chain. When off, it returns the best pair per token. |
| `minLiquidityUsd` | number | no |  | Skip pairs with liquidity below this USD value. |

31 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "queries": [
    "USDC"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~dexscreener-token-pair-and-boosted-token-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~dexscreener-token-pair-and-boosted-token-scraper/runs" \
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
