DDD is the reason the codebase looks the way it does. Instead of designing around database
tables or HTTP endpoints, we started from the business domain, and let that shape the code structure.

<br>

## Ubiquitous Language

One of the first things DDD asks is that the team and the business speak the same language, and
that language lives directly in the code. In MediSync, what you'd say in a meeting is exactly
what you find in the codebase:

| Business term | Code |
|---|---|
| Patient | `Patient` entity in `patient-service` |
| Request an appointment | `RequestAppointmentUseCase` + `Appointment.request()` |
| Confirm an appointment | `ConfirmAppointmentUseCase` + `appointment.confirm()` |
| Appointment status | `AppointmentStatus` enum: PENDING, CONFIRMED, CANCELLED, COMPLETED, RESCHEDULED |

There's no translation layer between the domain vocabulary and what's in the code.

<br>

## Bounded Contexts

We split the system into three bounded contexts, each owning its own domain model:

| Bounded Context | Service | What it owns |
|---|---|---|
| Patient Management | `patient-service` | Patient identity, demographics, document data |
| Doctor Management | `doctor-service` | Doctor profiles, specialties, available schedules |
| Appointment Management | `appointments-service` | Appointment lifecycle, status transitions, notifications |

A "patient" inside the appointments-service is not the same object as in the patient-service.
It's a denormalized snapshot — just the name and email embedded in the `Appointment` aggregate.
Each context uses the model it needs, nothing more.

<br>

```mermaid
flowchart LR
    subgraph PC["Patient Context\npatient-service"]
        PAT["Patient\nAggregate"]
    end

    subgraph DC["Doctor Context\ndoctor-service"]
        DOC["Doctor\nAggregate"]
        SPEC["Specialty"]
        SCHED["Schedule"]
    end

    subgraph AC["Appointment Context\nappointments-service"]
        APPT["Appointment\nAggregate"]
    end

    PAT -->|event.patient.registered| AC
    DOC -->|event.doctor.profile-created| AC
    APPT -->|event.appointment.*| PC
    APPT -->|event.appointment.*| DC

    classDef ctx  fill:#1e3a8a,color:#fff,stroke:#000
    classDef agg  fill:#1e40af,color:#fff,stroke:none
    classDef rel  fill:#0f766e,color:#fff,stroke:none

    class PAT,DOC,SPEC,SCHED,APPT agg
```

<br>

## Aggregate Roots

The three main aggregates in the system are `Patient`, `Doctor`, and `Appointment`.

`Patient` and `Doctor` are relatively straightforward — they hold profile data, enforce
format rules through value objects, and expose an `update()` method that keeps the
`updatedAt` timestamp fresh.

`Appointment` is where most of the domain logic lives. It manages its own lifecycle through
four state-changing methods, each with a guard that prevents illegal transitions:

- `confirm()` — only from PENDING
- `cancel()` — not from COMPLETED or already CANCELLED
- `reschedule(newTime)` — not from CANCELLED or COMPLETED
- `complete(notes)` — only from CONFIRMED

All of this lives on the entity itself. The use case calls `appointment.confirm()` and the
entity decides whether that transition is valid.

```mermaid
stateDiagram-v2
    [*] --> PENDING : request()
    PENDING --> CONFIRMED : confirm()
    PENDING --> CANCELLED : cancel()
    CONFIRMED --> CANCELLED : cancel()
    CONFIRMED --> RESCHEDULED : reschedule()
    CONFIRMED --> COMPLETED : complete()
    RESCHEDULED --> CONFIRMED : confirm()
    CANCELLED --> [*]
    COMPLETED --> [*]
```

<br>

## Value Objects

`Email` and `Phone` are value objects used in both `patient-service` and `doctor-service`.
They're immutable, self-validating, and only creatable through factory methods. `Email.create()`
normalizes to lowercase, validates the format, and throws if the input is invalid.

The result: by the time a `Patient` or `Doctor` object exists, its contact data is guaranteed
valid. No downstream null check or format guard is needed.

<br>

## Domain Events

Domain events are how bounded contexts stay in sync without coupling. When a patient registers,
the patient-service publishes `event.patient.registered`. The appointments-service receives it
and caches the patient's name and email locally — so it can display appointment data without
ever calling the patient-service at read time.

Every significant state change in the system produces an event. The routing key naming convention
(`event.<aggregate>.<past-tense-verb>`) keeps events readable as business facts.

<br>

## Application Layer

The application layer sits between the presentation and the domain. Use cases live here. They
receive a DTO, call domain methods to enforce rules, persist changes through repository ports,
publish events, and return a response DTO.

Use cases don't make decisions, the entities do. Use cases don't know about HTTP or RabbitMQ, whose are resolved by the DI container. They are pure orchestration: they describe what happens,
not how it's stored or transmitted.
