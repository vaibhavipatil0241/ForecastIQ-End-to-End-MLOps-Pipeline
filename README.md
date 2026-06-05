# 🚀 ForecastIQ: End-to-End MLOps Pipeline

An enterprise-grade Machine Learning Operations (MLOps) platform for demand forecasting, model management, experiment tracking, and real-time prediction serving.

ForecastIQ combines machine learning, FastAPI, MLflow, XGBoost, and an interactive dashboard to deliver a complete end-to-end forecasting solution.

---

## 📌 Project Overview

ForecastIQ is designed to demonstrate a production-ready MLOps workflow including:

* Data preprocessing and feature engineering
* Automated model training and evaluation
* MLflow experiment tracking
* Model versioning and registry
* FastAPI prediction service
* Interactive forecasting dashboard
* Prediction history tracking
* CI/CD ready deployment architecture

---

## 🏗️ System Architecture

```text
┌───────────────────────────────────────────────┐
│          ForecastIQ MLOps Platform            │
└───────────────────────────────────────────────┘

      Data Processing Pipeline
                 │
                 ▼
      Feature Engineering
                 │
                 ▼
      Model Training (XGBoost)
                 │
                 ▼
         MLflow Tracking
                 │
                 ▼
      FastAPI Prediction API
                 │
       ┌─────────┴─────────┐
       ▼                   ▼
 Dashboard UI      Prediction Storage
       ▼                   ▼
 Real-time Forecasts   History Tracking
```

---

## ✨ Features

### 📊 Interactive Dashboard

* Modern ForecastIQ UI
* Real-time prediction monitoring
* Model performance metrics
* Forecast history visualization
* Confidence interval display

### 🤖 Machine Learning

* XGBoost Regressor
* Automated feature engineering
* Model evaluation metrics
* Performance tracking

### ⚙️ MLOps Capabilities

* MLflow integration
* Model versioning
* Experiment tracking
* Prediction logging
* Deployment-ready architecture

### 🔌 API Services

* Health monitoring
* Model information endpoint
* Demand forecasting endpoint
* Prediction history endpoint

---

## 🛠️ Technology Stack

| Category            | Technology            |
| ------------------- | --------------------- |
| Language            | Python 3.10+          |
| Frontend            | HTML, CSS, JavaScript |
| Backend             | FastAPI               |
| ML Framework        | Scikit-Learn          |
| Model               | XGBoost               |
| Experiment Tracking | MLflow                |
| Database            | SQLite                |
| Visualization       | Chart.js              |
| Deployment          | Docker                |
| Version Control     | Git & GitHub          |

---

## 📁 Project Structure

```text
ForecastIQ-End-to-End-MLOps-Pipeline/
│
├── app/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── backend/
│   ├── api.py
│   ├── predict.py
│   └── database.py
│
├── models/
│   ├── xgboost_model.pkl
│   └── artifacts/
│
├── mlruns/
│
├── data/
│
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/vaibhavipatil0241/ForecastIQ-End-to-End-MLOps-Pipeline.git

cd ForecastIQ-End-to-End-MLOps-Pipeline
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Backend API

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API available at:

```text
http://localhost:8000
```

Swagger Documentation:

```text
http://localhost:8000/docs
```

---

## 🎯 API Endpoints

### Health Check

```http
GET /health
```

Response

```json
{
  "status": "ok"
}
```

---

### Model Information

```http
GET /model-info
```

---

### Generate Forecast

```http
POST /predict
```

Request

```json
{
  "product_id": "P001",
  "store_id": "S01",
  "date": "2026-06-05",
  "promotion": 1,
  "holiday": 0
}
```

Response

```json
{
  "predicted_demand": 350,
  "confidence_interval": [315,385],
  "model": "XGBoost"
}
```

---

### Prediction History

```http
GET /predictions/history
```

---

## 📈 Model Performance

| Metric     | Value   |
| ---------- | ------- |
| R² Score   | 0.8995  |
| RMSE       | 51.54   |
| MAPE       | 19.0%   |
| Best Model | XGBoost |

---

## 🖥️ Dashboard Highlights

* Real-time forecasting
* Forecast confidence intervals
* Historical prediction tracking
* Model registry view
* Feature importance visualization
* Production monitoring interface

---

## 🐳 Docker Deployment

Build container:

```bash
docker build -t forecastiq .
```

Run container:

```bash
docker run -p 8000:8000 forecastiq
```

---

## 👩‍💻 Author

**Vaibhavi Patil**


GitHub:
https://github.com/vaibhavipatil0241

---

