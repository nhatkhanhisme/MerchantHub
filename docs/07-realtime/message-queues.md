# Asynchronous Background Processing & Queues

MerchantHub uses asynchronous message queues to decouple long-running operations from the main HTTP request thread, improving API latency and system resilience.

## 1. Queue Architecture & Reliability

```mermaid id="m2s8qk"
flowchart LR
    API[Spring Boot API] -->|Publish Task| Exchange[Direct / Topic Exchange]
    Exchange -->|Routing Key| WorkQueue[Task Work Queue]
    WorkQueue -->|Consume Task| Worker[Background Worker]

    Worker -->|Success| ACK[Acknowledge]
    Worker -->|Transient Failure| RetryQueue[Retry Queue]
    RetryQueue -->|After Delay| WorkQueue
    Worker -->|Max Retries| DLQ[Dead Letter Queue]
```

## 2. Dedicated Work Queues

| **Queue Name**          | **Primary Trigger**                            | **Retry Limit** | **Dead Letter Target**      |
| ----------------------- | ---------------------------------------------- | --------------: | --------------------------- |
| `q.notifications.email` | Order placed, password reset, staff invitation |               3 | `q.notifications.email.dlq` |
| `q.analytics.clicks`    | Short link redirect hit                        |               2 | `q.analytics.clicks.dlq`    |
| `q.webhooks.stripe`     | Subscription status changes, charge events     |               5 | `q.webhooks.stripe.dlq`     |
| `q.ai.usage-sync`       | Token deduction audit reconciliation           |               3 | `q.ai.usage-sync.dlq`       |

## 3. Retry & Dead Letter Queue Strategy

1. **Exponential Backoff:** Transient failures are routed to a retry queue with an increasing delay: `2^n × 1000 ms`.
2. **Dead Letter Queue:** Messages exceeding the maximum retry count are moved to the DLQ.
3. **Alerting & Replay:** DLQ accumulation triggers an administrator alert. Failed messages can be reviewed and replayed after the underlying issue is resolved.

## 4. Distributed Tracing

Queue messages must propagate the W3C `traceparent` context through message headers.

```text
Message Headers:
  traceparent: "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
  tenantId: "123e4567-e89b-12d3-a456-426614174000"
```

This allows an operation to be traced from the original HTTP request through background queue processing using a unified `traceId`.
