# Titanic Dataset Exploratory Data Analysis (EDA)

## Overview
This project presents an exploratory data analysis (EDA) on the Titanic dataset aimed at uncovering meaningful insights, trends, and anomalies related to passenger survival. The analysis utilizes Python libraries including Pandas, Matplotlib, and Seaborn to perform statistical summaries, visualizations, and data quality checks.

## Dataset
The dataset contains detailed information about passengers aboard the RMS Titanic, such as demographics, ticket class, fare paid, and survival status. It is widely used for introductory data science and machine learning tasks.

You can download the dataset from the official Kaggle page here:  
[Titanic - Machine Learning from Disaster (Kaggle)](https://www.kaggle.com/c/titanic/data)

## Tools and Libraries
- Python 3.x  
- Pandas  
- Matplotlib  
- Seaborn  
- Jupyter Notebook / Google Colab  

## Analysis Performed
- Initial data inspection using `.info()`, `.describe()`, and `.value_counts()` to understand data structure and distributions.  
- Identification and quantification of missing values in key columns.  
- Visualization techniques including histograms, boxplots, scatterplots, pairplots, and correlation heatmaps to explore relationships and patterns.  
- Written observations accompanying each visual to highlight key insights.  
- Summary of findings and final conclusions on factors influencing survival.

## Key Findings
- Significant missing data exists in the Age, Cabin, and Embarked columns.  
- Passenger age distribution skews younger, while fare distribution is heavily right-skewed with outliers.  
- Survival rates are higher among females, first-class passengers, and those paying higher fares.  
- A strong negative correlation exists between passenger class and survival.  
- Family size shows less definitive correlation with survival; extreme family sizes tend to have poorer outcomes.  

## Conclusion
The analysis demonstrates that socio-economic factors and gender had a critical impact on passenger survival during the Titanic tragedy. Handling missing data and understanding these relationships are crucial steps before building predictive models.

---
