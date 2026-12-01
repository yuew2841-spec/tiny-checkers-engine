# Tiny Checkers Engine

[![make.fun](https://make.fun/badge.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

A 4 KB English draughts (8x8 checkers) engine in pure Python 3.13, standard
library only. Bitboards, alpha-beta with PVS, transposition table,
killer/history move ordering, capture-only quiescence, and a fixed node
budget (no clock, fully deterministic for replay). Evaluation: material
(man 100, king 200) + piece-square tables + mobility + trade bonus.

`main.py` is the whole engine (packed with `makefun compress` from the
readable source kept beside it in the build session). It talks only to the
env at `MAKEFUN_ENV_URL` and makes no model calls.

MIT licensed, see LICENSE.
