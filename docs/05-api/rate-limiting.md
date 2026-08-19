### 3. `docs/05-api/rate-limiting.md`

# Rate Limiting Strategy

Rate limiting prevents denial-of-service, abuse, and noisy-neighbor issues in a multi-tenant environment. Limits are enforced via Redis-backed token buckets.

## 1. Rate Limiting Tiers & Policies

| Scope | Key Identifier | Quota Limit | Behavior on Breach |
| :--- | :--- | :--- | :--- |
| **Storefront Browsing** | Client IP Address | 100 req / min | `429 TOO_MANY_REQUESTS` |
| **Short Link Redirects** | Client IP Address | 300 req / min | `429 TOO_MANY_REQUESTS` |
| **Authentication / Login** | IP + Target Email | 5 attempts / 15 min | `429 TOO_MANY_REQUESTS` |
| **Workspace API (Free)** | Tenant ID | 500 req / min | `429 TOO_MANY_REQUESTS` |
| **Workspace API (Pro)** | Tenant ID | 2000 req / min | `429 TOO_MANY_REQUESTS` |

---

## 2. Rate Limit Response Headers

Every rate-limited endpoint returns the standard metadata headers:

* `X-RateLimit-Limit`: Maximum requests permitted within the current window.
* `X-RateLimit-Remaining`: Number of requests remaining before rejection.
* `X-RateLimit-Reset`: Time remaining in seconds until quota replenishment.

---

## 3. Rate Limit Breach Response (`429 TOO_MANY_REQUESTS`)

```json
{
  "success": false,
  "code": 429,
  "errorCode": "RATE_LIMIT_EXCEEDED",
  "message": "Too many requests. Please slow down and try again later.",
  "data": null,
  "errors": null,
  "timestamp": "2026-08-19T10:11:50.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}