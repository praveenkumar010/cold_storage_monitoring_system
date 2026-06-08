# Cold Storage Monitoring System

## Overview

The Cold Storage Monitoring System is a web-based application developed using FastAPI, SQLAlchemy, SQLite, and Jinja2 Templates. The system simulates IoT-based cold storage monitoring by generating telemetry data periodically and analyzing environmental conditions inside storage units.

The application supports both User and Admin roles and provides real-time monitoring, alert generation, analytics, and management of warehouses and storage units.

---

## Features

### User Features

* User Registration
* User Login
* Create Warehouse
* Create Storage Units
* View Own Warehouses
* View Own Storage Units
* View Recent Alerts (Latest 5)
* View Analytics Dashboard
* Alert Monitoring

### Admin Features

* Admin Login
* View All Users
* Delete Users
* View All Warehouses
* Update Warehouses
* Delete Warehouses
* View All Storage Units
* Update Storage Units
* Delete Storage Units
* View System-wide Analytics
* View Recent Alerts Across System
* Monitor Problematic Storage Units

---

## System Architecture

User
→ Warehouse
→ Storage Units
→ Telemetry Generation
→ Alert Generation
→ Analytics Dashboard

Admin
→ Manage Users
→ Manage Warehouses
→ Manage Storage Units
→ System Analytics
→ Alert Monitoring

---

## Database Design

### Users

* id
* username
* password

### Warehouses

* id
* name
* location
* user_id

### Storage Units

* id
* warehouse_id
* unit_name

### Telemetry

* id
* storage_unit_id
* temperature
* humidity
* door_status
* timestamp

### Alerts

* id
* storage_unit_id
* alert_type
* message
* severity
* timestamp

---

## Telemetry Simulation

The system automatically generates telemetry data every 5 seconds.

Generated Parameters:

* Temperature
* Humidity
* Door Status

---

## Alert Generation

Alerts are generated when:

### Temperature Alert

* Temperature below minimum threshold
* Temperature above maximum threshold

### Humidity Alert

* Humidity below minimum threshold
* Humidity above maximum threshold

### Door Alert

* Door remains open

---

## Analytics

### Dashboard Metrics

* Total Users
* Total Warehouses
* Total Storage Units
* Total Telemetry Records
* Total Alerts

### Dashboard Insights

* Most Problematic Storage Unit
* Most Common Alert Type

### Graphs

* Storage Unit Alert Counts
* Alert Type Distribution

---

## Technology Stack

### Backend

* FastAPI
* SQLAlchemy
* SQLite

### Frontend

* HTML
* CSS
* Jinja2 Templates
* Chart.js

### Background Processing

* FastAPI Background Tasks
* Telemetry Simulation Service

---

## Installation

### Clone Repository

```bash
git clone <repository_url>
cd cold_storage_monitoring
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

Linux/Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
uvicorn app:app --reload
```

---

## Default Admin Credentials

Username: admin

Password: admin123

---

## Project Outcome

The project demonstrates warehouse monitoring, telemetry simulation, alert generation, analytics reporting, role-based access control, and cold storage management through a centralized dashboard.
