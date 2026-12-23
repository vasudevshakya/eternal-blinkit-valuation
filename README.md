# What does Eternal's share price assume about Blinkit?

A driver-based Excel valuation of Blinkit, the quick commerce business of Eternal Ltd (formerly Zomato). The project asks one question: what must be true about Blinkit's path to profit for the share price of INR 406.95 (NSE close, 16 December 2026) to be fair?

It makes no buy or sell call. It sets out what the price assumes and tests whether those assumptions are realistic.

## Result

| | Blinkit enterprise value (INR crore) | Value per Eternal share (INR) |
|---|---:|---:|
| Management case | 54,346 | 195 |
| Base case | 21,144 | 159 |
| Bear case | (4,837) | 131 |
| Market price | 2,49,274 (implied) | 406.95 |

- After removing net cash and a value for food delivery, District and Hyperpure, the market is paying about INR 2.49 lakh crore for Blinkit.
- A reverse DCF shows the Base margin path would have to be 4.49 times higher. That is a steady-state adjusted EBITDA margin of 22.4% of net order value (NOV), against management guidance of 5% to 6%.
- Moving the margin, the discount rate and the scale to sourced bounds closes only about 19% of the gap between the Base value and the price. The other 81% is exit value and growth beyond the model.
- Stress tests on the discount rate, terminal growth, return on new capital and the sum-of-the-parts multiples do not change this conclusion.

The memo has the full argument: [memo/Eternal_Blinkit_Investment_Memo.pdf](memo/Eternal_Blinkit_Investment_Memo.pdf). A one-page version is in [memo/Eternal_Blinkit_Valuation_Summary.pdf](memo/Eternal_Blinkit_Valuation_Summary.pdf).

## What is in this repository

```
model/   Eternal_Blinkit_Valuation_Model_v8.xlsx
memo/    Investment memo (4 pages) and one-page summary, both PDF
docs/    methodology.md, assumptions.md, source_log.md
```

The company filings and broker notes used as sources are not included. `docs/source_log.md` lists each one and what it was used for.

## How to read the model

The workbook has 13 sheets and about 2,600 live formulas. Open it in Excel and start with the README and Summary sheets.

| Sheet | Contents |
|---|---|
| README, Summary | Purpose, sheet guide, colour code and the one-page answer |
| Assumptions | Every input, with its source or reason |
| Data_Blinkit, Data_Eternal | Reported history, the cash bridge and statement extracts |
| UnitEcon | Per-order economics and management's store return framework |
| Industry | Blinkit against Instamart, market forecasts, store saturation, competition and the gig-worker levy |
| Fcst_Mgmt, Fcst_Base, Fcst_Bear | FY27 to FY40 forecast and DCF for each scenario |
| Valuation | Discount rate, sum-of-the-parts, reverse DCF, matrices, bridge and sensitivities |
| Checks | 40 tie-outs and sanity tests, all passing |
| Sources | Documents used and the status of each input |

Colour code: blue text is a hard-coded input, black is a formula, green is a link to another sheet, and a yellow fill marks a provisional input or a judgement.

## Method in brief

Blinkit is forecast from stores, NOV per store per day and an adjusted EBITDA margin. Free cash flow to the firm is discounted at a rupee-consistent WACC of 14.73%, with a value-driver terminal value (growth 5%, return on new capital 20%). Businesses other than Blinkit are valued with multiples. The reverse DCF then scales the Base margin path until the DCF equals the market-implied Blinkit value. See [docs/methodology.md](docs/methodology.md).

## Limits

- The reverse DCF solves for the margin. Matrices and a bridge add scale and discount rate, but store count and NOV per store are not separated.
- The forecast runs on stores, NOV per store and a margin input. It is not built from orders, order value and contribution per order, so store maturity and cannibalisation are not modelled.
- Competition is described, not modelled. The Bear case is the only proxy.
- Base and Bear paths after FY31, and the multiples for the other businesses, are judgement.
- Several industry figures come from press and aggregator summaries, and some forecasts do not define whether they are gross or net.
- No tax-loss shield is modelled, and regulatory risks are listed but not priced.

## Data and sources

Primary sources are Eternal's shareholder letters, annual report and results filing, and Swiggy's Q2 FY27 letter. Secondary sources are broker notes, Damodaran's datasets and industry research. Every key figure is tagged as reported, derived, estimate or secondary on the Sources sheet.

## Author

Vasudev Shakya, Materials Engineering, IIT Gandhinagar. Contact: vasudev.shakya@iitgn.ac.in

## Disclaimer

This is an independent student project for learning and portfolio purposes. It is not investment advice. Figures reflect public information available up to 23 December 2026.

## Licence

MIT. See `LICENSE`.
