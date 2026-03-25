# Waze Churn Prediction (Machine Learning)

## Project Overview

This project analyzes user behavior data from Waze to understand patterns associated with user churn and build a machine learning model to predict users at risk of leaving the platform.

This is an advanced version of a churn analysis project, extending exploratory data analysis with feature engineering and predictive modeling.

---

## Business Problem

User churn impacts growth and long-term engagement. Identifying users likely to churn allows businesses to take proactive steps to retain them.

---

## Key Questions

- What behaviors distinguish churned users from retained users?
- Does engagement consistency affect churn?
- Are high-intensity drivers more likely to churn?
- Can we predict churn using behavioral data?

---

## Dataset

- ~15,000 users
- Behavioral features: sessions, drives, activity days, distance, duration
- Target variable: **label** (retained vs churned)

---

## Data Preparation

- Removed missing values from the target variable
- Created new behavioral features:
  - engagement_ratio = sessions / activity_days
  - driving_intensity = drives / driving_days
  - avg_km_per_drive
  - avg_minutes_per_drive
- Handled division-by-zero and infinite values

---

## Exploratory Data Analysis

Key findings:

- Churned users show **high-intensity but inconsistent usage**
- Retained users show **stable and consistent engagement**
- Long-distance and high-duration driving are linked to churn

---

## User Segmentation

Users were grouped into:

- Low Engagement Users (highest churn risk)
- High Intensity Drivers (moderate risk)
- Regular Users (lowest churn risk)

---

## Machine Learning Model

A **Random Forest Classifier** was used to predict churn.

### Performance:

- Accuracy: **80%**
- Strong performance on retained users (Recall: 95%)
- Weak performance on churned users (Recall: 11%)

### Key Insight:

The model struggles to detect churn due to **class imbalance**, where retained users dominate the dataset.

---

## Feature Importance

Top predictors of churn:

- Engagement ratio
- Driving intensity

These show that **inconsistent usage is a strong signal of churn**.

---

## Business Recommendations

- Target low-engagement users with retention campaigns
- Improve onboarding experience
- Personalize features for high-intensity users
- Monitor engagement consistency as an early warning signal

---

## Limitations & Improvements

- Class imbalance affects model performance
- Future improvements:
  - Apply SMOTE or class weighting
  - Try other models (Logistic Regression, XGBoost)
  - Optimize for recall on churned users

---

## Tools Used

- Python
- Pandas & NumPy
- Seaborn & Matplotlib
- Scikit-learn

---

## Conclusion

This project demonstrates how behavioral data and machine learning can be used to understand and predict user churn. While the current model has limitations, it provides a strong foundation for improving churn prediction systems.

---

## Author

**Koketso Mathebe**  
Aspiring Data Analyst | Python | Machine Learning
