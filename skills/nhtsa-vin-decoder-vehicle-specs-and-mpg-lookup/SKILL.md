---
name: nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup
description: "Decode VINs and look up NHTSA models, recalls, complaints and crash ratings plus specs, MPG, EV range, pricing, reviews and safety scores from FuelEconomy, AutoWeb, CarBuzz, Bikez, IIHS, Car and Driver, Carwow and VehiclesDB. Output fields: make, model, modelYear, overallRating, rating and more, as JSON rows. Use it for requests like \"NHTSA VIN decoder, vehicle specs\", or a CSV/JSON export of public NHTSA data."
---

# NHTSA VIN Decoder, Vehicle Specs & MPG Lookup

Decode VINs and look up NHTSA models, recalls, complaints and crash ratings plus specs, MPG, EV range, pricing, reviews and safety scores from FuelEconomy, AutoWeb, CarBuzz, Bikez, IIHS, Car and Driver, Carwow and VehiclesDB.

- Actor: https://apify.com/vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup (ID `vexaloom-labs~nhtsa-vin-decoder-and-vehicle-model-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Match car reviews to the right model year](https://www.youtube.com/shorts/ho0CJbNfHIE)

## When to use

Use this skill when the user wants:

- NHTSA VIN decoder, vehicle specs
- a repeatable export of public NHTSA data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `make`: Make
- `model`: Model
- `modelYear`: Model Year
- `vin`: Vin
- `overallRating`: Overall Rating
- `nhtsaId`: Nhtsa Id
- `summary`: Summary
- `vehicleId`: Vehicle Id
- `wmi`: Wmi
- `odiNumber`: Odi Number
- `manufacturerName`: Manufacturer Name
- `bodyClass`: Body Class
- `source`: Source
- `url`: Url
- `trim`: Trim
- `mpgCombined`: Mpg Combined
- `msrp`: Msrp
- `horsepower`: Horsepower
- `rating`: Rating

All 21 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | decodeVIN | Choose the lookup or browse mode. NHTSA modes decode VINs, list models, recalls, complaints and crash ratings; other modes work with the source selected above. |
| `source` | string | no | nhtsa | Which site/register to use. NHTSA is the default so existing saved tasks keep working unchanged; choose All matching sources to combine every source that supports the selected… |
| `vin` | string | no |  | One VIN, or paste several separated by new lines, commas or spaces. Used by decodeVIN. |
| `vins` | array | no | [] | List of VINs for decodeVIN. Takes precedence over the single VIN field; duplicates are removed. Decoded in batches of 50. |
| `includeRecalls` | boolean | no | true | decodeVIN only: attach every NHTSA recall campaign for the decoded make, model and year, with do-not-drive flags. |
| `includeComplaints` | boolean | no | false | decodeVIN only: attach owner complaints. Popular models can have thousands; cap them with Max Complaints per Vehicle. |
| `includeSafetyRatings` | boolean | no | true | decodeVIN only: attach the closest NCAP crash-test variant with stars, rollover result and photos/videos. |
| `maxComplaintsPerVehicle` | integer | no | 50 | decodeVIN only: complaints attached per VIN, newest first. 0 keeps every complaint. The true total is always in complaintCount. |
| `includeComplaintSummaries` | boolean | no | true | decodeVIN only: keep the full complaint narrative. Turn off for much smaller rows with dates and counts only. |
| `make` | string | no |  | Vehicle make or brand, for example Toyota, Ford, Honda or harley-davidson. Used by most modes across sources. |
| `makeId` | integer | no |  | NHTSA make ID. Alternative to Make for getVehicleModels and getVehicleTypes. |
| `model` | string | no |  | Vehicle model, for example Camry, F-150 or civic. Required for recalls/complaints, CarBuzz/Car and Driver/Carwow reviews and model lookups; optional for safety ratings and some… |
| `modelYear` | integer | no |  | Four-digit model year (1950–2030). Used by models, recalls, ratings, complaints, Canadian specs and catalog/review sources; NHTSA modes default to 2022 when omitted, while other… |
| `allModelYears` | boolean | no | false | getVehicleModels only: ignore Model Year and return every model NHTSA lists for the make. |

23 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "getRecalls",
  "vin": "1HGCM82633A004352",
  "make": "Toyota",
  "model": "Camry",
  "modelYear": 2022,
  "manufacturer": "Toyota",
  "wmi": "1HG",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~nhtsa-vin-decoder-and-vehicle-model-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~nhtsa-vin-decoder-and-vehicle-model-lookup/runs" \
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
