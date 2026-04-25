MediSync runs entirely in Docker. A single `docker-compose.yml` at the repository root starts
everything, infrastructure and microservices with one command. On top of that, every push to
a tracked branch triggers a GitHub Actions pipeline that builds, tests, analyses, and publishes
container images automatically.

<br>

## Running Locally

```bash
# Copy the environment template
cp .env.example .env

# Start everything
docker compose up --build

# Stop (data is preserved in named volumes)
docker compose down

# ⚠ Stop and destroy all data
docker compose down -v
```

All services are connected through a shared bridge network (`medi-sync-network`) and refer to
each other by service name as hostname — `postgres`, `rabbitmq`, `patient-service`, etc.

<br>

## Multi-Stage Docker Builds

Every service Dockerfile uses a two-stage build to keep production images lean:

- **Stage 1 — builder:** installs all dependencies (including dev), compiles TypeScript to `dist/`
- **Stage 2 — runner:** fresh `node:20-alpine` image, installs only production dependencies,
  copies `dist/` from the builder stage

The final image never contains TypeScript, Jest, or any build tooling. It runs `node dist/main`
and nothing else.

<br>

## Health Checks and Startup Order

Both infrastructure services declare health checks so microservices don't try to connect before
the database or broker is ready:

- **PostgreSQL** — `pg_isready` probe, checked every 10 seconds
- **RabbitMQ** — `rabbitmq-diagnostics ping`, checked every 10 seconds

All microservices declare `depends_on: condition: service_healthy` for both. Docker Compose
won't start a service until its dependencies pass their health check.

<br>

## Data Persistence

Named volumes keep data alive across container restarts:

| Volume | What it holds |
|---|---|
| `postgres-data` | All PostgreSQL schemas (patient, doctor, appointment) |
| `rabbitmq-data` | RabbitMQ queues and messages |

`docker compose down` removes containers but keeps volumes. `docker compose down -v` deletes
everything, don't run that without being sure.

<br>

## CI/CD Pipeline

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/c518c7c9-085d-4800-aaaa-7e8137cf91f8" />

The pipeline has three stages that run in sequence. No stage starts until the previous one
passes, and no image is published unless all three succeed.

```
push / pull_request
        │
        ▼
  Stage 1: Build & Test      ← runs in parallel for all 4 services
        │ all pass
        ▼
  Stage 2: SonarCloud        ← quality gate evaluation
        │ gate passes + branch is main
        ▼
  Stage 3: Deploy            ← builds and pushes Docker images to ghcr.io
```

<br>

<br>

### Stage 1 — Build & Test

Runs in parallel for `patient-service`, `doctor-service`, `appointments-service`, and
`api-gateway` using a matrix strategy. Each job:

1. Sets up Node.js 20 with npm cache
2. Installs dependencies
3. Compiles TypeScript — fails immediately on type errors
4. Runs Jest with coverage
5. Uploads the `lcov.info` report as an artifact for Stage 2

`fail-fast: false` on the matrix means all four services are evaluated even if one fails,
the team sees the full picture in one run.

<br>

### Stage 2 — SonarCloud

Runs after all Stage 1 jobs pass. Downloads the four coverage reports and submits them along
with the source code to SonarCloud, which evaluates:

- Coverage (minimum 80%)
- Code smells and duplications
- Security hotspots
- Maintainability and reliability ratings

A full git history is fetched so SonarCloud can produce accurate blame annotations and
new-code metrics.

<br>

### Stage 3 — Deploy

Only runs on pushes to `main`. Builds and pushes Docker images to GitHub Container Registry
(`ghcr.io`) in parallel for all four services. Each image gets two tags:

- `:latest` — always points to the most recent successful build
- `:<git-sha>` — immutable, traces any deployed image back to the exact commit

Layer caching via GitHub Actions cache (`type=gha`, scoped per service) keeps build times
short by reusing unchanged layers across runs.

<br>

## Triggers

| Event | Branches | Stages that run |
|---|---|---|
| `push` | `main`, `staging`, `development` | All three (deploy only on `main`) |
| `pull_request` | `main`, `staging`, `development` | Stage 1 + Stage 2 only |

Pull requests never trigger a deployment — only a direct push to `main` after all quality
checks pass produces a publishable image.

<br>

## Quality as a Deployment Gate

The pipeline makes quality non-negotiable. There is no path from source code to a published
image that bypasses the tests or the SonarCloud gate. A service with failing tests, a
TypeScript error, or a quality gate failure simply doesn't ship.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/0d36f7e4-0c00-4218-8d31-605e24b88936" />