---
name: instagram-profile-scraper-bio-and-posts
description: "Scrape public Instagram profiles from a list of usernames: bio, followers, following, post count, verified badge and bio links. Add recent posts with captions, hashtags, likes and comments. Export to Excel, CSV or JSON. Output fields: username, post_url, like_count, comment_count, author_meta.followers_count and more, as JSON rows. Use it for requests like \"Instagram profile scraper\", or a CSV/JSON export of public Instagram data."
---

# Instagram Profile Scraper - Bio & Posts

Scrape public Instagram profiles from a list of usernames: bio, followers, following, post count, verified badge and bio links. Add recent posts with captions, hashtags, likes and comments. Export to Excel, CSV or JSON.

- Actor: https://apify.com/dataspryva/instagram-profile-scraper-bio-and-posts (ID `dataspryva~instagram-profile-scraper-bio-and-posts`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/instagram-profile-scraper-bio-and-posts/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build your creator shortlist from public profiles](https://www.youtube.com/shorts/nzKBrC6H3rc)

## When to use

Use this skill when the user wants:

- Instagram profile scraper
- a repeatable export of public Instagram data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `username`: Username
- `post_url`: Post URL
- `media_type`: Type
- `caption`: Caption
- `like_count`: Likes
- `comment_count`: Comments
- `pub_date`: Published
- `media_count`: Media Count
- `thumbnail_url`: Thumbnail
- `status`: Status
- `author_meta.full_name`: Name
- `author_meta.followers_count`: Followers
- `author_meta.is_verified`: Verified
- `author_meta.is_business`: Business
- `author_meta.category`: Author meta.category

All 30 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `usernames` | array | yes |  | Instagram profiles to scrape. Each entry can be a username (with or without @) or a profile link such as `https://www.instagram.com/natgeo/.` Each profile is scraped in turn. |
| `maxPosts` | integer | no | 12 | Maximum number of posts to extract per profile (after the date and pinned-post filters below). Set to 0 to only extract profile data without posts. |
| `newerThan` | string | no |  | Skip posts published before this date. Leave empty for no date filter. Must be a date from 2000-01-01 up to the day before the run. |
| `skipPinnedPosts` | boolean | no | false | Leave out the posts a profile has pinned to the top of its grid. A pinned post that is also the newest post cannot be recognised and stays in. |
| `cookies` | string | no |  | Optional. Leave empty to scrape public profiles without signing in. Paste your own Instagram cookies in JSON format to also scrape private profiles your account follows and… |

Example (`references/example-input.json`):

```json
{
  "usernames": [
    "instagram"
  ],
  "maxPosts": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~instagram-profile-scraper-bio-and-posts/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~instagram-profile-scraper-bio-and-posts/runs" \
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
