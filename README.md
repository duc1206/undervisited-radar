# Undervisited Radar

Ranks the new Roblox games (under 25,000 visits) most likely to break out
past 100,000 visits within 30 days.

Built for the make.fun bounty
[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
($500).

## Run

```sh
python3 main.py
```

Reads the snapshot from `/input/<id>.in` and writes
`{"ranked": [...]}` to `/output/<id>.out`. With arguments it reads
`main.py <input> [<output>]` instead, which is handy for local testing.

## Method

`main.py` is pure standard-library Python. A 30-tree gradient-boosted
classifier (depth 3), fitted on the kit's 12 public practice snapshots,
scores each eligible game from its growth slopes, spike check, favorites
share, session length, level against the 100,000 headroom, and the week's
platform drift. The list length follows the expected number of breakouts;
on a week that looks like a no-breakout week it returns an empty list.

Leave-one-week-out on the practice snapshots: 88/96 dev points at the
0.4 bar, including all three no-breakout weeks.
