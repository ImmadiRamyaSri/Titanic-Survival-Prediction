# Titanic Survival Prediction 🚢

## About the Project
Predicting survival of Titanic passengers 
using Machine Learning based on 
passenger details like age, sex, class etc.
Built while learning Classification 
through Andrew Ng's ML Specialization.

## Dataset
- Source: titanic_survival_predictions.csv
- 891 passengers
- 12 features including age, sex, class, fare

## Features Used
- Sex, Pclass, Title
- Fare, Is_alone
- Embarked, Age

## Feature Engineering Applied
- Title      → extracted from Name column
- Is_alone   → derived from Family_size
- Family_size → SibSp + Parch + 1

## Model Used & Results
| Metric | Score |
|---|---|
| Algorithm | Logistic Regression |
| Accuracy | 78.77% |
| ROC AUC Score | 0.781 |
| Precision (Died) | 0.82 |
| Precision (Survived) | 0.74 |
| Recall (Died) | 0.82 |
| Recall (Survived) | 0.74 |
| F1 Score | 0.78 |

## Confusion Matrix
| | Predicted Died | Predicted Survived |
|---|---|---|
| Actually Died | 86 (correct) | 19 (wrong) |
| Actually Survived | 19 (wrong) | 55 (correct) |

## Feature Importance
1. Sex      → most important (2.1)
2. Pclass   → second most important (1.0)
3. Title    → engineered feature (0.45)
4. Is_alone → travelling alone affected survival (0.35)
5. Embarked → port of boarding (0.28)
6. Age      → low importance (0.05)
7. Fare     → almost zero (0.02)

## Key Findings
- Females survived more than males
- 1st class passengers survived more
- Passengers not travelling alone survived more
- "Women and children first!" rule proved by data!
- Sex is the single most important feature
- Pclass already captures wealth → Fare becomes redundant

## Comparison
| | Score |
|---|---|
| Random Guessing | 50% |
| Our Model | 78.77% |
| Improvement | +28.77% |

## Libraries Used
- Python
- Pandas, Numpy
- Scikit-learn
- Matplotlib, Seaborn

## Steps Followed
1. Data Loading
2. Exploratory Data Analysis
3. Data Visualization
4. Data Cleaning
5. Feature Engineering
6. Encoding
7. Feature Selection using Heatmap
8. Train Test Split
9. Feature Scaling
10. Model Building - Logistic Regression
11. Model Evaluation
12. Visualization - Confusion Matrix and Feature Importance

## Limitations
- Label Encoding used for Title and Embarked
  One Hot Encoding would be more accurate!
- Model predicts Died better than Survived
  due to class imbalance

## Future Improvements
- One Hot Encoding for Title and Embarked
- Random Forest after Andrew Ng Course 2
- XGBoost after Andrew Ng Course 2
- Handle class imbalance
- Target accuracy → 85%+

## Author
Ramya Sri Lalitha
B.Tech Computer Science & Engineering
GitHub: github.com/ImmadiRamyaSri