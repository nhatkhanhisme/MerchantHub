# System Architecture Diagrams

These diagrams use the C4 Model standard to visualize the system at different levels of abstraction.

## Level 1: System Context Diagram

Shows the high-level interactions between the users and the MerchantHub system.

```mermaid
C4Context
    title System Context for MerchantHub

    Person(customer, "Customer", "Browses storefront, places orders, chats with support")
    Person(merchant, "Workspace Staff", "Manages catalog, processes orders, replies to chats")
    Person(owner, "Workspace Owner", "Manages billing, provisions team, views analytics")

    System(merchanthub, "MerchantHub Platform", "Provides multi-tenant e-commerce and CRM capabilities")

    System_Ext(stripe, "Stripe API", "Handles subscription billing and payments")
    System_Ext(openai, "OpenAI API", "Generates marketing and support scripts")
    System_Ext(mail_provider, "Email Provider", "Delivers transactional emails")

    Rel(customer, merchanthub, "Views products, checks out, chats", "HTTPS/WSS")
    Rel(merchant, merchanthub, "Fulfills orders, replies to chats", "HTTPS/WSS")
    Rel(owner, merchanthub, "Configures settings, views reports", "HTTPS")

    Rel(merchanthub, stripe, "Processes payments, syncs subscriptions", "HTTPS")
    Rel(merchanthub, openai, "Requests AI completions", "HTTPS")
    Rel(merchanthub, mail_provider, "Dispatches emails", "SMTP/HTTPS")
```
Level 2: Container Diagram

Details the internal deployment units and technical stack.

```mermaid
C4Container
    title Container Diagram for MerchantHub

    Person(user, "All Users", "Customers & Staff")
    
    Container(web_app, "Single Page Application", "React/Next.js", "Provides the storefront and admin dashboard interfaces")
    
    Container_Boundary(backend_b, "Backend Services") {
        Container(api, "API Application", "Java, Spring Boot", "The Modular Monolith handling core business logic, Auth, and WebSockets")
        Container(worker, "Background Workers", "Java/Node.js", "Consumes queues for async jobs like email sending")
    }

    ContainerDb(db, "Primary Database", "PostgreSQL", "Stores tenant data, catalogs, and orders")
    ContainerDb(cache, "Cache & Real-time", "Redis", "Caches products, rate limits, Pub/Sub for WebSockets")
    ContainerDb(queue, "Message Broker", "RabbitMQ / BullMQ", "Asynchronous job queuing")

    Rel(user, web_app, "Interacts with", "HTTPS")
    Rel(web_app, api, "Makes API calls", "JSON/HTTPS & WSS")
    
    Rel(api, db, "Reads/Writes", "JDBC/Hibernate")
    Rel(api, cache, "Reads/Writes, Pub/Sub", "TCP")
    Rel(api, queue, "Publishes events", "AMQP")
    
    Rel(worker, queue, "Consumes events", "AMQP")
    Rel(worker, db, "Updates status", "JDBC/Hibernate")
   ```