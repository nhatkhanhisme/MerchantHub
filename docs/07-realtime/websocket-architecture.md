# WebSocket Architecture & Lifecycle

MerchantHub uses **Spring WebSocket with STOMP over WebSocket** to provide real-time communication for live chat between storefront customers and workspace support agents.

---

## 1. Connection Handshake & Authentication

Authentication occurs through STOMP `CONNECT` headers or handshake parameters.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Web Browser / Chat Widget
    participant WS as WebSocket Handshake Interceptor
    participant Auth as JwtTokenValidator
    participant Session as WebSocketSessionManager

    Client->>WS: HTTP Upgrade Request (GET /ws/chat)
    WS-->>Client: 101 Switching Protocols

    Client->>WS: STOMP CONNECT (Bearer JWT / CustomerSessionId)
    WS->>Auth: Validate Token / Customer Session

    alt Invalid Credentials
        WS-->>Client: STOMP ERROR (Unauthorized)
        WS->>Client: Close Connection
    else Valid Credentials
        WS->>Session: Register Principal & Tenant Context
        WS-->>Client: STOMP CONNECTED (Heartbeat: 10000ms)
    end
```

---

## 2. Topic & Destination Design

### Inbound Destinations

Client → Server:

- `/app/chat.sendMessage` — Send a new message.
- `/app/chat.typing` — Broadcast typing status.
- `/app/chat.readReceipt` — Mark messages as read.

### Outbound Topics

Server → Client:

- `/topic/workspace.{workspaceId}.conversation.{conversationId}` — Real-time conversation messages.
- `/topic/workspace.{workspaceId}.agent-inbox` — New customer chat notifications.
- `/user/queue/errors` — Private connection error messages.

---

## 3. Presence Management

- **Connection:** `SessionConnectedEvent` updates the user's status in Redis:
  `HSET presence:{workspaceId} {userId} "ONLINE"`.
- **Disconnection:** `SessionDisconnectEvent` sets the status to `OFFLINE` after a 30-second grace period to handle temporary network interruptions.

---

## 4. Message Persistence Flow

1. Client sends a message to `/app/chat.sendMessage`.
2. Server validates the tenant membership and message payload.
3. Message is persisted asynchronously to PostgreSQL (`messages` table).
4. Message is published through Redis Pub/Sub to all subscribed clients across backend nodes.
