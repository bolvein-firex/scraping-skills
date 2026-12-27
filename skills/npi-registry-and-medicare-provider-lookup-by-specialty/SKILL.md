---
name: npi-registry-and-medicare-provider-lookup-by-specialty
description: "Search US healthcare providers in the NPI Registry by name, specialty, state, city or ZIP, or batch NPIs, and add Medicare provider data: medical school, graduation year, Medicare assignment and industry payments. Output fields: source, npi, firstName, lastName, practicePhone and more, as JSON rows. Use it for requests like \"NPI registry\", or a CSV/JSON export of public NPI data."
---

# NPI Registry & Medicare Provider Lookup by Specialty

Search US healthcare providers in the NPI Registry by name, specialty, state, city or ZIP, or batch NPIs, and add Medicare provider data: medical school, graduation year, Medicare assignment and industry payments.

- Actor: https://apify.com/dataspryva/national-provider-identifier-lookup-and-search (ID `dataspryva~national-provider-identifier-lookup-and-search`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/npi-registry-and-medicare-provider-lookup-by-specialty/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- NPI registry
- a repeatable export of public NPI data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `npi`: Npi
- `entityType`: Entity Type
- `firstName`: First Name
- `lastName`: Last Name
- `organizationName`: Organization Name
- `primarySpecialty`: Primary Specialty
- `specialty`: Specialty
- `medicalSchool`: Medical School
- `graduationYear`: Graduation Year
- `practiceState`: Practice State
- `practiceCity`: Practice City
- `practicePhone`: Practice Phone
- `acceptsMedicareAssignment`: Accepts Medicare Assignment
- `recipientNpi`: Recipient Npi
- `manufacturerName`: Manufacturer Name
- `totalAmountUsd`: Total Amount Usd
- `url`: Url

All 20 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchProviders | What to search. searchProviders searches by name/place/specialty; lookupByNPI resolves one or more NPIs; searchBySpecialty browses a specialty; searchByOrganization finds… |
| `source` | string | no | auto | Which public CMS dataset to search. Auto-detect uses the NPI Registry unless the input clearly targets CMS provider data or Open Payments. |
| `firstName` | string | no |  | Provider first name. Supports a trailing wildcard, e.g. Rob* (modes: searchProviders, searchBySpecialty). |
| `lastName` | string | no |  | Provider last name. Supports a trailing wildcard, e.g. Smit* (modes: searchProviders, searchBySpecialty). |
| `useFirstNameAlias` | boolean | no | false | When on, a first-name search also matches the provider's registered nickname or former first name (for example Bob for Robert). |
| `organizationName` | string | no |  | Organization or group name (NPI searchByOrganization, CMS provider facility, or Open Payments payment maker). Supports a trailing wildcard for the NPI Registry. |
| `npiNumber` | string | no |  | A 10-digit National Provider Identifier. Comma-separated values are accepted for a small batch. |
| `npiNumbers` | array | no | [] | One or more 10-digit NPIs to resolve in a single run (up to 200). Combined with npiNumber when both are supplied. |
| `specialtyDescription` | string | no |  | Taxonomy or specialty text, e.g. Internal Medicine, Cardiology or Family Practice. Used by the NPI Registry (partial matches and trailing *) and Open Payments (matches the primary… |
| `specialty` | string | no |  | Primary specialty for Medicare Doctors & Clinicians provider data (and a keyword match for Open Payments). Leave blank for any specialty. |
| `state` | string | no |  | US state or territory abbreviation to filter providers. |
| `city` | string | no |  | Filter results to providers in this city (NPI Registry and CMS provider data). |
| `postalCode` | string | no |  | Filter by 5-digit US ZIP code (NPI Registry; prefix match on CMS provider data). |
| `addressPurpose` | string | no |  | Choose whether city/state/ZIP filters apply to the practice (LOCATION) or mailing address. Leave blank to match either. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "state": "CA",
  "mode": "searchProviders"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~national-provider-identifier-lookup-and-search/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~national-provider-identifier-lookup-and-search/runs" \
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
