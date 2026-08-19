### 4. `docs/05-api/webhooks.md`

# Webhooks Integration

MerchantHub handles third-party webhooks (e.g., Stripe subscription events) with strict guarantees around idempotency, signature validation, and asynchronous processing.

## 1. Webhook Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Stripe as External Provider (Stripe)
    participant API as Webhook Controller
    participant Queue as Message Broker (RabbitMQ)
    participant Worker as Background Worker
    participant DB as PostgreSQL

    Stripe->>API: POST /api/v1/webhooks/stripe (with Payload & Signature)
    API->>API: 1. Verify cryptographic signature
    API->>API: 2. Check Idempotency Key in Redis
    alt Event Already Processed
        API-->>Stripe: 200 OK (Skip duplicate execution)
    else New Event
        API->>Queue: 3. Publish WebhookEvent to Queue
        API-->>Stripe: 200 OK (Fast acknowledgment)
        Queue->>Worker: 4. Consume Event
        Worker->>DB: 5. Execute state changes (Update subscription/credits)
    end
```


## 2. Cryptographic Signature Verification

    Incoming requests must include the provider's signature header (e.g., Stripe-Signature).

    The controller verifies the raw HTTP request body against the configured webhook secret before parsing the payload.

    Invalid signatures immediately reject with 400 BAD_REQUEST (errorCode: "INVALID_WEBHOOK_SIGNATURE").

## 3. Idempotency Guarantees

    Every webhook carries an event identifier (e.g., evt_1N2x...).

    Redis caches processed event IDs with a 72-hour TTL: SET webhook:processed:{eventId} 1 EX 259200 NX.

    If the key exists, the request returns 200 OK immediately without republishing to the internal queue.