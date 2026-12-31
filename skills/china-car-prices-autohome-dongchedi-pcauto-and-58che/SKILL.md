---
name: china-car-prices-autohome-dongchedi-pcauto-and-58che
description: "Search China's new-car market across Autohome, Dongchedi, PCauto and 58che: brand catalogues, series and trims with guidance prices, specs, ratings and images, plus hot lists, new launches, sales rankings and brands. Output fields: source, name, priceMinWan, priceMaxWan, rating and more, as JSON rows. Use it for requests like \"China car prices\", or a CSV/JSON export of public China data."
---

# China Car Prices: Autohome, Dongchedi, PCauto & 58che

Search China's new-car market across Autohome, Dongchedi, PCauto and 58che: brand catalogues, series and trims with guidance prices, specs, ratings and images, plus hot lists, new launches, sales rankings and brands.

- Actor: https://apify.com/crawlyth-forge/autohome-china-car-series-and-trim-price-finder (ID `crawlyth-forge~autohome-china-car-series-and-trim-price-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/china-car-prices-autohome-dongchedi-pcauto-and-58che/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- China car prices
- a repeatable export of public China data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `brandName`: Brand Name
- `priceMinWan`: Price Min Wan
- `priceMaxWan`: Price Max Wan
- `carClass`: Car Class
- `rating`: Rating
- `trimCount`: Trim Count
- `url`: Url

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byBrand | What to fetch. `byBrand` and `bySeriesId` work on every source; `hotCars`/`newCars`/`byCarModel`/`brands`/`rank`/`news`/`videos` are Dongchedi homepage/API modes; `catalog`… |
| `source` | string | no | auto | Which car site to read. `auto` detects Autohome/Dongchedi/PCauto/58che from the mode and any pasted URLs (numeric series IDs default to Autohome unless you pick a source). |
| `brand` | string | no |  | First letter of the Autohome brand index (A-Z), e.g. `A` for Audi or `B` for BMW. Defaults to `A` when omitted. Ignored by the other sources. |
| `seriesIds` | array | no |  | Series IDs or page URLs to detail (mode=bySeriesId): Autohome IDs/URLs, Dongchedi IDs/URLs, PCauto `sg` IDs/URLs or 58che numeric IDs/URLs. Pasted URLs auto-detect the source. |
| `brandFilter` | string | no |  | Brand to browse in catalog mode. Dongchedi: brand ID or name (e.g. `858`, `吉利汽车`). PCauto: page segment or name (e.g. `nb2`, `b128`, `大众`). 58che: brand slug or name (e.g. |
| `carCategory` | string | no | all | Which homepage hot-car list to emit in mode=hotCars. |
| `carModel` | string | no |  | Car name to look up on the Dongchedi homepage lists, e.g. `凯美瑞`, `Model Y`, `奥迪A6L`. |
| `brandId` | string | no |  | Dongchedi hot-brand ID to emit in mode=byBrand. Defaults to `3` (Mercedes-Benz) when omitted. Also accepted as a catalog brand ID if `brandFilter` is empty. |
| `rankType` | string | no | retail | Which Dongchedi sales ranking to fetch: national retail volume, wholesale volume or local city registrations (local needs `cityName`). |
| `cityName` | string | no |  | Chinese city name for local registration rankings, e.g. `杭州`, `北京`, `上海`. Also passed to national ranking queries when set. |
| `fuelType` | string | no | any | Only return Dongchedi catalog series with this energy type. |
| `bodyType` | string | no | any | Only return Dongchedi catalog series in this body/class category. |
| `sortBy` | string | no | popular | Result ordering. Autohome byBrand supports `popular` and `priceAsc`; PCauto catalog supports `popular`, `priceAsc` and `priceDesc`; Dongchedi catalog supports all five; 58che… |
| `minPrice` | number | no |  | Drop records whose starting guidance price (万) is below this. Strict: records without a published price are excluded when set. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "brand": "A",
  "maxItems": 25,
  "mode": "byBrand"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~autohome-china-car-series-and-trim-price-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~autohome-china-car-series-and-trim-price-finder/runs" \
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
