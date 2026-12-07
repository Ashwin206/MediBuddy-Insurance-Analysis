# MediBuddy Insurance Analysis (Capstone Project 2)

Analysis of 1,338 insurance policies and a machine learning model to predict the amount spent (charges in INR).

Video to Project : https://drive.google.com/file/d/1wdEV2y9xGGeHiMAr2fbv_5jjEuEcjE4_/view?usp=sharing

## Files
- Jupyter notebook: analysis, charts and model
- Two Excel files: price data and personal details, merged on Policy no.

## Key findings
- Average spend per policy: INR 13,270 (median INR 9,382)
- Smoking is the biggest factor: smokers claim about 3.8 times more
- Claims rise with age and with BMI, especially for obese smokers
- Gender and region make little difference; dependents only slightly

## Model
- Compared Linear Regression, Ridge, Random Forest and Gradient Boosting
- Tuned Random Forest and Gradient Boosting using GridSearchCV
- Final model: Gradient Boosting (Test R2 0.876, MAE about INR 2,525)

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn, Google Colab

## How to run
Open the notebook in Google Colab, upload both Excel files, then choose Runtime > Run all.

## Demo video
Add link here
