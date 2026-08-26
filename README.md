# CloudOps API — CI/CD Pipeline

A simple REST API built with **Python and FastAPI**, used to implement a complete and automated **CI/CD pipeline with GitHub Actions**.

The project integrates automated testing, Static Application Security Testing (SAST), Docker containerization, Docker Hub publishing, GitFlow, branch protection, and GitHub Secrets.

---

## Overview

The pipeline was designed according to the following workflow:

```text
feature/*
    │
    │ Pull Request
    ▼
develop
    │
    ├── Pytest
    └── Semgrep SAST
    │
    │ Pull Request
    ▼
main
    │
    │ Merge
    ▼
CD Pipeline
    │
    ├── Docker Build
    ├── Docker Hub Login
    └── Docker Push
           │
           ├── latest
           └── Commit SHA
```

---

## Technologies

- Python 3.13
- FastAPI
- Uvicorn
- Pytest
- Semgrep
- Docker
- GitHub Actions
- Docker Hub
- GitFlow

---

## API

The API provides two endpoints.

| Method | Endpoint  | Description                           |
| ------ | --------- | ------------------------------------- |
| `GET`  | `/`       | Returns the API greeting and version  |
| `GET`  | `/health` | Returns the application health status |

### `GET /`

```json
{
  "mensagem": "Hello World - CloudOps Pipeline!",
  "status": "online",
  "versao": "1.0.0"
}
```

### `GET /health`

```json
{
  "status": "healthy"
}
```

---

## Project Structure

```text
cloudops-api/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── .dockerignore
├── Dockerfile
├── README.md
└── requirements.txt
```

---

# Local Development

## Requirements

- Python 3.13+
- Docker, if running the containerized version

## Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

## Install Dependencies

```bash
python -m pip install -r requirements.txt
```

## Run the API

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

The API will be available at:

```text
http://localhost:8000
```

Endpoints:

```text
http://localhost:8000/
http://localhost:8000/health
```

---

# Automated Tests

The project uses **Pytest** for unit and API endpoint testing.

Run the tests locally:

```bash
python -m pytest tests/ -v
```

The test suite validates:

- HTTP status codes;
- `/` response content;
- `/health` response content;
- API status and version.

The pipeline is configured to fail if any test fails.

Example successful execution:

```text
5 passed
```

---

# Docker

The application is containerized using a lightweight Python image:

```dockerfile
FROM python:3.13-slim
```

A `.dockerignore` file is also included to prevent unnecessary files from being sent to the Docker build context.

## Build the Image

```bash
docker build -t cloudops-api:1.0.0 .
```

## Run the Container

```bash
docker run -d --name cloudops-api -p 8000:8000 cloudops-api:1.0.0
```

Test the API:

```bash
curl http://localhost:8000/
```

```bash
curl http://localhost:8000/health
```

Stop and remove the container:

```bash
docker stop cloudops-api
docker rm cloudops-api
```

---

# Continuous Integration

The CI workflow is defined in:

```text
.github/workflows/ci.yml
```

It runs automatically for Pull Requests targeting:

- `develop`
- `main`

The pipeline performs:

```text
Pull Request
     │
     ├── Checkout
     │
     ├── Setup Python
     │
     ├── Install dependencies
     │
     ├── Run Pytest
     │
     └── Run Semgrep
```

## Pytest

The pipeline executes:

```bash
python -m pytest tests/ -v
```

A failed test causes the CI job to fail.

## SAST — Semgrep

Semgrep is integrated into the CI pipeline using the Python ruleset:

```text
p/python
```

This provides static security analysis of the Python source code.

Security findings are visible in the GitHub Actions logs.

---

# Continuous Delivery

The CD workflow is defined in:

```text
.github/workflows/cd.yml
```

It runs **only when code is pushed to `main`**:

```yaml
on:
  push:
    branches:
      - main
```

The CD pipeline performs:

```text
Merge → main
     │
     ▼
GitHub Actions
     │
     ├── Checkout
     ├── Setup Docker Buildx
     ├── Login to Docker Hub
     └── Build and Push Image
```

The Docker image is published with two tags:

```text
latest
<commit SHA>
```

This provides both a moving production tag and an immutable reference to the exact commit used to build the image.

---

# Docker Hub

Docker Hub repository:

