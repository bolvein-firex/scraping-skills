---
name: tiktok-dsa-ads-transparency-library-scraper
description: "Search the TikTok DSA ad library in 33 European markets and the global Creative Center Top Ads. Get creatives, advertiser identity, dates, reach and targeting. No login, cookies or proxy setup. Output fields: source, advertiserName, adTitle, adImpressions, likeCount and more, as JSON rows. Use it for requests like \"TikTok DSA ads transparency library scraper\", or a CSV/JSON export of public TikTok data."
---

# TikTok DSA Ads Transparency Library Scraper

Search the TikTok DSA ad library in 33 European markets and the global Creative Center Top Ads. Get creatives, advertiser identity, dates, reach and targeting. No login, cookies or proxy setup.

- Actor: https://apify.com/vexaloom-labs/tiktok-dsa-ads-transparency-library-scraper (ID `vexaloom-labs~tiktok-dsa-ads-transparency-library-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/tiktok-dsa-ads-transparency-library-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Scan TikTok ads before the client review](https://www.youtube.com/shorts/1UPfWnMYNCE)

## When to use

Use this skill when the user wants:

- TikTok DSA ads transparency library scraper
- a repeatable export of public TikTok data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `adId`: Ad ID
- `source`: Source
- `advertiserName`: Advertiser
- `adTitle`: Ad caption/title
- `adType`: Ad type
- `adImpressions`: Unique users seen
- `adStartDate`: First shown
- `adEndDate`: Last shown
- `ctr`: CTR
- `likeCount`: Likes
- `adUrl`: Ad URL

All 31 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | library | `library` = TikTok DSA Commercial Content Library (EU/EEA/UK/CH/TR). `creativeCenter` = global Top Ads inspiration feed. `both` = run both and label every row with `source`. |
| `keyword` | string | no |  | Search ads by keyword or advertiser name. Leave empty to browse recent ads in the selected region. (mode=library) |
| `advertiserName` | string | no |  | Exact advertiser name as shown in the library, e.g. `NIKE Retail B.V.`. If the exact search finds nothing, the actor retries it as a keyword. (mode=library) |
| `advertiserId` | string | no |  | Optional TikTok business ID (`adv_biz_ids`) to disambiguate an advertiser search. Use it with the exact advertiser name. (mode=library) |
| `adIds` | array | no | [] | Direct list of TikTok ad IDs. Skips search and opens each ad's detail page. (mode=library) |
| `startUrls` | array | no | [] | Paste TikTok library search or ad-detail URLs. Search URLs carry their own region, keyword/advertiser, dates and filters; detail URLs are read as ad IDs. (mode=library) |
| `region` | string | no | all | TikTok DSA library covers EU/EEA countries plus the UK, Switzerland and Turkey. `all` searches the union (capped by TikTok), so split regions for deeper runs. (mode=library) |
| `startDate` | string | no |  | Earliest last-shown date (`YYYY-MM-DD`). Default: one year ago. (mode=library) |
| `endDate` | string | no |  | Latest last-shown date (`YYYY-MM-DD`). Default: today. (mode=library) |
| `sortBy` | string | no | last_shown_date,desc | Result order. (mode=library) |
| `adType` | string | no | all | Filter by creative type. (mode=library) |
| `adStatus` | string | no | active | Active ads are still being shown; inactive ads have stopped. (mode=library) |
| `age` | array | no | [] | Only ads targeted at any of these age groups: `13-17`, `18-24`, `25-34`, `35-44`, `45-54`, `55+`. Leave empty for all ages. (mode=library) |
| `gender` | string | no | all | Only ads targeted at this gender. (mode=library) |

13 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "keyword": "Nike",
  "region": "DE",
  "includeDetails": false,
  "maxItems": 25,
  "ccSweep": false,
  "ccIncludeDetails": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~tiktok-dsa-ads-transparency-library-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~tiktok-dsa-ads-transparency-library-scraper/runs" \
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
