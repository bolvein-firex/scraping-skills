---
name: youtube-shopping-products-and-channel-store-scraper
description: "Extract products creators sell or tag on YouTube: channel Store shelves, watch-page merchandise shelves and tagged-product panels, with prices, merchants, images and clean product links. Output fields: productTitle, priceText, merchantName, shelfTitle, channelName and more, as JSON rows. Use it for requests like \"YouTube shopping products scraper\", or a CSV/JSON export of public YouTube data."
---

# YouTube Shopping Products & Channel Store Scraper

Extract products creators sell or tag on YouTube: channel Store shelves, watch-page merchandise shelves and tagged-product panels, with prices, merchants, images and clean product links.

- Actor: https://apify.com/xyrelith-data/youtube-shopping-scraper (ID `xyrelith-data~youtube-shopping-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/youtube-shopping-products-and-channel-store-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- YouTube shopping products scraper
- a repeatable export of public YouTube data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `productTitle`: Product
- `priceText`: Price
- `merchantName`: Merchant
- `shelfTitle`: Shelf
- `videoId`: Video
- `channelName`: Channel
- `productUrl`: Product URL

All 46 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | channelStore | What to scrape: a channel Store tab, products tagged in specific videos, a full channel scan (Store plus latest videos and Shorts), a YouTube search for shopping-badged videos, or… |
| `channels` | array | no |  | Channel handles, URLs or IDs for the channel modes. Accepts @handle, /channel/UC..., /c/name, /user/name or a bare UC... ID. Example: @LofiGirl. |
| `videos` | array | no |  | Video URLs or 11-character IDs for the specific-videos mode, including live streams and Shorts links. Example: `https://www.youtube.com/watch?v=jfKfPfyJRdk.` |
| `searchQueries` | array | no |  | Keywords for search mode. YouTube results are filtered to videos that show a Shopping product badge, then their product cards are collected. |
| `maxVideosPerChannel` | integer | no | 10 | Latest uploads to inspect for product tags in channel full scan mode. 0 scans the Store tab only. |
| `maxVideosPerSearch` | integer | no | 20 | Shopping-badged search results to open per query in search or mixed mode. |
| `includeShorts` | boolean | no | true | Also scan the channel's Shorts tab for product cards in channelScan and mixed modes. Direct Shorts URLs are always supported. |
| `includeDescriptionLinks` | boolean | no | false | Add low-confidence external links found in video descriptions as separate rows. They may be sponsors or websites, not confirmed products, and get no invented title or price. |
| `maxProductsPerInput` | integer | no | 200 | Product rows to collect for each channel or video before moving to the next input. |
| `maxItems` | integer | no | 1000 | Dataset rows to collect across the whole run, including per-input status rows. |
| `deduplicate` | boolean | no | true | Keep one row per product, merging a product that appears in several shelves or on several inputs. |
| `includeInputStatus` | boolean | no | true | Add one row per channel or video showing whether a store or product panel exists, plus counts. Useful for channels without a store. |
| `includeUnavailable` | boolean | no | true | Keep products marked unavailable or limited in the current region. When off, only products with a working price are kept. |
| `region` | string | no | US | Two-letter region used for the request context. Prices and currency follow the region of the exit IP (the cloud default is the United States). |

1 more optional field on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "channels": [
    "@LofiGirl"
  ],
  "maxVideosPerChannel": 0,
  "maxVideosPerSearch": 5,
  "includeShorts": false,
  "maxProductsPerInput": 2,
  "maxItems": 25,
  "mode": "channelStore"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~youtube-shopping-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~youtube-shopping-scraper/runs" \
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
