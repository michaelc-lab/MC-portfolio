# Data build — 2026-12-04 11:31 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7956 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8191 companies; 2025 values found — revenue 4724, cogs 2972, gross 2445, opIncome 4692, netIncome 5959, ocf 5818, capex 3589, interest 1097, assets 6244, equity 5851, debtLT 2748, debtST 1674, cash 5014, shares 5401 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 204 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | PASS | HTTP 200, 7342 stocks, with industry: 6552 |
| Companies with BOTH SEC financials and a live price | PASS | 6408 tickers |
| 1-year price history, S&P 500 + Nasdaq-100 | PASS | 510/519; missing: AES, BF-B, EA, FDXF, HONA, KVUE, TECH, VYLR, WBD |
| Data file written | PASS | data/fundamentals.json, 4.9 MB |

**7 of 7 steps passed.** Took 26 min.
