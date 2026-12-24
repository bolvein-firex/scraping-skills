---
name: the-conversation-academic-article-finder
description: "Find academic-written The Conversation articles by keyword, topic, edition, URL or date. Full detail returns authors, institutions, excerpt, DOI, topic tags, section, dates, image and optional full text; listing mode returns list-page fields. Output fields: title, authors, publishedAt, section, articleUrl and more, as JSON rows. Use it for requests like \"The conversation academic article\", or a CSV/JSON export of public The data."
---

# The Conversation Academic Article Finder

Find academic-written The Conversation articles by keyword, topic, edition, URL or date. Full detail returns authors, institutions, excerpt, DOI, topic tags, section, dates, image and optional full text; listing mode returns list-page fields.

- Actor: https://apify.com/nimbryxo-studio/the-conversation-academic-article-finder (ID `nimbryxo-studio~the-conversation-academic-article-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/the-conversation-academic-article-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Map AI safety coverage from public articles](https://www.youtube.com/shorts/d_ckrRLxNxQ)

## When to use

Use this skill when the user wants:

- The conversation academic article
- a repeatable export of public The data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `authors`: Authors
- `publishedAt`: Published At
- `section`: Section
- `articleUrl`: Article Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | latest | Latest reads the newest articles in an edition. Search queries the site. Topic browses one topic. Article URLs scrapes exact links. |
| `searchQuery` | string | no |  | Keyword or phrase for Search by keyword mode, for example climate or public health. Required in that mode; also filters the title and excerpt in Topic mode. |
| `topic` | string | no |  | Topic slug or full topic URL, for example climate-change-27, health, or `https://theconversation.com/topics/politics-245.` |
| `urls` | array | no | [] | Exact The Conversation article links to scrape, for example `https://theconversation.com/example-article-296812.` Used by Scrape article URLs mode. |
| `edition` | string | no | global | Regional edition for Latest, Search and Archive. Topic pages are global. |
| `section` | string | no |  | Optional section for Latest mode, for example health, politics, environment or technology. Leave blank for the edition's main feed. |
| `dateFrom` | string | no |  | Earliest publication date (inclusive), YYYY-MM-DD. Archive mode uses it to choose yearly sitemaps; other modes filter returned records. |
| `dateTo` | string | no |  | Latest publication date (inclusive), YYYY-MM-DD. |
| `detailLevel` | string | no | full | Full fetches each article page and adds authors, roles, topics, section, DOI, word count, image caption and credit, update time and disclosure. |
| `includeArticleText` | boolean | no | false | Add the cleaned article body as articleText. Requires full detail and increases dataset size. |
| `maxItems` | integer | no | 10 | Hard cap on emitted articles. Archive and URL modes can return larger sets. |

Example (`references/example-input.json`):

```json
{
  "detailLevel": "listing",
  "maxItems": 25,
  "mode": "latest",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~the-conversation-academic-article-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~the-conversation-academic-article-finder/runs" \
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
