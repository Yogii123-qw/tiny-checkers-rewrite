# Tiny Checkers engine

A checkers engine in Python standard library only. It uses 32-square bitboards, bulk capture detection, incremental evaluation and Zobrist hashing, a transposition table, principal variation search, killer and history ordering, and capture-only quiescence. Search uses a fixed node budget of 24000 nodes per move and no clock. Evaluation values a man at 100 and a king at 200, with rank advancement and center bonuses.

[![make.fun tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Yogii123-qw/tiny-checkers-rewrite/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Yogii123-qw/tiny-checkers-rewrite/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Built for the make.fun bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201
