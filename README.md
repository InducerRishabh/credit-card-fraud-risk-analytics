\# Credit Card Fraud Risk Analytics \& Detection



\## 📌 Project Overview



Credit card fraud detection is a highly imbalanced classification problem where fraudulent transactions are rare but costly to miss.



This project analyzes transaction-level patterns, identifies characteristics associated with fraudulent transactions, and compares machine learning models to detect fraud while minimizing false-positive alerts.



The analysis combines exploratory data analysis, statistical analysis, machine learning, and classification-threshold optimization to evaluate the practical trade-off between fraud detection and false alarms.



\---



\## 🎯 Business Problem



Financial institutions need to identify potentially fraudulent transactions without unnecessarily blocking legitimate customers.



Because fraudulent transactions represent only a small proportion of total transactions, accuracy alone can be misleading.



This project therefore focuses on:



\- Precision

\- Recall

\- F1-score

\- PR-AUC

\- ROC-AUC

\- False positives

\- False negatives



\---



\## 📊 Dataset



The dataset contains \*\*284,807 credit card transactions\*\*, including:



\- \*\*492 fraudulent transactions\*\*

\- \*\*284,315 legitimate transactions\*\*

\- \*\*0.173% fraud prevalence\*\*

\- 28 anonymized PCA-transformed features (`V1`–`V28`)

\- `Time`

\- `Amount`

\- `Class` — transaction label



The PCA-transformed variables are anonymized, so they are interpreted statistically rather than assigned specific business meanings.



> \*\*Dataset source:\*\* Kaggle — Credit Card Fraud Detection



The raw dataset is not included in this repository because the CSV file is approximately 143 MB.



\---



\## 🔎 Exploratory Data Analysis



The analysis investigated:



\- Dataset structure and data quality

\- Severe class imbalance

\- Transaction amount distributions

\- Fraud patterns across transaction time

\- Fraud rates across transaction amount segments

\- Relationships between anonymized features and fraud



\### Class Imbalance



Only \*\*0.173% of transactions are fraudulent\*\*, demonstrating the extreme imbalance of the classification problem.



This makes accuracy an unsuitable primary metric because a model could achieve very high accuracy while failing to detect fraud.



\---



\## 💰 Zero-Value Transaction Analysis



Zero-value transactions were analyzed separately after identifying elevated fraud rates in this segment.



| Metric | Result |

|---|---:|

| Zero-value transactions | 1,825 |

| Fraudulent zero-value transactions | 27 |

| Fraud rate | 1.479% |

| Overall fraud rate | 0.173% |

| Relative risk | \*\*8.56×\*\* |



Zero-value transactions therefore showed an observed fraud rate approximately \*\*8.56 times higher\*\* than the overall dataset fraud rate.



\### Business implication



Zero-value transactions could be considered an additional risk signal in a fraud-monitoring workflow and potentially subjected to enhanced review or risk scoring.



This finding represents an association in the dataset and should not be interpreted as a causal relationship.



\---



\## 📈 Statistical Feature Analysis



Feature relationships with fraud were examined using correlation analysis and standardized effect sizes.



Several anonymized PCA components consistently appeared among the strongest fraud-associated variables, particularly:



\- V17

\- V14

\- V12

\- V10

\- V16

\- V3

\- V11

\- V4



Because these are PCA-transformed and anonymized variables, their individual business meanings cannot be directly interpreted.



\---



\## 🤖 Machine Learning



Two classification models were evaluated.



\### 1. Logistic Regression



Logistic Regression was used as an interpretable baseline model with class weighting to account for the severe class imbalance.



\### 2. Random Forest



Random Forest was used to capture non-linear relationships and interactions between features while also applying class weighting.



\---



\## ⚖️ Model Comparison



| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC | False Positives | False Negatives |

|---|---:|---:|---:|---:|---:|---:|---:|

| Logistic Regression | 56.85% | \*\*84.69%\*\* | 68.03% | \*\*0.9721\*\* | 0.7190 | 63 | 15 |

| Random Forest | \*\*87.23%\*\* | 83.67% | \*\*85.42%\*\* | 0.9613 | \*\*0.8669\*\* | \*\*12\*\* | 16 |



\### Model Selection



Random Forest was selected as the preferred model because it provided a substantially better precision–recall trade-off.



Compared with Logistic Regression, Random Forest:



\- Increased fraud precision from \*\*56.85% → 87.23%\*\*

\- Increased F1-score from \*\*68.03% → 85.42%\*\*

\- Increased PR-AUC from \*\*0.7190 → 0.8669\*\*

\- Reduced false positives from \*\*63 → 12\*\*

\- Maintained similar fraud recall (\*\*83.67% vs 84.69%\*\*)



The reduction in false positives represents an \*\*80.95% decrease\*\*.



\---



\## 🎚️ Classification Threshold Optimization



The default probability threshold of 0.50 was not assumed to be optimal.



Different thresholds were evaluated to understand the trade-off between:



\- Fraud detection

\- False-positive alerts

\- Precision

\- Recall

\- F1-score



A threshold of \*\*0.40\*\* was selected for the final Random Forest operating point based on the observed precision–recall/F1 trade-off in the threshold analysis.



\### Final Random Forest Performance



At a threshold of 0.40:



\- \*\*Precision:\*\* 87.23%

\- \*\*Recall:\*\* 83.67%

\- \*\*F1-score:\*\* 85.42%

\- \*\*False positives:\*\* 12

\- \*\*False negatives:\*\* 16



\### Confusion Matrix



| | Predicted Legitimate | Predicted Fraud |

|---|---:|---:|

| Actual Legitimate | 56,852 | 12 |

| Actual Fraud | 16 | 82 |



The model correctly identified \*\*82 of 98 fraudulent transactions\*\* in the test set.



\---



\## 🔬 Feature Importance



Random Forest feature importance identified the following as the strongest predictive features:



| Rank | Feature | Importance |

|---:|---|---:|

| 1 | V14 | 0.1812 |

| 2 | V4 | 0.1173 |

| 3 | V10 | 0.1083 |

| 4 | V12 | 0.0981 |

| 5 | V17 | 0.0878 |



The top five features accounted for approximately \*\*59.3%\*\* of the model's total impurity-based feature importance.



> Feature importance indicates predictive contribution within the model and should not be interpreted as causality.



\---



\## 💡 Key Business Insights



\### 1. Fraud is extremely rare



With only \*\*0.173%\*\* of transactions classified as fraudulent, fraud detection systems need minority-class-focused evaluation rather than relying on accuracy.



\### 2. Zero-value transactions represent a high-risk segment



The observed fraud rate for zero-value transactions was \*\*1.479%\*\*, approximately \*\*8.56× the overall fraud rate\*\*.



\### 3. False-positive control is important



Random Forest reduced false positives by \*\*80.95%\*\* compared with the evaluated Logistic Regression operating point while maintaining comparable fraud recall.



\### 4. Model thresholds affect operational outcomes



The probability threshold directly changes the balance between catching fraud and generating unnecessary alerts.



\---



\## 🛠️ Technologies



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook

\- Git

\- GitHub



\---



\## 📁 Project Structure



```text

credit-card-fraud-risk-analytics/

│

├── data/

│   └── creditcard.csv

│

├── notebooks/

│   └── 01\_fraud\_risk\_analysis.ipynb

│

├── .gitignore

├── requirements.txt

└── README.md

