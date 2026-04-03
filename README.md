# Titanic Survival Analysis
**Vikash Maheshwari**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VikashMaheshwari/Titanic-Survival-Analysis/blob/main/Titanic_Survival_Analysis_Vikash_Maheshwari.ipynb)

---

## About

This project performs a comprehensive **Exploratory Data Analysis (EDA) and Machine Learning** analysis on the famous **Titanic Survival Dataset**. The goal is to explore the dataset, uncover key patterns and insights that determined passenger survival, and build predictive models for survival classification.

---

## Dataset

- **Source**: [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic)
- **Files**: `train.csv`, `test.csv`
- **Target Variable**: `Survived` (0 = Did not survive, 1 = Survived)

### Key Features

| Feature | Description |
|---|---|
| `Pclass` | Passenger class (1st, 2nd, 3rd) |
| `Sex` | Gender of passenger |
| `Age` | Age in years |
| `SibSp` | # of siblings/spouses aboard |
| `Parch` | # of parents/children aboard |
| `Fare` | Passenger fare |
| `Embarked` | Port of embarkation (C, Q, S) |

---

## Analysis & Visualizations

### 1. 🎯 Survival Rate by Class and Gender
A grouped bar chart revealing that **female passengers** in **1st class** had the highest survival rate, while **male passengers** in **3rd class** had the lowest.

### 2. 🎻 Fare Distribution: Survivors vs Non-Survivors
A violin plot showing that **survivors paid significantly higher fares** on average, indicating a strong correlation between wealth (ticket price) and survival.

### 3. 📊 Additional EDA Visualizations
The notebook includes multiple visualization types:
- Bar charts for categorical survival analysis
- Violin plots for continuous variable distributions
- Heatmaps for feature correlation
- Distribution plots for age analysis by survival status

---

## Key Findings

| Insight | Finding |
|---|---|
| **Gender Effect** | Women had ~74% survival rate vs ~19% for men |
| **Class Effect** | 1st class passengers were 2-3x more likely to survive |
| **Fare Effect** | Higher-paying passengers had significantly better survival rates |
| **Age Effect** | Children had higher survival rates (Women & Children First) |
| **Embarkation** | Port of embarkation correlated with passenger class distribution |

---

## Machine Learning Models

The notebook implements and evaluates multiple classification models including:

- **Logistic Regression** — Baseline classifier
- **Random Forest Classifier** — Ensemble method for improved accuracy
- **Support Vector Machine (SVM)** — Kernel-based classification
- **K-Nearest Neighbors (KNN)** — Distance-based classification
- **Gradient Boosting** — Advanced ensemble technique

---

## Tools & Libraries

`Python` · `NumPy` · `Pandas` · `Matplotlib` · `Seaborn` · `Scikit-learn`

---

## Files in This Repository

| File | Description |
|---|---|
| `Titanic_Survival_Analysis_Vikash_Maheshwari.ipynb` | Main Jupyter notebook with full EDA and ML models |
| `Titanic_Survival_Analysis_Vikash_Maheshwari.pdf` | PDF report of the analysis |

---

## Author

**Vikash Maheshwari**
