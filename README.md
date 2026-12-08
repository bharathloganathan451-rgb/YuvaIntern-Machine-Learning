# Week 1 – Explore a Dataset: Titanic Passenger Data Exploration & Visualization

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb)

## Project Overview
This repository contains the complete implementation, executed Google Colab / Jupyter notebook, exported visualizations, and technical report for **Week 1 – Explore a Dataset** of the **Yuva Intern Machine Learning Winter Internship**.

The project performs a structured **Exploratory Data Analysis (EDA)** on the **Titanic Passenger Dataset** using Python, Pandas, NumPy, Matplotlib, and Seaborn, while connecting core Machine Learning theory (supervised vs. unsupervised learning) to empirical dataset insights.

---

## Internship Information
- **Organization:** Yuva Intern
- **Program:** Machine Learning Winter Internship
- **Task:** Week 1 – Explore a Dataset (Data Exploration and Visualization Using Python)
- **Student Name:** Bharath Loganathan

---

## Objectives
1. Research and summarize core Machine Learning paradigms—specifically **supervised learning** and **unsupervised learning**—using credible industry documentation.
2. Programmatically download and inspect the Titanic dataset using **Pandas**.
3. Examine dataset dimensions, column names, data types, unique categorical values, and missing data counts/percentages.
4. Compute descriptive statistics across numerical and categorical features.
5. Design and export four publication-quality data visualizations using **Matplotlib** and **Seaborn** with clear titles, axis labels, and concise interpretations.

---

## Dataset Description
- **Dataset:** Titanic Passenger Dataset
- **Source URL:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
- **Dimensions:** **891 rows × 12 columns**
- **Data Types:** `int64` (5 columns), `float64` (2 columns), `object` (5 columns)
- **Missing Values:**
  - `Cabin`: **687 missing (77.10%)**
  - `Age`: **177 missing (19.87%)**
  - `Embarked`: **2 missing (0.22%)**

See [dataset/README.md](dataset/README.md) for the full feature schema and column-level descriptions.

---

## Technologies Used
- **Python 3**
- **Google Colab & Jupyter Notebook**
- **Pandas** (data loading, inspection, aggregation, missing-value analysis)
- **NumPy** (numerical computations)
- **Matplotlib & Seaborn** (statistical visualizations and styling)
- **Git & GitHub** (version control and collaboration)

---

## Implementation Details
The end-to-end analysis is implemented in [`notebooks/Week1_Machine_Learning_Data_Exploration.ipynb`](notebooks/Week1_Machine_Learning_Data_Exploration.ipynb), organized into 16 structured sections:
1. Project Introduction & Objectives
2. Introduction to Machine Learning & Supervised vs. Unsupervised Learning (with real-world examples)
3. Dataset Information, Library Imports, and Direct Data Loading
4. Initial Data Exploration (`head()`, `tail()`, `shape`, `columns`, `dtypes`, `info()`, unique categorical values)
5. Missing Value Analysis (`isnull().sum()` and missing percentages)
6. Descriptive Statistics (`describe()` for numerical and categorical features)
7. Four Exported Visualizations with Analytical Explanations
8. Key Observations, Conclusion, and References

### Repository Structure
```text
YuvaIntern-Machine-Learning-Week1/
│
├── README.md
├── notebooks/
│   └── Week1_Machine_Learning_Data_Exploration.ipynb
├── dataset/
│   └── README.md
├── visualizations/
│   ├── age_distribution.png
│   ├── passenger_class_distribution.png
│   ├── survival_analysis.png
│   └── correlation_heatmap.png
├── report/
│   └── Week1_Machine_Learning_Internship_Report.docx
├── requirements.txt
└── .gitignore
```

---

## Visualizations

### 1. Age Distribution Histogram
![Age Distribution](visualizations/age_distribution.png)
*This histogram demonstrates that passenger ages are concentrated between 18 and 36 years (with a mean of 29.70 years and median of 28.00 years), alongside a smaller secondary cluster of young children under age 10 and a right tail extending to 80 years.*

### 2. Passenger Class Distribution
![Passenger Class Distribution](visualizations/passenger_class_distribution.png)
*This count plot demonstrates that Third Class was by far the largest socio-economic group aboard the Titanic with 491 passengers (55.1%), exceeding the combined total of First Class (216 passengers, 24.2%) and Second Class (184 passengers, 20.7%).*

### 3. Survival Analysis by Sex
![Survival Analysis](visualizations/survival_analysis.png)
*This bar chart demonstrates a pronounced gender disparity in survival outcomes, with 74.20% (233 of 314) of female passengers surviving compared to only 18.89% (109 of 577) of male passengers.*

### 4. Correlation Heatmap
![Correlation Heatmap](visualizations/correlation_heatmap.png)
*This correlation heatmap demonstrates that ticket class (`Pclass`, r = -0.34) and ticket fare (`Fare`, r = +0.26) have the strongest linear correlations with passenger survival among the numerical features, while `Pclass` and `Fare` themselves are strongly inversely correlated (r = -0.55).*

---

## Key Findings
- **Overall Survival Rate:** Only **38.38%** (342 of 891) of passengers survived.
- **Demographic Impact:** Female survival (**74.20%**) was nearly four times higher than male survival (**18.89%**).
- **Socio-Economic Gradient:** Survival rate declined steeply with ticket class—**62.96%** in 1st Class, **47.28%** in 2nd Class, and **24.24%** in 3rd Class.
- **Fare Skewness:** Ticket fares ranged from **0.00** to **512.33**, with a median of **14.45** and mean of **32.20**.
- **Data Cleaning Needs:** `Cabin` (77.10% missing) and `Age` (19.87% missing) require explicit preprocessing prior to model training.

---

## How to Run the Project

### Option 1: Open in Google Colab (Recommended)
Click the link below to open and run the notebook directly in Google Colab:
- **Google Colab Link:** https://colab.research.google.com/github/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1/blob/main/notebooks/Week1_Machine_Learning_Data_Exploration.ipynb

### Option 2: Run Locally
```bash
git clone https://github.com/bharathloganathan451-rgb/YuvaIntern-Machine-Learning-Week1.git
cd YuvaIntern-Machine-Learning-Week1
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/Week1_Machine_Learning_Data_Exploration.ipynb
```

---

## References
1. **IBM Think — What is Machine Learning?:** https://www.ibm.com/think/topics/machine-learning
2. **Titanic Passenger Dataset (DataScienceDojo):** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
3. **Pandas Documentation:** https://pandas.pydata.org/docs/
4. **NumPy Documentation:** https://numpy.org/doc/
5. **Matplotlib Documentation:** https://matplotlib.org/stable/contents.html
6. **Seaborn Documentation:** https://seaborn.pydata.org/
