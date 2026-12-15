# Data build — 2026-12-15 16:47 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7944 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8196 companies; 2025 values found — revenue 4728, cogs 2973, gross 2445, opIncome 4696, netIncome 5964, ocf 5822, capex 3593, interest 1098, assets 6248, equity 5855, debtLT 2748, debtST 1674, cash 5016, shares 5405 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 203 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | PASS | HTTP 200, 7322 stocks, with industry: 6544 |
| Companies with BOTH SEC financials and a live price | PASS | 6385 tickers |
| 1-year price history, S&P 500 + Nasdaq-100 | PASS | 510/519; missing: AES, BF-B, EA, FDXF, HONA, KVUE, TECH, VYLR, WBD |
| Data file written | PASS | data/fundamentals.json, 4.9 MB |

**7 of 7 steps passed.** Took 30 min.
