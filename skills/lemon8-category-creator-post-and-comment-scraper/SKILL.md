---
name: lemon8-category-creator-post-and-comment-scraper
description: "Scrape Lemon8 category trend feeds, creator profiles, post details, comments and hashtag topic pages across regions. Returns posts, creators, media URLs and engagement counts without login. Output fields: title, authorHandle, region, likeCount, publishTime and more, as JSON rows. Use it for requests like \"Lemon8 category, creator, post scraper\", or a CSV/JSON export of public Lemon8 data."
---

# Lemon8 Category, Creator, Post & Comment Scraper

Scrape Lemon8 category trend feeds, creator profiles, post details, comments and hashtag topic pages across regions. Returns posts, creators, media URLs and engagement counts without login.

- Actor: https://apify.com/crawlyth-forge/lemon8-scraper (ID `crawlyth-forge~lemon8-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/lemon8-category-creator-post-and-comment-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Lemon8 category, creator, post scraper
- a repeatable export of public Lemon8 data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `dataType`: Data Type
- `title`: Title
- `authorHandle`: Author Handle
- `region`: Region
- `likeCount`: Like Count
- `publishTime`: Publish Time

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | category | What to collect. Each mode uses its own source list below. |
| `region` | string | no | us | Lemon8 regional storefront. Feeds, search, topics and post content differ by region. |
| `categories` | array | no | ["beauty"] | Category slugs or feed URLs. Verified values: foryou, food, beauty, fashion, home, travel, health, wellness, fitness, relationship, pet, photography, cars, outdoors, reading… |
| `searchQueries` | array | no | [] | Keywords searched on Lemon8, for example skincare routine or fall outfits. |
| `creators` | array | no | [] | Handles such as @lemon8_us or full profile URLs. Returns the profile plus its post list. |
| `postUrls` | array | no | [] | Full post links, @handle/postId values, or bare numeric post IDs. Bare IDs are resolved through Lemon8's public redirect. |
| `topics` | array | no | [] | Hashtag names such as #beautyfinds, numeric topic IDs, or full topic URLs. |
| `maxItems` | integer | no | 50 | Hard limit for post rows (category, search, creators, posts, topics) or comment rows (comments). Creator and topic profile rows are additional. |
| `maxItemsPerSource` | integer | no | 0 | Limit per category, keyword, creator, post or topic. Use 0 for no separate limit. |
| `minLikes` | integer | no | 0 | Drop posts below this like count. Comments are not filtered. |
| `publishedAfter` | string | no |  | Keep posts published on or after this date (YYYY-MM-DD). Feed, profile and topic cards are opened for their publish date when this filter is set. |
| `publishedBefore` | string | no |  | Keep posts published on or before this date (YYYY-MM-DD). |
| `mediaType` | string | no | all | Keep photo carousels, videos, text articles or all post types. |
| `includeDetails` | boolean | no | true | Fetch each card's post page to add full text, hashtags, publish date, save and comment counts, every image and video links. Slower but complete. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "includeDetails": false,
  "rehostMedia": false,
  "mode": "category"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~lemon8-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~lemon8-scraper/runs" \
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
