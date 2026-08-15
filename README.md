# Mansik-Santulan-Score (Mental Health Signal)

A full-stack machine learning web app that predicts a student's **mental health score (0–10)** from their social media usage, academic habits, and lifestyle patterns — built end-to-end from raw data to a deployed API and UI.

*"Mansik Santulan"* is Marathi/Hindi for "mental balance."

## Live Demo
- Frontend: _add your deployed link (e.g. Vercel/Netlify) here_
- API: `https://mansik-santulan-score.onrender.com`

## Overview

This project trains a regression model on the **Student Social Media & Mental Health Impact** dataset, serves it behind a FastAPI backend, and exposes it through a custom HTML/CSS/JS interface with an animated gauge for the predicted score.

## Tech Stack

**ML / Data**
- Python, Pandas, NumPy
- scikit-learn — `ColumnTransformer` + `Pipeline` (log-transform + scale for skewed features, `OrdinalEncoder` for stress level, `OneHotEncoder` for nominal categories)
- Models compared: Linear Regression vs. Random Forest Regressor (with `RandomizedSearchCV` tuning)
- Serialized with `joblib`

**Backend**
- FastAPI + Pydantic (request validation via typed schema)
- CORS-enabled REST API (`POST /predict`)

**Frontend**
- Vanilla HTML/CSS/JS — no framework
- Client-side validation mirroring the backend Pydantic model
- Animated SVG gauge, loading/result/error states

## Model Performance

| Model | Test R² | Train R² | MAE | RMSE |
|---|---|---|---|---|
| Linear Regression | 0.740 | 0.724 | 0.536 | 0.676 |
| **Random Forest (deployed)** | **0.878** | 0.981 | **0.347** | 0.464 |
| Random Forest (tuned) | 0.865 | 0.955 | 0.369 | 0.487 |

The default Random Forest pipeline was selected for deployment — it outperformed both linear regression and the tuned variant on held-out test data.

## Features Used

Age, Gender, Country, Academic Level, Most-Used Platform, Purpose of Use, Avg. Daily Usage Hours, Daily Phone Unlocks, Study Hours, Physical Activity Hours, Sleep Hours per Night, Stress Level.

## Project Structure

```
├── main.py                 # FastAPI app + /predict endpoint
├── Mental_Health_Model.pkl # Trained sklearn Pipeline (preprocessing + Random Forest)
├── requirements.txt
├── index.html               # Frontend UI
├── style.css
├── script.js
├── ML_Project.ipynb          # Full EDA, preprocessing, model training & evaluation notebook
└── README.md
```

## Running Locally

**Backend**
```bash
pip install -r requirements.txt
uvicorn main:app --port 2200 --reload
```

**Frontend**

Open `index.html` in a browser (or serve it with any static server). Update `API_BASE` in `script.js` if running the backend locally.

## API

`POST /predict`

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 5.5,
  "daily_unlocks": 60,
  "study_hours": 3,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 6,
  "stress_level": "High"
}
```

Response:
```json
{ "predicted_mental_health_score": 5.42 }
```

## Disclaimer

This tool is for informational/educational purposes only and is **not** a clinical or diagnostic instrument.
