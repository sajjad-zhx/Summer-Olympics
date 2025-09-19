Olympics Data Analysis & Medal Prediction

Project Overview

This project explores Olympics medal data to uncover historical trends and build a machine learning model to predict medal outcomes (Gold, Silver, Bronze).

Using data analysis, visualization, and ML techniques, we highlight participation growth, country dominance, gender evolution, and sport specialization across Olympic history.

🎯 Problem Statement

Analyze Olympic history to find patterns in hosting, participation, and medal wins.

Understand country dominance, gender balance, and sport growth.

Build a predictive model to classify medal type (Gold/Silver/Bronze).

⚙️ Tools & Libraries

Python

Pandas, NumPy → Data handling

Matplotlib, Seaborn → Data visualization

Scikit-learn → Machine Learning (Logistic Regression, Random Forest)

📂 Dataset

Source: Olympic medal records dataset (15K+ rows)

Columns include:

Year, City, Country, Sport, Event, Athlete, Gender, Medal

🛠️ Approach

Data Cleaning & Preparation

Removed nulls, fixed datatypes

Encoded categorical features (Country, Sport, Gender, Event)

Exploratory Data Analysis (EDA)

Trends in medals over time

Gender participation growth

Country dominance & sport specialization

Visualization

Line charts, bar plots, heatmaps, pie charts

Machine Learning

Logistic Regression → ~34% accuracy

Random Forest → ~53% accuracy (best model)

Feature importance analysis

📊 Key Insights

Medals Over Time: Increasing medal count, especially post-1950s.

Gender Trends: Women’s participation grew rapidly after 1980.

Country Dominance: USA, Russia, China top medal winners.

Sports Popularity: Athletics & Swimming dominate medal tallies.

ML Results: Random Forest predicts medal type with ~53% accuracy.

📈 Results

Random Forest Classification Report

Bronze → Precision: 0.53, Recall: 0.52

Gold → Precision: 0.52, Recall: 0.62

Silver → Precision: 0.54, Recall: 0.45

Feature Importance:

Country

Sport

Gender

Event Type

🚀 Future Scope

Expand dataset to include non-winners → predict win/no-win.

Apply hyperparameter tuning for Random Forest.

Explore deep learning models for improved accuracy.

Build a Streamlit dashboard for interactive exploration.

- made by Sajjad Ali

