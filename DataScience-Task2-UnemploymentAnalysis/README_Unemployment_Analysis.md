# Unemployment Analysis with Python

## Project Overview

This project explores unemployment trends across Indian regions using Python, pandas, Matplotlib, and Seaborn. It compares regional and monthly averages, follows selected regions over time, and compares average unemployment rates before and from March 2020 onward.

## Dataset

The notebook loads `Unemployment in India.csv`, the Kaggle dataset titled **Unemployment in India**. Its columns include region, date, frequency, estimated unemployment rate, estimated employment, labour participation rate, and area.

The notebook reports 768 rows and identifies 28 missing values in each column. It trims whitespace from column names and converts `Date` to a date format.

## Notebook Analysis

The notebook includes:

- Average unemployment rate by region, with a bar chart
- Average unemployment rate by month, with a line chart
- A time-series line chart for Maharashtra, Delhi, and Karnataka
- A bar chart of the 10 regions with the highest average unemployment rates
- A correlation heatmap for unemployment, employment, and labour participation rates
- A comparison of mean unemployment rates before March 2020 and from March 2020 onward
- Markdown observations below the charts

## Results Reported in the Notebook

- Tripura has the highest regional average unemployment rate; Meghalaya has the lowest.
- April has the highest monthly average in the notebook output (about 23.64%); July has the lowest (about 9.03%).
- The pre-March 2020 mean unemployment rate is about 9.51%.
- The mean from March 2020 onward is about 17.77%.

## How to Run

1. Keep `UA(3).ipynb` and `Unemployment in India.csv` in the same folder.
2. Install the required libraries if needed:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Open the notebook in Jupyter and run the cells from top to bottom.

## Files

- `UA(3).ipynb` — analysis notebook
- `Unemployment in India.csv` — dataset
- `README_Unemployment_Analysis.md` — project description and run instructions
