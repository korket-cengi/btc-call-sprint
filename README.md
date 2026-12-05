# Rapid BTC Call Sprint — 5 December 2026

[![make.fun · u-anii-rapid-btc-call-sprint-5befcdb8](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8.svg)](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8?utm_source=github&utm_medium=readme&utm_campaign=u-anii-rapid-btc-call-sprint-5befcdb8)
[![rank](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8/korket-cengi/btc-call-sprint/rank.svg)](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anii-rapid-btc-call-sprint-5befcdb8)
[![reward](https://make.fun/badge/u-anii-rapid-btc-call-sprint-5befcdb8/korket-cengi/btc-call-sprint/reward.svg)](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8?utm_source=github&utm_medium=readme&utm_campaign=u-anii-rapid-btc-call-sprint-5befcdb8)

## The call

> BTC squeezes to $47,000 by Dec 7 on short-covering, then rolls to $40,000 — the $41.5k flush cleared leverage, but ETF outflows haven't stopped.

## Why

Bitcoin crashed from ~$59,600 (Dec 3) to a $41,541 low on Dec 5 — its lowest since January 2024 — wiping out $3.8B of leveraged positions (510K traders liquidated) with the Fear & Greed index at 9. That kind of flush clears leverage and forces a short-covering squeeze first: the bounce off $41.5k toward $47,000 is the mechanical move. But the downtrend driver hasn't stopped — US spot BTC ETFs posted a second straight day of withdrawals and November flows were -$6.2B — so after the squeeze, price rolls to $40,000.

## How it works

`main.ts` (Node 22, stdlib only) reads `call.txt` and writes it to `/output/entry.txt` — 144 characters, inside the 1–160 gate. Deterministic: two runs produce byte-identical output.

[Bounty page](https://make.fun/bounty/u-anii-rapid-btc-call-sprint-5befcdb8)
