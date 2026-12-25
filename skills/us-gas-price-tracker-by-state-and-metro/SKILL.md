---
name: us-gas-price-tracker-by-state-and-metro
description: "Daily US fuel prices for regular, mid-grade, premium, diesel, and E85 at the national, state, and metro level, with yesterday/week/month/year-ago history, derived price changes, filters, and pagination. Output fields: scope, state, metro, regular, priceDate and more, as JSON rows. Use it for requests like \"US gas price\", or a CSV/JSON export of public US data."
---

# US Gas Price Tracker by State & Metro

Daily US fuel prices for regular, mid-grade, premium, diesel, and E85 at the national, state, and metro level, with yesterday/week/month/year-ago history, derived price changes, filters, and pagination.

- Actor: https://apify.com/dataspryva/us-gas-price-tracker-by-state-and-metro (ID `dataspryva~us-gas-price-tracker-by-state-and-metro`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/us-gas-price-tracker-by-state-and-metro/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your delivery budget needs current gas prices](https://www.youtube.com/shorts/vk5zArCYqg0)

## When to use

Use this skill when the user wants:

- US gas price
- a repeatable export of public US data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `scope`: Scope
- `state`: State
- `metro`: Metro
- `regular`: Regular
- `midGrade`: Mid Grade
- `premium`: Premium
- `diesel`: Diesel
- `e85`: E85
- `priceDate`: Price Date

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | state | National average = one US record. State averages = 50 states + DC. Metro/county averages = every metro area AAA lists on the pages of the states you choose. |
| `states` | array | no | [] | Two-letter codes (NY, CA, TX) or state names (New York). Leave empty for all 50 states + DC. In metro mode this decides which state pages are read. |
| `fuelTypes` | array | no | ["regular","midGrade","premium","diesel","e85"] | Which grades to keep in each record. E85 is published only for the national average, so a state/metro record has no E85 field. |
| `minPrice` | number | no |  | Drop records whose primary fuel is cheaper than this. Records without that grade are kept, because the source has no price to compare. |
| `maxPrice` | number | no |  | Drop records whose primary fuel is more expensive than this. Records without that grade are kept, because the source has no price to compare. |
| `primaryFuelType` | string | no | regular | The grade that minPrice, maxPrice, sortBy, and the derived change fields use. E85 is available on the national average only. |
| `metroNameFilter` | array | no | [] | Case-insensitive substrings, e.g. New York or Los Angeles. Only used in metro mode; leave empty for every metro. |
| `includeHistory` | boolean | no | true | Add yesterday, week-ago, month-ago, and year-ago averages. In state mode this reads each selected state's page, so it takes one politely spaced request per state; in metro and… |
| `includeChangeMetrics` | boolean | no | true | When history is available, add changeFromYesterday, changeFromWeekAgo, changeFromMonthAgo, and changeFromYearAgo in cents for the primary fuel. |
| `sortBy` | string | no | state_asc | How the matching records are ordered before pagination. Price sorts put records without the primary fuel at the end. |
| `maxItems` | integer | no | 500 | The page size: the maximum number of records this run returns. Use startIndex to read the next page. |
| `startIndex` | integer | no | 0 | How many matching records to skip before this page. 0 starts at the beginning; combine with maxItems to page through a large result set. |

Example (`references/example-input.json`):

```json
{
  "includeHistory": false,
  "mode": "state",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~us-gas-price-tracker-by-state-and-metro/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~us-gas-price-tracker-by-state-and-metro/runs" \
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
