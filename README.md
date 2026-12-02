# 💚 Oasis Infobyte — Data Science Internship

<p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&labelColor=2b2b2b&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&labelColor=2b2b2b&logo=jupyter&logoColor=white" alt="Jupyter">
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&labelColor=2b2b2b&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&labelColor=2b2b2b&logo=scikitlearn&logoColor=white" alt="scikit--learn"></p>

## 📊 Data Science Internship Projects

Welcome to my **Data Science Internship Portfolio** at **Oasis Infobyte**.

This repository contains five end-to-end Data Science and Machine Learning projects covering:

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Data Visualization
- Classification
- Regression
- Natural Language Processing (NLP)
- Model Evaluation
- Feature Engineering
- Business Insights
- Machine Learning

---

# 👩‍💻 About Me

**Zeinab Ahmed**

Computer Science Student | Data Science & Machine Learning Enthusiast

I am passionate about transforming raw data into meaningful insights and building machine learning solutions for real-world problems.

### 🔗 Connect With Me

- 💼 LinkedIn: [Zeinab Ahmed](https://www.linkedin.com/in/zeinab-ahmed-343019357/)
- 🐙 GitHub: [ZeinbAhmed21](https://github.com/ZeinbAhmed21)

---

# 🎯 Internship Objective

The goal of this internship is to gain practical experience in:

- Data Analysis
- Exploratory Data Analysis
- Data Visualization
- Machine Learning
- Natural Language Processing
- Predictive Modeling
- Model Evaluation
- Data Storytelling
- Business-oriented Data Science

---

# 🛠️ Technologies & Tools

### Programming
- Python

### Data Analysis
- Pandas
- NumPy

### Data Visualization
- Matplotlib
- Seaborn

### Machine Learning
- Scikit-learn

### Natural Language Processing
- NLTK
- Regular Expressions
- TF-IDF

### Development
- Jupyter Notebook
- Google Colab

### Version Control
- Git
- GitHub

---

# 📁 Repository Structure

```text
OIBSIP/
│
├── Task-1-Iris-Flower-Classification/
│   ├── Iris_Flower_Classification.ipynb
│   ├── README.md
│   └── outputs/
│
├── Task-2-Unemployment-Analysis/
│   ├── Unemployment_Analysis.ipynb
│   ├── README.md
│   └── outputs/
│
├── Task-3-Car-Price-Prediction/
│   ├── Car_Price_Prediction.ipynb
│   ├── README.md
│   └── outputs/
│
├── Task-4-Email-Spam-Detection/
│   ├── Email_Spam_Detection.ipynb
│   ├── README.md
│   └── outputs/
│
├── Task-5-Sales-Prediction/
│   ├── Sales_Prediction.ipynb
│   ├── README.md
│   └── outputs/
│
└── README.md
```

---

# 🌸 TASK 1 — Iris Flower Classification

## 🎯 Objective

Build a Machine Learning classification model capable of identifying the species of an iris flower based on its physical measurements.

The model classifies flowers into:

- 🌸 Setosa
- 🌺 Versicolor
- 🌼 Virginica

## 📊 Dataset

The Iris dataset is provided directly through `sklearn.datasets.load_iris()`.

No external download is required.

### Features
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target
- Iris Species

## 🔍 Exploratory Data Analysis

The project includes:

- Dataset shape
- Data types
- Missing value analysis
- Descriptive statistics
- Feature distributions
- Species distribution
- Feature relationships

## 📈 Visualizations

- Pairplot / Scatter Matrix
- Feature distributions
- Boxplots
- Species comparisons
- Feature relationship visualizations

## 🤖 Machine Learning Models

At least two classification algorithms are implemented, such as:

- Logistic Regression
- K-Nearest Neighbours
- Decision Tree
- Random Forest

## 📏 Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## 🏆 Model Selection

The best-performing model is selected based on its actual performance on unseen test data.

---

# 🇮🇳 TASK 2 — Unemployment Analysis with Python

## 🎯 Objective

Analyze unemployment trends in India and investigate regional and temporal patterns, with particular attention to the impact of the COVID-19 pandemic.

## 📊 Dataset

The project uses an unemployment dataset containing information about unemployment rates across Indian regions over time.

Important variables include:

- Region
- Date
- Unemployment Rate
- Employment Rate
- Labour Participation Rate

## 🔍 Exploratory Data Analysis

The analysis includes:

- Dataset shape
- Data types
- Missing values
- Data type conversion
- Region-wise averages
- Monthly trends
- COVID-19 period analysis

## 📈 Visualizations

- Time-series unemployment trends
- Top 10 regions by average unemployment
- Correlation heatmap
- Pre-COVID vs Post-COVID comparison
- Regional comparisons

## 💡 Key Questions

- Which regions experienced the highest unemployment?
- How did unemployment change over time?
- What happened during the COVID-19 period?
- How are unemployment and employment related?
- How does labour participation relate to unemployment?

All findings are based on the actual dataset.

---

# 🚗 TASK 3 — Car Price Prediction

## 🎯 Objective

Build Machine Learning regression models capable of predicting the selling price of used cars based on their characteristics.

## 📊 Dataset

The project uses a used-car dataset containing information such as:

- Car Name
- Year
- Selling Price
- Present Price
- Kilometers Driven
- Fuel Type
- Seller Type
- Transmission
- Owner

## 🧹 Data Cleaning

The project performs:

- Missing value checking
- Duplicate removal
- Categorical value cleaning
- Data type validation
- Inconsistent category handling
- Outlier investigation

## ⚙️ Feature Engineering

### Car Age
Car age is calculated from the year of manufacture.

### Brand
The car brand is extracted from the car name.

## 🔍 Exploratory Data Analysis

The project analyzes:

- Selling price distribution
- Price vs Fuel Type
- Price vs Car Age
- Mileage relationships
- Feature correlations

## 📊 Visualizations

- Selling Price Distribution
- Boxplots
- Scatter Plots
- Correlation Heatmap
- Feature Importance

## 🔤 Encoding

Categorical variables are transformed using appropriate encoding techniques such as:

- One-Hot Encoding
- Label Encoding where appropriate

## 🤖 Machine Learning Models

At least two regression models are trained, such as:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## 📏 Evaluation Metrics

- MAE
- RMSE
- R² Score

## 🏆 Best Model

The best model is selected based on actual test-set performance.

---

# 📧 TASK 4 — Email Spam Detection

## 🎯 Objective

Build an NLP-based binary classification system that distinguishes between:

- 📩 Ham — legitimate messages
- 🚨 Spam — unwanted messages

## 📊 Dataset

The project uses a classic SMS Spam Collection dataset containing labeled text messages classified as spam or ham.

## 🧹 Text Preprocessing

The pipeline includes:

- Lowercase conversion
- Punctuation removal
- Text normalization
- Stopword removal
- Optional stemming / lemmatization

## 🧠 TF-IDF Feature Extraction

TF-IDF transforms text into numerical features by considering both word frequency within a document and how common the word is across the dataset.

## 🤖 Machine Learning Models

At least two classifiers are implemented:

### Model 1
Multinomial Naive Bayes

### Model 2
One alternative classifier such as:

- Logistic Regression
- Support Vector Machine

## 📏 Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🚨 Why Recall Matters

Recall is particularly important because failing to identify spam allows unwanted content to reach the user.

At the same time, precision matters because incorrectly marking legitimate messages as spam can cause important communications to be missed.

Therefore, the balance between Precision, Recall, and F1-Score is considered.

## ☁️ Optional NLP Visualization

- Spam WordCloud
- Ham WordCloud
- Word frequency analysis

---

# 📈 TASK 5 — Sales Prediction Using Python

## 🎯 Objective

Build regression models that predict product sales based on advertising expenditure across:

- 📺 TV
- 📻 Radio
- 📰 Newspaper

The target variable is:

- 💰 Sales

## 📊 Dataset

The project uses the classic `Advertising.csv` dataset.

## 🔍 Exploratory Data Analysis

The notebook performs:

- Dataset inspection
- Shape analysis
- Data type checking
- Missing value checking
- Duplicate checking
- Descriptive statistics
- Distribution analysis

## 📈 Advertising Analysis

The relationships between:

- TV vs Sales
- Radio vs Sales
- Newspaper vs Sales

are investigated using scatter plots and trend analysis.

## 🟢 Correlation Analysis

A correlation matrix and green-themed heatmap are created to investigate relationships between:

- TV
- Radio
- Newspaper
- Sales

## 📊 Visualizations

The project includes:

- Sales Distribution
- Advertising Spend Distribution
- TV vs Sales
- Radio vs Sales
- Newspaper vs Sales
- Correlation Heatmap
- Advertising Budget Comparison
- Actual vs Predicted Sales
- Residual Analysis
- Feature Importance / Coefficients
- Model Comparison
- Circular / Donut visuals where meaningful

## ✂️ Train/Test Split

The dataset is divided into:

- 80% Training Data
- 20% Testing Data

A fixed random state is used for reproducibility.

## 🤖 Machine Learning Models

### Model 1 — Linear Regression
Used as the baseline regression model.

### Model 2 — Random Forest Regressor
Used as a nonlinear comparison model.

## 📏 Model Evaluation

Models are evaluated using:

- MAE
- MSE
- RMSE
- R² Score

## 🎯 Actual vs Predicted

Actual Sales values are compared with model predictions to assess predictive performance.

## 📉 Residual Analysis

Residuals are analyzed to identify:

- Prediction errors
- Outliers
- Systematic patterns
- Potential heteroscedasticity

## 🧠 Feature Interpretation

The project analyzes:

- Linear Regression coefficients
- Random Forest feature importance

These are interpreted as predictive relationships rather than causal effects.

## 💼 Business Insights

The final analysis investigates:

- Which advertising channel has the strongest relationship with Sales?
- How accurately can Sales be predicted?
- Which model performs best?
- How can predictive analytics support advertising planning?

---

# 🏆 Overall Skills Demonstrated

## 📊 Data Analysis
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis
- Statistical Summaries

## 📈 Data Visualization
- Matplotlib
- Seaborn
- Scatter Plots
- Bar Charts
- Boxplots
- Heatmaps
- Time-Series Charts
- Donut / Circular Visualizations

## 🤖 Machine Learning
- Classification
- Regression
- Model Training
- Train/Test Splitting
- Feature Selection
- Feature Engineering

## 📏 Model Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- MAE
- MSE
- RMSE
- R²
- Confusion Matrix

## 🧠 NLP
- Text Cleaning
- Stopword Removal
- TF-IDF
- Naive Bayes
- Text Classification

## 💼 Business Analytics
- Trend Identification
- Predictive Analytics
- Business Insights
- Data-Driven Recommendations

---

# 📌 Project Workflow

```text
Raw Dataset
      ↓
Data Understanding
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Data Visualization
      ↓
Feature Engineering
      ↓
Feature Selection
      ↓
Train / Test Split
      ↓
Model Building
      ↓
Model Evaluation
      ↓
Model Comparison
      ↓
Business / Analytical Insights
      ↓
Final Conclusion
```

---

# 📂 Task Completion

| Task | Project | Category | Status |
|------|---------|----------|--------|
| 01 | Iris Flower Classification | Classification | 🔄 In Progress |
| 02 | Unemployment Analysis | EDA / Data Analysis | 🔄 In Progress |
| 03 | Car Price Prediction | Regression | 🔄 In Progress |
| 04 | Email Spam Detection | NLP / Classification | 🔄 In Progress |
| 05 | Sales Prediction | Regression | 🔄 In Progress |

> **Note:** Update each status to `✅ Completed` only after the corresponding task has been fully completed and submitted.

---

# 🌱 Key Learning Outcomes

Through these projects, I gained practical experience in taking Data Science projects from raw data to final insights.

I practiced how to:

- Understand real-world datasets
- Identify and handle data-quality issues
- Perform structured EDA
- Create meaningful visualizations
- Build classification models
- Build regression models
- Work with text data
- Evaluate machine learning models
- Compare different algorithms
- Interpret model results
- Communicate technical findings in business language

---

# 🚀 Future Improvements

Potential improvements include:

- Hyperparameter tuning
- Cross-validation
- Advanced feature engineering
- Ensemble learning
- Advanced NLP techniques
- Model deployment
- Interactive dashboards
- Streamlit applications
- API integration
- Automated ML pipelines
- Larger and more diverse datasets

---

# 🏁 Final Note

These projects represent my practical journey through **Data Science, Machine Learning, Data Visualization, and NLP**.

Each project focuses on a different real-world problem and follows a structured workflow from **data preparation to model evaluation and analytical insights**.

The objective is not only to build models, but also to understand the data, communicate findings clearly, and connect technical results with practical decision-making.

---

## 💚 Thank You

Thank you for visiting my Data Science Internship Portfolio.

⭐ Feel free to explore the individual task folders and notebooks.

**Built with Python 🐍 | Data 📊 | Machine Learning 🤖 | Curiosity 💚**
