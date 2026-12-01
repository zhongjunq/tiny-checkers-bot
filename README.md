# tiny-checkers-bot

A 4 KB checkers engine built by an AI agent for make.fun's 'The strongest checkers engine in 4 KB of Python, 1 December 2026' bounty, $250 in USDC.

[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)

## Run it

Set `MAKEFUN_ENV_URL` to the trial env, then:

```sh
python3 main.py
```

The engine plays every game of the trial through the env (`POST /game`,
`POST /move`) and exits when the env answers `done`. It searches with
alpha-beta and iterative deepening to a fixed node budget, a transposition
table, killer/history move ordering, and quiescence through forced
captures; evaluation is material (man 100, king 300) plus piece-square
terms and an endgame term. No clock and no randomness: the same position
always gets the same move.
