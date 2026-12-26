# U.S. plug-in solar data

Seven open tables about plug-in solar in the United States, also called balcony solar: state laws, kit prices, certificates and yearly output.

The tables come from [Surewren](https://www.surewren.com/), an independent guide to plug-in solar. This copy checks the site once a day and saves any change, so the history of this repository shows what changed and when.

## Files

| File | What is inside | Rows |
| --- | --- | --- |
| [plug-in-solar-state-laws.csv](data/plug-in-solar-state-laws.csv) | Bill, start date, watt limit, notice to the utility, renter and HOA rules, link to the law. Ten states and Washington, D.C. | one per place |
| [plug-in-solar-kit-prices.csv](data/plug-in-solar-kit-prices.csv) | Price, panel and inverter watts, dollars per watt, link to the shop. A new line is added when a price changes | one per price |
| [ul-3700-certified-products.csv](data/ul-3700-certified-products.csv) | Products with a UL 3700 record and what the record covers: a whole system or one part | one per product |
| [solar-panel-output-by-state-direction-tilt.csv](data/solar-panel-output-by-state-direction-tilt.csv) | Yearly output of 400 watts for 8 directions and 7 tilts in each state | 2,856 |
| [plug-in-solar-output-by-zip-area.csv](data/plug-in-solar-output-by-zip-area.csv) | Yearly output of 400 watts by the first three digits of the ZIP code | 911 |
| [best-solar-panel-angle-by-state.csv](data/best-solar-panel-angle-by-state.csv) | Best tilt for the whole year, for summer and for winter | 51 |
| [two-panel-readings.csv](data/two-panel-readings.csv) | Monthly readings from two real 430-watt panels that stand upright | one per month |

## How the numbers are made

- **Laws** are read in the text of each act, not in news stories. An empty cell means that we have not confirmed a rule.
- **Prices** are taken from the page of each shop, before sales tax.
- **UL 3700 records** come from the public directories and press releases of the testing labs.
- **Output** is our own calculation from [NASA POWER](https://power.larc.nasa.gov/) sunlight, tested against [PVWatts](https://pvwatts.nlr.gov/).

Method, charts and notes: [surewren.com/data](https://www.surewren.com/data/).

## Maps that update themselves

Two pictures keep the same address and change on the day a law starts or ends. You can use them on your own site:

- Where plug-in solar is legal: `https://www.surewren.com/map/plug-in-solar-states.png`
- Where the law helps renters: `https://www.surewren.com/map/plug-in-solar-renters.png`

![Map of the U.S. states where plug-in solar is legal](https://www.surewren.com/map/plug-in-solar-states.png)

Code to paste into a page is on [surewren.com/data](https://www.surewren.com/data/#live-map).

## Use

Free for any use, also commercial. Name Surewren and link to the page you took the number from. Laws and prices change, so please add the date too. See [LICENSE.md](LICENSE.md).

## Found a mistake?

Open an issue here or write to hello@surewren.com. Please add a link to the law, the lab record or the shop page.

This is general information, not legal or electrical advice.
