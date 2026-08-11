# AI-Nexus

AI Nexus is a modular, end-to-end machine learning platform: upload a dataset, train a model, evaluate it, and generate predictions — all through a web UI.

## Architecture

```
                        USER (Browser)
                              │
                              ▼
                    React Frontend (SPA)
                              │  HTTP/JSON (fetch/axios)
                              ▼
                    FastAPI Backend (REST API)
                 ┌────────────┼────────────┐
                 ▼            ▼            ▼
           Auth Module   Dataset Module  ML Module
                 │            │            │
                 └────────────┼────────────┘
                              ▼
                     SQLAlchemy ORM Layer
                              ▼
                     PostgreSQL Database
```

**Stack:** React (Vite) · FastAPI · PostgreSQL · SQLAlchemy + Alembic · scikit-learn / pandas / numpy · JWT auth · Pytest

## Features

- User registration and login (JWT-based auth)
- CSV dataset upload, preview, and summary statistics
- Model training for classification, regression, and anomaly detection (pluggable algorithm registry)
- Evaluation metrics (accuracy, precision, recall, F1, confusion matrix, MAE/MSE/RMSE/R²)
- Live predictions from trained models
- Dashboard summarizing datasets, models, and results

## Prerequisites

- Python 3.11+
- Node.js 20+ (LTS)
- PostgreSQL 16
- Git

## Setup

### 1. Clone the repo

```bash
git clone <your-repo-url>
cd ai-nexus
```

### 2. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env`:

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/ai_nexus
SECRET_KEY=generate-a-long-random-string-here
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

Create the database:

```bash
psql -U postgres -c "CREATE DATABASE ai_nexus;"
```

Run the backend:

```bash
uvicorn app.main:app --reload
```

API docs (Swagger UI): http://localhost:8000/docs

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

App: http://localhost:5173

## Usage walkthrough

1. Register an account, then log in.
2. Upload a CSV dataset.
3. Open the dataset to view its preview and summary stats.
4. Choose a task type (classification / regression / anomaly), an algorithm, and (if applicable) a target column, then train.
5. View evaluation metrics on the model page.
6. Submit new input data on the Predict page to get a live prediction.
7. Check the Dashboard for an overview of all datasets and models.

## Testing

```bash
cd backend
pytest
```

## Project structure

```
ai-nexus/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/        # endpoint definitions (auth, datasets, models, predictions)
│   │   ├── core/        # config, security, database connection
│   │   ├── models/      # SQLAlchemy tables
│   │   ├── schemas/     # Pydantic request/response shapes
│   │   ├── services/    # business logic
│   │   └── ml/          # preprocessing, algorithm registry, training/evaluation
│   ├── tests/
│   └── requirements.txt
├── frontend/             # React (Vite) SPA
├── docs/                 # architecture, schema, API spec, reports
└── README.md
```

## Roadmap (Version 2)

- Real-time data ingestion via WebSockets
- Device/data source management
- Rule-based alerting on anomalies
- Model versioning and comparison
- Time-series forecasting
- Edge inference simulation
- LLM-based plain-English result explanations
