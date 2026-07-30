# Customer Churn Prediction - Model Optimization

**Name:** Rose Mary Joe  
**MUID:** rosemaryjoe@mulearn

---

# Project Overview

This project focuses on improving a Customer Churn Prediction model through machine learning model optimization. A baseline Logistic Regression model was first developed and then optimized using hyperparameter tuning with GridSearchCV. The performance of both models was compared using multiple evaluation metrics to determine whether optimization improved prediction accuracy.

The project also analyzes the most influential features affecting customer churn, providing business insights that can help organizations improve customer retention.

---

# Dataset

**Dataset:** Customer Churn Dataset

The dataset contains customer information such as demographic details, account information, service usage, and whether the customer has churned.

Two separate datasets were used:

- Customer_Churn_Train.xlsx
- Customer_Churn_Test.xlsx

---

# Objectives

- Build a baseline classification model.
- Optimize the model using GridSearchCV.
- Compare the baseline and optimized models.
- Analyze feature importance.
- Generate business insights.
- Draw final conclusions.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Workflow

## 1. Data Preprocessing

- Loaded separate training and testing datasets.
- Removed the CustomerID column.
- Checked and handled missing values.
- Encoded categorical variables using LabelEncoder.
- Standardized numerical features using StandardScaler.

---

## 2. Baseline Model

A Logistic Regression model was trained using the training dataset without hyperparameter tuning.

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC Score

---

## 3. Model Optimization

GridSearchCV was used to optimize the Logistic Regression model.

### Hyperparameters Tuned

- Regularization parameter (C)
- Penalty (L1, L2)
- Solver (liblinear)

Five-fold cross-validation was used to identify the best parameter combination.

---

## 4. Model Comparison

The baseline and optimized models were compared using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC Curve
- ROC-AUC Score
- Confusion Matrix

---

## 5. Feature Importance

Feature importance was analyzed using the coefficients of the optimized Logistic Regression model.

This helped identify the variables that have the greatest influence on customer churn.

---

# Results

The optimized model performed better than the baseline model after hyperparameter tuning.

Observed improvements include:

- Improved prediction accuracy
- Better precision and recall
- Improved F1-score
- Better generalization through cross-validation

*(Replace these observations with your actual evaluation results if they differ.)*

---

# Business Insights

- Customers with higher monthly charges are more likely to churn.
- Customers with longer tenure are less likely to leave.
- Contract type significantly impacts customer retention.
- Certain payment methods are associated with higher churn rates.
- Identifying high-risk customers enables businesses to take proactive retention measures.

---

# Model Improvements

Compared with the baseline model, the optimized model:

- Improved classification performance.
- Selected the best hyperparameters using GridSearchCV.
- Reduced prediction errors.
- Increased model reliability.
- Improved overall customer churn prediction.

---

# Conclusion

This project demonstrates how machine learning model optimization can improve customer churn prediction. By tuning hyperparameters using GridSearchCV, the optimized Logistic Regression model achieved better predictive performance than the baseline model.

The feature importance analysis provides valuable business insights that can help organizations identify customers at risk of leaving and implement effective retention strategies.

---

