# Feature Roadmap

The development of MerchantHub is structured into five iterative phases, gradually building from foundational architecture to advanced SaaS capabilities.

## Phase 1: Core Foundation & Multi-Tenancy (MVP 1)

- [ ] Setup Modular Monolith folder structure and Docker environment.
- [ ] Implement JWT Authentication and Global Error Handling.
- [ ] Build Tenant Management: Workspace creation, user invitations, and RBAC (Owner, Admin, Staff).
- [ ] Apply Tenant Interceptors for automatic row-level data isolation.

## Phase 2: E-commerce Engine (MVP 2)

- [ ] Develop Catalog Module: Products, variants (SKUs), and pricing.
- [ ] Implement Inventory Module: Stock management with Optimistic Locking (`version` field) to prevent overselling.
- [ ] Build Order Processing: Secure checkout flow, order snapshots, and status state machines.

## Phase 3: High Performance & Marketing

- [ ] Integrate Redis caching for read-heavy public product endpoints.
- [ ] Build URL Shortener Module: Base62 encoding for marketing campaigns.
- [ ] Implement Link Analytics: Track clicks, IPs, and referrers asynchronously.

## Phase 4: Customer Engagement & Real-time

- [ ] Setup Message Queues for asynchronous email/SMS notifications.
- [ ] Build Live Chat Module: WebSocket integration for real-time messaging between storefront visitors and workspace staff.
- [ ] Implement Redis Pub/Sub to scale WebSockets across multiple server instances.

## Phase 5: SaaS Monetization & AI Integration

- [ ] Develop Subscription Module: Tiered plans (Free, Pro, Enterprise) and Stripe Webhook integration.
- [ ] Implement AI Credit Wallet: Track and deduct credits using transactional safety.
- [ ] Integrate LLM APIs for automated marketing script generation based on product data.
