---
name: apartments-com-rental-listing-and-floor-plan-scraper
description: "Search US apartment rentals on Apartments.com, ApartmentFinder, Zumper and RentCafe by city, ZIP or URL. Get rent by bedroom, floor plans, units, fees, rent specials, amenities, pet policies, office contacts and photos. Output fields: source, name, priceMin, priceMax, priceCurrency and more, as JSON rows. Use it for requests like \"Apartments.com, ApartmentFinder, zumper\", or a CSV/JSON export of public Apartments.com data."
---

# Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals

Search US apartment rentals on Apartments.com, ApartmentFinder, Zumper and RentCafe by city, ZIP or URL. Get rent by bedroom, floor plans, units, fees, rent specials, amenities, pet policies, office contacts and photos.

- Actor: https://apify.com/dataspryva/apartments-com-rental-listing-and-floor-plan (ID `dataspryva~apartments-com-rental-listing-and-floor-plan`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/apartments-com-rental-listing-and-floor-plan-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See the rent range before the tour](https://www.youtube.com/shorts/YvLah5jotOg)

## When to use

Use this skill when the user wants:

- Apartments.com, ApartmentFinder, zumper
- a repeatable export of public Apartments.com data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `address`: Address
- `city`: City
- `state`: State
- `zipCode`: Zip Code
- `priceMin`: Price Min
- `priceMax`: Price Max
- `priceCurrency`: Price Currency
- `bedsMin`: Beds Min
- `bedsMax`: Beds Max
- `propertyType`: Property Type
- `rating`: Rating
- `photoCount`: Photo Count
- `propertyManager`: Property Manager
- `phoneNumber`: Phone Number
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | apartments | Where to search: `apartments` (Apartments.com), `apartmentfinder`, `zumper`, `rentcafe`, or `auto` (detect from pasted URLs; defaults to Apartments.com for city searches). |
| `mode` | string | no | search | How to find listings: `search` uses a city, ZIP or location plus filters; `urls` uses pasted listing or search URLs across any supported site; `listingKeys` looks up… |
| `searchLocation` | string | no |  | US city and state (`Austin, TX`), 5-digit ZIP (`78701`), or a site city slug. Used only in search mode. |
| `bedrooms` | string | no | any | Match listings with at least one floor plan of this bedroom count. |
| `minBeds` | integer | no |  | Keep listings whose bedroom range reaches at least this count. Leave unset for no minimum. |
| `maxBeds` | integer | no |  | Keep listings whose smallest floor plan is at most this count. Leave unset for no maximum. |
| `bathrooms` | string | no | any | Match listings with a floor plan at or above this bathroom count. |
| `priceMin` | integer | no |  | Lowest monthly rent to include. Leave unset for no minimum. |
| `priceMax` | integer | no |  | Highest monthly rent to include. Leave unset for no maximum. |
| `sqftMin` | integer | no |  | Smallest floor plan to include. Leave unset for no minimum. |
| `sqftMax` | integer | no |  | Largest floor plan to include. Leave unset for no maximum. |
| `propertyType` | string | no | any | Restrict results to one property type. |
| `petPolicy` | string | no | any | Require listings that allow dogs, cats, or both. Specific pet rules vary by site. |
| `byOwner` | boolean | no | false | Only return owner-listed rentals where the source publishes an owner-listing flag or feed (ApartmentFinder and Apartments.com). |

13 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchLocation": "New York, NY",
  "maxItems": 25,
  "maxPages": 1
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~apartments-com-rental-listing-and-floor-plan/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~apartments-com-rental-listing-and-floor-plan/runs" \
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
