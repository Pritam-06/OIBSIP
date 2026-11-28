# Car Price Prediction with Machine Learning

## Project Overview

This project predicts the selling price of a used car using details such as its year, kilometres driven, fuel type, seller type, transmission, and owner history. It uses the Vehicle Dataset from CarDekho and a beginner-friendly workflow in Python.

## Dataset

The notebook loads `Car_data.csv`. The dataset includes:

- Car name and year
- Selling price
- Kilometres driven
- Fuel type
- Seller type
- Transmission
- Owner history

After removing missing and duplicate rows, the notebook contains **3,577 rows**.

## Notebook Workflow

1. Load and clean the data, including standardizing categorical text
2. Calculate car age using 2026 and extract the brand from the car name
3. Explore selling price with a histogram, fuel-type box plot, and car-age scatter plot
4. One-hot encode the categorical features; omit the car name because it has many distinct values
5. Create a feature correlation heatmap
6. Split the data into training and testing sets (80/20)
7. Train Linear Regression and Random Forest Regressor models
8. Evaluate both models using MAE, RMSE, and R²
9. Plot the top 10 Random Forest feature importance scores

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 185,413.77 | 380,273.35 | 0.5511 |
| Random Forest Regressor | 159,293.67 | 365,093.63 | 0.5862 |

On this train/test split, Random Forest performed better, with lower MAE and RMSE and a higher R² score.

## How to Run

1. Keep `CPP(1).ipynb` and `Car_data.csv` in the same folder.
2. Install the required libraries if needed:

   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn jupyter
   ```

3. Open the notebook in Jupyter and run the cells from top to bottom.

## Files

- `CPP(1).ipynb` — project notebook
- `Car_data.csv` — dataset
- `README_Car_Price_Prediction.md` — project description and run instructions
