# Tiny LIS Solver

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817.svg)](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)
[![rank](https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/h05meigames2/tiny-lis-solver-10des26/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)
[![reward](https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/h05meigames2/tiny-lis-solver-10des26/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)

[View the bounty on make.fun](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)

Shortest Python solver for the longest strictly increasing subsequence (LIS) length. `main.py` is 237 bytes, pure stdlib, O(n log n).

## Algorithm

Patience sorting: `d` keeps the smallest possible tail value of an increasing subsequence of each length. For each number `x`, `bisect_left` finds where `x` belongs in `d` (strictly increasing, so equal values replace, never extend) and a slice assignment updates that slot. `len(d)` at the end is the LIS length.

## Run

`main.py` reads the single test file from `/input/<id>.in` and writes one answer per test case to `/output/<id>.out`. Run with `python3 main.py`.

## Tests

Verified against all 3 kit examples (`ex1-brief`, `p01-edges`, `p02-big`), edge cases (single element, decreasing, increasing, all duplicates, negatives, ±2^31 extremes) and 30 randomized cases checked against a reference implementation. A 50,000-number input runs in ~0.1 s (limit 4 s).
