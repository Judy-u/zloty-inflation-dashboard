# Zloty and inflation dashboard: live data from two public APIs

How has the zloty moved against the euro, pound and dollar since 2019, and what happened to prices in Poland at the same time? This project collects the data from two official APIs with Python, checks it, and shows it in a Power BI dashboard that can be refreshed at any time.

![Dashboard](images/dashboard.png)

## How it works

1. **Collect.** A Python notebook gets daily exchange rates from the National Bank of Poland (NBP) and monthly inflation from Eurostat.
2. **Check.** It looks for missing values and repeated dates before saving anything.
3. **Save.** It writes two CSV files, one for rates and one for inflation.
4. **Show.** Power BI reads the files. A calendar table links the daily and monthly data, so one date filter controls the whole page.

To update everything, run the notebook again and click **Refresh** in Power BI.

## Technical details

- **Request limits.** NBP allows at most 93 days per request. The `get_rates` function asks for 90 days at a time and joins the pieces, about 33 requests per currency.
- **Nested data.** Eurostat sends months and values in separate lists. The `get_inflation` function matches them into a simple table.
- **Changed source.** Eurostat stopped updating its older inflation table after December 2025. This project uses the new one, `prc_hicp_minr`.
- **Headline numbers.** The DAX measures find the newest date in the selected period, so they update with the data and follow the date filter.

## What the data shows

Data as of 29 December 2026: 6,051 exchange rates from 2 January 2019 and 95 months of inflation from January 2019 to November 2026.

- One pound reached its highest price, 6.02 zloty, in March 2022, just after Russia's full-scale invasion of Ukraine. The euro peaked in the same month at 4.96.
- The dollar peaked later, at 5.04 zloty in autumn 2022, when it cost more than the euro for a while.
- Inflation peaked at 17.2% in February 2023, about a year after the zloty's sharpest fall. By November 2026 it was 3.7%.

## Limitations

- **Two things moving together is not proof that one caused the other.** Energy and food prices also rose sharply in 2022. This dashboard describes what happened and does not explain why.
- **Inflation here is the HICP**, the European measure. It differs slightly from the CPI figure used in Polish news.
- **Rates are NBP average rates**, not the price you would get at a bank or exchange office. There are no rates for weekends and public holidays.

## Run it yourself

1. Install the Python packages: `pip install requests pandas notebook`
2. Run all cells in `01_get_data.ipynb`. No account or API key is needed.
3. Open `dashboard/zloty_dashboard.pbix` in Power BI Desktop.
4. Go to **Transform data**, then **Data source settings**, and point both files to your own folder. Then click **Refresh**.

## Files

- `01_get_data.ipynb`: collects, checks and saves the data
- `dashboard/zloty_dashboard.pbix`: the Power BI report

**Data sources:** [NBP Web API](https://api.nbp.pl/en.html) and [Eurostat, dataset prc_hicp_minr](https://ec.europa.eu/eurostat/databrowser/product/view/prc_hicp_minr)

**Tools:** Python, pandas, requests, REST APIs, Power BI, DAX
