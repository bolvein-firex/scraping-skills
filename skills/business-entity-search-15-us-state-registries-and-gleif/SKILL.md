---
name: business-entity-search-15-us-state-registries-and-gleif
description: "Search business entity registries across 15 US states including New York, Colorado, Massachusetts and Connecticut, plus global GLEIF LEIs. Get status, entity type, formation date, registered agent, officers, addresses and filings. Output fields: source, entityName, businessName, status, formationDate and more, as JSON rows. Use it for requests like \"Business entity search\", or a CSV/JSON export of public Business data."
---

# Business Entity Search: 15 US State Registries & GLEIF

Search business entity registries across 15 US states including New York, Colorado, Massachusetts and Connecticut, plus global GLEIF LEIs. Get status, entity type, formation date, registered agent, officers, addresses and filings.

- Actor: https://apify.com/xyrelith-data/new-york-dos-business-entity-registry-lookup (ID `xyrelith-data~new-york-dos-business-entity-registry-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/business-entity-search-15-us-state-registries-and-gleif/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Business entity search
- a repeatable export of public Business data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `entityName`: Entity Name
- `businessName`: Business Name
- `entityType`: Entity Type
- `status`: Status
- `formationDate`: Formation Date

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byEntityName | What to look up. New York keeps its 12 original modes unchanged; other state sources map their native modes onto these shared intent names (see README per-source mode matrix). |
| `entityName` | string | no |  | Legal business name to search for, e.g. `AMAZON` or `GOOGLE ACCESS`. Shared by every state source's name-search mode (Colorado entity name, Hawaii query, Iowa business name… |
| `entityNameMatchType` | string | no | startsWith | How the entity name is matched. `Exact match` is applied after the search returns. |
| `idNumbers` | array | no |  | Registry ID numbers (DOS ID, entity ID, business number, filing/registry number, state record ID or GLEIF LEI). Pasted record-page URLs are accepted and extracted. |
| `assumedName` | string | no |  | Doing-business-as name to search for, e.g. `AMAZON FRESH`. |
| `assumedNameMatchType` | string | no | contains | How the assumed name is matched. |
| `assumedNameId` | string | no |  | Exact New York assumed-name (DBA) ID, e.g. `6502000`. |
| `agentName` | string | no |  | Registered agent name (New York, Colorado, Kentucky, Missouri, Rhode Island, West Virginia) or Oregon registered agent / authorized representative name. |
| `agentMatchType` | string | no | contains | How the registered agent name is matched. |
| `county` | string | no |  | New York county of the entity's service-of-process address. Active entities only. |
| `entityType` | string | no |  | Exact entity type recorded by NY DOS. Active entities only. For the broader official categories use `entityTypeCategories`. |
| `jurisdiction` | string | no |  | State, territory, province or country where the entity was originally formed. Active entities only. |
| `city` | string | no |  | City filter: New York service-of-process city, Colorado principal city, Connecticut business city, Oregon city, Kentucky city, Arkansas registered-agent city… |
| `cityMatchType` | string | no | startsWith | How the city is matched. |

78 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "entityName": "AMAZON",
  "idNumbers": [
    "4087072"
  ],
  "county": "New York",
  "entityType": "DOMESTIC LIMITED LIABILITY COMPANY",
  "jurisdiction": "Delaware",
  "city": "BROOKLYN",
  "zipCode": "10001",
  "state": "NY",
  "entityStatus": "Active",
  "includeDetails": false,
  "maxItems": 25,
  "includeNameHistory": false,
  "includeAgentHistory": false,
  "includeOfficers": false,
  "includePrincipals": false,
  "includeAgents": false,
  "includeCountyDetails": false,
  "includeNonprofitDetails": false,
  "includeBenefitCompanyDetails": false,
  "mode": "byEntityName",
  "searchTerms": [
    "wireless earbuds"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~new-york-dos-business-entity-registry-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~new-york-dos-business-entity-registry-lookup/runs" \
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
