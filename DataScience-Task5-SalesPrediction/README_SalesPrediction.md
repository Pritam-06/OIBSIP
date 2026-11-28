# Sales Prediction Using Python

## Project Overview

This project uses advertising budgets for TV, radio, and newspaper to predict product sales. It uses the classic Advertising dataset and a beginner-friendly Python workflow in Jupyter Notebook.

## Dataset

The dataset file is `Advertising Budget and Sales.csv`, downloaded from Kaggle's **Advertising Sales Dataset**. It contains 200 records and these columns:

- `TV Ad Budget ($)`
- `Radio Ad Budget ($)`
- `Newspaper Ad Budget ($)`
- `Sales ($)`

The CSV also contains an `Unnamed: 0` row-number column, which the notebook removes before analysis.

## Notebook Workflow

The notebook includes:

1. Data loading and a check for missing values
2. Descriptive statistics and a pairplot
3. Scatter plots of sales against each advertising channel
4. A correlation heatmap
5. An 80/20 train/test split
6. Linear Regression as the baseline model
7. Random Forest Regressor as the second model
8. MAE, RMSE, and R² evaluation
9. A residual plot for the Random Forest model

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest Regressor | 0.6203 | 0.7687 | 0.9813 |

On this train/test split, Random Forest had lower MAE and RMSE and a higher R² score than Linear Regression.

## How to Run

1. Keep `SalesPredictionUsingPython.ipynb` and `Advertising Budget and Sales.csv` in the same folder.
2. Install the required libraries if needed:

   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn jupyter
   ```

3. Open the notebook in Jupyter and run the cells from top to bottom.

## Files

- `SalesPredictionUsingPython.ipynb` — project notebook
- `Advertising Budget and Sales.csv` — dataset
- `README.md` — project description and run instructions
