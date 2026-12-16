# 🕵️ Credit Card Fraud Detection

![Python](https://img.shields.io/badge/Python-272D78?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-272D78?style=flat-square&logo=scikitlearn&logoColor=white)
![SMOTE](https://img.shields.io/badge/SMOTE-3386C7?style=flat-square)
![Imbalanced Data](https://img.shields.io/badge/Imbalanced_Classification-2EC4B6?style=flat-square)

**1.3 million transactions, of which only 0.58% are fraud. A tuned Decision Tree catches 83% of fraud cases, and 80% of the transactions it flags are genuinely fraudulent.**

![Fraud detection](https://user-images.githubusercontent.com/116062465/231133305-0696d3b3-ce64-4c0e-b1df-afb357abc931.png)

---

## 📌 Business Problem

Card fraud costs banks and customers money and trust, and fraud patterns keep changing. The goal was to build a model that:

1. **Catches as much fraud as possible** (high recall), because a missed fraud is a direct loss.
2. **Raises few false alarms** (high precision), because every false alert costs an investigation and annoys a genuine customer.

Success target: recall of at least 85% with strong overall discrimination.

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Source | [Credit Card Transactions Fraud Detection (Kaggle)](https://www.kaggle.com/datasets/kartik2112/fraud-detection), simulated from real transaction patterns |
| Training set | 1,296,675 transactions (January 2019 to June 2020) |
| Test set | 555,719 transactions (June to December 2020) |
| Fraud cases (training) | 7,506 (0.58%) |
| Fields | 23, including time, merchant, category, amount, cardholder location, age and job |

No missing values or duplicates were found. The data files are not included in this repository because of their size.

---

## 🧠 Approach

1. **Data cleaning:** checked completeness, duplicates and validity, and dropped identifier fields.
2. **Feature engineering:** extracted transaction hour and cardholder age, label-encoded categories and scaled numeric fields with MinMaxScaler.
3. **Exploratory analysis:** fraud by amount, hour, gender, age, state and spending category.
4. **Class balancing:** applied **SMOTE** to the training data, so the model learned from equal numbers of fraud and legitimate cases (1,031,264 each).
5. **Modelling:** trained Logistic Regression, Random Forest, Decision Tree and KNN, and tuned the two strongest.
6. **Evaluation:** judged on fraud-class precision and recall, not accuracy, because predicting "no fraud" every time would already be 99% accurate.

---

## 📊 Key Findings

### What fraud looks like

| Pattern | Finding |
|:--|:--|
| Transaction size | Fraud averages **$531**, against **$68** for legitimate transactions |
| Amount range | Fraud peaks around $300 and again at $800 to $1,000, and never exceeded $1,376 |
| Time of day | Fraud concentrates late at night, from around 10pm |
| Gender | No real difference (3,771 male and 3,735 female fraud cases) |
| Location | New York, Texas and Pennsylvania show a higher share of fraud |

### Model performance on the fraud class

| Model | Precision | Recall | F1 |
|:--|--:|--:|--:|
| **Decision Tree (selected)** | **80%** | **83%** | **0.81** |
| Random Forest | 7% | 80% | 0.14 |
| Logistic Regression | 1% | 50% | 0.01 |
| Baseline (always predict "not fraud") | 0% | 0% | 0.00 |

The Decision Tree is the only model that both finds most fraud and keeps false alarms low. The Random Forest found 80% of fraud but flagged so many genuine transactions that only 7% of its alerts were real.

---

## 💡 Recommendations

1. **Deploy real-time scoring with stricter checks at night,** when fraud is most common.
2. **Add step-up verification for unusual amounts,** especially transactions between $300 and $1,400 that do not fit the cardholder's normal pattern.
3. **Route flagged transactions to a quick customer confirmation** (SMS or call). With 80% precision, most alerts will be real, so the workload stays manageable.
4. **Prioritise monitoring in high-risk states** such as New York, Texas and Pennsylvania.
5. **Tune the threshold to business cost.** Banks with high-value transactions should push recall higher, and those with many small transactions should protect precision.

---

## ⚠️ Limitations & Next Steps

- The data is simulated, so real-world fraud patterns may differ.
- Recall of 83% is just below the 85% target. Next steps are threshold tuning, gradient boosting models and cost-sensitive learning.
- Fraud tactics change over time, so the model would need regular retraining and drift monitoring.

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| `Fraud Detection Notebook.ipynb` | Full analysis, EDA and modelling notebook |

---

## 🛠️ Tools

- **Python (Pandas, NumPy, Matplotlib, Seaborn)**
- **Scikit-learn** for modelling and evaluation
- **imbalanced-learn (SMOTE)** for class balancing
- **Jupyter Notebook**

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
