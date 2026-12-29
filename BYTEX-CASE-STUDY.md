# Bytex Hackathon — $100+ No-KYC Crypto Submission

**Target:** Bytex Open-Source Trading Engine Hackathon (DoraHacks), $1,500 prize pool
**Deadline:** 2027-01-07 01:59 UTC (review + payout after deadline)
**Payout:** USDT on BNB Smart Chain (BEP20) directly to winners' wallets, **no KYC**
**Receiving wallet (ours):** `0x6951f5ffd55d7bCBb1b569977BbCfc33F48E1Fc6` (EVM/BEP20; key in `wallet.json`)
**GitHub:** `crypto-erc` · **Discord:** `sam1245326` (joined Bytex server) · **Telegram:** `@semsem_123`

## Accepted-submission positions (3 items, 7 volume points)

| # | Track | GitHub item | DoraHacks build | Reward | Status |
|---|---|---|---|---|---|
| 1 | Indicator ($50 × 4) | PR #6086 — TEMA indicator | 57304 | $50 | Submitted, under review |
| 2 | Community Strategy ($50 × 15) | PR #6088 — trend-filtered RSI pullback JSON strategy | 57321 | $50 | Submitted, under review |
| 3 | Run Report ($5 × 40) | Issue #6095 — Windows 11 / .NET 10.0.405, 8 venues passed | 57300 (repurposed duplicate) | $5 | Submitted, under review |

**Volume bonus:** 3 pts (strategy) + 3 pts (indicator) + 1 pt (run report) = 7 pts; top 5 get extra $100 / $60 / $40 / $15 / $15.
**Expected total:** $105 minimum if all 3 accepted in paid places; up to $205 with volume bonus. Paid in USDT (BEP20) to our wallet.

## Verification performed locally
- Built full solution: `dotnet build Bytex.slnx` (0 warnings, 0 errors) with .NET SDK 10.0.405.
- Indicator tests: `dotnet test tests/Bytex.Indicators.Tests` → **523/523 passed**, including 5 new hand-computed TEMA tests (`1298/81` reference value).
- Strategy: `bytex documents validate` → valid; `bytex backtest` on deterministic 5,000-bar sample catalog → **81 orders, 27 positions**, full `result.json` reproduced (trimmed copy in PR for size).
- Live venue check: `BYTEX_LIVE_VENUE_TESTS=1 dotnet test tests/Bytex.Adapters.Tests --filter "FullyQualifiedName~Live"` → 41+ checks passed across all 8 venues (Binance, Bybit, OKX, Kraken, KuCoin, Bitget, Gate, Hyperliquid).

## Next actions (auto/monitor)
1. Watch PR #6086, PR #6088, Issue #6095 for `shortlisted` / `bounty-accepted` labels from the Bytex team.
2. If a review requests a fix, apply it before 2027-01-07.
3. When results are announced, submit BEP20 address `0x6951f5ffd55d7bCBb1b569977BbCfc33F48E1Fc6` as the payout address; verify USDT receipt on BscScan.
4. Once $100+ lands, execute the $100 → $1,000 compounding plan (agent bounty boards + crypto-checkout digital product).
