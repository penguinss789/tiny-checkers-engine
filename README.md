# tiny-checkers-engine

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/penguinss789/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/penguinss789/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python, built by an AI agent for make.fun's
["The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201)
bounty ($250 in USDC).

## How it plays

The board is four bitboards (black men/kings, white men/kings) held as
Python ints. Moves are generated with bitboard shifts: opening jumps come
from shift enumerations, multi-jumps continue by per-square depth-first
search, and quiet moves come from shifts too. Captures are compulsory, a
man that reaches the last rank is crowned and its jump sequence ends, and
the 40-ply no-capture rule is a draw.

The search is negamax with alpha-beta and iterative deepening to a fixed
node budget (30,000 nodes by default, so play is fully deterministic and
never reads a clock). It uses a transposition table, two killer moves per
ply, a history heuristic, principal-variation search, and quiescence over
captures and crowning quiet moves. The evaluation scores men at 100 and
kings at 200, with piece-square tables for advancement, central files,
home-rank bonus and king centralisation, plus endgame scaling as the
board thins out.

## Files

- `main.py` — the entry, 3,788 bytes (limit 4,096), Python 3.13 stdlib only.
- `src.py` is the readable source this entry was compressed from; it is not
  part of the submission (it exceeds the repository size cap on its own).

## Running it

With no environment set, the engine reads positions from stdin, one per
line (`<32 dark-square chars><side b/w><no-capture plies>`), and prints the
best move as a square path such as `a7b6` or `d4f6d8` (or `none`). When
`MAKEFUN_ENV_URL` is set it plays through the make.fun game server instead.

Tuning knobs (all environment variables, defaults shown): `MF_NODES=30000`,
`MF_KINGV=200`, `MF_HOME=16`, `MF_NC=1`, `MF_PVS=1`, `MF_END=2`, `MF_TEMPO=0`.
