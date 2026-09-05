# Task 3 — Car Price Prediction

## Objective

Predict the selling price of used cars based on attributes such as age, fuel type, transmission, and brand, and compare two regression models.

## Dataset

- **Source:** Vehicle Dataset from CarDekho (public dataset — see "How to Run" for download instructions)
- **Records:** *To be documented once the dataset is loaded*
- **Features:** Car name, year, present price, kms driven, fuel type, seller type, transmission, owner (plus engineered features: car age, brand)
- **Target variable:** Selling price

## Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## Methodology

1. Load, inspect, and clean the dataset
2. Feature engineering (car age, brand extraction)
3. Exploratory data analysis
4. Encode categorical variables
5. Train/test split
6. Train Linear Regression and Random Forest Regressor
7. Evaluate and compare both models
8. Feature importance analysis

## Exploratory Data Analysis

*To be filled in after the EDA section of the notebook is complete.*

## Models

- Linear Regression
- Random Forest Regressor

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

1. Download the "Vehicle Dataset from CarDekho" (e.g. from Kaggle) and place the CSV file into `data/raw/`.
2. From the repository root, install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter: `jupyter notebook`
4. Open `notebooks/Car_Price_Prediction.ipynb` and run all cells.

**Note:** `data/raw/` is excluded from version control via `.gitignore`. Download the dataset separately and place it in that folder before running the notebook.