[Docker Hub — deverikyls/cloudops-api](https://hub.docker.com/repository/docker/deverikyls/cloudops-api?utm_source=chatgpt.com)

Published image:

```text
deverikyls/cloudops-api
```

Example published tags:

```text
deverikyls/cloudops-api:latest
deverikyls/cloudops-api:2738c67ee7088a3dcc2c40012471868aa0a0de7b
```

The CD pipeline successfully published both tags.

The published image was built for:

```text
linux/amd64
```

---

# GitHub Secrets

Docker Hub credentials are stored as **GitHub Actions Secrets** and are never hard-coded in the repository.

Configured secrets:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

The workflow accesses them through:

```yaml
${{ secrets.DOCKERHUB_USERNAME }}
${{ secrets.DOCKERHUB_TOKEN }}
```

No credentials are stored in source code or exposed in the workflow configuration.

---

# GitFlow

The project follows a GitFlow-based branching strategy.

```text
feature/*
    │
    │ Pull Request
    ▼
develop
    │
    │ Pull Request
    ▼
main
```

Main branches:

- `main` — production
- `develop` — integration
- `feature/*` — feature development

The repository history includes Pull Requests demonstrating:

```text
feature/* → develop
develop → main
```

---

# Branch Protection

The `main` branch is protected to prevent uncontrolled production changes.

Configured protections include:

- Pull Request required before merging;
- Required status checks;
- `Run tests` required;
- `Run Semgrep SAST` required;
- Branch must be up to date before merging;
- Conversation resolution required;
- Force pushes blocked;
- Branch deletion restricted.

Therefore, production changes must pass the configured CI validations before being merged.

---

# Pipeline Flow

The complete CI/CD process is:

```text
                     ┌─────────────────┐
                     │    feature/*    │
                     └────────┬────────┘
                              │
                         Pull Request
                              │
                              ▼
                     ┌─────────────────┐
                     │     develop     │
                     └────────┬────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                 Pytest              Semgrep
                    │                   │
                    └─────────┬─────────┘
                              │
                         Pull Request
                              │
                              ▼
                     ┌─────────────────┐
                     │  main (protected)│
                     └────────┬────────┘
                              │
                            Merge
                              │
                              ▼
                     ┌─────────────────┐
                     │       CD        │
                     └────────┬────────┘
                              │
                       Docker Build
                              │
                              ▼
                     ┌─────────────────┐
                     │   Docker Hub    │
                     ├─────────────────┤
                     │     latest      │
                     │       SHA       │
                     └─────────────────┘
```

---

# Challenge Acceptance Criteria

| Requirement                    | Status       |
| ------------------------------ | ------------ |
| FastAPI REST API               | ✅ Completed |
| `GET /` endpoint               | ✅ Completed |
| `GET /health` endpoint         | ✅ Completed |
| Pytest tests                   | ✅ Completed |
| Pipeline fails on test failure | ✅ Completed |
| Semgrep SAST                   | ✅ Completed |
| Python Semgrep ruleset         | ✅ Completed |
| Functional Dockerfile          | ✅ Completed |
| Docker image build             | ✅ Completed |
| Docker Hub publication         | ✅ Completed |
| `latest` tag                   | ✅ Completed |
| Commit SHA tag                 | ✅ Completed |
| GitFlow strategy               | ✅ Completed |
| `main` branch                  | ✅ Completed |
| `develop` branch               | ✅ Completed |
| `feature/*` branches           | ✅ Completed |
| CI on PR → `develop`           | ✅ Completed |
| CI on PR → `main`              | ✅ Completed |
| CD only on `main`              | ✅ Completed |
| Docker Hub GitHub Secrets      | ✅ Completed |
| Protected `main` branch        | ✅ Completed |
| Feature → develop PR           | ✅ Completed |
| Develop → main PR              | ✅ Completed |
| Public GitHub repository       | ✅ Completed |
| Pipeline documentation         | ✅ Completed |

---

# Final Result

The project implements a complete CI/CD workflow with:

```text
GitFlow
   +
Pull Requests
   +
Automated Tests
   +
SAST
   +
Docker
   +
GitHub Actions
   +
Docker Hub
   =
Complete CI/CD Pipeline
```

The final deployment flow is fully automated from **feature development to Docker image publication**.
