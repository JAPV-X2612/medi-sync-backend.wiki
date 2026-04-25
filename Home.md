<div align="center">

# MediSync Backend

**Medical Appointment Management System**

*Andrés Chavarro · Jesús Pinzón · Laura Rodríguez · Sergio Bejarano*

</div>

<br>

MediSync is a medical appointment management platform built with an event-driven microservices
architecture. Patients register, browse specialist doctors, pick a time slot, and get an email
confirmation — all without any service needing to call another one directly.

<br>

## Application

> 🖥️ Frontend — [medi-sync-frontend-link](https://github.com/JAPV-X2612/medi-sync-frontend)

<br>

<table>
  <tr>
    <td width="50%">
      <img width="2560" height="1342" alt="1" src="https://github.com/user-attachments/assets/ead3b40b-e3aa-4aff-b6e9-2017d3481f04" />
      <p align="center"><sub>Screenshot 1</sub></p>
    </td>
    <td width="50%">
      <img width="1600" height="844" alt="2" src="https://github.com/user-attachments/assets/0d580480-cf9f-4f28-af00-cb33c15dadc0" />
      <p align="center"><sub>Screenshot 2</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img width="1600" height="839" alt="3" src="https://github.com/user-attachments/assets/f6720f18-c4f7-4e45-bcb2-a7782e99ea09" />
      <p align="center"><sub>Screenshot 3</sub></p>
    </td>
    <td width="50%">
      <img width="1600" height="841" alt="4" src="https://github.com/user-attachments/assets/a5f1cfc6-ef44-4684-85f1-55ca0a13ff64" />
      <p align="center"><sub>Screenshot 4</sub></p>
    </td>
  </tr>
</table>

<br>

## Services

| Service | What it does |
|---|---|
| `api-gateway` | Single entry point — validates CORS, proxies all requests |
| `patient-service` | Patient registration and profile management |
| `doctor-service` | Doctor profiles, specialties, and schedule management |
| `appointments-service` | Full appointment lifecycle + email notifications |
| `auth-service` | Identity stub — out of scope for this iteration |

<br>

## Stack

TypeScript · Node.js 20 · NestJS · TypeORM · PostgreSQL 16 · RabbitMQ 3.13 · Docker · Jest · GitHub Actions · SonarCloud

<br>

## Key Decisions

| Decision | Why |
|---|---|
| Hexagonal Architecture per service | Domain logic stays framework-free and fully testable |
| One PostgreSQL schema per service | Each service owns its data — no cross-schema queries |
| RabbitMQ topic exchange for events | Producers don't need to know who their consumers are |
| Domain entity ≠ ORM entity | TypeORM never leaks into business logic |
| Contracts before code | Event and command shapes agreed in `contracts/` before any service is written |
