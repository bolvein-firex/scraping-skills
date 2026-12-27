---
name: alibaba-rfq-buyer-request-lead-finder
description: "Collect public Alibaba.com buying requests (RFQs) by keyword, category, buyer country, quantity, freshness and RFQ type, with full detail enrichment and a monitor mode that returns only new leads. Output fields: subject, buyerCountry, buyerCountryCode, quantity, quantityUnit and more, as JSON rows. Use it for requests like \"Alibaba RFQ buyer request lead\", or a CSV/JSON export of public Alibaba data."
---

# Alibaba RFQ Buyer Request Lead Finder

Collect public Alibaba.com buying requests (RFQs) by keyword, category, buyer country, quantity, freshness and RFQ type, with full detail enrichment and a monitor mode that returns only new leads.

- Actor: https://apify.com/xyrelith-data/alibaba-rfq-buyer-lead-finder (ID `xyrelith-data~alibaba-rfq-buyer-lead-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/alibaba-rfq-buyer-request-lead-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Alibaba RFQ buyer request lead
- a repeatable export of public Alibaba data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `rfqId`: Rfq Id
- `subject`: Subject
- `buyerCountry`: Buyer Country
- `buyerCountryCode`: Buyer Country Code
- `quantity`: Quantity
- `quantityUnit`: Quantity Unit
- `quotesLeft`: Quotes Left
- `rfqLevel`: Rfq Level
- `postedText`: Posted Text
- `matchedKeyword`: Matched Keyword

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search Alibaba buying requests, monitor them for new leads, or open specific RFQ URLs and IDs. |
| `searchQueries` | array | no | ["led light"] | One or more product or sourcing keywords, for example "led light" or "solar panel". Each keyword is searched separately and duplicate RFQs are returned once. |
| `searchUrls` | array | no | [] | Alibaba RFQ list URLs whose own filters and page number you want to keep, for example a URL copied from sourcing.alibaba.com/rfq/rfq_search_list.htm. |
| `rfqUrls` | array | no | [] | Used by mode "Open RFQ URLs or IDs". Paste sourcing.alibaba.com/rfq_detail.htm links or numeric RFQ IDs. |
| `maxItems` | integer | no | 100 | Hard cap on the total number of RFQs returned across all keywords, URLs and filters. Alibaba lists up to 5,000 RFQs per search (250 pages of 20). |
| `maxPagesPerSource` | integer | no | 25 | How many 20-RFQ list pages to read for each keyword, URL and filter combination. The site stops at page 250 per search. |
| `sortBy` | string | no | newest | Newest first puts the freshest buying requests at the top. Best match follows Alibaba's relevance order. |
| `postedWithin` | string | no | any | Only return RFQs posted inside this window. "Older than 7 days" returns requests posted before the last seven days. |
| `buyerCountries` | array | no | [] | Keep RFQs from these buyer countries. Use two-letter codes such as US, UK, DE or full names such as Germany. |
| `categoryIds` | array | no | [] | Keep RFQs in these Alibaba category IDs, for example 39 for Lights & Lighting. Category IDs appear in the category filter links on Alibaba's RFQ page. |
| `quantityMin` | integer | no |  | Lowest quantity the buyer asks for. Alibaba applies this to the requested quantity. |
| `quantityMax` | integer | no |  | Highest quantity the buyer asks for. Leave empty for no upper bound. |
| `onlyOpen` | boolean | no | false | Keep requests that still accept quotations. |
| `onlyWithAttachments` | boolean | no | false | Keep requests where the buyer attached a file or picture. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "fetchQuoteActivity": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~alibaba-rfq-buyer-lead-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~alibaba-rfq-buyer-lead-finder/runs" \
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
