# Hackathon Challenge 3: COVID-19 Data Analysis

I compared reported COVID-19 cases and deaths across countries and territories. I wanted to see how the rankings changed when I accounted for population size.

## The dataset

I used daily WHO records from January 4, 2020 through October 18, 2026. I matched country codes with the World Bank's 2025 population estimates to calculate cases and deaths per 100,000 people.

## What I did

Pandas initially treated Namibia's country code, `NA`, as a missing value. I adjusted the CSV import settings to preserve the code for all 2,480 records from Namibia.

I checked for duplicate records and negative counts, summarized the data by country, and plotted the rankings. I also created weekly and monthly pivot tables for cases and deaths.

## Results

| Data check | Count |
| --- | ---: |
| Duplicate country and date pairs | 0 |
| Negative daily case counts | 46 |
| Negative daily death counts | 30 |
| Countries or territories without a population match | 26 |

I found no negative cumulative counts. The missing population estimates limit which countries and territories I can compare per 100,000 people. The weekly table covers 355 weeks and the monthly table covers 82 months.

## How to run it

Open [3.Ödev.ipynb](3.Ödev.ipynb) in Jupyter with pandas, Matplotlib, and Requests installed. Place `WHO-COVID-19-global-daily-data.csv` in the notebook's working directory. The CSV is available from the [WHO COVID-19 data dashboard](https://data.who.int/dashboards/covid19/data).

Run `import requests` in a new cell first, then run the notebook in order. The population lookup requires an internet connection. Newer WHO data may give different results.
