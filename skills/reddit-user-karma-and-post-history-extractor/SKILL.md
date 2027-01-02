---
name: reddit-user-karma-and-post-history-extractor
description: "Scrape Reddit user profiles and post history: karma, account age, bio, avatar, banner, active communities, posts and comments with scores, flair, awards, media and filtering. Output fields: username, title, body, subreddit_prefixed, score and more, as JSON rows. Use it for requests like \"Reddit user karma scraper\", or a CSV/JSON export of public Reddit data."
---

# Reddit User Karma & Post History Extractor

Scrape Reddit user profiles and post history: karma, account age, bio, avatar, banner, active communities, posts and comments with scores, flair, awards, media and filtering.

- Actor: https://apify.com/xyrelith-data/reddit-user-karma-and-post-history-extractor (ID `xyrelith-data~reddit-user-karma-and-post-history-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/reddit-user-karma-and-post-history-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Reddit user karma scraper
- a repeatable export of public Reddit data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `dataType`: Data Type
- `username`: Username
- `title`: Title
- `body`: Body
- `subreddit_prefixed`: Subreddit prefixed
- `score`: Score
- `num_comments`: Num comments
- `url`: Url
- `created_at`: Created at

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `usernames` | array | no |  | List of Reddit usernames to scrape. Accepts bare names (spez), u/ prefixed (u/spez) or profile URLs. |
| `includeProfileInfo` | boolean | no | true | Emit a user_profile record with archive-wide post/comment/total karma, archived post/comment counts, first/last activity dates, profile bio/avatar/banner where the archive or… |
| `sections` | array | no | ["posts"] | Which parts of the user's history to scrape. Overview returns posts and comments merged newest-first (or by the selected sort). |
| `maxPosts` | integer | no | 100 | Maximum number of matching posts to emit per user. |
| `maxComments` | integer | no | 100 | Maximum number of matching comments to emit per user. |
| `sort` | string | no | newest | Newest or oldest first by creation time. Top ranks the fetched items by score (the archive itself only sorts by date, so this is a ranking within the most recent items up to the… |
| `timeFilter` | string | no | all | Only keep posts/comments created within this rolling window (UTC). Applied as a date window for every sort; an explicit 'postedAfter' later than the window wins. |
| `includeNSFW` | boolean | no | false | Include NSFW posts in the user's history. |
| `onlyWithFlair` | boolean | no | false | Keep only posts that have a link flair set. Has no effect on comments (comments don't carry link flair). |
| `subreddits` | array | no |  | Only keep posts/comments made in these subreddits (case-insensitive). Accepts bare names (python), r/ prefixed (r/python), or subreddit URLs. |
| `keyword` | string | no |  | Only keep posts/comments whose title, self-text or comment body contains this text (case-insensitive substring match). Leave empty to disable. |
| `titleContains` | string | no |  | Only keep posts whose title contains this text (case-insensitive substring match). Has no effect on comments. Leave empty to keep all titles. |
| `contentContains` | string | no |  | Only keep self (text) posts whose body contains this text (case-insensitive substring match). Link/image/video posts have no body text and are excluded when this is set. |
| `flairContains` | string | no |  | Only keep posts whose link flair text contains this text (case-insensitive substring match). Has no effect on comments. Leave empty to keep all flairs. |

23 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "usernames": [
    "spez"
  ],
  "maxPosts": 25,
  "maxComments": 3,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-user-karma-and-post-history-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~reddit-user-karma-and-post-history-extractor/runs" \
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
