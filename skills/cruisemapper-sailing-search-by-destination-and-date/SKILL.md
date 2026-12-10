---
name: cruisemapper-sailing-search-by-destination-and-date
description: "Search CruiseMapper cruise sailings by destination, ship, cruise line, departure port, length, and date, with route, duration, and starting price per sailing. Output fields: departureDate, departureDateText, daysUntilDeparture, shipName, priceFrom and more, as JSON rows. Use it for requests like \"CruiseMapper sailing search\", or a CSV/JSON export of public CruiseMapper data."
---

# CruiseMapper Sailing Search by Destination & Date

Search CruiseMapper cruise sailings by destination, ship, cruise line, departure port, length, and date, with route, duration, and starting price per sailing.

- Actor: https://apify.com/dataspryva/cruisemapper-sailing-search-by-destination (ID `dataspryva~cruisemapper-sailing-search-by-destination`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/cruisemapper-sailing-search-by-destination-and-date/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare cruise prices in one sailing sheet](https://www.youtube.com/shorts/0AYPItXppgI)

## When to use

Use this skill when the user wants:

- CruiseMapper sailing search
- a repeatable export of public CruiseMapper data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `departureDate`: Date
- `departureDateText`: Date (text)
- `daysUntilDeparture`: Days away
- `shipName`: Ship
- `duration`: Nights
- `routeType`: Route
- `title`: Title
- `priceFrom`: Price
- `currency`: Cur
- `shipUrl`: Ship URL

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `departureFrom` | string | no |  | Earliest cruise departure date (`YYYY-MM-DD`). Cruises before this date are dropped. Optional. |
| `endDate` | string | no |  | Latest cruise departure date (`YYYY-MM-DD`). Cruises after this date are dropped (filtered after fetch). Optional. |
| `cruiseLength` | string | no | any | Trip duration in nights. |
| `destination` | string | no | any | Cruise destination region (matches CruiseMapper's port-region taxonomy). |
| `cruiseType` | string | no | any | Cruise theme / category (e.g. transatlantic, christmas, food-wine). |
| `shipName` | string | no |  | Filter by ship name (substring match, e.g. `Symphony of the Seas`). |
| `cruiseLine` | string | no |  | Filter by cruise line (e.g. `Royal Caribbean`, `Carnival`). |
| `departurePort` | string | no |  | Filter by embarkation port (e.g. `Miami`, `Barcelona`). |
| `portOfCall` | string | no |  | Filter by intermediate port-of-call (e.g. `Cozumel`). |
| `maxPrice` | integer | no | 10000 | Drop cruises whose starting price exceeds this amount (USD). Default = 10000. |
| `minPrice` | integer | no | 0 | Drop cruises whose starting price is below this amount (USD). Unpriced sailings are dropped when this is above 0. Default = 0. |
| `maxResults` | integer | no | 50 | Hard cap on cruises emitted across all pages. |
| `enrichWithShipData` | boolean | no | false | When true, fetch the ship-detail page for each unique ship and add a `shipDetails` block (year built, builder, gross tonnage, passenger capacity, length, decks, cabins, etc.). |
| `startUrls` | array | no | [] | Paste full CruiseMapper search URLs (e.g. `https://www.cruisemapper.com/cruise-search?finder=cruise&portRegion=22&duration=3`). |

Example (`references/example-input.json`):

```json
{
  "maxPrice": 100000,
  "maxResults": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~cruisemapper-sailing-search-by-destination/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~cruisemapper-sailing-search-by-destination/runs" \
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
