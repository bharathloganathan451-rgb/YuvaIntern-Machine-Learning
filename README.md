# Yuva Intern – Machine Learning Winter Internship (Titanic Project)

[![Week 1 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb)
[![Week 2 Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/Week2_Data_Preprocessing/notebooks/Week2_Data_Preprocessing_and_Feature_Selection.ipynb)

## Project Overview
This repository tracks the end-to-end **Machine Learning Winter Internship** tasks completed for **Yuva Intern** using the **Titanic Passenger Dataset** (`https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv`).

- **Week 1 – Explore a Dataset:** Exploratory Data Analysis (EDA), Machine Learning concepts (supervised vs. unsupervised learning), missing-value diagnosis, descriptive statistics, and four EDA visualizations.
- **Week 2 – Prepare the Data:** Leakage-free data preprocessing and feature selection—missing-value imputation (`SimpleImputer`), analytical feature selection (`Pclass`, `Sex`, `Age`, `SibSp`, `Fare`), stratified 80/20 train-test splitting, categorical encoding (`OneHotEncoder`), numerical standardization (`StandardScaler`), and a unified Scikit-learn `ColumnTransformer` + `Pipeline`.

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

---

## Repository Structure
```text
YuvaIntern-Machine-Learning-Week1/
│
├── README.md                                              # Main repository overview (Week 1 & Week 2)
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
└── Week2_Data_Preprocessing/
    ├── README.md                                          # Detailed Week 2 documentation
    ├── notebooks/
    │   └── Week2_Data_Preprocessing_and_Feature_Selection.ipynb
    ├── visualizations/                                    # Week 2 exported preprocessing charts
    │   ├── missing_values.png
    │   ├── feature_scaling.png
    │   ├── train_test_split.png
    │   └── feature_analysis.png
    └── report/
        └── Week2_Data_Preprocessing_Report.docx           # Week 2 internship report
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

## Week 1 Highlights (Explore a Dataset)
- **Dimensions:** `891 rows × 12 columns` (`int64`: 5, `float64`: 2, `object`: 5)
- **Overall Survival:** **38.38%** (`342 / 891`) — Female **74.20%** vs. Male **18.89%**; 1st Class **62.96%** vs. 3rd Class **24.24%**.
- **Missing Data Identified:** `Cabin` (`77.10%`), `Age` (`19.87%`), `Embarked` (`0.22%`).

## Week 2 Highlights (Prepare the Data)
- **Five Selected Features:** `Pclass`, `Sex`, `Age`, `SibSp`, `Fare` (Target: `Survived`).
- **Stratified 80/20 Split:** `X_train` `(712, 5)` (`38.34%` survived) and `X_test` `(179, 5)` (`38.55%` survived).
- **Leakage-Free Pipeline:** `SimpleImputer` + `StandardScaler` (`Age`, `SibSp`, `Fare`) and `OneHotEncoder` (`Pclass`, `Sex`), fit exclusively on training data.
- **Final Processed Matrices:** `X_train_processed` `(712, 8)` and `X_test_processed` `(179, 8)` with **0 missing values**.

See [Week2_Data_Preprocessing/README.md](Week2_Data_Preprocessing/README.md) for Week 2 charts, tables, and full methodology.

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
