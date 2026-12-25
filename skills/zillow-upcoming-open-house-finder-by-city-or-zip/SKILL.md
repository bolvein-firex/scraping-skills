---
name: zillow-upcoming-open-house-finder-by-city-or-zip
description: "Find upcoming Zillow open houses by city, ZIP, or search URL. Returns one row per showing with date, start/end time, type, property price and specs, agent/broker, MLS, photos and a direct listing link. Output fields: startDateTime, endDateTime, address, city, price and more, as JSON rows. Use it for requests like \"Zillow upcoming open house\", or a CSV/JSON export of public Zillow data."
---

# Zillow Upcoming Open House Finder by City or ZIP

Find upcoming Zillow open houses by city, ZIP, or search URL. Returns one row per showing with date, start/end time, type, property price and specs, agent/broker, MLS, photos and a direct listing link.

- Actor: https://apify.com/nimbryxo-studio/zillow-upcoming-open-house-finder-by-city-or-zip (ID `nimbryxo-studio~zillow-upcoming-open-house-finder-by-city-or-zip`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/zillow-upcoming-open-house-finder-by-city-or-zip/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put weekend open houses in one sheet](https://www.youtube.com/shorts/tAyaRqw55ow)

## When to use

Use this skill when the user wants:

- Zillow upcoming open house
- a repeatable export of public Zillow data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `startDateTime`: Start
- `endDateTime`: End
- `address`: Address
- `city`: City
- `state`: State
- `zipCode`: ZIP
- `price`: Price $
- `beds`: Beds
- `baths`: Baths
- `sqft`: Sq Ft
- `homeType`: Type
- `agentName`: Agent
- `openHouseType`: Showing type

All 44 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `locations` | array | no |  | US locations to search, one per line: a city ("Austin, TX"), ZIP code ("78704"), or neighborhood ("Hyde Park, Austin, TX"). |
| `startUrls` | array | no |  | Zillow search or open-house URLs to scrape instead of, or in addition to, locations. Legacy open-house paths are converted to the filtered 1_open path and the open-house filter is… |
| `minPrice` | integer | no |  | Lower bound on the listing price. Leave blank for no minimum. |
| `maxPrice` | integer | no |  | Upper bound on the listing price. Leave blank for no maximum. |
| `bedsMin` | number | no |  | Only include properties with at least this many bedrooms. Leave blank for no minimum. |
| `bedsMax` | number | no |  | Only include properties with at most this many bedrooms. Leave blank for no maximum. |
| `bathsMin` | number | no |  | Only include properties with at least this many bathrooms (decimals allowed, e.g. 1.5). Leave blank for no minimum. |
| `homeTypes` | array | no |  | Limit results to specific property types. Leave empty for all types. |
| `dateFilter` | string | no | any | Show only showings in this window. Choose Custom range to use the date fields below. Zillow has no verified server-side date filter, so this is applied to the exact showing dates… |
| `dateFrom` | string | no |  | Include only showings on or after this date. Used when the date filter is Custom range (or when no preset is selected). |
| `dateTo` | string | no |  | Include only showings on or before this date. Used when the date filter is Custom range (or when no preset is selected). |
| `includeDetails` | boolean | no | true | Open each listing's detail page for agent/broker, photos, description, year built, lot, HOA, and MLS. |
| `includeAgentContact` | boolean | no | false | Include the listing agent and broker phone numbers and any published agent email found on the detail page. Off by default. |
| `maxItems` | integer | no | 100 | Maximum number of open-house showing rows to return across all locations and URLs (1-500). Each row is one showing. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "locations": [
    "Austin, TX"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~zillow-upcoming-open-house-finder-by-city-or-zip/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~zillow-upcoming-open-house-finder-by-city-or-zip/runs" \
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
