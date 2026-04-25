BDD shifts the focus from "what does this method do?" to "what does the system do from the
user's perspective?". We used it at two levels: writing individual scenarios in Given/When/Then
format before any use case was coded, and using Event Storming to discover the full domain
behaviour before the architecture was defined.

<br>

## Given / When / Then

Every feature starts as a plain-language scenario. This becomes the acceptance criterion that
the tests must satisfy.

**Patient registration — happy path**

```
Given no patient with that email exists
When a registration form is submitted with valid data
Then the system creates the patient profile
And publishes a "Patient Registered" event
And returns a 201 response
```

**Patient registration — duplicate email**

```
Given a patient with that email already exists
When a second registration is submitted with the same email
Then the system rejects it with 409 Conflict
And no event is published
```

**Appointment confirmation**

```
Given an appointment with PENDING status
When the system confirms it
Then the status changes to CONFIRMED
And an "Appointment Confirmed" event is published
And a confirmation email is sent to the patient
```

**Cancelling a completed appointment**

```
Given an appointment with COMPLETED status
When a cancellation is requested
Then the system rejects it
And the appointment status stays COMPLETED
```

These scenarios map directly to the test names in the codebase. The `should` / `should not`
naming convention is just the code version of Given/When/Then.

<br>

## Event Storming

Before writing any service, we ran an Event Storming session to discover what the system needs
to do. The technique is simple: you place domain events on a timeline (things that happen),
then work backwards to find the commands (actions that triggered them) and the actors (who
issued those commands).

The output became the two contract files that live in `contracts/events/`.

<br>

### Domain Events — What Happens in the System

<!-- IMAGE PLACEHOLDER — Domain events sticky board -->
> 📷 _Insert domain events board here_

| Event | Who triggers it |
|---|---|
| Patient Registered | Patient completes registration |
| Doctor Profile Created | Doctor profile is saved |
| Appointment Requested | Patient submits an appointment request |
| Time Slot Reserved | System locks a slot for a booking |
| Appointment Confirmed | Booking system confirms a pending appointment |
| Confirmation Email Sent | Notification service dispatches the email |
| Appointment Rescheduled | Patient moves to a different time slot |
| Appointment Cancelled | Patient cancels an existing appointment |
| Reminder Sent | Scheduler triggers a pre-appointment reminder |
| Patient Checked In | Patient arrives for their appointment |
| Appointment Completed | Doctor marks the appointment as done |

<br>

### Commands & Actors — Who Does What

<!-- IMAGE PLACEHOLDER — Commands and actors diagram -->
> 📷 _Insert commands and actors diagram here_

| Actor | Command | Resulting Event |
|---|---|---|
| Patient | Register Account | Patient Registered |
| Patient | Select Time Slot | Time Slot Reserved |
| Patient | Request Appointment | Appointment Requested |
| Booking System | Confirm Appointment | Appointment Confirmed |
| Notification Service | Send Confirmation Email | Confirmation Email Sent |
| Patient | Reschedule Appointment | Appointment Rescheduled |
| Patient | Cancel Appointment | Appointment Cancelled |
| Scheduler | Send Reminder | Reminder Sent |
| Doctor | Complete Appointment | Appointment Completed |

<br>

## From Storming to Code

The Event Storming board translated directly into the technical design:

| Storming artefact | Code artefact |
|---|---|
| Domain event | Event class in `domain/events/` + routing key constant |
| Command | Use case class in `application/use-cases/` |
| Actor | Controller endpoint or message handler |
| Aggregate | Aggregate Root in `domain/entities/` |
| Bounded context | Independent microservice |

Storming first meant that by the time anyone opened a code editor, the team had already agreed
on what the system does, who triggers each action, and what gets published as a result. That
alignment eliminated entire categories of misunderstanding during implementation.
