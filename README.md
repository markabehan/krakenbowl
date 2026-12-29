# League Record Book

A static site for ten seasons of fantasy football history: all-time records,
season standings, playoffs, matches, draft boards, waiver moves, trades and
full box scores. No backend — the CSVs are converted to JSON once and the
browser does the rest.

## Getting it online

1. Create a repository and copy this folder into it.
2. Commit and push.
3. In the repo, go to **Settings → Pages**, set **Source** to "Deploy from a
   branch", pick your branch and the **`/docs`** folder, and save.

The site appears at `https://<you>.github.io/<repo>/` within a minute or so.
Nothing is built on GitHub's side — `docs/` is already the finished site.

## Regenerating the data

Only needed when a CSV changes:

```bash
pip install pandas
python3 build.py raw
```

That rewrites `docs/data/`. Commit the result and push. The script prints any
data problems it finds before it writes anything — worth reading each time.

## Looking at it locally

Browsers block loading JSON from `file://`, so open it through a server:

```bash
python3 -m http.server 8000 --directory docs
```

Then visit `http://localhost:8000`.

## Source files

All live in `raw/`:

| File | What it holds |
| --- | --- |
| `sleeper/` | the Sleeper API dumps, 2025 onwards (see below) |
| `sleeper_coaches.csv` | Sleeper user id -> coach name |
| `gameweeks.csv` | every lineup slot, every week, every season |
| `drafts.csv` | draft boards |
| `adds_drops.csv` | waiver claims and free agent moves |
| `trades.csv` | trades, with teams named rather than coaches |
| `team_names.csv` | every team name a coach has used |
| `team_seasons.csv` | which name each coach used in each season |

`team_seasons.csv` is generated, not hand-kept. `team_names.csv` is a
deduplicated list — some coaches reused a name in different years, so it can't
say which name belongs to which season — and `gameweeks.csv` has no team-name
column at all. `team_seasons.csv` fills that gap; it was derived from the
original lineup export and every name in it cross-checks against
`team_names.csv`. If a coach-season is missing from it, the site falls back to
showing the coach's name and the build says so.

## The Sleeper era, 2025 onwards

The league moved to Sleeper in 2025. Those seasons come from Sleeper's public
API rather than a spreadsheet, but they are converted into the same shape and
built by the same pipeline, so the site treats all twelve seasons alike.

**This happens by itself every day.** A GitHub Action
(`.github/workflows/update.yml`) runs at 06:17, 08:43 and 12:29 UTC: it
fetches the latest data, rebuilds, runs `check.py`, and commits and pushes
only if anything changed, which redeploys the site. GitHub doesn't promise
when a scheduled run starts (one set for 09:00 started at 17:30), so there
are several a day, off the busy top of the hour. It can also be run by hand from the
repository's **Actions** tab, "Update league data", "Run workflow". A run that
fails its checks commits nothing, and GitHub emails the repository owner.
Mid-week, matchups still being played count as they stand, and the commit
says "so far".

To pull a season by hand (or refresh one in progress):

```
python3 sleeper_fetch.py latest      # or a league id
python3 build.py raw
python3 check.py
```

The league id is in the URL on Sleeper's site. Give it the **most recent**
season's id - each league links to the previous one, so the script walks back
and collects every Sleeper season by itself. It writes `raw/sleeper/<season>/`
and trims Sleeper's 10MB player directory down to the few hundred players this
league actually used.

The directory only knows each player's team *today*, so it is not where box
scores get their NFL team. Each season's `league.json` also carries
`player_teams` (week -> player id -> team), taken from Sleeper's weekly stats
(`api.sleeper.com/stats/nfl/<season>/<week>`, undocumented but what Sleeper's
own app uses). A player with no game that week (bye, injury) takes his nearest
earlier week, then his nearest later one; only a player with no stats row all
season falls back to the directory. Adds, drops and trades use the week they
happened. Re-fetching a finished season gives the same map, so a refresh no
longer moves old box scores to players' new teams.

Note the fetch has to run somewhere with normal internet access. It will not
work from inside a sandboxed or proxied environment, where `api.sleeper.app`
is typically blocked.

What differs in these seasons, and why:

- **Sleeper states the brackets outright.** The championship field, the Trash
  Bowl field and both winners are taken from `winners_bracket` and
  `losers_bracket` rather than inferred. The build still derives them from the
  scores as a cross-check and warns on any disagreement.
