# Task 2 — Unemployment Analysis

## Objective

Analyze unemployment trends across Indian states and regions, with a focus on data storytelling — including a pre-COVID vs post-COVID comparison.

## Dataset

- **Source:** Unemployment in India (public dataset — see "How to Run" for download instructions)
- **Records:** *To be documented once the dataset is loaded*
- **Features:** Region, date, estimated unemployment rate, estimated employment, estimated labour participation rate
- **Target variable:** Not a predictive task — this is an exploratory/time-series analysis project

## Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn

## Methodology

1. Load and clean the dataset
2. Convert date columns and inspect structure
3. Region-wise and month-wise EDA
4. Time-series trend analysis for major states
5. Correlation analysis between unemployment, employment, and labour participation rate
6. Pre-COVID vs post-COVID comparison
7. Summarize insights

## Exploratory Data Analysis

*To be filled in after the EDA section of the notebook is complete.*

## Models

Not applicable — this task is an exploratory/data-storytelling analysis, not a predictive modeling task.

## Evaluation

Not applicable (no predictive model in this task).

## Results

*Key charts and comparison summaries to be added after analysis.*

## Key Insights

*To be filled in after analysis.*

## Conclusion

*To be filled in after analysis.*

## How to Run

1. Download the "Unemployment in India" dataset (e.g. from Kaggle) and place the CSV file(s) into `data/raw/`.
2. From the repository root, install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter: `jupyter notebook`
4. Open `notebooks/Unemployment_Analysis.ipynb` and run all cells.

**Note:** `data/raw/` is excluded from version control via `.gitignore`. Download the dataset separately and place it in that folder before running the notebook.
