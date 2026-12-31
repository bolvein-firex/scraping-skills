---
name: tiktok-stories-and-live-stream-archiver
description: "Archive the active TikTok stories and LIVE broadcasts of a watchlist of creators, cookielessly. Saves story videos and photos plus bounded LIVE recordings to the key-value store with full metadata. Output fields: recordStatus, username, roomTitle, createdAt, peakViewers and more, as JSON rows. Use it for requests like \"TikTok stories\", or a CSV/JSON export of public TikTok data."
---

# TikTok Stories & LIVE Stream Archiver

Archive the active TikTok stories and LIVE broadcasts of a watchlist of creators, cookielessly. Saves story videos and photos plus bounded LIVE recordings to the key-value store with full metadata.

- Actor: https://apify.com/crawlyth-forge/tiktok-stories-live-archiver (ID `crawlyth-forge~tiktok-stories-live-archiver`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/tiktok-stories-and-live-stream-archiver/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- TikTok stories
- a repeatable export of public TikTok data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `contentType`: Content Type
- `recordStatus`: Record Status
- `username`: Username
- `storyType`: Story Type
- `storyId`: Story Id
- `roomTitle`: Room Title
- `createdAt`: Created At
- `expiresAt`: Expires At
- `archivedAt`: Archived At
- `peakViewers`: Peak Viewers

All 17 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `usernames` | array | yes |  | Usernames, @handles, profile URLs, story URLs or LIVE URLs. Duplicates are removed. The prefill checks Jason Derulo, who posts stories regularly. |
| `mode` | string | no | both | Stories saves each active story; LIVE checks for a live broadcast and records it; Both does the two passes over the same watchlist. |
| `maxStoriesPerProfile` | integer | no | 10 | Newest stories kept per creator. 0 keeps every active story. A value of 1 is the lightest daily run. |
| `storyOrder` | string | no | newest | Order rows within each creator. Newest first is convenient for monitoring; oldest first replays a story in posting order. |
| `downloadMedia` | boolean | no | true | Save each story video or photo slide to the key-value store and add durable links to the row. Turn off to keep only TikTok's temporary source URLs. |
| `includeProfileStatus` | boolean | no | true | Write one status row when a creator has no active story, is offline, private or missing. Keeps scheduled runs and the daily test informative. |
| `maxLiveRooms` | integer | no | 1 | How many live creators on the watchlist are recorded per run. Other live creators are listed with a skipped status. |
| `maxRecordSeconds` | integer | no | 60 | Hard stop for one broadcast. Recording stops earlier if the stream ends. The cap keeps compute and storage predictable. |
| `clipMinutes` | integer | no | 0 | 0 keeps one file. A positive value also saves consecutive N-minute clips of the recording. |
| `audioOnly` | boolean | no | false | Extract a compact M4A audio file instead of keeping the recorded video. |

Example (`references/example-input.json`):

```json
{
  "usernames": [
    "jasonderulo"
  ],
  "maxStoriesPerProfile": 1,
  "maxRecordSeconds": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxRecordSeconds` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~tiktok-stories-live-archiver/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~tiktok-stories-live-archiver/runs" \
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
