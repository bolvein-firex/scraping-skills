---
name: thumbtack-pro-vetting-and-hire-signal-scraper
description: "Search Thumbtack service pros by category and city, paginate across locations and sort orders, or fetch profile URLs. Returns ratings, hires, response time, Top Pro and background-check status, years in business, services and review excerpts. Output fields: businessName, serviceCategory, rating, reviewCount, hireCount and more, as JSON rows. Use it for requests like \"Thumbtack pro vetting scraper\", or a CSV/JSON export of public Thumbtack data."
---

# Thumbtack Pro Vetting & Hire Signal Scraper

Search Thumbtack service pros by category and city, paginate across locations and sort orders, or fetch profile URLs. Returns ratings, hires, response time, Top Pro and background-check status, years in business, services and review excerpts.

- Actor: https://apify.com/dataspryva/thumbtack-pro-vetting-and-hire-signal-scraper (ID `dataspryva~thumbtack-pro-vetting-and-hire-signal-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/thumbtack-pro-vetting-and-hire-signal-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop copying cleaning pro profiles by hand](https://www.youtube.com/shorts/zVHuEmGEoNE)

## When to use

Use this skill when the user wants:

- Thumbtack pro vetting scraper
- a repeatable export of public Thumbtack data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `businessName`: Business Name
- `serviceCategory`: Service Category
- `rating`: Rating
- `reviewCount`: Review Count
- `hireCount`: Hire Count
- `responseTimeHours`: Response Time Hours
- `topPro`: Top Pro
- `isBackgroundChecked`: Is Background Checked
- `city`: City
- `state`: State
- `profileUrl`: Profile Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose how to find pros: a category + location search, a nationwide category sweep, direct profile URLs, or front-door category URLs. |
| `category` | string | no | house-cleaning | Thumbtack service category used by search and byCategory modes. |
| `state` | string | no | CA | Two-letter state code for the primary search location (mode=search). |
| `city` | string | no | san-francisco | City slug or `City, ST` for the primary search location, e.g. `san-francisco`, `new-york`, or `Austin, TX`. |
| `locations` | array | no | [] | Optional list of extra `City, ST` locations. Each becomes its own search page and results are deduplicated, so this is how you paginate past a single city's preview. |
| `profileUrls` | array | no | [] | Thumbtack pro profile URLs for mode=byProfile, e.g. `https://www.thumbtack.com/ca/san-francisco/house-cleaning/example/service/123456`. |
| `startUrls` | array | no | [] | Thumbtack front-door category URLs for mode=byUrl, e.g. `https://www.thumbtack.com/tx/austin/plumbers`. |
| `sortBy` | string | no | recommended | Server-side order applied to each category page before filters run. |
| `minRating` | number | no |  | Keep only pros rated at or above this value (0-5). |
| `minReviews` | integer | no |  | Keep only pros with at least this many customer reviews. |
| `minHires` | integer | no |  | Keep only pros hired at least this many times through Thumbtack. |
| `topProOnly` | boolean | no | false | Keep only pros carrying the Top Pro badge. |
| `backgroundCheckedOnly` | boolean | no | false | Keep only pros whose public profile shows a passed background check. Profiles are fetched only for candidates that need checking. |
| `instantBookOnly` | boolean | no | false | Keep only pros whose card advertises instant booking. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~thumbtack-pro-vetting-and-hire-signal-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~thumbtack-pro-vetting-and-hire-signal-scraper/runs" \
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
