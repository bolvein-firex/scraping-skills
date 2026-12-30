---
name: onion-directory-and-contact-metadata-scraper
description: "Collect public onion directory and contact metadata from OnionTree, dark.fail and tor.taxi: names, categories, descriptions, PGP contacts, provenance and optional Tor liveness. No page content, credentials or marketplace listings. Output fields: name, onionUrl, categories, source, status and more, as JSON rows. Use it for requests like \"Onion directory scraper\", or a CSV/JSON export of public Onion data."
---

# Onion Directory & Contact Metadata Scraper

Collect public onion directory and contact metadata from OnionTree, dark.fail and tor.taxi: names, categories, descriptions, PGP contacts, provenance and optional Tor liveness. No page content, credentials or marketplace listings.

- Actor: https://apify.com/xyrelith-data/tor-hidden-service-crawler-and-contact-extractor (ID `xyrelith-data~tor-hidden-service-crawler-and-contact-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/onion-directory-and-contact-metadata-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Onion directory scraper
- a repeatable export of public Onion data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `onionUrl`: Onion URL
- `categories`: Categories
- `source`: Source
- `status`: Measured status
- `description`: Description

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | directories | What to collect. `directories` aggregates public onion directory entries; `search` returns Ahmia index-result metadata; `byUrls` reads directory pages you supply. |
| `source` | string | no | onionTree | Directory aggregation source (mode=directories). `all` merges OnionTree, dark.fail and tor.taxi. |
| `categories` | array | no | [] | Keep OnionTree entries matching any selected category (mode=directories). Allowed values: archive, blockchain, blog, chat, dead, defcon, ebook, etherpad, forum, git, hacking… |
| `searchQueries` | array | no | [] | One or more keywords to query against the Ahmia index (mode=search). Each query is one request; result pages are never opened. |
| `maxResultsPerQuery` | integer | no | 20 | Cap on Ahmia rows per query (mode=search). The global maxItems cap still applies. |
| `startUrls` | array | no | [] | Clearnet or v3 onion directory/index pages to read (mode=byUrls). Only entry links and adjacent structured contact links are parsed; linked onion pages are not opened. |
| `maxItems` | integer | no | 100 | Hard cap on records emitted to the dataset. |
| `maxPages` | integer | no | 5 | Maximum directory pages fetched in mode=byUrls. |
| `verifyLiveness` | boolean | no | true | Fetch each unique onion domain once through Tor and fill measured status, HTTP code, page title and check time. |
| `livenessTimeoutSecs` | integer | no | 12 | Per-domain timeout for the optional Tor liveness check. |
| `includeUnreachable` | boolean | no | true | When liveness is enabled, keep entries measured as timeout or unreachable. Applies only when verifyLiveness is true. |
| `extractEmails` | boolean | no | true | Include structured emails from OnionTree PGP user IDs and explicit mailto: links on directory pages. No free-text email mining. |
| `extractPhones` | boolean | no | true | Include phone numbers from explicit tel: links on directory pages only. No free-text phone mining. |
| `extractSocialHandles` | boolean | no | true | Include handles from explicit X/Twitter, Instagram and Telegram profile links on directory pages only. |

1 more optional field on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxResultsPerQuery": 3,
  "maxItems": 25,
  "maxPages": 1,
  "verifyLiveness": false,
  "livenessTimeoutSecs": 8,
  "extractEmails": false,
  "extractPhones": false,
  "extractSocialHandles": false,
  "extractPgpContacts": false,
  "mode": "directories"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tor-hidden-service-crawler-and-contact-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tor-hidden-service-crawler-and-contact-extractor/runs" \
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
