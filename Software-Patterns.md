These are the main patterns we applied across MediSync and why each one made sense for the
problems we were solving.

<br>

## Repository

The repository pattern keeps the use case completely unaware of how data is stored. We define
an interface in the domain layer (`IPatientRepository`, `IAppointmentRepository`, etc.) and
the TypeORM implementation lives in the infrastructure layer. The use case only ever talks to
the interface.

This paid off immediately in testing: every use case test runs with a Jest mock instead of a
real database, which means they're fast and don't need Docker running.

<br>

## Port & Adapter (Hexagonal)

Ports are the interfaces the domain defines for things it needs from the outside world.
Adapters are the concrete implementations of those interfaces. The three port types we use are:

- **Repository ports** — for persistence
- **Event publisher port** — for RabbitMQ
- **Email notification port** — for Nodemailer (appointments-service only)

Swapping an adapter — say, replacing Nodemailer with an API-based email provider — means
writing one new class that implements the port. No use case changes.

<br>

## Aggregate Root

Aggregates group domain objects that belong together and enforce rules across them. The
Aggregate Root is the only public entry point — all state changes go through it.

`Appointment` is the richest aggregate we have. It owns the full lifecycle of an appointment
and guards every transition: you can only confirm a PENDING appointment, you can only complete
a CONFIRMED one, and you can't cancel something that's already COMPLETED or CANCELLED. All of
this logic lives inside the entity itself, not in the use case.

<br>

## Value Object

Value objects wrap primitives and enforce domain rules at creation time. Once created, they're
immutable. `Email` and `Phone` are the two value objects we use across `patient-service` and
`doctor-service`. If you pass an invalid email to `Email.create()`, it throws before the object
ever exists. This means by the time a Patient or Doctor is constructed, those fields are
guaranteed to be valid.

<br>

## Factory Method

Every aggregate has two static factories:

- `Entity.create(props)` — for new objects: validates, generates UUID, sets timestamps.
- `Entity.reconstitute(primitives)` — for loading from the database: skips re-validation
  because the data was already valid when it was first saved.

The distinction matters. Re-validating on reconstitution could reject perfectly good data that
was saved before a validation rule changed.

<br>

## Domain Event

When something meaningful happens — a patient registers, an appointment is confirmed — the
service publishes a domain event and moves on. Other services that care about that fact
subscribe and react independently.

This is how services stay decoupled: `patient-service` doesn't call `appointments-service`
when a patient registers. It publishes `event.patient.registered` and the appointments-service
picks it up whenever it's ready.

<br>

## Proxy

The API Gateway uses a thin proxy controller per domain. Each one forwards the request to the
right downstream service and returns the response. No business logic, no transformation — just
routing. This keeps the gateway maintainable and the business logic where it belongs.

<br>

<!-- IMAGE PLACEHOLDER — Pattern relationship diagram -->
> 📷 _Insert pattern overview diagram here_
