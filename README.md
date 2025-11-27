# Game Outcome Prediction using Machine Learning
This project focuses on predicting the outcome of a game using machine learning techniques. The notebook includes exploratory data analysis, feature engineering, model training, model evaluation, and insights derived from the prediction results.

The goal is to build an accurate classification model that can predict whether a game results in a win, loss, or other defined outcome based on historical game data.

## Project Overview
Game prediction is widely used in analytics to understand performance trends and estimate future outcomes. This project processes raw game data, extracts meaningful features, and evaluates several machine learning models to identify the best-performing approach.

## Workflow
1. Import Libraries <br>
Pandas, NumPy, Matplotlib, Seaborn
Scikit-learn (classification models, metrics)<br><br>
2. Load and Inspect Dataset <br>
- Read CSV/data source
- Check structure, missing values, duplicates<br><br>
3. Exploratory Data Analysis<br>
- Description of numerical & categorical features
- Visualization of game outcomes
- Correlation analysis<br><br>
4. Data Preprocessing<br>
- Handle missing values
- Encode categorical variables
- Feature scaling (if required)
- Train-test split<br><br>
5. Model Training <br>
Models typically tested:
- Logistic Regression
- Random Forest
- XGBoost / Gradient Boosting
- K-Nearest Neighbors
- Support Vector Machine <br> <br>
6. Model Evaluation<br>
valuate using:
- Accuracy
- Precision, Recall, F1-score
- Confusion Matrix
- ROC Curve (if binary) <br><br>
7. Feature Importance<br>
Identify which variables contribute most to prediction performance.

## Key Results
* Among all tested models, Gradient Boosting, KNN, and Logistic Regression achieved the highest accuracy, showing stronger performance compared to other algorithms.

* Based on evaluation metrics, these three models also produced the best Precision, Recall, and F1-score, indicating more reliable predictions overall.

* The Confusion Matrix results show that Gradient Boosting, KNN, and Logistic Regression generate the fewest false predictions, making them the most consistent models.

* Gradient Boosting is recommended as the final model because it delivers the best balance of accuracy and evaluation performance.

* The highest accuracy obtained is 73%, which indicates that the model still needs improvement. Enhancing data quality through better preprocessing, such as removing outliers or selecting more relevant features, is recommended to achieve better prediction performance.

## Technologies Used 
* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Machine Learning Classification

## Contact
Created by Winardi <br>
LinkedIn : https://www.linkedin.com/in/winardi-/


