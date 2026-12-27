---
name: dailymotion-video-discovery-by-topic-and-channel
description: "Search Dailymotion, TED Talks, Vimeo, YouTube, Internet Archive and PeerTube by keyword, topic, channel, speaker or playlist. Get views, likes, durations, dates, tags, speakers, languages, channel details and thumbnails. Output fields: source, title, ownerUsername, views, likes and more, as JSON rows. Use it for requests like \"Video discovery\", or a CSV/JSON export of public YouTube data."
---

# Video Discovery: Dailymotion, TED, Vimeo, YouTube & More

Search Dailymotion, TED Talks, Vimeo, YouTube, Internet Archive and PeerTube by keyword, topic, channel, speaker or playlist. Get views, likes, durations, dates, tags, speakers, languages, channel details and thumbnails.

- Actor: https://apify.com/dataspryva/dailymotion-video-discovery-by-topic-and-channel (ID `dataspryva~dailymotion-video-discovery-by-topic-and-channel`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/dailymotion-video-discovery-by-topic-and-channel/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Video discovery
- a repeatable export of public YouTube data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `ownerUsername`: Owner Username
- `views`: Views
- `likes`: Likes
- `duration`: Duration
- `publishedAt`: Published At
- `videoUrl`: Video Url

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Dailymotion modes: search, trending, byTopic, byUser, byPlaylist, byVideoIds, searchUsers. TED modes: byUrls, byTopic, bySearch, bySpeaker, byPlaylist, browse. |
| `source` | string | no | auto | Which site to read. `auto` detects TED modes/fields, URL hosts and the selected topic; Dailymotion is the default for target modes. |
| `searchQueries` | array | no |  | One or more keywords to search (mode=search, bySearch, searchUsers). Each query is paginated up to Max items. Existing tasks with the old `searchQuery` field keep working. |
| `topic` | string | no | news | Dailymotion category (17 built-ins), TED topic slug (source=tedtalks), or a subject keyword when source=internetarchive and mode=byTopic. |
| `videoIds` | array | no | [] | Specific videos to look up (mode=byVideoIds, or TED byUrls). Accepts Dailymotion IDs/URLs, TED talk URLs/slugs, archive.org identifiers/URLs, Vimeo video IDs/URLs, or PeerTube… |
| `sortBy` | string | no | relevance | Result order. Dailymotion values apply where its API supports them; other sources map the closest reliable order (recent/old, visited/popular/trending) and warn when a value is… |
| `language` | string | no |  | Only include videos in this language. Leave as All languages for every language. Dailymotion maps zh-cn/zh-tw to zh; other sources apply the closest language match. |
| `country` | string | no |  | Only include Dailymotion videos published from this country (mode=search, trending). Leave as All countries for every country; other sources ignore this filter with a warning. |
| `verifiedOnly` | boolean | no | false | Only include Dailymotion videos from verified channels (mode=search, trending). Other sources ignore this filter with a warning. |
| `liveOnly` | boolean | no | false | Only include Dailymotion live streams instead of on-demand videos. Other sources ignore this filter with a warning. |
| `tag` | string | no |  | Only include records carrying this tag/subject (Dailymotion tags, Internet Archive subject, PeerTube tags, Vimeo tags, TED topics/speakers). Example: `jazz`. |
| `createdAfter` | string | no |  | Only include videos published on or after this date, as `YYYY-MM-DD`. Applied server-side on Dailymotion and client-side on TED and the other sources. |
| `createdBefore` | string | no |  | Only include videos published on or before this date, as `YYYY-MM-DD`. Applied server-side on Dailymotion and client-side on TED and the other sources. |
| `minDuration` | integer | no |  | Only include videos at least this many seconds long (applies to every video source). |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "technology news"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~dailymotion-video-discovery-by-topic-and-channel/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~dailymotion-video-discovery-by-topic-and-channel/runs" \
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
