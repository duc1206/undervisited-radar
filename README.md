# Undervisited Radar

Ranks Roblox games under 25,000 visits by their likelihood of reaching
100,000 visits within 30 days. A HistGradientBoostingClassifier (30 trees,
depth 3, 34 features per game) trained on the 12 public practice
snapshots, embedded as constants in `main.py` (stdlib only). Picks the
top-k games by breakout probability, where k follows the summed
probabilities, and abstains on flat weeks.

Contest: https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4

Run: `MAKEFUN_INPUT_DIR=<dir with *.in> MAKEFUN_OUTPUT_DIR=<dir> python3 main.py`
