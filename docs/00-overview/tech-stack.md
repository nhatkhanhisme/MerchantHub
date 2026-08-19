# Technology Stack

This project is built using a modern, scalable **Modular Monolith** architecture, prioritizing maintainability, type safety, and robust transaction management.

## Core Backend

- **Language & Framework:** Java with Spring Boot 3.x
- **Security & Access Control:** Spring Security (JWT-based authentication, Role-Based Access Control)
- **Data Access (ORM):** Hibernate / Spring Data JPA
- **API Design:** RESTful APIs with OpenAPI/Swagger documentation

## Data Storage & Caching

- **Primary Database:** PostgreSQL
  - Chosen for its strong ACID compliance, advanced indexing, and native `JSONB` support for flexible configurations.
  - Implements Row-Level isolation for multi-tenant data.
- **In-Memory Datastore:** Redis
  - Used for high-speed caching (product catalogs, short links).
  - Manages Rate Limiting counters to protect public endpoints.
  - Powers real-time message broadcasting via Redis Pub/Sub.

## Asynchronous & Real-time

- **Message Broker / Queue:** RabbitMQ (or BullMQ if leveraging Node.js workers) for handling background tasks like email notifications and webhook processing with Dead Letter Queue (DLQ) support.
- **Real-time Communication:** WebSockets (Spring WebSocket) for live customer chat and online status tracking.

## Infrastructure & DevOps

- **Containerization:** Docker & Docker Compose for seamless local development and consistent environment replication.
- **Database Migrations:** Flyway or Liquibase for version-controlled schema evolution.
