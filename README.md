# 📘 Predicting Heart Attack Risk

## 🧠 Overview

This project uses machine learning to predict the likelihood of heart
attack risk based on patient health indicators such as age, cholesterol,
blood pressure, and lifestyle factors. The goal is to assist healthcare
professionals in early identification of high-risk individuals.

------------------------------------------------------------------------

## 🎯 Objectives

-   Build a predictive model to classify patients at risk of a heart
    attack.
-   Evaluate and compare different algorithms (Logistic Regression,
    Random Forest, XGBoost).
-   Create a user-friendly dashboard or web app for predictions (using
    Streamlit/Flask).

------------------------------------------------------------------------

## 📊 Dataset

**Source:** [UCI Heart Disease
Dataset](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)

  Feature    Description
  ---------- --------------------------------------------------------
  age        Age of the patient
  sex        Gender (1 = male, 0 = female)
  cp         Chest pain type
  trestbps   Resting blood pressure (mm Hg)
  chol       Serum cholesterol (mg/dl)
  fbs        Fasting blood sugar \> 120 mg/dl (1 = true, 0 = false)
  restecg    Resting ECG results
  thalach    Maximum heart rate achieved
  exang      Exercise induced angina
  oldpeak    ST depression induced by exercise
  slope      Slope of peak exercise ST segment
  ca         Major vessels colored by fluoroscopy
  thal       Thalassemia type
  target     Heart disease (1 = yes, 0 = no)

------------------------------------------------------------------------

## ⚙️ Project Structure

    Predicting-Heart-Attack-Risk/
    │
    ├── data/
    │   └── heart.csv
    │
    ├── notebooks/
    │   └── exploratory_analysis.ipynb
    │
    ├── scripts/
    │   ├── load_data.py
    │   ├── clean_data.py
    │   ├── train_model.py
    │   ├── evaluate_model.py
    │   └── app.py
    │
    ├── models/
    │   └── heart_model.pkl
    │
    ├── requirements.txt
    ├── README.md
    └── PowerBI_Dashboard.pbix

------------------------------------------------------------------------

## 🧩 Workflow

### 1. Data Collection

``` python
df = pd.read_csv('data/heart.csv')
```

### 2. Data Cleaning & Transformation

``` python
df = df.dropna()
df['sex'] = df['sex'].map({1:'Male', 0:'Female'})
```

### 3. Feature Engineering

Create new derived features such as BMI category or risk score.

### 4. Model Training

``` python
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(random_state=42)
model.fit(X_train, y_train)
```

### 5. Model Evaluation

``` python
from sklearn.metrics import classification_report, confusion_matrix
print(classification_report(y_test, y_pred))
```

### 6. Deployment

``` bash
streamlit run app.py
```

------------------------------------------------------------------------

## 📈 Power BI Dashboard

Integrate model outputs into Power BI to visualize: - Heart attack risk
by age group - Gender-based trends - Cholesterol and BP correlation -
Model prediction distribution

------------------------------------------------------------------------

## 🚀 Reproducibility

**Setup environment:**

``` bash
git clone https://github.com/yourusername/heart-attack-risk.git
cd heart-attack-risk
pip install -r requirements.txt
```

**Run training:**

``` bash
python scripts/train_model.py
```

**Run app:**

``` bash
streamlit run scripts/app.py
```

------------------------------------------------------------------------

## 📦 Requirements

    pandas
    numpy
    scikit-learn
    matplotlib
    seaborn
    streamlit

------------------------------------------------------------------------

## 📜 License

MIT License

------------------------------------------------------------------------

## 👤 Author
**Bahre Hailemariam**  
_Data Analyst & BI Developer_  
📩 [Email Adress](bahre.hail@gmail.com) | 🌐[Portfolio](https://bahre-hailemariam-data-analyst.crd.co/) | 💼[LinkedIn](https://www.linkedin.com/in/bahre-hailemariam/) | 📊[GitHub](https://github.com/BahreHailemariam)
