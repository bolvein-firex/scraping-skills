---
name: ncaa-stats-and-scores-leaderboards-polls-and-standings
description: "NCAA stats and scores: team and player leaderboards, polls, standings, school directory, schedules, team seasons, brackets, game details and championship history for 14 sports across Divisions I-III. Output fields: value, title, rank, playerName, hasBoxscore and more, as JSON rows. Use it for requests like \"NCAA stats\", or a CSV/JSON export of public NCAA data."
---

# NCAA Stats & Scores: Leaderboards, Polls & Standings

NCAA stats and scores: team and player leaderboards, polls, standings, school directory, schedules, team seasons, brackets, game details and championship history for 14 sports across Divisions I-III.

- Actor: https://apify.com/nimbryxo-studio/ncaa-team-and-player-leaderboards-polls (ID `nimbryxo-studio~ncaa-team-and-player-leaderboards-polls`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/ncaa-stats-and-scores-leaderboards-polls-and-standings/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your bracket report can skip forty tabs](https://www.youtube.com/shorts/vvaGMFD_zL0)

## When to use

Use this skill when the user wants:

- NCAA stats
- a repeatable export of public NCAA data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `optionType`: Option Type
- `value`: Value
- `title`: Title
- `rank`: Rank
- `team`: Team
- `playerName`: Player Name
- `school`: School
- `conference`: Conference
- `statCategory`: Stat Category
- `statValue`: Stat Value
- `statLabel`: Stat Label
- `season`: Season
- `seasonLabel`: Season Label
- `seasonYear`: Season Year
- `date`: Date
- `homeTeam`: Home Team
- `awayTeam`: Away Team
- `pollSlug`: Poll Slug
- `requestedPoll`: Requested Poll
- `usedPoll`: Used Poll

All 38 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | teamStats | What to scrape from NCAA.com. `listOptions` returns the valid modes, sports, divisions, categories, polls, and conferences from the built-in catalog (optionally scoped with… |
| `sport` | string | no | basketball-men | NCAA sport to scrape. Required for the sport-specific modes; ignored by `mode=teams` and `mode=gameDetail`; optional scope for `mode=listOptions`. |
| `division` | string | no | d1 | NCAA competition division. Football uses FBS/FCS; men's volleyball and women's ice hockey use `nc` (National Collegiate) for polls and history. |
| `statCategory` | string | no | Scoring Offense | (mode=teamStats or individualStats) The statistic to rank by. Every NCAA.com category is listed; the valid set depends on the chosen sport and mode. |
| `season` | string | no | current | (mode=teamStats, individualStats, teamSchedule, or brackets) Season/year. `Current season` follows whichever season NCAA.com is actively showing. |
| `pollSlug` | string | no | di-mens-basketball-associated-press | (mode=rankings) Which NCAA-hosted poll to scrape. The valid set depends on the chosen sport and division. |
| `gameIds` | array | no | [] | (mode=gameDetail) NCAA game IDs or game-page URLs, e.g. `6649632` or `https://www.ncaa.com/game/6649632`. |
| `team` | string | no |  | Optional case-insensitive team/school name or NCAA.com school slug filter. Applies to leaderboards, polls, standings, schedules, teamSchedule, brackets, game detail, and the… |
| `playerName` | string | no |  | (mode=individualStats) Optional case-insensitive player-name filter, e.g. `Dybantsa`. Searches the rows of the selected player leaderboard. |
| `conference` | string | no | all | (mode=standings or schedules) Optional conference filter. Standings are fetched from the chosen conference's own page; schedules keep games involving a team from that conference. |
| `rankFrom` | integer | no |  | Optional lowest rank to keep (inclusive) for leaderboards and polls. Records without a published rank are excluded. |
| `rankTo` | integer | no |  | Optional highest rank to keep (inclusive) for leaderboards and polls. Records without a published rank are excluded. |
| `minGames` | integer | no |  | (mode=teamStats or individualStats) Optional minimum games-played filter. Rows without a games-played column pass through. |
| `scheduleDateFrom` | string | no |  | (mode=schedules) Optional first date in YYYY-MM-DD format. Leave both date fields empty to use NCAA.com's current game date. Date ranges are capped at 31 days. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeBoxscore": false,
  "maxItems": 25,
  "mode": "teamStats"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~ncaa-team-and-player-leaderboards-polls/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~ncaa-team-and-player-leaderboards-polls/runs" \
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
