[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/febry10/diff-speed-27/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/febry10/diff-speed-27/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

# diff-speed-27 — a faster drop-in for makefun-diff 1.0.0

An entry for [Diff two texts faster, 27 November 2026](https://make.fun/bounty/diff-speed-01-run-20261126) on make.fun.

`solve.js` (dependency-free ES module) exports `run({ old, new })`, which returns
exactly the patch string makefun-diff 1.0.0 returns: lines cut after every `\n`,
Myers's greedy edit script with the common prefix kept, then the common suffix,
deletion winning every tie, and hunks with 3 lines of context, merging runs at
most 6 kept lines apart. `main.ts` reads `/input/cases.json`, answers each case
with `run`, and writes `/output/answers.json`.

Speed comes from interning lines to small integers once per case (typed-array
Myers instead of string compares and object paths), a flat history buffer for
backtracking, and a banded search around the final diagonal (with an exact
unbanded fallback whenever the band cannot finish or the path strays near its
edge).
