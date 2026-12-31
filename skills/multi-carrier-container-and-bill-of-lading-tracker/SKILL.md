---
name: multi-carrier-container-and-bill-of-lading-tracker
description: "Track ocean containers and bills of lading across MSC, Maersk, ONE, Evergreen, COSCO and ZIM, look up ships by name, IMO, MMSI or port on VesselFinder and MyShipTracking, and read live Freightos Baltic Index container rates. Output fields: source, carrier, trackingNumber, containerNumber, vesselName and more, as JSON rows. Use it for requests like \"Container, vessel\", or a CSV/JSON export of public Container, data."
---

# Container, Vessel & Freight Tracker: Maersk, MSC & More

Track ocean containers and bills of lading across MSC, Maersk, ONE, Evergreen, COSCO and ZIM, look up ships by name, IMO, MMSI or port on VesselFinder and MyShipTracking, and read live Freightos Baltic Index container rates.

- Actor: https://apify.com/crawlyth-forge/multi-carrier-container-tracking (ID `crawlyth-forge~multi-carrier-container-tracking`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/multi-carrier-container-and-bill-of-lading-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Container, vessel
- a repeatable export of public Container, data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `carrier`: Carrier
- `trackingNumber`: Tracking Number
- `containerNumber`: Container Number
- `vesselName`: Vessel Name
- `indexCode`: Index Code
- `status`: Status
- `portOfLoading`: Port Of Loading
- `portOfDischarge`: Port Of Discharge
- `estimatedArrival`: Estimated Arrival
- `actualArrival`: Actual Arrival
- `delayDays`: Delay Days

All 13 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Where to read from: auto resolves carrier, vessel or freight source from the inputs and pasted URLs; carriers are msc, maersk, one, evergreen, cosco and zim; vessel lookups use… |
| `mode` | string | no | auto | What to fetch: auto detects the mode; track looks up containers, bills of lading or bookings; search finds vessels by name; byIMO, byMmsi and byPort look up AIS vessel records… |
| `trackingNumbers` | array | no | [] | Container numbers (11 characters, e.g. MEDU1234562), master bill-of-lading numbers (e.g. MEDUUG990010, 261048375, 6366885830), booking references or pasted carrier/vessel tracking… |
| `referenceType` | string | no | auto | How to read each tracking number. Auto detects container numbers, carrier prefixes and standard bill-of-lading formats. |
| `includeEvents` | boolean | no | true | Add every movement the carrier (or public ZIM tracking API) reports to each container record. Turn off for a compact status-only dataset. |
| `maxEvents` | integer | no | 0 | Keep only the latest N movements per container. 0 keeps every movement the source reports. |
| `onlyChanged` | boolean | no | false | Scheduling mode: store a snapshot in the actor's named key-value store and emit only records whose status, latest event, event count, arrival, vessel or rate changed since the… |
| `searchQuery` | string | no |  | Vessel name or partial name to search (e.g. MSC, EVER GIVEN, MAERSK), a vessel URL, or a VesselFinder/MyShipTracking ship name. Used by vessel search. |
| `imoNumbers` | array | no | [] | Vessel IMO numbers to look up directly, e.g. 9811000 or 9927263. |
| `mmsiNumbers` | array | no | [] | Vessel MMSI radio identifiers to look up directly, e.g. 636021770. |
| `portName` | string | no |  | Port to list vessels for, e.g. Rotterdam, Singapore or NLRTM. Uses MyShipTracking public port pages. |
| `maxItems` | integer | no | 100 | Hard cap on emitted records (container, vessel or freight index rows). |

Example (`references/example-input.json`):

```json
{
  "trackingNumbers": [
    "MEDU1234562"
  ],
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~multi-carrier-container-tracking/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~multi-carrier-container-tracking/runs" \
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
