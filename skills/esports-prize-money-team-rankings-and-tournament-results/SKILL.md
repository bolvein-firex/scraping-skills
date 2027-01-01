---
name: esports-prize-money-team-rankings-and-tournament-results
description: "EsportsEarnings player, team and country prize-money rankings, VLR.gg Valorant rankings/matches/events, OpenDota Dota 2 teams, players, leagues and matches, and Leaguepedia LoL tournament prize pools and placements across four cookieless sources. Output fields: handle, teamName, gameName, tournamentName, playerName and more, as JSON rows. Use it for requests like \"Esports prize money, team rankings\", or a CSV/JSON export of public Esports data."
---

# Esports Prize Money, Team Rankings & Tournament Results

EsportsEarnings player, team and country prize-money rankings, VLR.gg Valorant rankings/matches/events, OpenDota Dota 2 teams, players, leagues and matches, and Leaguepedia LoL tournament prize pools and placements across four cookieless sources.

- Actor: https://apify.com/xyrelith-data/esports-earnings-prize-money-and-tournament (ID `xyrelith-data~esports-earnings-prize-money-and-tournament`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/esports-prize-money-team-rankings-and-tournament-results/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Esports prize money, team rankings
- a repeatable export of public Esports data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `handle`: Handle
- `teamName`: Team Name
- `gameName`: Game Name
- `tournamentName`: Tournament Name
- `country`: Country
- `game`: Game
- `totalEarningsUsd`: Total Earnings Usd
- `totalPrizeMoneyUsd`: Total Prize Money Usd
- `prizePoolUsd`: Prize Pool Usd
- `tournamentCount`: Tournament Count
- `source`: Source
- `league`: League
- `leagueName`: League Name
- `playerName`: Player Name
- `eventName`: Event Name
- `region`: Region
- `prizePool`: Prize Pool
- `totalPrizeUsd`: Total Prize Usd
- `team1`: Team1
- `team2`: Team2

All 25 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topPlayers | What data to fetch. Profile modes need the matching IDs/URLs: playerIds (playerProfile), teamIds (teamProfile), tournamentIds (tournamentProfile or lolTournamentProfile). |
| `source` | string | no | auto | Which esports site/API to read. Leave on auto to pick the source from mode (EsportsEarnings for topPlayers/topTeams/topGames/tournaments/countries and profiles, VLR.gg for… |
| `searchQuery` | string | no |  | Optional case-insensitive substring filter on the record's main names (player, team, game, tournament, league, region, event or match teams). Works across every source and mode. |
| `game` | string | no |  | EsportsEarnings game filter (topPlayers, topTeams, tournaments). Leave blank for overall/cross-game rankings and the overall tournament list. Use gameCustom for a game not listed. |
| `gameCustom` | string | no |  | Any esportsearnings.com game in `{numericId}-{slug}` form (e.g. `654-arena-of-valor`), for games not in the `game` dropdown. Overrides `game` when set. |
| `country` | string | no |  | EsportsEarnings ISO 3166-1 alpha-2 country code for topPlayersByCountry (that country's top 25 earners). Leave blank for other modes. |
| `region` | string | no | world | Region for VLR.gg rankings (source=vlrgg, mode=rankings). Legacy value `latin-america` is accepted and mapped to LA-N in code. |
| `year` | integer | no |  | Calendar year for EsportsEarnings list rankings (topPlayers, topTeams, topGames, topCountries, tournaments) and for Leaguepedia lolTournaments. |
| `month` | integer | no |  | Optional month (1-12) for mode=topPlayers when `year` is set. Returns that month's player earnings ranking. |
| `playerIds` | array | no |  | One or more players. Each entry can be a numeric player ID (e.g. 3304), an id-slug (e.g. 3304-n0tail-johan-sundstein), an esportsearnings.com player path, or a full URL. |
| `teamIds` | array | no |  | One or more teams. Each entry can be a numeric team ID (e.g. 102), an id-slug (e.g. 102-team-liquid), an esportsearnings.com team path, or a full URL. |
| `tournamentIds` | array | no |  | One or more tournaments. For EsportsEarnings tournamentProfile: numeric tournament ID, id-slug, path or full esportsearnings.com URL. |
| `maxItems` | integer | no | 30 | Maximum number of records to return (1-1000). The daily prefill uses 3. |

Example (`references/example-input.json`):

```json
{
  "country": "us",
  "maxItems": 25,
  "mode": "topPlayers",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~esports-earnings-prize-money-and-tournament/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~esports-earnings-prize-money-and-tournament/runs" \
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
