
# AI and Data Science — GCI World 2026 (University of Tokyo)

A structured archive of lecture slides, Jupyter notebooks, practice exercises, datasets, and applied case studies from the Global Consumer Intelligence (GCI) World 2026 AI and Data Science cohort, offered by the Matsuo-Labasaba Laboratory at the University of Tokyo.

## Overview

This repository consolidates the full curriculum progression from foundational mathematics and Python programming through supervised learning, model evaluation, feature engineering, marketing analytics, relational databases, unsupervised learning, and time series forecasting. All materials are preserved in their original numerical module sequence to support direct navigation, independent study, and systematic revision.

## Repository Structure

```text
ai-data-science-gci-utokyo/
├── 00. Preparatory Materials/
│   ├── 00. Introduction.pdf
│   ├── 01. What is Data Science.pdf
│   ├── 02. Basics of Python.pdf
│   ├── 03. Basics of Statistics.pdf
│   ├── 04. What is Machine Learning.pdf
│   ├── 05. Review.pdf
│   ├── 06. Exercise Regression/
│   │   ├── 00. data/
│   │   │   ├── Car_Price_Data.csv
│   │   │   ├── Regression_Lv1_Practice.csv
│   │   │   ├── Regression_Lv2_Practice.csv
│   │   │   └── Regression_Lv3_Practice.csv
│   │   ├── 01. Exercise_Regression_Level_0.ipynb
│   │   ├── 02. Exercise_Regression_Level_1.ipynb
│   │   ├── 03. Exercise_Regression_Level_2.ipynb
│   │   ├── 04. Exercise_Regression_Level_3.ipynb
│   │   └── 05. Exercise_Regression_Level_4.ipynb
│   └── 07. Exercise Classification/
│       ├── 00. data/
│       │   ├── Classification_Practice.csv
│       │   ├── Mushroom_Appearence_Data.csv
│       │   └── Mushroom_Odor_Data.csv
│       ├── 01. Exercise_Classification_Level_0.ipynb
│       ├── 02. Exercise_Classification_Level_1.ipynb
│       ├── 03. Exercise_Classification_Level_2.ipynb
│       └── 04. Exercise_Classification_Level_3.ipynb
├── 01. Pre-Lecture Python/
│   ├── 01. prelecture_python_slides.pdf
│   ├── 02. prelecture_python_notebook.ipynb
│   └── 03. prelecture_python_examples.ipynb
├── 02. Introduction to Data Science/
│   └── 01. Intro to DS.pdf
├── 03. Manipulating Data Using Numpy/
│   ├── 01. Numpy.pdf
│   ├── 02. Numpy_notebook.ipynb
│   └── 03. Numpy_Practice_Question_Answer.ipynb
├── 04. Cleaning Data Using Pandas/
│   ├── 01. Pandas.pdf
│   ├── 02. Pandas_notebook.ipynb
│   └── 03. Pandas_Practice_Question_Answer.ipynb
├── 05. Visualizing Data Using Matplotlib & Seaborn/
│   ├── 01. Matplotlib.pdf
│   ├── 02. Matplotlib_and_Seaborn.ipynb
│   └── 03. Matplotlib_and_Seaborn_Practice_Question_answer.ipynb
├── 06. Supervised Learning/
│   ├── 01. Supervised_Learning.pdf
│   ├── 02. Supervised_Learning_notebook.ipynb
│   ├── 03. SL_Notebook_Practice_Question_1.ipynb
│   ├── 04. Model_Evaluation_and_Performance_Tuning_notebook.ipynb
│   └── 05. SL_Notebook_Practice_Question_2.ipynb
├── 07. Model Evaluation/
│   ├── 01. Model_Evaluation.pdf
│   ├── 02. Model_Evaluation_notebook.ipynb
│   └── 03. Model_Evaluation_Practice_Question.ipynb
├── 08. Feature Engineering/
│   ├── 01. Feature Engineering.pdf
│   ├── 02. Feature_Engineering_and_Ensemble_Learning.ipynb
│   └── 03. Feature_Engineering_Practice_Question.ipynb
├── 09. Marketing and Data Science/
│   ├── 01. Introduction_to_Consumer_Analysis_and_CRM_in_Marketing.ipynb
│   ├── 02. Consumer_Analysis_and_CRM_in_Marketing_Practice_Questions.ipynb
│   ├── 03. Advanced_Consumer_Analysis_and_CRM_in_Marketing.ipynb
│   ├── 04. Marketing_Analytics_Recommendation_Systems_and_Campaign_Evaluation_Answer.ipynb
│   └── 05. Hotel_bookings.ipynb
├── 10. SQL and Database/
│   ├── 01. SQL and Database.pdf
│   ├── 02. SQL_and_Database_notebook.ipynb
│   └── 03. SQL_and_Database_notebook_answer.ipynb
├── 11. Unsupervised Learning/
│   ├── 01. Unsupervised Learning.pdf
│   ├── 02. Unsupervised_Learning_notebook.ipynb
│   └── 03. Unsupervised_Learning_notebook_answer.ipynb
├── 12. Time Series Analysis/
│   ├── 01. Time Series Data.pdf
│   ├── 02. Introduction_to_Time_Series_Data_notebook.ipynb
│   ├── 03. Time_Series_Data_and_Modeling_notebook.ipynb
│   └── 04. Project_Demand_Forecasting_&_Time_Series_Analysis_for_Retail_Inventory.ipynb
├── 13. Cheat Sheets/
│   └── .gitkeep
├── LICENSE
└── README.md
```

