---
name: google-news-full-coverage-clusters-and-publisher-timeline
description: "Read Google News Full Coverage story clusters with every coverage group, publisher, decoded article URL, exact publish time, thumbnail, source count, top publishers and a monitored timeline of new articles. Output fields: storyHeadline, publisher, publishedAt, coverageSection, sourceCount and more, as JSON rows. Use it for requests like \"Google News full coverage clusters\", or a CSV/JSON export of public Google News data."
---

# Google News Full Coverage Clusters & Publisher Timeline

Read Google News Full Coverage story clusters with every coverage group, publisher, decoded article URL, exact publish time, thumbnail, source count, top publishers and a monitored timeline of new articles.

- Actor: https://apify.com/xyrelith-data/google-news-full-coverage (ID `xyrelith-data~google-news-full-coverage`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-news-full-coverage-clusters-and-publisher-timeline/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google News full coverage clusters
- a repeatable export of public Google News data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `storyHeadline`: Story Headline
- `publisher`: Publisher
- `publishedAt`: Published At
- `coverageSection`: Coverage Section
- `sourceCount`: Source Count
- `storyUrl`: Story Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | sections | What to discover. `sections` reads Google News topic/home pages and expands each story's Full Coverage page. |
| `edition` | string | no | US:en | Google News edition. Country and language travel together. Story IDs are edition-specific. |
| `sections` | array | no | ["topStories"] | Google News sections to read: topStories, us, world, business, technology, entertainment, sports, science, health. `topStories` reads the front page; the rest read topic pages. |
| `keywords` | array | no | [] | Google News RSS search queries. Supports Google News search operators such as quotes, OR, -term, site:, intitle:, when:1d, when:7d, after:, before:. |
| `storyUrls` | array | no | [] | Google News Full Coverage URLs or story tokens, e.g. `https://news.google.com/stories/CAAq...`. Paste one or more. |
| `coverageSections` | array | no | [] | Optional filter for Full Coverage groups: Top news, All coverage, From the region, Opinion, Fact check, FAQ, Timeline, Posts on X, Personal perspective, In-depth, For context… |
| `maxStories` | integer | no | 20 | Maximum story clusters to process across all selected sections, keywords or URLs. |
| `maxArticlesPerStory` | integer | no | 10 | Maximum article rows emitted per cluster. Story statistics still describe the whole cluster Google served. |
| `maxItems` | integer | no | 100 | Hard cap on dataset rows. |
| `trackNewArticles` | boolean | no | false | Compare each cluster with the previous run and add `isNew`, `firstSeenAt` and `storyNewArticleCount`. |
| `resetTracking` | boolean | no | false | Forget previously seen articles for the clusters processed in this run, then treat every article as new. |
| `decodePublisherUrls` | boolean | no | true | Resolve Google News RSS links to the original publisher URL in keyword mode. Full Coverage pages already expose original URLs. |

Example (`references/example-input.json`):

```json
{
  "maxStories": 1,
  "maxArticlesPerStory": 2,
  "maxItems": 25,
  "mode": "sections"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-news-full-coverage/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-news-full-coverage/runs" \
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
