# krakenbowl

A static GitHub Pages site archiving a fantasy football league, 2015 to the
present. No backend: CSVs and Sleeper API dumps are converted to JSON once by
`build.py`, and the browser does the rest. `README.md` is the full reference -
read it before changing the pipeline.

## Build and check

```bash
python3 build.py raw          # rewrites docs/data/
python3 -m http.server 8000 --directory docs
```

`build.py` prints every data problem it finds before writing anything. Read
that output each time; it is the first place a regression shows up.

After any change to the pipeline, verify against the sources rather than
trusting the build:

- recompute team scores straight from `raw/gameweeks.csv` and the Sleeper
  dumps, and compare to `docs/data/season-*.json`
- check wins equal losses in every season
- check each recorded champion won the game tagged `Championship final`
- check no playoff-week game is left unlabelled, and that championship and
  consolation fields never overlap

These catch real bugs. Several below were found exactly this way.

## League format

Seeding: win ratio, then a tiebreak that depends on the season (`TIEBREAK`
in `build.py`): 2025 onward uses win ratio among the tied teams then points
(the commissioner's script); 2015-2024 use wins among the tied teams, then
fewest losses among them, then points. NFL.com's rules
(`seed_nfl`, unused) do **not** reproduce the 2017, 2021 or 2024 brackets
that were played, so don't apply them to old seasons. From 2023 the sixth place is a wildcard: highest scorer outside the
top five.

| Seasons | Regular | Playoffs | Championship | Trash Bowl |
| --- | --- | --- | --- | --- |
| 2015 | 1-14 | 15-16 | top 4 (all teams) | none |
| 2016 | 1-14 | 15-16 | top 4 | seeds 5-8 |
| 2017-2019 | 1-14 | 15-16 | top 4 | seeds 5-8, bottom two sit out |
| 2020 | 1-13 | 14-16 | top 6, seeds 1-2 bye | seeds 7-10 |
| 2021-2022 | 1-14 | 15-17 | top 6, seeds 1-2 bye | seeds 7-10 |
| 2023-2024 | 1-14 | 15-17 | top 5 + highest scorer of the bottom 5 | the other four |
| 2025- | 1-14 | 15-17 | as 2023, field taken from Sleeper's bracket | from Sleeper's bracket |

Drafts are linear up to 2017 and snake from 2018 (`LINEAR_DRAFTS`).

Power rankings and the weekly score tables are validated against the
commissioner's output for 2025; they match to the cent except where two
values sit exactly on a half cent.

Set in `PLAYOFF_WEEKS`, `CHAMPIONSHIP_FORMAT` and `CHAMPIONS` at the top of
`build.py`. The league tracks seedings by hand and the commissioner sets the
Sleeper brackets manually, so Sleeper seasons use the league's tiebreak, not
Sleeper's own points-only one.

## Gotchas that have already bitten

- **Bench is marked two ways.** 2015-2019 fill a `Bench` column; from 2020 it
  is empty and only the slot name (`BN1`-`BN6`) marks it. Trusting the column
  alone counts bench points as starter points and changes the winner in a
  large share of games.
- **Coach is the identity, not the team name.** Almost everyone renames their
  team every season.
- **Three coaches are spelled differently** in the support files: `David`,
  `Mark` and `dudley` map to Dave, Scan and Dudley (`ALIASES` in `build.py`).
  Sleeper identifies coaches by numeric id, in `raw/sleeper_coaches.csv`.
- **2023 week 15** has two lineups filed under Chris and none for Ciaran. The
  build reassigns the second block by roster overlap and says so. Don't
  "fix" this by dropping rows.
- **A Sleeper season in progress** publishes its whole fixture list up front
  and pre-fills the bracket from current standings. Only weeks with both a
  fixture and a score count. While the league's status is `in_season` the
  pre-filled bracket is ignored entirely, so the regular season contributes no
  playoff appearances or winners. Once Sleeper moves it to `post_season` the
  commissioner has set the bracket, and it is the real field: games are
  filed from it (a playoff-week game not in it is an "exhibition" and counts
  for nothing), each final is its place-1 game, decided only once that game
  is played, and the games still to come are shown from it.
- **From 2025 the higher seed picks its opponent** in every playoff round
  (`PICK_OPPONENT_FROM`), so brackets don't follow a fixed 3v6/4v5 shape and
  the pre-playoff projection shows seeds, not games. 2025's "odd" pairings
  were this rule.
- **Sleeper's player directory has today's NFL team**, not the one a player
  had that week. Box scores take the team from `player_teams` in each season's
  `league.json` (weekly stats, see README); never fall back to
  `players.json`'s team where a weekly one exists. The team is display-only.

## Daily updates

`.github/workflows/update.yml` runs three times a day (06:17, 08:43 and
12:29 UTC, and on demand from the Actions tab): `sleeper_fetch.py latest`,
`build.py raw`, `check.py`, then commits and pushes `raw/sleeper` and
`docs/data` only if they changed. Nobody needs to refresh the season by hand.

- GitHub starts scheduled runs late under load and can drop them; a single
  09:00 run started at 17:30 two days running. Hence several runs, off the
  hour. Don't go back to one run on the hour.

- `check.py` is the CLAUDE.md checks as a script; a failure stops the run
  before anything is committed. Run it after any pipeline change too.
- `latest` starts from the newest season in `raw/sleeper/` and finds next
  season's league itself (the one whose `previous_league_id` is ours).
- Mid-week runs count matchups still being played as results, like the
  "so far" updates did; the commit message says "so far" when Sleeper's
  `last_scored_leg` is behind. Sleeper's own records lag the same way, so
  `check.py` compares records only through `last_scored_leg`.
- Pull before working locally: the bot commits to `main` most mornings.

## Adding a season

```bash
python3 sleeper_fetch.py <league_id>   # must run outside any sandbox
python3 build.py raw
```

The daily workflow does this by itself; this is for doing it by hand.
`api.sleeper.app` is blocked from cloud containers and sandboxed shells, so a
manual fetch has to run on a normal machine (GitHub's runners count).

Give `sleeper_fetch.py` the **most recent** league id (or `latest`); it walks
back through `previous_league_id` and collects every earlier Sleeper season.

## Working here

The site is served from `docs/` on GitHub Pages. Pushing to `main` deploys it.
Browsers cache `app.js`, `styles.css` and the season JSON aggressively, so a
hard refresh is needed after a deploy before changes are visible.

Don't upload files through the GitHub web UI. Doing that alongside local
commits forks the history, which has already happened once and needed a merge
to untangle.

## Odds

`odds.py` plays out every remaining regular season result as a coin flip,
as the commissioner's `permutations.py` does, for the season in progress
only; it matches his 2025 week 14 output exactly. Points for are frozen, so
the wildcard goes to whoever is clear on points so far - say so rather than
"fix" it. With four weeks left (2^20 outcomes) it adds about 20 seconds to the
build; more than 22 games left falls back to a fixed sample.

## Grades

`grading.py` builds lineup efficiency, all-play luck and draft outcome grades
per season, plus percentiles and all-time awards; the design and its 2024
reference numbers are in `GRADING.md`, and the build matches every one. After
touching grading, re-check against that table. ADP (section 4) is not built:
it needs historical ADP from outside the repo.

- The optimal lineup uses each lineup's own starting slots: 2015-2019 had no
  W/T. A fixed ten-slot shape overstated those seasons' optimum.
- Before 2025 the draft board has full names and lineups have initials
  (`J. Taylor`); picks are matched on initial + surname + position, and a
  shared key goes to whoever the drafting coach rostered.

## Open

The Trash Bowl winners for 2016-2024 are derived from the bracket, not
recorded anywhere external, and have never been confirmed against anyone's
memory. The same derivation independently reproduces all ten championship
winners, which is why it is trusted, but it remains unverified.
