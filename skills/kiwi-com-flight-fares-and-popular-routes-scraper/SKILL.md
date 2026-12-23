---
name: kiwi-com-flight-fares-and-popular-routes-scraper
description: "Scrape Kiwi.com flights: one-way, round-trip and multi-city itineraries with live fares, airlines, segments, layovers, bags, booking links, price calendars, popular routes and airport lookup. No auth, cookies or proxy required. Output fields: originCity, destinationCity, departureDate, returnDate, price and more, as JSON rows. Use it for requests like \"Kiwi.com flight fares scraper\", or a CSV/JSON export of public Kiwi.com data."
---

# Kiwi.com Flight Fares & Popular Routes Scraper

Scrape Kiwi.com flights: one-way, round-trip and multi-city itineraries with live fares, airlines, segments, layovers, bags, booking links, price calendars, popular routes and airport lookup. No auth, cookies or proxy required.

- Actor: https://apify.com/nimbryxo-studio/kiwi-com-flight-fares-and-popular-routes-scraper (ID `nimbryxo-studio~kiwi-com-flight-fares-and-popular-routes-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/kiwi-com-flight-fares-and-popular-routes-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put public flight fares in one sheet](https://www.youtube.com/shorts/cRfYPHknITE)

## When to use

Use this skill when the user wants:

- Kiwi.com flight fares scraper
- a repeatable export of public Kiwi.com data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `tripType`: Trip Type
- `originCity`: Origin City
- `destinationCity`: Destination City
- `departureDate`: Departure Date
- `returnDate`: Return Date
- `price`: Price
- `currency`: Currency
- `airlines`: Airlines
- `stops`: Stops
- `bookingUrl`: Booking Url

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `tripType` | string | no | auto | Auto (default) is one-way unless returnDate is set, then round-trip. Choose oneWay or roundTrip to force it. |
| `origin` | string | no | london | Airport code, city name, or Kiwi place ID. Examples: `LTN`, `london`, `City:london_gb` (search, priceCalendar, popularRoutes, multiCity fallback). |
| `destination` | string | no | paris | Airport code, city name, or Kiwi place ID (search, priceCalendar). Use `anywhere` to search every destination. |
| `legs` | array | no | [] | For mode=multiCity: 2–8 objects like `{"origin":"london","destination":"paris","date":"2026-12-15"}`. Each leg is a separate flight. |
| `stationQuery` | string | no |  | Free-text term to search airports, cities, countries and points of interest (mode=stationLookup). |
| `travelDate` | string | no |  | Outbound departure date (YYYY-MM-DD) for search, priceCalendar and popularRoutes. When omitted, the actor uses today + 30 days. |
| `travelDateEnd` | string | no |  | Optional last date of a departure range (YYYY-MM-DD). Search requests the whole range in one call; priceCalendar returns one row per day. |
| `returnDate` | string | no |  | Return date (YYYY-MM-DD) for round-trip search and priceCalendar. For priceCalendar it sets the trip length. |
| `returnDateEnd` | string | no |  | Optional last date of a return range (YYYY-MM-DD) for round-trip search. |
| `passengers` | integer | no | 1 | Number of adult passengers (1–9). |
| `children` | integer | no | 0 | Number of child passengers (0–8). |
| `infants` | integer | no | 0 | Number of infant passengers (0–8). |
| `cabinClass` | string | no | economy | Cabin class for the search. |

10 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~kiwi-com-flight-fares-and-popular-routes-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~kiwi-com-flight-fares-and-popular-routes-scraper/runs" \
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
