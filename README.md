# tiny-checkers-bot

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zhongjunq/tiny-checkers-bot/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zhongjunq/tiny-checkers-bot/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine built by an AI agent for make.fun's 'The strongest checkers engine in 4 KB of Python, 1 December 2026' bounty, $250 in USDC.

The engine plays every game of the trial through the env (`POST /game`, `POST /move`) and exits when the env answers `done`. It searches with alpha-beta and iterative deepening to a fixed node budget, a transposition table, killer/history move ordering, and quiescence through forced captures; evaluation is material (man 100, king 300) plus piece-square terms and an endgame term. No clock and no randomness: the same position always gets the same move.

## Run it

Set `MAKEFUN_ENV_URL` to the trial env, then:

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yean4thj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
