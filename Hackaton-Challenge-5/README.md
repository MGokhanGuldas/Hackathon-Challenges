# Hackathon Challenge 5: Texas Housing Price Prediction

I trained two regression models to predict median home sale prices in Texas. I wanted to see which model made smaller errors and which features it relied on most.

## The dataset

I used the [Texas Housing dataset](https://ggplot2.tidyverse.org/reference/txhousing.html) from ggplot2. It has 8,602 monthly records for 46 cities and areas from 2000 to 2015. I removed 1,476 records with missing values in the columns I needed, leaving 7,126 for the models.

## What I did

I used city, year, month, number of sales, active listings, and inventory to predict the median sale price. I left out total sales volume because it already contains price information. After one-hot encoding the cities, I had 51 features.

I split the data into 5,700 training records and 1,426 test records. Then I trained Linear Regression and Random Forest on the same split and ran 5-fold cross-validation on the training data.

## Results

Random Forest had the lower error on both the test set and in cross-validation.

| Model | Test RMSE | Test R² | Cross-validation RMSE |
| --- | ---: | ---: | ---: |
| Linear Regression | $13,413 | 0.872 | $13,523 |
| Random Forest | $11,355 | 0.908 | $10,131 |

The most important individual features in the Random Forest were sales (0.318), year (0.232), and inventory (0.104). The city columns added up to 0.284. These scores show what the model used for its predictions, not what causes prices to change.

## How to run it

Open [5.Ödev.ipynb](5.Ödev.ipynb) in Jupyter or Google Colab with pandas, Matplotlib, and scikit-learn installed. Run the cells in order. The notebook looks for `texas_housing.csv` in its working directory and downloads the data if the file is missing, which requires an internet connection.
