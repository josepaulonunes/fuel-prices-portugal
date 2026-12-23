# Fuel Prices in Portugal

Do petrol stations raise prices quickly and cut them slowly? I tested it with weekly data from January 2019 to September 2026. I also looked at what is in the price of a litre, why diesel is cheaper in Spain, and how well next Monday's price can be predicted.

[Project page](https://josepaulonunes.github.io/fuel-prices/) | [Tableau dashboard](https://public.tableau.com/app/profile/josepnunes/viz/FuelpricesinPortugalvsBrent/Fuelpricesdashboard)

## Rises and cuts

![Diesel, rises and cuts week by week](figures/rises_and_cuts.png)

- **In normal years, cuts in diesel are about a week late.** In the first week, 81% of a rise reaches the pump and 65% of a cut. From the second week on there is no real difference.
- **In 2022 and 2026, when prices jumped, they were about three weeks late.** After two weeks the pump had passed on all of a rise but only 80% of a cut.
- **In the end both pass on the same**, 97% of a rise and 96% of a cut in those two years.
- **For gasoline I found no clear difference.**

The delay is small in money. If diesel gets 5 cents cheaper in a year like 2022 or 2026, waiting for the full cut costs up to 60 cents on a 50 litre tank.

## What is in a litre of diesel

![Parts of the diesel price](figures/litre_of_diesel.png)

| Cents per litre | 2019 | 2022 | 2025 | 2026 |
|---|---|---|---|---|
| Crude oil | 35.9 | 60.2 | 38.7 | 50.2 |
| Refining, biofuel and transport | 12.3 | 34.8 | 25.7 | 40.7 |
| Petrol station | 13.9 | 12.8 | 13.3 | 14.3 |
| Taxes | 74.0 | 71.8 | 80.1 | 83.8 |

The part between crude oil and the station is the one that grew the most. The petrol station part hardly moved. It pays for delivery, rent and staff, so it is not profit.

## Portugal and Spain

![Portugal minus Spain](figures/portugal_spain.png)

In 2026 diesel cost 23 cents more per litre in Portugal. Before taxes it was 6 cents cheaper, so the difference is tax. The small gap in 2022 is misleading, because Spain's 20 cent discount that year is not in the data.

## Next Monday's price

Using only what is published by Friday, the model misses Monday's change by 0.85 cents for diesel and 0.76 for gasoline, on average. Assuming that the price stays the same misses by 3.02 and 1.96. The test covers 91 weeks of 2025 and 2026 that the model had not seen. It is weakest in the big jumps: in March 2026 it missed by almost 4 cents, two weeks in a row.

## How it works

The cost is the reference price from ENSE, the Portuguese energy agency. It includes refined fuel, biofuel, logistics and taxes, but not the petrol station.

The dates matter. The ENSE price for a given day follows the market of the day before, so last week's market is in the prices from Tuesday to Monday. Notebook 01 shows how I checked it.

The model explains the weekly change in the pump price with rises and cuts in the cost, in that week and the three before, and last week's change in the pump price:

$$\Delta p_t = \alpha + \rho \, \Delta p_{t-1} + \sum_{k=0}^{3} \beta_k^{+} \Delta c_{t-k}^{+} + \sum_{k=0}^{3} \beta_k^{-} \Delta c_{t-k}^{-} + \varepsilon_t$$

It is estimated by OLS with Newey-West standard errors. The question is the same as in Bacon (1991), who called it "rockets and feathers". I use changes because the prices themselves are not stationary.

| Diesel | Rise, first week | Cut, first week | p-value, first three weeks | p-value, total |
|---|---|---|---|---|
| All years | 0.84 | 0.70 | 0.003 | 0.299 |
| Only 2022 and 2026 | 0.83 | 0.72 | 0.002 | 0.754 |
| Without 2022 and 2026 | 0.81 | 0.65 | 0.955 | 0.992 |

A p-value below 0.05 means that rises and cuts are different.

## Does it hold?

- **Different models:** for diesel, the p-value for the first three weeks stays at 0.005 or below without taxes, with 2, 4 or 6 weeks of lags, and with 3 lags of the pump price.
- **Related errors:** in the main model the errors are still related from week to week. Adding lags of the pump price solves it for diesel, and the result is the same. It does not solve it for gasoline.
- **Crisis against normal years:** the two groups are different from each other (z = 2.26), not just one significant and the other not.
- **A few weeks matter:** without the 10 most influential weeks, all in 2022 and 2026, the p-value goes up to 0.10. The delay comes from the big swings.

## Limits

- 2022 and 2026 are only 90 weeks, and I separated them after seeing the first results. I trust the pattern more than the exact numbers.
- With only two weeks of lags in the model, the total for diesel also looks different (p = 0.005), because the late cuts have not arrived yet.
- The reference price is a benchmark, not what each company pays.
- These are national averages. They do not show discounts or differences between stations.
- ENSE sometimes corrects old prices, so a real forecast would be slightly worse than my test.

## Files

    data/raw/          original files
    data/processed/    weekly table and tables for Tableau
    notebooks/         01 data, 02 rises and cuts, 03 what you pay for, 04 next Monday
    figures/           charts

To run it, install `requirements.txt` and run the notebooks in order.

## Reference

Bacon, R. W. (1991). Rockets and feathers: the asymmetric speed of adjustment of UK retail gasoline prices to cost changes. *Energy Economics*, 13(3), 211 to 218.

## Data

- [Weekly Oil Bulletin](https://energy.ec.europa.eu/data-and-analysis/weekly-oil-bulletin_en), European Commission: pump prices with and without taxes
- [Preços de referência](https://www.ense-epe.pt/precos-de-referencia/), ENSE: daily reference prices
- FRED: [Brent](https://fred.stlouisfed.org/series/DCOILBRENTEU) and [dollars per euro](https://fred.stlouisfed.org/series/DEXUSEU)

José Sá Nunes. Personal project using public data. Views are my own.
