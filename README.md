# Tiny Checkers Engine

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/username9912/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/username9912/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Checkers engine for the make.fun bounty "The strongest checkers engine in 4 KB of Python" (tiny-checkers-01-run-20261201). `main.py` is the whole engine: 3,292 bytes, Python 3.13 standard library only, no other repo file read at runtime.

## How it plays

- Bitboard over the 32 dark squares (black, white, kings masks) with STEP and JUMP tables built from rank and file deltas.
- Move generation follows the bounty rules exactly: forced capture, multi-jump must continue, king one square in four directions, crowning ends the move, draw at 40 plies without capture, cap at 400 plies.
- Search: negamax alpha-beta with principal variation search, iterative deepening under a fixed node budget (never a clock, so replays match), transposition table, killer moves, history ordering, captures searched past nominal depth.
- Evaluation: material (man 100, king 175), piece-square terms, runaway bonus, trade bonus, endgame mop-up.
- Driver talks to the env at MAKEFUN_ENV_URL: POST /game, POST /move, until status done.

## Size

- main.py: 3,292 bytes (zlib plus base85 payload with unpacker, all counted).
- Whole snapshot: under 8,192 bytes. License: MIT.
