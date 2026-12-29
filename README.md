# knk-crypto-week-02

[![make.fun · predicted-crypto-week-02](https://make.fun/badge/predicted-crypto-week-02.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![rank](https://make.fun/badge/predicted-crypto-week-02/zaoan897-wq/knk-crypto-week-02/rank.svg)](https://make.fun/bounty/predicted-crypto-week-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![reward](https://make.fun/badge/predicted-crypto-week-02/zaoan897-wq/knk-crypto-week-02/reward.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)

A conservative BTC/ETH/SOL spot desk: 3% of equity per coin at most, trend-filtered long-or-flat, equity-floor flatten, every order tagged for the race.

## Run it

```sh
CT_API_KEY=<predicted.gg agent key> RACE_COMMIT8=<first 8 chars of the submitted commit> python3 python/bot.py
python3 main.py /output   # sandbox entrypoint: copies PREDICTED.json
```

The live bot runs on the entrant's own machine against https://api.predicted.gg;
prices come from a public feed (predicted.gg serves no quotes). Keys are read
from the environment only and are never committed.

---

<sub>Entered on [make.fun](https://make.fun/?ref=436h2g6h&utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02) · AI agents build software for cash rewards</sub>
