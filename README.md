# Titanic Data Science Project

**Course:** BCS 404 — Introduction to Data Science with Python
**Institution:** Accra Technical University, Department of Computer Science
**Academic Year:** 2025/2026, Second Semester
**Lecturer:** Dr. Joseph Dadzie

## Overview

This repository contains a complete data science project applying Exploratory Data Analysis (EDA), statistical analysis, and machine learning to the [Titanic dataset](https://www.kaggle.com/competitions/titanic/data) from Kaggle. The project predicts passenger survival using a Logistic Regression classifier.

## Repository Contents

| File | Description |
|---|---|
| `Titanic_Data_Science_Project.ipynb` | Main Jupyter Notebook containing all code, visualisations, and analysis |
| `Titanic_Project_Report.docx` | Full project report (cover page, methodology, results, discussion, conclusion, appendix) |
| `train.csv` | Titanic training dataset (891 passenger records) |
| `README.md` | This file |

## Project Tasks Covered

1. **Data Acquisition** — loading and inspecting the dataset (shape, columns, dtypes, first rows)
2. **Data Cleaning** — missing value detection/imputation (Age, Embarked, Cabin) and duplicate checks
3. **Data Visualisation** — histogram, bar chart, boxplot, scatter plot, correlation heatmap, pairplot
4. **Statistical Analysis** — descriptive statistics, frequency distributions, correlation analysis
5. **Machine Learning** — Logistic Regression model predicting survival (81.01% test accuracy)
6. **Discussion & Conclusion** — key findings, limitations, and recommendations

## Key Results

- **Overall survival rate:** 38.38%
- **Survival by sex:** Female 74.2% vs Male 18.9%
- **Survival by class:** 1st 63.0%, 2nd 47.3%, 3rd 24.2%
- **Model accuracy:** 81.01% (Logistic Regression, 80/20 train-test split)

## How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook Titanic_Data_Science_Project.ipynb
   ```
4. Run all cells in order (`Cell > Run All`)

## Software Used

- Python 3
- Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-Learn

## Author

Student submission for BCS 404 Project Work, Accra Technical University.

## Academic Integrity

This work was produced in accordance with the University's Examination Regulations on academic integrity.
