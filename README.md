# 🚀 Backend Developer Technical Assessment

##  Overview
This project implements a data pipeline system using Flask, FastAPI, and PostgreSQL, fully containerized with Docker.

###  Data Flow
Flask (Mock API) → FastAPI (Ingestion Pipeline) → PostgreSQL → API Response

---

## Tech Stack
- Python 3.10+
- Flask (Mock Server)
- FastAPI (Pipeline Service)
- SQLAlchemy (ORM)
- PostgreSQL (Database)
- Docker & Docker Compose

---

##  Project Structure
backend-assessment/
├── docker-compose.yml
├── README.md
├── mock-server/
│   ├── app.py
│   ├── data/customers.json
│   ├── Dockerfile
│   └── requirements.txt
└── pipeline-service/
    ├── main.py
    ├── database.py
    ├── models/
    │   └── customer.py
    ├── services/
    │   └── ingestion.py
    ├── Dockerfile
    └── requirements.txt

---

##  Setup Instructions

### 1. Clone Repository
git clone https://github.com/RamaPenta/backend-assessment.git
cd backend-assessment

### 2. Run Services
docker-compose up --build

---

##  Services & Ports

| Service           | Port |
|------------------|------|
| Flask Mock API   | 5000 |
| FastAPI Pipeline | 8000 |
| PostgreSQL       | 5432 |

---

##  API Endpoints

###  Flask Mock Server (Port 5000)

- GET /api/customers?page=1&limit=10  
- GET /api/customers/{id}  
- GET /api/health  

---

###  FastAPI Pipeline (Port 8000)

- POST /api/ingest  
  Fetch data from Flask and store in PostgreSQL

  Response:
  {
    "status": "success",
    "records_processed": 20
  }

- GET /api/customers?page=1&limit=10  
- GET /api/customers/{id}  

---

##  Testing

Test Flask API:
curl http://localhost:5000/api/customers?page=1&limit=5

Run Ingestion:
curl -X POST http://localhost:8000/api/ingest

Fetch Data from DB:
curl http://localhost:8000/api/customers?page=1&limit=5

---

##  Features
- JSON-based mock data (20+ customers)
- Pagination support
- Data ingestion with auto-pagination
- Upsert logic (insert/update)
- PostgreSQL integration
- Fully Dockerized setup

---

##  Notes
- Ensure Docker Desktop is running
- PostgreSQL runs inside container
- FastAPI uses DATABASE_URL from docker-compose

---

##  Author
Rama Penta

---

##  Submission Checklist
- [x] Flask API working
- [x] FastAPI ingestion working
- [x] PostgreSQL integration
- [x] Docker Compose working
- [x] README added
