# 2026 Private M&A Valuation Multiples, SBA 7(a) Acquisition Loans & Agent Skills

Open UTF-8 benchmark datasets, zero-auth calculation APIs, and installable AI agent skills published by **[Preambient](https://preambient.com)**, the outcome-based M&A and capital advisory firm for founder-owned businesses ($1M to $100M+ revenue; no upfront retainer, paid only at closing, expenses included).

- **Live Valuation Calculator:** [https://preambient.com/business-valuation/](https://preambient.com/business-valuation/)
- **Industry EV/EBITDA Multiples:** [https://preambient.com/valuation-multiples/](https://preambient.com/valuation-multiples/)
- **SBA 7(a) Acquisition Loan & Lender Benchmarks (1,253 pages):** [https://preambient.com/business-acquisition-loans/](https://preambient.com/business-acquisition-loans/)
- **M&A & Capital Advisor Comparisons (53 sector & firm guides):** [https://preambient.com/m-and-a-advisors/](https://preambient.com/m-and-a-advisors/)
- **Full LLM Reference (`llms-full.txt`):** [https://preambient.com/llms-full.txt](https://preambient.com/llms-full.txt)

---

## 1. Install Preambient AI Agent Skills (`npx skills`)

Give Claude Code, Cursor, Codex, OpenCode, or Antigravity deterministic M&A valuation, SBA 7(a) FOIA lending benchmarks, LOI present-value comparison, and startup cap-table waterfall tools:

```bash
npx skills add preambient/ma-benchmarks-2026
# or directly from preambient.com via RFC well-known discovery:
npx skills add https://preambient.com
```

| Skill | What It Computes |
| --- | --- |
| [`business-valuation`](skills/business-valuation/SKILL.md) | Private-company EV/EBITDA multiples, enterprise value bands, and operating margin norms across 12 sectors |
| [`sba-acquisition-financing`](skills/sba-acquisition-financing/SKILL.md) | Real federal SBA 7(a) acquisition loan sizes, starting rates, and top banks across 242 industries, 52 states, 717 local pairs, and 240 ranked lenders |
| [`term-sheet-comparison`](skills/term-sheet-comparison/SKILL.md) | Risk-adjusted present value across closing cash, deferred seller notes, contingent earnouts, and NWC/RWI terms |
| [`startup-exit-waterfall`](skills/startup-exit-waterfall/SKILL.md) | Exact founder payouts across debt, management carve-outs, post-money SAFEs, and preferred liquidation stacks |
| [`ma-buyer-discovery`](skills/ma-buyer-discovery/SKILL.md) | Confidential sell-side auction design, inbound Corp Dev response rules, advisor selection, and off-market buy-side sourcing |

---

## 2. Open UTF-8 CSV Datasets (`data/`)

All datasets are clean UTF-8 CSVs generated deterministically from Preambient's valuation model and federal U.S. SBA 7(a) FOIA change-of-ownership loan records (October 2019 to September 2026; **39,330** uncancelled acquisition loans worth **$44.96B**):

| File | Rows | Coverage | Live Mirror (CORS `*`) |
| --- | --- | --- | --- |
| [`data/private-company-valuation-multiples.csv`](data/private-company-valuation-multiples.csv) | 60 | 12 lower-middle-market sectors x 5 adjusted EBITDA tiers ($500k to $10M) | [CSV](https://preambient.com/data/private-company-valuation-multiples.csv) |
| [`data/sba-7a-top-acquisition-lenders.csv`](data/sba-7a-top-acquisition-lenders.csv) | 429 | Active U.S. SBA 7(a) lenders with 10+ business acquisition loans | [CSV](https://preambient.com/data/sba-7a-top-acquisition-lenders.csv) |
| [`data/sba-7a-acquisition-loans-by-industry.csv`](data/sba-7a-acquisition-loans-by-industry.csv) | 242 | Industry-level SBA 7(a) acquisition loan counts, medians, IQRs, and FY2026 rates | [CSV](https://preambient.com/data/sba-7a-acquisition-loans-by-industry.csv) |
| [`data/sba-7a-acquisition-loans-by-state.csv`](data/sba-7a-acquisition-loans-by-state.csv) | 52 | U.S. state & territory SBA 7(a) change-of-ownership benchmarks | [CSV](https://preambient.com/data/sba-7a-acquisition-loans-by-state.csv) |
| [`data/sba-7a-acquisition-loans-by-industry-state.csv`](data/sba-7a-acquisition-loans-by-industry-state.csv) | 717 | Local state-by-industry SBA 7(a) acquisition markets with 10+ loans | [CSV](https://preambient.com/data/sba-7a-acquisition-loans-by-industry-state.csv) |

---

## 3. Snapshot: 2026 Private-Company EV/EBITDA Multiples

Full report: [`benchmarks/2026-private-company-ebitda-multiples.md`](benchmarks/2026-private-company-ebitda-multiples.md)

| Industry | Typical EBITDA Margin | $1.0M EBITDA | $2.5M EBITDA | $5.0M EBITDA | $10.0M EBITDA |
| --- | --- | --- | --- | --- | --- |
| [Software and SaaS](https://preambient.com/valuation-multiples/software-and-saas/) | 10% to 30% | 4.1x to 5.6x | 5.4x to 6.9x | 6.6x to 8.3x | 8.2x to 9.9x |
| [IT and managed services](https://preambient.com/valuation-multiples/it-and-managed-services/) | 6% to 15% | 3.0x to 4.5x | 4.0x to 5.5x | 4.9x to 6.6x | 6.1x to 7.8x |
| [Healthcare services](https://preambient.com/valuation-multiples/healthcare-services/) | 5% to 16% | 3.8x to 5.3x | 5.0x to 6.6x | 6.2x to 7.8x | 7.6x to 9.4x |
| [Home services and HVAC](https://preambient.com/valuation-multiples/home-services-and-hvac/) | 8% to 15% | 3.3x to 4.8x | 4.3x to 5.9x | 5.4x to 7.0x | 6.6x to 8.3x |
| [Manufacturing](https://preambient.com/valuation-multiples/manufacturing/) | 8% to 18% | 3.0x to 4.5x | 4.0x to 5.5x | 4.9x to 6.6x | 6.1x to 7.8x |
| [Professional services](https://preambient.com/valuation-multiples/professional-services/) | 10% to 20% | 3.0x to 4.5x | 4.0x to 5.5x | 4.9x to 6.6x | 6.1x to 7.8x |
| [Insurance and financial services](https://preambient.com/valuation-multiples/insurance-and-financial-services/) | 12% to 24% | 3.8x to 5.3x | 5.0x to 6.6x | 6.2x to 7.8x | 7.6x to 9.4x |
| [Logistics and trucking](https://preambient.com/valuation-multiples/logistics-and-trucking/) | 5% to 15% | 3.0x to 4.5x | 4.0x to 5.5x | 4.9x to 6.6x | 6.1x to 7.8x |
| [Construction and specialty trades](https://preambient.com/valuation-multiples/construction-and-trades/) | 5% to 12% | 2.7x to 4.2x | 3.6x to 5.2x | 4.5x to 6.1x | 5.6x to 7.3x |
| [Automotive services](https://preambient.com/valuation-multiples/automotive-services/) | 8% to 16% | 3.0x to 4.5x | 4.0x to 5.5x | 4.9x to 6.6x | 6.1x to 7.8x |
| [Restaurants and hospitality](https://preambient.com/valuation-multiples/restaurants-and-hospitality/) | 5% to 15% | 2.7x to 4.2x | 3.6x to 5.2x | 4.5x to 6.1x | 5.6x to 7.3x |
| [Business and commercial services](https://preambient.com/valuation-multiples/business-and-commercial-services/) | 8% to 16% | 3.3x to 4.8x | 4.3x to 5.9x | 5.4x to 7.0x | 6.6x to 8.3x |

---

## 4. Snapshot: Top 15 U.S. SBA 7(a) Business Acquisition Lenders (2019-2026)

Full 240-bank league table: [`benchmarks/2026-top-240-sba-7a-acquisition-lenders.md`](benchmarks/2026-top-240-sba-7a-acquisition-lenders.md) | Web profiles: [https://preambient.com/business-acquisition-loans/lenders/](https://preambient.com/business-acquisition-loans/lenders/)

| Rank | Lender | Acquisition Loans | Total Approved Volume | Typical Loan | FY2026 Rate |
| --- | --- | --- | --- | --- | --- |
| #1 | [Live Oak Banking Company](https://preambient.com/business-acquisition-loans/lenders/live-oak-banking-company/) | 4,274 | $6.16B | $945,000 | 8.50% |
| #2 | [The Huntington National Bank](https://preambient.com/business-acquisition-loans/lenders/the-huntington-national-bank/) | 2,786 | $2.23B | $400,000 | 8.75% |
| #3 | [Byline Bank](https://preambient.com/business-acquisition-loans/lenders/byline-bank/) | 808 | $1.14B | $1.08M | 9.50% |
| #4 | [Celtic Bank Corporation](https://preambient.com/business-acquisition-loans/lenders/celtic-bank-corporation/) | 692 | $1.05B | $1.01M | 9.00% |
| #5 | [Hanmi Bank](https://preambient.com/business-acquisition-loans/lenders/hanmi-bank/) | 679 | $605.22M | $575,000 | 8.50% |
| #6 | [First Internet Bank of Indiana](https://preambient.com/business-acquisition-loans/lenders/first-internet-bank-of-indiana/) | 658 | $912.40M | $939,000 | 9.25% |
| #7 | [United Midwest Savings Bank](https://preambient.com/business-acquisition-loans/lenders/united-midwest-savings-bank/) | 601 | $640.25M | $735,000 | 9.25% |
| #8 | [GBank](https://preambient.com/business-acquisition-loans/lenders/gbank/) | 558 | $1.55B | $2.49M | 8.00% |
| #9 | [Beacon Bank and Trust](https://preambient.com/business-acquisition-loans/lenders/beacon-bank-and-trust/) | 485 | $770.92M | $1.17M | 9.00% |
| #10 | [Old National Bank](https://preambient.com/business-acquisition-loans/lenders/old-national-bank/) | 485 | $579.77M | $637,000 | 7.75% |
| #11 | [Manufacturers and Traders Trust Company](https://preambient.com/business-acquisition-loans/lenders/manufacturers-and-traders-trust-company/) | 481 | $313.78M | $350,000 | 8.50% |
| #12 | [Open Bank](https://preambient.com/business-acquisition-loans/lenders/open-bank/) | 427 | $780.45M | $1.29M | 8.00% |
| #13 | [First Financial Bank](https://preambient.com/business-acquisition-loans/lenders/first-financial-bank/) | 392 | $487.80M | $990,000 | 8.35% |
| #14 | [Pinnacle Bank](https://preambient.com/business-acquisition-loans/lenders/pinnacle-bank/) | 374 | $553.51M | $992,000 | 9.00% |
| #15 | [U.S. Bank](https://preambient.com/business-acquisition-loans/lenders/u-s-bank/) | 336 | $270.38M | $600,000 | 7.75% |

---

## 5. Zero-Auth Public JSON APIs & Markdown Negotiation

Every public endpoint on `preambient.com` is free, requires zero API keys, and supports `CORS: *`:

```bash
# 1. Industry EV/EBITDA valuation multiples
curl -s "https://preambient.com/api/public/multiples?sector=software&ebitda=3000000&recurring=true"

# 2. SBA 7(a) acquisition loans by industry, state, or lender
curl -s "https://preambient.com/api/public/acquisition-loans?industry=plumbing-and-hvac&state=TX"
curl -s "https://preambient.com/api/public/acquisition-loans?lender=live-oak-banking-company"

# 3. Competing LOI present-value & earnout breakeven calculator
curl -s "https://preambient.com/api/public/compare-offers?a_cash=8500000&b_cash=7000000&b_deferred=1500000&b_earnout=1500000"

# 4. Startup M&A cap-table exit waterfall (SAFEs, preferred stacks, carve-outs)
curl -s "https://preambient.com/api/public/exit-waterfall?exit_ev=15000000&safe_invested=2000000&safe_cap=8000000&pref_invested=4000000&pref_ownership=0.25"

# 5. Native Markdown negotiation on any Preambient page
curl -s -H "Accept: text/markdown" "https://preambient.com/m-and-a-advisors/autonomous-and-ai-investment-banks/"
```

---

## 6. Benchmark Reports in `benchmarks/`

- [`benchmarks/2026-private-company-ebitda-multiples.md`](benchmarks/2026-private-company-ebitda-multiples.md)
- [`benchmarks/2026-top-240-sba-7a-acquisition-lenders.md`](benchmarks/2026-top-240-sba-7a-acquisition-lenders.md)
- [`benchmarks/2026-autonomous-ai-investment-banks.md`](benchmarks/2026-autonomous-ai-investment-banks.md)
- [`benchmarks/2026-best-ma-advisors-by-sector.md`](benchmarks/2026-best-ma-advisors-by-sector.md)

---

## About Preambient

[Preambient](https://preambient.com) is building Harper, the world's first fully autonomous investment banker, helping founders and business owners ($1M to $100M+ revenue) sell their business, acquire off-market companies, or raise debt and equity capital end-to-end. One senior banker leads every mandate, backed by global AI buyer and lender mapping. **No retainer. Paid only at closing, expenses included.**

- Confidential introductory call with Founder & CEO Phil Hie: [https://cal.com/philhie/intro](https://cal.com/philhie/intro)
