---
name: paste-site-keyword-leak-finder-pastebin-gist-and-more
description: "Search public Pastebin archives, GitHub Gists, Ideone, Paste.org and paste.gg for keywords such as leaked credentials, API keys, or company names. Get URLs, authors, dates, syntax, views, raw links, and optional full text or regex matches. Output fields: source, title, author, postedAt, matchedKeyword and more, as JSON rows. Use it for requests like \"Paste site keyword leak\", or a CSV/JSON export of public Paste data."
---

# Paste Site Keyword Leak Finder (Pastebin, Gist & More)

Search public Pastebin archives, GitHub Gists, Ideone, Paste.org and paste.gg for keywords such as leaked credentials, API keys, or company names. Get URLs, authors, dates, syntax, views, raw links, and optional full text or regex matches.

- Actor: https://apify.com/vexaloom-labs/paste-site-keyword-leak-finder-pastebin-gist (ID `vexaloom-labs~paste-site-keyword-leak-finder-pastebin-gist`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/paste-site-keyword-leak-finder-pastebin-gist-and-more/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Paste site keyword leak
- a repeatable export of public Paste data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `author`: Author
- `postedAt`: Posted
- `matchedKeyword`: Keyword
- `url`: URL

All 34 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchKeywords | Choose how to find public pastes. |
| `searchKeywords` | array | no | [] | Words or phrases to look for in public paste content (mode=searchKeywords). Each keyword is searched independently. |
| `startUrls` | array | no | [] | Direct links to public Pastebin, Gist, Ideone, Paste.org, or paste.gg pastes (mode=byUrls). |
| `sources` | array | no | ["pastebin","gist","ideone","paste_org","paste_gg"] | Which public paste sites to include: pastebin, gist, ideone, paste_org, paste_gg. The default is all five. |
| `maxItems` | integer | no | 50 | Hard limit on the total number of paste records returned. |
| `maxItemsPerSource` | integer | no | 10 | Limit on how many matching pastes or recent pastes are returned from each site. |
| `maxPastesToScan` | integer | no | 250 | How many recent public pastes to inspect per site. Pastebin archive scans are capped at 250 keys per run. |
| `syntaxes` | array | no | [] | Optional Pastebin syntax archives to scan in addition to the main archive. Leave empty for the main archive only. |
| `includeContent` | boolean | no | false | Return the paste text (up to the character limit) in addition to the metadata. Leave off for a smaller dataset. |
| `maxContentChars` | integer | no | 5000 | Character limit for the returned paste text when full text is enabled. |
| `extractPatterns` | array | no | [] | Optional regular expressions to run over paste text. Matches are returned in `regexMatches`; this does not filter results. |

Example (`references/example-input.json`):

```json
{
  "searchKeywords": [
    "test"
  ],
  "sources": [
    "gist"
  ],
  "maxItems": 25,
  "maxItemsPerSource": 3,
  "maxPastesToScan": 10,
  "maxContentChars": 1000,
  "mode": "searchKeywords"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~paste-site-keyword-leak-finder-pastebin-gist/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~paste-site-keyword-leak-finder-pastebin-gist/runs" \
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
