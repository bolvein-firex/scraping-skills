---
name: facebook-public-group-directory-and-discovery
description: "Find public Facebook groups by keyword or location and enrich each one from its public About page: exact member count, posts today and last month, creation date, privacy, rules, description, location tags and contact links. Cookieless, no login, automatic proxy. Output fields: groupName, memberCount, postsLastMonth, groupUrl, searchKeyword and more, as JSON rows. Use it for requests like \"Facebook public group directory\", or a CSV/JSON export of public Facebook data."
---

# Facebook Public Group Directory & Discovery

Find public Facebook groups by keyword or location and enrich each one from its public About page: exact member count, posts today and last month, creation date, privacy, rules, description, location tags and contact links. Cookieless, no login, automatic proxy.

- Actor: https://apify.com/xyrelith-data/fb-group-directory-scraper (ID `xyrelith-data~fb-group-directory-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/facebook-public-group-directory-and-discovery/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Facebook public group directory
- a repeatable export of public Facebook data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `groupName`: Group
- `memberCount`: Members
- `postsLastMonth`: Posts / month
- `privacyType`: Privacy
- `visibilityType`: Visibility
- `groupUrl`: URL
- `searchKeyword`: Keyword
- `discoverySource`: Source

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchQueries` | array | no | [] | One keyword or topic per line. Each query is searched with public web indexes restricted to Facebook group URLs, then every candidate is checked against its public About page. |
| `groupUrls` | array | no | [] | Direct group URLs, vanity URLs, numeric group IDs, share links or Facebook group-search URLs. These are enriched even when no keyword is given. |
| `location` | string | no |  | Optional city, country or region appended to every search keyword. Example: `Miami` or `Kenya`. |
| `maxResults` | integer | no | 100 | Hard cap on the number of enriched group rows returned by the whole run. |
| `maxGroupsPerKeyword` | integer | no | 50 | Stop enriching candidates for a keyword after this many matching groups. |
| `maxSearchPages` | integer | no | 2 | How many public web-index pages to read for each keyword (1-5). One page is usually enough; more pages widen the candidate pool. |
| `discoverySources` | array | no | ["duckduckgo","bing","yahoo","facebook_catalog","slug_guess"] | Which public discovery sources to use: `duckduckgo`, `bing`, `yahoo`, `facebook_catalog` (public Facebook category pages) or `slug_guess` (direct validation of likely group slugs). |
| `privacy` | string | no | any | Keep any group, only public groups, or only private groups. Private groups expose their public About page; only their posts are hidden. |
| `minMemberCount` | integer | no | 0 | Drop groups below this exact member count. Set 0 to keep every group. |
| `minPostsLastMonth` | integer | no | 0 | Drop groups with fewer posts in the last month than this. Set 0 to keep every group. |
| `requireKeywordMatch` | boolean | no | true | Keep only groups whose name, description, rules, tags or locations contain every word of the search keyword. Turn this off for broader discovery. |
| `mustContainKeyword` | string | no |  | Extra phrase that must appear in the group name, description, rules, tags or locations. Leave empty to skip this check. |
| `rehostImages` | boolean | no | true | Copy signed Facebook image URLs into this run's key-value store so the links stay accessible after Facebook's signed URL expires. |

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "python developers"
  ],
  "maxResults": 25,
  "maxGroupsPerKeyword": 1,
  "maxSearchPages": 1,
  "discoverySources": [
    "duckduckgo",
    "bing",
    "slug_guess"
  ],
  "privacy": "public",
  "rehostImages": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-group-directory-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-group-directory-scraper/runs" \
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
