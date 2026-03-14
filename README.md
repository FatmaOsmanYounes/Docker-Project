# Task Manager DevOps Project

## Name

**Fatma Osman Mahmoud**

---

## Project Overview

This project demonstrates a **containerized task manager application** built using Docker and Docker Compose as part of a DevOps lab.

The application is composed of multiple services working together:

* **Flask API** (2 instances) running with Gunicorn
* **PostgreSQL** database
* **Redis** cache
* **Nginx** reverse proxy with HTTPS
* **Docker Compose** for orchestration

The architecture simulates a **production-like microservices environment** with load balancing and health monitoring.

---

## Architecture

The system consists of the following services:

| Service    | Description                                |
| ---------- | ------------------------------------------ |
| Flask1     | First Flask API instance                   |
| Flask2     | Second Flask API instance                  |
| PostgreSQL | Database for storing tasks                 |
| Redis      | Cache layer                                |
| Nginx      | Reverse proxy and load balancer with HTTPS |

Nginx distributes requests between the two Flask instances.

---

## Project Structure

```
task-manager/
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── flask_app.py
│
├── conf/
│   └── nginx.conf
│
├── ssl/
│   └── generate_ssl.sh
│
└── .gitignore
```

---

## Features

* Multi-container application
* Load balancing using Nginx
* PostgreSQL database integration
* Redis caching
* HTTPS support using self-signed SSL
* Health checks for services
* Non-root container security
* Multi-stage Docker build

---

## Running the Project

### 1 Generate SSL Certificate

```
cd ssl
bash generate_ssl.sh
```

---

### 2 Start the application

```
docker compose up -d
```

---

### 3 Check running services

```
docker compose ps
```

All services should show **healthy status**.

---

### 4 Open the application

```
https://localhost
```

The page should display:

```
DB: Connected
Redis: Connected
```

---

### 5 Test health endpoint

```
curl -k https://localhost/api/health
```

Expected response:

```
{"status":"healthy","db":true,"redis":true}
```

---

## Technologies Used

* Docker
* Docker Compose
* Python Flask
* Gunicorn
* PostgreSQL
* Redis
* Nginx
* Alpine Linux

---

## Notes

* The `.env` file is intentionally excluded from the repository for security reasons.
* All services include health checks to ensure reliability.
* Nginx acts as a reverse proxy and load balancer for the Flask API.


