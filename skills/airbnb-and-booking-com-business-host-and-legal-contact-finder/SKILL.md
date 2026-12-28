---
name: airbnb-and-booking-com-business-host-and-legal-contact-finder
description: "EU vacation-rental business hosts on Airbnb and Booking.com, with the legal company name, trade register, registration number, address, email and phone the platform discloses. Search a city or load listing URLs, then group the listings per host. Output fields: platform, businessName, hostName, city, businessPhone and more, as JSON rows. Use it for requests like \"Airbnb & Booking.com business host and legal contact\", or a CSV/JSON export of public Airbnb data."
---

# Airbnb & Booking.com Business Host and Legal Contact Finder

EU vacation-rental business hosts on Airbnb and Booking.com, with the legal company name, trade register, registration number, address, email and phone the platform discloses. Search a city or load listing URLs, then group the listings per host.

- Actor: https://apify.com/crawlyth-forge/airbnb-business-host-finder (ID `crawlyth-forge~airbnb-business-host-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/airbnb-and-booking-com-business-host-and-legal-contact-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Airbnb & Booking.com business host and legal contact
- a repeatable export of public Airbnb data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `platform`: Platform
- `businessName`: Business Name
- `hostName`: Host Name
- `city`: City
- `businessRegistrationNumber`: Business Registration Number
- `businessEmail`: Business Email
- `businessPhone`: Business Phone
- `listingCount`: Listing Count

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search a city, load specific listing URLs, or return one row per business host. |
| `location` | string | no | Paris | City, region or country to search, e.g. Paris, Berlin, Barcelona (mode=search). |
| `countryMarket` | string | no | FR | EU country whose Airbnb site and Booking.com locale are used. Business-host disclosures appear on EU country sites (mode=search and listingUrls). |
| `platforms` | array | no | ["airbnb","booking"] | Which platforms to search (mode=search). |
| `listingUrls` | array | no | [] | Airbnb room URLs/IDs or Booking.com property URLs. Mixing platforms is allowed (mode=listingUrls). |
| `listingIds` | array | no |  | Numeric Airbnb listing IDs. Use listing URLs for Booking.com (mode=listingUrls). |
| `checkIn` | string | no |  | Stay start date in YYYY-MM-DD format. Optional; when set, price quotes use the stay. |
| `checkOut` | string | no |  | Stay end date in YYYY-MM-DD format. Must be after check-in. |
| `adults` | integer | no | 2 | Number of adult guests (1-16). |
| `businessHostsOnly` | boolean | no | true | Keep only listings whose host is registered as a business. Turn off to include private hosts too. |
| `minListingsPerHost` | integer | no | 1 | Drop hosts with fewer listings than this in the current run. Useful in aggregate mode to find multi-property operators. |
| `maxItems` | integer | no | 20 | Maximum listing records (or business-host rows in aggregate mode) to return. |
| `maxScanListings` | integer | no | 120 | Safety cap on candidate listings inspected while looking for business hosts. Each candidate needs one detail request. |
| `proxyConfiguration` | object | no |  | Optional. The actor works without a proxy and escalates automatically only after a block. |

Example (`references/example-input.json`):

```json
{
  "mode": "listingUrls",
  "platforms": [
    "airbnb"
  ],
  "listingUrls": [
    "https://www.airbnb.fr/rooms/1423687913527325454"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~airbnb-business-host-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~airbnb-business-host-finder/runs" \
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