- **Seeding follows the league's own rules**, not Sleeper's (which goes
  straight to points). The commissioner sets the brackets by hand. The build
  checks that the seeding gives the same championship field as Sleeper's
  bracket and warns if not.
- **No stat lines.** Sleeper's matchup endpoint gives points per player but not
  the "251 Pass Yds, 1 Pass TD" detail the spreadsheet years carry. Box scores
  for these seasons show points only, and say so.
- **A season in progress** is included up to the last completed week. Sleeper
  publishes the whole fixture list in advance and fills the bracket's first
  round from the current standings, so the build counts a week only when it has
  both a fixture and a score. During the regular season it ignores that
  pre-filled bracket entirely, so the season contributes no playoff
  appearances or winners yet. Once Sleeper moves the league to `post_season`
  the commissioner has set the real bracket: the build files the playoff games
  from it (a playoff-week game that isn't in it counts for nothing), shows the
  games still to come, counts the playoff appearances, and names each winner
  once its final has been played.
- **The higher seed picks its opponent** in every playoff round, from 2025
  (`PICK_OPPONENT_FROM` in `build.py`). Brackets don't follow a fixed shape, so
  the "if the season ended today" view shows the seeds and byes, not games.

Roster slots map across unchanged: Sleeper's `WRRB_FLEX` and `REC_FLEX` are the
old `W/R` and `W/T`, and both eras run ten starters and six bench.

## How the site is laid out

```
build.py              CSVs -> JSON
grading.py            season grades and all-time records (see GRADING.md)
odds.py               finishing-place odds for the season in progress
sleeper.py            Sleeper API dumps -> the same shape as the CSVs
raw/                  the source CSVs
docs/
  index.html
  styles.css
  app.js              routing and rendering
  data/
    index.json        season list, career records, roll of honour
    season-YYYY.json  one file per season, loaded on demand
```

Season files are 300–450KB and only load when that season is opened, so the
first page stays quick however many years get added.

Pages are addressable, so links can be shared:

- `#/` — all-time record (add `?mode=regular` or `?mode=playoffs`)
- `#/season/2023/standings` — also `playoffs`, `power`, `grades`, `matches`,
  `weekly`, `overall`, `draft`, `moves`, `trades`
- `#/season/2025/weekly?week=5`, `#/season/2025/overall?coach=Beano` — filtered
- `#/season/2023/matches?week=15&coach=Dee` — filtered
- `#/game/2023-17-Ciaran-Whytey` — a single box score
- `#/coach/Whytey` — one coach's career

## League format, as encoded

Set at the top of `build.py` in `PLAYOFF_WEEKS`, `CHAMPIONSHIP_FORMAT` and
`CHAMPIONS`. Change it there and rebuild.

**Seeding.** Win ratio first. How a tie on win ratio is broken depends on the
season (`TIEBREAK` in `build.py`):

| Seasons | Tie on win ratio |
| --- | --- |
| 2015–2024 | most **wins** in games among the tied teams, then the **fewest losses** in those games, then points scored |
| 2025– | best **win ratio** in games among the tied teams, then points scored (the commissioner's seeding script) |

For three or more teams the record is the one inside the tied group, because
pairwise results can form a loop.

The old platform's tiebreak isn't recorded anywhere, so it was worked out from
the brackets actually played. Every one of 2015–2024 fits wins-then-losses,
but plain wins and win ratio fit them too - the three only differ in 2024's
seventh and eighth places, which no bracket settles. Wins-then-losses was
chosen as the most natural reading. NFL.com's published rules (kept in
`seed_nfl`, unused) do not fit: in 2017, 2021 and 2024 the tied teams hadn't
all met equally often, so those rules go straight to points and give a
different seed 1 (2017, 2024) or seed 3 (2021) from the one in the bracket.

From 2023 the sixth place is a **wildcard**: the top five by record, plus the
highest scorer among the rest. In 2025 that is why Dudley (6-8, seventh on
record) played and Chris (sixth on record) didn't. The standings show each
team's points against the wildcard holder's while that race is live.

**Playoffs.**

| Seasons | Regular | Playoff weeks | Championship | Trash Bowl |
| --- | --- | --- | --- | --- |
| 2015 | 1–14 | 15–16 | top 4 (all four teams) | none |
| 2016 | 1–14 | 15–16 | top 4 | seeds 5–8 |
| 2017–2019 | 1–14 | 15–16 | top 4 | seeds 5–8, bottom two sit out |
| 2020 | 1–13 | 14–16 | top 6, seeds 1–2 bye | seeds 7–10 |
| 2021–2022 | 1–14 | 15–17 | top 6, seeds 1–2 bye | seeds 7–10 |
| 2023– | 1–14 | 15–17 | top 5 plus the highest scorer of the bottom 5 | the other four |

**Drafts** ran in the same order every round up to 2017 and snake from 2018.
The export numbers 2015 and 2017 as if they snaked, so the build renumbers
`LINEAR_DRAFTS` from the first-round order.

**A season in progress** shows the playoff picture if the regular season ended
today: the qualifying teams are marked in the standings, and the Playoffs tab
shows the first-round games (4 v 5 feeds seed 1, 3 v 6 feeds seed 2, as every
six-team bracket since 2020 has).

**Finishing odds** (the Odds tab) follow the commissioner's
`permutations.py`: every remaining regular season game is a coin flip, every
combination of results is played out, and each is ranked by record, the
season's tiebreak and points for, with points frozen at what has been scored
so far. Up to 22 remaining games are played out in full (numpy, in batches);
more than that uses a fixed sample of 2^20 combinations. The tab exists only
while regular season games remain, so it goes once the playoffs start. It
reproduces the commissioner's 2025 week 14 odds exactly.

**Power rankings, highest weekly and highest overall** follow the
commissioner's `sleeper_gameweeks.py`, rounding included, and are built for
every season. Breakdown is how many teams a score would have beaten that week;
equal scores go to the coach later in the alphabet, as in that script.

Champions are listed explicitly because consolation games run alongside the
final, so the last week doesn't identify a winner on its own. The build checks
every recorded champion against the bracket anyway and warns on a mismatch —
all ten currently agree.

**Playoff appearances** on the Overall page count the seasons a coach reached
the championship bracket, out of the seasons they played. The Trash Bowl is
where the teams that missed out go, so it isn't an appearance. This is separate
from the playoff win-loss record, which counts games. The playoff record,
points and head to head count championship bracket games only, placing games
included; Trash Bowl games count nowhere on the Overall page, so Combined is
the regular season plus the championship bracket.

Trash Bowl winners are derived, not listed: within each bracket the final is
the last game between two teams that haven't yet lost, and its winner takes the
title. The same rule reproduces all ten championship winners independently,
which is what makes it trustworthy for the consolation side.

## Things worth knowing about the data

**Bench players are marked two different ways.** For 2015–2019 there is a
`Bench` column containing `BN`. From 2020 on that column is empty and the only
marker is the slot name (`BN1`–`BN6`). The build treats either as
authoritative. This matters: trusting only the column counts bench points as
starter points, which changes the winner in a large share of games from 2020
onward.

**Coach is the identity, not the team name.** Almost everyone renames their
team every season, so all history keys on the coach and the team name is shown
as a subtitle.

**Sleeper identifies coaches by numeric user id**, mapped in
`raw/sleeper_coaches.csv`. Add a row there if someone new joins, or the build
will report them as unmapped and leave them out.

**Other files spell three coaches differently** — `David` for Dave, `Mark` for
Scan, and `dudley` for Dudley. The build maps these in `ALIASES`. The mapping
was confirmed by checking which coach's roster actually contained each added
player, not by guessing from the names.

**Trade rows name teams, not coaches.** They are resolved through
`team_names.csv`, matching on a normalised form so that `We Are Borg-Ciaran`
and `We Are Borg - Ciaran` are treated as the same team. All 55 distinct team
names in the trade file resolve.

### Known faults in the source

The build handles these and reports them on every run:

- **2023 week 15** — two complete lineups are filed under Chris and Ciaran has
  none. Comparing each block against the surrounding weeks settles it: one
  overlaps Chris 15/16 and Ciaran 0/16, the other the reverse, so the second
  block is reassigned to Ciaran. Both were on a bye, so no result changes.
- **adds/drops** — two rows have no coach and are left out.

Stat lines use non-breaking spaces, normalised during the build, and a few were
truncated with `...` when the spreadsheet was exported; those are left as-is
because the underlying detail is gone.
