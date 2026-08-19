# Modular Monolith Architecture

MerchantHub is designed as a **Modular Monolith**. While deployed as a single application instance (e.g., a single Spring Boot application), the internal codebase is strictly partitioned into isolated business domains (Modules).

## Why a Modular Monolith?

- **Reduced Operational Complexity:** Avoids the DevOps overhead, network latency, and distributed transaction complexities of a Microservices architecture.
- **Refactoring Safety:** Much easier to refactor and debug within a single repository and IDE.
- **Future-Proofing:** Strict modular boundaries mean that if the system grows massive, a module (like `Chat` or `Analytics`) can be safely extracted into a standalone Microservice later with minimal friction.

## Module Boundaries & Rules

1. **No Direct Database Bypassing:** Module A cannot directly query the database tables of Module B.
2. **Communication via Internal APIs:** Modules interact with each other through explicitly defined interface services (e.g., `OrderService` calling `InventoryFacade`).
3. **Event-Driven Coupling:** For non-blocking operations, modules communicate via an internal Event Bus (e.g., Spring ApplicationEvents).
   - _Example:_ When `OrderModule` successfully processes a checkout, it publishes an `OrderPlacedEvent`. The `NotificationModule` listens to this event to send an email, keeping `OrderModule` completely decoupled from email logic.
4. **Encapsulation:** Internal logic, DTOs, and Repositories (like Spring Data JPA interfaces) should be kept package-private wherever possible so other modules cannot import them.
