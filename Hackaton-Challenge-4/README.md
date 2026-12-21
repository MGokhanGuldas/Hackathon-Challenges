# Hackathon Challenge 4: World Bank Economic Indicators

I compared GDP per capita, GDP growth, inflation, and unemployment across six continents. I wanted to see how growth changed between 2010 and 2024 and how GDP per capita related to unemployment in 2024.

## The dataset

I downloaded annual data from the [World Bank Indicators API](https://api.worldbank.org/v2/). After excluding regional and other aggregate series, I had 13,020 observations for 217 countries and economies. I removed 1,166 observations with missing values, leaving 11,854 for analysis.

## What I did

I matched countries and economies to continents and plotted median annual GDP growth for each continent. For 2024, I created a scatter plot of GDP per capita against unemployment and a heatmap of correlations between the four indicators.

## Results

Median GDP growth was negative on all six continents in 2020 and positive on all six in 2024. Africa had the highest median growth rate in 2024 at 4.20%.

| Continent | 2010 | 2020 | 2024 |
| --- | ---: | ---: | ---: |
| Africa | 5.58% | -1.19% | 4.20% |
| Asia | 6.46% | -3.61% | 4.02% |
| Europe | 2.00% | -3.87% | 2.01% |
| North America | 1.20% | -8.79% | 3.09% |
| Oceania | 1.43% | -3.03% | 3.15% |
| South America | 5.51% | -8.30% | 3.07% |

Each country or economy with available data counts equally in its continent's median.

## How to run it

Open [4.Ödev.ipynb](4.Ödev.ipynb) in Jupyter with Requests, pandas, country_converter, Matplotlib, and seaborn installed. Run the cells in order with an internet connection. The final cell saves three charts and six CSV files in the `Çıktılar` folder. World Bank revisions may change the results.
