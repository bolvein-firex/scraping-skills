---
name: skiplagged-route-fare-and-booking-provider-finder
description: "Search Skiplagged flight fares for one route, a batch of routes, pasted search URLs, or a flexible-date calendar. Returns price, airlines, flight numbers, layovers, hidden-city flags and booking providers for each itinerary. Output fields: originAirport, destinationAirport, departureTime, price, minRoundTripPrice and more, as JSON rows. Use it for requests like \"Skiplagged route fare\", or a CSV/JSON export of public Skiplagged data."
---

# Skiplagged Route Fare & Booking Provider Finder

Search Skiplagged flight fares for one route, a batch of routes, pasted search URLs, or a flexible-date calendar. Returns price, airlines, flight numbers, layovers, hidden-city flags and booking providers for each itinerary.

- Actor: https://apify.com/nimbryxo-studio/skiplagged-route-fare-and-booking-provider-finder (ID `nimbryxo-studio~skiplagged-route-fare-and-booking-provider-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/skiplagged-route-fare-and-booking-provider-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put flight fares in one sheet](https://www.youtube.com/shorts/bDwdFhoy6lQ)

## When to use

Use this skill when the user wants:

- Skiplagged route fare
- a repeatable export of public Skiplagged data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `originAirport`: Origin Airport
- `destinationAirport`: Destination Airport
- `departureTime`: Departure Time
- `arrivalTime`: Arrival Time
- `airlines`: Airlines
- `stops`: Stops
- `hiddenCity`: Hidden City
- `virtualInterline`: Virtual Interline
- `price`: Price
- `minRoundTripPrice`: Min Round Trip Price
- `currency`: Currency

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. `search` uses one origin/destination, `byRoutes` reads the routes array, `byUrls` parses pasted Skiplagged URLs, and `calendar` returns a flexible-date price… |
| `origin` | string | no | NYC | Origin airport/metro code (`JFK`, `NYC`), Skiplagged city slug (`new-york`, `tokyo`, `dubai-emirate`) or city name (`New York`). Mode=search and mode=calendar. |
| `destination` | string | no | LON | Destination airport/metro code (`LHR`, `LON`), Skiplagged city slug (`tokyo`, `dubai-emirate`) or city name (`London`). |
| `departDate` | string | no |  | Departure date as `YYYY-MM-DD`. Leave blank to use six weeks from today. Past dates advance to a future month, and a past round-trip gap is preserved. |
| `returnDate` | string | no |  | Return date as `YYYY-MM-DD` for a round-trip search. Leave blank for one-way. |
| `originAirports` | array | no | [] | Optional exact airports to search instead of `origin`, e.g. `["JFK", "EWR"]`. When set, these override the single origin value (mode=search, byRoutes). |
| `destinationAirports` | array | no | [] | Optional exact airports to search instead of `destination`, e.g. `["LHR", "LGW"]`. When set, these override the single destination value (mode=search, byRoutes). |
| `includeNearbyAirports` | boolean | no | false | Also search airports near the origin and destination (e.g. HPN and ISP around New York). Ignored when an airport list is set (mode=search, byRoutes, byUrls). |
| `expandAirports` | boolean | no | false | Skiplagged returns at most about 300 itineraries per leg. When on, the actor also searches each airport of the smaller side of a metro route (e.g. |
| `routes` | array | no | [] | Batch of routes, one object per route: `{"origin":"NYC","destination":"LON","departDate":"2026-09-01","returnDate":"2026-09-08"}`. |
| `startUrls` | array | no | [] | Skiplagged flight-search URLs, e.g. `https://skiplagged.com/flights/NYC/LON/2026-09-01/2026-09-08`, `https://skiplagged.com/flights/LON/dubai-emirate/2026-09-17` or… |
| `tripType` | string | no | auto | One-way, round-trip, or auto-detect from whether a return date is present. |
| `cabinClass` | string | no | economy | Requested cabin. `premium-economy` is sent as Skiplagged's `premium` fare class. The real fare class returned by Skiplagged is always included on each record as `fareClass`. |
| `adults` | integer | no | 1 | Number of adult passengers (12+). Prices on each record are the total for the requested passenger mix. |

21 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "calendarDays": 7,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~skiplagged-route-fare-and-booking-provider-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~skiplagged-route-fare-and-booking-provider-finder/runs" \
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
