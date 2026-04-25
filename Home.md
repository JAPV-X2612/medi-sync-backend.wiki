<div align="center">

# MediSync Backend

**Medical Appointment Management System**

*Andrés Chavarro · Jesús Pinzón · Laura Rodríguez · Sergio Bejarano*

</div>

<br>

## What is MediSync?

MediSync is a medical appointment management platform built with an event-driven microservices
architecture. Patients can register, browse specialist doctors, pick a time slot, and get an
email confirmation — all without any service needing to talk directly to another one.

We built this project to put into practice the concepts covered throughout the course:
hexagonal architecture, DDD, TDD, BDD, event-driven design, and continuous delivery. Every
decision in the codebase ties back to one of those topics.

<br>

<!-- IMAGE PLACEHOLDER — System overview diagram -->
> 📷 _Insert system overview diagram here_

<br>

## How It Works

The **React + JavaScript** frontend is the only thing users ever interact with. Every request
goes through the **API Gateway**, which routes it to the right microservice. Services never
call each other directly — they communicate by publishing domain events over **RabbitMQ**.
Each service stores its own data in a dedicated **PostgreSQL** schema.

The backend is written in **TypeScript** on **Node.js 20**, using **NestJS** as the framework,
**TypeORM** for persistence, and **Jest** for testing. The whole system runs in Docker, and
every push to `main` goes through a GitHub Actions pipeline that builds, tests, and publishes
container images to GitHub Container Registry.

<br>

## Services

| Service | What it does |
|---|---|
| `api-gateway` | Single entry point — validates CORS, proxies all requests |
| `patient-service` | Patient registration and profile management |
| `doctor-service` | Doctor profiles, specialties, and schedule management |
| `appointments-service` | Full appointment lifecycle + email notifications |
| `auth-service` | Identity stub (out of scope for this iteration) |

<br>

## Key Decisions

| Decision | Why |
|---|---|
| Hexagonal Architecture per service | Domain logic stays framework-free and fully testable |
| One PostgreSQL schema per service | Each service owns its data — no cross-schema queries |
| RabbitMQ topic exchange for events | Producers don't need to know who their consumers are |
| Domain entity ≠ ORM entity | TypeORM never leaks into business logic |
| Contracts before code | Event and command shapes are agreed in `contracts/` before any service is written |
