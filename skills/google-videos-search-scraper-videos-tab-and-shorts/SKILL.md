---
name: google-videos-search-scraper-videos-tab-and-shorts
description: "Search Google's Videos tab and Short videos tab by keyword, country and language. Export ranked video results with platform, channel, duration, upload date, thumbnails, and resolved video links across YouTube, TikTok, Facebook, Instagram and publisher sites. Output fields: title, platform, channelName, duration, publishedAt and more, as JSON rows. Use it for requests like \"Google videos search scraper\", or a CSV/JSON export of public Google data."
---

# Google Videos Search Scraper: Videos Tab & Shorts

Search Google's Videos tab and Short videos tab by keyword, country and language. Export ranked video results with platform, channel, duration, upload date, thumbnails, and resolved video links across YouTube, TikTok, Facebook, Instagram and publisher sites.

- Actor: https://apify.com/crawlyth-forge/google-videos-search (ID `crawlyth-forge~google-videos-search`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-videos-search-scraper-videos-tab-and-shorts/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google videos search scraper
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Caption
- `platform`: Platform
- `channelName`: Creator
- `duration`: Duration
- `publishedAt`: Published
- `videoUrl`: Video URL

All 7 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search by keyword or paste Google video search URLs. |
| `searchQueries` | array | no |  | One or more keywords or phrases. Each query is searched separately (mode=search). |
| `searchTab` | string | no | videos | Videos tab, Short videos tab, or both (mode=search). |
| `startUrls` | array | no | [] | Paste URLs copied from Google's Videos or Short videos tab (mode=byUrl). The query and tab are read from each URL. |
| `gl` | string | no | us | Google country (gl) used for the result market. |
| `hl` | string | no | auto | Google interface language (hl). Auto uses the country's own language. |
| `timeRange` | string | no | any | Limit results to videos published in this window. |
| `videoDuration` | string | no | any | Limit results by video duration. |
| `platform` | string | no | any | Keep videos from one platform or video host. |
| `safeSearch` | string | no | off | Google SafeSearch level for the search. |
| `maxItems` | integer | no | 50 | Hard cap on the total number of records returned. |
| `maxPagesPerQuery` | integer | no | 10 | How many result pages to fetch for each query and tab. Most searches stop earlier when Google runs out. |
| `resolveVideoUrls` | boolean | no | true | Resolve Google redirect links into the real video page URL on YouTube, TikTok, Facebook and other platforms. |
| `includeErrorRows` | boolean | no | false | Push one error row per failed search when no records were returned. |

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "cooking pasta"
  ],
  "hl": "en",
  "maxItems": 25,
  "maxPagesPerQuery": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-videos-search/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-videos-search/runs" \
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
