---
name: any-news-site-article-extractor
description: "Pull full articles from any news website by URL, homepage or RSS/Atom feed, or use ready presets for Dezeen design news, Slashdot tech stories, spaceflight coverage and Dev.to. Get headlines, authors, dates, body text, images, tags, comment counts and summaries. Output fields: source, articleUrl, articleTitle, articleAuthors, articlePublishDate and more, as JSON rows. Use it for requests like \"Any news site article scraper\", or a CSV/JSON export of public Any data."
---

# Any News Site Article Extractor: Slashdot, Dezeen & More

Pull full articles from any news website by URL, homepage or RSS/Atom feed, or use ready presets for Dezeen design news, Slashdot tech stories, spaceflight coverage and Dev.to. Get headlines, authors, dates, body text, images, tags, comment counts and summaries.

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

- `source`: Source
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
- `sourceDomain`: Domain
- `articleCanonicalUrl`: Canonical URL
- `articleDescription`: Description
- `articleImages`: Images
- `articleSiteName`: Site name

All 20 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `articleUrls` | array | no |  | Paste one or more article URLs to extract directly. Any news site works, and no discovery is needed. When both this and News website URL are set, these URLs are processed first. |
| `websiteUrl` | string | no |  | Homepage, section page, newsroom URL, or feed URL to discover articles from. Known preset hosts (dezeen.com, slashdot.org, dev.to) and RSS/Atom feed URLs are auto-detected when… |
| `feedUrls` | array | no |  | One or more public RSS 2.0 or Atom feed URLs. Each feed entry is resolved to its article page and extracted with the full-article cascade. |
| `source` | string | no | auto | Which source to use. Auto detects known preset website hosts/feeds and otherwise runs generic any-site extraction; articleUrls use the generic extractor. |
| `mode` | string | no | auto | What to fetch. Auto infers from the source and provided URLs. Discover and Direct are the two generic any-site paths. |
| `searchQuery` | string | no |  | Keyword or phrase for Search mode: Dezeen search, Spaceflight News full-text search, Dev.to search, Slashdot list search, or RSS entry search. |
| `category` | string | no |  | Filter Dezeen posts to a category. Required for mode=byCategory; narrows latest and search too. |
| `tag` | string | no |  | Tag filter. On Dezeen this is a tag slug such as sustainability, housing, or concrete (resolved to a WordPress tag). On Dev.to it is a single tag such as javascript or webdev. |
| `sections` | array | no | [] | Filter Slashdot stories to one or more live section subdomains. Leave empty for the main firehose (all sections). Use only lowercase section names from the dropdown. |
| `newsSite` | string | no |  | Filter Spaceflight News results to a publication name such as NASA, SpaceNews, or NASASpaceFlight. Leave blank for all publications. |
| `featuredOnly` | boolean | no | false | Return only editor-featured Spaceflight News items. |
| `dateFrom` | string | no |  | Only include articles published on or after this date. Works across all sources; an inverted range (dateFrom after dateTo) returns a clear diagnostic instead of data. |
| `dateTo` | string | no |  | Only include articles published on or before this date. Works across all sources. |
| `maxArticles` | integer | no | 20 | Hard cap on the number of articles returned across all sources. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "websiteUrl": "https://techcrunch.com",
  "maxArticles": 1,
  "searchQuery": "head of growth"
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
