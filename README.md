---

# Meteo-Rain-Precipitation-Experiments

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
    <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />
</a>

This repository contains **experiments for rainfall and precipitation prediction** using machine learning and weather APIs.
It applies the **CRISP-DM framework** (Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Deployment) to ensure a systematic approach.

---

## 🚀 Project Overview

* **Goal**: Predict rainfall occurrence and precipitation amounts.
* **Models**:

  * `rain_or_not` → binary classification (rain vs. no rain).
  * `precipitation_fall` → regression (precipitation amount).
* **Tech stack**: Python 3.11, Poetry, PySpark, scikit-learn, FastAPI, Docker, Render.
* **Applications**: Agriculture, logistics, renewable energy, and climate-risk planning.

---

## 📂 Project Structure

```
├── Makefile                <- Helper commands
├── README.md               <- Project documentation
├── data                    <- Raw, interim, processed, and external datasets
│
├── docs                    <- Documentation (mkdocs setup)
│   ├── README.md
│   ├── docs
│   └── mkdocs.yml
│
├── meteo_rain_precipitation_experiments   <- Core source code
│   ├── __init__.py
│   ├── config.py            <- Configurations
│   ├── dataset.py           <- Data loading/preprocessing
│   ├── features.py          <- Feature engineering
│   ├── modeling             <- Training/inference logic
│   └── plots.py             <- Visualization tools
│
├── models                   <- Saved/trained models
│   ├── precipitation_fall
│   └── rain_or_not
│
├── notebooks                <- Jupyter notebooks (EDA, experiments)
│   ├── note.ipynb
│   ├── precipitation_fall
│   └── rain_or_not
│
├── poetry.lock              <- Poetry lock file
├── pyproject.toml           <- Project + dependency management
├── references               <- Supporting materials/manuals
├── reports                  <- Reports & outputs
│   ├── 25218722_36120 - AdvMLA - AT2 Report.pdf
│   └── figures
└── requirements.txt         <- Dependencies (pip alternative to Poetry)
```

---

## ⚙️ Methodology

1. **Data Understanding**: Weather data sourced from [Open-Meteo](https://open-meteo.com/) and processed into training-ready datasets.
2. **Feature Engineering**: Derived predictors from temperature, humidity, pressure, etc.
3. **Modeling**:

   * Classification (`rain_or_not`) → Random Forest, XGBoost.
   * Regression (`precipitation_fall`) → Random Forest Regressor, XGBRegressor.
4. **Evaluation**: Metrics include Accuracy, Precision/Recall (classification), RMSE/MAE (regression).
5. **Deployment**: FastAPI + Docker + Render, with public endpoints.

---

## 🛠 Deployment

* **FastAPI REST endpoints** for rainfall predictions.
* **Dockerized** for reproducibility and portability.
* **Hosted on Render** for public access.

Example request (Python):

```python
import requests

response = requests.get("https://your-render-app.onrender.com/predict", params={
    "temperature": 25,
    "humidity": 60,
    "pressure": 1012
})
print(response.json())
```

---

## ⚡ Challenges & Opportunities

**Challenges**

* Increased uncertainty with 7-day forecasts.
* Avoiding **data leakage** in time-series splits.
* Balancing model accuracy with deployment latency.

**Opportunities**

* Reliable rainfall endpoints boost Open-Meteo’s competitive edge.
* Tailored forecasts improve decision-making in agriculture and logistics.

---

## 📌 Key Outcomes

* Built **two end-to-end ML pipelines** (`rain_or_not`, `precipitation_fall`).
* Achieved reliable short-term rainfall forecasts.
* Deployed models as **production-ready APIs**.

---

## 🔮 Future Work

* Extend to **deep learning (LSTMs, Transformers)**.
* Add **explainability tools** (e.g., SHAP values).
* Develop **dashboard for users** (Streamlit / Dash).
* Scale with **Kubernetes**.

---

## 📚 References

* Open-Meteo. (2025). *Free Weather API for Non-Commercial Use*. Available at: [https://open-meteo.com/](https://open-meteo.com/)
* DrivenData. (2025). *Cookiecutter Data Science Project Template*. Available at: [https://cookiecutter-data-science.drivendata.org/](https://cookiecutter-data-science.drivendata.org/)

---
