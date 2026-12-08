# Dataset Information — Titanic Passenger Dataset

## Overview
This project uses the **Titanic Passenger Dataset**, a widely used benchmark tabular dataset containing demographic, ticketing, and survival information for **891 passengers** aboard the RMS Titanic during its maiden voyage in April 1912.

## Source
- **Original URL:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
- **Format:** Comma-Separated Values (CSV)
- **Dimensions:** 891 rows × 12 columns

The notebook loads the dataset directly from the HTTPS source via `pandas.read_csv()`, ensuring reproducible execution across local Jupyter installations and Google Colab without manual file uploads.

## Column Descriptions

| Column | Data Type | Non-Null Count | Missing (%) | Description |
| :--- | :--- | :---: | :---: | :--- |
| `PassengerId` | `int64` | 891 | 0.00% | Unique passenger index (1–891) |
| `Survived` | `int64` | 891 | 0.00% | Survival status (`0` = No, `1` = Yes) |
| `Pclass` | `int64` | 891 | 0.00% | Ticket class (`1` = 1st, `2` = 2nd, `3` = 3rd) |
| `Name` | `object` | 891 | 0.00% | Passenger full name and honorific title |
| `Sex` | `object` | 891 | 0.00% | Passenger biological sex (`male`, `female`) |
| `Age` | `float64` | 714 | 19.87% | Passenger age in years |
| `SibSp` | `int64` | 891 | 0.00% | Number of siblings/spouses aboard |
| `Parch` | `int64` | 891 | 0.00% | Number of parents/children aboard |
| `Ticket` | `object` | 891 | 0.00% | Ticket identifier |
| `Fare` | `float64` | 891 | 0.00% | Ticket fare paid (in GBP) |
| `Cabin` | `object` | 204 | 77.10% | Cabin number (sparsely recorded) |
| `Embarked` | `object` | 889 | 0.22% | Port of embarkation (`C`, `Q`, `S`) |
