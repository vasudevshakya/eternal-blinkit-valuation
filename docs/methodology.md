# Methodology

This note explains how the model turns reported data into a valuation and into the answer to the question "what does the price assume?". All figures are in INR crore unless stated. The fiscal year ends on 31 March.

## 1. What is forecast

Blinkit is forecast on net order value (NOV): order value after discounts, refunds and cancellations. Revenue is not used because Blinkit moved to an inventory-led model in Q2 FY26, which put the value of goods sold into reported revenue and broke comparison with earlier periods.

Each scenario (Management, Base, Bear) is driven by three inputs for FY27 to FY40:

1. Stores at year end
2. NOV per average store per day
3. Adjusted EBITDA margin as a percentage of NOV

NOV is stores multiplied by NOV per store per day multiplied by 365. Adjusted EBITDA is NOV multiplied by the margin. The company defines adjusted EBITDA as EBITDA plus share-based payment expense, less rent on leases, so lease liabilities are not treated as debt.

## 2. From EBITDA to free cash flow

Free cash flow to the firm (FCFF) is built as follows.

- Start from adjusted EBITDA.
- Deduct share-based compensation as a real cost.
- Deduct depreciation and amortisation (excluding right-of-use assets) to reach operating profit (EBIT).
- Apply tax at 25.17% on positive EBIT only. No tax-loss shield is modelled.
- Add back depreciation and amortisation.
- Deduct capital spending: new stores at INR 2.5 to 3.0 crore each by scenario, plus maintenance capex that rises towards depreciation.
- Deduct the change in working capital at 12 to 14 days of NOV.

Cash flows are discounted with a mid-period convention to the valuation date of 30 September 2026. The part of FY27 after that date is 182 of 365 days.

## 3. Discount rate

The cash flows are in rupees, so the discount rate is built from rupee inputs.

- Risk-free rate: 10-year government bond yield of 7.184% less a default spread of 1.8678%, which gives 5.32%.
- Equity risk premium: mature-market premium of 4.23% plus India's country risk premium of 2.85%, which gives 7.08%.
- Beta: 1.33, Damodaran's unlevered, cash-corrected beta for emerging-market internet software (49 firms).
- Eternal has no debt, so the cost of equity is the WACC: 5.32% + 1.33 × 7.08% = 14.73%.

The workbook also carries two alternatives for comparison: a bond-yield method at 16.49% and the brokers' fixed 12%. A CDS-based country premium gives about 13.5%.

## 4. Terminal value

The terminal value uses the value-driver formula:

TV = NOPAT × (1 + g) × (1 − g / RONIC) / (WACC − g)

with terminal growth g of 5% and a return on new invested capital (RONIC) of 20%. It is discounted at the FY40 mid-period factor. The terminal value is 44% of Base enterprise value. The terminal-year check in the Valuation sheet (section M) compares g and RONIC with the explicit forecast. It shows that g of 5% is above the 3.1% growth the forecast has faded to by FY40, and that setting g to that level lowers Base EV by 3.4%.

## 5. From enterprise value to a price per share

Equity value is Blinkit's enterprise value, plus the value of the other businesses, plus net cash and strategic investments. It is rolled forward 77 days at the cost of equity to the price date of 16 December 2026, then divided by 947.03 crore diluted shares (921 crore outstanding plus 25.98 crore options).

Other businesses are valued with multiples: food delivery at 30x FY28E adjusted EBITDA, District at 1.0x annualised NOV, Hyperpure at 1.0x annualised revenue, and the remaining loss-making businesses at minus 3x their annualised loss. These are estimates. The sensitivity table in the Valuation sheet (section N) varies each multiple.

## 6. The reverse DCF

The question is turned around. The market capitalisation, less net cash and the other businesses, gives the enterprise value the price assigns to Blinkit (INR 2,49,274 crore). The model scales the Base margin path by a factor k until the DCF equals that value. k is solved with seven secant iterations in cells, so no Goal Seek or data table is needed. The result is k = 4.49, a steady-state margin of 22.4%.

## 7. Matrices and the bridge

Two matrices show other ways to reach the same price. One gives the margin needed at each combination of scale and WACC. The other gives the scale needed at each combination of margin and WACC. They use the near-linear relationship between EV and the margin multiple, and they reproduce the reverse DCF to within 0.02 percentage points.

The bridge splits the gap between the Base value (INR 159) and the price (INR 406.95) into steps: margin to 6%, WACC two points lower, and Blinkit's share of a high industry forecast. The remainder, 81% of the gap, is exit value and growth beyond the model. The split depends on the order of the steps; the total does not.

## 8. Industry cross-checks

The Industry sheet compares Blinkit with Instamart, sets Base-case NOV against market forecasts, and estimates how many stores the whole industry would need at Blinkit's productivity. Section H shows how the results change if the forecasts are gross sales rather than NOV.

## 9. Checks

The Checks sheet holds 40 tests, including that the matrices reproduce the reverse DCF, that the bridge ends at the market price, that each scenario's DCF ties to the sensitivity tables, and that reported figures tie to the statements. All 40 pass.
