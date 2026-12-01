# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/4no33/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/4no33/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic node-budget alpha-beta checkers engine in 4 KB of Python. It plays the house ladder through the env at MAKEFUN_ENV_URL: fixed node budget per move (never a clock), iterative deepening with a transposition table, killer/history move ordering, quiescence on captures, and an endgame-aware evaluation (material, advancement, king centralisation, mobility). For speed, move generation and evaluation iterate per-side piece lists maintained incrementally on make/unmake (no full-board scans), and the node budget tapers by own-move count (48k/30k/14k) to stay inside the trial clock.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=42 python3 main.py
```

`main.py` is the whole engine (2,585 bytes, lzma-packed by the make.fun kit's `compress`; the readable source is `engine.py`, kept beside it in the build folder). Python 3.13 standard library only; no model calls; no other file is read.

---

<sub>Entered on [make.fun](https://make.fun/?ref=t95md8h3&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
