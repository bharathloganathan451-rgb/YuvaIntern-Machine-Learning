# Yuva Intern – Machine Learning Winter Internship (Titanic Project)

[![Week 1 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb)
[![Week 2 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb)
[![Week 3 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb)

## Project Overview
This repository tracks the end-to-end **Machine Learning Winter Internship** tasks completed for **Yuva Intern** using the **Titanic Passenger Dataset** (`https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv`).

- **Week 1 – Explore a Dataset:** Exploratory Data Analysis (EDA), Machine Learning concepts (supervised vs. unsupervised learning), missing-value diagnosis, descriptive statistics, and four EDA visualizations.
- **Week 2 – Prepare the Data:** Leakage-free data preprocessing and feature selection—missing-value imputation (`SimpleImputer`), analytical feature selection (`Pclass`, `Sex`, `Age`, `SibSp`, `Fare`), stratified 80/20 train-test splitting, categorical encoding (`OneHotEncoder`), numerical standardization (`StandardScaler`), and a unified Scikit-learn `ColumnTransformer` + `Pipeline`.
- **Week 3 – Train Two Models:** Supervised binary classification training and evaluation comparing **Logistic Regression** and **Random Forest Classifier** on the identical stratified splits and preprocessing pipeline, complete with confusion matrices, comparison charts, and feature importance analysis.

---

## Internship Information
- **Student Name:** Bharath Loganathan
- **Organization:** Yuva Intern
- **Program:** Machine Learning Winter Internship
- **Dataset Source:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

---

## Weekly Modules & Links

| Week | Task | Folder / README | Jupyter Notebook | Google Colab | Technical Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Explore a Dataset (EDA & Visualization) | [Root](.) | [Week 1 Notebook](notebooks/Week1_Machine_Learning_Data_Exploration.ipynb) | [Open Week 1 in Colab](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb) | [Week 1 Report (.docx)](report/Week1_Machine_Learning_Internship_Report.docx) |
| **Week 2** | Prepare the Data (Preprocessing & Feature Selection) | [Week2_Data_Preprocessing](Week2_Data_Preprocessing/README.md) | [Week 2 Notebook](Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb) | [Open Week 2 in Colab](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb) | [Week 2 Report (.docx)](Week2_Data_Preprocessing/report/Week2_Data_Preprocessing_Report.docx) |
| **Week 3** | Train Two Models (Logistic Regression & Random Forest) | [Week3_Model_Training](Week3_Model_Training/README.md) | [Week 3 Notebook](Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb) | [Open Week 3 in Colab](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week3_Model_Training/notebooks/Week3_Titanic_Survival_Prediction_Two_Models.ipynb) | [Week 3 Report (.docx)](Week3_Model_Training/report/Week3_Model_Training_Report.docx) |

---

## Repository Structure
```text
YuvaIntern-Machine-Learning-Week1/
│
├── README.md                                              # Main repository overview (Weeks 1, 2 & 3)
├── requirements.txt                                       # Python dependencies
├── .gitignore
│
├── dataset/
│   └── README.md                                          # Titanic dataset schema & metadata
│
├── notebooks/
│   └── Week1_Machine_Learning_Data_Exploration.ipynb      # Week 1 executed EDA notebook
│
├── visualizations/                                        # Week 1 exported charts
│   ├── age_distribution.png
│   ├── passenger_class_distribution.png
│   ├── survival_analysis.png
│   └── correlation_heatmap.png
│
├── report/
│   └── Week1_Machine_Learning_Internship_Report.docx      # Week 1 internship report
│
├── Week2_Data_Preprocessing/
│   ├── README.md                                          # Detailed Week 2 documentation
│   ├── notebooks/
│   │   └── Week2_Data_Preprocessing_and_Feature_Selection.ipynb
│   ├── visualizations/                                    # Week 2 exported preprocessing charts
│   │   ├── missing_values.png
│   │   ├── feature_scaling.png
│   │   ├── train_test_split.png
│   │   └── feature_analysis.png
│   └── report/
│       └── Week2_Data_Preprocessing_Report.docx           # Week 2 internship report
│
└── Week3_Model_Training/
    ├── README.md                                          # Detailed Week 3 documentation
    ├── notebooks/
    │   └── Week3_Titanic_Survival_Prediction_Two_Models.ipynb
    ├── visualizations/                                    # Week 3 model evaluation charts
    │   ├── logistic_regression_confusion_matrix.png
    │   ├── random_forest_confusion_matrix.png
    │   ├── accuracy_comparison.png
    │   ├── metrics_comparison.png
    │   └── feature_importance.png
    └── report/
        └── Week3_Model_Training_Report.docx               # Week 3 internship report
```

---

## Technologies Used
- **Python 3**
- **Google Colab & Jupyter Notebook**
- **Pandas & NumPy**
- **Scikit-learn**
- **Matplotlib & Seaborn**
- **Git & GitHub**

---

## Weekly Highlights

### Week 1 – Explore a Dataset
- **Dimensions:** `891 rows × 12 columns` (`int64`: 5, `float64`: 2, `object`: 5)
- **Overall Survival:** **38.38%** (`342 / 891`) — Female **74.20%** vs. Male **18.89%**; 1st Class **62.96%** vs. 3rd Class **24.24%**.

### Week 2 – Prepare the Data
- **Five Selected Features:** `Pclass`, `Sex`, `Age`, `SibSp`, `Fare` (Target: `Survived`).
- **Leakage-Free Pipeline:** Stratified 80/20 split (`712` train, `179` test) before `SimpleImputer`, `StandardScaler`, and `OneHotEncoder` -> `(712, 8)` & `(179, 8)` with **0 missing values**.

### Week 3 – Train Two Models
- **Logistic Regression (`max_iter=1000`):** Accuracy **79.89%**, Precision **0.7797**, Recall **0.6667**, F1 **0.7188**.
- **Random Forest (`n_estimators=100, class_weight="balanced"`):** Accuracy **81.56%**, Precision **0.7647**, Recall **0.7536**, F1 **0.7591**.
- **Best Overall Model:** **Random Forest Classifier**, leading on Accuracy, Recall, and F1 Score on the unseen test set.

See [Week3_Model_Training/README.md](Week3_Model_Training/README.md) for confusion matrices, comparison tables, and feature importance details.

---

## How to Run Locally
```bash
git clone https://github.com/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1.git
cd YuvaIntern-Machine-Learning-Week1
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
