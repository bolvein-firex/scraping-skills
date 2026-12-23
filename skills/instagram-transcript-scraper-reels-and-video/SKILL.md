---
name: instagram-transcript-scraper-reels-and-video
description: "Instagram video to text: paste many reel, post or IGTV links and get each transcript with creator, caption and likes. Reads Instagram captions or uses AI speech-to-text in 29 languages, with optional timestamps per phrase. Export to JSON, CSV or Excel for subtitles and research. Output fields: status, postUrl, shortCode, likeCount, commentCount and more, as JSON rows. Use it for requests like \"Instagram transcript scraper\", or a CSV/JSON export of public Instagram data."
---

# Instagram Transcript Scraper - Reels & Video

Instagram video to text: paste many reel, post or IGTV links and get each transcript with creator, caption and likes. Reads Instagram captions or uses AI speech-to-text in 29 languages, with optional timestamps per phrase. Export to JSON, CSV or Excel for subtitles and research.

- Actor: https://apify.com/dataspryva/instagram-transcript-scraper-reels-and-video (ID `dataspryva~instagram-transcript-scraper-reels-and-video`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/instagram-transcript-scraper-reels-and-video/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Read creator Reels without replaying each one](https://www.youtube.com/shorts/sQqDEfzBX8A)

## When to use

Use this skill when the user wants:

- Instagram transcript scraper
- a repeatable export of public Instagram data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `status`: Status
- `postUrl`: Post Url
- `shortCode`: Short Code
- `videoIndex`: Video Index
- `userName`: User Name
- `userFullName`: User Full Name
- `pubDate`: Pub Date
- `likeCount`: Like Count
- `commentCount`: Comment Count
- `fullText`: Full Text
- `transcriptionMethod`: Transcription Method
- `segments`: Segments
- `createdAt`: Created At
- `columns`: Columns

All 23 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `videoUrls` | array | no |  | List of Instagram video or reel URLs to transcribe. Supports /p/, /reel/, and /tv/ formats. Provide this, usernames, or both. |
| `usernames` | array | no |  | Usernames whose newest posts should be checked for videos. Each entry can be a username (with or without @) or a profile link such as `https://www.instagram.com/natgeo/.` |
| `maxPosts_per_username` | integer | no | 10 | How many of each username's newest posts to check (after the date and pinned-post filters below). |
| `newerThan` | string | no |  | Skip posts published before this date. Leave empty for no date filter. Must be a date from 2000-01-01 up to the day before the run. Applies to usernames only. |
| `skipPinnedPosts` | boolean | no | false | Leave out the posts a profile has pinned to the top of its grid. Applies to usernames only. A pinned post that is also the newest post cannot be recognised and stays in. |
| `transcriptionMethod` | string | no | auto | How to extract transcripts. 'auto' tries native Instagram captions first, then falls back to Whisper AI. 'native' only uses Instagram captions. |
| `whisperModel` | string | no | base | Whisper AI model size. Larger models are more accurate but use more memory and time. Only used when transcription method involves Whisper. |
| `includeSegments` | boolean | no | false | When enabled, the output will include a 'segments' array with per-segment timestamps and text alongside the full transcript. |
| `language` | string | no |  | Language of the video audio. Leave empty for automatic detection. Only used when Whisper is active. |
| `cookies` | string | no |  | Optional. Leave empty to transcribe public videos without signing in. Paste your own Instagram cookies in JSON format to also transcribe age-restricted videos and videos of… |

Example (`references/example-input.json`):

```json
{
  "videoUrls": [
    "https://www.instagram.com/p/Dew5IIlNfMW/"
  ],
  "maxPosts_per_username": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts_per_username` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~instagram-transcript-scraper-reels-and-video/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~instagram-transcript-scraper-reels-and-video/runs" \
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
