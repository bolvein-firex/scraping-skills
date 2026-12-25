---
name: twitch-live-stream-channel-and-vod-metadata-extractor
description: "Get Twitch top live streams, channel profiles with socials and schedules, category directories and VODs, VOD and clip metadata, search results, or resolved twitch.tv URLs. Output fields: title, channelName, displayName, viewersCount, viewCount and more, as JSON rows. Use it for requests like \"Twitch live stream, channel scraper\", or a CSV/JSON export of public Twitch data."
---

# Twitch Live Stream, Channel & VOD Metadata Extractor

Get Twitch top live streams, channel profiles with socials and schedules, category directories and VODs, VOD and clip metadata, search results, or resolved twitch.tv URLs.

- Actor: https://apify.com/vexaloom-labs/twitch-live-stream-channel-and-vod-metadata (ID `vexaloom-labs~twitch-live-stream-channel-and-vod-metadata`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/twitch-live-stream-channel-and-vod-metadata-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Twitch research without the weekly tab crawl](https://www.youtube.com/shorts/Z310zru69Lk)

## When to use

Use this skill when the user wants:

- Twitch live stream, channel scraper
- a repeatable export of public Twitch data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `channelName`: Channel Name
- `displayName`: Display Name
- `viewersCount`: Viewers Count
- `viewCount`: View Count
- `gameName`: Game Name
- `url`: Url

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topStreams | What to fetch. |
| `searchQuery` | string | no | lirik | Free-text query for `mode=search` — matches channels, categories, and videos. |
| `searchType` | string | no | all | Restrict search results to one index. `all` returns channels, categories, and videos. |
| `channelName` | string | no |  | Twitch channel login or channel URL, e.g. `lirik` or `https://www.twitch.tv/lirik`. |
| `channelNames` | array | no | [] | Batch channel logins or channel URLs. Duplicates and the single `channelName` are merged. |
| `categorySlug` | string | no |  | Category slug (`just-chatting`), exact name (`Just Chatting`), or directory URL. |
| `videoId` | string | no |  | Twitch VOD ID or VOD URL, e.g. `2766365638`. |
| `videoIds` | array | no | [] | Batch VOD IDs or VOD URLs. Duplicates and the single `videoId` are merged. |
| `clipSlug` | string | no |  | Twitch clip slug or clip URL, e.g. `AcceptablePleasantAuberginePanicVis-EVdxDQ1vsQAQZpBS`. |
| `clipSlugs` | array | no | [] | Batch clip slugs or clip URLs. Duplicates and the single `clipSlug` are merged. |
| `twitchUrls` | array | no | [] | Channel, VOD, clip, or category URLs. Category and channel `/videos` and `/clips` tabs are supported. |
| `language` | string | no | EN | Filter live streams, VODs, and clips to one broadcast language. Leave on `(any)` for no filter. |
| `streamSort` | string | no | VIEWER_COUNT | Sort live streams by viewers (high to low or low to high), recently started, or recommended. |
| `streamTags` | array | no | [] | Only live streams carrying all of these freeform tags, e.g. `English`, `DropsEnabled`, `NoBackseating`. |

13 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "topStreams"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~twitch-live-stream-channel-and-vod-metadata/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~twitch-live-stream-channel-and-vod-metadata/runs" \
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
