# Authentication Flow

MerchantHub implements a stateless authentication mechanism based on JWT (JSON Web Tokens) with Access and Refresh Token rotation, alongside Google OAuth2 integration.

## 1. Token Strategy & Lifecycles

- **Access Token:**
  - **Lifespan:** 15 minutes (short-lived).
  - **Payload Claims:** `sub` (User UUID), `email`, `active_workspace_id`, `roles`, `iat`, `exp`.
  - **Transport:** Sent via `Authorization: Bearer <token>` HTTP header.

- **Refresh Token:**
  - **Lifespan:** 7 days (long-lived).
  - **Storage:** Stored in database/Redis with token rotation (each refresh invalidates the previous refresh token to prevent replay attacks).
  - **Transport:** Sent via `HttpOnly`, `Secure`, `SameSite=Strict` cookie or via a dedicated `/api/v1/auth/refresh` request body.

---

## 2. Authentication Workflows

### Standard Password / OAuth2 Flow

1. Client submits credentials (or Google OAuth2 authorization code) to `/api/v1/auth/login`.
2. Backend verifies credentials against `users` table or Google UserInfo endpoint.
3. Backend fetches the user's default/last accessed workspace from `workspace_members`.
4. Backend issues an **Access Token** and a **Refresh Token**.

### Token Refresh Flow

```mermaid
sequenceDiagram
    autonumber
    actor Client as Frontend Client
    participant API as Spring Security Filter
    participant Auth as AuthService
    participant Redis as Token Store (Redis)

    Client->>API: POST /api/v1/auth/refresh (with Refresh Token)
    API->>Auth: Validate Refresh Token
    Auth->>Redis: Check if Refresh Token is valid & not revoked

    alt Token Invalid / Reused
        Auth->>Redis: Revoke all tokens for this user family
        Auth-->>Client: 401 UNAUTHORIZED (errorCode: "INVALID_TOKEN")
    else Token Valid
        Auth->>Redis: Invalidate old Refresh Token
        Auth->>Redis: Save new Refresh Token
        Auth-->>Client: 200 OK (New Access Token + New Refresh Token)
    end
```

---

## 3. Standard Security Error Codes

In alignment with API Conventions, authentication exceptions return explicit `errorCode` identifiers:

- **`401 UNAUTHORIZED`**
  - `AUTHENTICATION_REQUIRED`: Missing Bearer token.
  - `INVALID_TOKEN`: Malformed or untrusted signature.
  - `TOKEN_EXPIRED`: Access token expired; triggers client-side refresh logic.
  - `INVALID_CREDENTIALS`: Incorrect email or password.
