**Assignment 6 - LinearRegression**

**Project Overview**
This project aims to predict mobile phone prices based on hardware specifications such as RAM, camera quality, battery power, and screen resolution using Linear Regression.

The project involves Exploratory Data Analysis (EDA), feature selection, model training, and performance evaluation.

**Objectives**

Explore and analyze the mobile price dataset.

Identify features strongly related to Price.

Apply SelectKBest to select the top 4 relevant features.

Build a Linear Regression model.

Evaluate model accuracy using regression metrics.

**Technologies Used**
Python

Pandas & NumPy

Matplotlib & Seaborn

Scikit-learn

Jupyter Notebook / Google Colab

**Project Workflow**
1. Exploratory Data Analysis
   
Examined dataset structure, missing values, and statistical summaries.
Created a correlation heatmap focused on Price.
Visualized relationships using scatter plots.
Identified the top 4 relevant features using SelectKBest.

2. Data Preparation
   
Selected Price as the target variable.
Used the selected features as input variables.
Split the dataset into 80% training and 20% testing.

3. Model Building
   
Built a Linear Regression model using Scikit-learn.
Trained the model on training data.
Predicted mobile prices using testing data.

**Model Evaluation**
The model achieved 85% R² on testing data, explaining approximately 85% of the variation in mobile prices.
Testing MAE of 246.33 indicates the average absolute prediction error.
The small difference between training and testing results suggests reasonable generalization.
All four coefficients are positive, indicating that increasing these features increases the predicted mobile price, assuming other features remain constant.

**Future Improvements**
Perform feature engineering and outlier analysis.
Compare Linear Regression with Random Forest and Gradient Boosting.
Analyze residuals to identify prediction errors.

**Conclusion**
The Linear Regression model achieved a testing R² score of 85%, demonstrating good predictive performance.
The model successfully identified relationships between mobile specifications and prices, with opportunities for further improvement through feature engineering and advanced regression techniques.
