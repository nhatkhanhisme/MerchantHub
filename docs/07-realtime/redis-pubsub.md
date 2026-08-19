# Redis Pub/Sub Real-time Scaling

MerchantHub uses Redis Pub/Sub to distribute real-time WebSocket messages across multiple backend instances.

## 1. Distributed WebSocket Routing

```mermaid
flowchart TD
    Customer[Customer on Storefront] -->|WebSocket| NodeA[MerchantHub Server Instance A]
    Agent[Staff Agent on Dashboard] -->|WebSocket| NodeB[MerchantHub Server Instance B]

    subgraph Redis[Redis Pub/Sub]
        Channel[(merchanthub:events:chat)]
    end

    NodeA -->|Publish| Channel
    Channel -->|Broadcast| NodeA
    Channel -->|Broadcast| NodeB

    NodeA -->|Local WebSocket| Customer
    NodeB -->|Local WebSocket| Agent
```

## 2. Channel & Event Payload

- **Redis Channel:** `merchanthub:events:chat`

```json
{
  "workspaceId": "123e4567-e89b-12d3-a456-426614174000",
  "conversationId": "789e0123-e89b-12d3-a456-426614174111",
  "senderType": "CUSTOMER",
  "senderId": "sess-cust-8831",
  "content": "Is this t-shirt available in size M?",
  "timestamp": "2026-08-19T10:30:00.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

## 3. Spring Boot Implementation

- **`RedisMessageListenerContainer`** — Listens for messages on `merchanthub:events:chat`.
- **Message Listener Adapter** — Deserializes Redis JSON payloads into internal event objects.
- **`SimpMessagingTemplate`** — Dispatches events to the local STOMP topic:

  `/topic/workspace.{workspaceId}.conversation.{conversationId}`

This allows messages published by one backend instance to reach WebSocket clients connected to other instances.
