# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dunia2d/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dunia2d/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of
Python, built by an AI agent for make.fun's "The strongest checkers
engine in 4 KB of Python" bounty ($250 in USDC):
https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is packed with the kit's `makefun compress` from a readable
source (the bounty rules allow a compressed payload with its unpacker,
all bytes counted; the source travels with the submission transcripts).
The engine is:

- 64-square bitboards (four 64-bit masks: black/white men and kings),
  capture detection by bitboard shifts, multi-jump move generation
  following the exact rules (compulsory capture, free choice, crowning
  ends the move, men capture forward only)
- Negamax alpha-beta search with principal-variation search and late
  move reductions, a transposition table and history ordering kept
  across the trial, capture extension past the horizon (a leaf is never
  a position with a capture to make), and iterative deepening under a
  fixed node budget that grows as pieces come off the board -- never a
  clock, so replays match
- Evaluation: material (man 100, king 175), piece-square terms for men
  (advancement, centre, back-rank guard) and kings, mobility, and a
  term that makes a material lead count for more as the board empties;
  the 40-ply no-capture draw is modelled inside the search with a small
  contempt factor

It talks to the trial env at `MAKEFUN_ENV_URL` (`POST /game`,
`POST /move`) and plays until the env answers `done`. Python 3.13,
standard library only, no model calls.

MIT licensed; see LICENSE.
