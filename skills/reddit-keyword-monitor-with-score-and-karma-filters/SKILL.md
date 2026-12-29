---
name: reddit-keyword-monitor-with-score-and-karma-filters
description: "Monitor Reddit keywords across subreddits, posts and comments. Get matches, scores, authors, live counters, thread expansion and archive fallback with optional discovery. Output fields: search_term, title, author, subreddit_prefixed, score and more, as JSON rows. Use it for requests like \"Reddit keyword monitor\", or a CSV/JSON export of public Reddit data."
---

# Reddit Keyword Monitor with Score & Karma Filters

Monitor Reddit keywords across subreddits, posts and comments. Get matches, scores, authors, live counters, thread expansion and archive fallback with optional discovery.

- Actor: https://apify.com/xyrelith-data/reddit-keyword-monitor-with-score-and-karma (ID `xyrelith-data~reddit-keyword-monitor-with-score-and-karma`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/reddit-keyword-monitor-with-score-and-karma-filters/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Reddit keyword monitor
- a repeatable export of public Reddit data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `dataType`: Data Type
- `search_term`: Search term
- `title`: Title
- `author`: Author
- `subreddit_prefixed`: Subreddit prefixed
- `score`: Score
- `num_comments`: Num comments
- `url`: Url
- `created_at`: Created at

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `keywords` | array | no |  | List of keywords to search for on Reddit. Each keyword is searched separately and every result is tagged with search_term. |
| `postUrls` | array | no |  | Optional list of Reddit post or comment URLs (or bare post IDs). Each post is fetched from the archive, and its full comment thread is included when "Include post comments" is on. |
| `searchPosts` | boolean | no | true | Include posts in the keyword search results. Unscoped searches read Reddit's live search page; scoped searches use the Arctic Shift archive. |
| `searchComments` | boolean | no | false | Include comments in the keyword search results. Unscoped searches read Reddit's live comment search; scoped searches use the Arctic Shift archive. |
| `searchCommunities` | boolean | no | false | Include subreddits in the keyword search results. Unscoped searches read Reddit's live community search and return full community data from the archive. |
| `searchUsers` | boolean | no | false | Include Reddit accounts that match the keyword in the username. Unscoped searches read Reddit's live people search and return karma breakdowns from the archive. |
| `autoDiscoverSubreddits` | boolean | no | true | When no community scope is set, also find the communities most relevant to each keyword and search inside them. |
| `maxSubreddits` | integer | no | 10 | How many related communities to search when auto-discovery is on (1-50). |
| `withinCommunity` | string | no |  | Restrict the keyword search to specific subreddits. Accepts a bare name (developers), r/developers, a full subreddit URL, or a comma-separated list (developers,programming). |
| `sort` | string | no | relevance | How the matched results are ranked. Relevance keeps Reddit's search ranking; New is newest-first; Top, Hot and Comment count rank the retrieved matches. |
| `timeFilter` | string | no | all | Limit results to a recent creation window. Applied to every sort, unlike Reddit's own UI where it only affects Top. |
| `resultLimit` | integer | no | 100 | Maximum number of posts to return for each keyword (1-1000). Reddit's global search exposes roughly 300 matches per sort order; auto-discovered communities fill larger requests. |
| `maxComments` | integer | no | 100 | Maximum number of search-match comments to return per keyword (when 'Search for comments' is enabled). |
| `maxCommunities` | integer | no | 10 | Maximum number of communities (subreddits) to return per keyword (when 'Search for communities' is enabled). |

39 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "keywords": [
    "machine learning"
  ],
  "withinCommunity": "MachineLearning",
  "resultLimit": 3,
  "maxItems": 3,
  "maxComments": 25,
  "maxCommentsPerPost": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxComments` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-keyword-monitor-with-score-and-karma/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-keyword-monitor-with-score-and-karma/runs" \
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
