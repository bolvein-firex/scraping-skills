---
name: eksi-sozluk-gundem-debe-entry-and-author-scraper
description: "Collect Ekşi Sözlük trending and today topics, DEBE picks, topic entries, search results and author profiles without a login. Returns Turkish text, authors, favorite counts, dates, badge and profile data. Output fields: title, topicTitle, authorNick, favoriteCount, createdAt and more, as JSON rows. Use it for requests like \"Ekşi sözlük gündem, DEBE, entry scraper\", or a CSV/JSON export of public Ekşi data."
---

# Ekşi Sözlük Gündem, DEBE, Entry & Author Scraper

Collect Ekşi Sözlük trending and today topics, DEBE picks, topic entries, search results and author profiles without a login. Returns Turkish text, authors, favorite counts, dates, badge and profile data.

- Actor: https://apify.com/crawlyth-forge/eksi-sozluk-scraper (ID `crawlyth-forge~eksi-sozluk-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/eksi-sozluk-gundem-debe-entry-and-author-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Ekşi sözlük gündem, DEBE, entry scraper
- a repeatable export of public Ekşi data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `topicTitle`: Topic Title
- `authorNick`: Author Nick
- `favoriteCount`: Favorite Count
- `createdAt`: Created At

All 6 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | trending | Pick a ready-made collection or paste links in the URL mode. |
| `startUrls` | array | no | [] | Topic, entry, author, gündem, DEBE or search URLs when mode is “Mixed list”. Plain text is looked up as a topic title, #123 as an entry and @nick as an author. |
| `topicInputs` | array | no | [] | Topic links such as eksisozluk.com/python--109286, numeric topic IDs, or exact titles. Used by the topic mode. |
| `entryInputs` | array | no | [] | Entry links such as eksisozluk.com/entry/188186761, or entry numbers. Used by the entry mode. |
| `authorInputs` | array | no | [] | Author nicknames such as ssg, or profile links such as eksisozluk.com/biri/ssg. Used by the author mode. |
| `searchQueries` | array | no | [] | Words to look for in topic titles. A search-result URL is also accepted and keeps its options. Used by the search mode. |
| `searchSort` | string | no | relevance | How matching topics are ordered: best match, A to Z, or most entries first. |
| `searchNiceOnly` | boolean | no | false | Keep matching topics only when they contain highly rated entries (the site's “güzelinden olsun” option). |
| `entrySort` | string | no | newest | Newest first for monitoring, oldest first for history, or most favorited first. “Most favorited” scans up to the page limit below and sorts by favorite count. |
| `sortScanPages` | integer | no | 50 | When sorting by favorite count, how many pages of a topic or author to scan before ranking. Higher values are more accurate but slower. |
| `dateFrom` | string | no |  | Optional start date in YYYY-MM-DD format. Applies to entries, not to topic rows. |
| `dateTo` | string | no |  | Optional end date in YYYY-MM-DD format, inclusive. Applies to entries, not to topic rows. |
| `minFavorites` | integer | no | 0 | Drop entries with fewer favorites than this. |
| `maxEntriesPerTopic` | integer | no | 10 | How many entries to keep from each topic, author or list topic. Set 0 for all entries, still capped by Max items. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "topic",
  "topicInputs": [
    "python--109286"
  ],
  "maxEntriesPerTopic": 2,
  "maxPages": 1,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~eksi-sozluk-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~eksi-sozluk-scraper/runs" \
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
