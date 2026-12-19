# 30-Day Patient Readmission Prediction

## Project Overview

This project focuses on developing machine learning models to predict the likelihood of a patient being readmitted to hospital within 30 days of discharge.

Using patient admission data, the project applies data science techniques to explore patterns associated with hospital readmissions and evaluate how predictive modelling can support data-driven healthcare decision-making.

The project follows a structured machine learning workflow, from data preparation and exploratory data analysis to feature selection, model development, hyperparameter tuning and final evaluation.

## Project Objectives

- Explore patient admission data to identify patterns associated with readmission.
- Assess and prepare the dataset for machine learning.
- Perform exploratory data analysis (EDA) to understand patient characteristics and readmission trends.
- Identify relevant features that may contribute to readmission prediction.
- Develop and compare different classification models.
- Evaluate model performance using appropriate classification metrics.
- Discuss the potential value and limitations of predictive analytics in healthcare.

## Dataset Description

The dataset contains **3,000 patient admission records** and the following variables:

| Feature | Description |
|---|---|
| Patient ID | Unique patient identifier |
| Age | Patient age |
| Gender | Patient gender |
| Admission Type | Type of hospital admission |
| Length of Stay | Number of days spent in hospital |
| Number of Diagnoses | Number of recorded diagnoses |
| Blood Pressure | Patient blood pressure |
| Blood Sugar Levels | Patient blood sugar measurement |
| Previous Admissions | Number of previous hospital admissions |
| Readmission | Target variable indicating readmission (Yes/No) |

**Target variable:** `Readmission`

The dataset contains two outcome classes:
- No readmission: 2,134 records (71.1%)
- Readmission: 866 records (28.9%)

## Technologies and Tools

- **Python** – Programming language
- **Databricks** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computing
- **Matplotlib & Seaborn** – Data visualisation
- **Scikit-learn** – Machine learning and model evaluation

## Project Workflow

### 1. Data Preprocessing
- Dataset inspection and quality assessment.
- Missing-value and duplicate checks.
- Validation of data types and values.
- Categorical variable encoding.
- Numerical feature scaling where appropriate.
- Stratified training and testing split.
- Prevention of data leakage through preprocessing pipelines.

### 2. Exploratory Data Analysis (EDA)
- Analysis of readmission class distribution.
- Univariate analysis of patient characteristics.
- Comparison of patient features against readmission outcomes.
- Correlation analysis.
- Visualisation of relevant trends and relationships.

### 3. Feature Selection
- Statistical testing of numerical and categorical features.
- Mutual information analysis.
- Feature importance assessment.
- Identification of potentially redundant variables.
- Evaluation of relevant predictors for model development.

### 4. Model Development
The following classification approaches are considered:

- Dummy Classifier (baseline)
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### 5. Model Tuning
Hyperparameter optimisation is performed using cross-validation and search techniques to improve model performance and identify suitable model configurations.

### 6. Model Evaluation
Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve
- Precision-Recall Curve

The evaluation considers the importance of identifying patients who may be at risk of readmission while also assessing the number of incorrect predictions.

## Key Considerations

- Patient ID is excluded from predictive modelling.
- The test dataset is reserved for final model evaluation.
- Class imbalance is considered during model development.
- Preprocessing is performed within machine learning pipelines to reduce data leakage.
- Model performance is assessed using multiple metrics rather than accuracy alone.

## Project Status

**Status:** Machine Learning Project – Development and Evaluation

The project follows a structured workflow covering data preparation, exploratory analysis, feature selection, model development, tuning and evaluation.

Final model performance and findings should be updated here once the notebook analysis is complete.

## Limitations and Ethical Considerations

This project is an educational predictive analytics exercise based on a retrospective dataset.

The results should not be interpreted as a clinically validated prediction system. Further validation using representative hospital data, clinical expertise, fairness assessments and appropriate governance would be required before any real-world healthcare application.

## Author

**Tlhabanedi Lekganyane**

Bachelor of Engineering Technology in Mechanical Engineering

Interested in Data Analytics, Machine Learning, Process Improvement and Data-Driven Decision-Making.

---

*This project demonstrates the application of machine learning techniques to a healthcare-related problem and explores how data analytics can contribute to better-informed decision-making.*
