# Task 1 — Iris Flower Classification

## Objective

Classify iris flowers into one of three species (Setosa, Versicolor, Virginica) based on their sepal and petal measurements, and compare two classification models.

## Dataset

- **Source:** `sklearn.datasets.load_iris()` (built into scikit-learn, no download required)
- **Records:** 150
- **Features:** Sepal length, sepal width, petal length, petal width (cm)
- **Target variable:** Species (Setosa, Versicolor, Virginica)

## Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## Methodology

1. Load and inspect the dataset
2. Exploratory data analysis (distributions, pairplots, boxplots)
3. Feature selection discussion
4. Train/test split
5. Train Logistic Regression and K-Nearest Neighbors
6. Evaluate and compare both models
7. Select and justify the best model

## Exploratory Data Analysis

The dataset is clean (no missing values) and perfectly balanced — 50 samples per species. A pairplot, boxplots, and targeted scatter plots (`outputs/figures/`) show that **petal length** and **petal width** separate the three species far more clearly than the sepal measurements: Setosa is fully separable from the other two species on petal features alone, while Versicolor and Virginica overlap slightly. Sepal width is the least discriminative feature.

## Models

- Logistic Regression (scaled via a `Pipeline`)
- K-Nearest Neighbors, k=5 (scaled via a `Pipeline`)

## Evaluation

```text
Accuracy
Precision
Recall
F1-score (macro-averaged)
```

## Results

80/20 stratified train/test split, `random_state=42`:

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Logistic Regression | 0.9333 | 0.9333 | 0.9333 | 0.9333 |
| K-Nearest Neighbors | 0.9333 | 0.9444 | 0.9333 | 0.9327 |

**Best model: Logistic Regression**, selected automatically based on F1-score. Both models classify all Setosa test samples perfectly; the few errors both models make occur between Versicolor and Virginica, consistent with the slight overlap observed during EDA.

## Key Insights

- Dataset is complete and perfectly balanced (50 samples/species, no missing values).
- Petal length and petal width are the most discriminative features; sepal width is the least.
- Setosa is classified with 100% precision and recall by both models.
- Logistic Regression and KNN perform comparably overall; Logistic Regression edges out KNN on F1-score on this test split.

## Conclusion

Both Logistic Regression and KNN perform strongly on this well-separated, balanced dataset, achieving 93.3% accuracy on the held-out test set. Logistic Regression was selected as the best model based on macro F1-score. The exploratory analysis confirmed that petal measurements — not sepal measurements — carry most of the signal for distinguishing iris species.

## How to Run

1. From the repository root, install dependencies: `pip install -r requirements.txt`
2. Launch Jupyter: `jupyter notebook`
3. Open `notebooks/Iris_Flower_Classification.ipynb` and run all cells.

No dataset download is required — the Iris dataset ships with scikit-learn.
