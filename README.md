# Cold Storage Monitoring System

A production-style academic FastAPI project for monitoring cold storage warehouses, storage units, simulated sensor telemetry, automated threshold alerts, dashboards, and reports.

## Features

- FastAPI backend with SQLite and SQLAlchemy relationships
- Plain username/password authentication for academic use
- Hardcoded admin login: `admin` / `admin123`
- Database users, warehouses, storage units, telemetry, and alerts
- Background sensor simulator that generates telemetry every 30 seconds
- Monitoring engine for temperature, humidity, and door status alerts
- Admin and user dashboards with Chart.js charts and data tables
- Compliance, summary, and analytics report APIs
- Pytest tests for users, warehouses, and alerts

## Run

```bash
pip install -r requirements.txt
uvicorn app:app --reload
```

Open:

```text
http://127.0.0.1:8000/login
```

## Sample Accounts

- Admin: `admin` / `admin123`
- User: `alice` / `alice123`
- User: `bob` / `bob123`

## API Overview

- `POST /login`
- `POST /users`, `GET /users`, `GET /users/{id}`, `DELETE /users/{id}`
- `POST /warehouses`, `GET /warehouses`, `GET /warehouses/{id}`, `DELETE /warehouses/{id}`
- `POST /storage-units`, `GET /storage-units`, `GET /storage-units/{id}`, `DELETE /storage-units/{id}`
- `GET /telemetry`, `GET /telemetry/{id}`
- `GET /alerts`, `GET /alerts/{id}`
- `GET /reports/compliance`
- `GET /reports/summary`
- `GET /reports/analytics`

## Test

```bash
pytest
```
