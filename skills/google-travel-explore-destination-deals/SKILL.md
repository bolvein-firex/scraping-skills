---
name: google-travel-explore-destination-deals
description: "Find the cheapest flight deals to every destination Google Travel Explore suggests from your origin. Get dates, prices, airlines, stops, duration, airports, regions and map-ready coordinates in one row per destination. Output fields: originCode, destinationName, country, region, price and more, as JSON rows. Use it for requests like \"Google travel explore destination deals\", or a CSV/JSON export of public Google data."
---

# Google Travel Explore Destination Deals

Find the cheapest flight deals to every destination Google Travel Explore suggests from your origin. Get dates, prices, airlines, stops, duration, airports, regions and map-ready coordinates in one row per destination.

- Actor: https://apify.com/xyrelith-data/google-travel-explore (ID `xyrelith-data~google-travel-explore`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-travel-explore-destination-deals/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google travel explore destination deals
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `originCode`: Origin Code
- `destinationName`: Destination Name
- `country`: Country
- `region`: Region
- `price`: Price
- `currency`: Currency
- `departureDate`: Departure Date
- `returnDate`: Return Date
- `tripLengthDays`: Trip Length Days
- `airlineName`: Airline Name
- `flightNumber`: Flight Number
- `stops`: Stops
- `durationMinutes`: Duration Minutes
- `destinationAirportCode`: Destination Airport Code
- `flightUrl`: Flight Url

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `origins` | array | yes | ["JFK"] | Airport codes or city names to explore from, e.g. JFK, LHR, New York. One entry per origin; each origin gets its own destination set. |
| `destination` | string | no |  | Optional. Limit Explore to a place, country or region, e.g. Europe, Mexico, Caribbean, London. Leave empty to see everywhere Google suggests. |
| `tripType` | string | no | round_trip | Round trip prices include the return leg; one way prices the outbound only. |
| `dateWindow` | string | no | flexible | Flexible uses Google's cheapest trips over the next six months. Weekend, month and specific dates use your chosen window. |
| `month` | string | no | 1 | Used when the travel window is a chosen month. If the month has passed this year, the next occurrence is used. |
| `departureDate` | string | no |  | Used when the travel window is specific dates. Format YYYY-MM-DD. |
| `returnDate` | string | no |  | Used for round trips on specific dates. Format YYYY-MM-DD. |
| `adults` | integer | no | 1 | Adults aged 12 and over (1-9 total travellers). |
| `children` | integer | no | 0 | Children aged 2-11 (0-8). |
| `infants` | integer | no | 0 | Infants under 2 travelling on an adult lap (0-8, at most one per adult). |
| `infantsInSeat` | integer | no | 0 | Infants under 2 travelling in their own seat (0-8). |
| `cabinClass` | string | no | economy | Cabin to price. |
| `maxStops` | string | no | any | Limit how many stops each itinerary can have. |
| `airlines` | array | no |  | Only these airlines, as IATA codes, e.g. DL, AA, BA. Leave empty for every airline. |

10 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "includeUnpricedDestinations": false,
  "origins": [
    "JFK"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-travel-explore/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-travel-explore/runs" \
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