## Module Index

| Module | Topic | Contents |
| :--- | :--- | :--- |
| 00 | Preparatory Materials | Introductory PDFs covering data science, Python, statistics, and machine learning, plus leveled regression and classification exercises with CSV datasets. |
| 01 | Pre-Lecture Python | Pre-lecture slides, guided Python notebook, and supplementary code examples. |
| 02 | Introduction to Data Science | Foundational overview of the data science workflow and problem formulation. |
| 03 | Manipulating Data Using Numpy | Array computation slides, walkthrough notebook, and worked practice problems. |
| 04 | Cleaning Data Using Pandas | DataFrame manipulation, missing-value handling, and practice exercises. |
| 05 | Visualizing Data Using Matplotlib & Seaborn | Statistical plotting and exploratory visualization materials with solved exercises. |
| 06 | Supervised Learning | Core regression and classification algorithms, performance tuning notebook, and practice sets. |
| 07 | Model Evaluation | Validation strategies, evaluation metrics, and practical assessment notebook. |
| 08 | Feature Engineering | Feature construction, selection, ensemble learning methods, and practice problems. |
| 09 | Marketing and Data Science | Consumer analysis, CRM modeling, recommendation systems, campaign evaluation, and hotel booking analysis. |
| 10 | SQL and Database | Relational database concepts, SQL query notebooks, and reference solutions. |
| 11 | Unsupervised Learning | Clustering and dimensionality reduction slides, notebook, and reference solutions. |
| 12 | Time Series Analysis | Temporal modeling foundations and a retail inventory demand forecasting project. |
| 13 | Cheat Sheets | Reserved directory for concise, lecture-wise revision notes and reference sheets. |

## Local Reference Notes

- Open `.ipynb` files in Jupyter Notebook, JupyterLab, or Visual Studio Code using a Python 3 environment.
- Keep `00. data/` subdirectories intact inside `06. Exercise Regression/` and `07. Exercise Classification/` so relative paths continue to work.
- Add sequential revision PDFs directly under `13. Cheat Sheets/` as they are compiled.

## Maintainer

Harsh Kumar
- GitHub: https://github.com/harshkumar3008
- Cohort: GCI World 2026 AI and Data Science, Matsuo-Labasaba Laboratory, University of Tokyo

## License

Distributed under the MIT License (see LICENSE). Original lecture materials remain the property of their respective authors and institutions.
