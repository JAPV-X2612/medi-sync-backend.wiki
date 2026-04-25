SDD is about writing a precise specification of what the system must do before writing the
code that does it. The specification becomes the contract, between team members,
services, and the code and the business. If the implementation doesn't satisfy the
spec, the implementation is wrong.

In MediSync, we applied this at three levels: event contracts, DTO validation, and test
descriptions.

<br>

## Level 1 — Event Contracts

Before writing any service code, we defined the event and command contracts in
`contracts/events/`. Each contract specifies the routing key, which service produces the event,
which services consume it, and exactly what the payload looks like.

```json
{
  "name": "event.patient.registered",
  "source": "patient-service",
  "consumers": ["auth-service", "appointments-service"],
  "payload": {
    "patientId": "string",
    "name": "string",
    "email": "string",
    "phone": "string",
    "createdAt": "DateTime"
  }
}
```

A consumer service is written against this specification. If the producer changes the payload
without updating the contract first, it's a breaking change not a valid refactor.

<br>

## Level 2 — DTOs as API Specification

Input DTOs are the specification of what a valid HTTP request looks like. They're written before
the use case that consumes them. Every field carries a validation annotation that expresses a
business constraint directly in the type system:

- `@IsEmail()` — format validated before the domain sees the value
- `@IsEnum(DocumentType)` — only accepted document types are allowed in
- `@IsDateString()` — dates must be valid ISO 8601 strings
- `@IsNotEmpty()` — empty strings are rejected at the HTTP boundary

This means the domain never has to defend itself against malformed input — the DTO handled it
before the use case was even called.

<br>

## Level 3 — Tests as Living Specification

Test names in `.spec.ts` files are the most granular specification in the system. They describe
expected behaviour in plain English, and they're automatically verified on every CI run:

```
CreatePatientUseCase
  ✓ should create the patient when no duplicate email exists
  ✓ should publish a PatientRegistered event after saving
  ✓ should throw ConflictException when email is already registered

Appointment
  ✓ should start in PENDING status after request
  ✓ should transition to CONFIRMED when confirmed from PENDING
  ✓ should throw when confirming a non-PENDING appointment
  ✓ should throw when cancelling a COMPLETED appointment
```

A passing suite means the implementation satisfies its specification. A failing test means
either the spec changed intentionally or the implementation regressed.

<br>

## The Workflow

```
1. Write the event contract (routing key + payload)
2. Write the DTO (input shape + validation rules)
3. Write the failing test (what the use case must do)
4. Write the use case implementation
5. Test passes → spec is satisfied
```

At no step is there guesswork. Every decision about what to build was expressed as a
specification before any implementation decision was made.

<br>

## SDD and the Quality Gate

SonarCloud acts as the automated spec verifier at the CI level. It checks that coverage stays
above 80%, flags code that deviates from maintainability standards, and evaluates duplications
and security patterns. A failing quality gate blocks the Docker image from being published —
the specification must be satisfied before the system can be deployed.
