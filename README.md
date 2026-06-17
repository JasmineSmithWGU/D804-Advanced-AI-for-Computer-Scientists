Advanced AI for Computer Scientists: Student Performance Prediction Using Bayesian Networks
Project Overview

This project was completed as part of the Master of Science in Computer Science program at Western Governors University (WGU) for the course D804 – Advanced AI for Computer Scientists.

The objective of this project was to develop and evaluate an artificial intelligence solution capable of predicting student performance using probabilistic reasoning techniques. A Bayesian Network model was implemented to analyze relationships between academic, demographic, and behavioral factors and their impact on student outcomes.

Business Problem

Educational institutions collect large amounts of student data but often struggle to identify factors that influence academic success. The goal of this project was to build a predictive model that could help identify patterns associated with student performance and support data-driven decision-making.

Dataset

The dataset contains information related to student demographics, study habits, and academic performance.

Example features include:

Study time
Attendance
Previous grades
Family support
Internet access
Extracurricular activities
Technologies Used
Python
Pandas
NumPy
Scikit-learn
pgmpy
Jupyter Notebook
Matplotlib
Methodology
1. Data Preparation
Cleaned missing and inconsistent values
Transformed categorical variables
Discretized continuous variables for Bayesian modeling
Performed exploratory data analysis
2. Model Development
Designed a Bayesian Network structure
Defined relationships between predictor variables
Trained the model using Maximum Likelihood Estimation (MLE)
Generated probabilistic predictions
3. Model Evaluation
Tested model performance using unseen data
Evaluated prediction accuracy
Analyzed conditional probability outcomes
Interpreted model behavior and decision pathways
Results

The Bayesian Network successfully identified probabilistic relationships among key student performance factors and demonstrated the ability to predict academic outcomes based on available data.

Key findings included:

Study habits significantly influenced performance predictions.
Academic history was a strong predictor of future outcomes.
Multiple factors interacted to impact student success rather than a single variable alone.
Ethical Considerations

This project considered several ethical concerns related to artificial intelligence:

Potential bias within training data
Fairness in predictive decision-making
Responsible use of student information
Transparency and explainability of AI models
Repository Structure
├── data/
├── notebooks/
├── src/
├── models/
├── results/
├── README.md
└── requirements.txt
Future Improvements
Compare Bayesian Networks with other machine learning models
Expand dataset size and diversity
Implement automated hyperparameter optimization
Deploy the model as an interactive web application
Author

Jasmine Smith

M.S. Computer Science – Artificial Intelligence & Machine Learning

Western Governors University
