# Week 4 – Improve and Present: Titanic Survival Prediction Using Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week4_Model_Improvement/notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb)

## Project Overview
This final-week module completes the **Yuva Intern Machine Learning Winter Internship** by reproducing the Week 3 baseline model (**Random Forest Classifier**), running two independent improvement experiments (**GridSearchCV hyperparameter tuning** and **`FamilySize` feature engineering**) plus an optional combined configuration, performing Gini and permutation feature importance analysis, and delivering both a technical report and a one-page non-technical manager summary.

---

## Internship Information
- **Student Name:** Bharath Loganathan
- **Organization:** Yuva Intern
- **Program:** Machine Learning Winter Internship
- **Week & Assignment:** Week 4 – Improve and Present (Final Week)
- **Project Title:** Titanic Survival Prediction Using Machine Learning

---

## Dataset & Baseline Model
- **Dataset Source:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv (`891 rows × 12 columns`)
- **Target Variable:** `Survived` (`0` = Did Not Survive, `1` = Survived)
- **Week 3 Best Model (Baseline):** `RandomForestClassifier(n_estimators=100, random_state=42, class_weight="balanced")` with `['Pclass', 'Sex', 'Age', 'SibSp', 'Fare']` on a stratified `80/20` split (`712` train, `179` test) inside a `ColumnTransformer` preprocessing pipeline.
- **Reproduced Baseline Metrics:** Accuracy **`0.8156`**, Precision **`0.7647`**, Recall **`0.7536`**, F1 Score **`0.7591`**.

---

## Improvement Experiments (Leakage-Free)

### 1. Improvement Method 1 — `GridSearchCV` Hyperparameter Tuning
- **Setup:** 5-fold cross-validation (`scoring="f1"`) on training data only across 144 combinations (`n_estimators`, `max_depth`, `min_samples_split`, `min_samples_leaf`, `max_features`).
- **Best Parameters:** `max_depth=8`, `max_features='sqrt'`, `min_samples_leaf=4`, `min_samples_split=10`, `n_estimators=100` (5-fold CV F1: **`0.7723`**).
- **Untouched Test Outcome:** Accuracy `0.7877`, Precision `0.7183`, Recall `0.7391`, F1 `0.7286` (stronger regularization underfit this small 179-row test split).

### 2. Improvement Method 2 — `FamilySize` Feature Engineering (Independent Experiment)
- **Engineered Feature:** `FamilySize = SibSp + Parch + 1` (retained original 5 features, added `FamilySize` as 6th feature, updated pipeline).
- **Untouched Test Outcome:** Accuracy **`0.8212`** (`+0.0056`), Precision **`0.7681`** (`+0.0034`), Recall **`0.7681`** (`+0.0145`), F1 Score **`0.7681`** (`+0.0090`) — improving across **every metric**.

### 3. Optional Combined Improvement (`GridSearchCV` + `FamilySize`)
- **Best CV Parameters:** `max_depth=5`, `max_features=None`, `min_samples_leaf=4`, `min_samples_split=10`, `n_estimators=100` (CV F1: `0.7675`).
- **Untouched Test Outcome:** Accuracy `0.7654`, Precision `0.6849`, Recall `0.7246`, F1 `0.7042`.

---

## Before-and-After Performance Comparison

| Model Configuration | Accuracy | Precision | Recall | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| **Baseline Model (Week 3 RF)** | `0.8156` | `0.7647` | `0.7536` | `0.7591` |
| **GridSearchCV Tuned Model** | `0.7877` (-0.0279) | `0.7183` (-0.0464) | `0.7391` (-0.0145) | `0.7286` (-0.0305) |
| **Model with FamilySize (Final Selected)** | **`0.8212`** (+0.0056) | **`0.7681`** (+0.0034) | **`0.7681`** (+0.0145) | **`0.7681`** (+0.0090) |
| **Combined Improved Model (Optional)** | `0.7654` (-0.0503) | `0.6849` (-0.0798) | `0.7246` (-0.0290) | `0.7042` (-0.0549) |

**Final Model Selection:** **`Model with FamilySize`** is selected as the best-performing configuration across all four test evaluation metrics.

---

## Feature Importance (`Model with FamilySize`)
- **Gini Importance (Top Transformed Features):** `Fare` (`0.2806`), `Age` (`0.2619`), `Sex_female` (`0.1723`), `Sex_male` (`0.1119`), `FamilySize` (`0.0582`), `Pclass_3` (`0.0410`), `SibSp` (`0.0335`), `Pclass_1` (`0.0292`), `Pclass_2` (`0.0114`).
- **Permutation Importance (Test Set F1 Drop):** `Sex` (`0.3148`), `Pclass` (`0.1172`), `Age` (`0.1144`), `Fare` (`0.1073`), `FamilySize` (`0.0391`), `SibSp` (`0.0218`).

---

## Technologies Used
- **Python 3** | **Google Colab** | **Jupyter Notebook**
- **Pandas & NumPy**
- **Scikit-learn** (`RandomForestClassifier`, `GridSearchCV`, `permutation_importance`, `ColumnTransformer`, `Pipeline`)
- **Matplotlib & Seaborn**

---

## Notebook & Reports
- **Week 4 Notebook (GitHub):** [Week4_Improved_Titanic_Survival_Prediction.ipynb](notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb)
- **Google Colab Link:** https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week4_Model_Improvement/notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb
- **Technical Final Report:** [Week4_Improved_Machine_Learning_Report.docx](report/Week4_Improved_Machine_Learning_Report.docx)
- **Non-Technical Manager Summary:** [Manager_Summary_Week4.docx](report/Manager_Summary_Week4.docx)

---

## Visualizations

### 1. Baseline vs. GridSearchCV Performance
![Baseline vs Tuned](visualizations/baseline_vs_tuned.png)

### 2. Baseline vs. FamilySize Performance
![Baseline vs FamilySize](visualizations/baseline_vs_family_size.png)

### 3. Overall Model Performance Comparison
![Overall Model Comparison](visualizations/overall_model_comparison.png)

### 4. Feature Importance Analysis (Gini & Permutation)
![Feature Importance](visualizations/feature_importance.png)

### 5. Optional Combined Improvement Comparison
![Combined Improvement Comparison](visualizations/combined_improvement_comparison.png)

---

## Key Findings
1. Adding domain-engineered `FamilySize = SibSp + Parch + 1` delivered the best performance across every metric (`82.12%` accuracy, `0.7681` F1).
2. `GridSearchCV` achieved strong 5-fold CV F1 (`0.7723`) on training folds, but heavier pruning reduced test-set generalization (`78.77%` accuracy), underscoring why honest untouched test evaluation is essential.
3. `FamilySize` outperformed `SibSp` in both Gini (`0.0582` vs. `0.0335`) and permutation importance (`0.0391` vs. `0.0218`).
