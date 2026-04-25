A microservice is a small, independently deployable service that owns a single bounded context.
MediSync is split into five services. This page covers why we chose that split, how the services
communicate, and what we got from keeping them isolated.

<br>

## Why We Split the Way We Did

The decomposition follows bounded contexts, not technical layers. We didn't separate "all
controllers" from "all services", we separated the patient domain from the doctor domain from
the appointment domain.

The practical question we asked when deciding where a boundary should go was: *if this part
changes, does the rest of the system need to know?* Patient registration rules changing should
not require redeploying the appointments-service. A new doctor schedule format should not affect
patient-service at all. When the answer was "no, they're independent", that confirmed a boundary.

<br>

| Service | Bounded Context | Core job |
|---|---|---|
| `api-gateway` | Cross-cutting | Route and proxy all inbound traffic |
| `auth-service` | Identity | Authentication stub |
| `patient-service` | Patient Management | Patient CRUD + registration events |
| `doctor-service` | Doctor Management | Doctor profiles, specialties, schedules |
| `appointments-service` | Appointment Management | Appointment lifecycle + notifications |

<br>

<!-- IMAGE PLACEHOLDER — Service decomposition diagram -->
> 📷 _Insert service decomposition diagram here_

<br>

## How Services Communicate

We use two patterns, picked based on whether the caller needs an immediate response.

**Synchronous — HTTP through the gateway**

The React frontend calls the API Gateway over HTTP and waits for a response. The gateway
proxies the request to the right service. This is the only synchronous path in the system.

Services never call each other over HTTP. If they did, a temporary outage in one service
would cascade to everything that depends on it.

**Asynchronous — RabbitMQ domain events**

When something meaningful happens in a service, it publishes a domain event and moves on.
Other services subscribe to the events they care about and handle them independently.

The appointments-service doesn't call the patient-service when it needs a patient's name — it
already has it, cached from the `event.patient.registered` event it received earlier.

<br>

## Data Isolation

Each service is the sole owner of its data. They share a PostgreSQL instance but each uses its
own schema. No service queries another service's tables, ever.

This means there are no distributed joins, no cross-service transactions, and no situation where
a read in one service can fail because another service's database is down.

The trade-off is data duplication: the appointments-service stores patient names and doctor names
locally. We accepted that trade-off because the autonomy it provides is worth it.

<br>

## What We Get From This

- A change in the appointment lifecycle doesn't require redeploying patient-service
- Each service has its own tests, its own Docker image, and its own deployment artifact
- If the doctor-service goes down, patients can still register and existing appointments can
  still be viewed
- Each service can be developed, tested, and understood independently

<br>

## The API Gateway

The gateway is a thin routing layer. It applies CORS, logs requests, handles exception
formatting, and forwards everything downstream. There's no business logic here — that stays
inside the domain services where it belongs.
