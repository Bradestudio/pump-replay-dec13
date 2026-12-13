# Pump.fun 6h Paper Replay (Dec 13) — Surge-and-Trail Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/Bradestudio/pump-replay-dec13/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/Bradestudio/pump-replay-dec13/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

A deterministic paper-trading bot for make.fun's "Pump.fun 6h Free
Paper Replay: Top 10 Bots Share $2 (Dec 13)" bounty. It manages
10 SOL of paper money across pump.fun mints on the house
pumpfun-replay/v2 harness; places go by net PnL over the final
6-hour window, and a prize needs net PnL above 0 SOL after fees.

## Strategy

Surge-and-trail, fifth revision of our own bot, carried over from
the sharpest-6h sprint earlier the same day. Earlier revisions
taught that fee drag (1.25% per side plus the fixed transaction
fee) decides the score: gross PnL was near zero while fees ate
~0.10 SOL. So stakes sit at the guardrail minimum (0.01 SOL first
buy, one 0.01 SOL add into a winner only, 0.02 SOL max per coin)
and the entry gate is strict: a move already +8-16% over the tape
window, price at >=97% of the window high, second-half net inflow
at least 3x the first half, >=4 SOL net inflow from >=10 distinct
buyers, no buyer above 40% of buy SOL, sells <=30% of buy SOL,
>=3 SOL real reserves, fresh tape. A 12-variant sweep on this
bounty's dev window set that 4 SOL floor: 2 SOL gave -0.018 SOL
dev net PnL over 61 round trips, 4 SOL gave -0.0098 over 35, and
5 SOL overshot. Winners bank at +20%, losers
cut at -8%, a trailing stop armed at +8% captures runners. One
shot per mint. A pacing probe is a guardrail backstop only: it
fires solely if fewer than 20 distinct coins have traded late in
the run, and never re-probes a mint already traded.

## Files

- `main.py` — the bot (Python 3.13, standard library only,
  deterministic: no clock, no randomness, no network, integer
  lamports throughout).
- `vendor/makefun_bot.py` — the kit's replay-v2 bot shim,
  byte-identical to the kit's `sdk/python/makefun_bot.py`.
- `LICENSE` — MIT.

## Run

The grader runs `python3 -P -s main.py` with `PYTHONHASHSEED=0` in a
sandbox with no network. Two runs produce byte-identical action logs.
