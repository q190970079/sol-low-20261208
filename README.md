# SOL Lowest-Price Prediction

[![make.fun bounty](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/q190970079/sol-low-20261208/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/q190970079/sol-low-20261208/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Entry for the make.fun bounty
[Prediction: Solana's Lowest Price in the Next 24 Hours](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b).

## About

`main.py` embeds a Kraken SOL/USD market snapshot (hourly closes, lows
and highs) and derives one exact next-24-hours lowest-price call from
it: the 24h low minus 0.80 of the 24h span while price sits in a
breakdown state (under $59, pinned to the 24h low). It writes a single
line, at most 180 characters, to `entry.txt` under
`MAKEFUN_OUTPUT_DIR`. The program is deterministic and needs no
network access, so repeated runs produce byte-identical output.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
