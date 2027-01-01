---
name: reddit-media-archiver-download-videos-galleries-and-gifs
description: "Download Reddit images and videos with metadata. Search by keyword or URL, filter by date, and get hashes, dimensions, duration, codecs, media IDs, author flair and size-aware video renditions. Output fields: postTitle, subreddit, author, width, height and more, as JSON rows. Use it for requests like \"Reddit media archiver — download videos, galleries\", or a CSV/JSON export of public Reddit data."
---

# Reddit Media Archiver — Download Videos, Galleries & GIFs

Download Reddit images and videos with metadata. Search by keyword or URL, filter by date, and get hashes, dimensions, duration, codecs, media IDs, author flair and size-aware video renditions.

- Actor: https://apify.com/xyrelith-data/reddit-media-downloader (ID `xyrelith-data~reddit-media-downloader`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/reddit-media-archiver-download-videos-galleries-and-gifs/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Reddit media archiver — download videos, galleries
- a repeatable export of public Reddit data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `postTitle`: Post Title
- `mediaType`: Media Type
- `subreddit`: Subreddit
- `author`: Author
- `width`: Width
- `height`: Height
- `fileSize`: File Size
- `sha256`: Sha256
- `fileUrl`: File Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | subreddits | Pick the source of the posts. Subreddit feeds and user profiles are read newest-first or ranked; exact post URLs are read one by one; Search finds posts by keyword inside the… |
| `subreddits` | array | no | [] | Communities to pull media from. Accepts bare names, r/ handles and full URLs; combine several with a plus sign. Used when 'Where to look' is Subreddit feeds. |
| `usernames` | array | no | [] | Reddit profiles whose submitted posts should be scanned for media. Accepts bare names, u/ handles and profile URLs. Used when 'Where to look' is User profiles. |
| `postUrls` | array | no | [] | Exact Reddit posts to read. Accepts permalinks, redd.it short links, gallery URLs, bare post IDs and direct i.redd.it / v.redd.it links. Used when 'Where to look' is Exact posts. |
| `searchQueries` | array | no | [] | Words or phrases to find in post titles and text, one per line. Search runs inside every subreddit and profile you list; results are filtered and downloaded exactly like a feed. |
| `postedAfter` | string | no |  | Optional earliest post date. Accepts a date like 2026-01-01 or a full ISO timestamp. Applies to feeds and searches. Leave empty for no lower limit. |
| `postedBefore` | string | no |  | Optional latest post date. Accepts a date like 2026-01-31 or a full ISO timestamp. Applies to feeds and searches. Leave empty for no upper limit. |
| `sort` | string | no | hot | How to rank subreddit and profile posts. New is strict newest-first. Top ranks by score inside the chosen time window. Hot blends score and freshness. |
| `time` | string | no | week | How far back Top and Rising look. Ignored by New and Hot. |
| `includeNsfw` | boolean | no | false | Keep posts marked 18+ (NSFW). Off by default. |
| `minScore` | integer | no | 0 | Keep only posts with at least this score (upvotes minus downvotes). Leave at 0 to keep every post. |
| `mediaTypes` | array | no | ["image","gallery","video","gif"] | Which kinds of posts to download. Image is a standalone picture, Gallery is a multi-image post (every slide is saved), Video is a Reddit-hosted video, and GIF covers animated… |
| `maxPostsPerSource` | integer | no | 100 | How many posts containing a matching media type to read from each subreddit or profile. The run scans further back to find them, up to about 1,000 posts per source. |
| `maxFiles` | integer | no | 100 | Stop after saving this many media files across the whole run. A gallery is cut at the limit. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "subreddits": [
    "pics"
  ],
  "sort": "top",
  "mediaTypes": [
    "image",
    "gallery"
  ],
  "maxPostsPerSource": 25,
  "maxFiles": 1
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPostsPerSource` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-media-downloader/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-media-downloader/runs" \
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
