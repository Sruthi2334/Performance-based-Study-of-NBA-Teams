# What Separates Champions from Contenders? A Performance-Based Study of NBA Teams

A machine learning and statistical analysis study to identify key factors that distinguish NBA championship-winning teams from high-performing contenders.

## Overview

This project analyzes NBA team performance over multiple seasons to uncover the metrics that contribute most to championship success.

Models used:

* Logistic Regression
* Decision Tree Classifier
* Linear Regression

Statistical methods such as t-test, ANOVA, and Partial F-test are used for feature selection and validation.

## Dataset

NBA team-season data (1996–2023), aggregated at team level with performance metrics such as:

* Points (pts)
* Rebounds (reb)
* Assists (ast)
* Net Rating
* True Shooting Percentage (ts_pct) 

## Methodology

* Data preprocessing and aggregation at team level
* Feature selection using t-test and ANOVA
* Handling class imbalance using class weights
* Model training (2010–2023) and testing on earlier seasons
* Evaluation using accuracy, recall, ROC-AUC

## Results

* Decision Tree achieved **100% recall** for identifying champions
* Logistic Regression achieved **AUC = 0.83**
* Decision Tree achieved **AUC = 0.90**
* Key features for champions:

  * True Shooting Percentage (ts_pct)
  * Net Rating
  * reb × ts_pct (interaction term)
* Key feature for contenders:

  * Rebounds (reb)

## Key Insight

Championship teams are defined by a balance of efficiency and overall performance, while contenders rely heavily on rebounding but lack the efficiency needed to win titles.

## Tech Stack

* Python
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
