---
name: google-forums-search-with-discourse-and-biggerpockets-threads
description: "Search Google's Forums tab for community threads, then pull topics, posts, authors, dates and engagement counts from BiggerPockets, any Discourse forum, Hacker News, Stack Exchange, Lobsters and GitHub Discussions in one dataset. Output fields: source, title, platform, community, commentCount and more, as JSON rows. Use it for requests like \"Google forums search\", or a CSV/JSON export of public Google data."
---

# Google Forums Search with Discourse & BiggerPockets Threads

Search Google's Forums tab for community threads, then pull topics, posts, authors, dates and engagement counts from BiggerPockets, any Discourse forum, Hacker News, Stack Exchange, Lobsters and GitHub Discussions in one dataset.

- Actor: https://apify.com/xyrelith-data/google-forums-scraper (ID `xyrelith-data~google-forums-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-forums-search-with-discourse-and-biggerpockets-threads/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google forums search
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Thread
- `platform`: Platform
- `community`: Community
- `commentCount`: Comments
- `answerCount`: Answers
- `dateText`: Date
- `url`: URL
- `forum`: Forum

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Where to scrape. Google Forums searches Google's Forums vertical; BiggerPockets scans real-estate forums and topics; Discourse reads any public Discourse forum; Hacker News, Stack… |
| `mode` | string | no | search | What to fetch for the selected source. Forums modes use their source-specific fields below; Google Forums uses `search` and the Google filters. |
| `searchQueries` | array | no | ["best budget mechanical keyboard"] | Keywords or questions to search in Google's Forums tab. Each query is searched separately and duplicate URLs are removed across queries. |
| `countryCode` | string | no | us | Google market (gl) whose forum discussions should be ranked first. |
| `languageCode` | string | no | en | Interface and result language (hl) sent to Google. Use the language your keywords are written in. |
| `resultLanguage` | string | no | any | Optional language restriction for the thread text itself (Google lr). Use any language to let the query decide. |
| `timeRange` | string | no | any | Only return threads Google marks as published or active inside this window. |
| `platform` | string | no | all | Restrict results to one forum platform. Use the site filters field for any other domain. |
| `siteFilters` | array | no | [] | Optional domains to restrict the search to, for example overclock.net or forums.pcgamer.com. Multiple domains are combined with OR and merged with the platform filter. |
| `exactPhrase` | string | no |  | Optional phrase that must appear verbatim in the thread. |
| `excludeTerms` | array | no | [] | Words or phrases to exclude from every search. |
| `safeSearch` | string | no | off | Ask Google to filter explicit results. |
| `verbatimSearch` | boolean | no | false | Ask Google not to auto-correct the query or substitute similar terms (nfpr=1). |
| `includeRelatedThreads` | boolean | no | true | When Google groups more threads from the same site under a result, include their titles, URLs, reply counts and dates inside relatedThreads. |

30 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "searchQuery": "head of growth",
  "maxCommentsPerTopic": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-forums-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-forums-scraper/runs" \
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
