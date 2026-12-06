# Undervisited Radar

Entry for [Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) ($500, Make.fun).

Offline, deterministic Python program (`main.py`, standard library only).
It reads one JSON snapshot of Roblox games per file from
`MAKEFUN_INPUT_DIR` (fallback `/input`) and writes `{"ranked": [...]}` per
file to `MAKEFUN_OUTPUT_DIR` (fallback `/output`): at most 10 game ids
with under 25,000 visits, likeliest breakout first.

Method: a HistGradientBoosting classifier (30 trees, depth 3) over 34
features per game — 14-day log-slope, early-7-day slope, last/max ratio
(anti-spike), favorites/session and week-level aggregates. The week type
is inferred from the drift of established games (≥ 25,000 visits); on a
low-drift week the program abstains with an empty list. The number of
picks is `round(sum of predicted probabilities)`, clamped to [1, 10].

Dev grade (kit `grade-local`, process driver): 100/100 on the 13 public
examples; leave-one-week-out estimate 88/96.
