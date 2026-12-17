# Data build — 2026-12-17 03:14 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7941 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8196 companies; 2025 values found — revenue 4729, cogs 2974, gross 2446, opIncome 4697, netIncome 5965, ocf 5823, capex 3594, interest 1098, assets 6250, equity 5857, debtLT 2749, debtST 1675, cash 5018, shares 5406 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 203 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | PASS | HTTP 200, 7371 stocks, with industry: 6568 |
| Companies with BOTH SEC financials and a live price | PASS | 6402 tickers |
| 1-year price history, S&P 500 + Nasdaq-100 | PASS | 510/519; missing: AES, BF-B, EA, FDXF, HONA, KVUE, TECH, VYLR, WBD |
| Data file written | PASS | data/fundamentals.json, 4.9 MB |

**7 of 7 steps passed.** Took 89 min.
