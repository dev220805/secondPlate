# SecondPlate – Surplus Food Rescue & Prediction Platform

SecondPlate is a full-stack food rescue platform that connects food donors (restaurants, canteens, hostels, and event venues) with recipients (NGOs, shelters, and community kitchens) to reduce food waste.

It also uses a machine learning model to forecast next-day food surplus, helping organizations plan pickups and allocate volunteers in advance.

## Live Demo

- **Web Application:** https://secondplate-pi.vercel.app
- **API Documentation:** https://secondplate-api.onrender.com/docs

*Note: The free-tier backend may take 30–60 seconds to wake up after inactivity.*

## Key Features

- **Donor & Recipient Accounts:** JWT-based authentication with support for guest access.
- **Food Listings:** Donors can publish surplus food with quantity, category, location, and expiry details.
- **Browse & Claim:** Recipients can discover and claim available food listings.
- **Interactive Map:** Location-based food discovery using React Leaflet and OpenStreetMap.
- **Freshness & Urgency Tracking:** Listings are ranked using an explainable urgency score with live countdowns.
- **Impact Analytics:** Track meals rescued, food saved, CO₂ emissions avoided, and people served.
- **ML-Based Predictions:** Forecast next-day surplus for individual donors using a Gradient Boosting Regressor.
- **Prediction Explainability:** View the factors influencing each forecast through feature attribution.
- **Responsive UI:** Modern dashboard with light/dark themes and mobile-friendly navigation.

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLite, SQLAlchemy |
| Migrations | Alembic |
| Machine Learning | Scikit-learn, Pandas, NumPy, Joblib |
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| Visualization | Recharts, React Leaflet |
| Authentication | JWT, PBKDF2 |
| Deployment | Docker, Render, Vercel |

## Architecture

```text
       Donors & Recipients
               |
               v
      React + TypeScript UI
               |
          REST API
               |
               v
          FastAPI Backend
          /      |       \
         /       |        \
   Services   ML Model   Authentication
      |          |             |
      v          v             v
  PostgreSQL  Predictions    JWT
      |
      v
 Impact Analytics
```

The backend follows a layered architecture with separate routers, schemas, services, database models, and ML modules.

## Machine Learning Model

SecondPlate uses a **GradientBoostingRegressor** to predict the next day's surplus food quantity for each donor.

- **Features:** Donor type, day of week, weekends, seasonality, holidays, previous-day surplus, 7-day and 30-day rolling averages, and trends.
- **Training:** Uses a chronological 80/20 train-test split to avoid future-data leakage.
- **Explainability:** Feature importance and per-donor attribution explain the factors behind predictions.
- **Confidence:** Estimated using recent donor-level surplus volatility.

Typical reported evaluation metrics:

| Metric | Value |
|---|---:|
| MAE | ~5.8 servings |
| RMSE | ~9.2 servings |
| R² | ~0.81 |

The model is trained during Docker image creation and can also be retrained using the API.

## Project Structure

```text
├── backend/
│   ├── app/
│   │   ├── core/          # Configuration, security and dependencies
│   │   ├── db/            # Database engine and sessions
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── routers/       # API endpoints
│   │   ├── services/      # Business logic and analytics
│   │   ├── ml/            # Training, prediction and explainability
│   │   └── seed/          # Synthetic data generation
│   ├── alembic/           # Database migrations
│   ├── tests/             # Automated tests
│   └── requirements.txt
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── lib/
│       ├── state/
│       └── hooks/
│
├── docker-compose.yml
├── render.yaml
└── .github/workflows/
```

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js and npm
- Git
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Yuvraj0208/secondplate.git
cd secondplate
```

### 2. Start with Docker (Recommended)

```bash
docker compose up --build
```

Docker automatically:
- Starts PostgreSQL 15.
- Applies Alembic migrations.
- Seeds sample data if the database is empty.
- Trains and loads the ML model.
- Starts the backend and frontend services.

Open the application:

| Service | URL |
|---|---|
| Web Application | http://localhost:8080 |
| API Documentation | http://localhost:8000/docs |
| Health Check | http://localhost:8000/health |

### 3. Run Locally Without Docker

**Backend:**

```bash
cd backend

python -m venv .venv
```

Activate the environment:

```powershell
# Windows
.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install dependencies and initialize the application:

```bash
pip install -r requirements.txt
alembic upgrade head
python -m app.seed.seed
python -m app.ml.train
uvicorn app.main:app --reload
```

**Frontend:**

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173` and the backend at `http://localhost:8000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register as donor or recipient |
| POST | `/api/auth/login` | Authenticate user |
| GET | `/api/auth/me` | Get current user |
| GET | `/api/listings` | Browse available food listings |
| POST | `/api/listings` | Create a food listing |
| POST | `/api/listings/{id}/claim` | Claim a food listing |
| GET | `/api/donors` | List donors |
| GET | `/api/recipients` | List recipients |
| GET | `/api/impact/summary` | Retrieve impact KPIs |
| GET | `/api/impact/trends` | Retrieve analytics and trends |
| GET | `/api/predictions/surplus` | Get next-day surplus predictions |
| GET | `/api/predictions/{donor_id}/explain` | Explain an individual prediction |
| POST | `/api/ml/retrain` | Retrain the ML model |

Full API documentation is available through Swagger at `/docs`.

## Configuration

Backend configuration is managed through `backend/.env`:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Database connection string |
| `SECRET_KEY` | JWT signing key |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT expiration time |
| `CORS_ORIGINS` | Allowed frontend origins |
| `MODEL_DIR` | ML model storage location |
| `ENVIRONMENT` | Application environment |

Frontend configuration:

```env
VITE_API_BASE=your_backend_api_url
```

For local development, the frontend can use its configured Vite proxy.

## Deployment

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** Render PostgreSQL
- **Containerization:** Docker and Docker Compose

The repository includes a `render.yaml` Blueprint for provisioning the backend and database together.

## Engineering Highlights

- Layered FastAPI architecture separating routing, validation, and business logic.
- SQL-based aggregation for efficient impact analytics.
- SQLite and PostgreSQL compatibility through a configurable database URL.
- Database constraints and indexes for data integrity and query performance.
- Explainable ML predictions without additional SHAP dependencies.
- JWT authentication with secure password hashing using PBKDF2.
- Automated database migrations and synthetic data seeding.
- Automated keep-alive workflow for the hosted demo.

---

**SecondPlate – Rescue surplus food. Reduce waste. Make an impact.**
