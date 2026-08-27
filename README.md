# 💳 Fraud Detection System

An end-to-end machine learning project that predicts whether a financial transaction is potentially fraudulent, based on transaction details and account balance information. Built on a Kaggle dataset, the pipeline covers everything from raw data to a live prediction interface.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 📑 Table of Contents

- [Overview](#-project-overview)
- [Objectives](#-objectives)
- [Demo](#-demo)
- [Project Workflow](#️-project-workflow)
- [Dataset](#-dataset)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Model Performance](#-model-performance)
- [Future Improvements](#-future-improvements)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## 🚀 Project Overview

Financial fraud detection is a critical problem in digital payment systems, where fraudulent transactions can cause significant monetary loss if not caught early. This project uses machine learning to identify potentially fraudulent transactions based on transaction characteristics (type, amount, timing) and account balance information (sender/receiver balances before and after the transaction).

The trained model is wrapped in a reusable scikit-learn pipeline and integrated into an interactive **Streamlit** application, where users can enter transaction details and instantly receive a fraud prediction.

---

## 🎯 Objectives

- Analyze and understand patterns in financial transaction data.
- Perform data preprocessing and exploratory data analysis (EDA).
- Engineer relevant features for fraud detection.
- Build and evaluate a machine learning model for classifying transactions.
- Save the trained model as a reusable, deployable pipeline.
- Develop an interactive web interface for real-time predictions.
- Deliver an end-to-end ML workflow — from raw data to deployment.

---

## 🎥 Demo

> _Add a screenshot or GIF of the Streamlit app here, e.g.:_
> <details>
<summary>📸 View all screenshots</summary>

![Home](assets/home.png)
![Valid](assets/Valid_Transaction.png)
![Fraud Transaction](assets/Fraud_Transaction.png)

</details>

---

## 🏗️ Project Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Exploratory Data Analysis
   ↓
Feature Engineering
   ↓
Model Training & Evaluation
   ↓
Trained Pipeline (fraud_detection_pipeline.pkl)
   ↓
Streamlit Application
   ↓
Fraud / Not Fraud Prediction
```

---

## 📊 Dataset

- **Source:** [Kaggle — dataset name/link here]
- **Size:** _e.g. X rows, Y columns_
- **Key features:** transaction type, amount, sender/receiver account balances (before & after), timestamp/step
- **Target variable:** `isFraud` (binary — 0 = legitimate, 1 = fraudulent)
- **Class imbalance:** _note the fraud vs. non-fraud ratio and how it was handled (e.g. SMOTE, class weighting, undersampling)_

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | scikit-learn |
| Model Persistence | joblib / pickle |
| Web App | Streamlit |
| Notebook | Jupyter Notebook |

---

## 📂 Project Structure

```text
fraud-detection-system/
├── data/
│   └── transactions.csv
├── notebooks/
│   └── fraud_detection_eda_modeling.ipynb
├── models/
│   └── fraud_detection_pipeline.pkl
├── app/
│   └── app.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/fraud-detection-system.git
   cd fraud-detection-system
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## ▶️ Usage

**Run the Streamlit app:**
```bash
streamlit run app/app.py
```

Then open the local URL shown in your terminal (typically `http://localhost:8501`), enter the transaction details, and click **Predict** to see whether the transaction is classified as fraudulent.

**Or explore the notebook:**
```bash
jupyter notebook notebooks/fraud_detection_eda_modeling.ipynb
```

---

## 📈 Model Performance

| Metric | Score |
|---|---|
| Accuracy | _e.g. 0.99_ |
| Precision | _e.g. 0.92_ |
| Recall | _e.g. 0.88_ |
| F1-Score | _e.g. 0.90_ |
| ROC-AUC | _e.g. 0.97_ |

> ⚠️ Given the severe class imbalance typical of fraud datasets, accuracy alone is not a reliable metric — precision, recall, and ROC-AUC give a more honest picture of model performance.

---

## 🔮 Future Improvements

- Handle class imbalance more robustly (SMOTE, ensemble cost-sensitive learning).
- Experiment with additional models (XGBoost, LightGBM, Random Forest) and compare results.
- Add SHAP/feature-importance explainability to the app.
- Deploy the app on Streamlit Community Cloud / Render / HuggingFace Spaces.
- Add automated tests and CI for the pipeline.

---

## 🙏 Acknowledgements

- Dataset sourced from [Kaggle](https://www.kaggle.com/).
- Built with [scikit-learn](https://scikit-learn.org/) and [Streamlit](https://streamlit.io/).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
