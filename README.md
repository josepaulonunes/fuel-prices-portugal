# Fuel Prices in Portugal

Do petrol stations raise prices quickly and cut them slowly? I tested it with weekly data from 2019 to September 2026.

**For diesel, partly.** Cuts reach the pump about a week late in normal years, and about three weeks late in 2022 and 2026, when prices jumped. In the end almost all of it arrives. For gasoline I found no clear difference.

![Diesel, rises and cuts week by week](figures/rises_and_cuts.png)

[Project page](https://josepaulonunes.github.io/fuel-prices/) | [Tableau dashboard](https://public.tableau.com/app/profile/josepnunes/viz/FuelpricesinPortugalvsBrent/Fuelpricesdashboard)

## Notebooks

1. **Data:** puts pump prices, reference prices and crude oil in one weekly table. The reference price follows the market of the day before, so I match the dates to that.
2. **Rises and cuts:** the model and its tests.
3. **What you pay for:** crude oil, refining, petrol station and tax in a litre of diesel, and the gap with Spain.
4. **Next Monday:** predicts Monday's price change on Friday. The average error for diesel is 0.85 cents, against 3.02 if you assume no change.

## Model

$$\Delta p_t = \alpha + \rho \, \Delta p_{t-1} + \sum_{k=0}^{3} \beta_k^{+} \Delta c_{t-k}^{+} + \sum_{k=0}^{3} \beta_k^{-} \Delta c_{t-k}^{-} + \varepsilon_t$$

The weekly change in the pump price depends on rises and cuts in the cost, with OLS and Newey-West standard errors. The cost is the ENSE reference price, which leaves out the petrol station.

| Diesel | Rise, first week | Cut, first week | p-value, first three weeks | p-value, total |
|---|---|---|---|---|
| All years | 0.84 | 0.70 | 0.003 | 0.299 |
| Only 2022 and 2026 | 0.83 | 0.72 | 0.002 | 0.754 |
| Without 2022 and 2026 | 0.81 | 0.65 | 0.955 | 0.992 |

Below 0.05, rises and cuts are different. The first result holds without taxes and with other numbers of lags.

## Limits

- The three week delay comes from the big swings. Without the 10 most influential weeks, the p-value goes up to 0.10.
- I separated 2022 and 2026 after seeing the first results. Splitting the weeks by how much the cost had been moving, without choosing years, gives the same answer.
- Nine weeks are missing from the bulletin. Without the weeks they affect, the delay is the same, but the total is less clear: 92% of a cut arrives, against 100% of a rise (p = 0.02).
- These are national averages, and the reference price is not what each company really pays.

## Data

[Weekly Oil Bulletin](https://energy.ec.europa.eu/data-and-analysis/weekly-oil-bulletin_en) (pump prices), [ENSE](https://www.ense-epe.pt/precos-de-referencia/) (reference prices) and FRED ([Brent](https://fred.stlouisfed.org/series/DCOILBRENTEU), [exchange rate](https://fred.stlouisfed.org/series/DEXUSEU)).

José Sá Nunes. Personal project using public data. Views are my own.
