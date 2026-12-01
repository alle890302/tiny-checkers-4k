# tiny-checkers-4k

![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/alle890302/tiny-checkers-4k/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/alle890302/tiny-checkers-4k/reward.svg)

The strongest checkers engine in 4 KB of Python. `main.py` (3,458 bytes)
plays 8x8 English draughts through the make.fun env: a 32-square array,
an own move generator (compulsory capture, multi-jump, crowning ends the
move), negamax alpha-beta with iterative deepening to a fixed node budget,
a transposition table with killer/history move ordering, quiescence
through all forced captures, and an eval of material plus piece-square
tables with an endgame term. No clock, no randomness — deterministic.

Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC.
