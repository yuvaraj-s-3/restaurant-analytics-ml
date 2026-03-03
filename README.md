# restaurant-analytics-ml
# Restaurant Data Analysis and Machine Learning

This repository contains the completed tasks for the **Machine Learning Internship Program**, focusing on restaurant data analysis and predictive modeling using Python.

## 📌 Project Overview

The project involves analyzing a restaurant dataset and applying machine learning techniques to solve real-world problems related to ratings, cuisine classification, and geographical insights.

The following three tasks were completed:

- **Task 1:** Predict Restaurant Ratings (Regression)
- **Task 3:** Cuisine Classification (Classification)
- **Task 4:** Location-Based Analysis (Exploratory Data Analysis)

---

## 📂 Dataset

The dataset contains information about restaurants, including:
- Location details (City, Latitude, Longitude)
- Pricing information
- Votes and ratings
- Cuisine types
- Delivery and booking availability

The dataset was preprocessed separately for each task to avoid data leakage and ensure task-specific feature engineering.

---

## ✅ Task 1: Restaurant Rating Prediction (Regression)

**Objective:**  
Predict the aggregate rating of a restaurant based on available features.

**Approach:**
- Removed irrelevant and leakage-prone features
- Handled missing values and outliers
- Encoded categorical variables
- Trained a Random Forest Regressor
- Reduced overfitting through hyperparameter tuning

**Final Result:**
- Test R² Score ≈ **0.65**
- Model generalized well after controlling tree depth and feature complexity

---

## ✅ Task 3: Cuisine Classification (Classification)

**Objective:**  
Classify restaurants based on their primary cuisine type.

**Approach:**
- Simplified multi-cuisine entries to primary cuisine
- Addressed class imbalance using class weighting
- Trained a Random Forest Classifier
- Evaluated using precision, recall, and F1-score

**Final Result:**
- Accuracy ≈ **0.92**
- Minority class recall improved to **0.97** after handling imbalance

---

## ✅ Task 4: Location-Based Analysis

**Objective:**  
Analyze geographical distribution and pricing patterns of restaurants.

**Analysis Performed:**
- Restaurant count per city
- Average rating and price range by city
- Geographic distribution using latitude and longitude
- Correlation analysis between price range and ratings

**Key Insight:**
- Moderate positive correlation (**≈ 0.44**) between price range and restaurant ratings
- Strong geographic concentration of restaurants in specific regions

---

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Matplotlib
- Scikit-learn


---

## 📌 Conclusion

This project demonstrates practical application of machine learning workflows, including data preprocessing, model evaluation, handling class imbalance, and extracting meaningful business insights from data.

---

## 📬 Contact

For any questions or feedback, feel free to connect:

- **Name:** Yuvaraj S
- **LinkedIn:** https://github.com/yuvaraj-s-3

