# Academic Burnout Prediction System

An ML-assisted student well-being project that explores academic burnout risk using survey-based and behavioural indicators. It combines a machine learning pipeline, a FastAPI backend, and a React dashboard to generate risk predictions, explain model outputs, track check-ins, and compare classification models.

> **Project status: In Progress**
>
> This is an experimental project built with synthetic student data. Its predictions and risk categories are not clinically validated and should not be used for diagnosis or high-stakes decisions.

## Overview

The system explores how survey responses and academic engagement patterns can be used together to study student burnout risk.

It currently supports three risk categories:

- **Low**
- **Medium**
- **High**

The project includes two synthetic-data simulation regimes, a four-model benchmarking pipeline, SHAP-based explanations for the deployed XGBoost model, and a web application for student check-ins and model comparison.

## Key Features

### 1. Student Check-ins and Risk Prediction
- Chat-style survey with Likert-scale responses.
- Survey indicators covering exhaustion, cynicism, academic efficacy, depression, anxiety, stress, and coping.
- Behavioural indicators covering attendance, grade trends, assignment completion, LMS activity, and study patterns.
- XGBoost-based classification into Low, Medium, and High risk categories.
- Prediction probabilities and feature-level explanations.

### 2. Explainable Predictions
- Uses SHAP with the trained XGBoost model.
- Identifies features contributing most to the High-risk class prediction.
- Displays important factors alongside the predicted risk level.

### 3. Student Dashboard and History
- Displays the latest check-in and predicted risk category.
- Stores prediction history using SQLite.
- Shows changes in risk probability over time.
- Provides a historical view with risk explanations and recommendations.

### 4. Mentor Dashboard
- Displays the latest recorded prediction for each student.
- Groups students by predicted risk category.
- Shows high-risk probability and the last check-in timestamp.

### 5. Model Comparison
- Compares four models on the same input:
  - Ordinal Linear Regression
  - Logistic Regression
  - Decision Tree
  - XGBoost
- Provides an interactive interface to adjust input features and compare predictions.
- Supports loading the latest recorded student features into the comparison interface.
- Shows model agreement across the available predictions.

## Machine Learning Pipeline

### Synthetic Data Generation

The project currently uses two simulated datasets, each containing 1,800 student records:

| Simulation regime | Approach |
|---|---|
| Linear | A single latent burnout level drives the simulated indicators. |
| Nonlinear | Multiple latent dimensions, threshold effects, interactions, and different behavioural patterns influence the indicators. |

The generator introduces factors such as:
- Survey response noise and individual response bias.
- Missing survey responses.
- Part-time employment as a behavioural confounder.
- Offline study habits affecting LMS activity.
- Different behavioural patterns among students experiencing higher exhaustion.

Risk labels are generated from the underlying simulated burnout state rather than directly from the observed feature columns.

**All datasets are synthetic. No real student survey or institutional LMS data has been used for model validation.**

### Model Benchmarking

The comparison pipeline evaluates three feature sets:

- **Survey:** survey-derived indicators.
- **Behavioural:** academic engagement indicators.
- **Hybrid:** both survey and behavioural indicators.

Four models are evaluated using repeated stratified cross-validation:

- Ordinal Linear Regression
- Logistic Regression
- Decision Tree
- XGBoost

**Evaluation protocol**
- Repeated Stratified 5-Fold Cross-Validation.
- Three repetitions by default, resulting in 15 evaluation folds.
- Identical folds across models.
- Median imputation and standardisation within the evaluation pipeline.
- SMOTE applied to training folds for the classification models that use it.
- Inner 3-fold grid search for tuned models.

**Metrics**
- Macro Precision
- Macro Recall
- Macro F1-score
- One-vs-Rest ROC-AUC
- High-risk class Recall

The pipeline also performs paired Wilcoxon signed-rank comparisons on fold-level F1 scores.

### Nonlinear Hybrid Experiment

The following are the current mean ± standard deviation results from the nonlinear simulation regime, using repeated cross-validation:

| Model | Macro F1 | ROC-AUC |
|---|---:|---:|
| Ordinal Linear Regression | 0.706 ± 0.029 | 0.882 ± 0.016 |
| Logistic Regression | 0.708 ± 0.018 | 0.881 ± 0.016 |
| Decision Tree | 0.680 ± 0.018 | 0.836 ± 0.018 |
| XGBoost | **0.730 ± 0.020** | **0.887 ± 0.015** |

These results describe performance on the generated nonlinear dataset only. They do not establish generalisation to real student populations.

Detailed fold-level and summary results are available in `ml/results/`.

### SHAP Explainability

The deployed XGBoost model uses SHAP TreeExplainer to calculate feature contributions for the High-risk class.

