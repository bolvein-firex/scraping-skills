---
name: milanuncios-spain-classifieds-search-ads-and-sellers
description: "Scrape Milanuncios Spain classifieds by category, keyword or URL. Get prices, descriptions, photos, seller details, location, attributes, favorite counts and price history across motors, property and goods. Output fields: title, price, priceLabel, categoryPath, city and more, as JSON rows. Use it for requests like \"Milanuncios spain classifieds search, ads\", or a CSV/JSON export of public Milanuncios data."
---

# Milanuncios Spain Classifieds Search, Ads & Sellers

Scrape Milanuncios Spain classifieds by category, keyword or URL. Get prices, descriptions, photos, seller details, location, attributes, favorite counts and price history across motors, property and goods.

- Actor: https://apify.com/crawlyth-forge/milanuncios-spain-classifieds (ID `crawlyth-forge~milanuncios-spain-classifieds`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/milanuncios-spain-classifieds-search-ads-and-sellers/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Milanuncios spain classifieds search, ads
- a repeatable export of public Milanuncios data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `adId`: Ad Id
- `title`: Title
- `price`: Price
- `priceLabel`: Price Label
- `categoryPath`: Category Path
- `city`: City
- `province`: Province
- `sellerType`: Seller Type
- `publishedAt`: Published At
- `url`: Url

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | What to collect: keyword/category search, full ad details, or seller profiles with their listings. |
| `searchQueries` | array | no | [] | Keywords to search on Milanuncios, one per line (for example bicicleta, piso alquiler, iphone 15). Each query is its own search and the filters below apply to all. |
| `startUrls` | array | no | [] | Paste any Milanuncios search, category, ad, seller or shop URL. Search and category pages keep the filters and sort you set on the site; ad URLs go to detail fetching and… |
| `listingIds` | array | no | [] | Ad numbers (the digits before .htm in an ad URL) or full ad URLs to open in details mode. |
| `sellerIds` | array | no | [] | Seller ids (the number at the end of /anuncios-usuario/... links) or full seller/shop URLs whose listings and profile to collect in sellers mode. |
| `category` | string | no |  | Milanuncios category for search or category mode. Choose any category or leave it on all categories. |
| `categoryOther` | string | no |  | Any category the list does not show: a category id (13), a slug (coches-de-segunda-mano) or a full category URL. Overrides the Category field when filled. |
| `province` | string | no |  | One Spanish province (INE code or name). Leave empty for all of Spain; use Provinces for several. |
| `provinces` | array | no | [] | Additional Spanish provinces, one per line (INE codes 1-52 or names such as Madrid, Barcelona, A Coruña). One search runs per province. The Province field is merged in. |
| `city` | string | no |  | A town name (Vigo, Getafe) or Milanuncios city id. Resolved with Milanuncios' own location dictionary; use together with a province when the name is ambiguous. |
| `priceMin` | integer | no | 0 | Only ads at or above this price. 0 means no minimum. |
| `priceMax` | integer | no | 0 | Only ads at or below this price. 0 means no maximum. |
| `sellerType` | string | no |  | Private sellers, professional sellers and shops, or both. |
| `adType` | string | no |  | Offers (for sale or rent) or wanted ads (demandas). |

38 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "bicicleta"
  ],
  "maxItems": 3
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 30, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~milanuncios-spain-classifieds/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~milanuncios-spain-classifieds/runs" \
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
