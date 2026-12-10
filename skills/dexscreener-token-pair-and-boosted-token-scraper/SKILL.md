---
name: dexscreener-token-pair-and-boosted-token-scraper
description: "Look up decentralized exchange trading pairs by token or pair address, search tokens by name or symbol, or pull the latest boosted tokens and token profiles across 20 blockchains. Returns price, liquidity, volume, and transaction counts. Output fields: pairAddress, tokenSymbol, quoteTokenSymbol, priceUsd, liquidity and more, as JSON rows. Use it for requests like \"DexScreener token pair scraper\", or a CSV/JSON export of public DexScreener data."
---

# DexScreener Token Pair & Boosted Token Scraper

Look up decentralized exchange trading pairs by token or pair address, search tokens by name or symbol, or pull the latest boosted tokens and token profiles across 20 blockchains. Returns price, liquidity, volume, and transaction counts.

- Actor: https://apify.com/dataspryva/dexscreener-token-pair-and-boosted-token-scraper (ID `dataspryva~dexscreener-token-pair-and-boosted-token-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put token pair data in one sheet](https://www.youtube.com/shorts/ZnW67ncXJLQ)

## When to use

Use this skill when the user wants:

- DexScreener token pair scraper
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
- `info`: Info
- `flags`: Flags
- `pairUrl`: Pair Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Each mode uses its own fields below. |
| `queries` | array | no |  | Token names, symbols, pair text such as SOL/USDC, token addresses, or DexScreener URLs. Multiple queries fan out. (mode=search) |
| `tokenAddresses` | string | no |  | One or more token contract addresses or DexScreener token URLs, separated by commas or new lines. (mode=byToken, orders) |
| `pairAddresses` | array | no |  | Pair URLs, chain:pairAddress, or bare pair addresses. Bare addresses need a specific chain. (mode=byPair) |
| `chainId` | string | no | all | Blockchain to read. Required for byToken when not 'all', for bare pair addresses, and for orders. Also filters search and promotion feeds locally. |
| `customChainId` | string | no |  | Optional override for a chain added after this release, e.g. 'newchain'. When set it replaces Chain. |
| `feed` | string | no | boostedTop | Which live promotion feed to read. (mode=discovery) |
| `metaSlugs` | array | no |  | Narrative slugs such as ai, dog, cat, or x402. Run mode=metas to discover live slugs. (mode=metaPairs) |
| `allPools` | boolean | no | false | When on, byToken returns every pool of each token on the chain. When off, it returns the best pair per token. |
| `minLiquidityUsd` | number | no |  | Skip pairs with liquidity below this USD value. |
| `maxLiquidityUsd` | number | no |  | Skip pairs with liquidity above this USD value. |
| `minVolume24hUsd` | number | no |  | Skip pairs with 24-hour volume below this USD value. |
| `maxVolume24hUsd` | number | no |  | Skip pairs with 24-hour volume above this USD value. |
| `minMarketCapUsd` | number | no |  | Skip pairs below this market cap. Uses FDV when market cap is missing. |

22 more optional fields on the Actor's Input tab.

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
