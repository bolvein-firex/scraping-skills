---
name: multi-league-season-results-and-team-lookup
description: "Get season results with bookmaker odds across 30+ leagues on OddsPortal, plus results, rankings and athlete profiles from AFL, biathlon, badminton, cycling, skiing, athletics, horse racing, climbing, judo, aquatics, surfing, snooker, Formula 1 and ESPN leagues. Output fields: source, homeTeam, awayTeam, homeScore, awayScore and more, as JSON rows. Use it for requests like \"Multi-League sports results, rankings\", or a CSV/JSON export of public Multi-League data."
---

# Multi-League Sports Results, Rankings & Odds Lookup

Get season results with bookmaker odds across 30+ leagues on OddsPortal, plus results, rankings and athlete profiles from AFL, biathlon, badminton, cycling, skiing, athletics, horse racing, climbing, judo, aquatics, surfing, snooker, Formula 1 and ESPN leagues.

- Actor: https://apify.com/dataspryva/multi-league-season-results-and-team-lookup (ID `dataspryva~multi-league-season-results-and-team-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/multi-league-season-results-and-team-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build the season sheet from match scores](https://www.youtube.com/shorts/-_kZpsDWfXw)

## When to use

Use this skill when the user wants:

- Multi-League sports results, rankings
- a repeatable export of public Multi-League data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `homeTeam`: Home Team
- `awayTeam`: Away Team
- `homeScore`: Home Score
- `awayScore`: Away Score
- `matchDate`: Match Date
- `status`: Status
- `oddsHome`: Odds Home
- `oddsDraw`: Odds Draw
- `oddsAway`: Odds Away
- `bookmakerCount`: Bookmaker Count

All 35 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | results | Mode of the selected source. The original OddsPortal modes are results, teams and teamSearch; other modes belong to their source. |
| `source` | string | no | oddsportal | Which site or API to fetch. Keep OddsPortal for the original behaviour, or pick a sport source. auto reads the host from leagueUrls/startUrls. |
| `sport` | string | no | epl | Competition for OddsPortal, Football-Data and ESPN sources. For other sources it is ignored. Ignored when leagueUrls is set. |
| `season` | string | no | 2024-2025 | Season to fetch. Soccer leagues use YYYY-YYYY (a single year like 2024 expands to 2023-2025-style ranges automatically where supported), calendar leagues use YYYY; 'current'… |
| `division` | string | no |  | Football-Data.co.uk CSV division code for source=footballdata. Overrides League if set. |
| `searchQuery` | string | no |  | Name, keyword or place to search for in the selected source. Maps to each source's own search field (BWF searchName, HRN horseName, FIS lastname, OddsPortal teamQuery fallback… |
| `teamQuery` | string | no |  | Team to look up by name in OddsPortal teamSearch mode, e.g. Arsenal or Real Madrid. |
| `leagueUrls` | array | no | [] | Optional: one or more OddsPortal league or season-results URLs. Overrides League and Season for OddsPortal, and can auto-detect the source. |
| `startUrls` | array | no | [] | Optional: one or more source profile or event URLs (e.g. BWF player profile URLs for source=bwf mode=byUrl). Also used by source=auto. |
| `maxItems` | integer | no | 20 | Maximum records to return (1-10000). The run also stops when the source runs out of pages. |
| `includeOdds` | boolean | no | true | Add bookmaker odds to each result (OddsPortal average/max/per-bookmaker prices; Football-Data bookmaker + average/max columns). |
| `includeUpcoming` | boolean | no | true | Keep scheduled and in-progress OddsPortal matches; turn off to get only finished results. |
| `enrichTeams` | boolean | no | true | In OddsPortal teams and teamSearch modes, open each team's page for its full name, venue, city, country and coach. |
| `regionalFallback` | boolean | no | true | When an OddsPortal league-season is empty on the main domain, retry it on the same site's regional edition (only fires on empty results). |

70 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "teamQuery": "Arsenal",
  "enrichTeams": false,
  "mode": "results",
  "keyword": "coffee shop",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~multi-league-season-results-and-team-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~multi-league-season-results-and-team-lookup/runs" \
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
