## The Big Picture

We structured MediSync around two architectural ideas that work well together: **microservices**
at the system level and **Hexagonal Architecture** inside each service.

At the system level, every bounded context as patients, doctors and appointments, runs as a
separate process with its own database schema and its own deployment lifecycle. At the service
level, each microservice is organized so that the business logic has absolutely no dependency
on NestJS, TypeORM, or RabbitMQ. Those are infrastructure details that can be swapped out
without touching a single use case.

<br>

<img width="935" height="608" alt="image" src="https://github.com/user-attachments/assets/51005f2a-c99e-4df4-9005-466256f1e303" />

<br>

<br>

## Service Map

| Service | Port | Responsibility |
|---|---|---|
| `api-gateway` | 3000 | Single HTTP entry point — proxies to downstream services |
| `auth-service` | 3001 | Stub — user identity (out of scope) |
| `patient-service` | 3002 | Patient CRUD + publishes `event.patient.registered` |
| `doctor-service` | 3003 | Doctor / specialty / schedule CRUD + publishes `event.doctor.profile-created` |
| `appointments-service` | 3004 | Full appointment lifecycle + email confirmation |

<br>

## Inside Each Service — Hexagonal Architecture

Every microservice uses the same internal folder structure:

```
src/
├── domain/               # Pure TypeScript — zero framework imports
│   ├── entities/         # Aggregate Roots with business behaviour
│   ├── value-objects/    # Immutable, self-validating types (Email, Phone)
│   ├── events/           # Domain event definitions
│   └── repositories/     # Port interfaces (Dependency Inversion)
│
├── application/          # Orchestrates domain objects
│   ├── use-cases/        # One class per use case with a single execute() method
│   ├── dtos/             # Input/output shapes with class-validator
│   └── ports/            # Interfaces for external dependencies
│
├── infrastructure/       # Adapters — implement ports with real technology
│   ├── persistence/      # TypeORM entities + repository implementations
│   ├── messaging/        # RabbitMQ publisher + event handlers
│   └── notifications/    # Nodemailer adapter (appointments-service only)
│
└── presentation/
    └── http/             # NestJS controllers — validate input, call use cases
```

The rule we enforced throughout: dependencies only point inward. `domain/` imports nothing
from outside itself. `infrastructure/` knows about `domain/` and `application/`, but neither
of those knows `infrastructure/` exists.

<br>

## How a Request Flows Through the System

Taking "register a patient" as the example, this pattern repeats for every write operation:

```
React App  →  POST /patients
    │
API Gateway (CORS, logging, proxying)
    │
PatientsController  →  CreatePatientUseCase.execute(dto)
    │
    ├─ checks for duplicate email via IPatientRepository
    ├─ Patient.create(props)  →  Email.create(), Phone.create()
    ├─ IPatientRepository.save(patient)
    └─ IEventPublisher.publish('event.patient.registered', payload)
              │
    PatientTypeOrmRepository  →  PostgreSQL
    RabbitMQEventPublisherAdapter  →  medi-sync.events exchange
              │
    appointments-service receives the event asynchronously
              │
HTTP 201 Created  →  React App
```

<br>

## Data Isolation

All services share one PostgreSQL instance but each operates in its own schema. No service
ever queries another service's tables. When the appointments-service needs a patient's name,
it reads from a local denormalized copy that arrived via the `event.patient.registered` event not from a join across schemas.

This trade-off — duplicating some data in exchange for complete independence is a deliberate
microservices decision.

<br>

## The API Gateway

The gateway is intentionally thin. It applies CORS policy, logs requests, and proxies
everything downstream. There is no business logic here — it is a routing layer, not an
orchestrator.

```
/patients/*      →  patient-service
/doctors/*       →  doctor-service
/appointments/*  →  appointments-service
```
