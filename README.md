# Lead Scoring Classification Project

## Overview
This project focuses on building a **Lead Scoring system** that predicts the likelihood of a lead converting into a customer.  
It follows a structured machine learning pipeline, including **Exploratory Data Analysis (EDA)**, **feature engineering**, **outlier handling**, and **model evaluation**.  

The final model is a **RandomForest Classifier**, achieving **92% accuracy** with well-calibrated probabilities.

---

## Project Structure
- **1. Lead Scoring Data - EDA + Feature Engineering + Outlier Analysis.ipynb**  
  - Data cleaning and preprocessing  
  - Handling missing values  
  - Outlier detection and treatment  
  - Feature engineering (encoding, scaling, transformations)

- **2. Lead Scoring Classification Model Diagnosis with Probability Calibration & ROC_AUC + PR Plot.ipynb**  
  - Model performance evaluation  
  - ROC-AUC and Precision-Recall plots  
  - Probability calibration to improve decision thresholds  

- **3. Lead Scoring Classification Model with 92% Accuracy using RandomForest.ipynb**  
  - RandomForest model training  
  - Hyperparameter tuning  
  - Final evaluation (Accuracy, Precision, Recall, F1-score)  

---

## Results
- **Final Model**: RandomForest Classifier  
- **Accuracy**: ~92%  
- **ROC-AUC**: (as reported in diagnosis notebook)  
- **Precision-Recall Performance**: Evaluated and optimized  

The calibrated model provides **better probability estimates**, making it suitable for business decisions where ranking leads by conversion probability is crucial.
