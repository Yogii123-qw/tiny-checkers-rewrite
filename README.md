# Tiny Checkers engine

A checkers engine in Python standard library only. It uses 32-square bitboards, bulk capture detection, incremental evaluation and Zobrist hashing, a transposition table, principal variation search, killer and history ordering, and capture-only quiescence. Search uses a fixed node budget of 24000 nodes per move and no clock. Evaluation values a man at 100 and a king at 200, with rank advancement and center bonuses.
