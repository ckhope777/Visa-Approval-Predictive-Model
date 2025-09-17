# Visa-Approval-Predictive-Model
A machine learning project to predict U.S. visa approval outcomes using applicant data. The model helps automate and streamline the visa certification process by identifying key factors that influence visa status and providing actionable insights for applicants.

## Project Overview ##
This project analyzes visa application data to build a predictive model that determines whether a visa should be certified or denied. The goal is to assist EasyVisa in making data-driven decisions, reducing manual effort, and improving the efficiency and transparency of the visa approval process.

### Problem Statement ###
The visa approval process is often complex, time-consuming, and subjective. EasyVisa aims to leverage machine learning to:
 - Predict visa approval outcomes accurately.
 - Identify the most important features influencing visa decisions.
 - Provide recommendations to applicants to improve their profiles.

### Approach ###
**1. Data Understanding & Preprocessing:**
  - Loaded and explored the dataset containing features like education, experience, job title, country of citizenship, etc.
  - Handled missing values, encoded categorical variables, and scaled numerical features.

**2. Exploratory Data Analysis (EDA):**
  - Visualized the distribution of target and feature variables.
  - Identified correlations and patterns influencing visa status.

**3. Feature Engineering:**
  - Created new features like experience_to_education_ratio, total_required_experience, etc.
  - Used one-hot encoding for categorical variables.

**4. Model Building:**
  - Trained multiple classification models including:
    - Logistic Regression
    - Decision Trees
    - Random Forest
    - XGBoost
  - Performed hyperparameter tuning using GridSearchCV.

**5. Model Evaluation:**
  - Used metrics like accuracy, precision, recall, F1-score, and ROC-AUC.
  - Selected the best-performing model based on cross-validation.

**6. Feature Importance:**
  - Extracted and visualized the top features influencing visa approval (e.g., education level, job experience, region of employment).

**7. Recommendation System:**
  - Built a function to recommend whether a visa should be certified or denied for a given applicant profile.
  - Provided actionable feedback for denied cases (e.g., "Gain more experience," "Higher education required").

### Key Features ###
 - Predictive Model: Accurately classifies visa applications into Certified or Denied.
 - Recommendation Engine: Suggests improvements for applicants to increase approval chances.
 - Interactive Visualizations: Uses plots and charts to illustrate data insights.

### Tech Stack ###
 - Python
 - Pandas, NumPy
 - Scikit-learn
 - XGBoost
 - Matplotlib
 - Seaborn
