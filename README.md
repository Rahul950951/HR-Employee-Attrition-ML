# HR Employee Attrition Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-1.3%2B-orange)
![NumPy](https://img.shields.io/badge/NumPy-1.21%2B-yellow)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0%2B-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview
Employee attrition is a major challenge for organizations as it leads to loss of experienced talent and increases hiring and training costs.  
This project uses machine learning techniques to analyze employee data and predict whether an employee is likely to leave the organization.

The objective is to help HR teams identify high-risk employees and take preventive actions.

---

## Dataset
- Records: ~12,000 (after removing duplicates)
- Features: 10 original features
- Target variable: `left` (0 = Stayed, 1 = Left)

### Key Features
- Satisfaction level
- Average monthly working hours
- Time spent in the company
- Promotion in last 5 years
- Department
- Salary level

---

## Exploratory Data Analysis (EDA)
- Checked missing values and duplicates
- Analyzed attrition patterns across departments
- Studied relationship between satisfaction level and working hours
- Observed class imbalance (moderate)

---

## Data Preprocessing
- Removed duplicate records
- One-hot encoded categorical features (Department, Salary)
- Used class weighting instead of SMOTE to handle imbalance
- Split data into training and testing sets (80:20)

---

## Machine Learning Models
### Logistic Regression (Baseline)
- Class weight: balanced
- Accuracy: ~78%
- ROC-AUC: ~0.83

### Random Forest Model (Baseline)
- Class weight: balanced
- Accuracy: ~99%
- ROC-AUC: ~0.98

### Decision Tree Classifier
- Max depth: 5
- Accuracy: ~97%
- ROC-AUC: ~0.96
- Strong performance on minority class (employees who left)

---

## Model Evaluation Metrics
- Confusion Matrix
- Precision, Recall, F1-score
- ROC-AUC Curve

ROC-AUC was used as the primary evaluation metric due to class imbalance.

---

## Key Insights
- Low satisfaction and high working hours strongly correlate with employee exit
- Employees with no recent promotions have higher attrition risk
- Decision Tree captured non-linear patterns better than Logistic Regression

---

## Conclusion
The Decision Tree model outperformed Logistic Regression and demonstrated strong predictive capability.  
This model can help HR departments identify employees at risk of leaving and design effective retention strategies.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

## Author
Rahul Kumar

