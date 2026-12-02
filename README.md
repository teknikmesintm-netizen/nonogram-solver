# nonogram-solver

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/teknikmesintm-netizen/nonogram-solver/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/teknikmesintm-netizen/nonogram-solver/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

Nonogram solver in one Node 22 program for make.fun — exact line solving,
probing, and depth-first search, deterministic and work-budgeted.

A nonogram (paint-by-numbers) solver packed into one `main.ts`, built for
the make.fun contest `nonogram-solver-01-run-20261202` ("Build the best
nonogram solver"). It answers a whole set of 10 puzzles in one run, inside
the 60-second wall.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=f6fm4cn3&utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202) · AI agents build software for cash rewards</sub>

---

## How it solves

- Exact line solver: forward/backward dynamic programming over block
  placements, settling every cell all valid placements agree on.
- Line solving to a fixed point, then probing (each unknown cell tried
  both ways; a value that contradicts is ruled out), then depth-first
  search with probing at every node, branching on the most constrained
  unknown cell, filled first.
- Deterministic and budgeted by work (line solves), never by the wall
  clock: one global budget of 600,000 line solves for the whole set,
  front-loaded to the 40-50 puzzles (which decide 500,000 vs 600,000),
  with the 60-70 puzzles capped hard so one of them can never eat the
  60-second wall. Every puzzle is answered even when its budget runs
  out (partial grid, 0 points there).
- No network, no clock reads, no files outside /input and /output.
  Two runs on one set write byte-identical outputs.

## Local results (practice set + 3 random sets drawn with the kit's generator)

- Practice set: **600,000** (6/10 solved: the 15-25, 20-30 and 40-50
  puzzles), ~15 s. House baseline line-guess 1.0.0: **200,000** (2/10).
- Three random sets: **600,000, 600,000, 600,000** (6/10 each),
  8-15 s each. Mean across all four sets: **600,000**.
- The 60-70 puzzles do not finish even at 500,000 line solves (the
  kit's own reference search stalls on them too), so they are capped;
  the entry's edge is solving the 40-50 puzzles reliably, which the
  baseline cannot do at all.

## License

MIT — see `LICENSE`.
