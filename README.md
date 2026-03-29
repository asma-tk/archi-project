# ARCHI-PROJET

A microservices platform for tracking infections and contamination cases, with multiple frontends (public, doctors, agency) and an API gateway.

## Overview

The project is organized around:

- `backend_cases`: FastAPI + MySQL API (case and geographic point management)
- `backend-infections`: FastAPI + PostgreSQL API (infection management)
- `api-passerelle`: FastAPI gateway (proxy + frontend fallback)
- `front_public`: React/Vite interface for the public
- `front_doctors`: React/Vite interface for doctors
- `AGENCY_FRONT`: Streamlit interface for health agencies
- `api_notification`: FastAPI email notification API (separate service, not included in the root `docker-compose.yml`)

## Architecture (main runtime)

```text
front_public / front_doctors / AGENCY_FRONT
                |
        API Passerelle (8005)
          /               \
 backend_cases (8000)   backend-infections (8002)
        |                      |
   MySQL (3307)          PostgreSQL (5433)
```

## Used ports

| Service | Host port | Details |
|---|---:|---|
| `backend_cases` | `8000` | container `8002` exposed as `8000:8002` |
| `backend-infections` | `8002` | container `8002` exposed as `8002:8002` |
| `api-passerelle` | `8005` | unified gateway |
| MySQL | `3307` | container `3306` |
| PostgreSQL | `5433` | container `5432` |
| `front_public` (dev) | `5173`* | Vite (default) |
| `front_doctors` (dev) | `5173`* | Vite (default) |
| `AGENCY_FRONT` (Streamlit) | `8501` | `streamlit run front_agence.py` |

\* The Vite port may change automatically if it is already in use.

## Prerequisites

- Docker + Docker Compose
- Node.js 20+ and npm (for React frontends)
- Python 3.11+ (for local `AGENCY_FRONT` and `api_notification`)

## Quick start (full backend stack)

1. Go to the repository root.
2. Create a `.env` file (same directory as `docker-compose.yml`):

```env
DB_ROOT_PASSWORD=root
DB_NAME=ARCHI
DB_USER=promo2027
DB_PASSWORD=promo2026
```

3. Start the services:

```bash
docker compose up --build
```

4. Quick check:

- Gateway: `http://127.0.0.1:8005/health`
- Cases: `http://127.0.0.1:8000/cases`
- Infections: `http://127.0.0.1:8002/infection`

To fully reset the databases:

```bash
docker compose down -v
docker compose up --build
```

## Run frontends

### `front_public`

```bash
cd front_public
npm install
npm run dev
```

### `front_doctors`

```bash
cd front_doctors
npm install
npm run dev
```

### `AGENCY_FRONT` (Streamlit)

```bash
cd AGENCY_FRONT
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run front_agence.py
```

## Main endpoints

### Through the gateway (`http://127.0.0.1:8005`)

- `GET /cases`
- `POST /case`
- `PUT /case/{id}`
- `DELETE /case/{id}`
- `GET /infection`
- `GET /infection/{id}`
- `POST /infection`
- `PUT /infection/{id}`
- `DELETE /infection/{id}`

### Direct microservices

- Cases: `http://127.0.0.1:8000`
- Infections: `http://127.0.0.1:8002`

## Notification service (optional)

`api_notification` is not started by the root `docker-compose.yml`.

Run locally:

```bash
cd api_notification
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi "uvicorn[standard]" python-dotenv pydantic email-validator
export GMAIL_ADDRESS="your_address@gmail.com"
export GMAIL_APP_PASSWORD="your_app_password"
uvicorn main:app --reload --port 8010
```

## Project structure

```text
.
├── docker-compose.yml
├── backend_cases/
├── backend-infections/
├── api-passerelle/
├── front_public/
├── front_doctors/
├── AGENCY_FRONT/
└── api_notification/
```



## Notes

- Frontends call the gateway (`8005`) first, then fall back to direct APIs (`8000` / `8002`) if needed.
- The `backend_cases` service exposes FastAPI on container port `8002`, mapped to host port `8000`.# archi-project
