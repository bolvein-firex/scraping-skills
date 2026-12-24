---
name: snapchat-discover-publisher-show-extractor
description: "Collect Snapchat's public Discover feed, publisher and show profiles, complete season episode history, and episode media without a Snapchat login. Output fields: thumbnailUrl, publishedAt, videoTrackUrl, creator, previewSnap and more, as JSON rows. Use it for requests like \"Snapchat discover publisher show scraper\", or a CSV/JSON export of public Snapchat data."
---

# Snapchat Discover Publisher Show Extractor

Collect Snapchat's public Discover feed, publisher and show profiles, complete season episode history, and episode media without a Snapchat login.

- Actor: https://apify.com/nimbryxo-studio/snapchat-discover-publisher-show-extractor (ID `nimbryxo-studio~snapchat-discover-publisher-show-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/snapchat-discover-publisher-show-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Track Discover shows without copying tabs](https://www.youtube.com/shorts/sKAG0of-EC4)

## When to use

Use this skill when the user wants:

- Snapchat discover publisher show scraper
- a repeatable export of public Snapchat data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's README (Output section):

- `thumbnailUrl`: Thumbnail Url
- `publishedAt`: Published At
- `videoTrackUrl`: Video Track Url
- `creator`: Creator
- `previewSnap`: Preview Snap
- `totalSnaps`: Total Snaps
- `websiteUrl`: Website Url
- `declaredEpisodeCount`: Declared Episode Count
- `latestEpisodes`: Latest Episodes
- `status`: Status
- `message`: Message

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | discover | What to collect: the current Discover feed, publisher/show profiles, or individual episode URLs. |
| `maxStories` | integer | no | 50 | Maximum dataset records this run may push. In Discover mode this counts stories; in the other modes it counts publisher or episode records. |
| `country` | string | no | US | ISO 3166-1 alpha-2 country context used for the Discover feed and episode requests. Availability is set by Snapchat and some publishers are region-restricted. |
| `locale` | string | no | en-US | Language and region hint for the Discover feed, for example en-US or de-DE. Snapchat decides which stories match. |
| `storyTypes` | string | no | all | (mode=discover) Keep every story, only publisher shows, only public user stories, or only publisher stories. |
| `publisherUrlsOrIds` | array | no | [] | (mode=byPublisher) Publisher or show page URLs (snapchat.com/p/), story.snapchat.com links, or bare businessProfileId UUIDs. |
| `episodeUrls` | array | no | [] | (mode=byEpisodeUrl) Episode page URLs of the form snapchat.com/p//. Each URL returns one episode record with its snap list and playable HLS URL. |
| `includeEpisodes` | boolean | no | false | (mode=byPublisher) Fetch every season's full episode history instead of only the 13-14 episodes embedded in the page. Adds one request per 50 episodes and respects the episode cap. |
| `maxEpisodesPerPublisher` | integer | no | 100 | (mode=byPublisher with includeEpisodes) Maximum episodes collected across all seasons of one publisher. |
| `includeEpisodeMedia` | boolean | no | false | (mode=byPublisher) Fetch each episode's snap list and HLS video URL. Adds one request per episode; off by default. |
| `proxyConfiguration` | object | no |  | Optional advanced override. The actor works without a proxy; set this only if you want to route requests through a specific Apify Proxy configuration. |

Example (`references/example-input.json`):

```json
{
  "maxStories": 20,
  "maxEpisodesPerPublisher": 10
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~snapchat-discover-publisher-show-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~snapchat-discover-publisher-show-extractor/runs" \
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
