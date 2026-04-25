One of the goals of this project was to apply design principles in a way that is visible and
traceable in the code, not just mentioned in a document. Here's how SOLID, DRY, KISS, and
YAGNI each show up in MediSync.

<br>

## SOLID

<br>

### Single Responsibility

Every class in the project has one job. Controllers parse HTTP requests and delegate — that's
it. Use cases run exactly one business operation. Domain entities enforce invariants. Repository
adapters handle persistence mapping. None of these bleed into each other.

The clearest example is `CreatePatientUseCase`: it checks for duplicates, creates the patient,
persists it, and publishes an event. If the email validation rule changes, only the `Email`
value object changes. If the HTTP response shape changes, only the DTO changes. Nothing touches
the use case.

<br>

### Open / Closed

We never modified an existing use case to add new behaviour, we added a new one. The
appointments-service ships eight independent use cases: request, confirm, cancel, reschedule,
complete, and three read operations. When a new operation is needed, a new file is created.
Existing classes are closed to modification.

<br>

### Liskov Substitution

Every repository adapter fully implements its port interface. A use case that depends on
`IPatientRepository` works the same whether the underlying adapter is talking to PostgreSQL
or returning hard-coded values from a test mock. In tests, we exploit this constantly, the
real adapter is swapped for a Jest mock and the use case produces correct results either way.

<br>

### Interface Segregation

Ports expose only what the use case needs. The event publisher port has a single method:
`publish(routingKey, payload)`. The use case has no access to connection management, channel
setup, or acknowledgement logic. No interface in the project bundles more than its specific
consumer needs.

<br>

### Dependency Inversion

Use cases depend on interfaces, never on concrete classes. `CreatePatientUseCase` knows
`IPatientRepository` and `IEventPublisher` — it has no idea that TypeORM or RabbitMQ exist.
NestJS's DI container resolves the concrete adapter at startup. This is what makes the domain
layer fully testable without any infrastructure running.

<br>

```mermaid
flowchart LR
    subgraph APP["application/"]
        direction TB
        UC["Use Case"]
        PORT["Port\ninterface"]
        UC -->|depends on| PORT
    end

    subgraph INFRA["infrastructure/"]
        direction TB
        REPO["TypeORM\nAdapter"]
        PUB["RabbitMQ\nAdapter"]
        MAIL["Nodemailer\nAdapter"]
    end

    subgraph TECH["Technology"]
        direction TB
        PG[("PostgreSQL")]
        MQ[("RabbitMQ")]
        SMTP["SMTP"]
    end

    REPO -->|implements| PORT
    PUB -->|implements| PORT
    MAIL -->|implements| PORT
    REPO --> PG
    PUB --> MQ
    MAIL --> SMTP

    classDef app   fill:#1e40af,color:#fff,stroke:none
    classDef port  fill:#0f766e,color:#fff,stroke:none
    classDef infra fill:#92400e,color:#fff,stroke:none
    classDef tech  fill:#4b5563,color:#fff,stroke:none

    class UC app
    class PORT port
    class REPO,PUB,MAIL infra
    class PG,MQ,SMTP tech
```

<br>

## DRY — Don't Repeat Yourself

Email validation exists in one place: the `Email` value object. Every time the system needs
a valid email, it calls `Email.create()`. There is no duplicated regex, no inline format check
anywhere else.

The `toPrimitives()` / `reconstitute()` pattern on every entity is another application of DRY.
The mapping between domain object and raw data is defined once on the entity itself. Both the
repository adapter and the tests reuse it — no property-by-property duplication scattered in
multiple files.

<br>

## KISS — Keep It Simple, Stupid

Each use case has one public method. No overloads, no optional parameter chains, no strategy
switches hiding inside a single class. Domain methods are named after the action they perform:
`appointment.confirm()`, `appointment.cancel()`, `appointment.reschedule(newTime)`. The intent
is clear without reading the implementation.

There is no base `UseCase<TInput, TOutput>` class and no generic CRUD controller. We chose
the simplest structure that satisfies each requirement. When a pattern adds complexity without
removing more, we left it out.

<br>

## YAGNI — You Aren't Gonna Need It

A few things we deliberately did not build:

- No retry logic in the event publisher — real production systems need it, but no current use
  case requires it.
- No `metadata` fields on DTOs for hypothetical future payloads.
- No JWT handling in auth-service — authentication is out of scope, so the service is a stub
  that builds and starts but contains no logic.
- No generic repository base class — each adapter implements its interface directly, because
  the shared abstraction didn't exist yet and pre-building it would have been speculation.

Every field, method, and class in the system maps to a concrete, current requirement.
