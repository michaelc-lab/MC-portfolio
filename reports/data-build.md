# Data build — 2026-12-11 12:00 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7953 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8194 companies; 2025 values found — revenue 4727, cogs 2973, gross 2445, opIncome 4695, netIncome 5962, ocf 5821, capex 3591, interest 1098, assets 6247, equity 5853, debtLT 2748, debtST 1674, cash 5016, shares 5404 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 204 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | PASS | HTTP 200, 7324 stocks, with industry: 6547 |
| Companies with BOTH SEC financials and a live price | PASS | 6388 tickers |
| 1-year price history, S&P 500 + Nasdaq-100 | PASS | 510/519; missing: AES, BF-B, EA, FDXF, HONA, KVUE, TECH, VYLR, WBD |
| Data file written | PASS | data/fundamentals.json, 4.9 MB |

**7 of 7 steps passed.** Took 26 min.