The backend returns the highest-impact features for an individual prediction, allowing the frontend to display an explanation alongside the predicted category.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Chart.js |
| Backend | Python, FastAPI, Pydantic |
| Machine Learning | XGBoost, Scikit-learn, Imbalanced-learn |
| Explainability | SHAP |
| Data Processing | Pandas, NumPy, SciPy |
| Database | SQLite, SQLAlchemy |
| Model Storage | Joblib |

## Project Structure

```text
student-academic-burnout-prediction-system/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   └── models/
│       ├── hybrid_xgboost_model.pkl
│       ├── hybrid_scaler.pkl
│       ├── label_encoder.pkl
│       ├── hybrid_feature_list.pkl
│       └── comparison model artifacts
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatSurvey.jsx
│   │   │   ├── StudentDashboard.jsx
│   │   │   ├── StudentHistory.jsx
│   │   │   ├── MentorDashboard.jsx
│   │   │   ├── ModelComparison.jsx
│   │   │   ├── ModelComparisonSidebar.jsx
│   │   │   ├── ExplanationPanel.jsx
│   │   │   ├── SuggestionsPanel.jsx
│   │   │   ├── RiskGauge.jsx
│   │   │   └── TrendChart.jsx
│   │   ├── App.jsx
│   │   ├── api.js
│   │   └── chatSurveyData.js
│   └── package.json
│
├── ml/
│   ├── data/
│   │   ├── synthetic_students.csv
│   │   └── synthetic_students_nonlinear.csv
│   ├── models/
│   ├── results/
│   ├── generate_data.py
│   ├── train_models.py
│   ├── compare_models.py
│   └── shap_explainability.ipynb
│
└── README.md
```

## API Endpoints

The FastAPI backend currently exposes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API health/status response |
| POST | `/predict` | Generate and store a student risk prediction |
| POST | `/compare` | Compare available models on the same input |
| GET | `/trends/{student_id}` | Retrieve risk trends |
| GET | `/student/{student_id}/latest` | Retrieve the latest check-in |
| GET | `/student/{student_id}/history` | Retrieve previous check-ins |
| GET | `/student/{student_id}/features` | Retrieve the latest recorded feature values |
| GET | `/mentor/students` | Retrieve the latest prediction for each student |

Interactive API documentation is available through FastAPI at `/docs` when the backend is running.

## Running Locally

### Prerequisites

- Python 3.10+
- Node.js and npm

### 1. Clone the repository

```bash
git clone https://github.com/Nandini-1811/student-academic-burnout-prediction-system.git

cd student-academic-burnout-prediction-system
```

### 2. Start the backend

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install the backend dependencies:

```bash
pip install fastapi uvicorn pandas numpy joblib sqlalchemy shap scikit-learn xgboost
```

Start the API:

```bash
uvicorn main:app --reload
```

Backend: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 3. Start the frontend

Open another terminal:

```bash
cd frontend

npm install
npm run dev
```

Frontend: `http://localhost:5173`

The frontend API client currently points to `http://127.0.0.1:8000`, so run the backend locally as well.

### 4. Reproduce the ML experiments (Optional)

The repository already contains generated datasets, trained model artifacts, and experiment results. Re-running the experiments is optional.

```bash
cd ml

python -m venv venv
```

Activate the environment, then install the ML dependencies:

```bash
pip install numpy pandas scipy scikit-learn xgboost imbalanced-learn shap matplotlib joblib
```

Generate both datasets:

```bash
python generate_data.py
```

Train and save the model artifacts:

```bash
python train_models.py
```

The training script defaults to the nonlinear regime. To train using the linear regime:

```bash
python train_models.py --regime linear
```

Run the model comparison experiments:

```bash
python compare_models.py
```

To run a shorter experiment:

```bash
python compare_models.py --regime nonlinear --repeats 1
```

The training script saves model artifacts under `ml/models/`. Copy the generated model artifacts into `backend/models/` before running the backend if you have regenerated them.

## Current Limitations

- The datasets are simulated; real-world validation has not been performed.
- The survey uses a small set of representative questions and a prototype score-scaling approach. It is not a validated clinical assessment.
- Student and mentor authentication and access control are not implemented.
- Mentor details shown on the student dashboard are currently hardcoded.
- Student-to-mentor assignment is not implemented.
- The backend uses a local SQLite database.
- The frontend API URL and backend CORS origins are configured for local development.
- Survey and behavioural feature collection needs further validation before practical deployment.

## Planned Improvements

- Collect and validate real student survey data with appropriate consent and privacy safeguards.
- Evaluate the model on independently collected data.
- Refine survey scoring and feature collection.
- Implement authentication and role-based access control.
- Add student–mentor assignment and dynamic mentor information.
- Improve configuration for deployment and environment-specific API URLs.
- Expand model evaluation and document statistical findings.

## Disclaimer

This project is an academic and experimental prototype. Its synthetic data, model outputs, and risk categories are intended for development and research exploration—not medical diagnosis, psychological assessment, or decisions about individual students.
