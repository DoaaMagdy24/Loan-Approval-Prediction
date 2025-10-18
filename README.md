# Loan Approval Prediction

> Predict loan approval status using applicant financial and demographic features.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-000000?style=for-the-badge&logo=seaborn&logoColor=white)

## 📊 Dataset
The loan_approval_dataset.csv contains comprehensive financial and demographic information used for loan eligibility assessment:
- Customer Demographics: Age, education level, employment status
- Financial Metrics: Income, loan amount, credit history, existing liabilities
- Loan Characteristics: Term, amount, purpose
- Target Variable: Loan status (Approved/Rejected)

## 🧮 Methodology
- Data Preprocessing: Encoded categorical variables
- Exploratory Data Analysis: Visualized feature distributions and correlations
- Feature Engineering: Selected most relevant features using correlation analysis
- Class Imbalance Handling: Applied SMOTE oversampling to balance the dataset
- Model Training: Compared Logistic Regression and Decision Tree classifiers
- Evaluation: Assessed performance using precision, recall, F1-score, and accuracy

## 📈 Results

### Logistic Regression (After SMOTE)

| Class      | Precision | Recall | F1-Score | Support |
|------------|-----------|--------|----------|---------|
| Approved   | 0.95      | 0.94   | 0.95     | 531     |
| Rejected   | 0.91      | 0.92   | 0.91     | 323     |
| **Accuracy** | —       | —      | **0.93** | **854** |

✅ Strong baseline performance  
✅ High reliability for both classes  
✅ Ideal for regulated environments requiring model transparency

### Decision Tree Classifier (After SMOTE)

| Class      | Precision | Recall | F1-Score | Support |
|------------|-----------|--------|----------|---------|
| Approved   | 0.98      | 0.98   | 0.98     | 531     |
| Rejected   | 0.97      | 0.96   | 0.96     | 323     |
| **Accuracy** | —       | —      | **0.97** | **854** |

✅ **4% higher accuracy** than Logistic Regression  
✅ Near-perfect detection of approved loans  
✅ Captures complex decision rules (e.g., “high income + low CIBIL → reject”)
