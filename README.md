Small Business Creditworthiness and Loan Default Prediction

1. Project Overview

This project focuses on analyzing small business financial data and developing a Machine Learning model to predict the possibility of loan default within 12 months.

The project uses business-related financial information such as annual revenue, monthly expenses, requested loan amount, owner credit score, business age, cash reserves, and monthly transactions.

The main goal is to understand the factors associated with loan default and compare different Machine Learning classification algorithms to predict whether a business is likely to default on its loan.

2. Project Objectives

- Understand and preprocess small business financial data.
- Identify and handle missing values.
- Explore financial and business-related features.
- Analyze relationships between business characteristics and loan defaults.
- Visualize important patterns using graphs.
- Build Machine Learning classification models.
- Predict whether a business will default within 12 months.
- Compare model performance using evaluation metrics.
- Identify a suitable model based on the evaluation results.

3. Dataset

- Dataset: Small Business Creditworthiness Dataset
- File used: "creditworthiness_raw_sample.csv"

The dataset contains 120 small business records and 12 columns.

The dataset includes information such as:

- Business ID
- Annual Revenue (USD)
- Monthly Expenses (USD)
- Requested Loan Amount (USD)
- Business Age (Years)
- Owner Credit Score
- Late Payments in the Last 12 Months
- Cash Reserves (USD)
- Industry
- Tax Returns Availability
- Monthly Transactions
- Default Within 12 Months (Target Variable)

Target Variable: "default_within_12m"

- "0" – No Default
- "1" – Default

4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

5. Project Workflow

    1. Load the business creditworthiness dataset.
    2. Inspect the dataset and understand its structure.
    3. Identify missing values.
    4. Perform data cleaning and preprocessing.
    5. Handle missing numerical and categorical values.
    6. Apply feature encoding and scaling.
    7. Perform Exploratory Data Analysis (EDA).
    8. Analyze correlations between features and loan defaults.
    9. Separate input features and target variables.
   10. Split the dataset into training and testing sets.
   11. Train different Machine Learning classification models.
   12. Evaluate and compare model performance.
   13. Visualize the model comparison results.

6. Machine Learning Algorithms

The project implements four Machine Learning classification algorithms.

   1. Logistic Regression

Logistic Regression is used to predict the probability of a business defaulting on its loan. It is a classification algorithm suitable for binary prediction problems.

   2. Decision Tree Classifier

Decision Tree uses a tree-like structure to make predictions based on business financial features and decision rules.

   3. Random Forest Classifier

Random Forest combines multiple decision trees to improve prediction performance and reduce overfitting.

   4. Support Vector Machine (SVM)

SVM identifies an optimal decision boundary to classify businesses into default and non-default categories. The project uses an RBF kernel.

7. Exploratory Data Analysis

The EDA examines:

- Distribution of business financial features.
- Missing values in the dataset.
- Business revenue and monthly expenses.
- Owner credit scores.
- Business age and cash reserves.
- Late payment patterns.
- Distribution of default and non-default records.
- Correlation between numerical features and loan defaults.

Visualizations are used to understand the relationships between financial characteristics and loan default behavior.

8. Project Structure

ML_CASE_STUDY/
│
├── case_study.pdf
│
├── casestudy.ipynb
│
└── README.md

File Description:

- "case_study.pdf" – Project case study documentation.
- "casestudy.ipynb" – Jupyter Notebook containing data preprocessing, EDA, model training, evaluation, and visualizations.
- "README.md" – Project overview and documentation.

9. Results

The project successfully trains and evaluates four Machine Learning classification models.

The test-set performance comparison is shown below:

Algorithm| Accuracy
Logistic Regression| 75.00%
Decision Tree| 66.70%
Random Forest| 62.50%
SVM| 62.50%

Logistic Regression achieved the highest test accuracy of 75% in the recorded experiment.

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

The results help compare the classification performance of different algorithms.

10. Limitations

- The dataset contains only 120 business records.
- The model's performance depends on the quality and quantity of the available data.
- The dataset may not represent all types of businesses.
- The models are trained using a limited sample.
- Predictions may not generalize to real-world loan applications.
- The model should not be used as the sole basis for actual loan approval decisions.

11. Future Enhancements

- Collect a larger and more diverse business financial dataset.
- Explore additional financial and economic features.
- Improve model performance through hyperparameter tuning.
- Apply cross-validation for more reliable evaluation.
- Explore advanced classification algorithms.
- Develop a simple web-based prediction interface.
- Deploy the trained model for demonstration purposes.

12. Conclusion

This project demonstrates how Machine Learning techniques can be applied to small business creditworthiness analysis and loan default prediction.

Through data preprocessing, Exploratory Data Analysis, model training, and performance evaluation, four classification algorithms were compared.

Logistic Regression achieved the highest test accuracy in the recorded experiment.

The project provides a foundation for understanding financial data analysis and developing predictive models for business credit risk assessment.

---

Author

Kavili Sumanjali

B.Tech – Computer Science and Engineering (Data Science)

GitHub: https://github.com/KAVILI-SUMANJALI
