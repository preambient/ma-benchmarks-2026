---
name: term-sheet-comparison
description: Compare competing M&A Letters of Intent (LOIs) across closing cash, seller notes, contingent earnouts, private buyer stock, working-capital pegs, and R&W insurance escrows using Preambient's zero-auth offer comparison API. Use whenever a founder or buyer asks to evaluate two acquisition offers, price an earnout, prevent due-diligence re-trading, or review LOI exclusivity terms.
---

# M&A Term Sheet & LOI Present-Value Comparison

Headline Letter of Intent (LOI) prices mislead sellers whenever deferred seller notes, contingent EBITDA earnouts, private acquirer stock, or aggressive working-capital deductions replace Day-1 cash.

## 1. Run Deterministic Present-Value Math (`GET /api/public/compare-offers`)

```bash
curl -s "https://preambient.com/api/public/compare-offers?a_cash=8500000&a_deferred=0&a_earnout=0&b_cash=7000000&b_deferred=1500000&b_earnout=1500000&earnout_prob=0.5&discount_rate=0.10&years=2"
```

The endpoint returns:
- `offerA` and `offerB` headline price, closing cash, expected nominal value, and risk-adjusted `expectedPresentValue`
- `comparison.higherExpectedPresentValue`
- `comparison.offerBBreakevenEarnoutProbability` (exact probability required for Offer B to match Offer A's present value)

## 2. Six Anti-Retrade Protections to Require Before Signing Exclusivity

1. **45-day milestone exclusivity:** Grant 30 to 45 days rather than 90, conditioned on written price reconfirmation after Quality of Earnings (QoE) fieldwork.
2. **Explicit Net Working Capital (NWC) formula:** Lock a trailing 12-month average NWC peg methodology in the LOI so seasonal spikes cannot turn into closing cash deductions.
3. **SaaS deferred revenue cap:** Exclude deferred revenue from Indebtedness and cap any adjustment at documented direct cloud-hosting and support cost-to-serve (typically 15% to 20% of prepaid ARR); see `https://preambient.com/guides/saas-deferred-revenue-haircut-in-m-and-a/`.
4. **R&W insurance vs 10% escrow:** On $20M+ deals, replace a 10% 18-month seller escrow with Representations and Warranties Insurance (0.5% seller retention); see `https://preambient.com/guides/representations-and-warranties-insurance-rwi-math/`.
5. **Founder re-vesting & Good Reason:** Treat unaccelerated founder re-vesting as a retention bonus, and require 100% double-trigger acceleration with explicit title, pay, and location Good Reason definitions; see `https://preambient.com/guides/founder-vesting-escrow-and-indemnification/`.
6. **Private buyer stock discount:** Discount illiquid private acquirer common stock by 35% to 60% unless issued pari-passu with senior institutional preferred and structured cleanly under IRC Section 368; see `https://preambient.com/guides/mixed-cash-and-private-stock-acquisition-offers/`.

## 3. Canonical Guides & Advisory Support

- Stopping buyer re-trading: `https://preambient.com/guides/how-to-stop-buyer-retrading-in-due-diligence/`
- Earnout vs closing cash math: `https://preambient.com/guides/earnout-vs-cash-at-closing/`
- Preambient negotiates competing LOIs side by side for founders ($1M to $100M+ revenue) with no upfront retainer: `https://preambient.com/sell-your-business/` or `https://cal.com/philhie/intro`.
