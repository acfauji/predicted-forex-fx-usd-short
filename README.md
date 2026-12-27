# Eve FX USD Short Basket

[![make.fun](https://img.shields.io/badge/make.fun-predicted-forex-week-01-blue)](https://make.fun/bounty/predicted-forex-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-forex-fx-usd-short-black)](https://github.com/acfauji/predicted-forex-fx-usd-short)

Short-USD majors basket: long EUR/GBP/AUD, short USD-JPY/CHF/CAD, gross cap 2.4x, daily bank +0.6% / stop -0.5% latch for MPPM gamma-10.

- Race: [predicted-forex-week-01](https://make.fun/bounty/predicted-forex-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
