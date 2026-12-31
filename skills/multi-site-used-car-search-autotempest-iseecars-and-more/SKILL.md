---
name: multi-site-used-car-search-autotempest-iseecars-and-more
description: "Search used-car listings from AutoTempest, iSeeCars, CarSensor Japan, ClassicCars.com, Autotrader.ca, AutoScout24 and Bring a Trailer by make, model, year, price and mileage. Get VINs, deal ratings, dealer details, photos and direct listing links. Output fields: source, title, year, price, priceCurrency and more, as JSON rows. Use it for requests like \"Multi-Site used car search\", or a CSV/JSON export of public Multi-Site data."
---

# Multi-Site Used Car Search: AutoTempest, iSeeCars & More

Search used-car listings from AutoTempest, iSeeCars, CarSensor Japan, ClassicCars.com, Autotrader.ca, AutoScout24 and Bring a Trailer by make, model, year, price and mileage. Get VINs, deal ratings, dealer details, photos and direct listing links.

- Actor: https://apify.com/crawlyth-forge/autotempest-multi-site-used-car-search-scraper (ID `crawlyth-forge~autotempest-multi-site-used-car-search-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/multi-site-used-car-search-autotempest-iseecars-and-more/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Multi-Site used car search
- a repeatable export of public Multi-Site data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `year`: Year
- `make`: Make
- `model`: Model
- `price`: Price
- `mileage`: Mileage
- `priceCurrency`: Price Currency
- `sourceSite`: Source Site
- `listingUrl`: Listing Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | autotempest | Which used-car site to query. Every record includes a `source` field with this value. AutoTempest is the default aggregator; the other sources query their own marketplaces… |
| `mode` | string | no | search | `Search by filters` builds a search from the fields below. `Paste URLs` scrapes pasted search/results (or listing) URLs and auto-detects the site from each URL's host. |
| `searchUrls` | array | no | [] | One or more public search, results or listing URLs from any supported site. Each URL keeps its own site filters; the actor detects the site from the host. |
| `listingIds` | array | no | [] | Listing IDs or full listing URLs to fetch directly. Supported: CarSensor IDs (`AU...`), ClassicCars.com numeric IDs, iSeeCars search URLs, Autotrader.ca search URLs, AutoScout24… |
| `dealerUrl` | string | no |  | ClassicCars.com dealer or auction-house page URL or `id/slug` (e.g. `https://classiccars.com/listings/dealer/921168/spud-s-garage`), or an AutoScout24 dealer page URL. |
| `make` | string | no |  | Vehicle manufacturer. Choose a make or leave blank for any make. Each source receives its own native make format. |
| `makeCustom` | string | no |  | Free-text make override for makes not in the dropdown (e.g. a classic coachbuilder or a newly-added brand). Takes precedence over `make` if set. |
| `model` | string | no |  | Free-text model name, e.g. `camry`, `civic`, `f-150`, `911`. Used together with the make where the site supports model search. |
| `keywords` | string | no |  | Free-text keyword search against the listing title/description (e.g. `hybrid`, `one owner`, `low miles`). Leave blank to skip. |
| `zip` | string | no |  | US 5-digit ZIP code (ZIP+4 is truncated to 5 digits). Used by AutoTempest, iSeeCars and ClassicCars.com location searches; other sources ignore it. |
| `radius` | string | no | 50 | Distance from the ZIP code to include listings from (AutoTempest / ClassicCars.com / iSeeCars). `state`, `country` and `any` are AutoTempest-localization options. |
| `country` | string | no |  | Restrict ClassicCars.com listings to a country (or filter other sources by their published country when available). |
| `state` | string | no |  | Restrict ClassicCars.com listings to a US state or Canadian province; also filters Autotrader.ca / Bring a Trailer records when their location is published. |
| `city` | string | no |  | Narrow to listings whose published city matches this text (e.g. `Toronto`, `Calgary`). |

37 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "make": "toyota",
  "zip": "10001",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~autotempest-multi-site-used-car-search-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~autotempest-multi-site-used-car-search-scraper/runs" \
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
