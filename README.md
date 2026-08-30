# Mental Health Score Predictor

A Machine Learning project that predicts a student's **Mental Health Score** using social media usage, lifestyle, academic, and demographic factors.

## 🎯 Objective

The goal of this project is to understand how factors such as **social media usage, sleep, physical activity, study hours, stress level, and daily device usage** are related to students' mental health scores and to build a model for predicting the score.

## 📊 Dataset

**Dataset:** `Student Social Media And Mental Health Impact.csv`

### Key Features

* Age
* Study Hours
* Average Daily Social Media Usage
* Daily Unlocks
* Physical Activity Hours
* Sleep Hours per Night
* Stress Level
* Gender
* Academic Level
* Most Used Platform
* Purpose of Use
* Country

**Target:** `Mental_Health_Score`

## 🔧 Data Preprocessing

The project includes:

* Duplicate removal
* Handling unrealistic/negative values
* Outlier detection using IQR
* Grouping less frequent countries
* Log transformation for skewed features
* Standardization of numerical features
* Ordinal encoding for Stress Level
* One-Hot Encoding for categorical features
* Train-Test Split (70:30)

## 🤖 Models Used

1. **Linear Regression**
2. **Random Forest Regressor**
3. **Tuned Random Forest Regressor** using `RandomizedSearchCV` with 5-fold cross-validation

## 📈 Model Performance

| Model                       |      Test R² | Training R² |          MAE |         RMSE |
| --------------------------- | -----------: | ----------: | -----------: | -----------: |
| Linear Regression           |     0.739794 |    0.723677 |     0.536178 |     0.676032 |
| **Random Forest (Default)** | **0.877589** |    0.980829 | **0.347221** | **0.463681** |
| Random Forest (Tuned)       |     0.865014 |    0.954703 |     0.368902 |     0.486915 |

## 🏆 Best Model

**Random Forest (Default)** performed the best on the test dataset.

* **R² Score:** 0.877589
* **MAE:** 0.347221
* **RMSE:** 0.463681

It achieved the **highest R² and lowest MAE and RMSE** among the three models.

## 🛠️ Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Author
Ayush Raj Patel

M.Tech – Industrial Engineering & Management IIT (ISM) Dhanbad
