---
name: facebook-keyword-search-for-videos-hashtag-posts-and-places
description: "Search public Facebook videos, hashtag posts and Pages/places by keyword without login. Returns captions, engagement, addresses, phones, ratings, review counts and coordinates. Output fields: name, caption, text, publishDate, viewCount and more, as JSON rows. Use it for requests like \"Facebook keyword search\", or a CSV/JSON export of public Facebook data."
---

# Facebook Keyword Search for Videos, Hashtag Posts & Places

Search public Facebook videos, hashtag posts and Pages/places by keyword without login. Returns captions, engagement, addresses, phones, ratings, review counts and coordinates.

- Actor: https://apify.com/xyrelith-data/fb-keyword-search-scraper (ID `xyrelith-data~fb-keyword-search-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/facebook-keyword-search-for-videos-hashtag-posts-and-places/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Facebook keyword search
- a repeatable export of public Facebook data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Place
- `caption`: Video caption
- `text`: Post text
- `publishDate`: Published
- `viewCount`: Views
- `url`: URL

All 7 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | videos | Which public Facebook surface to search. |
| `searchTerms` | array | no |  | Keywords or hashtags to search. One search per term. (mode=videos, posts, places) |
| `startUrls` | array | no |  | Facebook search, post, video or place URLs to read directly. (mode=urls) |
| `maxItems` | integer | no | 50 | Total result cap across all search terms and URLs. |
| `maxItemsPerTerm` | integer | no | 30 | Per-term result cap across all variants of one search term. |
| `requireSearchTerm` | boolean | no | false | Keep only rows whose text, name, category or hashtag contains every word of the search term. |
| `minViews` | integer | no | 0 | Drop videos below this view count. (mode=videos) |
| `postSourceType` | string | no | any | Keep posts/videos from Pages, profiles or groups when Facebook exposes the author type. (mode=posts, videos) |
| `sortBy` | string | no | relevance | Relevance uses Facebook search order; recent asks Facebook for the newest videos and sorts results by publish date. (mode=videos) |
| `dateFilter` | string | no | any | Keep only videos/posts published within this window when a publish date is exposed. (mode=posts, videos) |
| `location` | string | no |  | City or country added to the search phrase for Places and Videos, e.g. London. |
| `expandHashtags` | boolean | no | false | For posts, also read up to three hashtags found in the first matching post to find more public posts. Adds requests. (mode=posts) |
| `requireLocation` | boolean | no | false | Keep only Pages that publish an address or map coordinates. (mode=places) |
| `rehostMedia` | boolean | no | true | Copy post images and video thumbnails to the run key-value store so the URLs do not expire. Turn off to keep the original Facebook CDN URLs. |

Example (`references/example-input.json`):

```json
{
  "searchTerms": [
    "coffee"
  ],
  "maxItems": 25,
  "maxItemsPerTerm": 3,
  "mode": "videos",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-keyword-search-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-keyword-search-scraper/runs" \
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
