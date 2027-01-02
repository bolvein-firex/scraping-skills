---
name: amazon-books-intelligence-authors-series-and-kindle-deals
description: "Compare book data across Amazon, Audible, Barnes & Noble, AbeBooks, ThriftBooks, BookFinder, Bookshop.org, Blackwell's and more. Get prices, formats, ISBNs, conditions, sellers, series order, narrators, ratings and ebook deals from BookBub and Freebooksy. Output fields: source, title, price, rating, reviewCount and more, as JSON rows. Use it for requests like \"Amazon books, audible, AbeBooks\", or a CSV/JSON export of public Amazon data."
---

# Amazon Books, Audible, AbeBooks & More Book Price Data

Compare book data across Amazon, Audible, Barnes & Noble, AbeBooks, ThriftBooks, BookFinder, Bookshop.org, Blackwell's and more. Get prices, formats, ISBNs, conditions, sellers, series order, narrators, ratings and ebook deals from BookBub and Freebooksy.

- Actor: https://apify.com/xyrelith-data/amazon-books-scraper (ID `xyrelith-data~amazon-books-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-books-intelligence-authors-series-and-kindle-deals/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Check competing book prices in one sheet](https://www.youtube.com/shorts/C_0mHUTCklU)

## When to use

Use this skill when the user wants:

- Amazon books, audible, AbeBooks
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `authors`: Authors
- `isbn`: ISBN
- `asin`: ASIN
- `format`: Format
- `condition`: Condition
- `price`: Price
- `currency`: Currency
- `rating`: Rating
- `reviewCount`: Reviews
- `sellerName`: Seller

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Sources support the intent modes relevant to them; legacy source mode names are also accepted in code. |
| `source` | string | no | auto | Which retailer, catalog or deals source to use. `auto` detects the source from pasted URLs and otherwise uses Amazon. |
| `searchQueries` | array | no | [] | One or more keyword queries. Used by Amazon search and any source in search mode. |
| `searchQuery` | string | no |  | Single keyword query (Audible, Barnes & Noble, AbeBooks, Bookshop, BookWalker, Open Library and others). |
| `query` | string | no |  | Legacy single-query field mapped onto searchQuery/searchQueries. |
| `asins` | array | no | [] | Amazon ASINs (details, series) or Audible ASINs. |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values for ISBN lookups and price comparisons. |
| `isbn` | string | no |  | Single ISBN mapped onto isbns. |
| `bookUrls` | array | no | [] | Full product, listing or series URLs. The source is auto-detected from the host when source=auto. |
| `listingUrls` | array | no | [] | Legacy AbeBooks listing URLs mapped onto bookUrls/startUrls. |
| `startUrls` | array | no | [] | Full source URLs for detail/URL modes. |
| `bookUrl` | string | no |  | Single book URL mapped onto startUrls/bookUrls. |
| `authorIds` | array | no | [] | Amazon author IDs, Audible author IDs or Open Library author IDs/URLs. |
| `authorQuery` | string | no |  | Author name to resolve or search (Audible author mode, Open Library). |

94 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "harry potter"
  ],
  "sinceDate": "2027-02-01",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-books-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-books-scraper/runs" \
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
