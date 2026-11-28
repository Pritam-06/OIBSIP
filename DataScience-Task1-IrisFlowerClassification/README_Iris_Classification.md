# Iris Flower Classification

## Project Overview

This notebook uses machine learning to classify an Iris flower as Setosa, Versicolor, or Virginica from its sepal and petal measurements. It uses the Iris dataset included with scikit-learn, so no separate dataset download is required.

## Dataset

The notebook loads the dataset with `sklearn.datasets.load_iris()`. It contains 150 flower samples, four measurement features, and a species target. In the notebook, the target is stored as numeric labels: 0, 1, and 2.

The four input features are:

- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

## Notebook Workflow

1. Load the Iris dataset and create a pandas DataFrame.
2. Inspect the data using its shape, data types, null-value counts, and descriptive statistics.
3. Explore feature distributions with a pairplot and box plots.
4. Discuss which features appear most useful for distinguishing species. The notebook notes that petal length and petal width show clear separation, while training uses all four features.
5. Split the data into training and test sets using an 80/20 split.
6. Standardize the features for Logistic Regression and K-Nearest Neighbours.
7. Train and evaluate four classifiers:
   - Logistic Regression
   - K-Nearest Neighbours (KNN)
   - Decision Tree
   - Random Forest
8. Compare the models using accuracy, confusion matrices, and classification reports.

## Results

In the notebook's saved results, all four models achieved 100% accuracy on the selected test split. Logistic Regression is selected as the preferred model because it achieved the same accuracy and is straightforward to interpret. These results describe this particular train/test split.

## Requirements

Install the required Python packages with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Open a terminal in the folder containing the notebook.
2. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

3. Open the Iris classification notebook.
4. Run the cells from top to bottom.

## Files

- `iris_classification(1).ipynb` — the Jupyter Notebook containing the analysis and model training.
- `README_Iris_Classification.md` — project description and run instructions.
