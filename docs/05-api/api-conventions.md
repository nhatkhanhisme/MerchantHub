# API Conventions & Standards

MerchantHub strictly adheres to RESTful architectural principles combined with a Uniform JSON Envelope pattern to ensure predictable, strongly typed client-side consumption while preserving standard HTTP transport semantics.

## 1. Routing & Resource Boundaries
* **Base URL:** All API endpoints are prefixed with `/api/v1/`.
* **Resource Naming:** Use plural nouns for resources (e.g., `/api/v1/workspaces`).
* **Boundary-Driven Nesting:** Nesting should represent explicit domain boundaries, not copy database foreign key trees.
  * *Standard Nesting (1 level max):* `/api/v1/workspaces/{workspaceId}/products`
  * *Direct Domain Access:* Use direct resource paths when the parent scope is already established via authentication context (e.g., `/api/v1/product-variants/{variantId}` instead of multi-level nesting).

---

## 2. HTTP Methods & Transport Status Synchronization
The HTTP Status Code on the network wire (transport level) **must always match** the `code` property inside the JSON body. Never return `200 OK` with a failure payload (`success: false`).

* `GET`: `200 OK` (or `404 NOT_FOUND`)
* `POST`: `201 CREATED` (resource creation) or `200 OK` (action execution)
* `PUT` / `PATCH`: `200 OK`
* `DELETE`: `200 OK` (Uniform convention: always returns an envelope with `data: null`)

---

## 3. Standard Response Format (Envelope Pattern)

Every API response returns a predictable envelope structure.

### Successful Response Format
```json
{
  "success": true,
  "code": 200,
  "errorCode": null,
  "message": "Product retrieved successfully.",
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "title": "Premium T-Shirt",
    "status": "PUBLISHED"
  },
  "errors": null,
  "timestamp": "2026-08-19T10:11:40.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### Successful Deletion Format (DELETE -> 200 OK)
```json
{
  "success": true,
  "code": 200,
  "errorCode": null,
  "message": "Product deleted successfully.",
  "data": null,
  "errors": null,
  "timestamp": "2026-08-19T10:11:41.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### Failed Response Format (Business / Domain Conflict)
```json
{
  "success": false,
  "code": 409,
  "errorCode": "INSUFFICIENT_STOCK",
  "message": "The requested item variant is out of stock.",
  "data": null,
  "errors": null,
  "timestamp": "2026-08-19T10:11:42.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### Failed Response Format (Validation Error)
```json
{
  "success": false,
  "code": 400,
  "errorCode": "VALIDATION_FAILED",
  "message": "Input validation failed for one or more fields.",
  "data": null,
  "errors": [
    {
      "field": "price",
      "code": "MIN_VALUE",
      "message": "Price must be greater than zero."
    },
    {
      "field": "sku",
      "code": "NOT_BLANK",
      "message": "SKU cannot be empty."
    }
  ],
  "timestamp": "2026-08-19T10:11:43.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### Failed Response Format (Authentication / Authorization Error)
```json
{
  "success": false,
  "code": 403,
  "errorCode": "INSUFFICIENT_PERMISSION",
  "message": "You do not have permission to perform this operation.",
  "data": null,
  "errors": null,
  "timestamp": "2026-08-19T10:11:44.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```
## 4. Response Field Definitions & Schema Contract

| **Field**   | **Type**          | **Contract Rule**                          | **Description**                                                                                                                |
| ----------- | ----------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `success`   | `boolean`         | Required                                   | Fast discriminator flag for client-side condition checks.                                                                      |
| `code`      | `integer`         | Required                                   | Standard 3-digit HTTP status code (matches HTTP wire status).                                                                  |
| `errorCode` | `string` | `null` | **Required on Failure**, `null` on Success | Stable, machine-readable domain error code for programmatic handling and client-side localization.                             |
| `message`   | `string`          | Required                                   | Descriptive summary for developers/clients. **Must not contain stack traces, sensitive data, or raw internal queries.**        |
| `data`      | `T` | `null`      | Required                                   | Payload object, array, or pagination container. `null` on failure.                                                             |
| `errors`    | `array` | `null`  | Optional                                   | Itemized field validation errors (`null` if not applicable).                                                                   |
| `timestamp` | `string`          | Required                                   | ISO 8601 UTC timestamp of response processing.                                                                                 |
| `traceId`   | `string`          | Required                                   | Unique request trace identifier used for distributed tracing (32 lowercase hexadecimal characters matching W3C Trace Context). |

## 5. Standard HTTP Status & Error Code Matrix

* **`400 BAD_REQUEST`**

  * `VALIDATION_FAILED`: Request payload failed constraint validation.
  * `MALFORMED_REQUEST`: Unparseable JSON body or invalid parameter format.

* **`401 UNAUTHORIZED`**

  * `AUTHENTICATION_REQUIRED`: Missing Bearer token in request header.
  * `INVALID_TOKEN`: Malformed token or untrusted cryptographic signature.
  * `TOKEN_EXPIRED`: Access token expired; triggers client refresh cycle.
  * `INVALID_CREDENTIALS`: Email/password combination incorrect.

* **`403 FORBIDDEN`**

  * `INSUFFICIENT_PERMISSION`: User authenticated but lacks workspace role/permission.

* **`404 NOT_FOUND`**

  * `RESOURCE_NOT_FOUND`: Target entity does not exist or does not belong to the active workspace.

* **`409 CONFLICT`**

  * `INSUFFICIENT_STOCK`: Concurrency or inventory limit reached.
  * `RESOURCE_ALREADY_EXISTS`: Unique constraint violation (e.g., duplicated slug/SKU).

* **`429 TOO_MANY_REQUESTS`**

  * `RATE_LIMIT_EXCEEDED`: API call quota exceeded.

* **`500 INTERNAL_SERVER_ERROR`**

  * `INTERNAL_SERVER_ERROR`: Unhandled server exception.

---

## 6. Pagination Standards

### Offset-Based Pagination

Used for management lists and data tables (e.g., products, orders, customers) where total pages and direct page jumps are needed.

```json
{
  "success": true,
  "code": 200,
  "errorCode": null,
  "message": "Products retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "uuid-1",
        "title": "Product A"
      },
      {
        "id": "uuid-2",
        "title": "Product B"
      }
    ],
    "pagination": {
      "page": 0,
      "size": 20,
      "totalElements": 142,
      "totalPages": 8,
      "hasNext": true,
      "hasPrevious": false
    }
  },
  "errors": null,
  "timestamp": "2026-08-19T10:11:45.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### Cursor-Based Pagination

Used for large, append-heavy, or frequently changing datasets (such as chat messages or analytics streams) where stable traversal without offset shifts is critical.

```json
{
  "success": true,
  "code": 200,
  "errorCode": null,
  "message": "Messages retrieved.",
  "data": {
    "items": [
      {
        "id": "msg-101",
        "content": "Hello!"
      }
    ],
    "pagination": {
      "nextCursor": "eyJpZCI6Im1zZy0xMDEiLCJjcmVhdGVkQXQiOjE2ODk5MDAwMDB9",
      "hasMore": true
    }
  },
  "errors": null,
  "timestamp": "2026-08-19T10:11:46.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```
