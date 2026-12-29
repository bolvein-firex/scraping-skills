---
name: tiktok-creator-finder-keyword-search-and-follower-filters
description: "Find TikTok creators for a keyword, niche or brand. Collects account cards, video authors and expanded searches, enriches public profiles, and returns follower, engagement, bio and matching-video evidence with filters. Output fields: rank, username, displayName, verified, followerCount and more, as JSON rows. Use it for requests like \"TikTok creator — keyword search\", or a CSV/JSON export of public TikTok data."
---

# TikTok Creator Finder — Keyword Search & Follower Filters

Find TikTok creators for a keyword, niche or brand. Collects account cards, video authors and expanded searches, enriches public profiles, and returns follower, engagement, bio and matching-video evidence with filters.

- Actor: https://apify.com/xyrelith-data/tiktok-creator-search-scraper (ID `xyrelith-data~tiktok-creator-search-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/tiktok-creator-finder-keyword-search-and-follower-filters/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- TikTok creator — keyword search
- a repeatable export of public TikTok data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `rank`: Rank
- `username`: Username
- `displayName`: Display Name
- `verified`: Verified
- `followerCount`: Followers
- `heartCount`: Total Likes
- `videoCount`: Videos
- `matchingVideoCount`: Matching Videos
- `profileUrl`: Profile URL

All 17 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `queries` | array | yes |  | Keywords, niches or brands to find creators for. A TikTok search URL with a q parameter is also accepted. Each query is searched independently. |
| `maxCreatorsPerQuery` | integer | no | 20 | Maximum creators to return for each query after filters. TikTok's search pool and the profile lookups limit how many can be collected from one keyword. |
| `maxSearchVideosPerQuery` | integer | no | 100 | How many TikTok search videos to scan per query while collecting their authors. Account cards are always read from the first page. |
| `includeAccountCards` | boolean | no | true | Collect the account cards TikTok shows at the top of general search results. These are usually the strongest keyword matches. |
| `includeVideoAuthors` | boolean | no | true | Collect the creators behind every matching search video, ranked by where their best video appeared. |
| `includeProfileDetails` | boolean | no | true | Open each creator's public profile to fill exact follower, following, likes and video counts, bio link, language, join date and account flags. |
| `enableExpansion` | boolean | no | true | Run extra searches built from the keyword's own results: TikTok's related searches and the most-used hashtags. Widens the creator pool but takes longer. |
| `expandWithRelatedSearches` | boolean | no | true | Expand with TikTok's suggestions for the keyword, such as longer or adjacent phrases. |
| `expandWithHashtags` | boolean | no | true | Expand with the hashtags most reused across the keyword's matching videos. |
| `maxExpansionQueriesPerQuery` | integer | no | 3 | Total extra searches per keyword, shared between related searches and hashtags. Set 0 to disable expansion. |
| `minFollowers` | integer | no |  | Keep creators with at least this many followers. Creators whose follower count cannot be read are dropped when this is set. |
| `maxFollowers` | integer | no |  | Keep creators with at most this many followers. Leave blank for no upper limit. |
| `minHeartCount` | integer | no |  | Keep creators whose videos have at least this many total likes. Requires exact profile details for creators whose search data has no like count. |
| `minVideoCount` | integer | no |  | Keep creators who have published at least this many videos. Requires public profile details. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "queries": [
    "fitness coach"
  ],
  "maxCreatorsPerQuery": 25,
  "maxSearchVideosPerQuery": 15,
  "enableExpansion": false,
  "expandWithRelatedSearches": false,
  "expandWithHashtags": false,
  "maxExpansionQueriesPerQuery": 0
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxCreatorsPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tiktok-creator-search-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tiktok-creator-search-scraper/runs" \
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
