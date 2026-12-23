---
name: instagram-posts-and-reels-data-scraper
description: "Scrape public Instagram posts, Reels, IGTV and carousels from a list of links, no login. Get caption, hashtags, author, photo and video links, likes, comments, video plays, location and music. Export to Excel, CSV or JSON. Output fields: status, post_url, username, like_count, comment_count and more, as JSON rows. Use it for requests like \"Instagram posts and Reels data\", \"Instagram scraper\", \"Reels likes and comments\", or a CSV/JSON export of public Instagram data."
---

# Instagram Posts & Reels Data Scraper

Scrape public Instagram posts, Reels, IGTV and carousels from a list of links, no login. Get caption, hashtags, author, photo and video links, likes, comments, video plays, location and music. Export to Excel, CSV or JSON.

- Actor: https://apify.com/dataspryva/instagram-posts-and-reels-data-scraper (ID `dataspryva~instagram-posts-and-reels-data-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/instagram-posts-and-reels-data-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop copying Instagram posts by hand](https://www.youtube.com/shorts/-nIeo_RmQdw)

## When to use

Use this skill when the user wants:

- Instagram posts and Reels data
- Instagram scraper
- Reels likes and comments
- a repeatable export of public Instagram data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `status`: Status
- `post_url`: Post URL
- `username`: Username
- `author_meta`: Author
- `media_type`: Type
- `like_count`: Likes
- `comment_count`: Comments
- `pub_date`: Published
- `caption`: Caption
- `thumbnail_url`: Thumbnail

All 25 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `post_urls` | array | yes |  | Instagram post, reel or IGTV URLs to scrape. Accepts /p/, /reel/, /reels/, /tv/, and canonical username/p/shortcode formats. Duplicates are silently de-duplicated. |
| `cookies` | string | no |  | Optional. Leave empty to scrape anonymously. Paste your own Instagram cookies in JSON format to also retry age-restricted and login-protected posts with your account; posts your… |

Example (`references/example-input.json`):

```json
{
  "post_urls": [
    "https://www.instagram.com/p/Dew5IIlNfMW/"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~instagram-posts-and-reels-data-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~instagram-posts-and-reels-data-scraper/runs" \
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
