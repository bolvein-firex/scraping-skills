---
name: any-news-site-article-extractor
description: "Point this actor at a news website's homepage and get back structured articles: title, authors, publish date, full body text, top image, keywords and a short summary, with keyword and minimum-length filtering. Output fields: articleUrl, articleTitle, articleAuthors, articlePublishDate, articleModifiedDate and more, as JSON rows. Use it for requests like \"Any news site article scraper\", or a CSV/JSON export of public Any data."
---

# Any News Site Article Extractor

Point this actor at a news website's homepage and get back structured articles: title, authors, publish date, full body text, top image, keywords and a short summary, with keyword and minimum-length filtering.

- Actor: https://apify.com/vexaloom-labs/any-news-site-article-extractor (ID `vexaloom-labs~any-news-site-article-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/any-news-site-article-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Turn security news into a keyword sheet](https://www.youtube.com/shorts/FZq-57jyLMk)

## When to use

Use this skill when the user wants:

- Any news site article scraper
- a repeatable export of public Any data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `articleUrl`: URL
- `articleTitle`: Title
- `articleAuthors`: Authors
- `articlePublishDate`: Published
- `articleModifiedDate`: Modified
- `articleSection`: Section
- `articleWordCount`: Words
- `articleTopImage`: Top image
- `articleLanguage`: Language
- `articleKeywords`: Keywords
- `articleSummary`: Summary
- `sourceDomain`: Source
- `articleCanonicalUrl`: Canonical URL
- `articleDescription`: Description
- `articleImages`: Images
- `articleSiteName`: Site name

All 17 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `articleUrls` | array | no |  | Paste one or more article URLs to extract directly. Any news site works, and no discovery is needed. When both this and News website URL are set, these URLs are processed first. |
| `websiteUrl` | string | no |  | Homepage, section page, or newsroom URL to discover articles from. The actor reads the site's sitemaps first (including robots.txt entries and gzipped sitemaps) and falls back to… |
| `maxArticles` | integer | no | 20 | Hard cap on the number of articles returned across all input URLs. |
| `keywordFilter` | string | no |  | Boolean expression applied to each article's title and body. Supports AND, OR, NOT and parentheses, case-insensitive. |
| `minWordCount` | integer | no | 100 | Drop articles whose extracted body text is shorter than this. |
| `concurrency` | integer | no | 5 | Number of articles fetched in parallel. Higher is faster but more likely to trigger rate limits on small sites. |
| `extractKeywords` | boolean | no | true | Compute the top 10 most frequent content words per article (stopwords removed). |
| `extractSummary` | boolean | no | true | Emit the first three sentences of each article as a summary, with a meta-description fallback. |
| `language` | string | no | auto | Language hint for the articles. Use `auto` to detect from site metadata. An explicit language also filters out articles that declare a different one. |
| `autoProxyFallback` | boolean | no | true | When a direct datacenter-IP fetch is blocked (0 candidates or 0 extracted articles), retry the same requests once through Apify residential proxy. |

Example (`references/example-input.json`):

```json
{
  "websiteUrl": "https://techcrunch.com",
  "maxArticles": 1
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~any-news-site-article-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~any-news-site-article-extractor/runs" \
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
