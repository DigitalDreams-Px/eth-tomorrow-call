# ETH Tomorrow: Sharpest Price Call Wins $3

[![competition](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/DigitalDreams-Px/eth-tomorrow-call/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/DigitalDreams-Px/eth-tomorrow-call/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

Entry for the [ETH Tomorrow: Sharpest Price Call Wins $3](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0) bounty on make.fun.

## What it does

`main.py` (Python 3 stdlib only) writes one short ETH forecast to `/output/entry.txt`:
a price call for tomorrow, the thesis behind it, and a checkable invalidation level.

**The call:** ETH trades to $1,450 tomorrow (from ~$1,339 at 08:28 AEDT 6 Dec 2026).
**Thesis:** the Dec 4–5 flush (from a $1,614 close to a $1,243 low) liquidated leveraged
longs and flipped funding negative — forced selling, not spot distribution. Buyers
already reclaimed $1,339 from the low, so with leverage reset the path of least
resistance is a relief bounce toward $1,450, the first resistance above the flush.
**Invalidation:** a daily close below $1,240.

## Run

```sh
python3 main.py   # writes /output/entry.txt (539 characters, within the 1–600 gate)
```

## Files

- `main.py` — entrypoint, stdlib only, deterministic output
- `README.md` — this file
- `LICENSE` — MIT
- `.makefun/owner.json` — wallet claim file
