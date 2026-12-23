---
name: airline-mileage-chart-redemption-rate-scraper
description: "Read published award-chart rates from 7 loyalty programs' own PDF or HTML charts (Aeroplan, ANA, JAL, Miles & More, Qantas, KrisFlyer, Miles&Smiles), with provenance and explicit per-issuer status. No estimated taxes. Output fields: issuer, issuerName, originRegion, destinationRegion, originZone and more, as JSON rows. Use it for requests like \"Airline mileage chart redemption rate scraper\", or a CSV/JSON export of public Airline data."
---

# Airline Mileage Chart Redemption Rate Scraper

Read published award-chart rates from 7 loyalty programs' own PDF or HTML charts (Aeroplan, ANA, JAL, Miles & More, Qantas, KrisFlyer, Miles&Smiles), with provenance and explicit per-issuer status. No estimated taxes.

- Actor: https://apify.com/nimbryxo-studio/airline-mileage-chart-redemption-rate-scraper (ID `nimbryxo-studio~airline-mileage-chart-redemption-rate-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/airline-mileage-chart-redemption-rate-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare airline award charts in one sheet](https://www.youtube.com/shorts/1cUBzvvUkNk)

## When to use

Use this skill when the user wants:

- Airline mileage chart redemption rate scraper
- a repeatable export of public Airline data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `issuer`: Issuer
- `issuerName`: Issuer Name
- `originRegion`: Origin Region
- `destinationRegion`: Destination Region
- `originZone`: Origin Zone
- `destinationZone`: Destination Zone
- `cabin`: Cabin
- `awardType`: Award Type
- `miles`: Miles
- `milesOneWay`: Miles One Way
- `milesRoundTrip`: Miles Round Trip
- `nativeDirection`: Native Direction
- `isPartner`: Is Partner
- `partnerName`: Partner Name
- `distanceBandMin`: Distance Band Min
- `distanceBandMax`: Distance Band Max
- `season`: Season
- `isPeak`: Is Peak
- `verificationStatus`: Verification Status
- `sourceEffectiveDate`: Source Effective Date

All 29 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `originRegion` | string | yes | north_america | Macro region the trip departs from. Native chart zones are mapped onto these regions and are also returned in originZone/destinationZone. |
| `destinationRegion` | string | yes | europe | Macro region the trip ends in. |
| `cabin` | string | no | business | Cabin to return. Charts that do not publish a cabin are skipped for that request rather than estimated. |
| `issuers` | array | no | ["lufthansa"] | Live chart adapters: aeroplan, anaMileage, jal, lufthansa, qantas, singaporeKrisflyer, turkishMilesAndSmiles. |
| `oneWay` | boolean | no | false | Return one-way rates. Charts published as round-trip are halved and the derived field is named in derivedFields. |
| `partnerOnly` | boolean | no | false | Keep only rows for partner-operated awards. Programs whose chart is entirely partner-based return all their rows. |
| `maxResults` | integer | no | 5 | Cap on pushed mileage_chart rows. Status records do not count toward this cap. |
| `distanceMiles` | integer | no |  | Optional distance filter for distance-priced charts (Aeroplan and Qantas Classic). Zone-priced charts ignore it because their price does not depend on distance. |
| `originZone` | string | no |  | Optional case-insensitive text match on the issuer's own origin zone, e.g. "Atlantic" or "Zone 11". |
| `destinationZone` | string | no |  | Optional case-insensitive text match on the issuer's own destination zone, e.g. "North America" or "Europe". |
| `awardType` | string | no | any | Optional filter on the published award product. Choose "any" to keep every product. |
| `fallbackMode` | string | no | live_only | live_only never reuses old data. snapshot replays the most recent successful parse cached in this actor's key-value store, marked verificationStatus=static_snapshot. |
| `includeStatusRecords` | boolean | no | true | Push one chart_status row per selected issuer to the dataset. The same statuses are always written to the STATUS key-value record. |

Example (`references/example-input.json`):

```json
{
  "originRegion": "north_america",
  "destinationRegion": "europe"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 5, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~airline-mileage-chart-redemption-rate-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~airline-mileage-chart-redemption-rate-scraper/runs" \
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
