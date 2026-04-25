In an event-driven system, services react to facts instead of calling each other. When
something happens in a service, it broadcasts that fact as a domain event. Other services
that care about it pick it up and react in their own time.

This is how we avoided tight coupling between services in MediSync.

<br>

## Why Events Instead of HTTP Calls

The alternative to events is direct HTTP calls between services: when a patient registers,
the patient-service calls the appointments-service to say "hey, a new patient exists". That
approach works until the appointments-service is down, or slow, or the network has a hiccup —
at which point the patient registration fails too.

With events, the patient-service publishes `event.patient.registered` and moves on. The
appointments-service picks it up whenever it's ready. Both services are temporally decoupled.

<br>

## RabbitMQ Topology

We use two exchanges with different purposes:

| Exchange | Type | Used for |
|---|---|---|
| `medi-sync.events` | **topic** | Domain events — async, fire-and-forget |
| `medi-sync.commands` | **direct** | Commands targeting a specific service |

The topic exchange is the more interesting one. Producers publish to a routing key like
`event.patient.registered`. Consumers bind their queues with patterns like `event.patient.*`
or `event.appointment.#`. A new service can start consuming existing events without any change
to the producer.

<br>

## Routing Key Convention

All routing keys follow the same structure:

```
event.<aggregate>.<past-tense-verb>     →  domain events
command.<service>.<imperative-verb>     →  commands
```

This makes them readable as business statements: *patient registered*, *appointment confirmed*,
*appointment cancelled*.

<br>

## Event Catalogue

<!-- IMAGE PLACEHOLDER — Domain events board -->
> 📷 _Insert domain events board here_

| Routing Key | Source | Consumers |
|---|---|---|
| `event.patient.registered` | patient-service | auth-service, appointments-service |
| `event.doctor.profile-created` | doctor-service | appointments-service |
| `event.appointment.requested` | appointments-service | doctor-service, patient-service |
| `event.timeslot.reserved` | appointments-service | doctor-service |
| `event.appointment.confirmed` | appointments-service | patient-service, doctor-service |
| `event.notification.confirmation-email-sent` | appointments-service | appointments-service |
| `event.appointment.rescheduled` | appointments-service | patient-service, doctor-service |
| `event.appointment.cancelled` | appointments-service | patient-service, doctor-service |
| `event.notification.reminder-sent` | appointments-service | appointments-service |
| `event.patient.checked-in` | patient-service | appointments-service, doctor-service |
| `event.appointment.completed` | appointments-service | patient-service, doctor-service |

<br>

## Command Catalogue

<!-- IMAGE PLACEHOLDER — Commands and actors diagram -->
> 📷 _Insert commands and actors diagram here_

| Routing Key | Actor | Target |
|---|---|---|
| `command.auth.register-account` | Patient | auth-service |
| `command.appointments.select-time-slot` | Patient | appointments-service |
| `command.appointments.request-appointment` | Patient | appointments-service |
| `command.appointments.confirm-appointment` | Booking System | appointments-service |
| `command.notifications.send-confirmation-email` | Notification Service | appointments-service |
| `command.appointments.reschedule-appointment` | Patient | appointments-service |
| `command.appointments.cancel-appointment` | Patient | appointments-service |
| `command.notifications.send-reminder` | Scheduler | appointments-service |
| `command.appointments.complete-appointment` | Doctor | appointments-service |

<br>

## The Appointment Confirmation Flow

This is the most event-rich flow in the system and a good example of how everything ties together:

```
1.  Patient requests appointment  →  HTTP POST /appointments
2.  appointments-service creates Appointment (PENDING)
3.  Publishes event.appointment.requested
4.  doctor-service and patient-service log the reference (async)

5.  System confirms appointment  →  HTTP POST /appointments/:id/confirm
6.  appointments-service calls appointment.confirm()
7.  Publishes event.appointment.confirmed
8.  Nodemailer sends confirmation email to patient (async)
```

The HTTP response for step 5 returns before the email is sent. Confirmation is recorded the
moment the domain transition is persisted — email delivery is a side effect, not a blocker.

<br>

## Event Contracts

Event payloads are versioned and documented in `contracts/events/domain-events.json`. This file
is the source of truth. When a producer needs to change an event payload, the contract is updated
first and reviewed before any service code changes — so consumers are never surprised.

```json
{
  "name": "event.appointment.confirmed",
  "source": "appointments-service",
  "consumers": ["patient-service", "doctor-service"],
  "payload": {
    "appointmentId": "string",
    "patientId": "string",
    "doctorId": "string",
    "scheduledAt": "DateTime",
    "confirmedAt": "DateTime"
  }
}
```
