# Farmer Intelligence

**Grow Smarter. Farm Better. Secure Tomorrow.**

An AI-powered smart agriculture and farmer support platform designed for farmers, agricultural students, and consultants across Tamil Nadu, India.

---

## Key Features

- **Bilingual Interface (English & Tamil / தமிழ்)**: Persistent language toggle translating navigation, UI labels, and AI Assistant guidance.
- **Farmer Dashboard**: Personalized KPIs, 7-day weather & soil moisture charts, active crop tracking, alerts, and district switching across 16+ Tamil Nadu districts.
- **AI Crop Disease Detection**: Image upload & preview for Rice, Maize, Tomato, Cotton, and Banana with deterministic OpenCV screening (clearly labelled as preliminary demo screening unless trained weights are supplied via `DISEASE_MODEL_PATH`) and detection history.
- **Smart Irrigation Assistant**: Transparent FAO-56-inspired water-balance engine computing exact liters required, timing, reasoning, and water-saving tips (including Alternate Wetting & Drying for paddy).
- **Weather Intelligence**: Live weather observations & 7-day forecasts (Open-Meteo API with transparent offline demo fallback), interactive Leaflet OpenStreetMap district views, heavy rainfall warnings, and drought-risk indicators.
- **Soil Health Analysis**: Interpret Soil Health Card N, P, K, pH, and moisture values with deficiency indicators, suitable crop suggestions, and fertilizer guidance.
- **AI Crop Recommendation**: Scikit-learn `RandomForestClassifier` trained on Tamil Nadu crop suitability ranges combined with transparent agronomic rules.
- **Market Price Intelligence**: Historical price trends and cross-market comparisons across Tamil Nadu regulated markets (supports live `data.gov.in` AGMARKNET API via `DATA_GOV_API_KEY` or clearly labelled reference dataset).
- **Farming Cost & Profit Calculator**: Calculate total cultivation cost, estimated revenue, net profit/loss estimate, cost per acre, and break-even price.
- **AI Agricultural Assistant**: Bilingual conversational assistant for crop management, irrigation, diseases, soil prep, weather, and market decisions (optional Gemini API integration via `GEMINI_API_KEY` with built-in agronomy engine fallback).
- **Farming History & Profile/Settings**: Log field activities, manage multiple farm plots, and submit feedback.
- **Admin Dashboard**: Role-protected analytics across registered farmers, districts, crops, disease scans, and feedback.

---

## Technology Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, React Router, Recharts, Lucide React, Leaflet / React-Leaflet
- **Backend**: Python 3.12, FastAPI, SQLAlchemy, Pydantic, Scikit-learn, Pandas, NumPy, OpenCV, Pillow, HTTPX
- **Database & Auth**: PostgreSQL / Supabase (full schema + RLS in `supabase/schema.sql`), JWT authentication (`python-jose`, `bcrypt`), with local SQLite relational fallback for zero-config development

---

## Installation & Setup

### 1. Environment Variables
Copy `.env.example` to `.env` in the project root (and optionally `frontend/.env` for `VITE_*` public vars):
```bash
cp .env.example .env
```
Important variables:
- `JWT_SECRET`: Secret key for backend JWT signing.
- `DATABASE_URL`: PostgreSQL / Supabase connection string (leave empty to use local SQLite `farmer_intelligence.db`).
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`: Optional Supabase credentials.
- `DATA_GOV_API_KEY`: Optional `data.gov.in` key for live AGMARKNET mandi prices.
- `GEMINI_API_KEY`: Optional Gemini key for enhanced conversational responses.
- `DISEASE_MODEL_PATH`: Optional path to trained pathology model weights.

### 2. Database Configuration (Supabase / PostgreSQL)
Run [`supabase/schema.sql`](supabase/schema.sql) in the Supabase SQL Editor to create all 12 tables (`profiles`, `farms`, `crops`, `crop_detections`, `soil_reports`, `irrigation_records`, `weather_records`, `market_prices`, `farming_expenses`, `notifications`, `farming_activities`, `feedback`) along with Row Level Security (RLS) policies.

### 3. Backend Setup
```bash
cd backend
uv venv .venv --python 3.12
uv pip install -r requirements.txt --python .venv/Scripts/python.exe
.venv/Scripts/uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 4. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

---

## Demo Accounts (Seeded for Evaluation)
- **Demo Farmer**: `farmer@farmerintel.in` / `Farmer@123`
- **Demo Admin**: `admin@farmerintel.in` / `Admin@123`

---

## API Overview
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PUT /api/auth/profile`
- `GET /api/dashboard?district=Thanjavur`
- `GET/POST/DELETE /api/farms`, `GET/POST /api/crops`
- `POST /api/disease/analyze` (multipart image), `GET /api/disease/history`
- `POST /api/irrigation/analyze`, `GET /api/irrigation/history`
- `GET /api/weather?district=Thanjavur`
- `POST /api/soil/analyze`, `GET /api/soil/history`
- `POST /api/crop-recommendation`
- `GET /api/market-prices?commodity=Rice&district=Thanjavur`
- `POST /api/expenses/calculate`, `GET /api/expenses/history`, `DELETE /api/expenses/{id}`
- `POST /api/assistant/chat`
- `GET /api/history`, `POST/DELETE /api/activities`, `POST /api/feedback`
- `GET /api/admin/overview` (Admin only)
