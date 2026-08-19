# Non-Functional Requirements (NFRs)

This document defines the system's quality attributes, focusing on performance, scalability, reliability, and security.

## 1. Performance & Latency

- **API Response Time:** 95% of read requests (e.g., fetching product catalogs) should complete within 200ms.
- **Caching Strategy:** High-traffic public endpoints (like storefront product listings and URL redirects) must be cached in Redis to minimize database I/O.
- **Asynchronous Processing:** Long-running tasks, such as sending order confirmation emails and calculating bulk analytics, must be offloaded to background message queues (e.g., RabbitMQ/BullMQ) to keep API response times low.

## 2. Scalability

- **Stateless APIs:** The backend must be completely stateless (relying on JWTs for session state) to allow horizontal scaling (adding more instances behind a load balancer).
- **Real-time Scaling:** The WebSocket implementation must use a Redis Pub/Sub backplane so that messages are correctly routed even if the sender and receiver are connected to different backend server instances.

## 3. Reliability & Availability

- **Database Integrity:** Strict ACID properties must be maintained for financial transactions (checkout, billing, credit deduction).
- **Fault Tolerance:** Message queues must implement Dead Letter Queues (DLQ) and retry policies for failed jobs (e.g., if a third-party email provider is temporarily down).

## 4. Security & Compliance

- **Data Isolation:** Tenant isolation must be enforced at the ORM/Query level via Interceptors to prevent accidental cross-tenant data leaks.
- **Rate Limiting:** Public-facing endpoints (like the URL shortener redirect and login endpoints) must have IP-based or Tenant-based rate limiting to mitigate DDoS and brute-force attacks.
- **Input Validation:** All incoming API requests must be strictly validated at the controller layer to prevent SQL injection and Cross-Site Scripting (XSS).
