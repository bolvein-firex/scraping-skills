---
name: zlate-stranky-slovak-business-and-review-finder
description: "Search Slovakia's Zlaté stránky directory by keyword or trade category, or fetch exact business pages, and get address, contact details, opening hours, rating, and customer reviews for each one. Output fields: name, categories, phone, rating, reviewCount and more, as JSON rows. Use it for requests like \"Zlaté stránky slovak business\", or a CSV/JSON export of public Zlaté data."
---

# Zlaté stránky Slovak Business & Review Finder

Search Slovakia's Zlaté stránky directory by keyword or trade category, or fetch exact business pages, and get address, contact details, opening hours, rating, and customer reviews for each one.

- Actor: https://apify.com/dataspryva/zlat-str-nky-slovak-business-and-review-finder (ID `dataspryva~zlat-str-nky-slovak-business-and-review-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/zlate-stranky-slovak-business-and-review-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find the reviews behind the star ratings](https://www.youtube.com/shorts/o7QvcSSIMWA)

## When to use

Use this skill when the user wants:

- Zlaté stránky slovak business
- a repeatable export of public Zlaté data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `categories`: Categories
- `city`: City
- `fullAddress`: Full Address
- `phone`: Phone
- `rating`: Rating
- `reviewCount`: Review Count

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | reštaurácia | Free-text keyword, e.g. business name, trade, or service ("reštaurácia", "kaderníctvo", "advokáti"). |
| `searchQueries` | array | no | [] | Run several keyword searches in one run (e.g. ["reštaurácia", "kaderníctvo"]). Results are de-duplicated and share the `maxItems` cap. Leave empty to use `searchQuery`. |
| `category` | string | no | reštaurácie | A Zlaté stránky category/trade search term. Type any term you find while browsing the site's category index at zlatestranky.sk/rubriky-az/, or copy one of the 51 curated examples… |
| `city` | string | no |  | Restrict results to a Slovak city or town, matching zlatestranky.sk's own city-scoped URLs. Works with any mode. Leave empty for nationwide results. |
| `cities` | array | no | [] | Restrict results to several Slovak cities/towns in one run (e.g. ["Bratislava", "Košice"]). Leave empty to use `city`. |
| `urls` | array | no | [] | Full zlatestranky.sk detail-page URLs, e.g. `https://www.zlatestranky.sk/firmy/Bratislava/H681768/Luigi+No.+1,+s.r.o./`. |
| `keyword` | string | no |  | Only keep results whose name, description, categories, or services contain this text (case- and diacritics-insensitive). |
| `minRating` | number | no |  | Drop businesses with a review rating below this value. |
| `openNowOnly` | boolean | no | false | Only emit businesses currently marked as open on zlatestranky.sk. |
| `fetchDetails` | boolean | no | false | For search/byCategory modes: visit each business's detail page to also collect review count, full per-day opening hours, services offered, accepted payment methods, related… |
| `maxItems` | integer | no | 30 | Hard cap on emitted records. |
| `proxyConfiguration` | object | no |  | Optional proxy settings. Leave empty to use no proxy — zlatestranky.sk is publicly accessible without one. |

Example (`references/example-input.json`):

```json
{
  "mode": "search",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 30, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~zlat-str-nky-slovak-business-and-review-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~zlat-str-nky-slovak-business-and-review-finder/runs" \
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
