---
name: estatesales-net-estate-and-moving-sale-listings-scraper
description: "Scrape EstateSales.net estate and moving sales across the US. Search by state, city, ZIP, radius or keyword; get dates, descriptions, galleries, company contacts and revealed addresses with monitor alerts. Output fields: title, saleTypeName, startDate, endDate, city and more, as JSON rows. Use it for requests like \"EstateSales.net estate scraper\", or a CSV/JSON export of public EstateSales.net data."
---

# EstateSales.net Estate & Moving Sale Listings Scraper

Scrape EstateSales.net estate and moving sales across the US. Search by state, city, ZIP, radius or keyword; get dates, descriptions, galleries, company contacts and revealed addresses with monitor alerts.

- Actor: https://apify.com/vexaloom-labs/estatesales-net-estate-and-moving-sale-listings (ID `vexaloom-labs~estatesales-net-estate-and-moving-sale-listings`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/estatesales-net-estate-and-moving-sale-listings-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your local estate sale list in one sheet](https://www.youtube.com/shorts/l3UPeKSk00Y)

## When to use

Use this skill when the user wants:

- EstateSales.net estate scraper
- a repeatable export of public EstateSales.net data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `saleTypeName`: Sale Type Name
- `startDate`: Start Date
- `endDate`: End Date
- `city`: City
- `state`: State
- `distanceMiles`: Distance Miles
- `sellerName`: Seller Name
- `photoCount`: Photo Count

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search for sales, fetch nationally featured sales, or look up exact sale links. |
| `searchTerm` | string | no |  | Free-text search over sale titles and descriptions, e.g. 'mid century', 'jewelry', 'tools'. Combine with a location or leave location empty to search nationwide. |
| `state` | string | no | ALL | Two-letter state code, or "All US states" for a nationwide list. City, ZIP, coordinates, and keyword can narrow it further. |
| `states` | array | no | [] | Fetch several states in one run. Add two-letter codes; when set, this list is used instead of the single state above. Useful for a multi-state sweep. |
| `city` | string | no |  | City name within the chosen state, e.g. Dallas or Los Angeles. Leave blank to search the whole state. |
| `zipCode` | string | no |  | 5-digit US ZIP. Works on its own, or with a city to measure distance from that ZIP. |
| `zipCodes` | array | no | [] | Fetch several ZIP codes in one run. Add more 5-digit ZIPs here. |
| `latitude` | number | no |  | Map latitude for a radius search, e.g. 32.7767. Use together with longitude. |
| `longitude` | number | no |  | Map longitude for a radius search, e.g. -96.7970. Use together with latitude. |
| `radiusMiles` | integer | no | 0 | How far around the map point, ZIP, or city to search. 0 means exact location matching (no radius). |
| `featuredScope` | string | no | thisWeek | Only sales featured this week, or every sale that has ever been nationally featured. |
| `saleType` | string | no | all | Filter to one of EstateSales.net's real sale-type categories. |
| `dateFrom` | string | no |  | Only include sales running on or after this date. |
| `dateTo` | string | no |  | Only include sales running on or before this date. |

12 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "state": "CA",
  "city": "Los Angeles",
  "maxItems": 25,
  "fetchDetails": false,
  "includePictures": false,
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~estatesales-net-estate-and-moving-sale-listings/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~estatesales-net-estate-and-moving-sale-listings/runs" \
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
