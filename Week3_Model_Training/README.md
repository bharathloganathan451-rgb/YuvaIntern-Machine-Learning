# Week 3 – Train Two Models: Titanic Survival Prediction Using Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb)

## Project Overview
This module implements **Week 3 – Train Two Models** (*Titanic Survival Prediction Using Machine Learning*) for the **Yuva Intern Machine Learning Winter Internship**. Continuing directly from Week 1's Exploratory Data Analysis and Week 2's preprocessing pipeline, this project trains, evaluates, and compares **Logistic Regression** and **Random Forest Classifier** on the **Titanic Passenger Dataset**.

---

## Internship Information
- **Student Name:** Bharath Loganathan
- **Organization:** Yuva Intern
- **Program:** Machine Learning Winter Internship
- **Week & Assignment:** Week 3 – Train Two Models
- **Project Title:** Titanic Survival Prediction Using Machine Learning

---

## Dataset Details & ML Problem
- **Source:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
- **Dimensions:** `891 rows × 12 columns`
- **Problem Type:** Supervised **Binary Classification** (`Survived`: `0` = Did Not Survive, `1` = Survived; `38.38%` overall survival)
- **Selected Features (from Week 2):** `Pclass`, `Sex`, `Age`, `SibSp`, `Fare`
- **Data Split & Leakage Prevention:** Stratified `80/20` split (`712` training rows, `179` unseen testing rows; `random_state=42`) performed **before** fitting the `ColumnTransformer` (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`). Both models use the exact same preprocessed splits.

---

## Models Implemented

### 1. Logistic Regression
- **Class:** `sklearn.linear_model.LogisticRegression(max_iter=1000, random_state=42)`
- **How It Works:** Computes a weighted linear combination of inputs and applies the sigmoid function to output a probability between `0` and `1` for binary classification (`>= 0.5` -> Survived).
- **Strengths & Limitations:** Fast, interpretable linear baseline with strong precision, though constrained to a linear decision boundary.

### 2. Random Forest Classifier
- **Class:** `sklearn.ensemble.RandomForestClassifier(n_estimators=100, random_state=42, class_weight="balanced")`
- **How It Works:** Builds 100 independent decision trees using bootstrap sampling and random feature subsets, combining tree votes via majority voting.
- **Strengths & Limitations:** Captures non-linear feature interactions and handles imbalanced classes well via `class_weight="balanced"`, at the cost of lower linear interpretability.

---

## Evaluation Metrics & Model Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
| :--- | :---: | :---: |
| **Accuracy** | `0.7989` (79.89%) | **`0.8156` (81.56%)** |
| **Precision (`Survived = 1`)** | **`0.7797` (77.97%)** | `0.7647` (76.47%) |
| **Recall (`Survived = 1`)** | `0.6667` (66.67%) | **`0.7536` (75.36%)** |
| **F1 Score (`Survived = 1`)** | `0.7188` (71.88%) | **`0.7591` (75.91%)** |

- **Trade-off Analysis:** Logistic Regression achieved slightly higher **Precision** (`0.7797` vs. `0.7647`, 13 false positives vs. 16), while Random Forest achieved higher **Accuracy** (`81.56%`), substantially higher **Recall** (`75.36%` vs. `66.67%`, identifying 52 vs. 46 survivors), and higher **F1 Score** (`0.7591` vs. `0.7188`).
- **Selected Better Model:** **Random Forest Classifier**, due to superior overall balance across Accuracy, Recall, and F1 Score on the unseen test set.

---

## Feature Importance (Random Forest)
1. `Fare`: `0.3144` (31.44%)
2. `Age`: `0.2811` (28.11%)
3. `Sex_male`: `0.1417` (14.17%)
4. `Sex_female`: `0.1299` (12.99%) *(Combined `Sex`: 27.16%)*
5. `Pclass_3`: `0.0470` (4.70%)
6. `SibSp`: `0.0446` (4.46%)
7. `Pclass_1`: `0.0276` (2.76%)
8. `Pclass_2`: `0.0138` (1.38%)

*(Note: Model-based Gini feature importance measures predictive split utility inside the forest and does not prove causal relationships.)*

---

## Technologies Used
- **Python 3**
- **Google Colab & Jupyter Notebook**
- **Pandas & NumPy**
- **Scikit-learn** (`LogisticRegression`, `RandomForestClassifier`, `ColumnTransformer`, `Pipeline`, metrics)
- **Matplotlib & Seaborn**

---

## Notebook Link
- **GitHub Notebook:** [Week3_Titanic_Survival_Prediction_Two_Models.ipynb](notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb)
- **Google Colab:** https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb

---

## Visualizations

### 1. Logistic Regression Confusion Matrix
![Logistic Regression Confusion Matrix](visualizations/logistic_regression_confusion_matrix.png)

### 2. Random Forest Confusion Matrix
![Random Forest Confusion Matrix](visualizations/random_forest_confusion_matrix.png)

### 3. Model Accuracy Comparison
![Accuracy Comparison](visualizations/accuracy_comparison.png)

### 4. Precision, Recall, and F1 Score Comparison
![Metrics Comparison](visualizations/metrics_comparison.png)

### 5. Random Forest Feature Importance
![Feature Importance](visualizations/feature_importance.png)

---

## Key Findings
1. **Random Forest Outperformed Overall:** Achieved **81.56% accuracy** and **0.7591 F1 score** vs. Logistic Regression's **79.89% accuracy** and **0.7188 F1 score**.
2. **Recall Improvement:** Random Forest reduced false negatives from `23` to `17` (+8.70 percentage points in recall), while Logistic Regression maintained a slight precision edge (`77.97%` vs. `76.47%`).
3. **Key Predictive Signals:** `Fare`, `Age`, and `Sex` contributed over 86% of Random Forest Gini split importance.
