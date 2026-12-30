---
name: amazon-seller-forums-and-seller-news-monitor
description: "Export public Amazon Seller Forums discussions and official Seller News announcements from 21 marketplaces. Browse boards, search seller pain points, follow tags or exact threads, and capture views, votes, replies, accepted answers and Amazon staff responses without a login. Output fields: title, board, author, authorRole, viewCount and more, as JSON rows. Use it for requests like \"Amazon seller forums\", or a CSV/JSON export of public Amazon data."
---

# Amazon Seller Forums & Seller News Monitor

Export public Amazon Seller Forums discussions and official Seller News announcements from 21 marketplaces. Browse boards, search seller pain points, follow tags or exact threads, and capture views, votes, replies, accepted answers and Amazon staff responses without a login.

- Actor: https://apify.com/crawlyth-forge/amazon-seller-forums-news-scraper (ID `crawlyth-forge~amazon-seller-forums-news-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-seller-forums-and-seller-news-monitor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Amazon seller forums
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `board`: Board
- `author`: Author
- `authorRole`: Author Role
- `createdAt`: Created At
- `replyCount`: Reply Count
- `viewCount`: View Count
- `voteCount`: Vote Count
- `hasAcceptedAnswer`: Has Accepted Answer
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | browse | How to find threads: browse a board or feed, full-text search, follow a tag, read exact thread URLs/IDs, or read the official Seller News board. |
| `region` | string | no | US | Amazon marketplace whose Seller Forums to read. Thread URLs in mode=threadUrls override this per URL. |
| `board` | string | no | all | Forum category to browse or to narrow a search/tag query. Ignored by mode=sellerNews. |
| `searchQuery` | string | no |  | Keywords for mode=search, at least 3 characters (e.g. `suspension appeal`, `FBA inbound`, `referral fee`). |
| `threadUrls` | array | no | [] | Exact threads for mode=threadUrls. Accepts full sellercentral.amazon.* forum URLs or bare thread UUIDs. |
| `tags` | array | no | [] | Tags for mode=tag. Accepts localized tag names (e.g. `FBA`, `Fees`, `Suspension`) or amzn1.spce.tag.* IDs. |
| `sortBy` | string | no | lastActivityTime | Order of the browse/search/tag feed. |
| `dateRange` | string | no | pastMonth | Server-side window on thread activity. Custom createdAfter/createdBefore bounds override it. |
| `createdAfter` | string | no |  | Optional lower bound on thread creation date. ISO format, e.g. `2026-01-01` or `2026-01-01T00:00:00Z`. |
| `createdBefore` | string | no |  | Optional upper bound on thread creation date. ISO format, e.g. `2026-06-30`. |
| `minReplies` | integer | no |  | Drop threads with fewer replies than this. |
| `minVotes` | integer | no |  | Drop threads with a lower vote count than this. |
| `pinnedOnly` | boolean | no | false | Return only threads pinned by Amazon or the community team. |
| `answeredOnly` | boolean | no | false | Return only threads with an accepted solution. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "browse",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-seller-forums-news-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-seller-forums-news-scraper/runs" \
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
