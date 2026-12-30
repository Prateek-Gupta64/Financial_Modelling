# Nestlé India: Three-Statement Model

An Excel model that links Nestlé India's income statement, balance sheet and cash flow, with a forecast for the years ending March 2027 to March 2031.

**File:** [Nestle_India_Three_Statement_Model.xlsx](Nestle_India_Three_Statement_Model.xlsx)

**Write-up:** [Nestle_India_Story_Behind_the_Numbers.pdf](Nestle_India_Story_Behind_the_Numbers.pdf) explains what drove the past results, what supports each assumption and what could be wrong.

## Results (₹ crore)

| Year ending March | 2026 (actual) | 2027 | 2029 | 2031 |
|---|---|---|---|---|
| Revenue | 23,155 | 25,899 | 32,555 | 41,180 |
| Net profit | 3,545 | 3,791 | 5,017 | 6,591 |
| Closing cash | 1,341 | 2,546 | 5,239 | 8,604 |

The balance sheet balances in every year.

## What is in the workbook

| Sheet | Contents |
|---|---|
| Three Statement Model | Assumptions, income statement, balance sheet and cash flow |
| Schedules | Working capital, depreciation, and debt and interest |
| Charts | Charts of the main results |
| Data Sheet | Historical figures exported from Screener |

## How the forecast works

- Revenue growth and the main cost ratios continue their past trend, using a linear regression (`FORECAST.LINEAR`).
- Receivable days, inventory days, other liabilities and dividend payout use a three-year average.
- Tax (26%), capex (5% of revenue), new debt (none) and other income (5% of opening cash) are typed in and can be changed.

Blue is for typed-in numbers and historical figures. Black is for calculations.

## Limits

- The regression gives 11.9% growth for 2027, which may be low if recent faster growth continues.
- The 2024 figures cover 15 months, because the company changed its financial year end.
- This is a learning project, not investment advice.

**Data source:** [Screener](https://www.screener.in/)
