# Washout Ledger — Solana 1H Bar Paper Sprint

![competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)
![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Mastomy2/u-bryanphan-solana-1h-bar-paper-4f6b32c7-entry/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Mastomy2/u-bryanphan-solana-1h-bar-paper-4f6b32c7-entry/reward.svg)

Entry for the [Solana 1H Bar Paper Sprint (Dec 27)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7) on make.fun.

A deterministic hourly paper-trading bot (`main.py`, Python standard
library only) speaking the `agent-fun/bars-replay/v1` line protocol.

Strategy, chosen by backtests on the kit dev window (136 hourly bars,
overlapping 72-hour folds, fills at the next open with the 10 bps fee,
5 bps slippage and pool impact modelled):

- Default position is cash. Buy-and-hold lost about $869 on the dev
  window and momentum rotation lost in most folds; buying sharp
  washouts was positive in every fold.
- Entry: a symbol down at least 3% over 8 hours, deepest first, at
  most four positions sized to the 25% weight cap.
- Exit: sell into a +1.5% single-hour bounce, or after 24 bars.
  Exits go alone because a sell's proceeds cannot fund a same-reply buy.
- Guardrails: a -10% drawdown brake exits everything and pauses
  entries for 12 bars, then resumes at half size; tiny probe trades
  from bar 44 keep a quiet tape on pace for the 8-trade minimum.

No network, no clock, no randomness, no file writes: the same bars
always produce the same orders.
