# Authorization & Role-Based Access Control (RBAC)

MerchantHub enforces a dual-layer authorization model: **Global Platform Roles** and **Workspace-Level Scoped Roles**.

## 1. Role Hierarchy

```text
Platform Level:
└── SUPER_ADMIN (Platform maintenance, cross-tenant access)

Workspace Level:
├── OWNER   (Full control: Billing, Delete Workspace, Manage Admins)
├── ADMIN   (Manage Products, Orders, Staff, View Reports)
├── STAFF   (Manage Catalog, Update Fulfillment, Access Support Chat)
└── SUPPORT (Read-only Catalog, Live Chat agent)
```

## 2. Permission Matrix

| **Resource / Action**                 | **OWNER** | **ADMIN** | **STAFF** | **SUPPORT** |
| ------------------------------------- | --------: | --------: | --------: | ----------: |
| **Manage Billing / Subscription**     |        ✅ |        ❌ |        ❌ |          ❌ |
| **Invite / Remove Workspace Members** |        ✅ |        ✅ |        ❌ |          ❌ |
| **Create / Edit / Delete Products**   |        ✅ |        ✅ |        ✅ |          ❌ |
| **View & Process Orders**             |        ✅ |        ✅ |        ✅ |          ❌ |
| **Access Real-time Customer Chat**    |        ✅ |        ✅ |        ✅ |          ✅ |
| **View Analytics & Revenue Reports**  |        ✅ |        ✅ |        ❌ |          ❌ |

## 3. Spring Security Implementation

Authorization is enforced at the method level using Spring Security `@PreAuthorize`.

```java
// Restrict billing access to Workspace Owners only
@PreAuthorize("hasRole('OWNER')")
@PostMapping("/workspaces/{workspaceId}/billing/subscribe")
public ApiResponse<SubscriptionResponse> subscribe(...) {
    // ...
}

// Restrict catalog edits to Staff and above
@PreAuthorize("hasAnyRole('OWNER', 'ADMIN', 'STAFF')")
@PutMapping("/products/{productId}")
public ApiResponse<ProductResponse> updateProduct(...) {
    // ...
}
```

### Authorization Error Response

Unauthorized actions must return **`403 FORBIDDEN`** with the `INSUFFICIENT_PERMISSION` error code.

```json
{
  "success": false,
  "code": 403,
  "errorCode": "INSUFFICIENT_PERMISSION",
  "message": "You do not have permission to perform this operation.",
  "data": null,
  "errors": null,
  "timestamp": "2026-08-19T10:11:42.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```
