
Overview
--------
This document is a complete export of the Jupyter Notebook EDA_tsk5 (1).ipynb, which performs an in-depth Exploratory Data Analysis (EDA) on the Titanic dataset from Kaggle.
It contains all narrative explanations, Python code cells, and their outputs — including tables, figures, and statistical summaries.
The goal of the analysis was to uncover patterns in the dataset that help explain passenger survival outcomes.

Structure of the PDF
Introduction & Problem Context
-------------------------------

Overview of the Titanic disaster dataset and the classification problem: predicting whether a passenger survived.

Description of variables such as Pclass, Sex, Age, Fare, and Embarked.

Data Loading & Inspection
--------------------------

Viewing dataset shape, column types, and missing values.

Summary statistics for numerical and categorical features.

Data Cleaning & Preparation
-----------------------------

Handling missing values in Age, Embarked, and Cabin.

Encoding categorical variables for analysis.

Creating new features where appropriate.

Univariate Analysis
----------------------

Frequency plots for Survived, Pclass, Sex, Embarked.

Histograms for numerical variables (Age, Fare) showing skewness and outliers.

Bivariate Analysis
--------------------

Pclass vs Survival: Clear trend of higher survival in higher classes.

Sex vs Survival: Females had significantly higher survival rates.

Age vs Survival: Children had modestly higher survival probability in certain classes.

Fare vs Survival: Higher fares correlated with higher survival odds.

Correlation Analysis
--------------------

Heatmap of numerical features showing:

Positive correlation between survival and being female or paying a higher fare.

Negative correlation between survival and passenger class number (Pclass).

Visualization Outputs
----------------------

Count plots, bar plots, box plots, and histograms for exploratory purposes.

Correlation heatmap summarizing relationships between numerical features.

Pair plots for visualizing multi-feature distributions and relationships.

Key Findings
---------------

Passenger Class: Survival likelihood increases with higher class (1st > 2nd > 3rd).

Gender: Females had far better survival odds than males.

Fare: Passengers paying higher fares generally had better chances of survival.

Age: Younger passengers had slightly better survival chances, though the effect was less pronounced than gender or class.

Cabin Data: Most entries missing, but the presence of a cabin number may correlate with higher survival odds (likely a proxy for wealth/class).

Conclusions
---------------
Strongest Predictors: Gender, passenger class, and fare amount.

Moderate Predictor: Age, with some interaction effects (e.g., young children in lower classes).

Implications for Modeling: Encoding gender and class, using fare as a continuous feature, and potentially engineering features from cabin data may improve predictive models.

Broader Insight: Survival patterns align strongly with socio-economic status and the “women and children first” policy during evacuation.

Technical Stack
-----------------
Language: Python 3.x

Libraries: pandas, numpy, matplotlib, seaborn

Outputs: Tables, charts, heatmaps, and summary statistics.
