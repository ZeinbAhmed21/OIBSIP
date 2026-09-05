# Task 5 — Sales Prediction

## Objective

Predict product sales based on advertising spend across TV, Radio, and Newspaper channels, and identify which channel has the strongest impact on sales.

## Dataset

- **Source:** Advertising.csv (public dataset — see "How to Run" for download instructions)
- **Records:** *To be documented once the dataset is loaded*
- **Features:** TV, Radio, Newspaper advertising spend
- **Target variable:** Sales

## Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## Methodology

1. Load and inspect the dataset
2. Exploratory data analysis (pairplot, scatter plots, correlation heatmap)
3. Train/test split
4. Train a Linear Regression baseline and a second regression model
5. Evaluate and compare both models
6. Residual analysis
7. Identify the advertising channel with the strongest impact on sales

## Exploratory Data Analysis

*To be filled in after the EDA section of the notebook is complete.*

## Models

- Linear Regression (baseline)
- Second regression model (e.g. Random Forest Regressor)

## Evaluation

```text
MAE
RMSE
R²
```

## Results

*Model comparison table to be added after evaluation.*

## Key Insights

*To be filled in after analysis.*

## Conclusion

*To be filled in after analysis.*

## How to Run

1. Download the "Advertising.csv" dataset (e.g. from Kaggle) and place it into `data/raw/`.
2. From the repository root, install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter: `jupyter notebook`
4. Open `notebooks/Sales_Prediction.ipynb` and run all cells.

**Note:** `data/raw/` is excluded from version control via `.gitignore`. Download the dataset separately and place it in that folder before running the notebook.
