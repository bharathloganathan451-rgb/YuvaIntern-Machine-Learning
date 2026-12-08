# Week 2 – Prepare the Data: Titanic Dataset Data Preprocessing and Feature Selection

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb)

## Project Overview
This folder contains the complete implementation, executed Jupyter / Google Colab notebook, preprocessing visualizations, and technical internship report for **Week 2 – Prepare the Data** of the **Yuva Intern Machine Learning Winter Internship**.

Building on Week 1's Exploratory Data Analysis, this module implements a leakage-free data preparation workflow on the **Titanic Passenger Dataset** using Python and Scikit-learn (`SimpleImputer`, `OneHotEncoder`, `StandardScaler`, `ColumnTransformer`, and `Pipeline`).

---

## Internship Information
- **Student Name:** Bharath Loganathan
- **Organization:** Yuva Intern
- **Program:** Machine Learning Winter Internship
- **Week & Task:** Week 2 – Prepare the Data

---

## Objectives
1. Reload and inspect the Titanic dataset (`891 rows × 12 columns`) using Pandas.
2. Quantify missing values and apply appropriate imputation and feature exclusion rules without data leakage.
3. Select five analytical input features (`Pclass`, `Sex`, `Age`, `SibSp`, `Fare`) and separate the target (`Survived`).
4. Split the dataset into **80% training (712 rows)** and **20% testing (179 rows)** using stratified sampling.
5. Encode categorical columns (`Pclass`, `Sex`) with `OneHotEncoder` and standardize numerical columns (`Age`, `SibSp`, `Fare`) with `StandardScaler`.
6. Consolidate all steps into a reproducible Scikit-learn `ColumnTransformer` + `Pipeline` and verify zero missing values in the transformed outputs.

---

## Dataset Information
- **Source:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
- **Raw Dimensions:** `891 rows × 12 columns`
- **Target Variable:** `Survived` (`0` = Did Not Survive, `1` = Survived; overall survival rate **38.38%**)

---

## Data Preprocessing & Feature Engineering Steps

### 1. Missing Value Handling
- **`Age` (177 missing, 19.87%):** Imputed with the **training-set median (`28.5`)** via `SimpleImputer(strategy="median")` to remain robust to skewness and prevent data leakage.
- **`Embarked` (2 missing, 0.22%):** Imputed with the **training-set mode (`'S'`)** in a reference check, preserving row completeness.
- **`Cabin` (687 missing, 77.10%):** Excluded from modeling features because over three-quarters of values are missing, making direct imputation unreliable.

### 2. Feature Selection (5 Analytical Features)
| Feature | Description | Reason for Selection |
| :--- | :--- | :--- |
| `Pclass` | Passenger class | Represents passenger travel class and socioeconomic differences. |
| `Sex` | Passenger gender recorded in dataset | Helps analyze differences in survival patterns. |
| `Age` | Passenger age | Helps identify age-related survival patterns. |
| `SibSp` | Number of siblings/spouses aboard | Represents family relationships aboard the ship. |
| `Fare` | Ticket fare | Provides information about ticket cost and possible socioeconomic differences. |

### 3. Train-Test Splitting (80/20 Stratified)
- Applied `train_test_split(X, y, test_size=0.20, random_state=42, stratify=y)` **before** fitting any imputer, encoder, or scaler.
- **`X_train`:** `(712, 5)` (`38.34%` survived) | **`X_test`:** `(179, 5)` (`38.55%` survived).

### 4. Categorical Encoding
- Applied Scikit-learn `OneHotEncoder(sparse_output=False, handle_unknown="ignore")` to `Pclass` and `Sex`, producing 5 binary columns: `Pclass_1`, `Pclass_2`, `Pclass_3`, `Sex_female`, and `Sex_male`.
- Excluded irrelevant high-cardinality text fields (`Name`, `Ticket`, `Cabin`).

### 5. Numerical Feature Scaling
- Applied Scikit-learn `StandardScaler` (fit on `X_train` only) to `Age`, `SibSp`, and `Fare`, centering each training feature at **mean = 0.0** and **standard deviation = 1.0**.

### 6. Complete Pipeline Verification
- Combined `SimpleImputer`, `OneHotEncoder`, and `StandardScaler` inside a unified `ColumnTransformer` + `Pipeline`.
- **Final Processed Dimensions:** `X_train_processed` = `(712, 8)`, `X_test_processed` = `(179, 8)` with **0 missing values**.

---

## Technologies Used
- **Python 3**
- **Google Colab & Jupyter Notebook**
- **Pandas & NumPy**
- **Scikit-learn** (`train_test_split`, `SimpleImputer`, `OneHotEncoder`, `StandardScaler`, `ColumnTransformer`, `Pipeline`)
- **Matplotlib & Seaborn**

---

## Notebook Link
- **GitHub Notebook:** [Week2_Data_Preprocessing_and_Feature_Selection.ipynb](notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb)
- **Google Colab:** https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb

---

## Visualizations

### 1. Missing Values Before and After Preprocessing
![Missing Values Before and After](visualizations/missing_values.png)
*Compares missing value counts in the raw dataset (`Cabin`: 687, `Age`: 177, `Embarked`: 2) against the zero-missing-value processed feature matrices.*

### 2. Numerical Feature Distributions Before and After Scaling
![Feature Scaling](visualizations/feature_scaling.png)
*Shows `Age`, `SibSp`, and `Fare` before and after `StandardScaler`, verifying mean-zero centering and unit-variance scaling on the training split.*

### 3. Training vs. Testing Dataset Distribution
![Train Test Split](visualizations/train_test_split.png)
*Illustrates the 80/20 split sizes (712 training vs. 179 testing) and confirms stratified survival class proportions (~38.4% survived) across subsets.*

### 4. Survival Distribution Across Selected Features
![Feature Analysis](visualizations/feature_analysis.png)
*Displays survival patterns across `Sex`, `Pclass`, `Age`, and `Fare` supporting the five selected analytical features.*

---

## Key Observations
1. Splitting data (`80/20` stratified) before fitting transformers prevented test-set leakage (`Age` training median `28.5` vs. full-dataset median `28.0`).
2. `OneHotEncoder` converted categorical attributes into 5 clean binary indicators without artificial ordinal assumptions.
3. `StandardScaler` aligned `Age`, `SibSp`, and `Fare` onto a zero-mean, unit-variance scale while preserving underlying distribution shape.
4. Both `X_train_processed` `(712, 8)` and `X_test_processed` `(179, 8)` finished with **0 missing values**, ready for supervised model training.
