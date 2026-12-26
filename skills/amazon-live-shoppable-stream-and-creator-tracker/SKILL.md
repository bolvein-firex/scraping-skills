---
name: amazon-live-shoppable-stream-and-creator-tracker
description: "Track Amazon Live shoppable livestreams and their creators across supported marketplaces. Collect live, upcoming and replay streams with timing, thumbnails, creator profiles, categories and every featured product: ASIN, title, price, list price, deal badge, rating and review count. Output fields: status, title, creatorName, startTime, productCount and more, as JSON rows. Use it for requests like \"Amazon live shoppable stream\", or a CSV/JSON export of public Amazon data."
---

# Amazon Live Shoppable Stream & Creator Tracker

Track Amazon Live shoppable livestreams and their creators across supported marketplaces. Collect live, upcoming and replay streams with timing, thumbnails, creator profiles, categories and every featured product: ASIN, title, price, list price, deal badge, rating and review count.

- Actor: https://apify.com/crawlyth-forge/amazon-live-scraper (ID `crawlyth-forge~amazon-live-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-live-shoppable-stream-and-creator-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find the creators showing electronics live](https://www.youtube.com/shorts/xjXmJb2knZE)

## When to use

Use this skill when the user wants:

- Amazon live shoppable stream
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `status`: Status
- `title`: Title
- `creatorName`: Creator Name
- `startTime`: Start Time
- `productCount`: Product Count

All 6 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | streams | What to collect: browse a stream feed, discover creators, list a creator's recent streams, or resolve exact streams. |
| `feed` | string | no | forYou | (mode=streams) Which Amazon Live feed to browse. The Top Livestreams and Category feeds are populated on Amazon.com; For You and Upcoming are available on every supported… |
| `category` | string | no | electronics | (mode=streams, feed=category) Amazon Live category channel to browse. Category channels are populated on Amazon.com; other marketplaces return their For You feed only. |
| `status` | string | no | all | Keep only live streams, upcoming streams, replays, or all of them. |
| `marketplace` | string | no | amazon.com | Amazon marketplace whose Amazon Live catalog to collect. Full stream and product detail: Amazon.com and Amazon.in. Feed-level coverage only: Amazon.co.uk, Amazon.de and Amazon.fr. |
| `streamedWithinDays` | integer | no |  | Optional. Keep streams that started within this many days. Upcoming streams are not excluded. |
| `creatorType` | string | no | all | Keep only brand channels, influencer channels, or both. |
| `minDurationMinutes` | integer | no |  | Optional. Drop finished streams shorter than this. Streams whose duration is not published pass through. |
| `keyword` | string | no |  | Optional. Keep streams whose title contains this text (case-insensitive). |
| `creators` | array | no | [] | (mode=creators, creatorStreams) Creator names, Amazon Live channel URLs or channel IDs. Leave empty in mode=creators to use Amazon's featured creators. |
| `streamUrls` | array | no | [] | (mode=streamDetails) Amazon Live broadcast URLs or broadcast IDs. |
| `includeProducts` | boolean | no | true | Fetch title, price, list price, deal badge, rating and review count for each product shown during the stream. |
| `maxProductsPerStream` | integer | no | 10 | Maximum featured products to enrich per stream. |
| `maxItems` | integer | no | 50 | Hard cap on stream or creator records pushed to the dataset. |

Example (`references/example-input.json`):

```json
{
  "maxProductsPerStream": 3,
  "maxItems": 25,
  "mode": "streams",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-live-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-live-scraper/runs" \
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
