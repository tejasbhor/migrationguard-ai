# Run MigrationGuard AI locally

Use the sample data in the [demo script](demo_agent_system.py). Work in a local test environment with no production integrations. The demo exercises a simulated incident and an approval workflow.

## Prerequisites

1. **Docker Desktop** - [Download here](https://www.docker.com/products/docker-desktop/)
2. **Python 3.11+** with `uv` - [Install uv](https://docs.astral.sh/uv/getting-started/installation/)
3. **Git** (already installed if you cloned this repo)

## Quick Setup (Windows)

### Option 1: Automated Setup (Recommended)

```cmd
cd migrationguard-ai
setup.cmd
```

This script will:
1. Check Docker is running
2. Start all infrastructure services
3. Wait for services to be healthy
4. Run database migrations
5. Create Kafka topics and Elasticsearch indices

### Option 2: Manual Setup

```cmd
cd migrationguard-ai

REM 1. Start infrastructure
docker-compose up -d

REM 2. Wait 30 seconds for services to start
timeout /t 30

REM 3. Check connectivity
uv run python scripts/check_infrastructure.py

REM 4. Run migrations
uv run alembic upgrade head

REM 5. Setup Kafka and Elasticsearch
uv run python scripts/setup_infrastructure.py
```

## Verify Setup

Check all services are healthy:

```cmd
docker-compose ps
```

All services should show "healthy" status.

## Run the Demo

Run from the repository root.

```cmd
uv run python demo_agent_system.py
```

You'll see:
- **Scenario 1**: Authentication errors → Pattern detection → Root cause analysis → Support ticket creation
- **Scenario 2**: Safe mode activation → All actions require approval → Manual deactivation

## Run Tests

Verify everything works:

```cmd
uv run pytest tests/unit/ -v
```

Use the final pytest summary to check the result. Record any failures or skipped tests.

## Start the API Server

```cmd
uv run uvicorn src.migrationguard_ai.api.app:app --reload
```

API will be available at: http://localhost:8000

API docs: http://localhost:8000/docs

## Start the Frontend (Optional)

```cmd
cd frontend
npm install
npm run dev
```

Frontend will be available at: http://localhost:3000

## Stop the local services

From the project root, run `docker compose stop` to stop the containers and keep the data.

[Project overview and troubleshooting](README.md) · [Infrastructure checks](scripts/check_infrastructure.py)
