# Titanic Survival Prediction 🚢

## About the Project
Predicting survival of Titanic passengers
using Machine Learning based on
passenger details like age, sex, class etc.
Built while learning Classification
through Andrew Ng's ML Specialization.
Improved with Ensemble methods (Random Forest & XGBoost)
achieving the target accuracy of 85%+! 🎉

## Dataset
- Source: titanic_survival_predictions.csv
- 891 passengers
- 12 features including age, sex, class, fare

## Features Used
- Sex, Pclass, Title
- Fare, Is_alone
- Embarked, Age

## Feature Engineering Applied
- Title       → extracted from Name column
- Is_alone    → derived from Family_size
- Family_size → SibSp + Parch + 1

## Models Used & Results

### Model Comparison
| Model | Accuracy | ROC AUC |
|---|---|---|
| Logistic Regression | 78.77% | 0.7811 |
| Random Forest | 83.80% | 0.7811 |
| **XGBoost (