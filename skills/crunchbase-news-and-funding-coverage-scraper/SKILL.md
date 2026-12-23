---
name: crunchbase-news-and-funding-coverage-scraper
description: "Extract Crunchbase News articles on startup funding, M&A, IPOs and tech trends. Search by keyword or filter by category, tag, author or date. Returns full text, authors, taxonomy, media, SEO metadata and funding hints. Output fields: title, publishedDate, authorName, categoryNames, readingTimeMinutes and more, as JSON rows. Use it for requests like \"Crunchbase news scraper\", or a CSV/JSON export of public Crunchbase data."
---

# Crunchbase News & Funding Coverage Scraper

Extract Crunchbase News articles on startup funding, M&A, IPOs and tech trends. Search by keyword or filter by category, tag, author or date. Returns full text, authors, taxonomy, media, SEO metadata and funding hints.

- Actor: https://apify.com/vexaloom-labs/crunchbase-news-and-funding-coverage-scraper (ID `vexaloom-labs~crunchbase-news-and-funding-coverage-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/crunchbase-news-and-funding-coverage-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your startup funding coverage is already dated](https://www.youtube.com/shorts/lNlGkZZO5Rs)

## When to use

Use this skill when the user wants:

- Crunchbase news scraper
- a repeatable export of public Crunchbase data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `publishedDate`: Published
- `authorName`: Author
- `categoryNames`: Categories
- `readingTimeMinutes`: Read (min)
- `url`: URL

All 43 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | latest | Choose what to collect. Latest news, a keyword search, the Funding reports section, or a specific category, tag, author or article list. |
| `search` | string | no |  | Free-text keyword matched against article titles and body text. Required in Keyword search mode; optional as an extra filter in the other list modes. |
| `categories` | array | no |  | Category slugs, names or numeric IDs, combined with OR. Examples: venture, startups, ai, ma, ipo, data (Funding reports). |
| `tags` | array | no |  | Tag slugs, names or numeric IDs, combined with OR. Examples: unicorn, funding, seed-funding, venture-funding. |
| `authors` | array | no |  | Author slugs, names or numeric IDs, combined with OR. Examples: cap-joanna, Joanna Glasner. |
| `urls` | array | no |  | Used by the By article URLs or IDs mode. Paste full news.crunchbase.com article URLs, numeric article IDs (as text) or slugs. |
| `publishedAfter` | string | no |  | Only articles published on or after this date. Use YYYY-MM-DD or a full ISO 8601 timestamp. Leave empty for no lower bound. |
| `publishedBefore` | string | no |  | Only articles published on or before this date. Use YYYY-MM-DD or a full ISO 8601 timestamp. Leave empty for no upper bound. |
| `orderBy` | string | no | date | Order of returned articles. Relevance is only available when a search keyword is set. |
| `order` | string | no | desc | Ascending or descending. |
| `includeContent` | boolean | no | true | Include the full article body in the content field. Turn off for a smaller, faster dataset that still includes title, excerpt, authors, taxonomy, media and funding hints. |
| `maxItems` | integer | no | 50 | Maximum number of articles to return. The Crunchbase News archive currently holds about 8,800 articles. |

Example (`references/example-input.json`):

```json
{
  "includeContent": false,
  "maxItems": 25,
  "search": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~crunchbase-news-and-funding-coverage-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~crunchbase-news-and-funding-coverage-scraper/runs" \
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
