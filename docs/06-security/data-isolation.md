# Multi-Tenant Data Isolation Strategy

Preventing cross-tenant data leakage is the most critical security concern in MerchantHub. We implement defense-in-depth isolation across multiple layers.

---

## 1. Request Interception & Context Binding

1. **Extraction:** The `TenantInterceptor` or `JwtAuthenticationFilter` extracts `workspace_id` from the validated JWT token or request context.
2. **Binding:** The extracted ID is placed into a `ThreadLocal` context via `TenantContextHolder`.
3. **Clearing:** The context is strictly cleared in a `finally` block to prevent thread pool leakage.

```java
public class TenantContextHolder {

    private static final ThreadLocal<UUID> CURRENT_TENANT = new ThreadLocal<>();

    public static void setTenantId(UUID tenantId) {
        CURRENT_TENANT.set(tenantId);
    }

    public static UUID getTenantId() {
        return CURRENT_TENANT.get();
    }

    public static void clear() {
        CURRENT_TENANT.remove();
    }
}
```

---

## 2. ORM-Level Automated Filtering

To ensure developers do not accidentally forget `WHERE workspace_id = ?` in custom repository queries, Hibernate Filters are applied globally to all tenant-scoped entities.

```java
@MappedSuperclass
@FilterDef(
    name = "tenantFilter",
    parameters = @ParamDef(name = "tenantId", type = UUID.class)
)
@Filter(
    name = "tenantFilter",
    condition = "workspace_id = :tenantId"
)
public abstract class BaseTenantEntity {

    @Column(name = "workspace_id", nullable = false, updatable = false)
    private UUID workspaceId;
}
```

An aspect or interceptor enables this filter automatically at the beginning of each transactional service call:

```java
session.enableFilter("tenantFilter")
       .setParameter("tenantId", TenantContextHolder.getTenantId());
```

---

## 3. ID Enumeration Prevention

- **UUID v4 / Snowflake IDs:** All public-facing resource identifiers use UUIDs rather than sequential auto-incrementing integers (`1, 2, 3...`) to prevent malicious actors from guessing IDs belonging to other workspaces.
- **Ownership Verification:** Even if a valid UUID is provided in a path variable (`/api/v1/products/{id}`), the query automatically resolves against both `id` **and** `workspace_id`. If the entity belongs to another tenant, the API returns `404 NOT_FOUND` rather than `403 FORBIDDEN` to prevent leaking the existence of other tenants' records.
