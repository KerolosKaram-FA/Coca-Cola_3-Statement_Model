# Coca-Cola – 3-Statement Model

An integrated income statement, cash flow statement and balance sheet forecast for The Coca-Cola Company (KO), built in Excel with supporting working capital, PP&E, debt and equity schedules. A driver switch runs Best, Base and Worst cases.

> Educational project. Not investment advice.

## Results (USD millions)

| | 2025A | 2030F Base | 2030F Best | 2030F Worst |
|---|---|---|---|---|
| Revenue | 47,941 | 60,316 | 65,064 | 52,931 |
| EBITDA | 17,048 | 21,728 | 23,508 | 18,959 |
| Net income | 13,137 | 16,286 | 17,624 | 14,205 |

Base case revenue grows about 4.7% a year from 2025A to 2030F, and the EBITDA margin moves from 35.6% to 36.0%.

## Key assumptions (base case)

- Sales volume growth: 3.0%, 3.0%, 2.5%, 2.5%, 2.5% (2026F to 2030F)
- Pricing increases: 2.0%, 2.0%, 2.0%, 2.0%, 2.0% (2026F to 2030F)
- Working capital: receivable days 25.5, inventory days 91, payable days 105
- Capex 4.28% and depreciation 2.31% of revenue
- Debt held flat, effective interest rate 3.68%
- Dividend payout at the historical average (73.2%)
- Tax rate 19.9%

## Model structure

1. Income statement
2. Cash flow statement
3. Balance sheet (balance check = 0 in every period)
4. Working capital schedule
5. PP&E and depreciation schedule
6. Debt schedule
7. Equity and dividends schedule
8. Output dashboard with charts and a Best / Base / Worst switch

## Model review log

After a self-review the following issues were corrected:

- Working capital schedule: revenue and COGS pointed at the previous year's column, so receivable, inventory and payable balances lagged the forecast by one year. They now use the same-year figures.
- Historical payable days were calculated on prior-year COGS plus SG&A, while the forecast uses COGS only. Both now use same-year COGS.
- "EBIT" on the income statement is after interest, equity income and other income, so it is relabeled "Income Before Taxes (EBT)".
- Labels: "USD thousands" changed to "USD millions", and the first forecast year in the balance sheet, working capital and debt headers now shows "F" instead of "A".
- Removed a broken link to an external workbook that triggered an "Update links" prompt.
- The model now opens on the Base Case (it was saved on the Best Case).

## Limitations

- Payable days are assumed at 105 versus about 164 in 2025A on a COGS basis. This pulls payables down in 2026F and lowers operating cash flow that year. Review this assumption before relying on the cash flow forecast.
- The debt schedule holds debt flat and does not model refinancing.
- The "Less: Repayments" label appears twice in the debt schedule (both lines are zero in all years), so one of them should be renamed.

## Files

- `Coca-Cola_3-Statement_Model.xlsx`: the full Excel model (recalculates when opened)
- `Coca-Cola_3-Statement_Model.pdf`: model statements and schedules

## Sources

Historical figures (2023 to 2025) come from The Coca-Cola Company's annual reports (Form 10-K). Forecasts and assumptions are my own.

## Tools

Excel · Financial modeling · 3-statement modeling · Scenario analysis

## Author

Kerolos Karam · [LinkedIn](https://www.linkedin.com/in/kerolos-karam-fmva%C2%AE-fpap%C2%AE-2b52092a1/) · [Portfolio](https://kerolloskaram-fa.github.io/)
