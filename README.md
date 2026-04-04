# Titanic Survival Analysis
**Vikash Maheshwari**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VikashMaheshwari/Titanic-Survival-Analysis/blob/main/Titanic_Survival_Analysis_Vikash_Maheshwari.ipynb)

---

## About

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the famous **Titanic Survival Dataset**. The goal is to explore the dataset, uncover key patterns, and visualize insights that reveal which types of passengers were more likely to survive.

---

## Dataset

- **Source**: [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic)
- **Files**: `train.csv`, `test.csv`
- **Combined Size**: 1,309 rows × 11 columns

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
A violin plot showing that **survivors paid significantly higher fares** on average, indicating a strong correlation between ticket price and survival.

### 3. 📊 Age Distribution by Passenger Class
Bar charts exploring the age distribution across all passengers and broken down by each passenger class:
- **1st Class median age**: 39 years
- **2nd Class median age**: 29 years
- **3rd Class median age**: 24 years

### 4. 🔍 Missing Value Analysis
Inspection of missing data across features:
- Age: 263 missing values
- Cabin: 1,014 missing values
- Fare: 1 missing value
- Embarked: 2 missing values

---

## Key Findings

| Insight | Finding |
|---|---|
| **Gender Effect** | Female passengers had significantly higher survival rates than male passengers |
| **Class Effect** | 1st class passengers were more likely to survive across all genders |
| **Fare Effect** | Higher-paying passengers had substantially better survival rates |
| **Age Effect** | Older passengers were concentrated in 1st class; younger in 3rd class |

---

## Tools & Libraries

`Python` · `NumPy` · `Pandas` · `Matplotlib` · `Seaborn`

---

## Files in This Repository

| File | Description |
|---|---|
| `Titanic_Survival_Analysis_Vikash_Maheshwari.ipynb` | Main Jupyter notebook with full EDA and visualizations |

---

## Author

**Vikash Maheshwari**
