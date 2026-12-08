# Yuva Intern – Machine Learning Winter Internship (Titanic Project)

[![Week 1 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb)
[![Week 2 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb)
[![Week 3 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb)
[![Week 4 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week4_Model_Improvement/notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb)

## Project Overview
This repository presents the complete four-week **Machine Learning Winter Internship** project completed for **Yuva Intern**, building an end-to-end survival prediction pipeline on the **Titanic Passenger Dataset** (`https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv`):

- **Week 1 – Explore a Dataset:** Exploratory Data Analysis (EDA), Machine Learning concepts (supervised vs. unsupervised learning), missing-value diagnosis, descriptive statistics, and four EDA visualizations.
- **Week 2 – Prepare the Data:** Leakage-free data preprocessing and feature selection—missing-value imputation (`SimpleImputer`), analytical feature selection (`Pclass`, `Sex`, `Age`, `SibSp`, `Fare`), stratified 80/20 train-test splitting, categorical encoding (`OneHotEncoder`), numerical standardization (`StandardScaler`), and a unified Scikit-learn `ColumnTransformer` + `Pipeline`.
- **Week 3 – Train Two Models:** Supervised binary classification training and comparison of **Logistic Regression** (`79.89%` accuracy) and **Random Forest Classifier** (`81.56%` accuracy, `0.7591` F1), establishing Random Forest as the baseline model.
- **Week 4 – Improve and Present:** Independent experiments with 5-fold **`GridSearchCV`** hyperparameter tuning and **`FamilySize` feature engineering** (`FamilySize = SibSp + Parch + 1`), improving final test accuracy to **`82.12%`** (`0.7681` F1), paired with Gini & permutation feature importance analysis and an executive non-technical manager summary.

---

## Internship Information
- **Student Name:** Bharath Loganathan
- **Organization:** Yuva Intern
- **Program:** Machine Learning Winter Internship (4-Week Capstone Project)
- **Dataset Source:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

---

## Complete Four-Week Deliverables

| Week | Assignment | Folder / README | Executed Notebook | Google Colab | Reports |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Explore a Dataset | [Root](.) | [Week 1 Notebook](notebooks/Week1_Machine_Learning_Data_Exploration.ipynb) | [Open Week 1](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb) | [Week 1 Report](report/Week1_Machine_Learning_Internship_Report.docx) |
| **Week 2** | Prepare the Data | [Week2_Data_Preprocessing](Week2_Data_Preprocessing/README.md) | [Week 2 Notebook](Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb) | [Open Week 2](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb) | [Week 2 Report](Week2_Data_Preprocessing/report/Week2_Data_Preprocessing_Report.docx) |
| **Week 3** | Train Two Models | [Week3_Model_Training](Week3_Model_Training/README.md) | [Week 3 Notebook](Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb) | [Open Week 3](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb) | [Week 3 Report](Week3_Model_Training/report/Week3_Model_Training_Report.docx) |
| **Week 4** | Improve and Present | [Week4_Model_Improvement](Week4_Model_Improvement/README.md) | [Week 4 Notebook](Week4_Model_Improvement/notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb) | [Open Week 4](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning/blob/main/Week4_Model_Improvement/notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb) | [Final Report](Week4_Model_Improvement/report/Week4_Improved_Machine_Learning_Report.docx) · [Manager Summary](Week4_Model_Improvement/report/Manager_Summary_Week4.docx) |

---

## Repository Structure
```text
YuvaIntern-Machine-Learning/
│
├── README.md                                              # Main 4-week project overview
├── requirements.txt                                       # Python dependencies
├── .gitignore
│
├── dataset/
│   └── README.md                                          # Titanic dataset schema & metadata
│
├── notebooks/
│   └── Week1_Machine_Learning_Data_Exploration.ipynb      # Week 1 EDA notebook
├── visualizations/                                        # Week 1 EDA charts
├── report/
│   └── Week1_Machine_Learning_Internship_Report.docx      # Week 1 report
│
├── Week2_Data_Preprocessing/
│   ├── README.md
│   ├── notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb
│   ├── visualizations/                                    # Week 2 preprocessing charts
│   └── report/Week2_Data_Preprocessing_Report.docx
│
├── Week3_Model_Training/
│   ├── README.md
│   ├── notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb
│   ├── visualizations/                                    # Week 3 model & CM charts
│   └── report/Week3_Model_Training_Report.docx
│
└── Week4_Model_Improvement/
    ├── README.md                                          # Detailed Week 4 documentation
    ├── notebooks/Week4_Improved_Titanic_Survival_Prediction.ipynb
    ├── visualizations/                                    # Week 4 comparison & importance charts
    └── report/
        ├── Week4_Improved_Machine_Learning_Report.docx    # Final 4-page technical report
        └── Manager_Summary_Week4.docx                     # 1-page non-technical manager summary
```

---

## Technologies Used
- **Python 3** | **Google Colab** | **Jupyter Notebook**
- **Pandas & NumPy**
- **Scikit-learn** (`ColumnTransformer`, `Pipeline`, `LogisticRegression`, `RandomForestClassifier`, `GridSearchCV`, `permutation_importance`)
- **Matplotlib & Seaborn**
- **Git & GitHub**

---

## Final Week 4 Highlights (Model Progression)
- **Week 3 Logistic Regression:** Accuracy `79.89%`, Precision `0.7797`, Recall `0.6667`, F1 `0.7188`
- **Week 3 / Week 4 Baseline Random Forest:** Accuracy `81.56%`, Precision `0.7647`, Recall `0.7536`, F1 `0.7591`
- **Week 4 `GridSearchCV` Tuned Random Forest:** Accuracy `78.77%`, Precision `0.7183`, Recall `0.7391`, F1 `0.7286` (CV F1: `0.7723`)
- **Week 4 `FamilySize` Random Forest (Final Best Model):** Accuracy **`82.12%`**, Precision **`0.7681`**, Recall **`0.7681`**, F1 **`0.7681`**

See [Week4_Model_Improvement/README.md](Week4_Model_Improvement/README.md) for full experimental breakdowns, feature importances, and visualizations.

---

## How to Run Locally
```bash
git clone https://github.com/bharathloganathan451-rgb/YuvaIntern-Machine-Learning.git
cd YuvaIntern-Machine-Learning
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

---

## References
1. **IBM Think — What is Machine Learning?:** https://www.ibm.com/think/topics/machine-learning
2. **Titanic Passenger Dataset (DataScienceDojo):** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
3. **Scikit-learn Documentation:** https://scikit-learn.org/stable/
4. **Pandas, NumPy, Matplotlib & Seaborn Documentation**
