# FaultScene

![Tests](https://github.com/ma-dev-usa/FaultScene/actions/workflows/tests.yml/badge.svg)

FaultScene is a Dockerized microservice incident replay and root-cause analysis platform. It simulates production-style checkout failures across gateway, orders, inventory, and payments services, replays synthetic traffic, classifies likely root cause, and generates release-risk reports.

## Why This Exists

Production incidents often require engineers to inspect service logs, failed requests, dependency behavior, and recent changes before identifying root cause. FaultScene recreates that workflow in a local, repeatable environment.

This project demonstrates backend engineering, microservice debugging, API reliability, test automation, and production-support thinking.

## What This Demonstrates

- Dockerized microservice orchestration
- Synthetic traffic replay
- Failure scenario injection
- Root-cause classification
- Release-risk scoring
- Markdown incident report generation
- Pytest validation
- GitHub Actions CI

## Run the automated tests

From the repository root, using Python 3.11 (the version used by CI):

```bash
python -m venv .venv
# Activate the virtual environment for your shell before installing dependencies.
python -m pip install -r requirements.txt
python -m pytest -q
```

The GitHub Actions workflow runs the pytest suite on pushes and pull requests. These commands reproduce its test invocation; they do not by themselves verify a running Docker deployment.

## Architecture

```text
traffic-replayer
       |
       v
gateway-service
       |
       v
orders-service
   |          |
   v          v
inventory   payments
```
## Demo: Schema Drift Incident

FaultScene simulates a schema drift incident where the inventory service omits the expected `reservation_id` field. The orders service detects the incompatible response contract, the gateway returns upstream dependency failures, and FaultScene classifies the root cause.

### Tests Passing

![Tests passing](docs/screenshots/tests-passing.png)

### Dockerized Microservices

![Docker services running](docs/screenshots/docker-services-running.png)

### Traffic Replay

![Schema drift replay](docs/screenshots/schema-drift-replay.png)

### Root-Cause Classification

![Schema drift classification](docs/screenshots/schema-drift-classification.png)

### Release-Risk Gate

![Release risk gate](docs/screenshots/release-risk-gate.png)
