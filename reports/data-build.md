# Data build — 2026-12-09 07:40 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7953 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8192 companies; 2025 values found — revenue 4726, cogs 2973, gross 2445, opIncome 4694, netIncome 5961, ocf 5820, capex 3590, interest 1097, assets 6245, equity 5851, debtLT 2748, debtST 1674, cash 5014, shares 5402 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 204 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | PASS | HTTP 200, 7334 stocks, with industry: 6552 |
| Companies with BOTH SEC financials and a live price | PASS | 6400 tickers |
| 1-year price history, S&P 500 + Nasdaq-100 | PASS | 509/519; missing: AES, BF-B, EA, FDXF, HONA, KVUE, OXY, TECH, VYLR, WBD |
| Data file written | PASS | data/fundamentals.json, 4.9 MB |

**7 of 7 steps passed.** Took 27 min.
