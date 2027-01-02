---
name: reddit-activity-stats-and-posting-trends
description: "Track Reddit community activity: posts, comments, scores, growth, weekday/hour heatmaps, subscriber changes and optional wiki pages. Supports subreddit and user scopes with historical backfill. Output fields: entity, metric, periodStart, periodEnd, count and more, as JSON rows. Use it for requests like \"Reddit activity stats\", or a CSV/JSON export of public Reddit data."
---

# Reddit Activity Stats & Posting Trends

Track Reddit community activity: posts, comments, scores, growth, weekday/hour heatmaps, subscriber changes and optional wiki pages. Supports subreddit and user scopes with historical backfill.

- Actor: https://apify.com/xyrelith-data/reddit-activity-stats (ID `xyrelith-data~reddit-activity-stats`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/reddit-activity-stats-and-posting-trends/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Reddit activity stats
- a repeatable export of public Reddit data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `entity`: Entity
- `metric`: Metric
- `periodStart`: Period Start
- `periodEnd`: Period End
- `count`: Count

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | activityTimeline | Choose a statistics mode: an activity timeline, a posting-times heatmap, a contributor leaderboard, an author footprint, or community profiles. |
| `subreddits` | array | no |  | Communities to analyse. Accepts bare names (python), r/ names (r/python) or full Reddit URLs. Used by timeline, posting-times heatmap, top contributors and community profile modes. |
| `usernames` | array | no |  | Reddit authors to analyse. Accepts bare names (spez), u/ names (u/spez) or profile URLs. Used by timeline, posting-times heatmap and author footprint modes. |
| `granularity` | string | no | month | Size of each timeline point. Weekly points start on Monday (UTC); monthly and yearly points start at the first day of the period. |
| `contentType` | string | no | both | Count posts, comments or both. In the posting-times heatmap it chooses which cells to build; in top contributors and author footprint this is also the ranking metric. |
| `keyword` | string | no |  | Only count posts whose title/body matches the keyword, or comments whose body matches it. Works in timeline, heatmap, top contributors and author footprint. |
| `dateFrom` | string | no |  | Start of the range in YYYY-MM-DD. Empty means 12 months ago for timelines and leaderboards, 90 days ago for posting-times heatmaps, or 2005-01-01 for author footprints. |
| `dateTo` | string | no |  | End of the range in YYYY-MM-DD (inclusive). Empty means today. |
| `includeScores` | boolean | no | false | Add one row per period with the sum of archived post scores (postScore) and comment scores (commentScore). Counting rows separately keeps every row chart-ready. |
| `includeSubscriberTrend` | boolean | no | false | Add a subscribers metric per period for each subreddit. Values are the archive's average subscriber count for the bucket. |
| `includeSubscriberGrowth` | boolean | no | false | Add a subscriberChange metric per period for each subreddit: the net subscriber change from the previous period. Negative values mean the community lost subscribers. |
| `includeRules` | boolean | no | true | Attach every archived moderator rule (name, description, kind, priority and violation reason) to each community profile. |
| `includeWikiPages` | boolean | no | false | Attach up to 25 public wiki pages (path, Markdown content and revision date) to each community profile. Off by default because wiki content makes rows much larger. |
| `includeLiveMetadata` | boolean | no | true | Read the public Reddit Atom feed to add the newest visible post date and to fill a profile when the archive has not indexed the community yet. It never supplies a count. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "subreddits": [
    "python"
  ],
  "contentType": "posts",
  "maxItems": 25,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-activity-stats/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-activity-stats/runs" \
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
