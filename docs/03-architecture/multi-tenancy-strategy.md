# Multi-Tenancy Strategy

MerchantHub utilizes a **Shared Database, Shared Schema** approach for multi-tenancy. This is the most cost-effective and scalable approach for a SaaS startup handling thousands of small-to-medium merchants.

## How It Works

1. **Row-Level Separation:** Every table containing tenant-specific data (e.g., `products`, `orders`, `messages`) includes a `workspace_id` column.
2. **Context Passing:** When a request hits the API, an Authentication Interceptor/Filter extracts the `workspace_id` from the JWT token and places it into a ThreadLocal Request Context (e.g., `TenantContextHolder`).
3. **ORM Injection:** The Object-Relational Mapper (ORM), such as Hibernate, is configured to automatically append `WHERE workspace_id = ?` to every query executed during that HTTP request lifecycle.

## Technical Implementation (Hibernate/Spring JPA)

- We utilize **Hibernate `@FilterDef` and `@Filter`** annotations on base entity classes.
- Before executing any business logic, a Web Filter enables the Hibernate filter for the current session and injects the `workspace_id` from the `TenantContextHolder`.
- **Benefit:** Developers do not need to manually write `WHERE workspace_id = X` in every single repository query. The framework enforces it automatically, eliminating the risk of accidental data leaks across tenants.

## Cross-Tenant Operations

By default, cross-tenant operations are strictly prohibited. The only exception is the Platform Admin interface, which runs on a separate authentication context that disables the tenant filters, allowing superusers to view platform-wide metrics.

