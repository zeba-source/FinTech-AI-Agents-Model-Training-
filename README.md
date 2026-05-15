# 💳 Real-Time Fraud Detection & Risk Analytics System

A machine learning pipeline for detecting fraudulent financial transactions
in real-time, built as a Final Year FinTech project. Trained on 6.3 million
transactions using XGBoost with SMOTE-based class balancing, achieving
99.98% ROC-AUC and catching 99.76% of all fraud cases.

---

## 🏗️ Architecture
Built on the Databricks Lakehouse Platform architecture with:
- Apache Kafka for real-time transaction streaming
- Medallion Architecture (Bronze → Silver → Gold layers)
- Apache Spark Structured Streaming for ETL
- XGBoost + Isolation Forest for ML/AI layer
- MLflow for model tracking and registry
- Power BI dashboards for fraud monitoring

---

## 📊 Dataset
- Source: PaySim Mobile Money Simulator (Kaggle)
- Size: 6,362,620 transactions
- Fraud cases: 8,213 (0.13%)
- After SMOTE: 10,167,052 balanced training samples (50/50)

---

## ⚙️ ML Pipeline
1. Data Loading & EDA
2. Data Cleaning (null checks, column drops)
3. Feature Engineering
   - errorBalanceOrig = oldbalanceOrg - amount - newbalanceOrig
   - errorBalanceDest = newbalanceDest - oldbalanceDest - amount
   - isZeroOrig, isZeroDest (account drain flags)
   - amountToOrigBalance (transaction ratio)
4. Label Encoding (transaction type)
5. Stratified Train/Test Split (80/20)
6. SMOTE Oversampling (1:773 → 1:1)
7. XGBoost Training (200 estimators, depth 6)
8. Evaluation & Visualization
9. Model Persistence (fraud_model.json)

---

## 📈 Model Performance
| Metric         | Score   |
|----------------|---------|
| Accuracy       | 100.00% |
| Precision      | 97.21%  |
| Recall         | 99.76%  |
| F1-Score       | 98.47%  |
| ROC-AUC        | 99.98%  |
| PR-AUC         | 99.85%  |
| False Negatives | Only 4  |
| False Positives | Only 47 |

---

## 🔑 Top Features by Importance
| Feature           | Importance |
|-------------------|------------|
| isZeroOrig        | 55.79%     |
| errorBalanceOrig  | 40.21%     |
| amount            | 1.39%      |
| isZeroDest        | 1.06%      |
| errorBalanceDest  | 0.72%      |

---

## 🚨 Fraud Patterns Detected
- 🔴 Money Laundering — receiver balance unchanged after transfer
- 🔴 Perfect Account Drain — amount equals exact balance to decimal
- 🔴 Ghost Transactions — money leaves sender, reaches nobody
- 🔴 Bot Attacks — step 1 TRANSFER with all fraud signals combined
- 🟢 Legit Zero Balance — correctly distinguished from fraud

---

## 🛠️ Tech Stack
| Layer            | Technology                        |
|------------------|-----------------------------------|
| Language         | Python 3.14                       |
| ML Model         | XGBoost 3.2.0                     |
| Balancing        | SMOTE (imbalanced-learn)          |
| Data Processing  | Pandas 3.0.3, NumPy 2.4.4        |
| ML Framework     | Scikit-learn 1.8.0                |
| Visualization    | Matplotlib 3.10.9, Seaborn 0.13.2 |
| Model Registry   | MLflow                            |
| Deployment       | AWS / Azure / Google Cloud        |
| Dashboards       | Power BI                          |

---

## 📁 Project Structure
FinTech-Fraud-Detection-ML/
│
├── fraud_detection.py         # Main training pipeline
├── test_predict.py            # Fraud prediction demo
├── fraud_model.json           # Saved XGBoost model
├── label_encoder.pkl          # Saved label encoder
│
├── outputs/
│   ├── fraud_class_distribution.png
│   ├── confusion_matrix.png
│   ├── feature_importances.png
│   └── roc_curve.png
│
├── data/
│   └── PS_20174392719_1491204439457_log.csv
│
├── requirements.txt
└── README.md

---

## ⚡ Quick Start
# Clone the repo
git clone https://github.com/yourusername/FinTech-Fraud-Detection-ML.git
cd FinTech-Fraud-Detection-ML

# Create virtual environment
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Download dataset from Kaggle
# Place PS_20174392719_1491204439457_log.csv in /data folder

# Train the model
python fraud_detection.py

# Test fraud detection
python test_predict.py

---

## 📦 Requirements
pandas>=3.0.0
numpy>=2.0.0
scikit-learn>=1.8.0
xgboost>=3.0.0
imbalanced-learn>=0.12.0
matplotlib>=3.10.0
seaborn>=0.13.0
mlflow>=2.0.0

---

## 👨‍💻 Author
Final Year FinTech Project
Built with GitHub Copilot assistance

---

## 📜 License
MIT License — free to use for academic and research purposes

---

## 🙏 References
- E. A. Lopez-Rojas, A. Elmir, and S. Axelsson —
  PaySim: A financial mobile money simulator for fraud detection.
  28th European Modeling and Simulation Symposium, EMSS 2016
- Databricks Lakehouse Platform Architecture
- XGBoost: A Scalable Tree Boosting System — Chen & Guestrin, 2016
