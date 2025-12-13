# ml-project1-premium-prediction
A machine learning project from CodeBasics ML Course that predicts health insurance premium based on user details using Streamlit.
# Project Overview
This project builds a machine learning model to estimate health insurance premiums using features such as:
Age
BMI category
Number of dependants
Region
Smoking status
Employment status
Medical history risk score
Genetical risk
Insurance plan
A Streamlit app is created for users to input details and get a predicted premium in real time.
# Tech Stack
Python
Scikit-learn
Pandas, NumPy
Joblib
Streamlit
Git/GitHub
# Project Folder Structure
ML/
   model_rest.joblib  
   model_young.joblib  
   scaler_rest.joblib  
   scaler_young.joblib  
project.py  
prediction_helper.py  
requirements.txt  
README.md  
# Installation Guide
git clone <https://github.com/a03m06/ml-project1-premium-prediction>
cd ml-project1-premium-prediction
pip install -r requirements.txt
streamlit run project.py
# How the model works
Train/test split
Feature encoding
Risk score calculation
Separate models for young vs rest
# Challenges & Learnings
Handling categorical variables
Choosing the right model
Normalizing risk score
Deploying with Streamlit
Managing Git/GitHub workflow

