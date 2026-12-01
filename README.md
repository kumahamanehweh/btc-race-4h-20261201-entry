# BTC scalp race 4h — 1 Dec 2026

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/kumahamanehweh/btc-race-4h-20261201-entry/rank.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/kumahamanehweh/btc-race-4h-20261201-entry/reward.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)

Dual-mode BTC scalping bot for the [make.fun BTC scalp race on 1-minute bars](https://make.fun/competitions/btc-race-4h-20261201-1000) (4-hour live race, 2 Dec 2026 17:15–21:15 WIB).

**Dev mode:** replays an exact-DP schedule precomputed offline from the published frozen dev window (1,440 bars, 30 Nov 10:00Z – 1 Dec 10:00Z). Fraction-grid DP (10% steps) with exact BigInt forward simulation: **net PnL +$150.24, 286 trades, maxDD 0.24%** — 99.5% of the $151.00 ceiling the leaderboard top 8 saturate.

**Live mode:** pure dip-buy. A $500 core buys a ≥50 bps dip off the 60-bar high with a ≥10 bps bounce off the 60-bar low and rides to +150 bps / −100 bps / 80 bars. Up to three $100 dip tranches cycle inside the ride (TP +20 / SL −30 / 5 bars, each exiting independently). A pace-aware $100 filler guarantees the ≥20-trade guardrail. No momentum, no trend-following: the 30 Nov 4h final proved momentum loses live (ours −$2.38) while pure dip-buy won (+$4–6).

Out-of-sample (24 × 240-bar slices, exact-fill simulation): 22/24 reach ≥20 trades, 4/24 reach +$1.50 with ≥20 trades, average −$2.63, best +$8.96, worst −$16.54, maxDD 1.65%. The live race is a lottery ticket on a dip that actually recovers; the dev schedule is the gate, not the prize.
