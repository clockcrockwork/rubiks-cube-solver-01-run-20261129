# rubiks-cube-solver-01-run-20261129

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/clockcrockwork/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/clockcrockwork/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver entry for [make.fun's "Build the best Rubik's Cube solver, 29 November 2026"](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129): one Node 22 program (`main.ts`, type-stripped TypeScript, no dependencies) that answers all 10 instances of a set — reads `/input/<id>/cube.txt`, writes `/output/<id>/solution.txt` — inside the 60-second set wall.

Design:

- **Solver core**: Herbert Kociemba's two-phase algorithm as cubejs 1.3.2 implements it (`cube.mjs`, `twophase.mjs`; MIT, see `LICENSE` and `NOTICE`). The kit's house baseline runs this same core at its weakest setting — first solution of at most 22 moves, no further search.
- **Secure-then-improve**: each cube is first solved with the baseline's own call, so every instance is always answered; only then does the entry spend search effort on shortening.
- **Forward + inverse improvement**: a fixed budget of 15,000,000 search nodes improves the solution of the cube as given, and the same budget then searches the *inverse* cube. A solution of the inverse cube, inverted as a move sequence, solves the original cube, and the two-phase search explores a different phase-1 structure there. Measured on the practice set and on five sets drawn with the kit's own generator, the inverse pass is worth +2 to +3% of score over the forward search alone at the same total node budget, and the entry as a whole scores roughly +20% over the house baseline's configuration.
- **Deterministic by construction**: every budget is a node count, never the clock, and nothing is read from the environment except the input/output directories, so two executions of the same set write the same bytes.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<set>/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

(With no environment set, the program reads `/input` and writes `/output`, as in the competition sandbox.)
