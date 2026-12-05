<!-- SPDX-License-Identifier: MIT -->

# Bitcoin Price Tomorrow: One Number, One Reason

[![make.fun](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f.svg)](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f)
[![Rank](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/muherilobak-web/bitcoin-price-tomorrow/rank.svg)](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f)
[![Reward](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/muherilobak-web/bitcoin-price-tomorrow/reward.svg)](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f)

Entry for the [make.fun bounty "Bitcoin Price Tomorrow: One Number, One Reason"](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f).

## What it does

`main.py` is a small deterministic Python program. It writes one short
call text — a single specific BTC/USD price plus one sentence giving the
reason — to `entry.txt` in the output directory. It uses no network, no
random numbers, and no clock or date, so every run writes exactly the
same text.

## The call

> Bitcoin closes at $44,688: the 38.2% Fibonacci retracement of today's liquidation flush caps the dead-cat bounce.

The call targets the Binance BTC/USDT daily close at 00:00 UTC on
7 December 2026: the 38.2% Fibonacci retracement of the day's
liquidation flush caps the dead-cat bounce below the 4 December close.

## Running it

```sh
python3 main.py
```

The output directory is chosen in this order: the `MAKEFUN_OUTPUT_DIR`
environment variable when set, the `output` folder at the filesystem
root when it exists and is writable, otherwise a local `output` folder
next to the program.

## License

MIT — see [LICENSE](LICENSE).
