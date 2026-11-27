# Diabetes Disease Prediction for the Age Group Between 20 to 60 Using Machine Learning Flask Web Application

## Project Overview

This is our final-year B.Tech Computer Science and Engineering capstone project developed at SR University.

The project focuses on building a Machine Learning-based web application that provides an educational diabetes-related risk estimate for individuals aged between 20 and 60 years.

The application uses five input parameters and a trained Linear Support Vector Machine (SVM) model integrated with a Flask web application.

**Note:** This application is an academic prototype for educational risk estimation. It is not a medical diagnostic tool and does not replace professional medical advice or laboratory testing.

## Project Details

- **University:** SR University, Warangal
- **Department:** Computer Science and Engineering
- **Project Guide:** Dr. K. Deepa
- **Academic Year:** 2026–2027
- **Project Type:** B.Tech Final-Year Capstone Project

## Project Team

1. Suryadevara Rishaak
2. Nasani Sai Pavan
3. Mulkuri Rohith
4. Bakki Sai Sreeyesh
5. Bhushetty Bharathkumar

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML
- CSS
- JavaScript
- Joblib
- Pytest
- GitHub
- Render

## Dataset

We used the Pima Indians Diabetes Dataset.

- Original records: 768
- Records retained after age filtering: 741
- Records excluded: 27
- Training records: 592
- Testing records: 149

### Selected Input Features

1. Glucose
2. BMI
3. BloodPressure
4. Insulin
5. Age

The target variable is `Outcome`.

## Methodology

1. Dataset loading and age filtering (20–60).
2. Replacing invalid zero values in selected health columns with missing values.
3. Feature and target selection.
4. Stratified 80:20 train-test split.
5. Median imputation within training folds.
6. Training and comparison of three machine learning algorithms.
7. Model selection using 5-fold stratified cross-validation.
8. Saving the selected trained pipeline using Joblib.
9. Flask web application integration.
10. Input validation and risk prediction.

## Machine Learning Algorithms

We compared:

- Logistic Regression
- Linear Support Vector Machine (SVM)
- Random Forest

**Selected Model:** Linear SVM

It achieved the highest mean cross-validation F1-score of 64.46%.

## Model Performance

Final Linear SVM performance on the 149-record holdout test set:

| Metric | Result |
|---|---:|
| Accuracy | 77.85% |
| Precision | 74.36% |
| Recall | 55.77% |
| F1-Score | 63.74% |

## Web Application Workflow

User Input → Flask Application → Input Validation → Saved ML Pipeline → Prediction → Result Display

The complete trained pipeline is saved as `diabetes_model.pkl` and loaded into the Flask application using Joblib.

## Project Links

- **Live Web Application:** https://diabetes-risk-prediction-kf1g.onrender.com
- **Medium Blog:** https://medium.com/@saipavannasani/my-journey-from-learning-to-building-a-diabetes-disease-prediction-web-application-using-machine-f2bfaafe945c
- **Project Explanation Video:** [Add your video link here]

## Repository Contents

This repository contains the project report, presentation, poster, source-code archive, and project demonstration video or its external link.

## Acknowledgement

We sincerely thank SR University, the Department of Computer Science and Engineering, and our project guide Dr. K. Deepa for their guidance and support throughout this project.

---

**Project developed as part of our B.Tech Final-Year Capstone Project at SR University.**
