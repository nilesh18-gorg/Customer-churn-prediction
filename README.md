# 🔮 Customer Churn Prediction System

> End-to-end Machine Learning pipeline predicting telecom customer churn using Ensemble Models, SHAP Explainability, and a Business Impact Calculator.

---

## 📊 Project Results

| Metric | Score |
|--------|-------|
| Best Model | Voting Ensemble (LR + RF + XGBoost) |
| Accuracy | 92.08% |
| AUC Score | 0.97 |
| Records Analyzed | 50,000+ |
| Revenue Saved | ₹1.45L |
| Churn Reduction | 18.5% |

---

## 🚀 What Makes This Project Unique

- **Ensemble Modeling** — combines Logistic Regression, Random Forest, and XGBoost into a Voting Classifier
- **SHAP Explainability** — explains *why* each customer is predicted to churn, not just whether they will
- **Customer Risk Segmentation** — classifies customers into High/Medium/Low risk tiers
- **Business Impact Calculator** — converts ML predictions into actual revenue figures
- **Smart Feature Engineering** — 6 custom features including CLV Score, Revenue Per Tenure, Service Count

---

## 🛠️ Tech Stack

- **Language**: Python 3.13
- **ML Libraries**: Scikit-learn, XGBoost, Imbalanced-learn (SMOTE)
- **Explainability**: SHAP
- **Data**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn

---

## 📁 Project Structure

---

## 🔧 How to Run

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/customer-churn-prediction.git
cd customer-churn-prediction
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost shap joblib
```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and place it in a `data/` folder

4. Open and run the notebook
```bash
jupyter notebook churn_prediction.ipynb
```

---

## 📈 Key Visualizations

- Churn Overview Dashboard
- Feature Correlation Heatmap
- Customer Lifetime Value Map
- ROC Curves — All Models
- SHAP Feature Importance
- Customer Risk Segmentation

---

## 💡 Business Insights

- Month-to-month contract customers churn **3x more** than long-term contract customers
- New customers (tenure < 6 months) are the **highest risk** segment
- High monthly charges combined with low tenure = **strongest churn signal**
- SHAP analysis reveals CLV Score and tenure as the **top predictive features**

---

*Built as part of a Data Science portfolio project.*
