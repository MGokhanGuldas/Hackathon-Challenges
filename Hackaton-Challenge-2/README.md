# Hackathon Challenge 2: Outlier Detection and Normalization

I generated 10 million random numbers to see how quickly Python and NumPy could process them. I also wanted to find out how much data I would keep depending on which method I used to detect outliers.

## The dataset

I sampled from a normal distribution with a mean of 50 and a standard deviation of 10. I set the seed to 42 for both NumPy and Python's random module. Each generator produced its own sample. I used the NumPy sample for the rest of the analysis.

## What I did

I calculated the mean, median, and standard deviation with NumPy and Python's statistics module. Then I compared four ways to flag outliers and counted how many values each method removed.

| Method | Values removed |
| --- | ---: |
| Interquartile range (IQR) | 70,033 |
| Z-score | 27,209 |
| Modified Z-score | 4,783 |
| 1st and 99th percentiles | 200,000 |

The percentile method removed one percent from each end by design. I chose IQR because it sets the limits using the middle half of the sample, so extreme values have little influence on the cutoffs. In this run, the limits were about 23.03 and 76.97.

## Results

NumPy generated the sample in 0.15 seconds, compared with 8.60 seconds for Python's random module. Both approaches to calculating summary statistics gave the same results, but NumPy took 0.34 seconds and the statistics module took 17.85 seconds. These timings are from my notebook and may vary on another machine.

After filtering with IQR, I tried Min-Max scaling, Z-score standardization, and robust scaling. I wanted the final values to fall between 0 and 1, so I saved the Min-Max result. The output contains 9,929,967 values.

## How to run it

Open [2.Ödev.ipynb](2.Ödev.ipynb) in Jupyter with Python and NumPy installed. Run the cells in order. The notebook generates its own data and saves the scaled values to `normalize_veriler.npy` in the working directory.
