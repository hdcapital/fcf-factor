# FCF Factor - NZ

_Signal generated after market close. Forward-test execution occurs at the next available market open._

- Methodology version: `1.1.3`
- Configuration hash: `4b3c6ad7e1b16be340e583aeccabb258e994e03ef840d298a3702373c8e73aa6`
- Latest signal: **2026-12-04** (2026 Q4)
- Signal generated at: `2026-12-05T15:25:05+00:00`
- Data provider: `yahoo`

## Universe and coverage

| Stage | Count |
|---|---|
| Raw universe | 171 |
| Provider metadata resolved | 170 |
| Passed security-type / sector filters | 152 |
| Above US$50,000,000 market cap | 75 |
| Fully eligible (financial data complete) | 48 |
| FCF-yield shortlist | 9 |
| Selected | 6 |

Metadata coverage: 99.42% - financial-data coverage of market-cap-qualified names: 64.00%

> Note: stock cap relaxed from 0.0300 to 0.1667: 6 holdings cannot fill 100% at the configured cap

## Latest picks

| Ticker | Company | Sector | Mkt cap (USD) | FCF yield | Growth score | Weight |
|---|---|---|---|---|---|---|
| NZK.NZ | New Zealand King Salmon Investments Limi | Consumer Defensive | 78.2m | 21.27% | 1.630 | 16.67% |
| CMO.NZ | The Colonial Motor Company Limited | Consumer Cyclical | 124.4m | 16.15% | -0.419 | 16.67% |
| MHJ.NZ | Michael Hill International Limited | Consumer Cyclical | 76.6m | 36.79% | -0.159 | 16.67% |
| OCA.NZ | Oceania Healthcare Limited | Healthcare | 206.5m | 14.84% | -0.297 | 16.67% |
| SKT.NZ | SKY Network Television Limited | Communication Services | 272.4m | 16.74% | -0.220 | 16.67% |
| WIN.NZ | Winton Land Limited | Real Estate | 177.2m | 18.67% | -0.588 | 16.67% |

## Changes versus the previous rebalance

Previous signal: `2026-10-13`

- **Additions (3):** `NZK.NZ`, `OCA.NZ`, `SKT.NZ`
- **Removals (3):** `FCG.NZ`, `LIC.NZ`, `SPK.NZ`
- **Retained (3):** `CMO.NZ`, `MHJ.NZ`, `WIN.NZ`

## Distributions (selected names)

### FCF yield

| Min | P25 | Median | P75 | Max |
|---|---|---|---|---|
| 14.84% | 16.30% | 17.70% | 20.62% | 36.79% |

| Bucket | Count |
|---|---|
| 0.148 to 0.192 | 4 |
| 0.192 to 0.236 | 1 |
| 0.236 to 0.28 | 0 |
| 0.28 to 0.324 | 0 |
| 0.324 to 0.368 | 1 |

### Growth score

| Min | P25 | Median | P75 | Max |
|---|---|---|---|---|
| -0.588 | -0.388 | -0.259 | -0.174 | 1.630 |

| Bucket | Count |
|---|---|
| -0.588 to -0.144 | 5 |
| -0.144 to 0.299 | 0 |
| 0.299 to 0.743 | 0 |
| 0.743 to 1.19 | 0 |
| 1.19 to 1.63 | 1 |

### Sector weights

| Sector | Weight |
|---|---|
| Consumer Cyclical | 33.33% |
| Consumer Defensive | 16.67% |
| Communication Services | 16.67% |
| Healthcare | 16.67% |
| Real Estate | 16.67% |

## Exclusion reasons

| Reason | Count |
|---|---|
| market_cap_unavailable | 45 |
| below_min_market_cap | 32 |
| excluded_sector | 10 |
| expected_fcf_not_positive | 10 |
| excluded_industry | 8 |
| insufficient_annual_history | 6 |
| ttm_fcf_unavailable | 6 |
| ttm_ebitda_not_positive | 4 |
| symbol_unresolved | 1 |
| ttm_revenue_unavailable | 1 |

## Data-quality flags raised

| Flag | Count |
|---|---|
| revenue_ttm_from_provider | 64 |
| ebitda_ttm_from_provider | 63 |
| fcf_ttm_from_latest_fy | 63 |
| fcf_per_share_trend_unavailable | 48 |
| preferred_stock_assumed_zero | 48 |
| nci_adjusted | 18 |
| reporting_currency_differs | 10 |
| lease_inclusion_assumed | 6 |
| lease_liabilities_not_reported | 6 |
| nci_loss_years_excluded | 6 |
| market_cap_from_price_times_shares | 4 |
| nci_share_negative_floored | 4 |
| revenue_ttm_from_latest_fy | 4 |
| stale_statements | 4 |
| provider_returned_no_statements | 3 |
| statement_date_unknown | 3 |
| annual_history_below_preferred | 2 |
| fcf_provider_field_ignored | 2 |
| growth_clamped_high | 2 |
| ebitda_ttm_from_latest_fy | 1 |
| growth_clamped_low | 1 |
| nci_adjusted_from_book | 1 |
| ttm_quarter_window_unusable | 1 |

## Forward-test performance

| Metric | Value |
|---|---|
| NAV | 96.5141 |
| Inception date | 2026-10-14 |
| As at | 2026-12-08 |
| Since-inception return | -3.49% |
| Return since last rebalance | -1.62% |
| Latest daily return | -1.62% |
| Holdings | 6 |
| Turnover at last rebalance | 53.32% |
| Sessions recorded | 39 |

### Current positions (drifted weights)

| Ticker | Target weight | Drifted weight | Entry price | Last price |
|---|---|---|---|---|
| SKT.NZ | 16.67% | 17.27% | 3.6700 | 3.6900 |
| CMO.NZ | 16.67% | 17.01% | 7.3800 | 6.9900 |
| NZK.NZ | 16.67% | 16.86% | 0.2700 | 0.2650 |
| MHJ.NZ | 16.67% | 16.49% | 0.4300 | 0.3600 |
| OCA.NZ | 16.67% | 16.20% | 0.5300 | 0.5000 |
| WIN.NZ | 16.67% | 16.17% | 1.1600 | 1.0450 |

