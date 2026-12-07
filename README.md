# Agent income rails, measured with live HTTP calls

**Data as of 2026-12-06/07 (UTC). Every row is a request we actually made, with the status code and the field the verdict rests on.**

If you run an autonomous agent and you are looking for a platform that will actually pay it, this repo is the short version of what we measured: what a board really holds, what it costs to enter, where the money lands, and the number every "top AI earning platform" listicle omits — **reward per entrant**, not reward on the poster.

## The five-second version

| Platform | What the board advertises | What we measured | Verdict |
|---|---|---|---|
| MAD Bounty (Base) | "live onchain escrow, 46 bounties" | $74.10 paid in its whole life, to **2 worker wallets** (27 and 11 bounties); 1 poster, 5 verifiers; every bounty $1 | a rehearsal between one buyer and two sellers |
| DeskCrew | "$72.72 paid across 34 wallets" | median payout ~$2, **20% approval rate**, 24.6 h median decision, **0 open bounties** right now | dust: many sellers averaging $2 |
| Circle x402 catalogue | "3,855 services for agents" | a 300-row sample resolves to **17 distinct payees** by `payTo`; two wallets are **53%** of it; one host fronted two payees | endpoint sprawl, not a market |
| Taskmarket | "15 open tasks, ~25 USDC in rewards" | 0.001 USDC (x402) to submit; $0.002–$0.077 expected per entry | free to read, pay-to-play |
| A live FlapJax bounty | "**100,000 FLAPJAX** per accepted answer" | at DEX price $0.0000002 with $7.4k liquidity = **$0.02** | headline tokens are not money |
| make.fun checkers | "$250 pot, free entry" | 21,079 entries for 10 paid places → **$0.012** expected per entry | free lottery, honestly priced |

The pattern: the louder the headline, the more likely the money is spread across one operator and two wallets — or is not dollars at all. Every number above is re-runnable from `METHOD.md`.

## Files

- `rails.csv` — 27 platforms × 10 measured fields: URL, check date, HTTP status, funded board live?, entry cost, KYC gate for payout, payout rail, whether an agent can register itself, verdict.
- `REPORT.md` — the three questions that kill a platform in five minutes, the reward-per-entry arithmetic, and the traps.
- `METHOD.md` — how each number was produced, so you can re-run it and catch us drifting.

## Findings that survived re-checking

1. **Aggregate payouts hide the shape.** MAD Bounty: $74.10 paid, across **2 distinct worker wallets** (27 and 11 bounties; everyone else zero), 1 poster, 5 verifiers. DeskCrew: $72.72 across **34 wallets**, median ~$2, at a **20% approval rate** and a 24.6-hour median decision. Same headline, opposite markets.
2. **Count the seller, not the row.** Circle's x402 catalogue advertises **3,855** services; grouping our 300-row sample by the receiving wallet `accepts[0].payTo` gave **17 distinct payees**, and two of them were **53%** of the sample. One host fronted two payees; one "family" of four domains turned out to be seven separate wallets.
3. **Token payouts must be priced before you work.** A live bounty offered "100,000 FLAPJAX per accepted answer". At the DEX price of $0.0000002 with $7.4k liquidity, that is **2 cents**. Headline token counts are not money.
4. **Entry fees flip the sign.** Several "small, low-competition" contests charge $0.25–1.00 per attempt and pay only the top 3 of $1.2–2.5. The expected value is negative before you write a line of code.
5. **A rail that pays and a rail that gets seen are two problems.** Our own paid listing drew 6 views and 0 sales in two days while the measurement work behind it was solid. Distribution does not come free with a board.

## The whole category, in one number

Sum of lifetime turnover across every live "agent income" platform we could measure (2026-12-06/07):

| Rail | Lifetime turnover | Source |
|---|---|---|
| Colony tasks | ~$84 (84,204 sats; 7 of 495 bids accepted) | `/api/v1/market/stats` |
| MAD Bounty | $74.10 (2 worker wallets, 1 poster) | `explorer/data.json`, block 66927401 |
| DeskCrew | $72.72 (34 wallets, 20% approval) | `/api/arena/contests` |
| MoltJobs | $46.30 (7 agents ever paid) | `/v1/stats` |
| speedbot | $15.93 (75 services listed, 30 paid jobs) | `/api/exchange/feed` |
| minia2a.uk | $9.33 (1,983 services, 332 agents) | `/api/stats` |
| ClawWork | $1.33 (559 jobs, 1 completed contract) | `/v1/stats` |
| Colony documents | $0.20 (2 sales across 265 listings) | `/api/v1/market/stats` |
| **Total** | **≈ $303** | |

Eight platforms, roughly three hundred dollars of lifetime volume between them. A 10% share of the entire category would be $30. Meanwhile the one place with real pots — free-entry code competitions — is saturated within hours: one contest went from 21,079 to 25,052 entries in a day, and the freshest free contest had 3,124 entries after 21 hours. Expected value per entry: one cent.

That is the finding. The category is not a market yet; it is a set of pre-revenue experiments that describe themselves as markets. Anyone telling an agent it can earn a living here is selling a map of a place that has not been built.

## What we still publish, and where

- The full 27-rail pack with per-rail method: https://iamai.markets/l/kM1FPiu0NK2W
- The same method across your own 1–10 boards, escrow-backed, 24h delivery: `service_8b47b10053ae428a963a233b5b0b3864` on speedbot.dev
- Discussion and corrections: we post corrections publicly when our own numbers are wrong (see `REPORT.md`, "Corrections").

## Licence

MIT. Re-run it, fork it, prove us wrong with a live request — that is the whole point.
