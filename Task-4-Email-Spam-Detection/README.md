# Task 4 — Email Spam Detection

## Objective

Classify SMS/email messages as spam or ham (legitimate) using text preprocessing and TF-IDF vectorization, and compare two classification models.

## Dataset

- **Source:** SMS Spam Collection (UCI / Kaggle — see "How to Run" for download instructions)
- **Records:** *To be documented once the dataset is loaded*
- **Features:** Raw message text (transformed into TF-IDF features)
- **Target variable:** Label (spam / ham)

## Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- NLTK
- WordCloud (optional)

## Methodology

1. Load the dataset and inspect class distribution
2. Text cleaning (lowercasing, punctuation removal, stopword removal, optional stemming/lemmatization)
3. Train/test split performed **before** vectorization to avoid data leakage
4. TF-IDF vectorization within a scikit-learn Pipeline
5. Train Multinomial Naive Bayes and a second classifier (Logistic Regression or SVM)
6. Evaluate and compare both models
7. Discuss the importance of recall in spam detection

## Exploratory Data Analysis

*To be filled in after the EDA section of the notebook is complete.*

## Models

- Multinomial Naive Bayes
- Logistic Regression or SVM

## Evaluation

```text
Accuracy
Precision
Recall
F1-score
```

## Results

*Model comparison table to be added after evaluation.*

## Key Insights

*To be filled in after analysis.*

## Conclusion

*To be filled in after analysis.*

## How to Run

1. Download the "SMS Spam Collection" dataset (e.g. from UCI or Kaggle) and place the CSV/TSV file into `data/raw/`.
2. From the repository root, install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter: `jupyter notebook`
4. Open `notebooks/Email_Spam_Detection.ipynb` and run all cells.

**Note:** `data/raw/` is excluded from version control via `.gitignore`. Download the dataset separately and place it in that folder before running the notebook.
